# Release process

How a release is built and published. For the facts about each package, see [[Packaging reference]]. For the reasons, see [[Packaging and platforms]].

## Build the AppImage

`scripts/appimage.sh <unpacked linux bundle>`: <!-- scripts/appimage.sh:1-62 -->

- downloads `appimagetool` 1.9.1 and the type2 runtime `20251108`, pinned by SHA-256, into `target/appimage-tools`;
- copies the bundle to an AppDir, drops `install-desktop-entry.sh` and `rwpm-mime.xml`, links `AppRun` → `rwpm`, adds an icon and `rwpm.desktop` (with `MimeType` and `%f`), and puts the type definition in `usr/share/mime/packages/rwpm.xml`;
- runs `appimagetool` with `APPIMAGE_EXTRACT_AND_RUN=1`, so the build machine needs no FUSE.

Output: `target/dist/rwpm-<version>-x86_64.AppImage`. <!-- scripts/appimage.sh:58 -->

## Release pipeline

Commits follow Conventional Commits. They are checked on pull requests and by a local `commit-msg` hook (`cog verify`).

CI (`ci.yml`) runs `cargo fmt --check`, `cargo clippy` for Linux and for `x86_64-pc-windows-gnu` with `-D warnings`, and `cargo test --workspace`. <!-- .github/workflows/ci.yml:32-51 -->

On every push to `main`, `release.yml` runs: <!-- .github/workflows/release.yml:1-184 -->

```mermaid
flowchart LR
    A[push to main] --> B[CI]
    B -->|green| C[plan: cog bump --auto --dry-run]
    C -->|no feat/fix| Z[stop]
    C -->|vX.Y.Z| D1[build linux: package.sh + appimage.sh + deb-rpm.sh]
    C -->|vX.Y.Z| D2[build windows: package.sh + installer.sh]
    C -->|vX.Y.Z| D3[build macos: package.sh]
    D1 --> E[publish]
    D2 --> E
    D3 --> E
    E --> F[cog bump --auto: commit + tag + CHANGELOG]
    F --> G[git push --atomic main + tag]
    G --> H[gh release create with all bundles + SHA256SUMS]
    H --> I[aur: update the AUR packages]
```

1. **plan** works out the next version with `cog bump --auto --dry-run`. If there is no `feat`/`fix` since the last tag, nothing is released. <!-- .github/workflows/release.yml:29-70 -->
2. **build** runs Linux, Windows and macOS (a `macos-14` runner) in parallel (matrix). It writes the planned version into `Cargo.toml` first, so bundle names match. The soldier toolchain and build are cached (key: `rust-toolchain.toml`, `Cargo.lock`, `scripts/package.sh`); Windows uses `Swatinem/rust-cache`. <!-- .github/workflows/release.yml:72-137 -->
3. **publish** runs `cog bump --auto` (bump commit, tag, `CHANGELOG.md`), checks the tag matches the plan, then pushes the commit and tag in one `git push --atomic`. That push fails if `main` moved on. It then writes a `SHA256SUMS` file over every file and checks it, and creates the GitHub Release with every bundle and that file. The in-app updater checks its downloads against `SHA256SUMS`. <!-- .github/workflows/release.yml:139-184,209-215 -->
4. **aur** runs after the release. It moves the two AUR packages to the new version with `scripts/aur.sh <version> --push`. It does nothing until the `AUR_SSH_KEY` secret exists, and a failure here never touches the release. <!-- .github/workflows/release.yml:224-255 -->

All bundles are built before anything is pushed. Release assets: Linux `.tar.gz`, `.AppImage`, `.deb` and `.rpm`; Windows `.zip` and `-setup.exe`; macOS `-macos-arm64.zip`; and `SHA256SUMS`. <!-- .github/workflows/release.yml:129-137,147-151,159-168 --> A manual run with an existing tag re-publishes that version without a bump. <!-- .github/workflows/release.yml:10-14, 53-57 -->

Actions are pinned by SHA.
