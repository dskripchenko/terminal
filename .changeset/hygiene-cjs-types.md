---
'@dskripchenko/terminal': patch
---

Types for `require()` under `moduleResolution: node16` and `nodenext`: the build also writes `dist/index.d.cts` and `exports["."].require.types` points at it. Before, a CommonJS host read `index.d.ts` as ESM ("Masquerading as ESM"). CI now also runs on Node 26 and checks the package with publint and arethetypeswrong.
