# Class and struct atlas

Recovered C++ classes and structs of the MapleStory 2 client, generated from the decompilation sources. Layouts come from `MS2_CHECK_SIZE` / `MS2_CHECK_OFFSET` pins and from offset comments (`// +0xNN`); sizes marked **(scan)** come from the exe RTTI scan when no pin exists. Vftable addresses and complete slot tables come from the exe RTTI dump (`rtti_vftables.tsv`), with slot targets named from the current `symbols.tsv`. Names starting with `Unk_` (or flagged *placeholder-name* / *assumed-names*) are stand-ins; `FUN_` names are unnamed exe addresses.

This page is a summary. The per-class rows are on the subsystem hub pages; the field and vftable tables are on the detail pages. Pages are split so each stays under about 300 KB.

## Subsystems

| Subsystem | Hub | Classes | Source | RTTI only | With size | With vftable | RTTI vftables | RTTI slots |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Client<br>gameplay<br>(src/ms2/client/ms2) | [Class<br>Atlas -<br>client-ms2](Class-Atlas---client-ms2) | 4492 | 4492 | 0 | 1869 | 1472 | 2175 | 49897 |
| Shared<br>game data<br>(src/ms2/commonfiles) | [Class<br>Atlas -<br>commonfiles](Class-Atlas---commonfiles) | 1290 | 1290 | 0 | 947 | 677 | 758 | 2617 |
| Unnamed/recovery<br>units<br>(src/ms2/unnamed) | [Class<br>Atlas -<br>unnamed](Class-Atlas---unnamed) | 649 | 649 | 0 | 151 | 86 | 102 | 1790 |
| Recovered<br>placeholders<br>(src/ms2/placeholder) | [Class<br>Atlas -<br>placeholder](Class-Atlas---placeholder) | 1081 | 1081 | 0 | 989 | 865 | 936 | 7855 |
| RTTI only<br>(game<br>types with<br>no source<br>view) | [Class<br>Atlas -<br>rtti-only](Class-Atlas---rtti-only) | 1247 | 0 | 1247 | 1200 | 1212 | 1227 | 4049 |
| SDK /<br>third-party<br>(RTTI<br>only) | [Class<br>Atlas -<br>sdk](Class-Atlas---sdk) | 851 | 0 | 851 | 475 | 561 | 735 | 7197 |

## Totals

- **9610** classes/structs from source and RTTI (7512 source, 2098 RTTI only: 1247 game, 851 SDK/third-party).
- **5162** RTTI classes in the exe; **4827** joined to a source class; **5933** RTTI vftables and **73405** slots recovered.
- **68259** slots named from `symbols.tsv`, **5146** left as `FUN_<va>`; **38619** slots are source-defined (explicit source address or a matching source virtual).
- **5631** classes have a size (3661 pinned, 1832 from the scan).

## Pages

- [Class Atlas - client-ms2](Class-Atlas---client-ms2) - Client gameplay (src/ms2/client/ms2)
- [Class Atlas - commonfiles](Class-Atlas---commonfiles) - Shared game data (src/ms2/commonfiles)
- [Class Atlas - unnamed](Class-Atlas---unnamed) - Unnamed/recovery units (src/ms2/unnamed)
- [Class Atlas - placeholder](Class-Atlas---placeholder) - Recovered placeholders (src/ms2/placeholder)
- [Class Atlas - rtti-only](Class-Atlas---rtti-only) - RTTI only (game types with no source view)
- [Class Atlas - sdk](Class-Atlas---sdk) - SDK / third-party (RTTI only)

SDK and third-party RTTI types are kept on the separate [Class Atlas - sdk](Class-Atlas---sdk) pages and are never mixed into the game subsystem rows.

