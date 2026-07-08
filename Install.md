# Install

Musicott installers are unsigned (no Apple notarization, no Windows Authenticode). Each platform has a one-time security workaround. On first launch, a branded splash screen is shown for a few seconds while Musicott loads your library — this is normal startup behavior.

## Linux (AppImage)

1. Download `Musicott-X.Y.Z-x86_64.AppImage` from the [latest release](https://github.com/octaviospain/Musicott/releases/latest).
2. Make it executable and run:
   ```bash
   chmod +x Musicott-*.AppImage
   ./Musicott-*.AppImage
   ```
3. (Optional) Move it to `~/Applications/` or somewhere on `$PATH`.

No JDK required — the AppImage bundles its own Java runtime.

## Linux (Arch — AUR)

```bash
yay -S musicott
# or
paru -S musicott
```

The AUR package builds Musicott from source. JDK 25+ is pulled in as a build dependency.

## Windows

1. Download `Musicott-X.Y.Z.exe` from the [latest release](https://github.com/octaviospain/Musicott/releases/latest).
2. Double-click the installer.
3. Windows SmartScreen will warn "Windows protected your PC — Unknown publisher". Click **More info** → **Run anyway**.
4. Follow the installer prompts.

The installer adds Musicott to the Start menu and Programs list.

## macOS

1. Download `Musicott-X.Y.Z.dmg` from the [latest release](https://github.com/octaviospain/Musicott/releases/latest).
2. Mount the DMG and drag `Musicott.app` to your `/Applications` folder.
3. **macOS Sequoia 15.1+:** the right-click → Open bypass no longer works for unsigned apps. Run this once in Terminal to remove the quarantine attribute:
   ```bash
   xattr -d com.apple.quarantine /Applications/Musicott.app
   ```
4. Launch Musicott from Applications or Spotlight.

If you skip step 3 on Sequoia, the app will be silently blocked at launch with no error dialog.

## Build from source

If you prefer to build instead of using a prebuilt installer:

```bash
git clone https://github.com/octaviospain/Musicott.git
cd Musicott
gradle run                  # launch
gradle jpackage             # build a native installer for the current OS
```

Requires JDK 25+ and Gradle 9.4+. The native installer lands under `build/jpackage/`. The
launcher and packaged runtime enable compact object headers (`-XX:+UseCompactObjectHeaders`,
a JDK 25 product feature) to reduce the app's memory footprint.

## Related pages

- [Architecture](Architecture) — how the app boots and what the startup splash is doing
- [Import](Import) — first steps after installing: adding music to your library
