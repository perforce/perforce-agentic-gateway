# Secrets and sign-in

Many MCP servers need credentials — API keys, tokens, passwords, or an OAuth sign-in. PAG keeps all credentials out of your config files, version control, and AI conversations.

- [Storage and layers](#storage-and-layers) — backends, layering rules, and dashboard URLs
- [Secrets](#secrets) — entering API keys and tokens, server delivery, and environment fallback
- [OAuth sign-in](#oauth-sign-in) — authorizing remote HTTP servers, pre-registered clients, and the management API
- [Recovery](#recovery) — unreadable credentials, backend changes, and orphaned sign-ins
- [Good practices](#good-practices)

## Storage and layers

PAG stores both secrets and OAuth sign-ins on the machine where it runs, using one storage backend and one layering model.

### Active backend

PAG selects one secret backend at startup: macOS Keychain, Windows Credential Manager, or Linux Secret Service (D-Bus) when available. Otherwise PAG uses a plaintext `secrets.toml` file in its data directory (`$XDG_DATA_HOME/pag/secrets.toml`, default `~/.local/share/pag/secrets.toml`; `%LOCALAPPDATA%\pag\secrets.toml` on Windows). Keep that file private (mode `0600` on Unix). The dashboard names the active backend.

PAG stores OAuth sign-ins in encrypted files under its `oauth` data directory beside the secret store. Their encryption key lives in the active secret backend — in plaintext if PAG selected `secrets.toml`.

PAG pins one backend for the life of the process. It never checks the other backend for missing values, switches after a read error, or copies credentials when you switch. Existing credentials stay in whichever backend holds them, and PAG does not delete a leftover `secrets.toml`.

### Credential layers

Credentials use the same three layers as [configuration files](configuration.md#files-and-layering), looked up from most specific to least specific:

1. **Local** — this checkout only.
2. **Project** — this project, shared across its checkouts on this machine.
3. **Global** — all projects on this machine.

Credential layers operate independently of config layers. A globally configured server can use a project secret or a checkout-specific sign-in. Narrower layers shadow broader ones. Saving a global credential never replaces a project or local one. Removing a narrower credential exposes a broader one underneath.

Select a credential layer in the dashboard with `?layer=`:

| Page | Project (default) | Local | Global |
| --- | --- | --- | --- |
| Secrets | `/servers/<alias>/secrets` | `/servers/<alias>/secrets?layer=local` | `/servers/<alias>/secrets?layer=global` |
| Sign-in | `/servers/<alias>/signin` | `/servers/<alias>/signin?layer=local` | `/servers/<alias>/signin?layer=global` |

These URLs target a **credential** layer, not a config file. The layer you edit can differ from the layer the server currently uses.

### Missing vs. unreadable or ended

PAG checks the next broader layer only when a credential is missing. A **read error** stops lookup at that layer instead of silently using a broader credential. Likewise, an **ended sign-in** never switches automatically to a broader account.

## Secrets

### Entering secrets

Enter secrets through the **dashboard**, never through chat. Your AI assistant never sees secret values — config files reference secrets by *name only*.

- When your assistant enables a server that needs a secret, it replies with a dashboard link for secret entry.
- In the dashboard, a server's **Config** tab flags missing secrets and links to its Secrets page. Each row shows whether the secret has a value and provides a form to set or replace it. Its badge shows the layer PAG uses, which can differ from the layer you are editing.

### How servers receive secrets

Delivery depends on the server kind:

- **Local command and container servers:** PAG injects secrets as environment variables in the server process.
- **Remote HTTP servers:** PAG substitutes `${NAME}` placeholders in `[servers.<alias>.headers]` — see [Remote HTTP servers](configuration.md#remote-http-servers).

Registry servers declare their required secrets in catalog metadata. For custom servers, list required names in the `secrets` array, then enter values in the dashboard the same way.

### Environment variable fallback

After checking all three layers, eligible top-level secret inputs and declared secret names fall back to `<ALIAS>__<SECRET>`. Uppercase the alias, replace dashes with underscores, then append `__` and the secret name. For example, set `MY_TOOL__TOKEN` in the environment launching PAG for server `my-tool` and slot `TOKEN`. Manage these values outside PAG.

Nested template variables, the OAuth client secret, and OAuth sign-ins do not use environment variable fallback.

## OAuth sign-in

Some remote MCP servers ask you to authorize PAG with their provider. This signs PAG in to the **downstream server**, not your AI client in to PAG. PAG stores the token on the machine where it runs, sends it with requests, and renews it when the provider issues a refresh token.

### Which servers use OAuth

PAG starts OAuth when a `streamable-http` remote server answers `401` with a `WWW-Authenticate: Bearer` challenge. Any configured `Authorization` header disables PAG's OAuth for that server, even if the header is empty. PAG still sends other headers, such as gateway API keys, alongside the OAuth token.

A `401` without a `Bearer` challenge is not a sign-in request. Local command, container, and legacy HTTP+SSE servers do not use OAuth sign-in. For HTTP+SSE, send credentials in a configured header or switch to a `streamable-http` endpoint.

**Publishing an OAuth-protected server:** Advertise protected resource metadata ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)) and authorization server metadata ([RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414)). Match the resource and issuer identifiers to their endpoints, use HTTPS for OAuth endpoints (except loopback development), and advertise PKCE `S256`. Device authorization ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)) helps users on remote hosts; a revocation endpoint ([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009)) lets local sign-out revoke provider grants.

### Starting and finishing sign-in

In the dashboard, select a server marked **Sign-in needed**, then choose **Sign in** in its health header. Or ask your assistant "Sign me in to `my-server`"; it calls `pag__auth_server(name="my-server")`. Use the dashboard link from that same PAG process to finish an attempt started in chat. Reloading the page restores a live attempt without starting another.

Complete authorization in one of three ways:

- **Browser on the PAG machine:** Choose **Open** in the Waiting panel and approve access. The provider redirects the browser to PAG's temporary loopback callback. `pag__auth_server` can open the browser automatically; the dashboard waits for your click.
- **Device code:** Use this when PAG cannot bind the loopback callback and the provider supports device authorization. Open the verification address on any device and enter the code. PAG polls for completion in the background.
- **Browser on another machine or callback didn't load:** Open **Browser on another machine, or the page didn't load?** in the Waiting panel. After approving access, copy the full address from the browser's address bar, even if the loopback page failed to load. Paste it into the panel and choose **Finish sign-in**. Never paste this address into chat: it carries an authorization code.

When PAG runs over SSH, forward the **dashboard** port from PAG's link (not the OAuth callback port):

```sh
ssh -L <port>:127.0.0.1:<port> user@host
```

Open the dashboard locally and use the paste flow if device authorization is unavailable.

An effective sign-in reconnects the server without restarting PAG. Check server health before retrying your original call:

- **Sign-in saved** means PAG stored the credentials, not necessarily that the server connected.
- **Signed in elsewhere** means another PAG process saved a sign-in; choose **Connect** to use it.
- **More permission needed** on a running server means the server needs extra scopes; sign in again to grant them.
- A failed or expired attempt never replaces a working sign-in.

### Layer targeting and signing out

PAG ties each sign-in to a server alias and endpoint (`url` or catalog `source`). When you omit `layer` in `pag__auth_server`, PAG targets the layer currently supplying the sign-in, then the layer supplying the endpoint, then `project`. The bare dashboard route `/servers/<alias>/signin` always targets `project`; use the panel's layer links to change that.

To sign out in the dashboard, choose **Sign out** at the intended layer and check the confirmation for what the server will use next. In chat, `pag__auth_server(name="my-server", action="sign_out")` targets the supplying layer, but requires explicit `layer="global"` to remove a shared sign-in.

Sign-out deletes the saved sign-in at that layer and ends any pending attempt there in the current process. Provider revocation is best-effort. If PAG cannot confirm revocation, revoke PAG's access in the provider's account settings when immediate removal matters.

### Pre-registered clients

PAG registers itself dynamically when the provider supports dynamic client registration. Otherwise, **Client ID needed** offers **Copy a message for your administrator**.

Ask the administrator for a native public client with:

- PKCE `S256`
- `authorization_code` and `refresh_token` grants (plus the device-code grant if supported)
- Redirect URI `http://127.0.0.1/callback` for any loopback port, or `http://127.0.0.1:<port>/callback` with `callback_port` set when the provider requires an exact port
- Token endpoint authentication `none`, or `client_secret_basic` if the provider issues a secret
- Refresh token rotation enabled

Enter the Client ID and any issued client secret in the panel, then choose **Save and sign in**. Unlike other credential actions, **Save and sign in** always writes the Client ID and optional client secret at the **project** layer. The sign-in itself still targets the layer you selected. Leave the secret blank to keep a stored value. Never put a client secret in chat or TOML.

You can also edit `client_id`, `scope`, `auth_server_metadata_url`, and `callback_port` under **Config → Advanced: sign-in settings** or in `[servers.<alias>.oauth]` — see [OAuth sign-in configuration](configuration.md#oauth-sign-in-serversaliasoauth).

To share a client across all projects:

1. Add `[servers.<alias>.oauth]` to your [global config file](configuration.md#files-and-layering).
2. Enter the optional client secret at `/servers/<alias>/secrets?layer=global&focus=oauth:client_secret`.
3. Remove narrower project or local overrides you do not want.

The OAuth client secret is optional, appears only when a Client ID exists, and applies only during sign-in — server startup does not require it.

### Management API

The local management API uses the same sign-in state as the dashboard and agent tool. These routes sit under `/api/servers/{alias}` and accept JSON bodies (omitting `layer` defaults to `project`):

| Route | Body | Result |
| --- | --- | --- |
| `POST /signin` | `{"layer":"project"}` | Starts authorization and returns browser or device instructions, `signed_in`, or `client_id_needed`. |
| `POST /signin/complete` | `{"redirect_url":"…"}` | Submits a pasted callback address. `202` does not prove the server connected. |
| `POST /signin/client` | `{"client_id":"…","layer":"project"}` with optional `client_secret` | Saves the client at project scope, then starts sign-in at the requested layer. Omit the secret to keep it; do not send an empty string. |
| `POST /signout` | `{"layer":"project"}` | Removes that layer's sign-in; `revoked: false` does not mean local removal failed. |

Poll `GET /api/health` for the server's `auth` state, pending attempt, and last outcome. Never log callback URLs or client secrets.

## Recovery

- **Could not read secret:** Follow the page's repair guidance (allow keychain access or fix `secrets.toml` permissions), then choose **Check again**. If the server stopped, choose **Restart server**. An already running server keeps using the value it read at startup.
- **Could not read stored sign-in:** Open the sign-in panel for the failing layer, repair keychain or file access, then choose **Restart server**. Restart may prompt for keychain access; passive health checks do not. Do not start a new sign-in just to recover from a denied prompt.
- **Couldn't read the client secret:** Open **Fix the client secret**, repair access, then choose **Sign in** again. This is separate from reading a stored sign-in; restarting does not retry it.
- **Unexpected backend or lost encryption key:** Restore access to the original backend and restart PAG. If you switched backends intentionally or cannot recover the encryption key, re-enter missing secrets and sign in again at each affected layer.
- **Ended sign-in:** Sign in again at that layer, or remove it to use a broader stored sign-in when the panel offers that choice.
- **Changed alias, URL, or project identity:** Sign out before changing these or deleting the last server definition by hand. Otherwise, an old sign-in stays on disk unreachable from PAG. Deleting a server in the dashboard removes only the project sign-in, not local or global sign-ins. Revoke unreachable grants at the provider.

## Good practices

- Commit `.pag/config.toml` freely — it holds secret *names* and non-secret OAuth settings, never credential values.
- Use project- or local-scoped credentials when different projects or checkouts need separate accounts.
- On shared or CI machines, prefer `<ALIAS>__<SECRET>` environment variables over the plaintext fallback file.
- Never paste OAuth callback URLs or client secrets into chat.
