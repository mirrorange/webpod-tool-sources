# Sources of @webpodjs/tool-git@2.56.1-wp.1

- Git 2.56.1: https://www.kernel.org/pub/software/scm/git/git-2.56.1.tar.gz (sha256 fd0c0495427dc9ac445fdced8e36bb5eb6f233a14da5db3c6dfd8dcfa7f85761).
- zlib 1.3.2 (Zlib): https://github.com/madler/zlib/releases/download/v1.3.2/zlib-1.3.2.tar.gz (sha256 bb329a0a2cd0274d05519d61c667c062e06990d72e125ee2dfa8de64f0119d16).
- The recipe: https://github.com/mirrorange/webpod/tree/4b3ed092cda67f49ec29702b6f01535990405f11/scripts/tools/git (`build.sh`, the patches `wasi.patch`), with webpod's
  `scripts/tools/common/` (`crt-cwd.c`: the working directory from `PWD`; `webpod-posix.c`, `webpod-posix-ext.c`
  and `include/`: what wasi-libc lacks).
  Rebuild: `scripts/tools/build.sh git <out>` in webpod at commit 4b3ed092cda67f49ec29702b6f01535990405f11.
- Toolchain: wasi-sdk 34.0 (github.com/WebAssembly/wasi-sdk, the release's linux tarball, sha256 in `common/toolchain.sh`).
- `bin/git.wasm`: 4415804 bytes, sha256 e648a47296c9a81ae3a7bda49e981ae944aac1f37e9cff2355a9a1bf9ce51f8e.
- The complete corresponding source: https://github.com/mirrorange/webpod-tool-sources/tree/main/git/2.56.1-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-git-2.56.1-wp.1-source.tar`), there for as long as this
  version is on npm.
