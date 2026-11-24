# Minoston Z-Wave Remote for Homey Pro

Experimental community source release v1.0.0 for the Minoston MR40Z four-button scene controller. Shared from the author's working installation; not an official Minoston app or an App Store release.

## Features

- One device WHEN card: **A button action occurred**.
- Select Button 1–4 and Pressed 1 time, Pressed 2 times, Pressed 3 times, Held down, or Released.
- Battery measurement through the Z-Wave Battery command class.
- No automatic light bindings: choose your own actions in Homey Flows.

The implementation translates text descriptions in Central Scene reports. Numeric-only or differently worded reports are not handled by this version. Other Minoston models, firmware variants, and additional press counts are not claimed as supported. The Flow card has no output tokens.

## Requirements

- A Z-Wave-capable Homey Pro running Homey 12.0.0 or later.
- An MR40Z with matching device identifiers: manufacturer 786, product type 2340, product ID 53249.
- Node.js/npm and the Homey CLI on the installation computer.

## Install from source

### 1. Set up your computer

Use a Windows, Mac, or Linux computer on the same local network as your Homey Pro. Install [Node.js LTS](https://nodejs.org/en/download), then open **Command Prompt** on Windows or **Terminal** on Mac or Linux.

Run each command separately and press Enter after each one. Copy only the command inside the box. If you see a `bash` label above a box, skip the label.

```bash
node --version
```

```bash
npm --version
```

Both commands should display version numbers. If `homey --version` already displays a version number, skip the CLI installation. Otherwise, install the [Homey CLI](https://apps.developer.homey.app/the-basics/getting-started):

```bash
npm install --global --no-optional homey
```

Confirm the CLI is available:

```bash
homey --version
```

### 2. Open the app folder

On GitHub, choose **Code → Download ZIP**, or use the community ZIP you already downloaded. Extract the archive. Open the folder that directly contains `app.json`, `package.json`, and `package-lock.json`.

In your command window, type `cd` followed by a space, then enter the path to that folder in quotes and press Enter. On Mac, you can also drag the folder into Terminal after typing `cd `. Run `dir` on Windows or `ls` on Mac or Linux to confirm those three files are listed.

### 3. Install dependencies and validate

```bash
npm ci
```

Deprecation warnings can appear during a successful install. If the command ends with an `npm error`, resolve it before moving on. On Mac or Linux, if you see `EACCES` or `permission denied` under `~/.npm`, retry with a temporary cache:

```bash
npm ci --cache "$(mktemp -d)"
```

Once dependencies install successfully, run:

```bash
homey app validate
```

If validation fails, keep the command and the first error message for troubleshooting.

### 4. Install on Homey Pro

```bash
homey app install
```

If prompted, sign in with the account you use for Homey and select your Homey Pro. Wait for the install to finish before closing the command window.

For a new device, add one MR40Z through Homey's device pairing interface and follow the manufacturer's inclusion procedure. Test one remote in a Flow before pairing the rest. If you're updating an existing installation with the same app ID, keep the existing paired device.

## Create a Flow

Choose the MR40Z's **A button action occurred** WHEN card, select a button and action, and connect a notification or other desired action. Test the desired combinations on the physical controller. This release does not claim a comprehensive physical test of every button/action combination.

## Packaging verification

The app/driver JavaScript, manifests, dependency lockfile, and assets are preserved from the supplied working source. Generated build files are excluded from the community ZIP. JavaScript syntax and archive integrity were checked during packaging; Homey CLI validation and physical checks must be performed on the target setup. There is no automated test suite in this release.

## License and support

MIT License, copyright 2026 Percy McKinney. Shared as-is without guaranteed support, bug fixes, or ongoing maintenance. Community forks and contributions are welcome. Third-party dependencies retain their own licenses.
