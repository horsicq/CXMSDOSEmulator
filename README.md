# CXMSDOSEmulator

Run MS-DOS COM and real-mode MZ programs with VGA text and graphics output.

## Run

```sh
CXMSDOSEmulator PROGRAM.COM
```

Use `CXMSDOSEmulatorTUI` for the terminal interface or `CXMSDOSEmulatorGUI` for the desktop interface. The loader detects MZ files automatically. Override it with `--format com` or `--format mz`. Use `--workdir` for guest files.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory and CXEmulator beside this checkout.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
