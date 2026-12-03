# Sources of @webpodjs/tool-pyodide@314.0.8-wp.1

- Python (Pyodide) 314.0.8: npm's pyodide@314.0.8, https://registry.npmjs.org/pyodide/-/pyodide-314.0.8.tgz (sha256 9a52704e0ae5b07aaacb8e4fed9f1658e8024694a078695ea45ac79dee4cefcb, the registry's integrity sha512-74Wq1kXOC+CCEzAfxuRAO701nAcCMLjf8NrwvWpu8S41dVMXwXmLQ05dYB+F4e46AdnGo0oq7YHSVUpHsoarLQ==; its source https://github.com/pyodide/pyodide, tag `314.0.8`).
- pyodide.asm.wasm's libraries CPython 3.14.2's own (expat, libmpdec, HACL*, ...: Doc/license.rst), zlib 1.3.1, bzip2 1.0.6, libffi f08493d2, liblzma (xz 5.2.2), zstd 1.5.7, SQLite 3.39.0, libc++ / libc++abi (emscripten 5.0.3) (PSF-2.0 and its notices, Zlib, bzip2-1.0.6, MIT, public domain, BSD-3-Clause, blessing, Apache-2.0 WITH LLVM-exception): linked in by Pyodide 314.0.8's build (its cpython/Makefile and Makefile.envs); their texts are in licenses/.
- tzdata 2025.3 (Apache-2.0): Pyodide's CDN wheel (its lock's sha256), lib/stdlib/.
- The recipe: https://github.com/mirrorange/webpod/tree/4b3ed092cda67f49ec29702b6f01535990405f11/scripts/tools/pyodide (`build.sh`).
  Rebuild: `scripts/tools/build.sh pyodide <out>` in webpod at commit 4b3ed092cda67f49ec29702b6f01535990405f11.
- Toolchain: none (nothing is compiled: the upstream's WebAssembly is its release's, as it is).
- `pyodide/pyodide.asm.mjs`: 1250259 bytes, sha256 22514b8be6980e28a02c8b1d6387ce8dfe666fc4edf8d547cff5dce29ff4d972.
- `pyodide/pyodide.asm.wasm`: 9597892 bytes, sha256 e14d49ceca9b4a0e274ea918f3a898de2d3880b6e5573a6cfe1a2267ecc70329.
- `pyodide/python_stdlib.zip`: 2545550 bytes, sha256 2bd3394a145bfbbe5bbc9d9d6ab9136abbb986c6fef6c142b3a2962227aa5c28.
- The source: https://github.com/mirrorange/webpod-tool-sources/tree/main/pyodide/314.0.8-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-pyodide-314.0.8-wp.1-source.tar`).
