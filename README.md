# Torneko no Daibōken: Fushigi no Dungeon SNES recomp

This repository is a starting point for a SNESRecomp port, not yet a
scaffolded or playable game. A cartridge dump has not been supplied, so no
ROM revision, identity, analysis configuration, generated code or build has
been verified.

## Create the port

Follow the [SNESRecomp getting started guide](https://github.com/RetroPortingToolKit/snesrecomp/blob/main/docs/GETTING_STARTED.md)
to install Git, Python 3.11+, Rust 1.85+, CMake and a C/C++ toolchain. On
Windows, use Developer PowerShell for Visual Studio 2022 and Git for Windows.
Keep your own unmodified Torneko cartridge dump outside this repository.

From an SNESRecomp checkout, probe the dump first:

```powershell
python tools/new_project/probe_rom.py 'D:\ROMs\Torneko.sfc'
```

Replace the example path with your dump. Resolve an unexpected mapping,
coprocessor or invalid checksum before proceeding; the checksum alone does
not authenticate a dump. Then create a separate scaffold (replace the paths):

```powershell
powershell -File tools\new_project\setup_project.ps1 `
  -Rom 'D:\ROMs\Torneko.sfc' -Dir D:\SNESDev -Name 'Torneko' -Yes `
  --players 1 --recomp-ui --no-netplay --no-fetch-boxart --no-github `
  --generate --no-build
```

The scaffold is created in `D:\SNESDev\TornekoSNESRecomp`, not in this
repository. Generation must succeed before proceeding. Integrate its
hand-written project files, ROM identity and analysis configuration into this
repository; preserve the generated `.gitmodules` entries and exact submodule
pins, and merge its README and `.gitignore` with these files. Do not copy its
`.git` directory, ROM, local `rom.cfg`, generated `src/gen`, or build output.
Review the staged files before committing.

After integration, initialize the submodules, regenerate from the same dump,
and build (replace the ROM path):

```powershell
git submodule update --init --recursive
& 'C:\Program Files\Git\bin\bash.exe' tools/regen.sh --rom 'D:/ROMs/Torneko.sfc'
cmake -S . -B build -G 'Visual Studio 17 2022' -A x64
cmake --build build --config Release --parallel
.\build\Release\TornekoSNESRecomp.exe
```

A successful build is not proof the game works. Verify cold boot, title menu,
game start, input, graphics and audio against a trusted emulator before
claiming support. Game-specific integration starts in `src/game_rtl.c`;
change `recomp/symbols.toml` and `recomp/bank*.cfg` for analysis, and
regenerate rather than editing `src/gen`.
