# 299: The browser build streams a self-hosted site's disc

Status: current
Checked: 2026-12-29

`port/web/host/` (README there) is a Cloudflare Worker that serves the browser build, runs this
repository's online server and streams the owner's own disc image behind a private key.
`port/web/www/disc_remote.js` and `disc_store.js` read it in 256 KiB blocks and keep the browser's
copy. It comes from a fork's earlier self-hosted branch, cut down to disc streaming: the key is
never written into the public page, and there is no online disc check (the browser build does not
run one). The image is never committed.

## Checks

- `node port/web/check_disc_store.mjs` passes.
- `wrangler dev` of the staged site, headless Chromium: a wrong key is refused, the game boots from
  the streamed disc and draws the title screen, the whole image is kept and reused on the next visit.
- Not deployed. Not tried on a real GPU or a phone.

Building on Linux needed Windows-style tool names (`clang.exe`, `wasm-opt.exe`) on the paths the
scripts hardcode.
