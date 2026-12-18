---
title: "MCP Client Registration on Cognito: CIMD Replaces DCR"
description: "MCP deprecated Dynamic Client Registration for Client ID Metadata Documents. A production Cognito and AgentCore Gateway setup with CIMD and token exchange."
date: 2026-12-18T16:00:00+08:00
lastmod: 2026-12-18T16:00:00+08:00
draft: false
thumbnail: ./images/cover.png
usePageBundles: true
featured: true
codeMaxLines: 70
codeLineNumbers: true
toc: true
categories:
- Security
- Authentication & Authorization
- AI/ML
- Cloud Infrastructure
isCJKLanguage: false
tags:
- MCP
- Model Context Protocol
- OAuth 2.1
- Client ID Metadata Document
- CIMD
- Dynamic Client Registration
- Token Exchange
- Amazon Cognito
- AgentCore Gateway
- Claude Code
- Codex
keywords:
- MCP client ID metadata document
- Cognito CIMD policy
- MCP dynamic client registration deprecated
- Cognito token exchange MCP
- AgentCore Gateway Cognito OAuth
- MCP authorization 2026-07-28
series: model-context-protocol
---

## Introduction

In May I wrote about [putting an API Gateway façade in front of AgentCore Gateway and Cognito][facade-post]. The façade served the OAuth metadata that Cognito lacked, faked Dynamic Client Registration (DCR) by returning one pre-provisioned app client to every caller, and proxied the authorization-code redirect so native clients could use random loopback ports. It worked, but it was about 500 lines of code that existed only because Cognito was not an MCP-compliant authorization server.

Two changes since then make that code unnecessary:

- **The protocol changed direction.** MCP specification `2026-07-28` [deprecated DCR][mcp-changelog-2026] and recommends Client ID Metadata Documents (CIMD) for clients that have no prior relationship with the server.
- **Cognito caught up.** In November 2026 Amazon Cognito shipped [dynamic client registration][cognito-dcr-whatsnew], [client ID metadata documents][cognito-cimd-whatsnew], and [OAuth token exchange][cognito-token-exchange] for user pools on the Essentials and Plus plans.

I have since built agent access for a multi-tenant SaaS portal that already uses Cognito for sign-in. The requirement was simple to state: a user who connects Claude Code, Codex, or ChatGPT gets exactly the permissions they have in the portal, with no extra registration step. It now runs in two environments on Cognito CIMD, AgentCore Gateway, and Cognito token exchange, with no DCR and no façade. This post covers the protocol change, how DCR and CIMD compare, the architecture and Cognito configuration we shipped, and what broke along the way.

## How MCP Client Registration Evolved

An MCP client that connects to a server for the first time needs an OAuth `client_id` at the server's authorization server. The spec has changed its answer to "where does that ID come from" three times in eighteen months.

| Spec version | Client registration | Other authorization changes |
|---|---|---|
| [2025-03-26][mcp-auth-2025-03] | DCR ([RFC 7591][rfc-7591]) is a SHOULD | OAuth 2.1 with PKCE |
| [2025-06-18][mcp-changelog-2025-06] | DCR is still a SHOULD | MCP servers become OAuth resource servers with [RFC 9728][rfc-9728] metadata; clients MUST send [RFC 8707][rfc-8707] resource indicators |
| [2025-11-25][mcp-changelog-2025-11] | CIMD added as the recommended mechanism ([SEP-991][sep-991]); DCR drops to MAY | OpenID Connect Discovery accepted for authorization server metadata; incremental scope consent |
| [2026-07-28][mcp-changelog-2026] | DCR deprecated in favor of CIMD ([PR #2858][mcp-pr-2858]) | `iss` validation per [RFC 9207][rfc-9207]; client credentials bound to the issuing authorization server |

Deprecation is not removal. Under the new [feature lifecycle policy][mcp-lifecycle], a deprecated feature stays in the specification for at least twelve months after the revision that deprecated it. DCR therefore remains valid at least until mid-2027 and remains the fallback for authorization servers that do not support CIMD.

The [2026-07-28 client registration page][mcp-client-registration] defines the order a client SHOULD follow when it supports every option:

1. Pre-registered client information for this server, if the client has it
2. CIMD, if the authorization server metadata contains `client_id_metadata_document_supported: true`
3. DCR, if the metadata contains a `registration_endpoint`
4. Ask the user to enter client information

I covered the original SEP-991 proposal in [an earlier post][sep-991-post]. The rest of this post is about what happens when you actually turn it on.

## DCR and CIMD Compared

With DCR, the client sends its metadata to the authorization server and receives a new `client_id`. With CIMD, the client publishes its metadata at an HTTPS URL and uses that URL as its `client_id`. The authorization server fetches and validates the document when the client starts sign-in.

Here is the actual Claude Code document, fetched on 2026-12-16:

```json
{
  "client_id": "https://claude.ai/oauth/claude-code-client-metadata",
  "client_name": "Claude Code",
  "client_uri": "https://claude.ai",
  "redirect_uris": ["http://localhost/callback", "http://127.0.0.1/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none"
}
```

The difference that matters operationally is where the client's identity lives:

| Property | DCR | CIMD |
|---|---|---|
| `client_id` | Opaque ID minted by the authorization server | HTTPS URL owned by the client vendor |
| State on the authorization server | One app client per registration | None per client; documents are cached |
| Who can sign in | Anyone who can call the registration endpoint (open registration) | Only clients whose URL matches a policy you write |
| What the token says about the caller | A random ID | The client software, such as Claude Code or Codex |
| Cleanup | Required; unused clients accumulate | Not required |
| Moving to a new authorization server | Client must register again | Same URL works; nothing to re-register |

CIMD does not prove which software is running. A loopback redirect proves nothing about which local process receives the code, so any process on the user's machine can present Claude Code's metadata URL. The [MCP security considerations][mcp-security] call this out, and it applies equally to DCR public clients. The user still signs in, and the token is still bound to one resource.

## What Amazon Cognito Supports

All three features require a user pool on the **Essentials or Plus** plan and **managed login** on every domain of the pool. Pools created after November 2024 default to Essentials.

**[Dynamic client registration][cognito-dcr-docs]** adds `/oauth2/register` and lists it as `registration_endpoint` in OIDC discovery. Registration can be open or require an initial access token, and `AllowedScopes` limits what registered clients get. Every registration creates a real app client that counts against the pool's quota. In a throwaway test it behaved as documented: a public client came back with a `dcr_`-prefixed ID, and requests for disallowed scopes, non-loopback `http` redirects, or `client_credentials` were rejected with `invalid_client_metadata`. Each run of the test script also left one more app client behind.

**[Client ID metadata documents][cognito-cimd-docs]** work through CIMD policies. A policy maps HTTPS URL patterns to one existing app client, which acts as the template for every CIMD client that matches:

- Scopes come from the app client; redirect URIs come from the metadata document. Loopback redirects may use any port.
- CIMD clients must be public (`token_endpoint_auth_method: none`). Only the authorization code and implicit grants are supported.
- A pattern may contain one `*`. The CloudFormation resource accepts at most five patterns per policy, and a pool allows ten policies.
- Documents are limited to 5 KiB and cached for one day to one year.
- Discovery shows `client_id_metadata_document_supported: true` only after the pool has at least one policy.

**[Resource binding][cognito-resource-binding]** implements the RFC 8707 `resource` parameter. With managed login, the access token's `aud` becomes the requested URL, and refreshed tokens keep it. Create a resource server whose identifier is the MCP URL.

**[Token exchange][cognito-token-exchange]** (RFC 8693) swaps a user's token for one bound to a downstream audience, optionally with an `act` claim that names the service acting for the user.

Two gaps remain. Cognito serves only OIDC discovery; `/.well-known/oauth-authorization-server` returns 400. MCP clients must try both paths since `2025-11-25`, so this no longer blocks anything. Cognito's authorization response also has no `iss` parameter ([RFC 9207][rfc-9207]). That turned out to matter for ChatGPT and Codex, as the allowlist section explains.

## The Architecture

```mermaid
flowchart LR
    C[MCP client] -->|1. 401 then OIDC discovery| P[Portal CloudFront]
    C -->|2. sign in with URL client_id and resource| U[Cognito user pool]
    U -->|fetch and cache| M[Client metadata URL]
    C -->|3. Bearer MCP token| P
    P -->|mcp and well-known paths| G[AgentCore Gateway]
    G -->|JWT check, resource policy| I[Request interceptor]
    G -->|4. token exchange| U
    G -->|5. exchanged token| A[MCP HTTP API]
    A --> F[Same business functions as the portal]
```

1. **One URL.** The MCP URL is `https://<portal domain>/mcp`. CloudFront routes `/mcp`, `/mcp/*`, `/.well-known/oauth-protected-resource`, and `/.well-known/oauth-protected-resource/*` to the gateway. The gateway's `DomainOverride` makes its protected resource metadata advertise the portal URL rather than its own. The resource server identifier, the token audience, and the metadata `resource` are all this one string.
2. **Sign-in.** The client gets a 401 with `resource_metadata`, finds the user pool, and signs in through managed login with its metadata URL as `client_id` and the MCP URL as `resource`. The access token carries `aud` = MCP URL, the `<MCP URL>/invoke` scope, and `client_id` = the metadata URL.
3. **Gateway checks.** The `CUSTOM_JWT` authorizer requires the audience and scope. A resource policy and a request interceptor restrict which `client_id` values may call.
4. **Token exchange.** The target's credential provider exchanges the user's token at Cognito for one with `aud` set to an internal audience. The backend never sees the user's MCP token.
5. **Backend.** A separate HTTP API accepts only exchanged tokens and routes to the same Lambda functions as the portal API. The functions identify the user by `sub` and apply the same role checks and row-level security. The portal API, its authorizer, and its throttling did not change.

The first design forwarded the user's token unchanged through the interceptor. It worked, but the [2025-11-25 authorization spec][mcp-auth-2025-11] says an MCP server "MUST NOT pass through the token it received from the MCP client". The same token would also have worked at the gateway and directly at the API, so the gateway was not a required hop. The design review marked this as a blocker, and we switched to token exchange.

## Cognito Configuration

The MCP resources live in their own infrastructure-as-code stack, separate from the portal, so a failed AgentCore or CIMD update rolls back only the MCP side. The existing user pool is referenced, not modified: no triggers, no DCR. On the Cognito side there are five pieces:

| Resource | Configuration | Purpose |
|---|---|---|
| Resource server `mcp` | Identifier = MCP URL, scope `invoke` | Gives MCP tokens `aud` = MCP URL and the `<MCP URL>/invoke` scope |
| CIMD base client | Public, authorization code only, scopes `openid` and `<MCP URL>/invoke`, refresh token rotation on (60 s grace), no explicit auth flows | Template for every CIMD client |
| Managed login branding | One style on the base client | Without it the sign-in page says "Login pages unavailable" |
| CIMD policies | Allowlist patterns, at most five per policy, all mapped to the base client | Decide which client software may sign in |
| Resource server `app-mcp` and exchange client | Confidential client, `client_credentials` plus `ALLOW_TOKEN_EXCHANGE_DELEGATION`, scope `app-mcp/actor` only, 5-minute access tokens, secret published to Secrets Manager | Lets the gateway exchange user tokens for backend tokens |

Some of these settings exist only because something failed without them:

- **Refresh token rotation.** The MCP spec requires authorization servers to rotate refresh tokens for public clients. Cognito allows rotation on the base client only after `ALLOW_REFRESH_TOKEN_AUTH` is removed from its explicit auth flows. Refresh through `/oauth2/token` keeps working.
- **Callback URL.** Cognito requires one on the base client, so it lists a loopback address. CIMD sign-ins take their redirect URIs from the metadata document.
- **Ordering.** Create the resource servers and clients on one pool in sequence. Concurrent updates to the same pool tend to conflict.
- **Exchange client secret.** Set `PublishSecretsInAWSSecretsManager` so Cognito stores and rotates the secret, and have the AgentCore credential provider read it with `ClientSecretSource: EXTERNAL`. Never remove that flag again: Cognito deletes the secret at once. The Lessons section explains why the secret must not be passed as a template value.

### Token exchange settings

On the gateway side, the target uses an `OAUTH` credential with `GrantType: TOKEN_EXCHANGE`, an empty scope list, and two custom parameters: `audience: app-mcp` and `subject_token_type: urn:ietf:params:oauth:token-type:access_token`. Without the second parameter, AgentCore sends `jwt` and Cognito answers "Unsupported token type". The credential provider is `CustomOauth2` with the pool's discovery URL, `CLIENT_SECRET_BASIC`, and an M2M actor token for the `app-mcp/actor` scope, so the exchanged token carries an `act` claim. The gateway role needs `GetResourceOauth2Token`, the `GetWorkloadAccessToken*` actions, and `secretsmanager:GetSecretValue` on that one secret.

The exchanged token has the same `sub`, `aud` = `app-mcp`, `client_id` = the exchange client, a `username`, and `act`. It has **no scope**, **no `cognito:groups`**, and no refresh token, and it expires with the exchange client's access token. The backend therefore looks up the user's groups itself, with `AdminListGroupsForUser` and a 60-second cache. Its HTTP API uses a JWT authorizer with audience `app-mcp` and no route scopes.

One parsing trap: an HTTP API with payload format 2.0 passes the nested `act` claim to Lambda as Go-formatted text (`map[client_id:... sub:...]`), not JSON. The function decodes the already verified JWT from the `Authorization` header, checks that its `sub`, `client_id`, and `jti` match the authorizer's claims, and reads `act` from the token.

### Gateway settings

- **Authorizer**: `CUSTOM_JWT` against the user pool, with the MCP URL as allowed audience and `<MCP URL>/invoke` as allowed scope. `AllowedClients` is not set, because it matches exactly and the allowlist has wildcards.
- **Protocol versions**: set `SupportedVersions` explicitly. Without it the gateway negotiates `2025-03-26`.
- **Error detail**: with the default exception level, every backend 4xx reaches the agent as "An internal error occurred. Please retry later.", so the agent cannot tell a missing record from a permission error. We set `ExceptionLevel: DEBUG` in production, which also shows gateway-internal errors, such as a failed token exchange, in more detail to signed-in callers. We accepted that because only authenticated users see the detail and our backend error bodies contain only error codes and field names. Check what your own errors would expose before you enable it.
- **Resource policy**: one `Allow` for `InvokeGateway`, plus a `Deny` when `bedrock-agentcore:InboundJwtClaim/client_id` is `StringNotLike` the allowlist. Both statements are needed: a policy with only the `Deny` refused every caller. The `Deny` also needs `Null: false` on the claim. Without it, a request with no token got 403 instead of the 401 that tells the client to start sign-in.
- **Request interceptor**: denies by default on every MCP method, including `initialize` and `tools/list`, which never reach the backend. It verifies the token against the pool's JWKS and maps `client_id` to exactly one allowlist entry. Then it adds two headers: the client entry, for metrics and audit, and a gateway secret that only the interceptor and the backend can read. The MCP API's execute-api URL is public, so a stolen exchanged token alone does not get in. Added headers reach the target only if they are listed in `AllowedRequestHeaders`, and they override same-named headers sent by the client. Keep the Lambda timeout far below the gateway's wait of about 30 seconds: in testing, an interceptor that answered after the client had already received a 504 was still forwarded to the backend.

## Three Layers of Client Allowlisting

The allowlist is one controlled list of entries, such as `claude-code`, `codex`, and `chatgpt`, each with exact URLs or one-wildcard patterns. The infrastructure code generates the CIMD policies and the resource policy from it, and the interceptor matches against the same list:

| Layer | Matching | What it rejects |
|---|---|---|
| Cognito CIMD policy | `*` matches across path segments (`a/b` matches) | Unlisted metadata URLs (`invalid_request`) and foreign redirect URIs (`redirect_mismatch`) |
| Gateway resource policy | IAM `StringNotLike`; `*` also spans segments | Tokens whose `client_id` is unlisted, before the interceptor runs; includes the base client's own ID |
| Interceptor | `*` matches one non-empty segment; each `client_id` maps to exactly one entry | Everything the coarser layers let through |

Three layers are needed because the first two are coarser than they look. The base client's own ID can complete a normal authorization-code flow and get a token with the right `aud` and scope, so something other than Cognito must reject it. Both Cognito and IAM let `*` span segments. The interceptor keeps each client's revocation independent: ChatGPT's pattern `https://chatgpt.com/oauth/*/client.json` would also match Codex's `https://chatgpt.com/oauth/codex/client.json`, so the matcher excludes the `codex` segment from the `chatgpt` entry. Disabling `codex` then rejects Codex without affecting ChatGPT.

The missing `iss` parameter shows up here. ChatGPT uses its stable `https://chatgpt.com/oauth/client.json` only when the authorization server returns `iss`. Otherwise it uses a per-connection document, `https://chatgpt.com/oauth/<callback_id>/client.json`, so the entry needs a wildcard. Codex 0.178.0 likewise used a per-server document, `https://chatgpt.com/oauth/codex/<id>/client.json`, where `<id>` is derived from the MCP URL. We add each environment's exact Codex URL to the allowlist, read from the `client_id` parameter of the authorization URL that `codex mcp login` prints. Before that URL is added, Codex sign-in succeeds because Cognito's wildcard matches it, and then every call returns `client not allowed`.

## Real Client Results

We tested with real clients against the first environment on 2026-12-17:

| Client | Result |
|---|---|
| Claude Code 2.1.351 | Pass: add, sign in, list tools, read and reversible write tools, refresh after an hour |
| Codex CLI 0.178.0 | Pass after adding its per-server metadata URL |
| Kiro CLI 3.11.0 | Signs in and calls tools, but does not refresh: after the access token expires it reports `insufficient_scope` and asks the user to sign in again |
| Claude connectors, ChatGPT, Cursor, VS Code, Antigravity | Allowlisted by documented metadata URL; not yet tested |
| Gemini apps | No CIMD; needs a pre-registered client |

The Kiro failure is probably caused by the token response. Cognito's token response omits the `scope` field, so Kiro stores an empty scope. When the expired token later receives a 401 that names the required scope, Kiro treats it as a request for more scope instead of refreshing.

Each client appears in metrics and in the audit log by entry name, such as `mcp:claude-code`, and the audit row keeps the raw metadata URL.

## Lessons from Production

- **`GetAtt ClientSecret` leaks into stack events.** The first deployment passed the exchange client's secret to the credential provider with `GetAtt`. CloudFormation recorded the resolved value in the provider's `ResourceProperties` in three stack events, readable by anyone with `DescribeStackEvents`. Those events cannot be deleted. The fix is `PublishSecretsInAWSSecretsManager` on the client and `clientSecretSource: EXTERNAL` on the provider. A provider cannot switch from managed to external in place, so it had to be replaced under a new name.
- **Do not enable gateway application logs.** In a test, `APPLICATION_LOGS` recorded tool arguments, tool results, and the header that the interceptor added. Debug with the interceptor's own logs, the MCP API access logs, and the function logs instead.
- **The gateway ignores OpenAPI 3.0 `nullable`.** A required field that may be null fails gateway validation whether it is sent as null or omitted. The OpenAPI document given to the gateway drops `nullable`, makes those fields optional, and the backend reads an omitted field as null.
- **Revocation has a delay.** The gateway caches exchanged tokens. After a global sign-out, calls kept working for 233 seconds, within the exchange client's 5-minute token lifetime. Role changes take effect immediately because roles are read from the database on every request.
- **Exclude MCP paths from per-IP rate limits.** One agent at 240 calls per minute exceeds a typical WAF limit of 1,000 requests per 5 minutes and would block portal users behind the same office IP. Hosted clients such as ChatGPT share vendor egress IPs across all their users. We exempt the four MCP paths exactly and rate-limit by `sub` at the gateway with `CfnGatewayRateLimit`. The documentation says this limit is approximate and fails open, so it is not a security boundary.
- **A client's tool allowlist is not a permission boundary.** In one test, Kiro was told to trust only one tool, yet it ran shell commands, read its own stored token, refreshed it, and called `/mcp` with `fetch`. Limit an agent by the role of the account it signs in with.

## Why CIMD Only

We considered enabling DCR alongside CIMD and decided against it:

- **Only approved client software can sign in.** The policy is an allowlist; open DCR accepts anyone.
- **No growth in app clients.** There is nothing to clean up, nothing to count against the quota, and no registration endpoint to rate limit.
- **The caller is identifiable.** The token's `client_id` names the client software, and the audit log records it.
- **It matches where the clients are going.** Claude's [connector documentation][claude-connector-auth] says Claude normally prefers CIMD when the authorization server advertises it, and recommends it over DCR for high-traffic servers. OpenAI [documents CIMD for ChatGPT apps][openai-auth].

The costs are real. A client missing from the allowlist cannot sign in: once the server advertises CIMD, clients choose it and do not fall back to DCR after a rejection, so adding a client is a deploy. Vendor-side bot protection can also block metadata fetches. An open [Claude Code issue][cc-issue-cloudflare] reports that Claude's documents returned a Cloudflare challenge to server-side fetches from some cloud IP ranges in December 2026. Our fetches from AWS succeeded, and Cognito caches documents for at least a day.

DCR stays in reserve for an important client that supports DCR but not CIMD.

## What Happened to the Façade

| Gap in the May façade post | Status in December 2026 |
|---|---|
| RFC 9728 protected resource metadata | AgentCore Gateway serves it, and `DomainOverride` puts it on the portal domain |
| RFC 8414 authorization server metadata | Still missing, but MCP accepts OIDC discovery since `2025-11-25` |
| RFC 7591 DCR | Native in Cognito, and deprecated by MCP in favor of CIMD, which Cognito also supports |
| Loopback redirects on random ports | Cognito accepts any port for loopback hosts |
| RFC 8707 audience | Resource binding sets `aud` to the MCP URL |

None of the façade's four routes is needed on an Essentials pool. One Lambda remains, the request interceptor, and it now does a different job: it decides which client software may call the gateway.

## Conclusion

MCP client registration has settled on a model where client vendors publish their identity and servers decide whom to trust. Cognito now implements that model natively. A CIMD policy maps the URLs of accepted clients to one base app client, resource binding ties each token to the MCP server, and token exchange gives the backend its own token, so the user's token never leaves the gateway. Together with AgentCore Gateway, the result needs no MCP protocol code and no façade, and users get exactly the permissions they have in the portal.

The remaining work is operational: keeping the allowlist current as clients change their metadata URLs, testing each client before calling it supported, and watching two Cognito gaps. Adding `iss` to the authorization response would let ChatGPT and Codex use stable URLs, and returning `scope` in the token response would probably fix Kiro's refresh. Next I plan to test the hosted Claude connector and ChatGPT against the same deployment.

## Resources

### MCP Specification

- **[Client Registration (2026-07-28)][mcp-client-registration]** — priority order, CIMD requirements, and the DCR deprecation notice
- **[Key Changes in 2026-07-28][mcp-changelog-2026]**
- **[Key Changes in 2025-11-25][mcp-changelog-2025-11]**
- **[OAuth Client ID Metadata Document draft][cimd-draft]** — MCP 2026-07-28 references `-00`; the draft spec moves to `-03`

### AWS Documentation

- **[Client ID metadata documents (CIMD) in Cognito][cognito-cimd-docs]**
- **[Dynamic client registration in Cognito][cognito-dcr-docs]**
- **[Exchanging tokens for downstream services][cognito-token-exchange]**
- **[Resource binding][cognito-resource-binding]**
- **[AWS::Cognito::CIMDPolicy][cfn-cimd-policy]**
- **[AgentCore Gateway on-behalf-of token exchange][agentcore-obo]**

### Client Documentation

- **[Claude: Authentication for connectors][claude-connector-auth]**
- **[OpenAI: Authentication for apps][openai-auth]**

### Related Articles

- **[MCP OAuth on AgentCore Gateway + Cognito via APIGW Façade][facade-post]**
- **[MCP OAuth Evolution: SEP-991 Simplifies Client Registration][sep-991-post]**
- **[Technical Deconstruction of MCP Authorization][mcp-oauth-deep-dive]**

---

<!-- MCP Specification -->
[mcp-client-registration]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration
[mcp-changelog-2026]: https://modelcontextprotocol.io/specification/2026-07-28/changelog
[mcp-changelog-2025-11]: https://modelcontextprotocol.io/specification/2025-11-25/changelog
[mcp-changelog-2025-06]: https://modelcontextprotocol.io/specification/2025-06-18/changelog
[mcp-auth-2025-03]: https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization
[mcp-auth-2025-11]: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization#access-token-privilege-restriction
[mcp-lifecycle]: https://modelcontextprotocol.io/community/feature-lifecycle
[mcp-security]: https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations
[mcp-pr-2858]: https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2858
[sep-991]: https://github.com/modelcontextprotocol/modelcontextprotocol/issues/991
[cimd-draft]: https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/

<!-- OAuth RFCs -->
[rfc-7591]: https://datatracker.ietf.org/doc/html/rfc7591
[rfc-8707]: https://datatracker.ietf.org/doc/html/rfc8707
[rfc-9207]: https://datatracker.ietf.org/doc/html/rfc9207
[rfc-9728]: https://datatracker.ietf.org/doc/html/rfc9728

<!-- AWS Documentation and Announcements -->
[cognito-cimd-whatsnew]: https://aws.amazon.com/about-aws/whats-new/2026/11/cognito-client-id-metadata-documents/
[cognito-dcr-whatsnew]: https://aws.amazon.com/about-aws/whats-new/2026/11/cognito-dynamic-client-registration/
[cognito-cimd-docs]: https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-client-id-metadata.html
[cognito-dcr-docs]: https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-dynamic-client-registration.html
[cognito-resource-binding]: https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-define-resource-servers.html
[cognito-token-exchange]: https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-token-exchange.html
[cfn-cimd-policy]: https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cognito-cimdpolicy.html
[agentcore-obo]: https://aws.amazon.com/blogs/machine-learning/extending-mcp-support-for-amazon-bedrock-agentcore-gateway-2/

<!-- Client Documentation -->
[claude-connector-auth]: https://claude.com/docs/connectors/building/authentication
[openai-auth]: https://developers.openai.com/plugins/build/auth
[cc-issue-cloudflare]: https://github.com/anthropics/claude-code/issues/115662

<!-- Related Articles (Internal Links) -->
[facade-post]: {{< relref "/posts/2026/agentcore-gateway-cognito-mcp-oauth/index.md" >}}
[sep-991-post]: {{< relref "/posts/2025/mcp-oauth-sep-991-simplified-registration/index.md" >}}
[mcp-oauth-deep-dive]: {{< relref "/posts/2025/mcp-authorization-oauth-rfc-deep-dive/index.md" >}}
