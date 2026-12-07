# bini-native

**Automatic Tauri native wiring for Bini.js.**
Add one Vite plugin and stop hand-editing `src-tauri/` for common plugins.

[![npm version](https://img.shields.io/npm/v/bini-native.svg?color=cb3837&logo=npm)](https://www.npmjs.com/package/bini-native)
[![npm downloads](https://img.shields.io/npm/dm/bini-native.svg?color=cb3837&logo=npm)](https://www.npmjs.com/package/bini-native)
[![license](https://img.shields.io/npm/l/bini-native.svg?color=blue)](./LICENSE)
[![vite](https://img.shields.io/badge/vite-%5E8.0.0-646CFF?logo=vite)](https://vitejs.dev)
[![tauri](https://img.shields.io/badge/tauri-v2-FFC131?logo=tauri)](https://v2.tauri.app)
[![types](https://img.shields.io/badge/types-included-3178C6?logo=typescript)](https://www.npmjs.com/package/bini-native)

---

## What it does

`bini-native` scans your frontend source, works out which native capabilities your app uses, and wires up the Tauri side when Vite runs from Tauri (`tauri dev` and `tauri build`):

- installs the matching `@tauri-apps/plugin-*` npm packages,
- adds the Rust plugin crates (with `cargo tauri add` for cross-platform plugins, and `cargo add` with a platform target for desktop-only and mobile-only plugins),
- scaffolds capability files (`default.json`, `desktop.json`, `mobile.json`) when they do not exist,
- provides a `virtual:bini-native` module with runtime polyfills, so standard web APIs (`navigator.clipboard.writeText`, `new Notification(...)`, `navigator.geolocation`, and so on) are routed to the native plugin when the app runs inside Tauri,
- imports that module into your entry file for you, without editing the file on disk,
- makes `/api` requests work in a Tauri build (see [API routes](#api-routes)).

It does not edit `AndroidManifest.xml` or `Info.plist`, and it does not register desktop-only or mobile-only plugins in your Rust code. See [What it does not do](#what-it-does-not-do).

## Installation

```bash
pnpm add -D bini-native
# or
npm install -D bini-native
# or
yarn add -D bini-native
```

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { biniNative } from 'bini-native';

export default defineConfig({
  plugins: [react(), biniNative()],
});
```

You do not need `import 'virtual:bini-native'` in your entry file. The plugin adds it (see [Polyfills](#polyfills)).

`bini-router` (`^3.0.0`) and `vite` (`^8.0.0`) are peer dependencies, not bundled with `bini-native`. Source analysis is done through `bini-router` (`getSourceFacts`, `scanSourceFacts`, `isClientSourceFile`). Bini.js projects already include both.

Then run `tauri dev` as usual.

### Options

```ts
biniNative({
  // Origin of a deployed API. Used by Tauri production builds only.
  apiUrl: 'https://my-app.vercel.app',
});
```

`apiUrl` is optional. See [API routes](#api-routes).

## How it works

The plugin runs with `enforce: 'pre'`. Most of its work happens only when Tauri started the Vite command, which Tauri signals with the `TAURI_ENV_PLATFORM` environment variable (set for `beforeDevCommand` and `beforeBuildCommand`). In a plain web `vite dev` or `vite build`, the virtual module is empty and nothing is installed, scanned, or written.

| Stage | When | What happens |
| --- | --- | --- |
| Pre-install | Vite `config` hook, `tauri dev` only, when `src-tauri/` exists | Scans your source, then synchronously installs any detected npm packages that are missing, so Vite can resolve them on first load. |
| Full wiring | Vite `buildStart` (once), `tauri dev` and `tauri build` | Reuses the scan, checks for the Tauri CLI, wires Rust plugins, scaffolds capability files, and installs any still-missing npm packages. |
| Virtual module | Vite `load` of `virtual:bini-native` | Generates the polyfill module from the detected features. |
| Entry import | Vite `transform` of your entry file | Adds `import 'virtual:bini-native'` to the module in memory. |
| File changes | Vite `hotUpdate` (dev server) | A debounced (400 ms) re-scan of the changed client files. A newly detected feature is wired live. |

Wiring writes ordinary files (`src-tauri/Cargo.toml`, capability files, `package.json`), so you can commit the result. Because `beforeBuildCommand` runs before Tauri compiles the Rust side, `tauri build` also picks up anything wired during that run.

### Live wiring in dev

When you add a new native API while `tauri dev` is running, `bini-native` logs the newly detected features, installs and wires them, rebuilds `virtual:bini-native`, and sends a full reload to the app. This only happens inside Tauri. Removed features are not detected.

### Detection

A feature is wired only if your source uses it. There is no always-on tier. Detection reads facts collected by `bini-router`: imports, calls, references, `new` expressions, and JSX attributes.

- **Imports:** any import of `@tauri-apps/plugin-<name>` (or a subpath of it) detects that plugin, even with no matching web API call.
- **Global names:** call, reference, and `new` checks match the bare name and the `window.`, `globalThis.`, and `self.` prefixed forms.
- **Dependencies:** `dialog` also wires `fs`, because its file-picker polyfill reads and writes through it.

## Supported plugins

Every plugin below is also detected by a direct `@tauri-apps/plugin-<name>` import. The "Also detected by" column lists the additional triggers.

| Plugin | Also detected by | Platform | Polyfill |
| --- | --- | --- | --- |
| `opener` | `openUrl(...)`, `window.open(...)`, `<a target="_blank">` | All | Yes |
| `dialog` | `showOpenFilePicker(...)`, `showSaveFilePicker(...)` (also wires `fs`) | All | Yes |
| `clipboard-manager` | `navigator.clipboard.writeText` / `readText` | All | Yes |
| `notification` | `new Notification(...)`, `Notification.requestPermission` | All | Yes |
| `geolocation` | `navigator.geolocation` | All | Yes |
| `http` | `fetch('http(s)://…')` with a literal URL | All | Yes |
| `store` | `biniStore` | All | Yes |
| `shell` | `Command.create`, `Command.sidecar` calls | All | No |
| `sql` | `Database.load` | All | No |
| `fs`, `os`, `process`, `log`, `upload`, `websocket`, `deep-link` | import only | All | No |
| `global-shortcut` | `registerGlobalShortcut` | Desktop | Yes |
| `autostart` | `setAutoStart`, `isAutoStartEnabled` | Desktop | Yes |
| `updater`, `window-state`, `positioner`, `cli` | import only | Desktop | No |
| `haptics` | `navigator.vibrate` | Mobile | Yes |
| `biometric`, `barcode-scanner`, `nfc` | import only | Mobile | No |

Each plugin maps to the crate `tauri-plugin-<name>` and the npm package `@tauri-apps/plugin-<name>`.

### Unsupported features

These are detected, logged as a warning with a hint, and not wired, because no first-party Tauri plugin exists.

| Web API | Hint |
| --- | --- |
| `navigator.bluetooth` | Look at community BLE plugins (for example `tauri-plugin-blec`). |
| `navigator.usb` | Use a custom Rust command or a community plugin. |
| `navigator.serial` | Use a custom Rust command (for example with the `serialport` crate). |
| `navigator.hid` | Use a custom Rust command or a community plugin. |
| `navigator.share` | Use a community share-sheet plugin or a custom command. |

## How Rust wiring is done

1. **All-platform plugins** are added one at a time with `cargo tauri add <name>` run inside `src-tauri/`, which handles the crate, registration, and default permissions. If a plugin needs a Cargo feature (`sql` gets `sqlite`), it is added afterwards with `cargo add`.
2. **Desktop-only and mobile-only plugins** are added to `Cargo.toml` with `cargo add tauri-plugin-<name>@2 --manifest-path … --target <cfg>`:
   - desktop: `cfg(not(any(target_os = "android", target_os = "ios")))`
   - mobile: `cfg(any(target_os = "android", target_os = "ios"))`
3. **Registration of those plugins is not written for you.** `bini-native` does not edit `lib.rs` or `main.rs`. Register them yourself in your Tauri builder, for example:

   ```rust
   #[cfg(desktop)]
   app.handle().plugin(tauri_plugin_autostart::init(
       tauri_plugin_autostart::MacosLauncher::LaunchAgent,
       None,
   ))?;
   ```

   See each plugin's Tauri documentation for its exact setup.

A `tauri add` call times out after 120 s and a `cargo add` call after 60 s. A failure is logged as a warning and does not stop the dev server. A plugin that is already added is treated as success.

### Tauri CLI preflight

If any Rust plugin is needed, `bini-native` first checks `cargo tauri --version`. If the Tauri CLI is missing, it runs `cargo install tauri-cli --version ^2 --locked` (10 minute timeout). If that fails, Rust wiring is skipped, a warning is printed, and polyfills still apply at runtime.

## Capabilities

For each file below, `bini-native` creates it only when it does not exist. Once a file exists it is yours and is never updated, so add permissions for plugins you use later by hand. Review and tighten scopes before production.

| File | Created when | Contents |
| --- | --- | --- |
| `capabilities/default.json` | Missing | `core:default` plus the permissions of the detected all-platform plugins, for macOS, Windows, Linux, Android, and iOS |
| `capabilities/desktop.json` | Desktop-only plugins were detected and the file is missing | `core:default` plus the plugins' permissions, for macOS, Windows, and Linux |
| `capabilities/mobile.json` | Mobile-only plugins were detected and the file is missing | `core:default` plus the plugins' permissions, for Android and iOS |

The `windows` list of `desktop.json` and `mobile.json` is copied from `default.json` (falling back to `["main"]`).

The `http` plugin's scaffolded permission allows every `http(s)` URL. Narrow it to your own domains before release.

## Polyfills

Polyfills live in the `virtual:bini-native` module and only run when `__TAURI_INTERNALS__` is on `window`, so in a normal browser nothing happens. Outside Tauri the module is empty.

The plugin adds `import 'virtual:bini-native'` to the first matching entry file, `src/main.tsx`, `main.jsx`, `main.ts`, or `main.js`. This happens while Vite transforms the file. The file on disk is not changed. A manual import of `virtual:bini-native` still works and is not duplicated. When the project has a `tsconfig.json`, the generated module is TypeScript and includes a `declare global { interface Window { … } }` augmentation. The module is generated from the plugins your source uses.

The polyfills are installed asynchronously, after the plugin packages are imported. A call made in the very first moments of app start can run before they are ready.

| Plugin | Polyfill behaviour |
| --- | --- |
| `opener` | Intercepts `window.open` for external `http(s)`, `mailto:`, and `tel:` URLs (new tab, no window features), and clicks on external `<a href>` links (ignores `download` links and links inside buttons, inputs, or `[data-no-opener]`) |
| `dialog` | Defines `showOpenFilePicker` / `showSaveFilePicker` only if the webview does not already provide them |
| `clipboard-manager` | Replaces `navigator.clipboard.writeText` / `readText` |
| `notification` | Replaces `window.Notification`, requesting permission on first use |
| `geolocation` | Replaces `getCurrentPosition`, `watchPosition`, and `clearWatch`, with a permission check first |
| `http` | Routes `fetch` through the HTTP plugin for cross-origin `http(s)` URLs that are not localhost |
| `haptics` | Replaces `navigator.vibrate` on Android and iOS user agents only |
| `global-shortcut` | Adds `window.registerGlobalShortcut(shortcut, callback)`, `unregisterGlobalShortcut`, and `isGlobalShortcutRegistered` |
| `autostart` | Adds `window.setAutoStart(enabled)` and `window.isAutoStartEnabled()` |
| `store` | Adds `window.biniStore` with `get`, `set`, `delete`, and `clear`, backed by `bini-store.json` with auto-save |

Known limitation: `watchPosition` returns a local id immediately and the real watch is created asynchronously, so `clearWatch` stops it only after it has started.

## API routes

In `tauri dev`, the window loads the Vite dev server, so `/api` is served from `src/app/api` exactly as on the web.

In a Tauri production build there is no server. `bini-native` wraps `fetch` so relative `/api` and `/api/...` requests on the app's own origin still work:

| Setup | What happens to `/api` requests |
| --- | --- |
| `apiUrl` option, or `BINI_API_URL` / `VITE_API_URL` is set | The request is sent to `<that origin>/api/...` through the Tauri HTTP plugin (no CORS). The `http` plugin is wired for you. |
| Nothing is set and `src/app/api` exists | The compiled bundle `dist/api/index.mjs` is loaded in the app and its `fetch(request, env, ctx)` handles the request. No server is involved. |

`BINI_API_URL` and `VITE_API_URL` are also read from `.env` files. The option takes priority.

Limits of running the compiled bundle inside the app:

- The bundle runs in the webview, not in Node. It must use web-standard APIs only. Node modules, database drivers, and `process.env` secrets do not work.
- Everything in the bundle ships with the app and can be extracted. Do not put secrets in an API that runs this way. Use a deployed API and `BINI_API_URL` for that.
- The bundle receives `import.meta.env` as `env`, so only `VITE_*` values reach it.
- The rewrite assumes the path `/api` and the bundle at `/api/index.mjs` at the root of the app. A Vite `base` other than `/` is not handled.

## Package installs

- **Already-installed packages are skipped.** Each package is checked against `<project>/node_modules/<name>/package.json`. Only missing ones are installed. (Packages hoisted to a workspace root are not seen by this check.)
- **Package manager** is picked from the lock file: `bun.lockb`, `bun.lock`, `pnpm-lock.yaml`, `yarn.lock`, then `package-lock.json`, searched in the project directory and up to four parent workspace directories. With no lock file, `bun`, `pnpm`, `yarn`, and `npm` are probed with `--version` in that order, defaulting to `npm`.
- **Command:** `<pm> add <packages>` (regular dependencies, not dev dependencies), with a 120 s timeout. A failure prints the exact command to run by hand.
- **Names are allowlisted** (`^(@scope/)?name`, alphanumerics, `.`, `_`, `-`). Anything else is skipped with a warning.

## Manual steps

`bini-native` does not print per-plugin setup notes, so these remain your responsibility:

| Plugin | What you need to do |
| --- | --- |
| `global-shortcut`, `autostart`, `updater`, `window-state`, `positioner`, `cli`, `haptics`, `biometric`, `barcode-scanner`, `nfc` | Register the plugin in your Rust code (see [How Rust wiring is done](#how-rust-wiring-is-done)) |
| `http` | Narrow the allowed URL scope in your capability file |
| `sql` | `sqlite` is enabled for you. Change the driver feature in `Cargo.toml` if you need `mysql` or `postgres` |
| `updater` | Configure `plugins.updater` (public key and endpoints) and `bundle.createUpdaterArtifacts` in `tauri.conf.json` |
| `cli` | Define arguments under `plugins.cli` in `tauri.conf.json` |
| `deep-link` | Register schemes and hosts under `plugins.deep-link` in `tauri.conf.json` |
| `nfc` | Enable the NFC capability in Xcode for iOS, and add the Android `NFC` permission yourself |
| `notification`, `geolocation`, `haptics`, `biometric` | Add the Android manifest permissions and iOS/macOS `Info.plist` usage descriptions yourself |

## What it does not do

- It does not write `AndroidManifest.xml` entries or `Info.plist` usage descriptions.
- It does not register desktop-only or mobile-only plugins in Rust.
- It does not detect `getUserMedia`, and it does not configure camera or microphone permissions.
- It does not modify existing capability files.
- It does not run anything when Vite is not started by Tauri.

## Console output

Messages use one line each, in the same style as Vite: a dim time, then a cyan `[bini-native]` tag. Warnings are yellow and errors are red. They follow Vite's `logLevel`: `info` lines show only at `info`, warnings are hidden at `error` and `silent`, and `silent` hides everything.

```text
3:41:12 PM [bini-native] Detected: Clipboard, Opener
```

## Platform notes

- **Notifications on Windows dev builds:** unpackaged `tauri dev` builds have no Start Menu shortcut or AUMID, so Windows silently denies the permission. Run `tauri build` and install the result to test notifications properly.
- **Geolocation on Windows and Linux desktop:** Tauri's official geolocation plugin only supports Android, iOS, and macOS. It is still wired if your source uses it, but the permission request will fail on Windows and Linux.
- **Desktop-only and mobile-only plugins** get a target-conditional Cargo dependency, so Android and iOS builds compile without the desktop-only crates (and the reverse).

## Requirements

- A Tauri v2 project with `src-tauri/` for Rust wiring and package installs. Without `src-tauri/`, those steps are skipped, but the polyfill module still works for detected features. The `@tauri-apps/plugin-*` packages it imports are not auto-installed in that case.
- An entry file at `src/main.tsx`, `main.jsx`, `main.ts`, or `main.js`.
- Node.js 20.19 or newer.
- `vite` `^8.0.0` and `bini-router` `^3.0.0` (peer dependencies).
- `cargo` on your `PATH`.

The package is ESM only (`dist/index.js`) with bundled TypeScript types (`dist/index.d.ts`). It exports `biniNative`, the `BiniNativeOptions` type, and `sync(projectPath?)`, which runs the same wiring once from your own script.

## CI / production builds

Wiring runs from the plugin's `buildStart` when Tauri runs your `beforeBuildCommand`, so a pipeline that runs `tauri build` wires anything missing on the way. For reproducible builds, commit the result: run `tauri dev` locally, review the changes, and commit `package.json` and your lock file, `src-tauri/Cargo.toml` and `Cargo.lock`, and the capability files. The pipeline then needs `cargo` and, if the Tauri CLI is missing, time for the one-off `cargo install`.

## Security

`bini-native` runs while Tauri starts Vite and spawns package-manager and cargo processes, so:

- **No shell string interpolation.** Every subprocess goes through [`cross-spawn`](https://www.npmjs.com/package/cross-spawn) with an argument array and never `shell: true`, so no shell re-parses a joined string.
- **Package manager from your lock file,** with `PATH` probing only as a fallback.
- **Nothing already installed is reinstalled.**
- **Package names are allowlisted** before reaching the package manager.
- **Path guard.** Capability files are created only inside `src-tauri/capabilities/`, and a path outside `src-tauri/` is refused. `Cargo.toml` is edited by `cargo`.
- **Child processes are cleaned up.** Active async installs are killed on exit, `SIGINT`, and `SIGTERM`.
- **It can install tooling.** If the Tauri CLI is missing, it runs `cargo install tauri-cli`, as described in [Tauri CLI preflight](#tauri-cli-preflight).
- **Small dependency footprint.** The only runtime dependency is `cross-spawn` (pure JavaScript, MIT). `vite` and `bini-router` are peer dependencies. Source parsing happens inside `bini-router`, so `bini-native` has no parser or native bindings of its own.

If you run supply-chain scanning in CI, scan the packed tarball (`npm pack --dry-run` lists what ships: `dist`, the README, and the license) rather than the whole repository.

## FAQ

### Does this change my files every time I save?

No. Saving a file only triggers a debounced re-scan. If it finds a new native feature, it wires that feature (packages, Rust crate, capability file) and reloads the app. Your own source files are never edited.

### Do I need to import `virtual:bini-native`?

No. The plugin adds the import to your entry file while Vite processes it, and the file on disk is unchanged. A manual import still works.

### Will it reinstall packages every time I run `tauri dev`?

No. Packages already present in `node_modules` are skipped. See [Package installs](#package-installs).

### Do I have to call the web API directly for a plugin to be detected?

No. A direct import from the plugin's npm package counts too. For example, `import { readFile } from '@tauri-apps/plugin-fs'` wires the filesystem plugin.

### Why does my desktop plugin not work even though it was added?

Desktop-only and mobile-only plugins are added to `Cargo.toml` only. Register them in your Rust code. See [How Rust wiring is done](#how-rust-wiring-is-done).

### Can I use this without Bini.js?

It is a Vite plugin, but it relies on `bini-router` (a peer dependency) for source analysis, so that package must be installed even in a non-Bini.js project. Beyond that it expects a conventional Vite + Tauri layout.

## Contributing

Issues and PRs welcome. Please include your OS, Tauri version, and, if relevant, the exact code that was not detected or wired correctly.

## License

MIT © [Bini.js](https://bini.js.org)
