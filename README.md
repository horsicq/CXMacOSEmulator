# CXMacOSEmulator

Run supported arm64, arm64e and x86-64 macOS command-line Mach-O programs, including compatible universal binaries. Programs built for older systems (`LC_DYLD_INFO`) work too.

## Run

```sh
CXMacOSEmulator program
```

Use `CXMacOSEmulatorTUI` for the terminal interface or `CXMacOSEmulatorGUI` for the desktop interface. The console sends guest output to stdout and stderr. The GUI and TUI display it in a guest console.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory and CXEmulator beside this checkout.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
