# Installing through Git

For the main agent, when `operations.md` picks the Git route.

`<archive>` is the `.tgz` from `npm run build`. `<repo>` is the synced
repository's working tree; unknown → ask the user. `<dir>`, first match
wins:

- the directory in `<repo>/custom_viz_plugins/` whose
  `custom_viz_plugin.yaml` has this viz's `identifier`
- the project root, when it already sits in `<repo>/custom_viz_plugins/`
- `<repo>/custom_viz_plugins/<plugin name>`, `/` and `@` turned into `_`

1. Stop unless `tar -tzf "<archive>"` lists `metabase-plugin.json` and
   `dist/index.js`, and `<repo>` has no uncommitted changes outside
   `<dir>`.
2. Ask which branch the instance syncs (default: the remote's default
   branch), update it, and start a new branch from it. Never commit to
   the synced branch.
3. Put the archive's files in `<dir>`. `<dir>` is the project root →
   skip the `rm`.

   ```bash
   rm -rf "<dir>/dist" "<dir>/metabase-plugin.json"
   mkdir -p "<dir>" && tar -xzf "<archive>" -C "<dir>"
   ```

4. Write `<dir>/custom_viz_plugin.yaml` exactly as below, `files` being
   `tar -tzf "<archive>" | sort`. No quotes, no comments: another
   spelling imports, but leaves the instance with an unpushed change
   that blocks its next pull.

   ```yaml
   files:
   - dist/assets/icon.svg
   - dist/index.js
   - metabase-plugin.json
   identifier: <plugin name>
   serdes/meta:
   - model: CustomVizPlugin
   ```

5. Show the user the branch and `git status` and get their yes: this
   publishes to a shared repository. Commit the YAML and the paths in
   `files`, added with `git add -f` since the scaffold ignores `dist/`.
   Push, then open a pull request or hand the branch over.
6. Tell the user the viz arrives, enabled, once the branch is merged
   and the instance pulls: "Pull changes automatically", or an admin's
   "Pull changes now".
