# Schema Atlas

Reference pages generated from the decompiled client source. They are regenerated as the decompilation progresses, so names and coverage improve over time. Placeholder names (`FUN_<va>`, `Unk_*`) mark things whose original names are not recovered yet; see [[How Matching Works]].

## Game data (XML tables)

**[[XML Tables Index]]**: every XML data table the client loads, one page per data file. Each page lists the element nesting and, per attribute, the C++ type it is read into, the struct field it fills, its default value, its enum type, and the reader function. Enum values are collected on [[XML Enums]].

369 tables, 6,008 attribute rows; 98.4% are fully typed. Known limits: a loader shared by several variants of a table (for example the shop tables) repeats its full schema on each variant page; some loaders get their file path at run time and are listed by source unit instead.

Machine-readable data: [atlas-xml.json](https://raw.githubusercontent.com/wiki/riyukuro/MS2Recomp/data/atlas-xml.json).

## Network packets

In progress: the opcode list of this client (send and receive) with the field layout each handler reads or writes.

## Classes and structs

In progress: the client's classes and structs with their sizes, base classes, member offsets and vtables, joined with the executable's RTTI.
