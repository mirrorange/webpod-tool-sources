# Sources of @webpodjs/tool-coreutils@0.13.0-wp.1

- uutils coreutils 0.13.0: https://github.com/uutils/coreutils, tag `0.13.0` (commit 07b76df463390fd56856725201ae52df5df0a063).
- The recipe: https://github.com/mirrorange/webpod/tree/4b3ed092cda67f49ec29702b6f01535990405f11/scripts/tools/coreutils (`build.sh`), with webpod's
  `scripts/tools/common/` (`crt-cwd.c`: the working directory from `PWD`).
  Rebuild: `scripts/tools/build.sh coreutils <out>` in webpod at commit 4b3ed092cda67f49ec29702b6f01535990405f11.
- Toolchain: wasi-sdk 34.0 (github.com/WebAssembly/wasi-sdk, the release's linux tarball, sha256 in `common/toolchain.sh`), Rust 1.100.1 (rustup) for wasm32-wasip1.
- `bin/coreutils.wasm`: 9802192 bytes, sha256 0e000e6d09f9d9facd8aa9cbcf0da752ca0663596efbf061f0017003ccfb63a6.
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/coreutils/0.13.0-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-coreutils-0.13.0-wp.1-source.tar`).
