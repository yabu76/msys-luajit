<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 Hidefumi Yabu -->
# Msys-luajit

This project is a modified version (tiny-patch) of [LuaJIT](https://luajit.org/), developed by Mike Pall.

## Changes

I created this modified package because I needed a version of LuaJIT that runs within
the MSYS2 MSYS POSIX emulation environment.
I have enabled working this with LuaRocks, but it is unclear how well it will work.

In general, please consider using mingw-w64-x86_64-luajit or WSL2. :-)

## Acknowledgments

This project was created and modified based on the following excellent open-source project:
* [LuaJIT](https://luajit.org/) - Copyright (C) 2005-2026 Mike Pall, License ([MIT](https://opensource.org))
* [mingw-w64-x86_64-luajit](https://packages.msys2.org/packages/mingw-w64-x86_64-luajit) - License([MIT](https://opensource.org))

## License

This project is licensed under the [MIT License](LICENSE).
[![License: MIT](https://shields.io)](LICENSE)


## How to instlal

1. Download luajit-2.1.XXXXX-X-x86_64.pkg.tar.zst from the release/2.1.XXXXX-X directory.
2. Run `pacman -U luajit-2.1.XXXXX-X-x86_64.pkg.tar.zst`
   To uninstall, run `pacman -R luajit`.

## How to re-build

1. clone this project.
2. Run `cd pkgsrc`
3. Run `makepkg -sCLf`
   To create Source-Only package, Run `makepkg -Sf`


## Comparison with other environments

Compared to the MinGW version
Pros:
- Linux-style path notation
- Linux-style process model
- Linux-style device model
- Compatibility with LuaRocks designed for Linux

Cons:
- Slower than the MinGW version
- Prone to memory-related issues (reportedly)

Compared to WSL2 version
Pros:
- Runs on fewer resources
- No need for a serial port proxy

Cons:
- Some system calls do not work (e.g., creating symbolic links)
- Extent of LuaRocks functionality is unclear

Well, enjoy yourself. :-)

