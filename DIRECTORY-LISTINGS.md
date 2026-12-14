# MCP server registry listings

Verified 2026-12-14 (Europe/Luxembourg). Scope: the privatenote-mcp server and its registry distribution. The owner is developing Cursor and VS Code plugins separately; their packaging, documentation updates and marketplace publication are excluded from this release. A prepared manifest or submission is not proof of acceptance or indexing.

| Destination | Verified status | Next step |
| --- | --- | --- |
| [Official MCP Registry](https://registry.modelcontextprotocol.io/) | Search for `privatenote` returned zero servers. npm 0.5.0 has no `mcpName`. | Publish the prepared 0.5.2 package with `mcpName: io.github.privatenote-ai/privatenote-mcp`, authenticate for that organization namespace, publish `server.json`, then read back the exact server/version. |
| [Official MCP servers repository](https://github.com/modelcontextprotocol/servers/blob/main/CONTRIBUTING.md) | Third-party README listings are retired. | Use the official Registry; do not submit a listing PR to the reference-server repository. |
| [Glama](https://glama.ai/mcp/servers?query=privatenote) | Search returned no matching entries. Add Server requires an authenticated account. | Sign in, submit the public repository, use root `glama.json` for maintainer attribution and confirm the resulting page. Specify local stdio execution and the package subdirectory. Do not select hosted execution as a replacement for local file handling. |
| [Smithery](https://www.smithery.ai/servers?q=privatenote) | Search returned zero servers. Its October 31, 2026 shutdown retired accounts, API, CLI and SDKs; the remaining directory is curated by Arcade. | No current self-service publishing route was visible. Request consideration through the operator's current contact route; do not use obsolete Smithery deploy commands or invent a remote MCP endpoint. No inquiry has been sent. |
| [Cursor Marketplace](https://cursor.com/marketplace/publish) | The publisher application requires sign-in. | Deferred to the owner’s separate plugin work. Use native MCP configuration to connect the server in Cursor. No plugin package or application is included here. |
| [VS Code Marketplace extension](https://marketplace.visualstudio.com/items?itemName=PrivateNote.privatenote-vscode) | The existing selection-sharing extension is listed. Its displayed older copy says MCP necessarily exposes plaintext. | Deferred to the owner’s separate VS Code plugin work. This extension listing does not prove that `privatenote-mcp` is listed in an MCP gallery. |
| [VS Code MCP discovery](https://code.visualstudio.com/api/extension-guides/ai/mcp) | Native configuration and MCP gallery lookup are supported routes. | Use the configuration in the MCP README now. After Registry publication, verify the exact namespace in the editor's active gallery; upstream publication alone is not evidence that every downstream gallery has indexed it. |

## Copy for submissions

**Name:** PrivateNote (`privatenote-mcp`)

**Short description (99 characters):** Two-step local secret handoff: pass a file path, approve, then encrypt. Keep plaintext out of chat.

**Full description:** Share secrets and files from an MCP client without pasting their contents into chat. First, the agent passes a local file path and sharing options. Second, the sender reviews and accepts the MCP host approval. The local process checks the exact approved bytes, encrypts them with AES-256-GCM and uploads ciphertext. A pending preview uses `confirm_private_note` with its confirmation ID. Pasting a secret into chat exposes plaintext before encryption begins; a later encrypted link cannot undo that exposure. File plaintext stays in the local process when the path-only workflow is followed, but the returned bearer URL contains the decryption key and is visible to the agent. Requires Node.js 20.19+ and an MCP host with form elicitation. Basic text sharing can be anonymous; attachments require sign-in and some controls require a paid plan.

**Repository:** https://github.com/privatenote-ai/privatenote-ai

**Package:** https://www.npmjs.com/package/privatenote-mcp

**Current install:** `npx -y privatenote-mcp@0.5.0` over stdio on the sender's machine. The prepared registry metadata targets 0.5.2, which is not yet published. Do not advertise that release as installable until npm readback succeeds.

**License:** MIT. **Documentation:** [MCP README](packages/privatenote-mcp/README.md).

## Publication order and verification

1. Confirm npm authentication (renewed on December 14 as privatenote-ai). The owner publishes only the tested isolated 0.5.2 artifact, then confirm version, `mcpName`, integrity and downloaded tarball checksum. Do not publish the mixed development checkout.
2. Validate `server.json` against its declared schema. For the organization namespace, use an auth route that proves organization ownership. The [Registry authentication docs](https://modelcontextprotocol.io/registry/authentication) currently warn that the GitHub device flow grants only personal namespaces; an owner token with read-only organization membership visibility or GitHub Actions OIDC is needed for organization names. Never paste tokens into chat. Do not enable a deployment workflow for this task.
3. After the public PR is merged and npm 0.5.2 is verified, the owner can run the manual **Publish PrivateNote MCP Registry entry** GitHub workflow on `main`, typing `io.github.privatenote-ai/privatenote-mcp@0.5.2` as confirmation. It checks the exact npm tarball checksum, uses GitHub OIDC and publishes only Registry metadata; it performs no builds or website/API deployment. The owner account/ref/input checks are a process guard, not credential isolation or an enforced approval policy. This workflow has not been run. Alternatively, run `mcp-publisher publish server.json` with an authenticated official publisher. Confirm the exact entry through `https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.privatenote-ai/privatenote-mcp` and record the actual published name and version.
4. Submit the MCP server to Glama using the consistent copy above. Retain the submission receipt separately from public acceptance. After publication, verify the exact repository/package identity and absence of inline-secret examples on the page. Cursor and VS Code plugin submissions and extension updates are outside this release.
5. Recheck Smithery's current operator route before contacting it. No paid plan, remote proxy, hosted gateway, or secret-file upload is needed to list a local server.

Sources: [Registry quickstart](https://modelcontextprotocol.io/registry/quickstart), [Registry authentication](https://modelcontextprotocol.io/registry/authentication), [official servers contribution policy](https://github.com/modelcontextprotocol/servers/blob/main/CONTRIBUTING.md), [Smithery shutdown notice](https://www.smithery.ai/future), [Glama ownership schema](https://glama.ai/mcp/schemas/server.json), [Cursor plugin reference](https://cursor.com/docs/reference/plugins), [VS Code MCP integration](https://code.visualstudio.com/api/extension-guides/ai/mcp), direct npm/Registry API readbacks and authenticated-publisher-page checks on the date above. No directory acceptance is claimed.

December 14 update: npm authentication now succeeds. Automatic approval review rejected agent publication of the irreversible npm release under the project’s owner-run rule. The tested artifact and exact final owner command are prepared; no npm publication was attempted. The official Registry validator accepted the manifest. Existing GitHub organization ownership is confirmed, but the Registry rejects the existing OAuth token type; the prepared owner-triggered OIDC workflow avoids requiring a PAT.

December 14 release correction: the final unpublished 0.5.2 server candidate now includes the newer local 0.5.1 approval summaries, built from commit6d1d14c908760538c2d785f5585925b6172486c9. It passed205/205 package tests, TypeScript, build, clean tarball installation and packed stdio approval acceptance (Decline uploads nothing; synthetic Accept uploads encrypted data only). This supersedes the earlier metadata-only candidate. The workflow checksum is bound to the new artifact. No plugin release or npm publication is claimed.
