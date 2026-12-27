# BloodLine

Three-layer cross-platform architecture under `Cranium/`:

- `Cranium/NeoCortex/` — Layer 1: 100% plain-text, mobile-safe portable brain (`.md`, `AGENTS.md`, `CONTEXT.md`, `INDEX.md`).
- `Cranium/Brainstem/` — Layer 2: Host system (`db/brain.bdb`, `auth/` OAuth, `barrier/` BloodBrain Barrier MCP/HTTP API, `server/`, and mobile-first `ui/` in black, gold, and blood red).
- `Cranium/NervousSystem/` — Layer 3: Internal multi-agentic engine (connects to `NeoCortex` through `Brainstem`).
