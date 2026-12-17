# Operations

For the main agent only: dev server, Metabase connection, installing
the packaged viz, reading a question, renaming, user edits.

## Dev server

The user runs it in their own terminal and keeps it open: `npm run dev`
rebuilds `dist/` on save, serves it at `http://localhost:5174` (setup
landing page at `/`) and notifies Metabase over SSE at `/__sse`. Never
start or stop it yourself.

```bash
curl -sf http://localhost:5174/metabase-plugin.json -o /dev/null && echo up || echo down
lsof -ti :5174   # pid holding the port
```

**Check running:** down → ask the user to run `npm run dev` in a
terminal in the project folder and keep it open. Down while the port is
held → tell the user which process holds it (`lsof`).

`npm run build` produces `<plugin name>-<plugin version>.tgz` in the
project root (`<plugin name>` is `"name"` in `metabase-plugin.json`,
`<plugin version>` is `"version"` in `package.json`) and needs the dev
server stopped (Ctrl+C in its terminal).

## Connecting Metabase

Requirements: Metabase with a Pro or Enterprise token. Dev mode also
needs it started with `MB_CUSTOM_VIZ_PLUGIN_DEV_MODE_ENABLED=true`,
which only works on a Metabase the user runs themselves (Metabase Cloud
can't load a dev server). No such instance → tell the user to run one
on a version within `metabase.version` in `metabase-plugin.json`, with
`MB_CUSTOM_VIZ_PLUGIN_DEV_MODE_ENABLED=true` and
`MB_PREMIUM_EMBEDDING_TOKEN=<token>`.

`<metabase>` is the instance origin, e.g. `http://localhost:3000`.
Take it from, first match wins: a question URL the user gave; the
`metabase` MCP server URL (`claude mcp get metabase`, drop the
`/api/metabase-mcp` path). Known → every `<metabase>` path you give
the user is a full clickable URL. Unknown → give the menu path instead
(e.g. Admin → Custom visualizations → Development), never a
`<metabase>` placeholder.

Dev mode:

1. Open `<metabase>/admin/settings/custom-visualizations/development`
   and set the dev server URL to `http://localhost:5174`
   (`http://host.docker.internal:5174` when Metabase runs in Docker; on
   Linux the container needs
   `--add-host=host.docker.internal:host-gateway`).
2. Open a question matching the data shape (the question from refine
   known → its URL, `<metabase>/question/<id>`) and pick the viz in the
   visualization picker, under Custom visualizations.

Live check, for the user once the viz shows: hover a mark, then move
off it — the tooltip disappears; click a mark — the drill menu opens;
switch to the dark theme — everything stays readable; put it on a
dashboard and resize the window — it keeps the card's size.

A read-only Git-synced Metabase (Installing the packaged viz) registers
no dev server: dev mode needs another instance.

Packaged, on any Metabase with the token, Cloud included: Installing
the packaged viz, then step 2.

Docs: https://www.metabase.com/docs/latest/developers-guide/custom-visualizations

## Installing the packaged viz

Two routes. Since Metabase 67 a custom visualization is Git-synced
content, like a dashboard or a data app.

- **Git** — the instance syncs its content from a Git repository and
  keeps it read-only: the whole instance, or only its synced branch
  (often a protected main). A viz changes only in the repository
  there: Admin refuses the upload with "You don't have permissions to
  do that." Never send the user to upload on such an instance.
- **Upload** — every other instance. On a Git-synced instance that
  accepts the upload, the viz then shows among the changes to push from
  Metabase.

Git when any holds: the user says the instance is Git-synced or
read-only; an upload failed with that message; the project sits inside
a synced repository (`git rev-parse --show-toplevel` has
`custom_viz_plugins/`, `data_apps/` or `collections/`). Only the last
one holds → confirm the route and the repository with the user before
writing anything: other repositories have such directories too. None
holds → Upload, and name the Git route in one line in case the upload
is refused.

### Upload

Open `<metabase>/admin/settings/custom-visualizations`, Add a
visualization, upload the `.tgz`.

### Git

`<archive>` is the `.tgz` from `npm run build`. `<repo>` is the synced
repository's working tree; not on disk → ask the user for its path.
`<dir>`, first match wins:

- the directory in `<repo>/custom_viz_plugins/` whose
  `custom_viz_plugin.yaml` holds this viz's `identifier`;
- the project root, when its parent is `<repo>/custom_viz_plugins`
  (source kept beside the bundle);
- `<repo>/custom_viz_plugins/<plugin name>`, any `/` or `@` in the name
  turned into `_`.

Metabase identifies the viz by the YAML, not by the directory name.

1. Check before writing: `tar -tzf "<archive>"` lists
   `metabase-plugin.json` and `dist/index.js`, and `<dir>` is a full
   path under `<repo>/custom_viz_plugins/`. Either fails → stop.
2. In `<repo>`: uncommitted changes outside `<dir>` → stop and ask.
   Ask the user which branch the instance syncs (default: the remote's
   default branch), update it, and start a new branch from it. Never
   commit to the synced branch itself.
3. Replace the bundle with the archive's files. The archive holds
   exactly what Metabase reads: `metabase-plugin.json`, `dist/index.js`
   and the icon under `dist/assets/`. Never copy the project's own
   `metabase-plugin.json`: only the packed one carries `sdk.version`.

   ```bash
   rm -rf "<dir>/dist" "<dir>/metabase-plugin.json"
   mkdir -p "<dir>" && tar -xzf "<archive>" -C "<dir>"
   ```

   `<dir>` is the project root → skip the `rm`: the build already wrote
   `dist/`, and extracting only swaps in the packed manifest.
4. Write `<dir>/custom_viz_plugin.yaml`, character for character as
   an export from Metabase writes it: these three keys in this order,
   no quotes, no comments, one newline at the end. `files` is every
   path of `tar -tzf "<archive>" | sort`; `identifier` is
   `<plugin name>`, same case. Only a name YAML would not read as a
   string (`2024`, `true`, `null`) takes single quotes.

   ```yaml
   files:
   - dist/assets/icon.svg
   - dist/index.js
   - metabase-plugin.json
   identifier: <plugin name>
   serdes/meta:
   - model: CustomVizPlugin
   ```

   Any other spelling still imports, but the instance then counts the
   viz as a local change that isn't pushed and refuses its next pull.

5. Show the user the branch and `git status`, and get their yes before
   the commit and the push: this publishes to a shared repository.
   Commit `custom_viz_plugin.yaml` and the paths in `files`, added with
   `git add -f`: the scaffold's `.gitignore` hides `dist/`, and a viz
   pulled without `dist/index.js` lands in error. `<dir>` is the
   project root → ask whether to commit the source too. Push the
   branch and open a pull request, or hand the branch over when you
   can't.
6. Tell the user the viz reaches Metabase once the pull request is
   merged and the instance pulls: by itself with "Pull changes
   automatically" on, otherwise an admin runs "Pull changes now".

A new viz arrives enabled. Removing `<dir>` in the repository removes
the viz from the instance on the next pull.

## Reading a question

Only through the Metabase MCP server: the HTTP API needs the user's
login, so never call it. MCP tools available → `get_content` for the
question's columns and types, `run_saved_question` for sample rows. Not
available → offer to connect it, or take a verbal description:

1. In Metabase: Admin → AI → MCP → turn on **MCP server** (AI features
   must be on); Admin → Settings → General → **Site URL** is the address
   the user opens Metabase at.
2. In a terminal:
   `claude mcp add metabase <metabase>/api/metabase-mcp --transport http --scope user`
3. Restart Claude Code, run `/mcp` → `metabase` → Authenticate, log in
   and approve in the browser.

## Renaming

Change together: `"name"` in `metabase-plugin.json`, `"name"` in
`package.json`, and `getName` in `src/index.tsx` when it returns a
display name. Warn the user first: saved questions reference this viz
as `custom:<old name>` and keep its settings under `custom:<old name>:`,
so they never move to the renamed viz: they stay on the old plugin while
it is installed and fall back to a default visualization once it is
removed. Never rename the project directory yourself — it is the
session's working directory; tell the user to stop the dev server,
rename it, and start the dev server again.

## User edits

Code written by you or your subagents this session, or changed by a
`.claude/fix-log.md` entry and still matching what the entry describes,
is yours; everything else in `src/index.tsx`
is the user's, including code this session has no memory of writing
(new session, after compaction). Never silently revert or rewrite user
code — show the diff and ask.
