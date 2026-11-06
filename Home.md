# MS2Recomp

MS2Recomp is a work-in-progress recompilation of the MapleStory 2 client (KMS2 development build, x64, April 2022). Functions recovered from the original executable are rewritten as C++ and compiled into a replacement executable. Most recovered functions match the original machine code byte for byte. The project also builds a development proxy DLL that redirects calls into the recovered code.

The full executable can be built in Visual Studio with the required toolchain and SDKs, without needing the original client executable. The repository does not include the client, game assets, Gamebryo source, or other SDKs; consult the build guide for prerequisites.

## Progress

The table below is regenerated on each publish, along with the progress image.

| Area | Functions | Matched | Equivalent | Done |
|---|---:|---:|---:|---:|
| Game · ms2 | 176,877 | 176,696 (99.9%) | 170 (0.1%) | 100.0% |
| Runtime & middleware | 22,011 | 21,008 (95.4%) | 873 (4.0%) | 99.4% |
| Gamebryo engine | 16,756 | 16,696 (99.6%) | 48 (0.3%) | 99.9% |
| Game framework · egf | 12,806 | 12,762 (99.7%) | 25 (0.2%) | 99.9% |
| Libraries | 6,704 | 6,339 (94.6%) | 28 (0.4%) | 95.0% |
| Foundation | 12,855 | 12,819 (99.7%) | 16 (0.1%) | 99.8% |
| Imports | 782 | 778 (99.5%) | 1 (0.1%) | 99.6% |
| **Total** | **248,791** | 247,098 (99.3%) | 1,161 (0.5%) | 99.8% |

Link aliases: 535 left, down from 19,884 on 2026-10-31. An alias is a `/alternatename` line in the no-exe build's `data/fullexe/plain/alias.rsp`. The linker uses it to send a call that the recovered code makes under a placeholder name or signature to the real function. An alias goes away once every caller uses the real declaration; the goal is 0.

The totals exclude Nexon Messenger functions, which are stubbed by design. See the repository's [README](https://github.com/riyukuro/MS2Recomp/blob/main/README.md) for the full breakdown and notes on functions that are not counted as missing.

## Guides

- [[How Matching Works]] — matching terminology, symbols, and compiler setup.
- [[Codegen Patterns]] — practical clues for recovering source shapes from compiler output.
- [[Schema Atlas]] — index for generated game data, packet, and type references.

Project documentation: [README](https://github.com/riyukuro/MS2Recomp/blob/main/README.md) · [Building](https://github.com/riyukuro/MS2Recomp/blob/main/BUILDING.md) · [Contributing](https://github.com/riyukuro/MS2Recomp/blob/main/CONTRIBUTING.md).
