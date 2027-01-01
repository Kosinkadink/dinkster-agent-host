# Dinkster agent host

`@dinkster/agent-host` lets an external agent harness inspect and edit Dinkster
shared sessions without owning their lifecycle. It never ends or deletes a
server session. For installation and ordinary editor use, start with the
[Dinkster guide](https://github.com/Kosinkadink/Dinkster). This private
workspace package runs from source; it does not start a Dinkster engine.

**Compatibility with Dinkster 0.0.27:** You can list and create sessions,
read documents, dispatch edits and follow execution events. `document compile`,
`job submit` and `problems get` fail with `schema wire version mismatch`:
the [pinned client](SOURCE_REVISIONS.md) reads version 1 and the engine sends
version 3. The same limitation applies to these operations through MCP and
TypeScript. Connecting to a session does not establish compiler compatibility.

An agent is a delegate of its user, not a second user. Its operations use a
distinct actor id while the server applies the authenticated user's grants,
agent permission toggles, and shared-session role.

## Development

Use Node.js 26.15.1 and pnpm 10.31.0 to match CI. From the checkout root:

```sh
pnpm install --frozen-lockfile
pnpm typecheck
pnpm test
pnpm --filter @dinkster/agent-host start -- commands list
```

The last command prints the command catalog without a server. For session
operations, replace `http://127.0.0.1:3639` with your running engine's origin
and see [Authentication](#authentication). The live integration tests opt in
with `DINKSTER_AGENT_LIVE_URL`; CI runs the offline checks on Ubuntu with
a five-minute budget. The workflow grants read-only repository contents and
does not persist checkout credentials.

`@dinkster/client` and `@dinkster/core` are not published. This repository
workspace-links pinned source trees with documentation-only cleanup for them. See
[`SOURCE_REVISIONS.md`](SOURCE_REVISIONS.md) for the revisions and verification
command.

## TypeScript API

In a TypeScript workspace consumer, set `DINKSTER_SESSION_ID` to an existing
shared session. This example reads its document without submitting a job.

```ts
import { connect } from '@dinkster/agent-host'

const sessionId = process.env.DINKSTER_SESSION_ID
if (!sessionId) throw new Error('Set DINKSTER_SESSION_ID')
const session = await connect('http://127.0.0.1:3639', sessionId, {
  token: process.env.DINKSTER_AGENT_TOKEN,
  owner: 'alice',
  harness: 'my-agent',
  displayName: 'Workflow agent',
})
try {
  await session.settle()
  console.log(session.getDocument())
} finally {
  session.close()
}
```

`listSessions(baseUrl)` lists the sessions in the `shared` scope. The optional
third argument to `connect` accepts `actorId`, `displayName`, `owner`, and
`harness`. The package creates an `agent-<random suffix>` actor id when none is
provided. While connected, every handle announces that it is an agent and
refreshes that presence every two seconds until `close()`.
`proposeSetting` adds a setting proposal to that ephemeral presence and
returns its id; `withdrawProposal` removes it. Proposals never write browser
settings directly. A human participant reviews and applies them locally.

`compile(scope)` fetches the current native schema catalog and compiles the
session's acknowledged document revision through the core compiler. `submit`
compiles and submits only when no diagnostic blocks execution. Both accept a
full scope (the default) or a partial scope with explicit occurrences. The
native job connection uses the agent actor id as its `clientId`, preserving
run attribution and routing cancellation, replay, output, and value requests
to that agent's jobs.

`events({ after, jobId, waitMs })` returns normalized execution events, retained
operation Problems, and a cursor for polling or long-polling (up to 30 seconds
through MCP).
The first job-specific read replays its retained record before following live
events. `inspect(jobId)` returns the retained job, derived execution state,
and runtime Problems. `problems(jobId?)` recompiles the current document and
combines its canonical diagnostics with collaboration, operation, and optional
job Problems. Authorization refusals from event connection, submit, cancel,
inspect, outputs, and value requests retain the server status, code, and
message. An event authorization refusal is terminal for that connection rather
than an automatic reconnect loop. Direct MCP and CLI operations return these
refusals as `{ ok: false, diagnostics: [...] }`. `outputs(jobId)` returns retained descriptors;
`value(query)` preserves the native value client's structured success/refusal
union. `cancel(jobId)` targets only that actor's exact job identity.

TypeScript and MCP handles retain event cursors for their connection lifetime.
The CLI does not expose those process-local cursors: `execution events --wait`
keeps one connection open, follows until a terminal event or the wait deadline,
and returns every event and operation Problem collected during that invocation.

## MCP stdio server

Start the engine first. The MCP server requests a WebSocket ticket at startup
and exits with `fetch failed` if the engine is unreachable. After installing
dependencies, substitute the absolute package path below.
Run `tsx` via `pnpm exec` to keep script banners out of the stdio protocol:

```json
{
  "mcpServers": {
    "dinkster": {
      "command": "pnpm",
      "args": [
        "--dir", "/path/to/dinkster-agent-host/packages/agent-host",
        "exec", "tsx", "src/mcp-main.ts", "--base-url", "http://127.0.0.1:3639"
      ]
    }
  }
}
```

The server provides `sessions_list`, `session_create`, `commands_list`,
`document_get`, `command_dispatch`, `document_compile`, `job_submit`,
`job_cancel`, `job_inspect`, `execution_events`, `job_outputs`, `value_get`,
`problems_get`, `propose_setting`, and `withdraw_proposal`. Session-bound tools
take `sessionId`. It joins sessions lazily, reuses one
connection per session, and closes those connections when the server exits.
Each connection announces the OS username as its owner and `mcp` as its
harness.

## CLI

These are independent examples. Substitute a real shared session ID. The
default CLI engine listens on port 3639. The pinned example below uses a
different port.

```sh
pnpm --filter @dinkster/agent-host start -- --base-url http://127.0.0.1:3639 sessions list
pnpm --filter @dinkster/agent-host start -- --base-url http://127.0.0.1:3639 sessions create
pnpm --filter @dinkster/agent-host start -- commands list
pnpm --filter @dinkster/agent-host start -- \
  --base-url http://127.0.0.1:3639 --session SESSION_ID document get
pnpm --filter @dinkster/agent-host start -- \
  --base-url http://127.0.0.1:3639 --session SESSION_ID \
  propose-setting --setting canvas.grid.visible --value false \
  --note 'Reduce visual clutter' --hold 300
```

Run any command level with `--help` for its usage. The curated command catalog
is discovery metadata, not an allowlist: dispatch accepts every command id,
and the connected document session performs authoritative validation and
returns refusals as diagnostics.

The CLI announces `cli` as its harness. Use `--owner NAME` to override the OS
username associated with its agent presence.
Use the same explicit `--actor-id` for a submitted job and later job/value
commands; the server keys native jobs by that client id. MCP keeps one actor id
for the process automatically.
`propose-setting` keeps the connection open for `--hold` seconds, defaulting
to 300. Its proposal disappears when the command disconnects.

## Authentication

Dinkster authentication is off by default, so a local auth-off server needs no
credential. When authentication is enabled, create a delegation
from the frontend's **Connect agent** control and pass it through
`DINKSTER_AGENT_TOKEN` or `--token`. The delegation is a bearer credential and
must be kept out of source control, logs, process listings, and recorded shell
commands. Never give an agent the user's full session credential.

Delegations survive server restarts and have no default expiry. They remain
active only while the owning user has signed in recently. If that freshness
window expires or the server restarts, the host pauses discovery, joining and
pending collaboration operations, reports `user-session-required`, and probes
once every 30 seconds. The same token resumes after the user signs in; do not
mint a replacement. Revocation and permission refusals are terminal, and
revocation diagnostics identify the revoked delegation.

The CLI can exchange a private user-session file for a delegation file without
printing either credential:

```sh
pnpm --filter @dinkster/agent-host exec tsx src/main.ts \
  --base-url http://127.0.0.1:3639 login --scope shared \
  --session-token-file /private/user-session \
  --token-file /private/agent-delegation
```

The output file is created with mode 0600. Session-scoped delegations can only
access their named session and WebSocket tickets. Scope-wide delegations are
required for session discovery, session creation, and jobs.

## Pinned local end-to-end example

The recorded compatibility target is Dinkster-Frontend
`3a6648c3a7fcc07a3fc9d5bedeacb0f4c90861bf` with Dinkster
`3c8d0fe639ce10f30f61d559c8e82d9b2fc2863f`. Check both sibling repositories
at those revisions, start `dinkster-serve` on `127.0.0.1:8792`, and start the
frontend against that server. In the frontend, create or open a shared session.
Then run:

```sh
SESSION_ID="replace-with-the-shared-session-id"
pnpm --filter @dinkster/agent-host start -- \
  --base-url http://127.0.0.1:8792 --session "$SESSION_ID" \
  dispatch --command node.add \
  --params '{"graphId":"g0","type":"dinkster.int","position":{"x":100,"y":100}}'
```

The command must return an `ok` result and the new node must appear in the open
frontend session. With authentication enabled, set `DINKSTER_AGENT_TOKEN` to a
delegation before running the same command. The live integration tests use
`DINKSTER_AGENT_LIVE_URL=http://127.0.0.1:8792 pnpm test` to exercise compile,
submit, event, output, value, replay, and cancellation against the same server.

## Acknowledgements

The host uses the [Dinkster editor](https://github.com/Kosinkadink/Dinkster-Frontend)
team's client and workflow compiler, the Model Context Protocol TypeScript SDK
for stdio tools and Zod for their input schemas. Send agent integration fixes
and proposals to this repository. See the [project license](LICENSE).
