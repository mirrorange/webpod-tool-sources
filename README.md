# webpod-tool-sources

The complete corresponding source of the `@webpodjs/tool-*` npm packages: one directory per tool and package version,
`<tool>/<version>/` (for example `git/2.56.1-wp.1/`), with

- `upstream/`: the upstream sources the package's wasm (or its vendored files) is built from, as published upstream
  (release tarballs, or a `git archive` of the tag or commit), byte for byte;
- `scripts/tools/`: the build recipe of that version: `build.sh`, `common/` and the tool's directory with its
  patches;
- `SOURCES.md`: what each file is, its SHA-256, the toolchain, and how to rebuild the package from this directory
  alone (`TOOLS_CACHE=<this directory>/upstream scripts/tools/build.sh <tool> <out>`).

Each package's `package.json` (`webpod.source`) and `SOURCES.md` point here. A version's directory stays as long as
the version is on npm. The licenses are each package's (see its `licenses/`); this repository adds no code of its own.
