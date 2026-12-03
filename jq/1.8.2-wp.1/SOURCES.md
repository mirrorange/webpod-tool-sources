# Sources of @webpodjs/tool-jq@1.8.2-wp.1

- jq 1.8.2: https://github.com/jqlang/jq/releases/download/jq-1.8.2/jq-1.8.2.tar.gz (sha256 71b8d6e8f5fe81f6c6d0d110e3892251f6ce76ed095abd315e26e6e1193af3af).
- Oniguruma 6.9.10 (BSD-2-Clause): the release tarball's vendor/oniguruma.
- decNumber 3.68 (ICU): the release tarball's vendor/decNumber.
- The recipe: https://github.com/mirrorange/webpod/tree/4b3ed092cda67f49ec29702b6f01535990405f11/scripts/tools/jq (`build.sh`), with webpod's
  `scripts/tools/common/` (`crt-cwd.c`: the working directory from `PWD`).
  Rebuild: `scripts/tools/build.sh jq <out>` in webpod at commit 4b3ed092cda67f49ec29702b6f01535990405f11.
- Toolchain: wasi-sdk 34.0 (github.com/WebAssembly/wasi-sdk, the release's linux tarball, sha256 in `common/toolchain.sh`).
- `bin/jq.wasm`: 1542874 bytes, sha256 8d0358b37fbe138e661931e47ecab4fe91cab944a1a6ca49e239f41295e33f80.
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/jq/1.8.2-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-jq-1.8.2-wp.1-source.tar`).
