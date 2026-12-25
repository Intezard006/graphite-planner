# Graphite

Graphite is a day planner and outliner for people who keep their notes in plain Markdown files and
want to write chemistry and maths in them.

[![Linux build](https://github.com/Intezard006/graphite-planner/actions/workflows/linux.yml/badge.svg)](https://github.com/Intezard006/graphite-planner/actions/workflows/linux.yml)
[![macOS build](https://github.com/Intezard006/graphite-planner/actions/workflows/macos.yml/badge.svg)](https://github.com/Intezard006/graphite-planner/actions/workflows/macos.yml)
[![Release](https://img.shields.io/github/v/release/Intezard006/graphite-planner?label=release)](https://github.com/Intezard006/graphite-planner/releases)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
![Platforms](https://img.shields.io/badge/platforms-Linux%20%C2%B7%20macOS%20(Apple%20Silicon)-lightgrey)
![Qt 6 · C++17](https://img.shields.io/badge/Qt%206-C%2B%2B17-41cd52)

I wrote it because Logseq, which is built on Electron, felt slow. Graphite reads the same files, so
you can point it at a Logseq folder and carry on. It opens straight away, uses about 25–30 MB of
memory, and does nothing at all while you aren't typing, which your laptop battery will appreciate.

It borrows its look from *Neon Genesis Evangelion*. If that's not your thing, one switch in Settings
turns it off.

Some things it's good at:

- **Planning your day.** Tasks, deadlines that count down, a timeline, a weekly timetable and focus
  timers. Whatever you didn't finish yesterday shows up again today.
- **Writing science.** Type `$…$` for LaTeX and `\ce{…}` for chemistry, and it's drawn right there in
  the line. It can work out molar masses, balance equations, keep track of units
  (`= 2.5 g / M(CuSO4) to mmol`), fill in columns of a lab table and plot the results.
- **Keeping notes.** `[[links]]`, `#tags`, backlinks, search across everything, images and PDF export.
- **Leaving your files alone.** It only rewrites the blocks you edit. The rest of the file stays
  exactly as it was, and the first time it changes a file it keeps a backup.

The [user guide](docs/guide.md) covers every feature, and the [changelog](CHANGELOG.md) says what's
new.

## Install

| You have | Do this |
|---|---|
| A Mac with Apple Silicon (M1 or newer) | [Download the app](#macos-apple-silicon) |
| Arch Linux, Manjaro, EndeavourOS… | [Install the package](#arch-linux-package) |
| Another Linux | [Build it from source](#linux-from-source) |

### macOS (Apple Silicon)

1. Download the `.dmg` from the
   [latest release](https://github.com/Intezard006/graphite-planner/releases/latest).
2. Open it and drag **Graphite** onto **Applications**.
3. macOS will refuse to open it the first time, because I don't pay for an Apple developer
   certificate. Right-click Graphite in Applications and choose **Open**, then **Open** again.

If it still won't open, run this once in Terminal. It removes the "downloaded from the internet" mark
that macOS put on the app:

```sh
xattr -dr com.apple.quarantine /Applications/Graphite.app
```

On a Mac, use ⌘ wherever you see Ctrl, and ⌥ wherever you see Alt. Window blur and colours taken from
your wallpaper only work on Linux. Everything else is the same.

<details>
<summary>Building it on a Mac instead</summary>

You need Apple's command line tools (`xcode-select --install`) and [Homebrew](https://brew.sh).

```sh
brew install qt cmake ninja
git clone --recursive https://github.com/Intezard006/graphite-planner.git
cd graphite-planner
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="$(brew --prefix qt)"
cmake --build build
open build/Graphite.app
```

`-DCMAKE_PREFIX_PATH` tells CMake where Homebrew put Qt. To keep the app, drag `build/Graphite.app`
into Applications. If you want it to work without Homebrew's Qt, run
`/opt/homebrew/opt/qt/bin/macdeployqt build/Graphite.app` first.

</details>

### Arch Linux: package

Download `graphite-planner-<version>-arch.tar.gz` from the
[latest release](https://github.com/Intezard006/graphite-planner/releases/latest), then unpack it and
run the installer:

```sh
tar -xzf graphite-planner-*-arch.tar.gz
cd graphite-planner-*-arch
./install.sh
```

It builds a normal pacman package on your computer and installs it, so give it a few minutes. It will
ask for your password near the end.

### Linux: from source

On Arch, there's a script that does everything and installs to `~/.local`:

```sh
git clone --recursive https://github.com/Intezard006/graphite-planner.git
cd graphite-planner
./install.sh
```

On other distributions, install the build tools first. I haven't tested these myself, so please open
an issue if a package name is wrong.

```sh
# Debian or Ubuntu (24.04 or newer)
sudo apt install build-essential cmake ninja-build qt6-base-dev qt6-wayland git
# Fedora
sudo dnf install gcc-c++ cmake ninja-build qt6-qtbase-devel qt6-qtwayland git
```

Then build and install it:

```sh
git clone --recursive https://github.com/Intezard006/graphite-planner.git
cd graphite-planner
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release    # set up the build
cmake --build build                                        # compile it
cmake --install build --prefix ~/.local                    # copy it into ~/.local
```

If your shell can't find `graphite` afterwards, add `~/.local/bin` to your `PATH`.

The `--recursive` part matters: it also fetches MicroTeX, which draws the formulas. If you forgot it,
run `git submodule update --init` inside the folder.

Two optional extras: the Inter font for body text, and `libnotify` if you want a notification when a
timer ends.

### Updating and uninstalling

| You installed with | To update | To remove |
|---|---|---|
| The macOS app | Install the newer `.dmg` over it | Drag it to the Bin |
| The Arch package | Install the newer one the same way | `sudo pacman -R graphite-planner` |
| `install.sh` | `git pull --recurse-submodules`, then `./install.sh` | `./install.sh --uninstall` |
| CMake by hand | `git pull --recurse-submodules`, then build again | Delete `~/.local/bin/graphite` and `~/.local/share/graphite` |

None of this touches your notes or settings.

## First steps

The first time you open Graphite, it asks for a folder. Pick your Logseq folder, or an empty one to
start fresh. Folders inside it become books, `.md` files become pages, and `journals/` gets a page for
each day.

Then press **F2**. That opens a short hands-on tutorial in your browser, and it's the quickest way to
get comfortable.

The keys you'll use most:

| Key | What it does |
|---|---|
| Enter | New block |
| Tab / Shift+Tab | Indent / outdent |
| Ctrl+Enter | Switch between TODO, DOING and DONE |
| Ctrl+J | Go to today |
| Ctrl+D | See today's timeline |
| Ctrl+K | Search |
| Ctrl+Shift+T | See every open task |
| `/` | Menu of things to insert: dates, tables, formulas, timers… |
| Ctrl+, | Settings |
| Ctrl+/ | Every other key |

## Working on Graphite

Build it as above, then run the tests:

```sh
ctest --test-dir build --output-on-failure
./build/graphite ~/Notes
```

On Linux the tests use temporary folders and leave your settings alone. On a Mac they overwrite your
real Graphite preferences, so let CI run them there.

| Option | Default | Meaning |
|---|---|---|
| `GRAPHITE_PACKAGED` | `OFF` (`ON` on macOS) | for packages: leaves out the in-app updater, which needs the source folder |
| `GRAPHITE_BUILD_UI` | `ON` | `OFF` builds only the Qt-free core and its test |

To make the Arch download, run `packaging/arch/make-tarball.sh`. Pushing a `v*` tag makes GitHub build
the macOS app and attach it to a release.

Here's where things live:

```
src/
  main.cpp       command line, fonts, start-up
  core/          the Markdown parser and writer: plain C++, no Qt, byte-exact round trips
  ui/            main window, outliner, panels and cards, sidebar, NERV panel, theme, snippets
  notes/         link and search index, definitions, the Graphite Essentials pages
  planner/       tasks and subtasks, progress bars, timetable, timers
  chem/          \ce conversion, molar masses, equation balancing, oxidation states
  maths/         quick maths with units, lab tables and plots, function graphs
  render/        formulas (MicroTeX) and images drawn inside the text
  desktop/       wallpaper colours, Hyprland blur, the update watcher
tests/           core, palette, index, chem and ui tests
docs/            user guide, field manual (the F2 tutorial)
packaging/       Arch PKGBUILD and tarball script, macOS Info.plist
third_party/     MicroTeX (git submodule) and tinyxml2
install.sh       build, test and install from source (Arch)
```

## Contributing

Bug reports and pull requests are very welcome. Three things I care about:

- All the tests pass.
- Files stay exactly as they were unless someone edits them. Opening a page must never change it.
- It stays light. No polling, no work while idle, and around 30 MB of memory.

## Licence and credits

Graphite is released under the [MIT licence](LICENSE). It relies on:

- [MicroTeX](https://github.com/NanoMichael/MicroTeX) (MIT), which draws the formulas. Graphite uses
  [a fork](https://github.com/Intezard006/MicroTeX/tree/graphite) with one small fix for Qt.
- [tinyxml2](https://github.com/leethomason/tinyxml2) (zlib licence), which reads MicroTeX's font data.
- [Noto](https://fonts.google.com/noto) fonts (SIL Open Font Licence), which come with the macOS app.

*Neon Genesis Evangelion* and its names belong to khara, Inc. Graphite is an unofficial fan project
that they have nothing to do with, and it doesn't include any of their artwork. If you want the
official unit art in your sidebar, Settings can download it for personal use after you agree, or you
can use a picture of your own.
