# Sharing dashboards

You can share a dashboard with another project — even with a co-worker using different MCP server names on another machine. This page covers **export** (packaging a dashboard into a single file) and **import** (installing one into a project).

To share with teammates in the same project, skip this page and commit `.pag/dashboards/` to version control. See [Sharing within a project](dashboards.md#sharing-within-a-project).

- [Why export exists](#why-export-exists)
- [Exporting](#exporting)
- [Importing](#importing)
- [Importing the same dashboard twice](#importing-the-same-dashboard-twice)
- [The trust decision](#the-trust-decision)
- [Other import refusals](#other-import-refusals)
- [Upgrading a dashboard built before portability](#upgrading-a-dashboard-built-before-portability)
- [What the export file carries](#what-the-export-file-carries)
- [Limits](#limits)

## Why export exists

A dashboard's code calls its MCP servers by alias — the name configured when you built it. A dashboard written against `p4` breaks in a project that calls the same server `perforce`.

An exported dashboard therefore carries a portable list of **servers this dashboard needs**. Import reads that list and checks whether the receiving project can satisfy it. The recipient maps each entry to a local server alias, and PAG translates the names at runtime without rewriting dashboard code.

That list is something your assistant declares — PAG does not read the dashboard's code to guess it. See [Declaring requirements](dashboards.md#declaring-requirements).

## Exporting

Export runs in two steps, whether you use your assistant or the browser:

1. **Preview.** PAG works out the list of servers the dashboard needs from your configuration and shows it to you without writing files.
2. **Confirm.** You approve or edit the list, and PAG writes the archive.

The review step matters because PAG's derived list is only a best guess from your configuration. PAG cannot know that your hand-configured `internal-api` server matches a recipient's `api`, or which credentials they must supply. Read every entry before you confirm.

Each entry can carry a **note**, which is free text for whoever imports the dashboard. That note is the only place to tell them things like "you'll need your own P4 credentials". PAG neither prompts you for it nor checks what you wrote.

### What never travels

PAG leaves credentials and machine-specific settings out of the export. Tokens, API keys, secret names and values, environment variables, request headers, mounted volumes, and your per-server tool filters are all excluded.

One caveat: for a custom server, PAG copies the command, arguments, URL, image name, and transport verbatim so the recipient can recreate it. PAG does not scan or redact those values, so never put a credential in one. A credential embedded there travels in the export file.

### Export with your assistant

Ask for it:

> "Export the server-overview dashboard."

The assistant shows each server the dashboard needs, where it comes from, and any note. Once you confirm, PAG writes the archive to your project:

```text
.pag/
  exports/
    server-overview.zip
```

You don't choose the path — it is always `.pag/exports/<dashboard name>.zip`.

- **Git ignores `.pag/exports/`.** PAG adds the `.gitignore` entry for you.
- **Export overwrites an existing file at that path**, and the report tells you so. Move the old file first if you want to keep it.
- **Export never uploads files.** It creates a local archive; sending it to your recipient is up to you.

### Export from the browser

Open the dashboard gallery, then open the actions menu on a dashboard's card or its own page and choose **Export**.

The page lists one row per required server, with badges for its source and version range. A notice also lists what PAG leaves out of the archive. The download action streams a `.zip` to your browser's downloads without writing into your project.

### Before you download

The list can come back with warnings, which the browser groups under **Before you download**. None of them block the download by themselves:

| Warning | What it means |
| --- | --- |
| An entry is incomplete | PAG could not determine a required export field, usually from an uncached catalog or unpinned version. **Supply the value yourself, or PAG refuses the export when you confirm.** |
| An entry has an invalid value | A value PAG worked out does not parse, typically a version pin. It travels as written. Fix the entry or the pin. |
| A local component takes priority over a shared one | A component name exists both in the dashboard's own directory and in your shared components. The archive carries the dashboard's own file. |
| The content is over a size or file-count limit | A warning in the preview, and a refusal when you confirm. Almost always your shared components — the warning names their contribution. |

The first of those is worth re-reading. An incomplete entry in the preview predicts a hard refusal when you confirm, so don't hand the list straight back without looking at it.

### When PAG refuses an export

If the dashboard lacks the metadata export needs, PAG refuses the whole dashboard. Either you built it before PAG v2026.6, or something damaged its stored metadata. Either way, ask your assistant to upgrade it so it records the missing metadata. See [Upgrading a dashboard built before portability](#upgrading-a-dashboard-built-before-portability). If the dashboard lives in version control, try restoring it there first.

The remaining refusals name a single entry or file:

| Condition | What to do |
| --- | --- |
| An entry points at `pag` or `ui_builder` | Those are PAG's own and are never installable dependencies. Remove the entry or point it at a real server. |
| An entry points at a server that isn't in your configuration | Correct the declaration or the configuration. Validating the dashboard lists every name that has drifted. |
| PAG can't determine where a server comes from | Its catalog isn't cached, or a version doesn't resolve. Refresh the catalog and export again — the browser offers a **Refresh the catalog** button inline. |
| Over a size limit | See [Limits](#limits). PAG leaves any existing export file at the destination intact. |
| A file naming conflict | A file named `components` where PAG needs a directory, or two names differing only in letter case. Rename one and export again. |

## Importing

Import runs in two steps, whether you use your assistant or the browser:

1. **Stage.** PAG copies the dashboard file into a holding area and runs every automated check without publishing anything.
2. **Review and decide.** You inspect the files, resolve collisions, map each required server to your own, and decide whether to trust it. Confirming trust writes the dashboard.

Every automated check runs in the first step, before PAG prompts you. If a file fails any check, PAG refuses it and discards it.

Each running PAG process stages one import at a time, shared between the browser and your assistant. Staging a second dashboard file displaces the first, and the displaced one's next step tells you it is no longer staged.

### What your project needs first

Before any human step, import checks that your project can satisfy the servers the dashboard needs. If a server is missing or incompatible, PAG refuses the import and discards the staged file. There is no mid-import remediation: fix your configuration through the normal flows, then stage the file again.

| Refusal | What to do |
| --- | --- |
| A Perforce server is missing | Add it from the catalog and enable it, then import again. |
| A server from a third-party registry is missing | Add a registry that supplies it, add the server, enable it, then import again. |
| No suitable server exists for one the exporter configured by hand | Create and enable it using the recorded details as guidance, then import again. PAG cannot verify that kind of match for you. |
| A server's version doesn't match | You have the server, but your pinned version is outside the range the dashboard needs. The refusal names a version that would work, or tells you to refresh the catalog first. |
| A catalog is unavailable | Refresh it and try again. |

An unsatisfied requirement is not always your problem — the file you received can equally be at fault, and PAG says so. Only whoever exported the dashboard can author a corrected one.

Import never changes your configuration. It does not create a server, add a registry, or ask for a secret.

### Import with your assistant

Ask for the import and name the file:

> "Import the dashboard in ~/Downloads/server-overview.zip."

The path can be absolute, start with `~`, or be relative to the project. The file does not need to live inside the project — it usually stays in your downloads folder.

That first call publishes nothing. Instead, PAG returns a review: required servers with candidate aliases, every archive file, and the trust warning.

Mapping required servers to your own aliases works as a conversation. Chat sessions offer no guaranteed picker, though some harnesses have interactive prompt tools your assistant can use.

Where PAG matched a requirement to exactly one of your servers, the review says so. Otherwise, your assistant suggests a match and marks it as its own proposal rather than a PAG check. When it has no basis to choose, it asks you.

Once you decide, your assistant makes a second call, and **that second call is the trust grant** that writes the dashboard. It must name a server for every entry, including automatic matches; PAG refuses any omission.

No abandon step exists or matters. The next import, PAG exit, or next startup clears any staged import you leave behind.

### Import from the browser

From the dashboard gallery, use the **Import** action in the page header. It is a gallery-level action, not something on an individual card.

The browser spreads the two steps over four screens:

1. **Upload** the `.zip`.
2. **Resolve the collision**, if the incoming dashboard clashes with one you already have.
3. **Point each required server** at one of your own.
4. **Review and trust** the dashboard, which is also the confirmation that writes it.

The review itself is on that fourth screen. The two screens before it ask you questions; they do not show you the dashboard.

Each screen has its own URL and the staged import survives a refresh. Refreshing the trust screen returns you to the screen before it, so the final review stays a forward-only step. **Cancel import** is available on every screen after upload.

### Pointing required servers at your own

The browser always shows one row per required server. When a requirement matches one enabled server, PAG prefills that row and marks it automatic, while letting you edit it. PAG never offers its own aliases (`pag` and `ui_builder`).

When multiple servers match, or when the exporter configured a custom server, you pick one yourself. You must choose a match for every custom server before continuing, and that choice does real work:

> Choosing a server here is your own assertion that it is the one this requirement describes. PAG has not verified that, and it has not checked whether the server exposes the capabilities this dashboard calls.

If your project configures no server the step can offer, it says so, and you'll need to stop, add the server, and import again.

## Importing the same dashboard twice

PAG tracks a dashboard's identity separately from its name, so it can recognize a newer copy of a dashboard you already have. Renaming a dashboard keeps that identity; duplicating one creates a new one, so a duplicate counts as a different dashboard.

Two independent questions decide what the collision step offers:

- Does a dashboard you already have share the incoming dashboard's identity?
- Does the incoming dashboard's name clash with one you already have?

| Your situation | What you get |
| --- | --- |
| One dashboard of yours is the same dashboard | A choice: **Replace** it, or **Import as new** |
| More than one is | **Replace is not offered.** Import as new is the only path, and a notice names the dashboards |
| Only the name clashes | Unrelated dashboards. Pick a different name |
| Nothing matches | The step never opens |

**Replace** is wholesale, with no merge or in-place update. It deletes the target dashboard and writes the imported one under the target's own name:

```text
This permanently deletes the server-overview dashboard and all its files,
then writes the imported dashboard in its place. Any local changes you made
to that dashboard are lost. PAG keeps no prior revision, so the only way back
is restoring it from version control. A dashboard that is not in version
control cannot be recovered.
```

A replaced dashboard goes back to waiting for your trust review. The decision you made last time does not carry over.

**Import as new** gives the copy a fresh identity and asks you for a URL name. Future imports treat it as a separate dashboard.

Nothing warns you at authoring time if two local dashboards share an identity. Instead, import withdraws the **Replace** offer. Get back to one copy: delete the extra, restore one from version control, or duplicate one (creating a new identity) and delete its source.

## The trust decision

An imported dashboard **waits for your trust review**. It will not render or run until you have read it and chosen to trust it.

The dashboard's reach is your reach, and the judgment has to be yours:

> **Unrestricted access to your MCP servers**
>
> This dashboard executes arbitrary code and will have unrestricted access to your PAG MCP servers.

The dashboard can call any tool PAG exposes on any server you have enabled, with nothing stopping to ask you per call. Per-server tool filters still apply. Confirming trust is the same judgment you would apply to code a teammate committed.

The review shows the servers the dashboard needs and every file in the archive. That listing is the whole archive, including every component the exporter's project happened to carry. If you want to read the code first, stop there and inspect the `.zip`.

Confirming trust is what writes the dashboard. The decision is not recorded anywhere, so trustworthiness stays your judgment rather than something an export file can claim for itself.

### Keep your AI client asking

Nothing renders until a second, separate step publishes the dashboard. What PAG can see of the human behind that step differs by path:

- **In the browser**, the confirm action *is* the publishing request. The review and the write are one step.
- **With your assistant**, PAG sees a second tool call and nothing about the human behind it. It cannot tell a decision you made from one made on your behalf.

So your AI client's approval prompt is where a gate on that call belongs. The first call only reads the file and reports; the second is the one worth putting in front of a human.

Two things to keep in mind:

- **Check that your AI client asks you before running a tool, and keep it asking for this one.** If it runs tools unprompted, the publishing call runs unprompted too.
- **Staging and publishing are the same tool.** An always-allow granted at the harmless first call covers every publishing call after it, including ones for dashboards you haven't seen.

## Other import refusals

| Condition | What to do |
| --- | --- |
| There is no file at the path your assistant named, or PAG can't read it | Correct the path and import again. If the file is there, grant PAG read access or copy it somewhere PAG can read. |
| The archive isn't safe to unpack | Export the dashboard again. PAG does not report which check failed. |
| The file is larger than import accepts | See [Limits](#limits). |
| A browser upload didn't carry exactly one file | Choose exactly one file and upload again. |
| The list of servers the dashboard needs isn't valid | The refusal lists every problem. No change of yours fixes this — only whoever exported the dashboard can author a corrected file. |
| A newer PAG version created the file | Either upgrade PAG, or get a corrected file. |
| The dashboard expects a runtime this PAG doesn't serve | Same two options. "Unsupported" means "not in the served set", not necessarily "old". |
| The import you were working on is no longer staged | Another step completed, cancelled, or displaced it. Stage the file again. Open the dashboard gallery to check whether an earlier import landed. |
| The dashboard you were replacing changed | It vanished or no longer matches the staged identity. PAG wrote nothing. |
| The write timed out | PAG wrote nothing. Import the same file again. |
| The cache and the project are on different drives | Put the project's cache directory on the same drive as the project, then import again. |

## Upgrading a dashboard built before portability

A dashboard created before PAG v2026.6 has no recorded identity and no list of required servers. It keeps rendering fine, but you **cannot export or duplicate it** until you upgrade it.

Upgrading is a one-time act, and only your assistant can do it — there is no button for it in the browser. PAG hands you the exact prompt to paste:

```text
This dashboard cannot be exported: it was created by an old version of the
Perforce Agentic Gateway. Ask your AI agent to upgrade it. Paste this exactly:

"Use the dashboard update tool (ui_builder__update_dashboard) to upgrade the
server-overview dashboard."

The agent will analyze the dashboard to determine which MCP servers it uses,
confirm the list with you, and record it. If this dashboard is in version
control, upgrade it once and commit: upgrading it again elsewhere would give
the same dashboard two different identities.
```

**Upgrade once, commit the result, and have every other checkout pull it.** Upgrading the same dashboard independently in two checkouts gives the two copies different identities. Import then treats them as unrelated dashboards and never offers to replace one with the other.

Until you upgrade a dashboard, your assistant cannot change its metadata without also declaring its required servers. Browser edits to title, description, type, and tags stay available throughout. There is no bulk upgrade; upgrade each dashboard individually.

## What the export file carries

The archive is a plain `.zip` holding the dashboard's own files — its metadata, its code, its styles — plus every component it can reach.

That component set is the exporter's **entire pool of shared components**, not just the ones this dashboard uses. Two consequences:

- An imported dashboard carries a full copy of the exporter's shared components. Importing five dashboards from the same person means five copies.
- The file listing on the trust step is correspondingly long, and most of it is usually shared components.

An imported dashboard's components land private to that dashboard. **Import never writes to your shared components** and never overwrites one of yours.

Nothing re-checks the servers a dashboard needs after it lands. If you later disable or remove one, you'll see the dashboard fail when it next tries to call it.

Re-exporting the same dashboard produces an equivalent archive, not a byte-identical one. Don't diff two export files to check whether a dashboard changed.

## Limits

The same three limits apply in both directions:

| Limit | Value |
| --- | --- |
| Archive size | 32 MiB |
| Unpacked size | 128 MiB |
| File count | 512 files |

When a limit is hit on export, the message names your shared components' contribution, because that is almost always what pushed it over. Trimming the shared pool is the usual fix.
