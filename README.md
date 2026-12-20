# UnitFlow M-Proto — OpenAI ChatGPT Desktop Client Adapter (10-Slot Version Cluster)

Self-contained Level-2 plugin for **OpenAI ChatGPT Desktop App** bundling `UnitFlowCore`, `mcp-unitflow`, and `unitflow-ui` with zero hardcoded host paths and **10 long-span CalVer/release slots** covering ChatGPT Classic (`classic / <26.100`) through Linux/macOS/Windows unified builds (`26.12xx`).

## 1. Choose Your Version Slot

Check your ChatGPT Desktop version and pick the matching archive from `dist/lines/` (see `dist/lines/CHATGPT-DESKTOP-COMPATIBILITY.json` and `dist/lines/SHA256SUMS.json`):

| Slot | ChatGPT Desktop Range | Anchor Build | Primary Transport | Default MCP Spec | Notes |
| :---: | :--- | :---: | :---: | :---: | :--- |
| `0` | `26.1200..26.1299` | `26.1215.41732` | `stdio` | `2025-11-25` | Live-verified Linux `.deb` (API-key mode + multi-worker `EADDRINUSE` fallback) |
| `1` | `26.1100..26.1199` | `26.1130.0` | `stdio` | `2025-11-25` | Unified Desktop + `code_mode_host` + `mcp_optional_startup_grace_ms` |
| `2` | `26.1000..26.1099` | `26.1031.0` | `stdio` | `2025-06-18` | Unified Desktop + `config.toml.example` timeout keys |
| `3` | `26.900..26.999` | `26.930.0` | `stdio` | `2025-06-18` | Unified Desktop (`26.9xx`) |
| `4` | `26.800..26.899` | `26.814.0` | `stdio` | `2025-06-18` | Linux public preview era (`26.8xx`) |
| `5` | `26.700..26.799` | `26.707.91948` | `stdio` | `2025-06-18` | Unified ChatGPT + Codex Desktop merger (`26.7xx`) |
| `6` | `26.500..26.699` | `26.620.0` | `stdio` | `2025-06-18` | Pre-merger Codex Desktop era (minimal TOML) |
| `7` | `26.300..26.499` | `26.304.0` | `stdio` | `2025-03-26` | Windows GA era (minimal TOML) |
| `8` | `26.100..26.299` | `26.202.0` | `stdio` | `2025-03-26` | Initial macOS Codex App era (minimal TOML) |
| `9` | `classic \|\| <26.100` | `classic` | `streamable-http` | `2024-11-05` | Remote HTTPS Streamable HTTP MCP (`POST /mcp`, Bearer token, `legacyTextOnly=true`, omits `config.toml.example`) |

## 2. Install & Configure

### Slots `0–8` (Local Unified ChatGPT Desktop / Codex Backend)

1. Unpack your matching slot `.tgz` (for example into `~/.codex/plugins/unitflow-mproto-chatgpt`):

```bash
mkdir -p ~/.codex/plugins/unitflow-mproto-chatgpt
tar -xzf unitflow-mproto-chatgpt-desktop-0.1.0-rc20.tgz \
  -C ~/.codex/plugins/unitflow-mproto-chatgpt --strip-components=1

node ~/.codex/plugins/unitflow-mproto-chatgpt/bin/launch-mcp-unitflow.mjs --print-compat
```

2. Apply `config.toml.example` into `~/.codex/config.toml` (replacing `<PLUGIN_DIR>` with the unpacked directory path), or import `mcp.json` / `plugin.json` in ChatGPT Desktop MCP settings.

### Slot `9` (ChatGPT Classic — Remote Streamable HTTP)

Run the bundled `mcp-unitflow` server over HTTPS (`UNITFLOW_MPROTO_MODE=http`, TLS cert/key, Bearer capability token) and point ChatGPT's remote MCP connector at `https://<your-host>:8787/mcp` (see unpacked `mcp.json`). Remote viewers accessing the Companion Web UI remain strictly read-only (`403 SETTINGS_LOOPBACK_ONLY` on Settings/mutations).

## 3. Rebuild & Verify (Maintainers)

From the repository root:

```bash
node ./scripts/pack-line.mjs --all
node ./scripts/pack-line.mjs --all --check
node ./scripts/verify-cluster.mjs
```

## Verification Scope

- **Slot 0 (`26.1215.41732`)**: Live-verified against the official OpenAI ChatGPT Desktop Linux `.deb` in clean Docker `Xvfb` (no-login API-key / custom provider mode + multi-worker `EADDRINUSE` protection + Companion Web UI).
- **Slots `1–9`**: Verified via unpacked `.tgz` manifest/config/transport assertions and live stdio MCP JSON-RPC 2.0 roundtrips (historical macOS/Windows/older-Linux ChatGPT Desktop installers are not publicly archived for automated Linux verification).
