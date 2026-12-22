# Installing through Git

For the main agent, when `operations.md` picks the Git route.

`<archive>` is the `.tgz` from `npm run build`. `<repo>` is the synced
repository's working tree; unknown → ask the user. `<dir>`, first match
wins:

- the directory in `<repo>/custom_viz_plugins/` whose
  `custom_viz_plugin.yaml` has this viz's `identifier`
- the project root, when it already sits in `<repo>/custom_viz_plugins/`
- `<repo>/custom_viz_plugins/<slug>`: `<plugin name>` in lower case,
  each `/` turned into `__SLASH__`, then everything but letters,
  digits, `_` and `.` turned into `_`, `-` included (`my-viz` →
  `my_viz`, `@acme/heat-map` → `_acme__SLASH__heat_map`)

1. Stop unless `tar -tzf "<archive>"` lists `metabase-plugin.json` and
   `dist/index.js`, and `<repo>` has no uncommitted changes outside
   `<dir>`.
2. Ask which branch the instance syncs (default: the remote's default
   branch) and fetch it. Never commit to the synced branch. Then pick
   the branch to work on:
   - `<dir>` is the project root → the viz source is on the user's
     current branch, so keep it: stay on that branch, or
     `git switch -c` from it when it is the synced branch, then merge
     `origin/<synced branch>` in; conflict → stop and ask the user. A
     new branch from the synced branch would ship the new bundle with
     the old source, or with none.
   - otherwise → start a new branch from `origin/<synced branch>`.
3. Put the archive's files in `<dir>`. `<dir>` is the project root →
   skip the `rm`.

   ```bash
   rm -rf "<dir>/dist" "<dir>/metabase-plugin.json"
   mkdir -p "<dir>" && tar -xzf "<archive>" -C "<dir>"
   ```

4. Write `<dir>/custom_viz_plugin.yaml` exactly as below. `<icon>` is
   `"icon"` in `metabase-plugin.json`; no icon → leave that line out.
   No comments, and no quotes but one case: `<plugin name>` starts with
   `@` → single quotes, `identifier: '@acme/heat-map'`. Another
   spelling imports, but leaves the instance with an unpushed change
   that blocks its next pull.

   ```yaml
   files:
   - dist/assets/<icon>
   - dist/index.js
   - metabase-plugin.json
   identifier: <plugin name>
   serdes/meta:
   - model: CustomVizPlugin
   ```

5. Show the user the branch and `git status` and get their yes: this
   publishes to a shared repository. Commit the YAML and the paths in
   `files`, added with `git add -f` since the scaffold ignores `dist/`.
   `<dir>` is the project root → the source lives in `<repo>` too:
   commit it with them, whatever `.gitignore` lets through, never the
   `.tgz`. `git push -u origin <branch>`, never a bare `git push`: a
   branch made from `origin/<synced branch>` tracks it. Then open a
   pull request or hand the branch over.
6. Tell the user the viz arrives, enabled, once the branch is merged
   and the instance pulls: "Pull changes automatically", or an admin's
   "Pull changes now".
