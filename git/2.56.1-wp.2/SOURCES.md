# Sources of @webpodjs/tool-git@2.56.1-wp.2

- Git 2.56.1: https://www.kernel.org/pub/software/scm/git/git-2.56.1.tar.gz (sha256 fd0c0495427dc9ac445fdced8e36bb5eb6f233a14da5db3c6dfd8dcfa7f85761).
- zlib 1.3.2 (Zlib): https://github.com/madler/zlib/releases/download/v1.3.2/zlib-1.3.2.tar.gz (sha256 bb329a0a2cd0274d05519d61c667c062e06990d72e125ee2dfa8de64f0119d16).
- The recipe: https://github.com/mirrorange/webpod/tree/31860e5ea63a12291cba2bb76203efac326c6251/scripts/tools/git (`build.sh`, the patches `wasi.patch`), with webpod's
  `scripts/tools/common/` (`crt-cwd.c`: the working directory from `PWD`; `webpod-wasix-*.c` and `wasix-include/`:
  wasix-lite's pipes, signals and processes; `webpod-posix.c`, `webpod-posix-ext.c`
  and `include/`: what wasi-libc lacks).
  Rebuild: `scripts/tools/build.sh git <out>` in webpod at commit 31860e5ea63a12291cba2bb76203efac326c6251.
- Toolchain: wasi-sdk 34.0 (github.com/WebAssembly/wasi-sdk, the release's linux tarball, sha256 in `common/toolchain.sh`).
- `bin/git.wasm`: 4431537 bytes, sha256 fd29b7018000203455a1ce6e93234023b718ec0524a4dd1df2084859e170d594.
- The complete corresponding source: https://github.com/mirrorange/webpod-tool-sources/tree/main/git/2.56.1-wp.2: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-git-2.56.1-wp.2-source.tar`), there for as long as this
  version is on npm.
