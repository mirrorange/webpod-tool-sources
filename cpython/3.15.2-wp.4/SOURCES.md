# Sources of @webpodjs/tool-cpython@3.15.2-wp.4

- CPython 3.15.2: https://github.com/python/cpython, tag `v3.15.2` (commit 5e58eaad7c58df58dfa8ea549c87996e01dd1077).
- zlib 1.3.2 (Zlib): https://github.com/madler/zlib/releases/download/v1.3.2/zlib-1.3.2.tar.gz (sha256 bb329a0a2cd0274d05519d61c667c062e06990d72e125ee2dfa8de64f0119d16).
- bzip2 1.0.8 (bzip2-1.0.6): https://sourceware.org/pub/bzip2/bzip2-1.0.8.tar.gz (sha256 ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269).
- XZ Utils (liblzma) 5.8.4 (0BSD): https://github.com/tukaani-project/xz/releases/download/v5.8.4/xz-5.8.4.tar.gz (sha256 0014c7886930454fe8bd4228665b51af55eeae560ea135c9c4cd33f55b2591d9).
- SQLite 3.54.1 (blessing): https://sqlite.org/2026/sqlite-autoconf-3540100.tar.gz (sha256 926ef8d3eab93fbf6e06011901273eec076b25594a4e1cdadd50c987f4f6d64e).
- mpdecimal, expat, HACL*, mimalloc CPython's copies (BSD-2-Clause, MIT, MIT, MIT): CPython's Modules/_decimal/libmpdec, Modules/expat, Modules/_hacl, Objects/mimalloc (their licenses: licenses/CPython-license.rst).
- OpenSSL 3.5.10 (Apache-2.0): https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz (sha256 809c73022dfbda5dc7c6c6908cb838d59cbbace61c02f4e6b5cbf0b3c456ca03).
- The recipe: https://github.com/mirrorange/webpod/tree/31f967a1ead72f19d3dbd9a42807fa157a3865a1/scripts/tools/cpython (`build.sh`, the patches `wasi.patch`), with webpod's
  `scripts/tools/common/` (`crt-cwd.c`: the working directory from `PWD`; `webpod-wasix-*.c` and `wasix-include/`:
  wasix-lite's pipes, signals and processes).
  Rebuild: `scripts/tools/build.sh cpython <out>` in webpod at commit 31f967a1ead72f19d3dbd9a42807fa157a3865a1.
- Toolchain: wasi-sdk 34.0 (github.com/WebAssembly/wasi-sdk, the release's linux tarball, sha256 in `common/toolchain.sh`), wasmtime 51.0.0 (runs the build's wasm while it builds).
- `bin/python.wasm`: 12918263 bytes, sha256 80ad31449eff671586fc649a4c7a11dd06bf685d8e6fe93092d559869e562460.
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/cpython/3.15.2-wp.4: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-cpython-3.15.2-wp.4-source.tar`).
