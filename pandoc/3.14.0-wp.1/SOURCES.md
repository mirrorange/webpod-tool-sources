# Sources of @webpodjs/tool-pandoc@3.14.0-wp.1

- pandoc 3.14.0: https://github.com/jgm/pandoc, tag `3.14` (commit 3dde36a9ddd68b8677397d9c59c891d9b8763b89).
- pandoc's Haskell dependencies (160 packages) (BSD-3-Clause, BSD-2-Clause, MIT, ISC, Apache-2.0, Zlib, GPL-2.0-or-later (skylighting, texmath: their .cabal says GPL-2, their sources and README or later)): Hackage's sdists of scripts/tools/pandoc/hackage.txt (154, with their .cabal revisions) and the source-repository-packages of pandoc's cabal.project at their commits (conduit-extra, ram, streaming-commons, xml-conduit, splitmix, lua), with pandoc's wasm/patches.
- GHC's runtime and libraries 9.14.1.20260731 (BSD-3-Clause AND BSD-2-Clause): the toolchain's GHC (its commit e8c751198a5123e81eabbc3aaea1272bac43271c): rts, ghc-prim, ghc-internal, base, ghc-bignum, ghc-boot-th, template-haskell and its other libraries in its tree from GHC's source at that commit (github.com/ghc/ghc, its git archive), those of its own repositories (bytestring, text, containers, ...: scripts/tools/pandoc/boot.txt, 27) as Hackage's sdists of those versions; system-cxx-std-lib is the wasi-sdk's libc++ (Apache-2.0 WITH LLVM-exception).
- Lua 5.4.8 (MIT): hslua's lua package (lua-2.3.4), cbits/lua-5.4.8.
- GMP 6.3.0 (LGPL-3.0-or-later OR GPL-2.0-or-later): GHC's in-tree GMP (ghc-internal), gitlab.haskell.org/ghc/gmp-tarballs at 01149ce3: gmp-6.3.0-nodoc.tar.xz and GHC's two patches.
- The recipe: https://github.com/mirrorange/webpod/tree/fee3438346bc61be759e1338fa3700105c9aaa79/scripts/tools/pandoc (`build.sh`, the patches `hslua-objectorientation.patch`).
  Rebuild: `scripts/tools/build.sh pandoc <out>` in webpod at commit fee3438346bc61be759e1338fa3700105c9aaa79.
- Toolchain: GHC 9.14.1.20260731 for wasm32-wasi with the wasi-sdk, libffi, node and binaryen it is built with
  (ghc-wasm-meta's bindists, github.com/haskell-wasm/ghc-wasm-bindists), cabal-install 3.14.2.0 (sha256 in
  `common/toolchain.sh`).
- `bin/pandoc.wasm`: 62667752 bytes, sha256 22862b0f0bb54fd151129e98d7286a13c44b529c506090aa4520730dc7ad9d6c.
- The complete corresponding source: https://github.com/mirrorange/webpod-tool-sources/tree/main/pandoc/3.14.0-wp.1: what the recipe
  fetched (the upstream sources above, as fetched; a git tag as its git archive), the recipe with its patches and
  webpod's `scripts/tools/common/`, and this file (the build's `webpodjs-tool-pandoc-3.14.0-wp.1-source.tar`), there for as long as this
  version is on npm.
