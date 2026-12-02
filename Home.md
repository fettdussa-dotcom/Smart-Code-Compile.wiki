SmartCompile Wiki
Right-click any code file on Windows and compile it with the right command, chosen automatically for that file.
SmartCompile reads your source code, works out the compiler, flags and libraries it needs, runs the build in a console window, and offers to run the result. For a C++ file that uses threads and Winsock, it builds:
```
g++ -std=c++17 -O2 -pthread network_scanner.cpp -o network_scanner.exe -lws2_32
```
> **Current version: 2.0.0, Windows only.** A Linux version is planned for a later release.
---
Quick start
Download `SmartCompileSetup.exe` from the Releases page and run it.
The window shows which compilers you already have. Tick any missing ones and press Install checked compilers (winget) if you want them.
Press Install SmartCompile.
Right-click a source file and choose Smart Compile.
On Windows 11 it is under Show more options (or hold Shift while right-clicking).
No admin rights are needed. To remove it, use Settings → Apps → SmartCompile, or run the setup again and press Uninstall.
---
Wiki pages
Page	What's in it
[[Installation]]	Install, update, uninstall, command-line options, building the exe yourself
[[Supported Languages]]	Every language and what command each one gets
[[C and C++ Detection]]	How standards, flags and libraries are chosen, and the header-to-library table
[[Manual Override]]	Using a `compile:` comment to set your own command
[[Settings]]	Options at the top of `SmartCompile.ps1`
[[Troubleshooting]]	Common errors and fixes
[[FAQ]]	Short answers to common questions
[[Contributing]]	Adding languages and library mappings
---
What it does
Per-file detection. Flags and libraries come from what the code actually uses, for example `<winsock2.h>` → `-lws2_32`, `<thread>` → `-pthread`.
20+ languages. C, C++, C#, Java, Rust, Go, Python, TypeScript, Kotlin, Swift, Zig, Nim, D, Haskell, Fortran, Pascal, NASM, Dart, OCaml, COBOL, Crystal, Odin, plus syntax checks for JS, Ruby, PHP, Perl and Lua.
Multi-file C/C++. Follows `#include "local.h"` and also compiles the matching `local.cpp` / `local.c`.
Project-aware. Uses `cargo`, `go build`, `dotnet build` or `tsc -p` when it finds a project file.
Setup window. Checks which compilers are installed and can install missing ones with `winget`.
Manual override. One comment line in a file replaces the automatic command.
---
Quick example: override the command
Add this to the top of any file and it is used instead of auto-detection:
```cpp
// compile: g++ -std=c++20 -O3 {file} -o {out} -lws2_32 -lmswsock
```
See [[Manual Override]] for placeholders and comment styles.
---
Requirements
Windows 10 or 11 (PowerShell 5.1 and .NET Framework 4.x are already included)
The compilers for the languages you use. The setup window can install most of them.
---
Need help?
Check [[Troubleshooting]] and the [[FAQ]] first.
Found a bug or want a new language supported? Open an issue and include the file type, the command SmartCompile printed, and the error text.
---
Version history
Version	Highlights
2.0.0	One-file installer (`SmartCompileSetup.exe`), setup window with compiler check, winget compiler install, Apps & features uninstall, silent mode
1.0.0	Initial release: right-click compile with per-file detection for 20+ languages
