# ULM - Deploy

Estado: en produccion en https://getulm.app; **el back se despliega solo con cada push a `main`** (desde 2026-11-09). Pendiente: activar la limpieza de Artifact Registry (fase 7) y backups (fase 8).

## Resumen

```
navegador ──► getulm.app (Cloudflare Worker ulm-web)
                ├─ /*      -> archivos de dist/ (SPA)
                └─ /api/*  -> proxy ──► Cloud Run ulm-core (us-east1) ──► Neon Postgres 16 (AWS us-east-1)
```

| Pieza | Donde | Notas |
|---|---|---|
| Dominio | Cloudflare Registrar `getulm.app` | DNSSEC, WHOIS privado, renovacion automatica |
| Front | Cloudflare Worker con static assets (`ulm-web/wrangler.jsonc`) | Workers Builds: build y deploy en cada push a `main` |
| Proxy `/api` | `ulm-web/worker/index.ts` | Mismo origen: cookie `SameSite=Lax` sin CORS con credenciales |
| API | Cloud Run `ulm-core`, SA `ulm-core-runtime`, min 0 / max 2, 512Mi | `--allow-unauthenticated`: el login lo hace la app |
| Migraciones | Cloud Run Job `ulm-migrate` (`alembic upgrade head`), misma imagen | Siempre antes de desplegar la API |
| Imagenes | Artifact Registry `us-east1/ulm/ulm-core` | Tag = SHA del commit |
| Secretos | Secret Manager: `database-url`, `session-secret`, `google-client-secret`, `openai-api-key` | Solo `ulm-core-runtime` los lee |
| Config no secreta | `ulm-infra/prod/core.env.yaml` | Se aplica a mano desde `ulm-infra` (README) |
| Base | Neon Free, branch `production`, conexion directa | Scale-to-zero a los 5 min; `pool_pre_ping` |
| Login | Cliente OAuth de prod, consent screen en Testing | Cada invitado va en Test users |
| GCP | Proyecto `unified-life-manager` (`802907629918`) | |

## Como esta implementado

### Decisiones

- **Mismo origen via proxy en el Worker** en vez de `api.<dominio>`: no cambia CORS, cookie ni `VITE_API_BASE_URL` (`/api/v1`).
- **Worker con static assets, no Pages**: lo que Cloudflare ofrece hoy; `functions/` no aplica.
- **Neon Free con scale-to-zero**: despertar (~1 s) es aceptable; siempre encendida costaria ~20 USD/mes. Pasar a Launch solo si se acerca a 100 CU-h/mes.
- **Datos reales migrados con `pg_dump`/`pg_restore`** (2026-10-31), conservando ids. **A prod viaja esquema, nunca datos**: solo las migraciones de Alembic.
- `/docs`, `/redoc` y `/openapi.json` apagados con `ENVIRONMENT=production`.
- **`main` = prod** en los dos repos; otras ramas solo checks.
- Reglas de migraciones con datos en prod (expand/contract): en [technical-design.md](../technical-design.md).

### Deploy automatico del back (`ulm-core/.github/workflows/ci.yml`, job `deploy`)

```
push a main ─► lint, tests, postgres, docker ─► build + push (tag SHA) ─► Job ulm-migrate ─► run deploy --image ─► smoke test
```

- Solo `push` y `workflow_dispatch` en `main`; un PR corre checks pero no despliega.
- `concurrency: deploy-prod` con `cancel-in-progress: false`: nunca cortar un deploy entre la migracion y la API.
- **Solo cambia la imagen** (`run deploy --image`, `jobs update --image`): Cloud Run conserva env vars, secretos, SA y escalado. La config sigue siendo manual desde `ulm-infra`, asi un push de codigo no altera la config de prod.
- **Version en `/health`**: `Dockerfile` con `ARG GIT_SHA` -> `APP_VERSION`; el CI pasa `--build-arg GIT_SHA=${{ github.sha }}` (local dice `dev`). El smoke test consulta `https://getulm.app/api/v1/health` (cadena real Cloudflare -> proxy -> Cloud Run) hasta ver el SHA nuevo, ~1 min de reintentos por arranque en frio.
- Si falla la migracion, sigue la API vieja; si falla `run deploy`, base migrada + API vieja (por eso migraciones compatibles con el codigo anterior).

### Autenticacion del CI: Workload Identity Federation

Sin claves JSON en GitHub; solo 4 variables no secretas (`GCP_PROJECT`, `GCP_REGION`, `WIF_PROVIDER`, `DEPLOYER_SA`).

- GitHub emite un token OIDC -> el STS de GCP lo valida contra el **provider** `ulm-core` del pool `github` -> token de la SA `ulm-deployer` (1 h).
- **Doble filtro**: condicion del provider `assertion.repository=='dario10101/ulm-core' && assertion.ref=='refs/heads/main'` (se usa `ref`, no `sub`, que cambia con *environments*) + binding `workloadIdentityUser` solo para ese repo.
- `ulm-deployer` (minimo privilegio): `artifactregistry.writer` (repo `ulm`), `run.developer` (proyecto), `iam.serviceAccountUser` (solo sobre `ulm-core-runtime`). No lee secretos ni toca Neon: las migraciones corren como `ulm-core-runtime`.
- El workflow necesita `permissions: id-token: write`.

### Rollback de la API

```powershell
gcloud run revisions list --service=ulm-core --region=us-east1
gcloud run services update-traffic ulm-core --region=us-east1 --to-revisions=<revision-anterior>=100
```

Sin rebuild. Con trafico fijado un deploy nuevo no lo mueve: volver con `--to-latest`. La base no tiene rollback.

### Limpieza de Artifact Registry (fase 7, aplicada en dry run)

- Cada imagen ~80 MB; capa gratis 0,5 GB. Politica `ulm-infra/prod/ar-cleanup.json`: **conservar las 2 mas recientes** (`Keep` gana a `Delete`), borrar el resto (`tagState: ANY`).
- 2 y no 1: la imagen en servicio no se puede borrar (con `min-instances=0` cada arranque en frio la baja de nuevo) y la anterior es el rollback rapido.
- Politica del registry y no borrado desde el CI: evita darle permiso de borrado a `ulm-deployer`.
- **Regla**: despues de un rollback, arreglar y volver a `--to-latest`; desplegar dos veces con trafico fijado borraria la imagen fijada (escrita en el README de `ulm-infra`).
- Builds manuales con `--provenance=false --sbom=false` (Docker Desktop sube indice + 2 manifiestos y la politica cuenta versiones). Container Scanning verificada apagada.

## Siguientes pasos

1. **Fase 7**: revisar el dry run en *Logs Explorer* (filtrar `artifactregistry`, debe listar solo versiones viejas), activar con `gcloud artifacts repositories set-cleanup-policies ulm --location=us-east1 --policy=prod/ar-cleanup.json --no-dry-run` y al dia siguiente verificar que quedan 2 versiones y la app arranca en frio.
2. **Fase 8, backups**: `pg_dump` diario de Neon a un bucket privado de Cloud Storage (`us-east1`) con retencion; probar un restore. Nunca como artefacto de GitHub Actions (`ulm-core` es publico).
3. Antes de los 90 dias del trial de GCP: activar la cuenta paga y un presupuesto con alerta de 5 USD.
4. Pendientes menores:
   - `blog.getulm.app`: redirect o deteccion del subdominio en el router.
   - El front se publica aunque falle su CI; si molesta, `wrangler deploy` desde el CI tras los checks.
   - `*.run.app` accesible directo (sin cookie da 401); opcional: header secreto del proxy.
   - CSP completa (T9): inventariar antes los origenes de imagenes del English.
   - Subir Node 20 (sin soporte) a 22/24 en local, CI y `NODE_VERSION` del Worker.
   - `ulm-repository` sin remoto (T2). No guardar nada sensible en `ulm-core` (publico).
