# Building and Packaging

## Requirements

- Node.js and npm. CI uses Node.js 20.
- VS Code 1.74.0 or later to run the extension.

## Build a `.vsix`

```sh
git clone https://github.com/n1th1n-19/DARKMARK.git
cd DARKMARK
npm install
npm run package
```

`npm run package` runs `vsce package`, which first runs `vscode:prepublish` (`npm run compile`). The result is `darkmark-X.Y.Z.vsix` in the project folder. Install it as described in [Installation](Installation).

## Scripts

| Command | What it does |
|---|---|
| `npm run compile` | Compiles `src/` to `out/` with TypeScript |
| `npm run watch` | Compiles on every change |
| `npm run package` | Builds the `.vsix` with vsce |

## What goes into the package

`.vscodeignore` leaves out the TypeScript sources, source maps, tests, the GitHub workflows, the demo media and most build-only `node_modules`. The compiled `out/`, the `media/` assets and the runtime dependencies stay in.

## Continuous integration

`.github/workflows/ci.yml` runs on every pull request to `main`. It runs `npm ci` and `npx vsce package` on Node.js 20.

## Releases

Every pull request merged into `main` is released automatically by `.github/workflows/release.yml`:

1. The version bump comes from the pull request's labels: `major`, `minor`, otherwise patch.
2. If the pull request already set `package.json` to a version that has not been released yet, that version is released as is.
3. The workflow builds the `.vsix`, tags `vX.Y.Z`, and creates a GitHub Release with the `.vsix` attached and generated notes.
4. It commits the version bump to `main`.

If `main` is protected, allow `github-actions[bot]` to push to it, or the bump commit will fail.
