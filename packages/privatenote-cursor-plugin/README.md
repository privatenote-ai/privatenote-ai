# PrivateNote for Cursor

Local encrypted secret and file handoffs using `privatenote-mcp@0.5.0`. Requires Node.js 20.19+ and an MCP host with form elicitation. This package is prepared for marketplace submission; no public marketplace acceptance is implied.

1. Give the agent a local path, never the secret contents. Ask it to call `create_private_note` without reading the file with other tools.
2. Review and accept the host approval for the exact file, expiry and destination. The local process rechecks the approved bytes and encrypts before upload. If the server returns a pending preview, use `confirm_private_note` with its confirmation ID.

Pasting a secret into chat exposes plaintext before encryption. The path-based workflow keeps file plaintext in the local process, but returns a sensitive bearer URL to the agent. Do not open that URL to check delivery; use sender Activity instead. One-shot mode stays disabled.

See the [MCP README](../privatenote-mcp/) for allowed folders, account requirements, configuration and security boundaries. Use local stdio execution; a hosted proxy cannot access the sender's local files under this model.
