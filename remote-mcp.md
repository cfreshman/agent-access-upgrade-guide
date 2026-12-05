# Connect directly to hosted MCP

For a hosted web app, provide a direct HTTPS MCP connection as a standard way to use the app. A person should be able to add the server URL in a compatible agent host, approve account access in the browser when needed, and use the same permitted application operations as the CLI. They should not have to install the site's CLI, language runtime, container, or local proxy first.

Hosted MCP means the app runs its tool adapter. It does not mean adding a hosted AI model or chat service. The existing backend can serve the endpoint and reuse the existing operations, account system, and persistence. CLI and local stdio remain useful alternatives for terminal work and local workflows.

## Deliver the account workflow too

| Access mode | What the person does | What it exposes |
| --- | --- | --- |
| Public, when the app already allows it | Add the hosted MCP URL | Existing anonymous reads, within the app's public limits |
| Account access | Add the hosted URL and complete the supported browser authorization flow | The account's permitted reads and writes, limited by the approved connection grant |
| Manually provisioned credential, when the host supports it | Create a named grant in the app and supply its secret through the host's protected credential input | The same permitted operations; no secret in chat or the URL |

Inventory account operations alongside public ones. Public search alone does not satisfy parity with a CLI that can also edit, submit, vote, or manage records. Exclude only intentional human/operator-only behavior and concrete host limitations. Signup, email verification, passwords, and account recovery can remain in the existing website UI. Connecting an existing account does not require adding agent-driven signup.

Map domain operations, permissions, schemas, state preconditions, receipts, and result links across CLI and remote MCP. CLI installation, local profiles, and uninstall are client-local features, not missing remote domain operations. For file workflows, supply a supported upload/download or browser handoff path; a remote server cannot open a path on the person's computer. Record actual host file limitations instead of requiring the CLI for unrelated account actions.

## Choose the endpoint layout deliberately

Prefer one understandable primary URL when the intended hosts can use it reliably. It may serve public operations anonymously and account operations after authentication. Verify how the host starts login, discovers newly available tools, refreshes its cached catalog, and handles an insufficient-scope response. A successful anonymous connection does not prove the host will later start account login automatically.

Separate public and account URLs are also valid when they make the supported connection flow work: public browsing connects immediately, while the protected account URL starts authorization on connection. Both must use the same domain executor. Label their purpose in setup guidance, and tell people with account tasks which URL to choose. A private-only app can use one protected URL. Do not copy a two-URL arrangement solely because a reference app has it.

An invalid or revoked credential on an account-capable path must fail authentication, not silently become an anonymous session. Use trusted per-request identity; never share an actor, private tool result, or authorization cache across unrelated callers. Public reads keep their existing visibility and work limits. Exposing a remote endpoint is not permission to make private data public.

## Implement the host's authentication path

For a host that uses standard browser authorization, implement its supported MCP OAuth flow. This is part of delivering account access for that host, not an optional omission once that connection path is promised. An established authorization component can run with the existing app; no new identity provider is required. A device-login page for a CLI is not by itself an OAuth connector. See [MCP authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization).

Serve protected-resource metadata and authorization-server metadata at their actual public locations. Include the appropriate `WWW-Authenticate` challenge for the protected resource. Test discovery through the deployed router/CDN, including `/.well-known/` paths; an application route that works behind the proxy is insufficient. Metadata must identify the configured issuer and resource, not values invented from an untrusted incoming host header. See [authorization-server discovery](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/authorization-server-discovery).

Choose a client registration mechanism the host and authorization server both support: pre-registration, client metadata documents, or dynamic registration as appropriate. Registration and sign-in should not require installing site software. Validate client metadata and callback destinations, including network-fetch restrictions when metadata URLs are fetched. See [client registration](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration).

Use authorization code with PKCE, enforce the approved callback and issuer binding, prevent authorization-code replay, and validate token audience/resource on every protected request. Do not treat a provider key, browser cookie, or token for another resource as MCP access. Use an established implementation and the selected [authorization security requirements](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations).

Reuse the app's named connection and approval lifecycle. Requested scope/lifetime are editable preferences, not ceilings: owners can select read or read/write and a finite lifetime or no expiry. Keep that behavior in the remote flow too. If a host cannot accept an owner-selected grant in its current authorization transaction, give a concrete reauthorization path with those permissions; do not silently remove the choice or claim full compatibility. Current resource roles and action authorization remain enforced.

Distinguish the connection's approved lifetime from an individual OAuth access token's lifetime. A no-expiry connection can use renewable short-lived tokens; it must not acquire an undisclosed finite grant deadline. Verify refresh support, rotation/reuse protection, expiry, revocation, and reauthentication in the actual host. If renewal is unavailable, describe when reconnection is necessary. Do not emit a null OAuth `expires_in` just because application metadata uses a null expiry. Token response fields have their own defined meanings. See [OAuth token responses](https://www.rfc-editor.org/rfc/rfc6749.html#section-5.1).

OAuth is unnecessary for anonymous reads and is not mandatory for a host with another suitable protected credential mechanism. Never require a manual PAT paste into a conversation. Do not assume every host accepts custom bearer headers; verify its protected setup path before documenting it.

## Make the connection discoverable

Put the hosted connection first in the app's agent-access help and `llms.txt`; keep CLI installation in a separately labeled optional section. Include:

- Exact HTTPS endpoint URL(s), transport, public/account distinction, and authentication method.
- A short native-host setup flow: add URL, authorize when needed, discover tools, and verify identity for account access.
- Supported hosts/protocols and real account/workspace restrictions, with links to current host instructions.
- Operation coverage, human-only boundaries, meaningful cost/limit information, and the connection-management/revocation URL.
- Retry/result-recovery guidance and how to handle files without assuming a local CLI profile.

The [llms.txt proposal](https://llmstxt.org/) is a documentation convention. It does not register the server in a host, replace OAuth discovery, authenticate a caller, or guarantee a host will read it. Keep documentation aligned with real routes and contracts, preferably from shared configuration, and preserve authored product copy around it. Do not publish secrets or private records in discovery text.

Use the [copyable template](examples/llms.template.txt) and [connection prompt](examples.md#connect-through-hosted-mcp-without-installation). They use reserved example URLs and must be filled from the target app. Existing agent-host software may be required, but per-site executable downloads are not part of this route. A host's optional plugin/connection registration is distinct from installing a site binary on the person's computer.

## Verify the independent path

Start with a clean host connection and no site CLI, site-specific runtime, saved CLI profile, or local bridge. Complete public discovery/read where applicable, then browser-authorized identity, a representative permitted account write, a denied write, receipt recovery after a lost response, and revocation. Compare the actual account capability set with the CLI inventory. Do not call the route complete based only on a public `tools/list` response or a hand-supplied bearer in an SDK test.

Test the host's real OAuth discovery and callback flow, not just the app's approval form. Verify the externally routed endpoint, metadata, authorization/token routes, body limits, Origin behavior, and required response formats. Exercise actual MCP requests: a GET returning 405 is not by itself evidence that a POST-based MCP endpoint is broken. Check named grant selection, wrong-account handling, owner-edited scope/expiry, denied/expired approvals, and renewal or truthful reauthentication. The [verification guide](verification.md) separates those checks from installed-CLI checks.

Host support can depend on product version, plan, and workspace policy. As examples, [Codex connection documentation](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) describes URL-based Streamable HTTP connections, and [ChatGPT's custom MCP guidance](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) describes its supported configuration and workspace requirements. These are examples, not required products. Record the host/version actually tested; do not claim that an SDK harness establishes compatibility with every host.

For an owner-local/static workflow with no trusted hosted runtime, keep the existing local path and document that deployment constraint explicitly. Do not require a new service just to expose local file operations. Where install-free access is part of the requested scope, however, a local-only adapter is an unfinished requirement, not a substitute.
