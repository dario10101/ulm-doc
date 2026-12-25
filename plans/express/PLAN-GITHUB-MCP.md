# PLAN-GITHUB-MCP - Conectar Claude Code al MCP server de GitHub (global)

Estado: pendiente

Objetivo: usar el MCP server oficial de GitHub desde cualquier proyecto de la maquina y, de paso, entender como funciona MCP.

## Conceptos clave

| Concepto | Que es |
|---|---|
| **MCP** (Model Context Protocol) | Protocolo abierto para que un LLM use herramientas externas. Mensajes **JSON-RPC 2.0**. |
| **Host / Client / Server** | Host = app (Claude Code). Client = conexion 1:1 que el host abre por cada server. Server = proceso/servicio que expone capacidades. |
| **Primitivas** | `tools` (acciones que el modelo invoca), `resources` (datos de lectura), `prompts` (plantillas). GitHub expone sobre todo tools. |
| **Transportes** | `stdio`: el host lanza el server como proceso local y habla por stdin/stdout. `http` (Streamable HTTP): server remoto por URL. |
| **Ciclo de vida** | `initialize` (negocian version y capacidades) -> `tools/list` -> `tools/call`. Tu server de prueba tendra que implementar esto mismo. |
| **Scope en Claude Code** | `local` (default: solo este proyecto, en `~/.claude.json`), `project` (`.mcp.json` en el repo, se comparte por git), `user` (todos tus proyectos, en `~/.claude.json`). **Para "cualquier proyecto" -> `user`.** |

## Paso a paso

### 1. Crear un token (PAT)

GitHub -> Settings -> Developer settings -> Personal access tokens -> **Fine-grained**.
- Repos: solo los que quieras exponer.
- Expiracion corta (30-90 dias).

| Permiso | Perfil A: lectura (empezar aqui) | Perfil B: escritura (PRs, ramas, commits) |
|---|---|---|
| `Metadata` | Read (obligatorio) | Read (obligatorio) |
| `Contents` | Read | **Read and write** (crear ramas, commits via API) |
| `Pull requests` | Read | **Read and write** (crear/comentar PRs) |
| `Issues` | Read | Read and write |

Ademas del token, el **server** tiene su propio modo solo lectura (config del server, no de GitHub): en el remoto es el header HTTP `-H "X-MCP-Readonly: true"` en el `claude mcp add` (paso 2); en el local es el flag `--read-only` del comando docker (paso 2b). Perfil A: activarlo. Perfil B: no ponerlo, o el server oculta las tools de escritura aunque el token pueda escribir.

Por que fine-grained: principio de minimo privilegio. El modelo actua con los permisos del token; si el token puede borrar repos, el agente tambien.

Notas del perfil B:
- El MCP **no hace `git push`** de tu repo local: crea commits directo en el remoto via API (`create_branch`, `push_files`, `create_or_update_file`, `create_pull_request`). El push de cambios locales lo hace git con tus credenciales.
- El token limita por **repo, no por rama**: con `Contents: write` puede escribir en cualquier rama, incluida `main`. Para protegerla: repo -> Settings -> Rules -> **ruleset** (o branch protection) sobre `main` exigiendo PR. Asi el agente solo puede proponer cambios, no mergearlos directo.
- Se pueden registrar ambos a la vez con nombres distintos (`github` read-only y `github-write`) y usar el de escritura solo cuando haga falta.

### 2. Registrar el server remoto (opcion recomendada)

GitHub aloja el server en `https://api.githubcopilot.com/mcp/` (no necesitas Docker ni Node).

```powershell
claude mcp add --transport http --scope user github https://api.githubcopilot.com/mcp/ -H "Authorization: Bearer <TU_PAT>"
```

- El token queda en `~/.claude.json` (fuera de tus repos, no se commitea).
- Modo solo lectura (recomendado para empezar): agregar `-H "X-MCP-Readonly: true"`.
- Limitar herramientas (menos tools = menos contexto consumido): `-H "X-MCP-Toolsets: repos,issues,pull_requests"`.

### 2b. Alternativa local (stdio + Docker)

Util para ver un server stdio real, como sera el tuyo.

```powershell
claude mcp add --scope user github-local -e GITHUB_PERSONAL_ACCESS_TOKEN=<TU_PAT> -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN ghcr.io/github/github-mcp-server
```

- `-i` es obligatorio: stdio necesita stdin abierto.
- Todo lo que va despues de `--` es el comando que Claude Code ejecuta para lanzar el server.
- Flags del server: `--read-only`, `--toolsets repos,issues`.

### 3. Verificar

```powershell
claude mcp list          # estado de conexion de cada server
claude mcp get github    # detalle y scope
```

Dentro de una sesion: `/mcp` muestra servers, estado y tools. Probar desde otro proyecto (no ulm) con un prompt tipo: *"lista mis issues abiertos en <owner>/<repo>"*.

Las tools aparecen como `mcp__github__<tool>` (ej. `mcp__github__list_issues`). Claude Code pide permiso la primera vez que usa cada una.

### 4. Quitar / rotar

```powershell
claude mcp remove github --scope user
```

Rotar token = revocarlo en GitHub + `remove` + `add` con el nuevo.

## Para aprender (antes de crear tu server)

- **MCP Inspector**: UI para hablar con un server a mano y ver el JSON-RPC crudo.
  ```powershell
  npx @modelcontextprotocol/inspector docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN=<TU_PAT> ghcr.io/github/github-mcp-server
  ```
  Mirar: respuesta de `initialize`, el JSON Schema de cada tool en `tools/list`, y que devuelve un `tools/call`.
- La **descripcion y el schema** de cada tool es lo que el modelo lee para decidir cuando usarla: es la parte mas importante de diseñar un server.
- SDKs oficiales: `@modelcontextprotocol/sdk` (TS) y `mcp` (Python, con `FastMCP`). Un server minimo stdio son ~20 lineas.

## Datos utiles / trampas

- **Coste en contexto**: cada tool registrada ocupa tokens en cada request. El server de GitHub trae muchas; usar toolsets.
- **Prompt injection**: contenido de issues/PRs ajenos puede contener instrucciones. Con escritura habilitada es un riesgo real; por eso empezar en read-only.
- **Windows + npx (stdio)**: si un server se lanza con `npx`, usar `-- cmd /c npx ...`; sin `cmd /c` falla al no encontrar el ejecutable.
- **OAuth**: el server remoto tambien soporta OAuth, pero depende del cliente; con PAT es lo mas directo en Claude Code.
- Precedencia si hay mismo nombre en varios scopes: `local` > `project` > `user`.

## Referencias

- Server oficial: https://github.com/github/github-mcp-server
- Spec MCP: https://modelcontextprotocol.io
- MCP en Claude Code: https://docs.claude.com/en/docs/claude-code/mcp
