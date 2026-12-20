---
name: unitflow-mproto
description: Drive isolated, evidence-verified multi-role UnitFlow M-Proto software engineering workflows in ChatGPT Desktop through the self-contained local stdio MCP server, with optional unified HTTP/HTTPS Web UI Console.
---

# UnitFlow M-Proto Workflow Skill (ChatGPT Desktop)

This skill connects ChatGPT Desktop to the self-contained `unitflow-mproto` local MCP server (`vendor/mcp-unitflow` + `vendor/UnitFlowCore` + `vendor/unitflow-ui`).

## 1. Engine Modes

- **`core-unified`** (`engineMode: "core-unified"`): Full `UnitFlowCore` planning, review, routing, execution, independent audit, and durable SQLite crash recovery (`preplanning -> reviewer -> unit_router -> executor -> result_check -> COMPLETE`).
- **`adapter-standalone` + `sparse`**: Direct execution + blind-first independent audit (`executor -> result_check -> COMPLETE`) for focused bugfixes.

## 2. Step-by-Step Workflow

1. **Start or Recover (`unitflow_start`)**: Provide `workflowId`, `sourceRepoDir`, `objective`, `immutableRequirements`, `engineMode`, `defaultLeaseTtlMs: 900000`, and optional `roMountDeps` (`["node_modules"]` / `[".venv"]`). Re-calling `unitflow_start` with the same `workflowId` and `sourceRepoDir` resumes cleanly from SQLite.
2. **Claim Roles (`unitflow_next` -> `unitflow_claim`)**: Use distinct `entityId`s per role (`chatgpt_planner`, `chatgpt_reviewer`, `chatgpt_router`, `chatgpt_executor`, `chatgpt_auditor`) and pass `leaseId` + `generation` to all sandbox tools and `unitflow_role_submit`.
3. **Mutate & Test Inside Sandbox**: Use ONLY `unitflow_*` sandbox tools; run real repository tests via `unitflow_bash` AFTER the final edit and cite real `callId`s.
4. **Blind-First Audit (`result_check`)**: Inspect `unitflow_workspace_diff` and execute `unitflow_probe` before issuing `ACCEPT` or `RETURN`.
5. **Certified Export & Cleanup**: When `unitflow_status` reports `phase: "COMPLETE"` and `terminalGate.canDeliver === true`, invoke `unitflow_export` (`callerRole: "controller"`), and optionally reclaim terminal sandbox disk via `unitflow_cleanup` (`retainAuditTrail: true`).

## 3. Unified HTTP/HTTPS Web UI Companion (ChatGPT Desktop Theme)

Because ChatGPT Desktop is a GUI client without custom embedded graph canvas panes, `unitflow-mproto` provides an optional unified `unitflow-ui` Web Console (`chatgpt` theme):

- Start with `--web-ui --port 8787` (or set `UNITFLOW_MPROTO_CONTROL_PORT=8787` + `UNITFLOW_MPROTO_UI_SECRET=<your-secret>`).
- Open `http://127.0.0.1:8787/` (or `https://127.0.0.1:8787/` with `UNITFLOW_MPROTO_TLS_CERT` + `UNITFLOW_MPROTO_TLS_KEY`).
- Sign in once with the secret key to receive an `HttpOnly; SameSite=Strict` (`+ Secure` on HTTPS) `uf_ck` session cookie.
- **Loopback-Only Settings**: Settings viewing/editing and controller actions are strictly restricted to direct `127.0.0.1` / `::1` loopback connections; any remote or reverse-proxied client is enforced read-only viewer only.
