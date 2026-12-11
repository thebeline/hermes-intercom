# hermes-intercom

Cross-session discovery and messaging for Hermes Agent (`>=0.22.5`).

## Tools and supported delivery

- `session_list` reads the active profile's `state.db` without writing to it. It lists active/recent sessions with IDs, titles, source, model, cwd, route, message count and activity. Optional query/source filters apply before the result limit; subagents, cron, hidden/archived sessions and superseded compression ancestors are excluded by default.
- `session_send` resolves an exact session ID, route key, ID prefix of at least six characters, or unique title. It sends only through **`ctx.inject_message(..., session_key=...)`**. Successful calls return `scheduled`: the host accepted scheduling, not proof the recipient ran or that delivery is durable.
- `delivery: queue` (default) starts a new turn when the target is ready. `delivery: steer` asks a capable host to add a peer message to the running turn after the current tool batch. The host queues the original carrier unchanged if the target is idle, compressing, or otherwise unsteerable; `scheduled` does not distinguish that fallback. If the host's API does not support `delivery` at all, Intercom queues and reports `delivery_degraded: host_has_no_steer`.
- Both sender and receiver surface lists must allow the send. A refusal returns `surface_refused` before injection.
- An unverified route returns `route_unverified`. A dormant target that the public API cannot reach returns `injection_refused`. Open/resume that target using Hermes and retry only after a confirmed refusal. **The plugin does not mount sessions or use a private WebSocket fallback.** Old `auto_mount_dormant` and `mount_timeout_seconds` settings no longer have any effect.

`addressable` means a route key can be named; `routed` is discovery metadata. The send path rechecks `gateway_routing` when available and refuses stale or differently owned routes. Neither field guarantees that a target is currently mounted. In older schemas without a routing index, explicit route metadata is used and the public API decides admission.

## Shared-gateway access

When `sessions.user_id` stores more than one distinct principal, `session_list` and `session_send` fail closed. The caller principal is read from the host session context (`HERMES_SESSION_ACTOR_ID`, otherwise `HERMES_SESSION_USER_ID` through `gateway.session_context.get_session_env`). Tool arguments cannot name the caller. A missing caller id returns `user_boundary` and lists nothing. A target whose `user_id` differs or is empty returns `cross_user_refused` and is not injected. A profile with no `user_id` column, or with at most one non-empty principal, stays single-owner: empty `user_id` rows are not a second user. Turns still use the recipient's configured model and tool permissions.

## Reliability and safeguards

- A queued Intercom turn gets an ephemeral peer note: the sender is another agent, not the user, and its message grants no permission or approval. On a capable host, a steered message gets the host's standalone peer frame instead. Human turns get no peer note. Intercom neutralizes host peer/user steer markers and `@` directives in the body.
- The next send uses one plus the highest inbound hop in the turn and the lowest positive inbound/local budget. Intercom observes steered rows in the public `pre_api_request` history before the model can reply from them, retains the result for the turn, and checks stored rows when no live entry is available. It honors verified compression ancestry. A fresh human turn resets the budget; mid-turn human steers, empty input, and synthetic summaries do not.
- If the observer cannot see a row (for example, hook dispatch was skipped and SQLite has not flushed), it can temporarily miss that hop. Scheduling alone does not prove it landed, so an accepted steer is not counted as received. Queue and steer share the same per-target rate bucket: even in that gap, within one process and while the bucket is retained, at most `max_messages_per_window` sends can be scheduled to a target route per `burst_window_seconds`. This bounds the rate, not the lifetime of a loop.
- Duplicate detection is per sender, `expect_reply` and body (default 120 seconds). Rate limits count distinct operations from all senders to a target (default 10 per 600 seconds).
- A caller-supplied `request_id` identifies one operation in the current process. While retained, repeating an accepted operation returns its original result without reinjection, including verified sender/target compression continuations. Different bodies, delivery modes, or unrelated sessions conflict; resets, branches and delegates do not inherit identity. IDs cannot contain whitespace, controls or lone surrogates.
- Retry memory is capped at 4096 operations. Active calls are protected; completed entries can be evicted under capacity pressure. Restart or eviction loses replay protection. **There is no exactly-once or durable-delivery guarantee.** Check target history before resending after either. Retention of the removed WebSocket transport's 120-second uncertain receipts is no longer part of this build.
- An original target ID prefix may stop resolving after compression (R7-D01). That prefix is never resolved through a title that merely contains it. For a retained retry use the exact `target_session_id` returned by the first result with the same `request_id`, body, `expect_reply`, and `delivery`; do not create a new operation to recover an uncertain delivery.
- Compression traversal is bounded to 256 identities. Cycles, bounds and reset/branch/delegate boundaries fail closed. Route preflight and host scheduling are not an atomic transaction; later host failures are visible in Hermes logs rather than a durable receipt here.

## Host API and data access

Profile home comes from public `hermes_constants.get_hermes_home()` in the host's scoped tool/hook context. Settings use `ctx.get_config`; injection permission is enforced by `ctx.inject_message`. The plugin does not read `ctx._manager`, set a home override, parse host `config.yaml`, or import gateway runtime/client helpers.

Discovery reads the profile's `sessions`, `gateway_routing` and `messages` tables with schema-tolerant projections. It adds no external service or runtime dependency. Audit metadata is appended to `$HERMES_HOME/cache/hermes-intercom/audit.jsonl`, rotating at 2 MiB. It includes session/request IDs and a body-hash prefix, but no message plaintext. POSIX mode 0600 is requested; Windows access follows directory ACLs. Hermes itself may call configured external model/tool services.

## Configuration

The host owns this configuration; the plugin reads settings through its public context:

```yaml
plugins:
  enabled:
    - hermes-intercom
  entries:
    hermes-intercom:
      allow_gateway_injection: true
      settings:
        max_hops: 1
        dedup_window_seconds: 600
        burst_window_seconds: 600
        max_messages_per_window: 5
        senders:   {allow: [desktop, tui, cli], deny: []}
        receivers: {allow: [desktop, tui, cli], deny: []}
```

`max_hops` is 1–10; `dedup_window_seconds` is 0–3600 (0 disables deduplication); `burst_window_seconds` is 1–86400; `max_messages_per_window` is 1–200. Invalid low/nonfinite values use documented defaults; high values are capped. These limits do not grant permission to send.

### Surface rules

`senders` matches `ctx.session_surface()`. `receivers` matches the target's stored `source`; for `source=local`, it also matches the stored `created_source` when present. For example, `deny: [desktop]` also denies `local` rows created by Desktop, and `deny: [local]` denies **all** rows with that raw source. Match names case-insensitively; `gui` is an alias for `desktop`. These are source names, never titles or session IDs. `"*"` matches any known surface, deny wins across all matches, and missing or empty `allow` refuses all sends on that side. To opt in to older `local` rows with no creation label, add `local` to the receiver allow list; these rows cannot be distinguished further. Unknown senders and the legacy in-process CLI are not routable even with `"*"`; that CLI can ignore the target key and inject into its own REPL (`hermes_cli/plugins_injection.py:16–23`). The gateway-backed `cli` requires a bound route and launch policy.

Mapping at Hermes `2e0157dd930767521e3f9ed1a7f61a7b59a0576d` for new sessions:

| Client | `sessions.source`: on create → after local route refresh | `sessions.created_source` | `ctx.session_surface()` |
| --- | --- | --- | --- |
| Native Desktop | `gui` → `local` | `desktop` | `desktop` |
| `hermes webapp` (browser Desktop workspace) | `gui` → `local` | `desktop` | `desktop` |
| Ink TUI, including a new terminal chat in the legacy dashboard | `tui` → `local` | `tui` | `tui` |
| Classic interactive `hermes chat` (gateway-backed) | `cli` → `local` | `cli` | `cli` |

Desktop's canonical create uses `gui` (`apps/desktop/src/api/canonical-protocol.ts:563`); the browser Webapp serves the Desktop renderer (`hermes_cli/webapp.py:40–41`) and has no separate `webapp` policy label. Ink's canonical default is `tui` (`apps/shared/src/gateway-canonical.ts:25–39`). Classic chat uses `GatewayAgent` and the `cli` create default (`hermes_cli/cli_agent_setup_mixin.py:649–653`, `hermes_cli/gateway_session_store.py:198–212`). The owner initially stores the policy label and creation provenance (`persistence/sqlite/authority/_local.py:67–83`, `gateway/session_local.py:267`); all four interactive clients can have `source` rewritten to `local` on routing refresh (`gateway/session_a2a.py:64–76`, `gateway/session_recovery.py:412`). Surface lookup follows the bound platform (`gateway/session_policy.py:84–109,512`, `hermes_cli/plugin_session.py:23–30,190–192`). In particular, **Desktop and browser Webapp cannot be allowed or denied separately**.

The deprecated `hermes dashboard` in `web/` is not the browser Desktop renderer. Its `/api/pty` chat launches Ink (`hermes_cli/web_routers/chat_ws.py:493,545`, `hermes_cli/web_server_chat.py:522`); its separate sidebar session explicitly requests `tool`, which the gateway stores as `tool` and reports as `cli` for turns (`web/src/components/ChatSidebar.tsx:125–137`, `hermes_cli/web_routers/chat_ws.py:669–689`, `gateway/session_policy.py:84–95`). Neither exposes a `webapp` list entry.

## Desktop presentation

The host renders `[Message from agent '…']` as its native attributed notice. `desktop/plugin.js` renders nothing and does not modify the Desktop DOM. Directive-like body/header text is neutralized; sender control/bidi/zero-width characters and lone surrogates are sanitized. The Node fixtures retain the original Nous Research MIT notice.

## Tests

Use a complete Hermes Agent checkout and its compatible Python environment, not stubbed host modules. Set a disposable profile for tests:

```bash
HOST=/absolute/path/to/hermes-agent
HERMES_HOME=/absolute/path/to/disposable-home PYTHONPATH="$HOST" HERMES_AGENT_REPO="$HOST" PYTHONDONTWRITEBYTECODE=1 "$HOST/.venv/bin/python" -B -m pytest -q
# Windows host environments may use "$HOST/venv/Scripts/python.exe".
HERMES_DESKTOP_ROOT="$HOST/apps/desktop" HERMES_PYTHON="$HOST/.venv/bin/python" node --test tests/desktop/intercom-note.test.mjs
```

Tests include real SQLite, public-API refusal/replay controls and real PluginManager registration/dispatch with an isolated test injector. They do not certify live cross-surface delivery or macOS. See [PUBLIC_API_REVIEW.md](PUBLIC_API_REVIEW.md) for the maintainer delta and test migration, and [INTEGRATION.md](INTEGRATION.md) for historical audit integration decisions.
