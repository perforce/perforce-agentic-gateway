# Sign in to a remote MCP server

Some remote servers ask you to authorize PAG with their provider. This signs PAG in to the **downstream server**, not your AI client in to PAG. PAG stores the result on the machine where it runs, sends the access token to the server, and renews the sign-in when the provider issues a refresh token.

## Start and finish sign-in

In the dashboard, select a server marked **Sign-in needed**, then choose **Sign in** in its health header. Or ask your assistant "Sign me in to `my-server`"; it can call `pag__auth_server(name="my-server")`. Use the dashboard link from that PAG process to finish an attempt started in chat. Reloading the page does not start another attempt.

- **Browser on the PAG machine:** Choose **Open** in the Waiting panel and approve access. The provider redirects the browser to PAG's temporary loopback callback. The agent tool can open the browser for you; the dashboard waits for your click.
- **Device code:** If PAG can't use the browser callback and the provider supports device authorization, open the verification address on any device and enter the displayed code. PAG checks for completion in the background.
- **Browser on another machine or callback page didn't load:** Open the Waiting panel's **Browser on another machine, or the page didn't load?** section. After approving access, copy the full address from the browser's address bar, even if the loopback page failed to load. Paste it into the panel and choose **Finish sign-in**. Never paste this address into chat: it contains an authorization code.

For PAG running over SSH, forward the **dashboard** port from the link PAG gives you (not the OAuth callback port): `ssh -L <port>:127.0.0.1:<port> user@host`. Open the dashboard locally and use the paste flow if device authorization is unavailable.

An effective sign-in lets PAG reconnect without restarting PAG. Check server health before retrying your original call: **Sign-in saved** means the credentials were stored, not necessarily that the server connected. **Signed in elsewhere** means another PAG process saved a sign-in; choose **Connect** to use it. If a running server shows **More permission needed**, sign in again to grant the additional access. A failed or expired attempt does not replace a working sign-in.

## Choose who shares the sign-in

| Layer | Reach | Dashboard route |
| --- | --- | --- |
| `local` | This checkout | `/servers/<alias>/signin?layer=local` |
| `project` | This project's checkouts on this machine | `/servers/<alias>/signin` |
| `global` | Projects on this machine using the same server alias and endpoint | `/servers/<alias>/signin?layer=global` |

PAG uses the first stored sign-in in that order. Saving a broader sign-in doesn't replace a narrower one. An ended sign-in doesn't silently fall through to another account: sign in again, or remove the ended sign-in to use a broader one if the panel offers that choice.

If you omit `layer` in `pag__auth_server`, sign-in targets the layer currently supplying the sign-in, then the layer supplying the endpoint (`url` or catalog `source`), then `project`. The bare dashboard route always targets `project`; use the panel's layer links to change that.

### Sign out

Choose **Sign out** at the intended layer and check the confirmation for what the server will use next. In chat, `pag__auth_server(name="my-server", action="sign_out")` targets the supplying layer, but the tool requires explicit `layer="global"` to remove a shared sign-in. Sign-out deletes the saved sign-in at that layer and ends any pending attempt there in the current process. Provider revocation is best-effort. If it isn't confirmed, revoke PAG's access in the provider's account settings if you need the grant removed immediately.

## When the provider asks for a Client ID

PAG can register itself when the provider supports dynamic registration. Otherwise **Client ID needed** offers **Copy a message for your administrator**. Enter the ID and any issued client secret in the dashboard, then choose **Save and sign in**. The ID and secret are saved for this project even when the sign-in targets another layer. Leaving the secret blank keeps the stored one. Never put the client secret in chat or TOML.

Ask the administrator for a native public client with PKCE `S256`, the `authorization_code` and `refresh_token` grants, and the device-code grant if supported. Use `http://127.0.0.1/callback` if the provider accepts any loopback port, or register `http://127.0.0.1:<port>/callback` and set `callback_port` if it requires an exact port. Use token endpoint authentication `none`, or `client_secret_basic` if a secret is issued. Allow refresh token rotation.

Under **Config → Advanced: sign-in settings**, or in `[servers.<alias>.oauth]`, you can set:

| Key | Purpose |
| --- | --- |
| `client_id` | Use this pre-registered client instead of dynamic registration. |
| `scope` | Space-separated permissions to request. |
| `auth_server_metadata_url` | Absolute HTTPS provider metadata URL when automatic discovery isn't suitable. |
| `callback_port` | Fixed loopback callback port; requires `client_id`. |

To share a client across projects, put its settings in the [global configuration file](configuration.md) and enter its secret at `/servers/<alias>/secrets?layer=global&focus=oauth:client_secret`. Remove any narrower overrides you don't want. The OAuth client secret is optional, appears only when a Client ID is configured, and has no environment-variable fallback. It is read for sign-in, not required for server startup.

## Recover access

- **Could not read stored sign-in:** Open the sign-in panel for the failing layer and repair access to the keychain or file. Then choose **Restart server** to retry the read. This may prompt for keychain access; passive health checks do not. Don't start a new sign-in just to recover from a denied prompt.
- **Couldn't read the client secret:** Open **Fix the client secret**, repair access, then try **Sign in** again. This is separate from reading a stored sign-in.
- **Lost encryption key or changed backend:** Sign-ins live in encrypted files under PAG's `oauth` data directory. Their key is in the selected [secret backend](secrets.md#where-secrets-are-stored), in plaintext if that's the secrets file. Switching backends doesn't move the key or credentials. Restore access to the original backend and restart PAG, or sign in again at each affected layer if you cannot recover the key. PAG won't switch to a broader account simply because it can't decrypt a narrower sign-in.
- **Changed alias, URL, or project identity:** Sign out before changing these or deleting the last definition by hand. Otherwise an old sign-in can remain on disk without a way to reach it from PAG. Dashboard deletion removes the project sign-in, not local or global sign-ins. Revoke unreachable grants at the provider.

## Which servers can use OAuth?

PAG handles a `401` with a `WWW-Authenticate: Bearer` challenge from a streamable-HTTP remote. A configured `Authorization` header disables PAG's OAuth for that server, even if the header is empty. Other headers, such as gateway API keys, can still be sent alongside OAuth. A `401` without a Bearer challenge isn't a sign-in request. Local command and container servers don't use this flow; for legacy HTTP+SSE, use a configured credential header or switch to a streamable-HTTP endpoint.

If you publish a server, advertise protected resource metadata ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)) and authorization server metadata ([RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414)). Match the protected resource and issuer identifiers to their endpoints, use HTTPS for OAuth endpoints (except loopback development), and advertise PKCE `S256`. Device authorization helps users on remote machines; a revocation endpoint lets local sign-out revoke provider grants.

## Management API

The local management API uses the same sign-in state as the dashboard and agent tool. The following routes are relative to `/api/servers/{alias}` and take JSON bodies:

| Route | Body | Result |
| --- | --- | --- |
| `POST /signin` | `{"layer":"project"}` | Starts authorization and returns pending browser or device instructions, or reports `signed_in` or `client_id_needed`. |
| `POST /signin/complete` | `{"redirect_url":"…"}` | Submits a pasted callback address. `202` is not proof that the server connected. |
| `POST /signin/client` | `{"client_id":"…","layer":"project"}` with optional `client_secret` | Saves the client at project scope, then starts sign-in at the requested layer. Omit the secret to keep it; don't send an empty string. |
| `POST /signout` | `{"layer":"project"}` | Removes that layer's sign-in; `revoked: false` does not mean local removal failed. |

For routes that take a layer, omission defaults to `project`. Check `GET /api/health` for the server's `auth` state, pending attempt, and last outcome. Don't log callback URLs or client secrets.
