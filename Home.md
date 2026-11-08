# MS2Recomp

MS2Recomp is a work-in-progress recompilation of the MapleStory 2 client (KMS2 development build, x64, April 2022). Functions recovered from the original executable are rewritten as C++ and compiled into a replacement executable. Most recovered functions match the original machine code byte for byte. The project also builds a development proxy DLL that redirects calls into the recovered code.

The full executable can be built in Visual Studio with the required toolchain and SDKs, without needing the original client executable. The repository does not include the client, game assets, Gamebryo source, or other SDKs; consult the build guide for prerequisites.

## Progress

The table below is regenerated on each publish, along with the progress image.

| Area | Functions | Matched | Equivalent | Done |
|---|---:|---:|---:|---:|
| Game · ms2 | 176,762 | 176,611 (99.9%) | 147 (0.1%) | 100.0% |
| Runtime & middleware | 24,708 | 23,939 (96.9%) | 651 (2.6%) | 99.5% |
| Gamebryo engine | 16,743 | 16,689 (99.7%) | 27 (0.2%) | 99.8% |
| Game framework · egf | 12,911 | 12,895 (99.9%) | 12 (0.1%) | 100.0% |
| Libraries | 6,703 | 6,345 (94.7%) | 22 (0.3%) | 95.0% |
| Foundation | 13,017 | 13,009 (99.9%) | 4 (0.0%) | 100.0% |
| Imports | 782 | 780 (99.7%) | 1 (0.1%) | 99.9% |
| **Total** | **251,626** | 250,268 (99.5%) | 864 (0.3%) | 99.8% |

Link aliases: 285 left: 11 `/alternatename` lines in the no-exe build's `data/fullexe/plain/alias.rsp` and 274 `#pragma comment(linker, "/alternatename:...")` lines in 40 source files of the same build. The linker uses an alias to send a call that the recovered code makes under a placeholder name or signature to the real function, or to bind a placeholder data name to the real object. An alias goes away once every user takes the real declaration; the goal is 0. The glue file held 19,884 on 2026-10-31. Part of the drop since then is aliases moved into the sources, not removed, which is why both places are counted.

The totals exclude Nexon Messenger functions, which are stubbed by design. See the repository's [README](https://github.com/riyukuro/MS2Recomp/blob/main/README.md) for the full breakdown and notes on functions that are not counted as missing.

## Guides

- [[How Matching Works]] — matching terminology, symbols, and compiler setup.
- [[Codegen Patterns]] — practical clues for recovering source shapes from compiler output.
- [[Schema Atlas]] — index for generated game data, packet, and type references.

Project documentation: [README](https://github.com/riyukuro/MS2Recomp/blob/main/README.md) · [Building](https://github.com/riyukuro/MS2Recomp/blob/main/BUILDING.md) · [Contributing](https://github.com/riyukuro/MS2Recomp/blob/main/CONTRIBUTING.md).
