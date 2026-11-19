# Secrets

Many MCP servers need credentials — API keys, tokens, passwords. PAG keeps these out of your config files, out of version control, and out of your AI conversations.

## How secrets are entered

Secrets are entered through the **dashboard**, not through chat. When a server needs a secret that isn't set:

- If your assistant is enabling the server, it replies with a dashboard link for secret entry. Open it, enter the value, done.
- In the dashboard, each server's secret entry page (linked from its Config tab) shows each required secret, whether it is set, and forms to enter or replace values.

Your AI assistant never sees secret values — config files reference secrets by *name only*.

## Where secrets are stored

PAG selects one backend at startup: macOS Keychain, Windows Credential Manager, or Linux Secret Service when available; otherwise it uses a plaintext `secrets.toml` file in its data directory. Keep the file private (mode `0600` on Unix). The dashboard names the active backend.

PAG does not look in the other backend for missing values, switch after a read error, or copy credentials when you switch. If PAG selected the file unexpectedly, restore keychain access and restart PAG. If you're intentionally switching, re-enter missing values in the dashboard. Existing project and global secrets keep working if they're in the selected backend; a secrets file left behind is not deleted.

## Choose a layer

| Lookup order | Layer | Where the value is shared |
| --- | --- | --- |
| 1 | `local` | This checkout only |
| 2 | `project` | This project's checkouts on this machine |
| 3 | `global` | Projects on this machine using the same alias and secret slot |
| 4 | `env` | This PAG process's environment, for eligible slots only |

The first available value wins, regardless of which config file declares the slot. The secret page defaults to project scope. Use its layer links or open `/servers/<alias>/secrets?layer=local` or `?layer=global` to edit another layer. The badge shows the layer PAG **uses**, which may differ from the one you're **editing**. Removing a value removes it only at the selected layer, so a broader stored value can take over.

### Missing vs. unreadable

PAG only looks in the next layer when a value isn't found. **Could not read secret** is not **Not set**: a read error blocks lookup at that point instead of silently using a broader credential. Follow the page's repair guidance (for example, allow keychain access or repair file permissions), then choose **Check again**. If the server stopped because it couldn't read a secret, choose **Restart server** after repairing access. An already running server can keep using the value it read at startup.

### Environment variable fallback

Eligible top-level secret inputs and declared secret names can fall back to `<ALIAS>__<SECRET>`. Uppercase the alias, replace dashes with underscores, then append two underscores and the secret name. For example, set `MY_TOOL__TOKEN` in the environment launching PAG for server `my-tool` and slot `TOKEN`. Change these values outside PAG. Nested template variables and the [OAuth client secret](sign-in.md#when-the-provider-asks-for-a-client-id) do not use this fallback.

## How servers receive secrets

Depends on the server kind:

- **Local command / container servers** — secrets are injected as environment variables in the server's process.
- **Remote HTTP servers** — secrets are substituted into headers using `${NAME}` placeholders:

  ```toml
  [servers.internal-api]
  url = "https://mcp.example.internal/v1"
  secrets = ["API_TOKEN"]

  [servers.internal-api.headers]
  Authorization = "Bearer ${API_TOKEN}"
  ```

Registry servers declare their secrets in their catalog metadata, so PAG knows what to prompt for. For custom servers, list the secret names in the `secrets` field as above. After the custom server has been added with a required set of secrets, you will be able to input them using the web UI the same as registry provided servers.

## Good practices

- Commit `.pag/config.toml` freely — it holds secret *names*, never values.
- Use project-scoped secrets when different projects need different credentials.
- On shared/CI machines, prefer `<ALIAS>__<SECRET>` environment variables over the fallback file.
