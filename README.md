# PC Guy

[中文](README.zh.md) | English

> A Windows system management and AI assistant toolkit by the [samai.cc](https://samai.cc) group.

PC Guy is a desktop utility written in Go for Windows, macOS and Linux, with a web-based management panel and a system tray icon, helping you easily optimize and maintain your Windows PC.

## Features
- **🤖 AI Smart Assistant**: Built-in AI chat assistant with natural language interaction. Users can chat with AI directly in the panel, consult system issues, get operation suggestions, and let AI help analyze computer conditions and execute tasks.

- **Memory Cleanup**: Scan memory usage and free up memory by clearing working sets of processes with one click.
- **CPU Monitor**: View CPU usage, core count, temperature (temperature may be unavailable on some devices), and process count.
- **Process Manager**: List all processes with CPU/memory usage, sort by usage, and terminate suspicious or high-usage processes (with auto-refresh).
- **Junk Cleaner**: Scan and clean system temp files, Recycle Bin, browser caches, Windows logs, prefetch, and recent documents.
- **Software Manager**: List installed software and uninstall with one click.
- **Startup Manager**: View / enable / disable / delete startup items (registry Run keys and Startup folder).
- **Force Delete**: Recursively force-delete folders (ignoring read-only / hidden attributes).
- **Agent Takeover**: Bundles the `samcommand` service. Temporarily enable "Takeover Mode" so another AI agent can execute commands remotely via a public URL to help fix issues; the panel shows the public address and auth token — turn it off when done.
- **System Tray**: Right-click menu with mutually exclusive "Run at startup / Cancel startup", "Enable / Disable takeover mode", "Management panel", and "Exit".

## Download & Install

### Option 1: Router installer (recommended)

`pcguy-online-installer.exe` (~68 KB, zero runtime dependencies) automatically probes first-byte latency of the ModelScope CDN, direct GitHub, and three GitHub acceleration mirrors, picks the fastest route, downloads the latest installer, and launches it once SHA-256 verification passes:

- Grab `pcguy-online-installer.exe` from the latest [Releases](https://github.com/samaidev/pcguy_r/releases) (unified release: setup + online installer)
- Double-click to run; it is fully automatic: probe routes -> download (auto-failover) -> verify -> launch installer

### Option 2: Manual download

Go to the [Releases](https://github.com/samaidev/pcguy_r/releases) page and download the latest `PCGuy-setup-x.x.x.exe` installer. Double-click to install; shortcuts are created on the desktop and in the Start menu. A portable edition (`PCGuy-x.x.x-portable.zip`, no installer) is also attached to each release and mirrored in this repository.

### macOS one-line install (Intel, installs to /Applications)

Installs the latest dmg to `/Applications`, removes the Gatekeeper quarantine (ad-hoc signed build), and cleans up:

```bash
TAG=$(basename "$(curl -sLo /dev/null -w '%{url_effective}' https://github.com/samaidev/pcguy_r/releases/latest)") && curl -sL "https://github.com/samaidev/pcguy_r/releases/download/$TAG/PCGuy-${TAG#v}-macos-amd64.dmg" -o /tmp/PCGuy.dmg && hdiutil attach /tmp/PCGuy.dmg -nobrowse -quiet && cp -R "/Volumes/PC Guy/PC Guy.app" /Applications/ && hdiutil detach "/Volumes/PC Guy" -quiet && xattr -dr com.apple.quarantine "/Applications/PC Guy.app" && rm -f /tmp/PCGuy.dmg && echo "PC Guy installed -> /Applications"
```

> Apple Silicon: this build is Intel (amd64) and runs via Rosetta 2; a native arm64 build can be produced with `ARCH=arm64 scripts/packaging/macos/build_macos_app.sh` in the main repo.

### Linux one-line install (installs to /usr/local/bin)

Downloads the latest desktop binary to `/usr/local/bin/pcguy`:

```bash
TAG=$(basename "$(curl -sLo /dev/null -w '%{url_effective}' https://github.com/samaidev/pcguy_r/releases/latest)") && curl -sL -o /tmp/pcguy-linux "https://github.com/samaidev/pcguy_r/releases/download/$TAG/PCGuy-${TAG#v}-linux-amd64" && chmod +x /tmp/pcguy-linux && sudo mv /tmp/pcguy-linux /usr/local/bin/pcguy && echo "PC Guy installed -> /usr/local/bin/pcguy (run: pcguy)"
```

> Linux needs a desktop session with the WebKitGTK 4.1 runtime (`libwebkit2gtk-4.1-0`, `libgtk-3-0`) — install them with the system package manager if missing. Build verified with the packaging script in the main repo (`scripts/packaging/linux/`); on the proot-based test box the GUI could not be fully launched yet, so a real desktop session is the intended target.

> Maintainers: after publishing a new release, run `python tools/make_manifest.py <version> PCGuy-setup-<version>.exe` to regenerate and commit `manifest.txt`; also upload the installer to ModelScope `luoyunlan168/pcguy_r`. The router validates integrity from that manifest, so new releases need no recompile of the router.

**Latest: v1.3.88** — first cross-platform release:

- macOS support: native `.app` bundle + one-line dmg install (tray, turbo scheduler, process manager, AI assistant all working; Intel build, Rosetta 2 on Apple Silicon)
- Linux desktop build (WebKitGTK 4.1) + one-line install to `/usr/local/bin`
- Turbo governor ported to unix `nice`-based scheduling (samos-sched discipline: foreground guard, confirm-before-throttle, full restore)
- Windows unchanged (setup + online installer, same as before)

## Usage

After launch, the PC Guy icon appears in the system tray. Right-click to open the management panel or exit.

The UI defaults to English and also supports Chinese. Switch via the button at the top-right of the panel or a launch argument:

```bash
pcguy.exe            # English (default)
pcguy.exe --lang zh # Chinese
```

## About samai.cc

samai.cc is a group focused on AI and system-tool development, dedicated to helping users get more out of their computers through intelligent solutions. Learn more at <https://samai.cc>.
