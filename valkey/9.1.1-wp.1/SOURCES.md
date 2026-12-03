# Sources of @webpodjs/tool-valkey@9.1.1-wp.1

- Valkey 9.1.1: https://github.com/michaelkremenetsky/valkey-wasm, tag `v0.1.1` (commit 60e471dae1e5a37c58bc7a38352c7045c2f1ff3b).
- Lua 5.1 with cjson, cmsgpack, struct, bit (MIT): Valkey's deps/lua.
- hdr_histogram, fpconv, fast_float and the other authors' sources in Valkey 9.1.1 (BSD-2-Clause OR CC0-1.0, BSL-1.0, MIT OR Apache-2.0 OR BSL-1.0; the others' BSD-2-Clause, BSD-3-Clause, MIT, Zlib, ISC, CC0-1.0): Valkey's deps/ and src/, the others' notices in licenses/NOTICES.
- The recipe: https://github.com/mirrorange/webpod/tree/4b3ed092cda67f49ec29702b6f01535990405f11/scripts/tools/valkey (`build.sh`, the patches `wasi.patch`), with webpod's
  `scripts/tools/common/` (`crt-cwd.c`: the working directory from `PWD`).
  Rebuild: `scripts/tools/build.sh valkey <out>` in webpod at commit 4b3ed092cda67f49ec29702b6f01535990405f11.
- Toolchain: wasi-sdk 34.0 (github.com/WebAssembly/wasi-sdk, the release's linux tarball, sha256 in `common/toolchain.sh`).
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/valkey/9.1.1-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-valkey-9.1.1-wp.1-source.tar`).
