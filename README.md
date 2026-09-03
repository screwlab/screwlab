## Vadim Buravlev

Full-stack engineer. TypeScript across the stack, and a lot of time spent on the
parts that are usually skipped: real-time data that has to age correctly, binary
formats, mobile release pipelines, and tooling around LLM agents.

Based in Thailand. Open to remote work.

### Selected work

**[traffic-th](https://github.com/screwlab/traffic-th)** — a live road map for
Thailand: checkpoints, patrols, enforcement cameras, accidents and flooding, in
four languages. One React codebase ships as a web app and as native iOS and
Android builds through Capacitor. Shipped: production backend on a VPS, iOS
build in TestFlight. 195 tests, Playwright e2e, scripted release preflight.

**[agent-hub](https://github.com/screwlab/agent-hub)** — a local control plane
for agent CLIs. One dashboard over Claude, Gemini and Codex adapters, each
normalizing its CLI into a single zod-validated event stream, so the UI never
sees a provider-specific shape and a new CLI is an adapter rather than a
rewrite. pnpm monorepo, Fastify, WebSocket streaming.

**[nexa-settlement-grid](https://github.com/screwlab/nexa-settlement-grid)** —
settling Thai PromptPay QR invoices with stablecoin liquidity. The interesting
half is the QR layer: a real EMVCo Merchant-Presented Mode parser with
CRC-16/CCITT-FALSE verification, locating the PromptPay account by application
id across the reserved tag range rather than by a fixed tag. React 18 +
TypeScript on Feature-Sliced Design.

**[goblinbeats](https://github.com/screwlab/goblinbeats)** — a marketplace for
beats and production services. Turborepo monorepo: Fastify + Zod API, Postgres
via Drizzle, S3-compatible storage, React web app.

### Stack

TypeScript · React · Node (Fastify, Express) · Python · Postgres / Drizzle ·
Capacitor · Docker · MapLibre · Three.js · Solana, EVM, TON, Cosmos · MCP

### Elsewhere

- Power BI toolchain releases: [pbix-toolchain-releases](https://github.com/screwlab/pbix-toolchain-releases)
- vadim.landskype@gmail.com
