# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.iberaexperience/ibera-experience MCP server (v1.0.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `buscar_experiencias`, `detalle_experiencia`, `preparar_solicitud_reserva`, `listar_portales`, `como_llegar`, `buscar_prestadores` — the kept captured surface, 6 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `iberaguide error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
