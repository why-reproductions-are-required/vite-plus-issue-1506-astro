# vite-plus-issue-1506-astro

Minimal Astro project for [voidzero-dev/vite-plus#1506](https://github.com/voidzero-dev/vite-plus/issues/1506).

`vp dev` and `vp build` do not detect an Astro project. They run the bundled Vite CLI on the project root. The Vite CLI expects an `index.html` entry, so both commands produce a broken result. The Astro CLI never starts.

## Versions

- vite-plus 0.2.9 (`vp v0.2.9`)
- astro 7.2.2
- Node.js 22.18.0
- pnpm 11 (pinned by `devEngines` in `package.json`)

## Setup

```bash
pnpm install
```

## Reproduce

### 1. `vp build` fails with a Vite entry error

```bash
vp build
```

Actual output:

```
note: You are running `vp build` as a Vite+ built-in command. If you meant to run the build npm script, use `vpr build` instead.
transforming...✓ 1 modules transformed.
✗ Build failed in 9ms
error during build:
Build failed with 1 error:

[UNRESOLVED_ENTRY] Cannot resolve entry module index.html.
```

Exit code: 1. The `note:` line appears only because `package.json` has a script named `build`. After the note, `vp` still runs the raw Vite build, which cannot build an Astro site.

### 2. `vp dev` starts a dev server that serves nothing

```bash
vp dev
```

Actual output:

```
note: You are running `vp dev` as a Vite+ built-in command. If you meant to run the dev npm script, use `vpr dev` instead.

  VITE+ v0.2.9

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

The server starts, but it is a plain Vite server without the Astro plugins. `src/pages/index.astro` is never served. Every URL returns HTTP 404:

```bash
$ curl -i http://localhost:5173/
HTTP/1.1 404 Not Found
```

### 3. `vp run dev` / `vp run build` work

`vp run build` runs the `build` script (`astro build`) and completes:

```
[build] ✓ Completed in 465ms.
[build] 1 page(s) built in 554ms
[build] Complete!
```

## Expected

Per the discussion in the issue: detect `astro.config.mjs` and either dispatch to the framework command, or refuse to start with a clear "did you mean `vp run dev`?" message. Today `vp dev` half-works (a server starts, then serves 404 for every URL) and `vp build` fails with an entry error that does not point at the fix.
