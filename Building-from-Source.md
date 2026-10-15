# Building from Source

## Prerequisites
- **Rust 1.99.0+** — install from <https://rustup.rs>. The project uses the 2024 edition
  and declares `rust-version = "1.99.0"`, so a recent toolchain is required; run
  `rustup update` if `cargo build` reports a too-old toolchain.
- **Linux only:** system development libraries. The quickest way is the helper script,
  which detects your distribution (Debian/Ubuntu, Fedora, Arch):

  ```bash
  ./packaging/linux/build-deps.sh          # add -y for non-interactive
  ```

  Or manually on Debian/Ubuntu:
  ```
  sudo apt install libgtk-3-dev libxcb-render0-dev libxcb-shape0-dev \
    libxcb-xfixes0-dev libspeechd-dev libxkbcommon-dev libssl-dev libx11-dev
  ```

## Compile

```bash
git clone https://github.com/plplecuyer/ximod-architect.git
cd ximod-architect

cargo build --release      # optimized build
cargo run --release        # build and run
```

The executable is `target/release/ximod-architect` (`.exe` on Windows). Make sure the
`assets/` folder (data, fonts, locales) and the `Manuals/` folder are next to it at
runtime.

## Checks
`cargo fmt --all --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test`
(about 300 tests) run in CI on every push; please keep them green.

## Application icons
Place your icons in `assets/icons/` before building: `ximod-architect.ico` (Windows,
embedded at compile time via `build.rs`), `ximod-architect.icns` (macOS),
`ximod-architect.svg` (Linux), `ximod-architect.png` (runtime icon).

## Packaging
- **Windows installer:** `packaging/windows/ximod-architect.iss` (Inno Setup 6).
- **macOS bundle:** `packaging/macos/create-bundle.sh` (universal `.app`, optional `.dmg`,
  signing/notarization).
- **Linux:** `packaging/linux/install.sh`.

## Automated builds (CI)
The GitHub Actions workflow `.github/workflows/release.yml` builds Linux, Windows and macOS
binaries — and the Windows `setup.exe` — automatically on every `vX.Y.Z` tag, and attaches
them to a GitHub Release whose text comes from `RELEASE_NOTES_<tag>.md`. Push a tag to trigger it:

```bash
git tag -a v2.2.0 -m "XIMOD Architect 2.2.0"
git push origin v2.2.0
```
