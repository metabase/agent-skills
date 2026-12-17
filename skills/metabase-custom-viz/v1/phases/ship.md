# Ship — package the viz

Executor: main agent.
Input: none.
Output: `<plugin name>-<plugin version>.tgz` (`operations.md`), then
either the viz committed to the synced repository or upload
instructions.

Read: `references/operations.md`, `references/project.md`.

1. Icon: ask once — the user replaces `public/assets/icon.svg`
   themselves, describes one for you to draw (per `project.md`, Files),
   or keeps the default.
2. Ask the user to stop the dev server, then run `npm run build`. Build fails → show the
   error verbatim and stop; no auto-recovery.
3. Install: pick the route in `operations.md`, Installing the packaged
   viz. Git → run its steps. Upload → hand off the archive path, the
   requirements from Connecting Metabase, the upload steps and the docs
   link. Never tell the user to upload in Admin on a read-only
   Git-synced instance.
