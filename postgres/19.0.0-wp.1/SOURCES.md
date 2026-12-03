# Sources of @webpodjs/tool-postgres@19.0.0-wp.1

- PostgreSQL 19.0.0: https://registry.npmjs.org/@electric-sql/pglite/-/pglite-0.6.1.tgz (sha256 6eaf3e270abaa8619721afce0d75bc4530fc7ee4120c541cc84584be61923777).
- PGlite's libraries ICU, zlib 1.3.2, libxml2, libxslt, lz4; OpenSSL 3.0.17 (pgcrypto), OSSP uuid 1.6.2 (uuid-ossp) (Unicode-3.0, Zlib, MIT, MIT, BSD-2-Clause, Apache-2.0, MIT): linked into PGlite's wasm by its build (libxml2's, libxslt's and lz4's versions are not in the binaries); their texts are in licenses/.
- pglite-tools 0.5.1 (PostgreSQL 19.0's pg_dump) (Apache-2.0 AND PostgreSQL): https://registry.npmjs.org/@electric-sql/pglite-tools/-/pglite-tools-0.5.1.tgz: its pg_dump.wasm, ElectricSQL's emscripten build of PostgreSQL's pg_dump with a libpq on two callbacks instead of a socket, and its emscripten module, whose factory the build exports (sha256 d3d4438c8558f1adbe4d769a4d39e0e15c15506c6b7ce1ccadfb5405b4c78663).
- The recipe: https://github.com/mirrorange/webpod/tree/4b3ed092cda67f49ec29702b6f01535990405f11/scripts/tools/postgres (`build.sh`).
  Rebuild: `scripts/tools/build.sh postgres <out>` in webpod at commit 4b3ed092cda67f49ec29702b6f01535990405f11.
- Toolchain: none (nothing is compiled: the upstream's WebAssembly is its release's, as it is).
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/postgres/19.0.0-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-postgres-19.0.0-wp.1-source.tar`).
