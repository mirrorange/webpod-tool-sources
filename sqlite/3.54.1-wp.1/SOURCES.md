# Sources of @webpodjs/tool-sqlite@3.54.1-wp.1

- SQLite 3.54.1: https://sqlite.org/2026/sqlite-autoconf-3540100.tar.gz (sha256 926ef8d3eab93fbf6e06011901273eec076b25594a4e1cdadd50c987f4f6d64e).
- zlib 1.3.2 (Zlib): https://github.com/madler/zlib/releases/download/v1.3.2/zlib-1.3.2.tar.gz (sha256 bb329a0a2cd0274d05519d61c667c062e06990d72e125ee2dfa8de64f0119d16).
- The recipe: https://github.com/mirrorange/webpod/tree/4b3ed092cda67f49ec29702b6f01535990405f11/scripts/tools/sqlite (`build.sh`), with webpod's
  `scripts/tools/common/` (`crt-cwd.c`: the working directory from `PWD`; `webpod-posix.c`: what wasi-libc lacks).
  Rebuild: `scripts/tools/build.sh sqlite <out>` in webpod at commit 4b3ed092cda67f49ec29702b6f01535990405f11.
- Toolchain: wasi-sdk 34.0 (github.com/WebAssembly/wasi-sdk, the release's linux tarball, sha256 in `common/toolchain.sh`).
- `bin/sqlite3.wasm`: 2673299 bytes, sha256 1b3275d2df3fa167bfcb13c8d80df5af478f65aaaf5fd002f5dc7b4746555712.
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/sqlite/3.54.1-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-sqlite-3.54.1-wp.1-source.tar`).
