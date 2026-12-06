# Tetorica GBA MP2K Synth

The Tauri desktop app runs the editable MP2K Synth in a native window. Its Mixer controls GBA Direct Sound and DMG APU separately. The Desktop menu provides Reload and Pin. Export cassette opens the system save dialog.

## Development

Install Node.js, Python 3, Rust and the Tauri 2 build prerequisites for your OS. From this directory run:

```sh
npm ci
npm test
npm run dev
```

On macOS, `npm run build -- --bundles app -- --locked` creates the application under `src-tauri/target/release/bundle/macos/`. For signed Intel and Apple Silicon DMGs, use `sh deploy_mac.sh` on the signing Mac with both Rust targets installed and the usual Apple notarization credentials configured.

## Update the Synth

Build the Web ZIP in the hello_ymfm checkout with `sh scripts/package_itch_gba_mp2k_synth.sh VERSION`. In this desktop repository import it and run the checks:

```sh
npm run import:release -- /path/to/tetorica_gba_mp2k_synth_VERSION_itch.zip --version X.Y.Z
npm test
```

The import copies the Web sources and third-party notices into `dist/` and records their hashes in `release.lock.json`. To keep intentional desktop edits in `dist/`, run `npm run record:edits`. See [the Synth guide](dist/README.md) for the instrument controls, playback formats and licenses.

The **Build Desktop** workflow accepts manual runs for all platforms or Windows and Linux only. It also runs for version tags. Installers appear as workflow artifacts.
