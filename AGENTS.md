# AGENTS.md

## Cursor Cloud specific instructions

### This is a Windows-only native application — it cannot be built or run on the Linux Cloud Agent VM

This repository is **CrystalDiskInfo**, a native **Windows C++ / MFC desktop application** (disk S.M.A.R.T. / health monitor). It is fundamentally incompatible with the Linux (Ubuntu) Cloud Agent environment. Do not spend time trying to install Linux dependencies, cross-compile, or run it here — none of that is possible.

Why it cannot run on Linux:
- **Build system is MSBuild / Visual Studio only** (`DiskInfo.sln` is "Visual Studio 15 / 2017" format; `DiskInfo.vcxproj` targets `Win32|x64|ARM|ARM64`). There is no CMake/Makefile/autotools and no package manager (no `package.json`, `requirements.txt`, etc.).
- **Uses MFC** (`afxwin.h`, `afxdhtml.h`, `afxcontrolbars.h`) which is a proprietary Microsoft library available only with MSVC on Windows — it is not available for GCC/Clang/MinGW.
- **Uses Win32-only runtime APIs**: disk IOCTL / SCSI pass-through / NVMe / WMI (`Winmgmt`). These have no Linux equivalents.
- **Requires Administrator privileges** (the linker sets `RequireAdministrator`) and **real storage hardware** for any meaningful end-to-end behavior.

Additional gotchas:
- The repo does **not** include resource files. Per `README.md`, resources must be downloaded separately from the CrystalMark site before a real build. No prebuilt binaries are committed either, so tools like Wine cannot be used to run it from this repo.
- There are **no automated tests, no lint config, and no CI** in this repository. There is nothing to lint/test on any platform from the repo as-is.

How to actually build/run (for reference — requires a real Windows machine, not this VM):
- Windows 10/11 with **Visual Studio 2019+**, the **Desktop development with C++** workload including **MFC**, and the **Windows 10 SDK**.
- Open `DiskInfo.sln`, pick a configuration (`Debug`, `Release`, `ReleaseShizuku`, `ReleaseKureiKei`) and platform, then Build. CLI equivalent: `msbuild DiskInfo.sln /p:Configuration=Release /p:Platform=x64`.
- Run the produced `DiskInfoXX.exe` as Administrator.
