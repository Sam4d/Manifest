# PageTrace

PageTrace is an Electron desktop app for planning a website rebuild. Open a saved site folder, inspect which files belong to each page and export a smaller reference kit for the team doing the rebuild.

![Open → Inspect → Export](docs/workflow.svg)

## Run locally

Use Node.js 22.12+ and npm on a computer with a graphical desktop. The first install downloads Electron.

```bash
git clone https://github.com/Sam4d/Manifest.git
cd Manifest
npm ci
npm start
```

Open a small local website you own. Select its home page, inspect a linked asset and compare the exported inventory with the source folder. The [illustrated guide](docs/USER-GUIDE.md) walks through the screens.

## How it works

The [scanner](src/scanner.cjs) analyzes saved files. A [separate parser](src/parse-worker.cjs) handles parsing outside the main interface. The app also supports [browser capture](docs/CAPTURE.md) for sites you have permission to save.

An export describes the files the app could inspect. Server-side code, databases and content behind authentication may be missing. Review exported files before sharing them.

## Verify and package

Close the app and run the following from the repository root.

```bash
npm test
npm run test:desktop
npm run package
```

The desktop check requires a display. Use `npm run dist:win` for Windows packaging.

[Architecture](docs/ARCHITECTURE.md) · [Export format](docs/MANIFEST.md) · [Full guide](GUIDE.md) · [Releases](https://github.com/Sam4d/Manifest/releases)
