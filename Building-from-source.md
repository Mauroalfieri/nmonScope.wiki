# Building from source

nmonScope is written in Rust with [egui](https://github.com/emilk/egui) and
[egui_plot](https://github.com/emilk/egui_plot).

## Requirements

- [Rust](https://rustup.rs/) stable, 1.85 or newer (the project uses the 2024 edition). `rust-toolchain.toml`
  selects the stable toolchain automatically.
- macOS: Xcode command line tools (`xcode-select --install`).
- Windows: the **Desktop development with C++** workload of the
  [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/).
- Linux (Debian/Ubuntu):
  ```bash
  sudo apt install build-essential pkg-config libxkbcommon-dev libwayland-dev libxcb-render0-dev \
    libxcb-shape0-dev libxcb-xfixes0-dev libgl1-mesa-dev
  ```
  Fedora:
  ```bash
  sudo dnf install gcc pkgconf-pkg-config libxkbcommon-devel wayland-devel libxcb-devel mesa-libGL-devel
  ```

## Build and run

```bash
git clone https://github.com/Mauroalfieri/nmonScope.git
cd nmonScope
cargo run --release
```

The executable is `target/release/nmonScope` (`nmonScope.exe` on Windows). Keep the `lang` folder next to it if you
copy it elsewhere (optional: English and Italian are built in).

On Apple Silicon Macs check that `rustup show` reports `aarch64-apple-darwin`: a toolchain running under Rosetta
builds a slower Intel binary. To force the native one for this folder only:

```bash
rustup override set stable-aarch64-apple-darwin
```

## macOS app and disk image

```bash
scripts/bundle_macos.sh
```

Builds for Apple Silicon and Intel, joins them into a universal binary and creates `dist/nmonScope.app` (with the
`lang` folder in `Contents/Resources`) and `dist/nmonScope-macos-universal.dmg`. The app gets an ad-hoc signature,
enough to run it locally.

## Automatic builds and releases

`.github/workflows/build.yml` builds on every push to `main` and on pull requests:

| Job | Runner | Output |
| --- | --- | --- |
| macos | `macos-latest` | `nmonScope-macos-universal.dmg`, `nmonScope-macos-universal.zip` |
| windows | `windows-latest` | `nmonScope-windows-x86_64.zip` (`nmonScope.exe` + `lang`) |
| linux | `ubuntu-22.04` | `nmonScope-linux-x86_64.tar.gz` (`nmonScope` + `lang`) |

The files are available as workflow artifacts. To publish a release:

1. set `version` in `Cargo.toml` (it ends up in the macOS app);
2. commit and push;
3. tag the commit and push the tag:
   ```bash
   git tag v0.2.0
   git push origin v0.2.0
   ```

The `release` job attaches the files to a GitHub Release named *nmonScope v0.2.0*.

## Source layout

| File | Contents |
| --- | --- |
| `src/main.rs` | start-up, command-line options, parallel loading |
| `src/data.rs` | nmon parser, tables, date and number formatting |
| `src/analysis.rs` | indicators, thresholds, critical events, warning signs, recurrence, forecast, processes |
| `src/app.rs` | user interface: period strip, Trends, Processes, Predictive analysis |
| `src/i18n.rs` | interface translations (reads `lang/*.lng`) |
| `src/theme.rs` | colours, fonts and widget style |
| `lang/` | language files |
| `scripts/bundle_macos.sh` | macOS app bundling |
