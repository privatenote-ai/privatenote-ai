# PrivateNote.ai

Share notes and files through end-to-end encrypted links. Content is encrypted locally before upload; PrivateNote receives ciphertext.

## Secret handoffs for AI agents

[`privatenote-mcp`](packages/privatenote-mcp/) provides a two-step local handoff:

1. Give the agent a file path and sharing options. Keep file contents out of chat and do not ask other tools to read them.
2. Review and accept the host approval. The local process verifies the exact files, encrypts them and returns a shareable link. A pending preview is confirmed with `confirm_private_note`.

Pasting a secret into chat exposes plaintext before encryption begins. The path-based workflow keeps plaintext file bytes in the local MCP process when followed correctly. The returned link includes the decryption key and is visible to the agent; treat it as a secret. Creation requires an MCP host with form elicitation.

Install the published package with `npx -y privatenote-mcp@0.5.0`. See the [MCP README](packages/privatenote-mcp/) for Cursor and VS Code configurations, allowed folders and account requirements. The npm release is newer than the MCP source in this public repository; building that older source does not provide the documented current workflow.

## Developer tools

| Tool | Package | Purpose |
| --- | --- | --- |
| [MCP](packages/privatenote-mcp/) | `privatenote-mcp` | Path-based secret/file handoff with host approval |
| [VS Code / Cursor extension](packages/privatenote-vscode/) | `privatenote-vscode` | Encrypt selected text locally without an AI tool call |
| [Cursor plugin](packages/privatenote-cursor-plugin/) | — | Local MCP configuration prepared for marketplace submission |
| [CLI](packages/privatenote-cli/) | `privatenote-cli` | Create encrypted links from a terminal |
| [Chrome](packages/privatenote-chrome/) | `privatenote-chrome` | Create encrypted notes from a page |
| [Codex plugin](packages/privatenote-codex-plugin/) | — | Existing MCP and skill package; check its current compatibility before use |

The decryption key is carried in the share URL fragment, which browsers do not send in HTTP requests. Read-once and expiry controls limit future retrieval; recipients can retain content after decrypting. See [SECURITY.md](SECURITY.md).

## Registry and marketplace status

See [DIRECTORY-LISTINGS.md](DIRECTORY-LISTINGS.md) for verified listing status and publication prerequisites. Committing a manifest is preparation, not confirmation of indexing.

## Source scope and builds

This repository contains developer tools and a minimal shared crypto slice. The hosted web application, API Worker, auth and billing are not included. Install dependencies with `npm install`; the root scripts include `build:chrome`, `build:cli`, `build:vscode` and `build:mcp`. Package source versions can lag published npm versions as noted above.

[Website](https://privatenote.ai) · [Developer guides](https://privatenote.ai/developers) · [Security contact](mailto:security@privatenote.ai)

MIT — see [LICENSE](LICENSE).
