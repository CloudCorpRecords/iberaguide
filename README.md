# iberaguide

Iberá Wetlands guide (Spanish): experiences, gateways, routes and 500+ local providers. iberaguide is a local forwarding client for the hosted MCP service at mcp.iberaexperience.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`buscar_experiencias`** — Busca en el catálogo vendible de Iberá Experience: experiencias, alojamientos, traslados y guías de los Esteros del Iberá que el prestador aceptó distribuir, y viajes de varios días armados por Iberá Experience, con su precio público y reserva por solicitud.
- **`detalle_experiencia`** — Devuelve todo lo publicado de un producto del catálogo vendible, buscado por su id: precio y vigencia, duración, horarios, temporada, capacidad, qué incluye y qué no, cancelación, punto de encuentro e idiomas, más la ficha del prestador en la app (sin teléfonos ni mails) y cómo se pide la reserva. Required: `id`.
- **`preparar_solicitud_reserva`** — Arma el mensaje de solicitud de reserva de un producto del catálogo (producto, fecha, cantidad de personas, nombre y comentario opcionales, y una referencia) y devuelve un link de WhatsApp a Iberá Experience y un mailto con ese mensaje ya escrito. Required: `id`.
- **`listar_portales`** — Devuelve los 10 portales de acceso a los Esteros del Iberá con su pueblo, qué los distingue, mejor época, alertas vigentes, entrada al parque, cuántos prestadores tiene cada uno por rubro, cuántos productos con precio hay en el catálogo y el link a su guía.
- **`como_llegar`** — Devuelve rutas, distancias y tiempos para llegar a un portal desde Buenos Aires, Corrientes, Posadas o Mercedes, con el estado del camino, las alertas del portal y los traslados con precio del catálogo que llegan a ese portal. Required: `portal`.
- **`buscar_prestadores`** — Busca en el directorio completo de la guía (más de 500 alojamientos, excursiones, guías, gastronomía, traslados, artesanos y agencias) por portal, categoría o texto.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/iberaguide mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "iberaguide": {
      "command": "npx",
      "args": ["-y", "@reneturcios/iberaguide", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/iberaguide
docker run --rm ghcr.io/cloudcorprecords/iberaguide buscar_experiencias '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
iberaguide buscar_experiencias '{}'
iberaguide detalle_experiencia '{"id":"test id"}'
iberaguide --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.iberaexperience.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so iberaguide sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `iberaguide error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 6 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
