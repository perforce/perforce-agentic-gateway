# Configuration and credential layers

PAG uses three layers, from most to least specific:

| Layer | Reach | Configuration file |
| --- | --- | --- |
| Local | This checkout | .pag/config.local.toml |
| Project | This project; stored credentials are shared across its checkouts on this machine | .pag/config.toml |
| Global | All your projects on this machine | Your [global PAG configuration file](configuration.md) |

## Configuration: edit the file for the layer

The dashboard's Config tab shows the effective configuration, but its saves write to the **project** file. Adding ?layer=global to /servers/github/config does not change where Save writes. To change global or local settings, edit that layer's file directly. A more specific setting can still override your change. See [Configuration](configuration.md) for the file paths and merge rules.

## Credentials: select the layer in the dashboard

| Page | Project | Local | Global |
| --- | --- | --- | --- |
| Secrets | /servers/<alias>/secrets | /servers/<alias>/secrets?layer=local | /servers/<alias>/secrets?layer=global |
| Sign-in | /servers/<alias>/signin | /servers/<alias>/signin?layer=local | /servers/<alias>/signin?layer=global |

These URLs target a **credential** layer, not a configuration file. The target can differ from the layer currently in use. For example, a globally configured server can use a project secret or a checkout-specific sign-in. Saving a global credential does not replace a narrower one; removing a narrower credential can expose a broader one.

PAG looks for credentials in local, project, then global order. Only eligible [secret slots](secrets.md#environment-variable-fallback) can fall back to the environment. [Sign-ins](sign-in.md) have no environment fallback. A read error isn't a missing credential, and an ended sign-in doesn't switch accounts automatically.

The sign-in panel's **Save and sign in** action is an exception to the credential-only rule: it saves the Client ID and optional client secret at the project layer, then starts sign-in at the selected layer. To share a client across projects, edit its global configuration and enter its client secret on the global **Secrets** page.
