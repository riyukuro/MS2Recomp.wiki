# MS2Recomp

MS2Recomp is a work-in-progress recompilation of the MapleStory 2 client (KMS2 development build, x64, April 2022). Functions recovered from the original executable are rewritten as C++ and compiled into a replacement executable. Most recovered functions match the original machine code byte for byte. The project also builds a development proxy DLL that redirects calls into the recovered code.

The full executable can be built in Visual Studio with the required toolchain and SDKs, without needing the original client executable. The repository does not include the client, game assets, Gamebryo source, or other SDKs; consult the build guide for prerequisites.

## Progress

The table below is regenerated on each publish, along with the progress image.

| Area | Functions | Matched | Equivalent | Done |
|---|---:|---:|---:|---:|
| Game · ms2 | 176,763 | 176,596 (99.9%) | 162 (0.1%) | 100.0% |
| Runtime & middleware | 24,707 | 23,546 (95.3%) | 890 (3.6%) | 98.9% |
| Gamebryo engine | 16,733 | 16,682 (99.7%) | 34 (0.2%) | 99.9% |
| Game framework · egf | 12,901 | 12,883 (99.9%) | 17 (0.1%) | 100.0% |
| Libraries | 6,703 | 6,342 (94.6%) | 25 (0.4%) | 95.0% |
| Foundation | 13,037 | 13,021 (99.9%) | 13 (0.1%) | 100.0% |
| Imports | 782 | 780 (99.7%) | 1 (0.1%) | 99.9% |
| **Total** | **251,626** | 249,850 (99.3%) | 1,142 (0.5%) | 99.7% |

Link aliases: 34 left, down from 19,884 on 2026-10-31. An alias is a `/alternatename` line in the no-exe build's `data/fullexe/plain/alias.rsp`. The linker uses it to send a call that the recovered code makes under a placeholder name or signature to the real function. An alias goes away once every caller uses the real declaration; the goal is 0.

The totals exclude Nexon Messenger functions, which are stubbed by design. See the repository's [README](https://github.com/riyukuro/MS2Recomp/blob/main/README.md) for the full breakdown and notes on functions that are not counted as missing.

## Guides

- [[How Matching Works]] — matching terminology, symbols, and compiler setup.
- [[Codegen Patterns]] — practical clues for recovering source shapes from compiler output.
- [[Schema Atlas]] — index for generated game data, packet, and type references.

Project documentation: [README](https://github.com/riyukuro/MS2Recomp/blob/main/README.md) · [Building](https://github.com/riyukuro/MS2Recomp/blob/main/BUILDING.md) · [Contributing](https://github.com/riyukuro/MS2Recomp/blob/main/CONTRIBUTING.md).
