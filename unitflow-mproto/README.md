# UnitFlow M-Proto Companion Integration for ChatGPT Desktop

> **Release Tier**: Level-2 Self-Contained Client-App Companion Bundle (built on Level-1 `mcp-unitflow`, unified `UnitFlowCore`, and `unitflow-ui`).

## Integration Modes (Depends on ChatGPT Desktop Build)

ChatGPT Desktop does not expose custom embedded graph canvas panes, and connector transport capabilities vary across Desktop builds:

1. **Local `stdio` MCP Companion (`mcp.json`)**: For Desktop builds supporting local `stdio` MCP registration, launch `bin/launch-mcp-unitflow.mjs` (default pure `stdio`, zero ports opened).
2. **Streamable HTTP / HTTPS MCP Connector (`mcp-web-ui.example.json`)**: For builds using remote MCP connectors, run `mcp-unitflow` in `remote-http-strict` mode with TLS + HMAC capability tokens (`POST /mcp`, strictly Bearer-only).
3. **Optional Unified HTTP/HTTPS Web UI Console (`chatgpt` theme)**: Pass `--web-ui --port 8787` (or set `UNITFLOW_MPROTO_CONTROL_PORT=8787`) to view the collapsible Unit Graph dock, SVG branch canvas, roles/leases, evidence matrix, and live SSE timeline in a browser:
   - **Auth**: Secret-key login (`POST /v1/auth/login`) caches an `HttpOnly; SameSite=Strict` (`+ Secure` on HTTPS) `uf_ck` session cookie.
   - **Loopback-Only Settings**: `GET/PATCH /v1/settings`, `PATCH /v1/config`, and controller actions are strictly enforced to **direct `127.0.0.1` / `::1` loopback** connections (`403 SETTINGS_LOOPBACK_ONLY` for remote or reverse-proxied clients). Non-loopback clients operate strictly as read-only viewers.

## Platform Execution Tiers

| Platform | MCP Startup & Web UI | OS Sandbox Confinement |
| :--- | :--- | :--- |
| **Linux** | Full support (`bwrap-emptyroot-netns` enabled by default) | Empty-root Linux bubblewrap + `--unshare-net` + `--cap-drop ALL` |
| **macOS** | MCP + Web UI supported | Requires Docker offline backend for OS-level network/root confinement; native shell runs in fallback mode |
| **Windows** | MCP + Web UI startup supported | Full sandboxed shell execution requires WSL2 (Linux) or Docker backend (native `/bin/bash` is unavailable) |

## Build & Verify Self-Contained Bundle

From the repository root (after installing `UnitFlowCore` runtime dependencies `acorn`, `semver`, `zod`):

```bash
node ./scripts/build-client-plugins.mjs --only chatgpt-desktop
node ./scripts/build-client-plugins.mjs --only chatgpt-desktop --check
```

Attach `instructions/SYSTEM_INSTRUCTIONS.md` (and optionally `skills/unitflow-mproto/SKILL.md` + `agents/unitflow-auditor.md`) to your ChatGPT Desktop Project Instructions.
