# Sources of @webpodjs/tool-duckdb@1.4.3-wp.1

- DuckDB 1.4.3: https://registry.npmjs.org/@duckdb/duckdb-wasm/-/duckdb-wasm-1.32.0.tgz (sha256 13c29d80888b795cb493b281685d3d3e1738db2fad50d419e2884c6585789722).
- apache-arrow 17.0.0 (Apache-2.0): https://registry.npmjs.org/apache-arrow/-/apache-arrow-17.0.0.tgz (sha256 3517f9ef256e9e5bf819f92652028545131660784c68818604e9025ec643b317).
- flatbuffers 24.12.23 (Apache-2.0): https://registry.npmjs.org/flatbuffers/-/flatbuffers-24.12.23.tgz (sha256 34365adda6849859c49f2336d6bb2bfdff25a48fd81d794ade1a4ace5f217457).
- tslib 2.9.1 (0BSD): https://registry.npmjs.org/tslib/-/tslib-2.9.1.tgz (sha256 8092ae46b512c361b086443cc1b6ae94bfe2587b75034663e4b89d24ba40670a).
- The recipe: https://github.com/mirrorange/webpod/tree/4b3ed092cda67f49ec29702b6f01535990405f11/scripts/tools/duckdb (`build.sh`).
  Rebuild: `scripts/tools/build.sh duckdb <out>` in webpod at commit 4b3ed092cda67f49ec29702b6f01535990405f11.
- Toolchain: none (nothing is compiled: the upstream's WebAssembly is its release's, as it is).
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/duckdb/1.4.3-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-duckdb-1.4.3-wp.1-source.tar`).
