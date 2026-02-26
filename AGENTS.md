# AGENTS.md

## Cursor Cloud specific instructions

This is the **Crazyflie 2.0 firmware** — a bare-metal embedded C project for the STM32F405 microcontroller, built on FreeRTOS. There are no web services, databases, or runtime applications; the build produces firmware binaries (`cflie.elf`, `.hex`, `.bin`, `.dfu`) for flashing onto physical drone hardware.

### System dependencies (pre-installed on VM)

- `gcc-arm-none-eabi` — ARM cross-compiler (installed via `apt`)
- `python2` — Python 2.7 (built from source at `/usr/local/bin/python2`; required by `scripts/versionTemplate.py` and `scripts/dfu-convert.py`)
- `make` — GNU Make (build system)

### Build

See `README.md` for make targets. Key commands:

- `make build` — full build (clean version, compile, print version, show size)
- `make compile` — compile only (no version update)
- `make clean` — remove all compiled files

### Notes

- There are **no automated tests** in this codebase. Validation is done via a successful `make build`.
- There is **no lint tool** configured. The C compiler warnings (`-Wall`) serve as the primary static analysis.
- `dfu-convert.py` uses Python 2 syntax (`print` statements). It **must** be run with `python2`, not `python3`.
- `versionTemplate.py` also requires Python 2 due to `subprocess.check_output()` returning `str` in Python 2 vs `bytes` in Python 3.
- The `PYTHON2` variable defaults to `python2` in the Makefile. Override via `config.mk` if needed (see Makefile line 7).
- Build output goes to `bin/` and `bin/dep/`. These directories must exist before building (they are tracked in git).
- The `version.c` file is auto-generated from `utils/src/version.vtpl` during build and removed afterward. Do not commit it.
- Build warnings from ST peripheral libraries and some firmware modules are expected and pre-existing in the codebase.
- Flashing targets (`make flash`, `make cload`, `make flash_dfu`) require physical hardware and are not testable in this VM environment.
