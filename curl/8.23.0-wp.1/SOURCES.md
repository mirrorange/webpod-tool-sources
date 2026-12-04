# Sources of @webpodjs/tool-curl@8.23.0-wp.1

- curl 8.23.0: https://curl.se/download/curl-8.23.0.tar.gz (sha256 e3de77cfa6367083c776a26647fc9f633b538c06c3baa73d931a252ac8f72b49).
- OpenSSL 3.5.10 (Apache-2.0): https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz (sha256 809c73022dfbda5dc7c6c6908cb838d59cbbace61c02f4e6b5cbf0b3c456ca03).
- zlib 1.3.2 (Zlib): https://github.com/madler/zlib/releases/download/v1.3.2/zlib-1.3.2.tar.gz (sha256 bb329a0a2cd0274d05519d61c667c062e06990d72e125ee2dfa8de64f0119d16).
- The recipe: https://github.com/mirrorange/webpod/tree/31860e5ea63a12291cba2bb76203efac326c6251/scripts/tools/curl (`build.sh`, the patches `wasi.patch`), with webpod's
  `scripts/tools/common/` (`crt-cwd.c`: the working directory from `PWD`; `webpod-wasix-*.c` and `wasix-include/`:
  wasix-lite's pipes, signals and processes; `webpod-posix.c`: what wasi-libc lacks).
  Rebuild: `scripts/tools/build.sh curl <out>` in webpod at commit 31860e5ea63a12291cba2bb76203efac326c6251.
- Toolchain: wasi-sdk 34.0 (github.com/WebAssembly/wasi-sdk, the release's linux tarball, sha256 in `common/toolchain.sh`).
- `bin/curl.wasm`: 4252385 bytes, sha256 593484bc5678f2077765cd2995d85bcef35a3dc6712b02514065ecfc55b7ec9f.
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/curl/8.23.0-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-curl-8.23.0-wp.1-source.tar`).
