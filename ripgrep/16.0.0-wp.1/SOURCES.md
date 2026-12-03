# Sources of @webpodjs/tool-ripgrep@16.0.0-wp.1

- ripgrep 16.0.0: https://github.com/BurntSushi/ripgrep, tag `16.0.0` (commit 669cb4c755db20b26c3af3d923c042ae224c7496).
- PCRE2 10.45 (BSD-3-Clause WITH PCRE2-exception): the pcre2-sys 0.2.10 crate (crates.io; its checksum is in ripgrep's Cargo.lock).
- The recipe: https://github.com/mirrorange/webpod/tree/4b3ed092cda67f49ec29702b6f01535990405f11/scripts/tools/ripgrep (`build.sh`, the patches `same-file-wasi.patch`, `wasi-stdin.patch`), with webpod's
  `scripts/tools/common/` (`crt-cwd.c`: the working directory from `PWD`).
  Rebuild: `scripts/tools/build.sh ripgrep <out>` in webpod at commit 4b3ed092cda67f49ec29702b6f01535990405f11.
- Toolchain: wasi-sdk 34.0 (github.com/WebAssembly/wasi-sdk, the release's linux tarball, sha256 in `common/toolchain.sh`), Rust 1.100.1 (rustup) for wasm32-wasip1.
- `bin/rg.wasm`: 3603721 bytes, sha256 757af7abb2310892f3d8e1722d0b60a3c2946a658f09e4c382cd299946064907.
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/ripgrep/16.0.0-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-ripgrep-16.0.0-wp.1-source.tar`).
