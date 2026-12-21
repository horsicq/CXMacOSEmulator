# CXMacOSEmulator

Run supported arm64 and arm64e macOS command-line Mach-O programs, including compatible universal binaries.

## Run

```sh
CXMacOSEmulator program
```

Use `CXMacOSEmulatorTUI` for the terminal interface or `CXMacOSEmulatorGUI` for the desktop interface. The console sends guest output to stdout and stderr. The GUI and TUI display it in a guest console.

## Build and package

Keep the required libraries in a sibling `_mylibs/` directory (`cdisasm`, `xxbyte`, `xxemul`, `xxfclib`, `xxwidgets`, `xxdebugscript`, and `xxdebug`). Keep [CXEmulator](https://github.com/horsicq/CXEmulator) beside this checkout. The Linux GUI requires GTK 3 development headers.

```sh
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
