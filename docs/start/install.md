---
description: Installing an exojac release as the app Exojac, from a setup program on Windows, a disk image on macOS and a Debian package on Linux, or as the command line alone with the installer, the installer's options, where it puts things, checking that it works, how it follows later releases, its usage statistics, and uninstalling.
keywords: installer, install.sh, uninstall, dmg, disk image, macOS app, Applications, code signing, notarized, Gatekeeper, deb, Debian package, Ubuntu, Linux app, desktop entry, apt install, dpkg, Windows app, Windows installer, exojac setup program, Exojac.exe, Start menu, Settings, Apps, quiet install, SmartScreen
---
# Install

A release of exojac is one download for your system. It is an app, Exojac, on Windows, macOS and
Linux: `exojac code` in a window of its own, with the command line in it. Where no window is
wanted (a server, CI, an agent of your own), the installer installs the command line alone.

| System | The app | The command line alone |
|---|---|---|
| Windows (x64) | [A setup program](#the-app-on-windows) | The setup program installs it |
| macOS (Apple Silicon) | [A disk image](#the-app-on-macos) | [The installer](#the-command-line-alone) |
| Linux (x86_64, arm64) | [A Debian package](#the-app-on-linux) | [The installer](#the-command-line-alone) |

Use the assets from the same release for every step. For a private release, download
them while signed in. Automatic and manual `exojac update` downloads need publicly
readable releases. To upgrade a private installation, close the app and install
the newer release using the same steps. Run `exojac update off` to stop automatic
checks on installations that follow releases.

## The app on macOS

On macOS a release is also an app: `exojac-<version>-macos-aarch64.dmg`, among the release's
files, holds `Exojac.app`. Open the image and drag the app into Applications.

- **The app is exojac, the same file.** Opened, it is the command `exojac desktop`: `exojac
  code` in a window of its own, on the project it opened last, with the other projects you have
  open beside it ([code](../toolchain/code.md#exojac-as-an-app)). It follows the releases by
  itself ([update](../toolchain/update.md#an-app)).
- **It is the command line too,** with no second copy. Link its program somewhere on `PATH`:

  ```sh
  ln -s /Applications/Exojac.app/Contents/MacOS/Exojac ~/.local/bin/exojac
  ```

  The file is the command line by any name, that link's and its own: only a launch of the app
  itself, from the Finder, the Dock or `open`, is the app. The installer below is not needed
  beside it, and puts a second exojac in place if it is run.
- **It is signed and notarized by Apple.** macOS opens it as any app it knows: the first time, it
  says the app came from the internet and asks whether to open it, once. The app carries its
  notarization with it, so that holds on a Mac that is offline too.
- It needs macOS 14 or later, on Apple Silicon.

## The app on Linux

On Linux a release is also a Debian package, for Debian, Ubuntu and what is made from them:
`exojac-<version>-linux-x86_64.deb` and `exojac-<version>-linux-aarch64.deb`, among the release's
files. Open the one for your machine with the desktop's installer of packages, or install it from
a terminal, which also brings what it depends on:

```sh
sudo apt install ./exojac-<version>-linux-x86_64.deb
```

- **Exojac is in the desktop's menu.** Opened, it is the command `exojac desktop`: `exojac code`
  in a window of its own, on the project it opened last
  ([code](../toolchain/code.md#exojac-as-an-app)). From its first start
  the menu's entry is one the app keeps for you, with your recent projects
  ([code](../toolchain/code.md#the-app-in-the-system)).
- **It is the command line too,** with no second copy: the package installs the one file as
  `/usr/lib/exojac/exojac`, which the menu's entry starts as `exojac desktop`, and
  `/usr/bin/exojac` as a link to it.
  The installer below is not needed beside it, and puts a second exojac in place if it is run.
- **It brings what its window needs:** GTK 3 and WebKitGTK 4.1
  ([webwindow](../library/webwindow.md#each-platforms-window)), which the package depends on.
- **A newer release is a newer package.** What a package installs is root's, so this exojac
  follows no releases ([update](../toolchain/update.md#an-app)): install the newer release's
  package over it, the same way.
- It is removed as any package is: `sudo apt remove exojac`.

A Linux that does not install Debian packages has the installer, and `exojac desktop` is
the same app there: its first start puts Exojac in the desktop's menu.

## The app on Windows

On Windows a release is also a setup program, `exojac-<version>-windows-x86_64-setup.exe`, among
the release's files. Run it. It installs Exojac for you, the user who runs it, and asks for no
administrator:

| What | Where |
|---|---|
| The app's folder | `%LOCALAPPDATA%\Programs\Exojac\`: `Exojac.exe`, the app; `bin\exojac.exe`, exojac itself; and `uninstall.exe` with `uninstall.json`, which remove it |
| `exojac` on your `Path` | The folder's `bin`, added to your user's `Path`: a terminal opened after it runs `exojac` |
| Exojac in the Start menu | `Exojac.lnk`, a shortcut to `Exojac.exe` |
| Exojac in Settings > Apps | With its version and publisher; **Uninstall** there removes it |
| WebView2 | The runtime the window shows its page with, installed where Windows does not have it, as for any app ([Installing a desktop app](../apps/installing.md#on-windows-a-setup-program)) |

It shows its progress and starts Exojac when it is done.

- **`Exojac.exe` is the app:** it starts `bin\exojac.exe desktop`, which is `exojac code` in a
  window of its own, on the project it opened last
  ([code](../toolchain/code.md#exojac-as-an-app)). It opens no console.
- **`bin\exojac.exe` is exojac,** the one file, and the command line.
- **The setup program and every program it installs are signed,** and Windows names their
  publisher. It may still ask before it runs one it has seen little of, as a new release is:
  choose **More info**, then **Run anyway**, once.
- **It follows the releases from its first start,** as the app does on macOS: a newer
  `bin\exojac.exe` takes the old one's place, and Settings > Apps shows the newer version
  ([update](../toolchain/update.md#an-app)). Running a newer release's setup program over it
  replaces the whole folder, once Exojac is closed.
- **It opens projects in WSL too,** with nothing installed in the distribution: the app puts
  its own release for Linux there the first time
  ([code](../toolchain/code.md#projects-in-wsl)).
- The Windows release is built on Linux. Before publication a Windows runner verifies both
  download checksums and the Authenticode signatures of the setup program and the CLI.
  It checks the CLI version and release ID and builds and runs a Jac program. It leaves setup unopened.

**Installing it with no window,** from a script:

```bat
exojac-<version>-windows-x86_64-setup.exe --quiet
```

`--quiet` shows nothing and starts nothing. It ends with status 0 when Exojac is installed; 1 when
it is not, with why on its error stream, and with nothing changed; and 2 when its command line is
not `--quiet` or nothing.

**Removing it.** Uninstall Exojac in Settings > Apps, or run `uninstall.exe` in its folder,
`--quiet` for no window. It removes the folder, the shortcut, the entry in Settings, the `Path`
entry it added and Open with Exojac from a folder's menu. A program cannot remove its own file while it runs, so Windows PowerShell removes
`uninstall.exe` once it has ended. It ends with status 0 when Exojac is removed; 1 when nothing was
removed, with why; and 3 when everything is removed but `uninstall.exe`, because Windows PowerShell
could not be started to remove it. What exojac kept as it ran is
in `%APPDATA%\exojac` and `%LOCALAPPDATA%\exojac`; delete those yourself.

## The command line alone

On Linux (x86_64 or arm64) and macOS (Apple Silicon), get the installer from the [public releases](https://github.com/exojac/exojac/releases).

```sh
curl -fsSL https://github.com/exojac/exojac/releases/latest/download/install.sh -o install.sh
bash install.sh
```

For an offline or private installation, download the installer, the platform archive and its checksum from the same release. For a private repository, use the authenticated GitHub CLI or the release page. From that directory, replace `X.Y.Z` with the release version and run

```sh
EXOJAC_RELEASE_DIR=. bash install.sh --version X.Y.Z
```

Then check it:

```sh
exojac --version
echo 'with entry { print("hello from exojac"); }' > hello.jac
exojac build hello.jac -o hello
./hello
```

```text
hello from exojac
```

`exojac --version` prints `exojac <version> (<platform>, <release ID>)`. The short ID identifies the source revision in the release manifest. An exojac that was built from a checkout instead of installed from a release prints `exojac, built from source (<platform>)`.

The documentation came with it. `exojac docs` prints the map of its pages, and `exojac docs <word>` the page that defines a word, an error code or a command; see [docs and skills](../toolchain/docs.md) (`exojac docs toolchain/docs`).

## What the installer does

1. Works out the platform from `uname`: `linux-x86_64`, `linux-aarch64` or `macos-aarch64`.
2. Uses the version you named for a local installation. Online it uses the public exojac repository by default. For another publicly readable GitHub release, set `RELEASES_REPO=owner/repository` instead of `EXOJAC_RELEASE_DIR` to fetch the latest version or the version you name.
3. Reads `exojac-<version>-<platform>.gz` and its `.sha256`, and stops unless the download matches the checksum. On a terminal it shows the download's progress.
4. Unpacks it as `~/.local/bin/exojac`, in place of the exojac that was there: the file is written under another name beside it and renamed, so an exojac that is running is never a file half written.
5. Removes what an older release's installer left in `~/.exojac`, when releases were unpacked archives: each version's directory and the link `current`. What is recorded of exojac's use stays.
6. Builds and runs a one-line program with the installed compiler, started by its name as you will start it, with `EXOJAC_TELEMETRY=off`: the installer's build records nothing of its use. If that fails, the installer says so and exits with status 1; the file stays where it was put.
7. Makes the installed exojac the one that follows the releases (`exojac update on`), and says so. With `--version` it turns that off instead (`exojac update off`): a release installed by its version stays at it.
8. Says that exojac collects anonymous usage statistics, and how to turn that off.
9. If `~/.local/bin` is not on `PATH`, prints the line to add to your shell's profile.

It needs `gzip` and either `sha256sum` or `shasum`. Network installation also requires `curl`. Nothing else is installed: a release is that one file.

exojac carries its runtime, its documentation and its toolchain inside itself ([What one download contains](index.md#what-one-download-contains)). It needs no configuration file and no environment variable, and it runs from wherever the file is put.

## Later releases

An exojac installed as the latest release follows the releases. When a build, a test run, an install or `exojac dev` starts, it asks which release is the newest, at most once a day and alongside the command, which waits for nothing. It fetches a newer release, checks it against its digest and tries it, and that release takes exojac's place when a command next starts with no other running; the command says so in one line. `exojac update` does the same at once, `exojac update <version>` takes a named release and stays at it, and `exojac update off` or `EXOJAC_UPDATE=off` leaves exojac as it is. [update](../toolchain/update.md) (`exojac docs update`) has all of it.

## Usage statistics

A release of exojac counts what it is used for (which commands run, the codes of the diagnostics they report, its version and platform) and nothing a command was given: no file names, no source, no arguments. Its first run prints a notice saying so. `EXOJAC_TELEMETRY=off` or `DO_NOT_TRACK=1` keeps it off wherever it is set. [telemetry](../toolchain/telemetry.md) (`exojac docs telemetry`) lists every field of a report.

## Options

Pass options to the installer script.

```sh
RELEASES_REPO=owner/repository bash install.sh --version 0.1.1
bash install.sh --uninstall
```

| Option | What it does |
|---|---|
| `--version <V>` | Install release `V` (`0.1.1` or `v0.1.1`) instead of the latest, and stay at it: that exojac does not follow the releases until `exojac update on` |
| `--uninstall` | Remove exojac (below) |
| `--help`, `-h` | Print the installer's usage |

| Environment variable | What it changes | Default |
|---|---|---|
| `EXOJAC_RELEASE_DIR` | Directory holding the archive and checksum for `--version`. Leave `RELEASES_REPO` unset. | none |
| `RELEASES_REPO` | GitHub `owner/repository` for online installation. Leave `EXOJAC_RELEASE_DIR` unset. | `exojac/exojac` |
| `EXOJAC_BIN_DIR` | Where `exojac` goes | `~/.local/bin` |
| `EXOJAC_STORE_DIR`, `XDG_CACHE_HOME` | Read by `--uninstall` alone, as exojac reads them: where the parent of the store it removes is | `exojac/` in the per-user cache directory |
| `GITHUB_TOKEN`, `GH_TOKEN` | Sent with the request for the latest release, so the request is not held to GitHub's unauthenticated rate limit | none |

exojac itself also reads the store settings and `EXOJAC_RELEASE_DIR`. When
[building for another platform](../toolchain/build.md#--target-building-for-another-platform),
place that platform’s command archive, checksum and the release manifest in the
directory and set the variable for the build.

## Where things are

```text
~/.local/bin/exojac
```

That file is the install. Installing another version replaces it, so one version is installed at a time; `--version` puts a named release in its place, and so does `exojac update`.

Four more places are written when exojac runs, not when it is installed:

- Its store, in your per-user cache directory (`~/Library/Caches/exojac` on macOS, `$XDG_CACHE_HOME/exojac` or `~/.cache/exojac` on Linux, `%LOCALAPPDATA%\exojac` on Windows): what builds keep, what exojac fetches, and what it writes out of itself the first time a tool has to read it as a file. What nothing holds any more is taken out when a new exojac first runs, or by `exojac store collect`, and all of it is made again when it is missing. See [The store](../toolchain/store.md).
- A `.jac/` directory in each project you build or test. See [Projects](../toolchain/projects.md).
- `~/.exojac/telemetry/`, records of exojac's use. See [telemetry](../toolchain/telemetry.md#where-it-is-kept).
- `~/.exojac/update/`, which exojac follows the releases and when it last asked for the newest; and `.exojac.next` beside exojac, a release that is ready to take its place. See [update](../toolchain/update.md#where-it-is-kept).

## Uninstalling

`--uninstall` removes `$EXOJAC_BIN_DIR/exojac` with a release that is ready beside it, exojac's store and `~/.exojac`, what is recorded of exojac's use and of its updates. The installer cleans the tagged `artifacts-v3/` store under `EXOJAC_STORE_DIR` or the default cache root. It leaves other files and stores from earlier formats in place and removes empty directories. It leaves your projects' `.jac/` directories; delete those yourself. The app is removed as any app is, by moving `Exojac.app` to the Trash on macOS, with `sudo apt remove exojac` on Linux and in Settings > Apps on Windows; `--uninstall` removes what it kept in the store and in `~/.exojac`.

## Platforms the installer does not cover

| Platform | What to do |
|---|---|
| Windows | Use [the Windows setup program](#the-app-on-windows) or extract `exojac.exe` from `exojac-<version>-windows-x86_64.exe.gz`. The shell installer refuses to run under MSYS, MinGW or Cygwin. Under WSL2 it installs the Linux release. |
| macOS on Intel | No release. An exojac on another platform builds programs for it: `--target macos-x86_64` |
| Anything else | The installer stops with `Unsupported operating system` or `Unsupported architecture` |

## What goes wrong

| Message | Cause |
|---|---|
| `Required command not found: curl` (or `gzip`) | Install the command and run the installer again |
| `Failed to query GitHub for the latest release.` | No connection, or the rate limit: name a version with `--version`, or set `GITHUB_TOKEN` |
| `Failed to download ...` | The release does not exist, or has no exojac for this platform |
| `Checksum verification failed.` | The download does not match the release's `.sha256`. Nothing is installed |
| `Failed to unpack ...` | The directory exojac goes in cannot be written, or the disk is full. The exojac that was there is as it was |
| `... could not compile and run a test program on this machine.` | The release was installed but cannot build a program here |

After installing, continue with [A first program](first-program.md) (`exojac docs first-program`).
