# privatenote-mcp

A local [Model Context Protocol](https://modelcontextprotocol.io/) server for encrypted secret and file handoffs from Cursor, VS Code, Codex and other MCP clients. **Give the agent a file path; keep the secret out of chat.**

## Two-step secret handoff

1. **Prepare from a local path.** Ask the agent to call `create_private_note` with `contentFilePath` (or `filePath` / `filePaths` for attachments). The local process hashes the files and prepares the exact bytes, expiry, access controls and optional delivery destination for review. The agent must not read the file with another tool first.
2. **Approve, then encrypt.** Review the MCP host's approval dialog and accept. The local process rechecks the approved files, encrypts them with AES-256-GCM and uploads ciphertext. If the host returns a pending preview, the agent calls `confirm_private_note` with its `confirmationId` to request that approval. A changed file requires a new preview.

These are two user-visible stages; a host with form elicitation may complete both during `create_private_note`. Hosts without form elicitation refuse creation by default. Keep `PRIVATENOTE_MCP_ALLOW_ONE_SHOT` unset for interactive use.

| Workflow | What enters the model context? |
| --- | --- |
| Paste a secret into chat, then ask for encryption | The plaintext is already in chat before encryption starts. Encrypting later cannot undo that exposure. |
| PrivateNote path-based handoff | File paths, approval metadata and the returned encrypted link; plaintext file bytes stay in the local MCP process when the agent follows the path-only workflow. |

**The returned link is still sensitive.** `secureUrl` includes the decryption key in its URL fragment and is visible to the agent. Anyone with the complete link may be able to open the note. PrivateNote does not remove secrets already pasted into chat or prevent a separate tool from reading a file.

**Agent = orchestration. This process = secret handling. You = approval of the exact bytes and destination. Slack / Discord / Teams / email / WhatsApp = delivery.**

## Prepared release 0.5.2

The next server release includes the newer approval summaries: important file/destination/access facts first, exact source paths below, and one approval paragraph. It also adds Registry identity and setup documentation. It is not yet published; the installation commands below continue to use npm 0.5.0.

## Published version 0.5.0

> Installation below uses the published npm package 0.5.0. This public repository still contains older MCP source; its source build is not equivalent to npm 0.5.0. Use the pinned npm command for the documented two-step workflow.

This version adds plan-aware limits, exact view counts, scheduled reveal, receipt confirmation, country/IP controls, attachment permissions, encrypted upload recovery and direct Slack delivery. The browser Slack bridge and new history/usage APIs require the matching backend rollout; npm publication does not deploy the PrivateNote API.

## How it works

```
Cursor agent  →  privatenote-mcp (local)  →  PrivateNote API
                      ↓ AES-256-GCM encrypt
                ciphertext + IV + AAD       (no plaintext, no key)
                ← ← ← ← ← ← ← ← ← ← note ID
  secureUrl = https://privatenote.ai/note/{id}#{decryption-key}
                                               ↑
                                 key in fragment only — server never sees it
```

The agent should pass **local file paths**, not file bytes. `create_private_note` **prepares** a note: it canonicalizes paths, hashes file bytes, and returns a preview, not a URL. After you approve, `confirm_private_note({ confirmationId })` re-opens that same file, verifies device/inode/size/SHA-256, and encrypts those bytes. Do not open those files with other tools first.

Confirmation authorizes **exact bytes + exact PrivateNote options + exact destination**. If the file changed, the token is consumed and the agent must start a new preview.

Accept on the MCP host approval dialog is required before creating any link. A chat message or a tool call alone cannot approve creation. Hosts without form elicitation refuse creation; use a host that supports it. Administrator-enabled one-shot mode remains the explicit automation exception below.

`secureUrl` is a bearer capability (possession may unlock the note). This MCP host returns it in the tool result, so the agent can observe it even though it cannot observe plaintext file contents. It is redacted from logs and errors.

Do **not** set `PRIVATENOTE_MCP_ALLOW_ONE_SHOT` on a host that can also send email, Slack, Discord, WhatsApp, or files. One-shot skips your preview of the exact bytes and destination. Path allowlisting is not a substitute. See [One-shot (privileged exception)](#one-shot-privileged-exception).

Paths are constrained: by default only files under the current working directory (usually the workspace) can be encrypted. Set `PRIVATENOTE_MCP_ALLOWED_ROOTS` to add directories. Credential locations (`~/.ssh`, `~/.aws`, `~/.gnupg`, cloud/Kubernetes/Docker config, the MCP session file) are **always blocked**, even if you allow `$HOME` or `/`.

The decryption key is generated locally and embedded **only** in the URL fragment. Browsers never send fragments to servers. The PrivateNote API stores only an encrypted blob.

## Install in Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "privatenote": {
      "command": "npx",
      "args": ["-y", "privatenote-mcp"]
    }
  }
}
```

Restart Cursor. The server downloads and caches automatically — no manual install needed.

If Cursor started this server with cwd set to your home directory or `/`, file tools refuse every path until you set `PRIVATENOTE_MCP_ALLOWED_ROOTS` to the folders you actually want to share from (colon-separated on macOS/Linux, semicolon-separated on Windows). Credential directories stay blocked even if you allow `$HOME` or `/`.

## Install in VS Code

[Install the local MCP server in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522privatenote%2522%252C%2522type%2522%253A%2522stdio%2522%252C%2522command%2522%253A%2522npx%2522%252C%2522args%2522%253A%255B%2522-y%2522%252C%2522privatenote-mcp%25400.5.0%2522%255D%257D) (review the configuration in your editor).

Use Node.js 20.19 or newer. Add this to `.vscode/mcp.json` (VS Code uses `servers`, while Cursor uses `mcpServers`):

```json
{
  "servers": {
    "privatenote": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "privatenote-mcp@0.5.0"]
    }
  }
}
```

Start the server from the editor's MCP controls and enable agent tools. Creation requires a client that supports MCP form elicitation. Use the same path-only workflow and host approval described above. If the server starts outside your project, configure `PRIVATENOTE_MCP_ALLOWED_ROOTS` explicitly.

The [PrivateNote VS Code extension](https://marketplace.visualstudio.com/items?itemName=PrivateNote.privatenote-vscode) is a separate selection-based sharing tool; installing it alone does not install this MCP server.

## Usage

Once connected, ask for a **path-based** handoff (private-first). Do not paste the secret into the prompt if a file exists:

> *"Send Mark the database password from /absolute/path/secrets/db-password.txt over WhatsApp. Make it read-once and expire it tomorrow. Don't read the file into the chat."*

The agent calls `create_private_note` with `contentFilePath`. Accept on the host dialog creates the link. If a pending confirmation is returned, `confirm_private_note` requests the same host approval:

```json
{
  "status": "created",
  "noteId": "550e8400-…",
  "secureUrl": "https://privatenote.ai/note/550e8400-…#abc123…",
  "expiresAt": "2026-05-20T14:00:00.000Z",
  "burnAfterReading": true,
  "sendAuthorized": false
}
```

Share the `secureUrl` with whoever needs to read it. It self-destructs after the first view.

To attach files or wrap with a passphrase, sign in first, then pass `filePath` / `filePaths` / `passwordFilePath`. Send any passphrase separately from the link.

> *"Sign in to PrivateNote, then attach /absolute/path/contract.pdf and /absolute/path/nda.pdf. Protect them with the password in /absolute/path/client-password.txt. Don't expose the files or password to the model."*

## Tools

### `sign_in` / `whoami` / `sign_out`

Browser approve sign-in. The first `sign_in` opens the approval page on this machine. The device code and approval URL stay in the MCP process; they are not returned to the agent. After the user clicks Approve, call `sign_in` again with no arguments. A plugin session is stored at `~/.config/privatenote/mcp-session.json` and sent as `Authorization: Bearer`. It does **not** replace your website cookie session.

Signed-in **Business** notes apply your account reveal branding (logo, colors, sender). The API snapshots it from the account; the model never supplies branding assets. Unsigned notes stay unbranded.

### `create_private_note`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `content` | string | — | LAST RESORT text. Prefer `contentFilePath`. |
| `contentFilePath` | string | — | UTF-8 file whose contents become the note body. Workspace / `PRIVATENOTE_MCP_ALLOWED_ROOTS` only. Do not read it first. |
| `expiresIn` | `5m` \| `10m` \| `15m` \| `30m` \| `1h` \| `2h` \| `8h` \| `24h` \| `1d` \| `3d` \| `7d` \| `14d` \| `15d` \| `30d` | `24h` | Lifetime (`24h` = `1d`). Server plan caps still apply. |
| `maxReads` | integer | `1` | Exact plan-supported view count: 1, 2, 3, 5, 10, or 0 (unlimited until expiry). Omit `burnAfterReading` when using this. |
| `burnAfterReading` | boolean | `true` | Destroy after first view |
| `title` | string | — | Optional title prepended before encryption |
| `filePath` | string | — | One local file to attach (`sign_in` required). Same path allowlist. Do not read it first. |
| `filePaths` | string[] | — | Additional files to attach (`sign_in` required, max 20) |
| `passwordFilePath` | string | — | UTF-8 file with the reveal passphrase (Argon2id wrap). Same path allowlist. Prefer this over `password`. |
| `password` | string | — | LAST RESORT passphrase. Send it separately from the link. |
| `requireRecipientVerification` | boolean | — | Reader must verify `recipientEmail` before unlock (`sign_in`, paid). Does not send mail. |
| `recipientEmail` | string | — | Email for the verification gate (not a secret) |
| `notifyOnOpen` | boolean | — | Email your account when opened (`sign_in`, verified sender email) |
| `opensAt` | string | — | Scheduled reveal, ISO datetime with timezone, before expiry (Starter/Business). |
| `requireReceiptAck` | boolean | `false` | Recipient can confirm receipt after decryption (Starter/Business). |
| `receiptAckStatement` | string | — | Business custom receipt wording, at most 180 characters. |
| `unopenedReminderHours` | integer | — | Business unopened reminder: 24, 48, or 72 hours. |
| `accessPolicy` | object | — | Version 1 country allow/block rules and public IP/CIDR allowlist; plan-gated like the web app. |
| `attachmentPermission` | `download` or `view-only` | `download` | Business view-only hides the normal download action; it cannot prevent capture. |
| `fileAccessWindowSeconds` | integer | `3600` | File availability after reveal: 900, 1800 (legacy), 3600, 14400, or 86400 seconds, within the plan cap. |
| `label` | string | — | Private label kept only in this MCP process; never uploaded and lost on restart. |
| `emailReference` | string | — | Readable reference for open-alert emails (requires `notifyOnOpen`). Stored by PrivateNote. |
| `deliverViaMcp` | boolean | `false` | Post directly to the connected Slack conversation after host approval. Requires `sendChannel=slack`. |
| `sendMessage` | string | — | Native Slack caption, at most 500 characters, included in approval. |
| `slackThreadTs` | string | — | Native Slack thread timestamp, included in approval. |
| `sendChannel` | `email` \| `slack` \| `discord` \| `teams` \| `whatsapp` | — | Bound with `sendRecipient` at preview. Required to authorize delivery. |
| `sendRecipient` | string | — | Exact destination for `sendChannel`. Confirm cannot change it. |

### `confirm_private_note`

Requests host approval of the preview and creates the encrypted link only after Accept. Does nothing without a valid `confirmationId` from `create_private_note`. Tokens are cryptographically random (`cnfg_…`), single-use, expire after 5 minutes, and are consumed as soon as confirm starts — even if hashing or upload later fails.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `confirmationId` | string | — | Id from the pending preview. Do not resupply path, recipient, channel, expiry, or destruction options. |

### `list_sent_notes` / `revoke_sent_note`

Requires `sign_in` and a paid plan. List recent sent notes as **events** (id, status, `openedAt`) — not contents. Revoke an **unopened** note so the link no longer works. Poll `list_sent_notes` after delivery to see if the recipient opened the link. `notifyOnOpen` also emails the signed-in account; there is no push webhook into the agent.

### `get_account_limits`

Returns effective features, allowed view counts, note/file/expiry limits, current reserved storage and monthly transfer usage. Unknown accounting remains `null`. Monthly transfer usage counts started upload reservations, matching API enforcement, and resets at the UTC month boundary. Business team members use the shared account allowance; the API still enforces individual member controls. Paid text limits apply to both `content` and `contentFilePath`; all checks run again before creation and fail if the signed-in account changes.

### `get_sent_note` and filtered history

`get_sent_note({ noteId })` reads sender-owned status, open count, download time and receipt confirmation without opening the recipient link. `list_sent_notes` accepts `paginate: true`, `cursor`, `status`, and an exact readable `emailReference` filter. Status filters are `unopened`, `opened`, `receipt_confirmed`, `attachment_downloaded`, `revoked`, `expired`, and `burned`. Both features require the updated API and paid Activity access. Unfiltered listing remains compatible with the older API. Private process labels and readable email references are returned separately.

### Large files and upload recovery

Attachment previews hash in 4 MiB chunks. After approval, encryption rechecks the approved file identity and SHA-256 while writing ciphertext to a private local transfer directory. Attachment ciphertext is spooled; a separate private JSON manifest holds the encrypted note payload and secret recovery credentials. Plaintext attachments are not copied to disk or retained as whole-file buffers. The manifest contains the access capability and upload grant and is private (directory 0700, files 0600 on POSIX); those paths are blocked from note/file inputs. Temporary ciphertext is removed after success. Up to five pending jobs are retained for 30 minutes and cleaned on later use.

Hosts requesting MCP progress receive hashing, encryption, upload and finalization updates. `list_transfers` discovers interrupted jobs. Use `get_transfer_status({ transferId })`, `resume_transfer({ transferId })`, or `cancel_transfer({ transferId })`. Resume reuses the already encrypted approved bytes, skips completed files, and requires the original API/session. Cancellation discards local recovery data; remote reservations expire through normal API cleanup and started transfers still count against the monthly allowance.

A lost final creation response is **uncertain**, never silently retried. Sender-owned status can reconcile it on the updated API with Activity access; otherwise check Activity manually. Recovery returns `sendAuthorized: false`: request fresh destination approval before sending. Cancelling an MCP request stops work at the next safe checkpoint and leaves completed encrypted uploads discoverable through `list_transfers`.

### Native Slack tools

1. Sign in with `sign_in`, then call `connect_slack({})`. Approve in the browser where you already use PrivateNote, using the same PrivateNote account. Choose an existing Slack workspace connection. If needed, connect Slack under Account → Integrations first, then reload the approval page.
2. Call `connect_slack({})` again to finish. Use `connect_slack({ reopen: true })` to reopen a pending approval. Approval codes, URLs, and Slack credentials stay inside the MCP process and are never returned to the model. The user grant is stored in a private local file, bound to this PrivateNote server and MCP login. Approval expires within eight hours or sooner when the browser grant expires. The bridge never exports a workspace-wide app credential.
3. Use `slack_status` and `list_slack_destinations` to obtain exact conversation IDs. Posting uses your Slack user identity. Select `types` when the grant covers only some conversation types; the listing uses Slack's `users.conversations` API and reads no message history. Reconnect in PrivateNote if a grant expires or lacks required scopes.
4. Create with `deliverViaMcp: true`, `sendChannel: "slack"`, and `sendRecipient: "C…"` (or an existing DM/group ID). Host approval binds workspace, conversation, posting identity, optional thread and caption. After encryption, only the complete secure link and that caption are sent directly to Slack; the link/key is not relayed through PrivateNote. Slack receives the access key, so conversation access is significant. Link and media unfurls are disabled.
5. The result includes a confirmed Slack message timestamp or an explicit uncertain/refused status. Never automatically repost an uncertain message. `send_private_note_to_slack` can request a new destination approval for a note created/recovered in this process without supplying its key through tool arguments. `disconnect_slack` removes the local grant and attempts to revoke only this MCP approval. Signing out through MCP or revoking that MCP login also disables the bridge. Disconnecting the corresponding Slack connection in the signed-in website removes its same-account bridge approvals.

For advanced standalone use, `connect_slack({ tokenFilePath })` still imports a user-approved Slack bot or user OAuth token from a small file in an allowed input directory, with host approval showing the verified workspace and identity. The grant needs `chat:write` and the read scopes for the conversation types you need (`channels:read`, `groups:read`, `im:read`, `mpim:read`). Do not paste it into chat or read it with another tool. Remove the temporary export file yourself after connecting. This independent token-file connection does not use PrivateNote bridge leases.

The bridge requires the matching backend routes as well as this MCP version; installing this package does not deploy the backend. Existing server feature gates still apply. For a separate frontend/API deployment, configure `PRIVATENOTE_WEB_ORIGIN` to match the backend's `PUBLIC_WEB_APP_ORIGIN`. Before each use, the MCP checks its original PrivateNote session and live bridge approval; provider grants are not globally revoked when a bridge is disconnected. Native posting always requires host approval, even with administrator one-shot creation enabled. No Slack-card removal button is added. No automatic retry is made after posting starts.

## Privacy & security

- **Local encryption only** — `AES-256-GCM` with a fresh key per note, generated on your machine
- **Key never sent to server** — lives exclusively in the URL fragment
- **Path allowlist** — only files under the workspace or `PRIVATENOTE_MCP_ALLOWED_ROOTS`; SSH keys, cloud creds, and the session file are always blocked
- **Confirm before create+send** — by default `create_private_note` returns a preview, not a URL. Host Accept authorizes sending to the destination named on that preview. A host with no approval dialog cannot create a link, including through `confirm_private_note`.
- **Business branding** — when signed in, create requests your account reveal-page branding. The API rebuilds the snapshot from the Business account (not from the model).
- **Bearer URL** — `secureUrl` is redacted from logs and errors. The current host still returns it in the tool result, so the agent can observe the capability even though it cannot observe plaintext.
- **No plaintext logged** — the server, error messages, and console output never contain your content
- **Burn after reading** — default `true`; the note is deleted after the first view
- **Requires Node 20.19+** — uses the built-in Web Crypto API (`globalThis.crypto`)

## One-shot (privileged exception)

`PRIVATENOTE_MCP_ALLOW_ONE_SHOT=1` in `mcp.json` makes `create_private_note` return `secureUrl` in one call. The flag is frozen when the MCP process starts. The agent cannot enable it as a tool argument. Changing the env later has no effect until you restart the server.

**Leave it unset** unless you run a tightly scoped automation host with **no** send tools (email, Slack, Discord, WhatsApp, or file delivery). Combined with send permissions, one-shot is a confused-deputy: the model can encrypt the wrong file and dispatch the link in one turn. Path allowlisting and deny rules still apply; they are not enough.

```json
{
  "mcpServers": {
    "privatenote": {
      "command": "npx",
      "args": ["-y", "privatenote-mcp"],
      "env": {
        "PRIVATENOTE_MCP_ALLOW_ONE_SHOT": "1"
      }
    }
  }
}
```

`sendAuthorized` is true only if that same one-shot call bound `sendChannel` and `sendRecipient`.

## Limitations

- `burnAfterReading: false` (multi-view) requires a [PrivateNote Premium](https://privatenote.ai) account
- Rate limits apply the same as browser-created notes
- File attach, recipient verification, and open notifications require a signed-in PrivateNote account (paid plan for recipient gates; sender email must be verified for `notifyOnOpen`)

## Local dev / self-hosted

API and web URLs must be HTTPS origins. HTTP is allowed only on loopback for local development. Saved logins are bound to their API origin; use a separate `PRIVATENOTE_MCP_SESSION_PATH` for each environment. Requests refuse redirects. Failed remote sign-out preserves the local session for a retry and reports an error instead of claiming success.

To point the MCP at a local PrivateNote instance:

```json
{
  "mcpServers": {
    "privatenote": {
      "command": "npx",
      "args": ["-y", "privatenote-mcp"],
      "env": {
        "PRIVATENOTE_API_BASE_URL": "http://127.0.0.1:8787",
        "PRIVATENOTE_WEB_ORIGIN": "http://localhost:5173",
        "PRIVATENOTE_MCP_ALLOWED_ROOTS": "/absolute/path/to/your/project"
      }
    }
  }
}
```

## License

MIT
