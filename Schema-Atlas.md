# Schema Atlas

Reference pages generated from the decompiled client source. They are regenerated as the decompilation progresses, so names and coverage improve over time. Placeholder names (`FUN_<va>`, `Unk_*`) mark things whose original names are not recovered yet; see [[How Matching Works]].

## Game data (XML tables)

**[[XML Tables Index]]**: every XML data table the client loads, one page per data file. Each page lists the element nesting and, per attribute, the C++ type it is read into, the struct field it fills, its default value, its enum type, and the reader function. Enum values are collected on [[XML Enums]].

369 tables, 6,008 attribute rows; 98.4% are fully typed. Known limits: a loader shared by several variants of a table (for example the shop tables) repeats its full schema on each variant page; some loaders get their file path at run time and are listed by source unit instead.

Machine-readable data: [atlas-xml.json](https://raw.githubusercontent.com/wiki/riyukuro/MS2Recomp/data/atlas-xml.json).

## Network packets

In progress: the opcode list of this client (send and receive) with the field layout each handler reads or writes.

## Classes and structs

Start at [[Class Atlas]]. It covers the client's classes and structs, with their sizes, base classes, member offsets and vtables. The source views are joined with the executable's RTTI.

- 9,801 classes and structs: 7,703 from the source, 2,098 known only from RTTI (1,247 game, 851 SDK or third-party).
- 4,827 of the exe's 5,162 RTTI classes are joined to a source class.
- 5,933 RTTI vftables with 73,405 slots. 68,259 slots carry a name from the symbol table; the rest are left as `FUN_<address>`.
- 5,648 classes have a size: 3,670 from `MS2_CHECK_SIZE` pins, the rest from a scan.

Known limits: a size is unknown for about 42% of classes, mostly unit-local views. Some field offsets come from declaration order, not a pin. Nested classes are listed under their outer class only. SDK classes appear only when they have RTTI.

Raw data: [atlas-classes.json.gz](https://raw.githubusercontent.com/wiki/riyukuro/MS2Recomp/data/atlas-classes.json.gz) (gzip, 2.3 MB).
