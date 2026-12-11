# Woodworks fork of @kmamal/gpu

Fork of [kmamal/gpu](https://github.com/kmamal/gpu) (Dawn WebGPU for Node.js) used by the
Woodworks WebGPU standalone build. Changes on top of upstream live in `woodworks.patch`
(applied after `dawn.patch` by `scripts/download-dawn.mjs`):

1. **Persistent pipeline/shader cache.** `gpu.create(['cache-dir=<dir>', 'cache-log=1'])`
   (or `DAWN_NODE_CACHE_DIR` / `DAWN_NODE_CACHE_LOG`) chains a `DawnCacheDeviceDescriptor`
   that stores one `.blob` file per key. Torn or corrupt files read as a miss.
2. **X11 window surface for `@kmamal/sdl` 0.11.x**, whose `window.native.gpu` is
   `{ display, window }` (also works under XWayland).

Releases (`v<version>`, asset `dawn-v<version>-linux-x64.tar.gz`) are built by the
`Build and upload` workflow (Linux x64, ubuntu-22.04, so glibc >= 2.35).
Use `npm install` (downloads the release for the version in `package.json`) or
`BUILD_DAWN_FROM_SOURCE=1 npm install` to build Dawn locally.
