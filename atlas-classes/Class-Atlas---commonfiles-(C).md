# Shared game data (src/ms2/commonfiles) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles) · 187 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CItemOptionTable

**class** · size 0x118 (pin) · bases `TSingleton<CItemOptionTable>`, `CValidData<CItemOptionTable>` (source) · vftable `0x142d691b8` (base subobject) · source `src/ms2/commonfiles/citemoptiontable.h:29` · status partial

RTTI `CItemOptionTable` · TD `0x143a5ef90` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CItemOptionTable (TSingleton at +0, CValidData at +8), 0x118 bytes: the item option xml tables.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemOptionTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CItemOptionTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aafe98 |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `std::map<std::pair<int, int>,`<br>`MS2Ptr<ProbabilityFromRank> >` | `m_rankProbs` |  |
| +0x50 | `std::map<std::pair<int, int>,`<br>`MS2Ptr<ProbabilityFromRank> >` | `m_rankProbs2` |  |
| +0x60 | `std::multimap<unsigned, MS2Ptr<`<br>`ItemOptionConstant> >` | `m_constants` |  |
| +0x70 | `std::unordered_map<int, MS2Ptr<`<br>`ItemOptionRandom> >` | `m_randoms` |  |
| +0xb0 | `ATL::CAtlMap<CString,`<br>`Unk_OptionNameListPtr, ATL::`<br>`CStringElementTraits<CString> >` | `m_names` |  |
| +0xf8 | `std::map<Unk_SocketSpecialStat,`<br>`int>` | `m_f8` |  |
| +0x108 | `std::map<unsigned, MS2Ptr<`<br>`ItemOptionVariationData> >` | `m_variations` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemOptionTable` | `0x1405f4640` | `virtual`<br>`~CItemOptionTable()` |

### Vftable `0x142d691b8` · subobject +0x0 · 1 slots

COL `0x14323f678` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406080d0` | `CItemOptionTable::~CItemOptionTable` | yes |

### Vftable `0x142d691c8` · subobject +0x8 · 1 slots

COL `0x14323f7c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607c20` | `CItemOptionTable::~CItemOptionTable` | yes |

Vftable symbol(s): `??_7CItemOptionTable@@6B?$TSingleton@VCItemOptionTable@@@@@`, `??_7CItemOptionTable@@6B?$CValidData@VCItemOptionTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/citemoptiontable.h:15`

*Nested types:* `ProbabilityFromRank`

## CItemRePackingScrollData

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d6a378` · source `src/ms2/commonfiles/itemrepackingscrolldata.h:20` · status partial

RTTI `CItemRePackingScrollData` · TD `0x143a5ff18` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <rePackingScroll> row. RTTI CItemRePackingScrollData, 0x68 bytes, base CPtred, only the deleting destructor is

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nPet` | 1 when petType == 1 (the<br>scroll repacks pets) |
| +0x20 | `unsigned short` | `m_nMinLv` | "minLv" |
| +0x22 | `unsigned short` | `m_nMaxLv` | "maxLv" |
| +0x28 | `ATL::CAtlArray<unsigned`<br>`int>` | `m_arrSlot` | "slot" |
| +0x48 | `ATL::CAtlArray<unsigned`<br>`int>` | `m_arrRank` | "rank" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemRePackingScrollData` | `0x14061cf20` | `virtual`<br>`~CItemRePackingScrollData(`<br>`)` |

### Vftable `0x142d6a378` · subobject +0x0 · 1 slots

COL `0x143240538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061e290` | `CItemRePackingScrollData::`<br>`~CItemRePackingScrollData` | yes |

Vftable symbol(s): `??_7CItemRePackingScrollData@@6B@`

## CItemRePackingScrollTable

**class** · size 0xb0 (pin) · bases `TSingleton<CItemRePackingScrollTable>`, `CCacheData`, `CValidData<CItemRePackingScrollTable>` (source) · vftable `0x142d6a3a8` (base subobject) · source `src/ms2/commonfiles/itemrepackingscrolldata.h:41` · status partial

RTTI `CItemRePackingScrollTable` · TD `0x143a5fee8` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CItemRePackingScrollTable, 0xb0 bytes: TSingleton +0, CCacheData +8, CValidData +0x30, the lock +0x38

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemRePackingScrollTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CItemRePackingScrollTable>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aaff60 |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `ATL::CAtlMap<int,`<br>`CItemRePackingScrollDataPtr>` | `m_map` | id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemRePackingScrollTable` | `0x14061d070` | `virtual`<br>`~CItemRePackingScrollTable(`<br>`)` |

### Vftable `0x142d6a3a8` · subobject +0x0 · 1 slots

COL `0x1432405b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061e2d0` | `CItemRePackingScrollTable::`<br>`~CItemRePackingScrollTable` | yes |

### Vftable `0x142d6a3b8` · subobject +0x8 · 1 slots

COL `0x143240718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061e1f0` | `CItemRePackingScrollTable::`<br>`~CItemRePackingScrollTable` | yes |

### Vftable `0x142d6a3c8` · subobject +0x30 · 1 slots

COL `0x143240740` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061e1fc` | `CItemRePackingScrollTable::`<br>`~CItemRePackingScrollTable` | yes |

Vftable symbol(s): `??_7CItemRePackingScrollTable@@6B?$TSingleton@VCItemRePackingScrollTable@@@@@`, `??_7CItemRePackingScrollTable@@6BCCacheData@@@`, `??_7CItemRePackingScrollTable@@6B?$CValidData@VCItemRePackingScrollTable@@@@@`

## CItemSocket

**class** · size 0xf0 (pin) · bases `CPtred` (source) · vftable `0x142d6ac70` · source `src/ms2/commonfiles/itemsocket.h:80` · status partial

RTTI `CItemSocket` · TD `0x143a60060` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nMaxSlot` |  |
| +0x20 | `Unk_SocketGemArray` | `m_aGems` |  |
| +0x40 | `Unk_EnchantMap` | `m_kStat` | the summed stat options of the<br>gemstones |
| +0x88 | `Unk_SocketSpecialMap` | `m_kSpecial` | the summed special-stat options |
| +0xd0 | `Unk_SocketGemArray` | `m_aD0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemSocket` | `0x140620400` | `virtual ~CItemSocket()` |

### Vftable `0x142d6ac70` · subobject +0x0 · 1 slots

COL `0x143240938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140623a10` | `CItemSocket::~CItemSocket` | yes |

Vftable symbol(s): `??_7CItemSocket@@6B@`

## CItemSocketData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d6bd30` · source `src/ms2/commonfiles/itemsocketsystemutil.h:20` · status partial

RTTI `CItemSocketData` · TD `0x143a601e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGrade` | "grade" |
| +0x1c | `unsigned` | `m_nMaxCount` | "maxCount" |
| +0x20 | `int` | `m_nOpenType` | "openType": 0 fixed count, 1 random<br>range |
| +0x24 | `ItemDropCount` | `m_range` | "fixOpenCount" (min = max) /<br>"randomOpenRange" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemSocketData` | `0x14062c830` | `virtual ~CItemSocketData(`<br>`)` |

### Vftable `0x142d6bd30` · subobject +0x0 · 1 slots

COL `0x143240d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14062e210` | `CItemSocketData::~CItemSocketData` | yes |

Vftable symbol(s): `??_7CItemSocketData@@6B@`

## CItemSocketDataContainer

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d6bd40` · source `src/ms2/commonfiles/itemsocketsystemutil.h:36` · status partial

RTTI `CItemSocketDataContainer` · TD `0x143a60210` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<MS2Ptr<CItemSocketData> >` | `m_rows` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemSocketDataContainer` | `0x14062c8b0` | `virtual`<br>`~CItemSocketDataContainer(`<br>`)` |

### Vftable `0x142d6bd40` · subobject +0x0 · 1 slots

COL `0x143240dc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14062e250` | `CItemSocketDataContainer::`<br>`~CItemSocketDataContainer` | yes |

Vftable symbol(s): `??_7CItemSocketDataContainer@@6B@`

## CItemSocketScrollData

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142d6afb8` · source `src/ms2/commonfiles/itemsocketscrolldata.h:27` · status partial

RTTI `CItemSocketScrollData` · TD `0x143a600b8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // One <scroll> row. RTTI CItemSocketScrollData, 0x70 bytes, base CPtred; vftable slot 0 the deleting destructor,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ItemSocketScrollType` | `m_eType` | "type" |
| +0x1c | `int` | `m_nUnk1c` | (1 by default; not<br>read from the xml) |
| +0x20 | `unsigned short` | `m_nMinLv` | "minLv" |
| +0x22 | `unsigned short` | `m_nMaxLv` | "maxLv" |
| +0x28 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_arrSlot` | "slot" |
| +0x48 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_arrRank` | "rank" |
| +0x68 | `bool` | `m_bTradableCountDeduction` | "tradableCountDeduction" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemSocketScrollData` | `0x140624790` | `virtual`<br>`~CItemSocketScrollData(`<br>`)` |
| 1 | own | `Read` | `0x140624810` | `virtual void Read(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d6afb8` · subobject +0x0 · 2 slots

COL `0x1432409b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140625730` | `CItemSocketScrollData::`<br>`~CItemSocketScrollData` | yes |
| 1 | `0x140624810` | `CItemSocketScrollData::Read` | yes |

Vftable symbol(s): `??_7CItemSocketScrollData@@6B@`

## CItemSocketScrollDataServer

**class** · size 0x90 (scan) · bases `CItemSocketScrollData` (source) · vftable `0x142d6afd0` · source `src/ms2/commonfiles/itemsocketscrolldata.h:50` · status partial

RTTI `CItemSocketScrollDataServer` · TD `0x143a600e8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // RTTI CItemSocketScrollDataServer: the data plus the success probability / open count.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemSocketScrollData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `unsigned int` | `m_nSuccessProb` | "successProb" (type 1<br>only) |
| +0x74 | `unsigned int` | `m_nOpenCount` | "openCount" (type 1 only) |
| +0x78 | `ItemDropPicker<int>` | `m_unk78` | (ctor 0x1402fc040, dtor<br>0x1402febe0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemSocketScrollDataServer` | `0x140624a80` | `virtual`<br>`~CItemSocketScrollDataServer(`<br>`)` |
| 1 | own | `Read` | `0x140624ac0` | `virtual void Read(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d6afd0` · subobject +0x0 · 2 slots

COL `0x143240a38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140625770` | `CItemSocketScrollDataServer::`<br>`~CItemSocketScrollDataServer` | yes |
| 1 | `0x140624ac0` | `CItemSocketScrollDataServer::Read` | yes |

Vftable symbol(s): `??_7CItemSocketScrollDataServer@@6B@`

## CItemSocketScrollTable

**class** · size 0xb0 (pin) · bases `TSingleton<CItemSocketScrollTable>`, `CCacheData`, `CValidData<CItemSocketScrollTable>` (source) · vftable `0x142d6b008` (base subobject) · source `src/ms2/commonfiles/itemsocketscrolldata.h:66` · status partial

RTTI `CItemSocketScrollTable` · TD `0x143a60088` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CItemSocketScrollTable, 0xb0 bytes: TSingleton +0, CCacheData +8, CValidData +0x30, the lock +0x38

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemSocketScrollTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CItemSocketScrollTable>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aaffe0 |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `ATL::CAtlMap<unsigned int,`<br>`CItemSocketScrollDataPtr>` | `m_map` | id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemSocketScrollTable` | `0x140624c00` | `virtual`<br>`~CItemSocketScrollTable(`<br>`)` |

### Vftable `0x142d6b008` · subobject +0x0 · 1 slots

COL `0x143240ac0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406257b0` | `CItemSocketScrollTable::`<br>`~CItemSocketScrollTable` | yes |

### Vftable `0x142d6b018` · subobject +0x8 · 1 slots

COL `0x143240c20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140625690` | `CItemSocketScrollTable::`<br>`~CItemSocketScrollTable` | yes |

### Vftable `0x142d6b028` · subobject +0x30 · 1 slots

COL `0x143240c48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14062569c` | `CItemSocketScrollTable::`<br>`~CItemSocketScrollTable` | yes |

Vftable symbol(s): `??_7CItemSocketScrollTable@@6B?$TSingleton@VCItemSocketScrollTable@@@@@`, `??_7CItemSocketScrollTable@@6BCCacheData@@@`, `??_7CItemSocketScrollTable@@6B?$CValidData@VCItemSocketScrollTable@@@@@`

## CItemSocketSystemUtil::EnableSocketUnlockFunction

**struct** · size 0x38 (pin) · bases `CPtred` (source) · namespace `CItemSocketSystemUtil` · vftable `0x142d6b900` · source `src/ms2/commonfiles/itemsocketsystemutil.h:80` · status partial

RTTI `EnableSocketUnlockFunction` · TD `0x143a601a0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` | the item data's kind<br>(FUN_14053c560 of its data<br>record) |
| +0x1c | `int` | `m_n1C` | the item id |
| +0x20 | `unsigned __int64` | `m_n20` | the item uid |
| +0x28 | `int` | `m_n28` | the enhance record's level |
| +0x2c | `int` | `m_nSocketMode` |  |
| +0x30 | `int` | `m_nUnlockMode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EnableSocketUnlockFunction` | `0x14062c160` | `virtual`<br>`~EnableSocketUnlockFunction(`<br>`) = default` |

### Vftable `0x142d6b900` · subobject +0x0 · 1 slots

COL `0x143240cc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14062c240` | `EnableSocketUnlockFunction::`<br>`CItemSocketSystemUtil::`<br>`~CItemSocketSystemUtil` | - |

Vftable symbol(s): `??_7EnableSocketUnlockFunction@CItemSocketSystemUtil@@6B@`

## CItemSocketTable

**class** · size 0xa8 (pin) · bases `TSingleton<CItemSocketTable>`, `CCacheData` (source) · vftable `0x142d6bd60` (base subobject) · source `src/ms2/commonfiles/itemsocketsystemutil.h:50` · status partial

RTTI `CItemSocketTable` · TD `0x143a60240` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, rtti-vftables

> // RTTI CItemSocketTable, 0xa8 bytes: TSingleton at +0, the CCacheData at +8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CItemSocketTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CLockCriticalSection` | `m_lock` |  |
| +0x60 | `ContainerMap` | `m_items` | item id -> its rows |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemSocketTable` | `0x14062cb50` | `virtual`<br>`~CItemSocketTable()` |

### Vftable `0x142d6bd60` · subobject +0x0 · 1 slots

COL `0x143240e40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14062e290` | `CItemSocketTable::~CItemSocketTable` | yes |

### Vftable `0x142d6bd70` · subobject +0x8 · 1 slots

COL `0x143240f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14062e180` | `CItemSocketTable::~CItemSocketTable` | yes |

Vftable symbol(s): `??_7CItemSocketTable@@6B?$TSingleton@VCItemSocketTable@@@@@`, `??_7CItemSocketTable@@6BCCacheData@@@`

## CItemStatus

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d6c2e8` · source `src/ms2/commonfiles/item.h:26` · status full

RTTI `CItemStatus` · TD `0x143a602a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CItemOption>` | `m_spOption` |  |
| +0x28 | `Unk_EnchantPtr<CItemEnchantInfo>` | `m_spEnchant` |  |
| +0x38 | `MS2Ptr<UnlimitedEnchantInfo>` | `m_spUnlimited` |  |

### Vftable `0x142d6c2e8` · subobject +0x0 · 1 slots

COL `0x143240f70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140633450` | `CItemStatus::~CItemStatus` | - |

Vftable symbol(s): `??_7CItemStatus@@6B@`

## CItemTabNameTable

**class** · size 0x198 (pin) · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:1252` · status full

flags: unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `std::vector<std::string>` | `m_arrNames[15]` |  |
| +0x168 | `CLockCriticalSection` | `m_lock` |  |

## CItemTransfer::CItemBinding

**class** · size 0x28 (pin) · bases `CPtred` (source) · namespace `CItemTransfer` · vftable `0x142d57808` · source `src/ms2/commonfiles/item.h:106` · status full

RTTI `CItemTransfer` · TD `0x143a5cd10` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CItemTransfer::CItemBinding, 0x28 bytes (RTTI CItemTransfer::CItemBinding).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `CStringW` | `m_str20` |  |

### Vftable `0x142d57808` · subobject +0x0 · 1 slots

COL `0x14323acc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14052cf40` | `CItemBinding::CItemTransfer::`<br>`~CItemTransfer` | - |

Vftable symbol(s): `??_7CItemBinding@CItemTransfer@@6B@`

## CItemUgc

**class** · size 0xd8 (pin) · bases `CPtred` (source) · vftable `0x142d6c2f8` · source `src/ms2/commonfiles/item.h:57` · status partial

RTTI `CItemUgc` · TD `0x143a602c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcItemLook` | `m_look` |  |
| +0x80 | `CBlueprintItemData` | `m_blueprint` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemUgc` | `0x140631de0` | `virtual ~CItemUgc()` |

### Vftable `0x142d6c2f8` · subobject +0x0 · 1 slots

COL `0x143240ff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140633490` | `CItemUgc::~CItemUgc` | yes |

Vftable symbol(s): `??_7CItemUgc@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_4.cpp:339`, `src/ms2/commonfiles/meratmarketbasketinfo.cpp:139`

## CJobConditionTable

**class** · size 0x88 (pin) · bases `TSingleton<CJobConditionTable>`, `CValidData<CJobConditionTable>` (source) · vftable `0x142d6ca30` (base subobject) · source `src/ms2/commonfiles/jobconditiontable.h:79` · status partial

RTTI `CJobConditionTable` · TD `0x143a60310` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CJobConditionTable, 0x88 bytes: TSingleton +0, CValidData +8, the lock +0x10, the npc id -> row map

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CJobConditionTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CJobConditionTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab01a0 |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `ATL::CAtlMap<int, NpcJobDataPtr>` | `m_map` | npc id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CJobConditionTable` | `0x140635f70` | `virtual`<br>`~CJobConditionTable()` |

### Vftable `0x142d6ca30` · subobject +0x0 · 1 slots

COL `0x1432410f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140636920` | `CJobConditionTable::~CJobConditionTable` | yes |

### Vftable `0x142d6ca40` · subobject +0x8 · 1 slots

COL `0x143241240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140636890` | `CJobConditionTable::~CJobConditionTable` | yes |

Vftable symbol(s): `??_7CJobConditionTable@@6B?$TSingleton@VCJobConditionTable@@@@@`, `??_7CJobConditionTable@@6B?$CValidData@VCJobConditionTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/cjobconditiontable.h:11`

*Nested types:* `NpcJobData`

## CLearningQuestData

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d6e2c8` · source `src/ms2/commonfiles/learningquesttable.h:15` · status full

RTTI `CLearningQuestData` · TD `0x143a60528` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nCategory` | "category" |
| +0x20 | `int` | `m_nQuestKind` | filled from the required quest's<br>kind byte (reqQuest != 0) |
| +0x28 | `CStringA` | `m_strMovie` | "movie" |
| +0x30 | `unsigned short` | `m_nReqLevel` | "reqLevel" |
| +0x34 | `int` | `m_nReqQuest` | "reqQuest" (quest id) |
| +0x38 | `int` | `m_nReqField` | "reqField" |
| +0x3c | `int` | `m_nGotoField` | "gotoField" |
| +0x40 | `int` | `m_nGotoPortal` | "gotoPortal" |

### Vftable `0x142d6e2c8` · subobject +0x0 · 1 slots

COL `0x143241778` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14064d570` | `CLearningQuestData::~CLearningQuestData` | - |

Vftable symbol(s): `??_7CLearningQuestData@@6B@`

## CLearningQuestTable

**class** · size 0x38 (pin) · bases `TSingleton<CLearningQuestTable>` (source) · vftable `0x142d6e2e8` · source `src/ms2/commonfiles/learningquesttable.h:38` · status partial

RTTI `CLearningQuestTable` · TD `0x143a60558` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CLearningQuestTable, 0x38 bytes; vftable 0x142d6e0d8-ish (+ TSingleton).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CLearningQuestTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `DataMap` | `m_map` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLearningQuestTable` | `0x14064cc40` | `virtual`<br>`~CLearningQuestTable(`<br>`)` |

### Vftable `0x142d6e2e8` · subobject +0x0 · 1 slots

COL `0x1432417f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14064d5b0` | `CLearningQuestTable::~CLearningQuestTable` | yes |

Vftable symbol(s): `??_7CLearningQuestTable@@6B@`

## CLinkAchieveID

**class** · size 0x20 (pin) · bases `CHyperLinkData` (source) · vftable `0x142d64668` · source `src/ms2/commonfiles/itemlinkdata.h:40` · status partial

RTTI `CLinkAchieveID` · TD `0x143a5e830` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CHyperLinkData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLinkAchieveID` | `0x1405be1d0` | `virtual ~CLinkAchieveID(`<br>`) = default` |

### Vftable `0x142d64668` · subobject +0x0 · 1 slots

COL `0x14323e8c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405be3c0` | `CLinkAchieveID::~CLinkAchieveID` | yes |

Vftable symbol(s): `??_7CLinkAchieveID@@6B@`

## CLinkBlackMarketSN

**class** · size 0x30 (pin) · bases `CItemLinkData` (source) · vftable `0x142d646c8` · source `src/ms2/commonfiles/itemlinkdata.h:93` · status partial

RTTI `CLinkBlackMarketSN` · TD `0x143a5e928` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemLinkData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CHyperLinkData` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_nSerial` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLinkBlackMarketSN` | `0x1405be1f0` | `virtual`<br>`~CLinkBlackMarketSN()`<br>`= default` |

### Vftable `0x142d646c8` · subobject +0x0 · 1 slots

COL `0x14323ec08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405be400` | `CLinkBlackMarketSN::~CLinkBlackMarketSN` | yes |

Vftable symbol(s): `??_7CLinkBlackMarketSN@@6B@`

## CLinkCashSaleProduct

**class** · size 0x20 (pin) · bases `CHyperLinkData` (source) · vftable `0x142d64678` · source `src/ms2/commonfiles/itemlinkdata.h:48` · status partial

RTTI `CLinkCashSaleProduct` · TD `0x143a5e858` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CHyperLinkData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLinkCashSaleProduct` | `0x1405be210` | `virtual`<br>`~CLinkCashSaleProduct(`<br>`) = default` |

### Vftable `0x142d64678` · subobject +0x0 · 1 slots

COL `0x14323e948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405be440` | `CLinkCashSaleProduct::~CLinkCashSaleProduct` | yes |

Vftable symbol(s): `??_7CLinkCashSaleProduct@@6B@`

## CLinkItemGUID

**class** · size 0x30 (pin) · bases `CItemLinkData` (source) · vftable `0x142d646a8` · source `src/ms2/commonfiles/itemlinkdata.h:69` · status partial

RTTI `CLinkItemGUID` · TD `0x143a5e8d8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemLinkData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CHyperLinkData` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_nGuid` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLinkItemGUID` | `0x1405be230` | `virtual ~CLinkItemGUID()`<br>`= default` |

### Vftable `0x142d646a8` · subobject +0x0 · 1 slots

COL `0x14323eae8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405be480` | `CLinkItemGUID::~CLinkItemGUID` | yes |

Vftable symbol(s): `??_7CLinkItemGUID@@6B@`

## CLinkItemID

**class** · size 0x30 (pin) · bases `CItemLinkData` (source) · vftable `0x142d64698` · source `src/ms2/commonfiles/itemlinkdata.h:56` · status partial

RTTI `CLinkItemID` · TD `0x143a5e8b0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemLinkData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CHyperLinkData` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nItemId` |  |
| +0x2c | `int` | `m_nRarity` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLinkItemID` | `0x1405be250` | `virtual ~CLinkItemID() =`<br>`default` |

### Vftable `0x142d64698` · subobject +0x0 · 1 slots

COL `0x14323ea58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405be4c0` | `CLinkItemID::~CLinkItemID` | yes |

Vftable symbol(s): `??_7CLinkItemID@@6B@`

## CLinkMeratMarketProduct

**class** · size 0x38 (pin) · bases `CItemLinkData` (source) · vftable `0x142d646d8` · source `src/ms2/commonfiles/itemlinkdata.h:104` · status partial

RTTI `CLinkMeratMarketProduct` · TD `0x143a5e958` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemLinkData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CHyperLinkData` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strName` |  |
| +0x30 | `bool` | `m_bFlag` |  |
| +0x34 | `int` | `m_nCount` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLinkMeratMarketProduct` | `0x1405be270` | `virtual`<br>`~CLinkMeratMarketProduct(`<br>`) = default` |

### Vftable `0x142d646d8` · subobject +0x0 · 1 slots

COL `0x14323ec98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405be500` | `CLinkMeratMarketProduct::`<br>`~CLinkMeratMarketProduct` | yes |

Vftable symbol(s): `??_7CLinkMeratMarketProduct@@6B@`

## CLinkSerialID

**class** · size 0x30 (pin) · bases `CItemLinkData` (source) · vftable `0x142d646b8` · source `src/ms2/commonfiles/itemlinkdata.h:80` · status partial

RTTI `CLinkSerialID` · TD `0x143a5e900` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemLinkData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CHyperLinkData` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_nLow` |  |
| +0x2c | `int` | `m_nHigh` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLinkSerialID` | `0x1405be2a0` | `virtual ~CLinkSerialID()`<br>`= default` |

### Vftable `0x142d646b8` · subobject +0x0 · 1 slots

COL `0x14323eb78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405be540` | `CLinkSerialID::~CLinkSerialID` | yes |

Vftable symbol(s): `??_7CLinkSerialID@@6B@`

## CLocaleLanguage

**class** · size 0x28 (pin) · bases `TSingleton<CLocaleLanguage>` (source) · vftable `0x142d6e708` · source `src/ms2/commonfiles/localepath.h:38` · status partial

RTTI `CLocaleLanguage` · TD `0x143a605f8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CLocaleLanguage: singleton holding the rows..

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CLocaleLanguage>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<LocaleLanguageDataPtr>` | `m_rows` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLocaleLanguage` | `0x14064f020` | `virtual ~CLocaleLanguage(`<br>`)` |

### Vftable `0x142d6e708` · subobject +0x0 · 1 slots

COL `0x143241970` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14064f9d0` | `CLocaleLanguage::~CLocaleLanguage` | yes |

Vftable symbol(s): `??_7CLocaleLanguage@@6B@`

## CLocaleLanguageData

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d6e6e8` · source `src/ms2/commonfiles/localepath.h:13` · status partial

RTTI `CLocaleLanguageData` · TD `0x143a605c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <gameoptionlocale> row. RTTI CLocaleLanguageData, 0x80 bytes;.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strLocale` | "locale" |
| +0x20 | `ATL::CAtlArray<CString>` | `m_languages` | "language" (comma<br>separated) |
| +0x40 | `ATL::CAtlArray<CString>` | `m_regions` | "region" |
| +0x60 | `ATL::CAtlArray<CString>` | `m_voices` | "voice" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLocaleLanguageData` | `0x14064eb60` | `virtual`<br>`~CLocaleLanguageData(`<br>`)` |

### Vftable `0x142d6e6e8` · subobject +0x0 · 1 slots

COL `0x1432418f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14064fa10` | `CLocaleLanguageData::~CLocaleLanguageData` | yes |

Vftable symbol(s): `??_7CLocaleLanguageData@@6B@`

## CLogCustomGroup

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d6f4c8` · source `src/ms2/commonfiles/logstring.h:41` · status partial

RTTI `CLogCustomGroup` · TD `0x143a606b8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_name` |  |
| - | `HANDLE` | `m_file` |  |
| +0x28 | `ATL::CAtlList<CStringW>` | `m_queue` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLogCustomGroup` | - | `virtual ~CLogCustomGroup()` |

### Vftable `0x142d6f4c8` · subobject +0x0 · 1 slots

COL `0x143241b60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140658e60` | `CLogCustomGroup::~CLogCustomGroup` | yes |

Vftable symbol(s): `??_7CLogCustomGroup@@6B@`

## CLogString

**class** · size 0x188 (pin) · bases `CThread`, `TSingleton<CLogString>` (source) · vftable `0x142d6f4e8` (base subobject) · source `src/ms2/commonfiles/logstring.h:63` · status partial

RTTI `CLogString` · TD `0x143a606e0` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CLogString>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `ATL::CAtlArray<HANDLE>` | `m_Handles` |  |
| - | `CLockCriticalSection` | `m_queueLock` |  |
| +0x70 | `ATL::CAtlList<CStringW>` | `m_queue` |  |
| +0xa0 | `HANDLE` | `m_file` |  |
| - | `unsigned` | `m_day` |  |
| - | `CLockCriticalSection` | `m_callbackLock` |  |
| +0x110 | `std::vector<Callback>` | `m_callbacks` |  |
| - | `CLockCriticalSection` | `m_groupLock` |  |
| +0x158 | `ATL::CRBMap<CString,GroupPtr,ATL::`<br>`CStringElementTraitsI<CString>>` | `m_groups` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLogString` | - | `virtual ~CLogString()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned int vfunc_1(void*,`<br>`Unk_140659080&)` |

### Vftable `0x142d6f4e8` · subobject +0x0 · 2 slots

COL `0x143241be0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140658ea0` | `CLogString::~CLogString` | yes |
| 1 | `0x140652cd0` | `CLogString::vfunc_1` | yes |

### Vftable `0x142d6f500` · subobject +0x18 · 1 slots

COL `0x143241c90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140658dc8` | `CLogString::~CLogString` | yes |

Vftable symbol(s): `??_7CLogString@@6BCThread@@@`, `??_7CLogString@@6B?$TSingleton@VCLogString@@@@@`

## CLogStringCtx

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d6f4b8` · source `src/ms2/commonfiles/logstring.h:51` · status partial

RTTI `CLogStringCtx` · TD `0x143a60690` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_level` |  |
| - | `int` | `m_category` |  |
| - | `unsigned __int64` | `m_account` |  |
| - | `unsigned __int64` | `m_character` |  |
| +0x30 | `CStringW` | `m_text` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLogStringCtx` | - | `virtual ~CLogStringCtx() =`<br>`default` |

### Vftable `0x142d6f4b8` · subobject +0x0 · 1 slots

COL `0x143241ae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140658ee0` | `CLogStringCtx::~CLogStringCtx` | yes |

Vftable symbol(s): `??_7CLogStringCtx@@6B@`

## CLua

**class** · size 0x70 (pin) · vftable `0x142d747e8` · source `src/ms2/commonfiles/luautil.h:73` · status partial

RTTI `names` · TD `0x143a609c0` · 1 RTTI vftables, 5 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // luautil.h - CLua / CLua::CLuaContext / CLuaLock (RTTI names): the game's Lua host. A CLua owns one lua_State (inside a

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `class` | `CLuaContext` |  |
| +0x08 | `bool` | `m_bError` | a formula or script failed |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `ATL::CAtlArray<MS2Ptr<`<br>`CCacheData> >` | `m_scripts` | the loaded script files<br>(change tracking) |
| +0x60 | `ContextPtr` | `m_context` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLua` | `0x1406727e0` | `virtual ~CLua()` |
| 1 | own | `vfunc_1` | `0x1406731f0` | `virtual bool vfunc_1()` |
| 2 | own | `IsClient` | `0x14067bc80` | `virtual bool IsClient()` |
| 3 | own | `Validate` | `0x140673450` | `virtual void Validate()` |
| 4 | own | `GetContext` | `0x140673670` | `virtual ContextPtr GetContext(`<br>`)` |

### Vftable `0x142d747e8` · subobject +0x0 · 5 slots

COL `0x143242378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14067bb30` | `CLua::~CLua` | yes |
| 1 | `0x1406731f0` | `CLua::vfunc_1` | yes |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x140673450` | `CLua::Validate` | yes |
| 4 | `0x140673670` | `CLua::GetContext` | yes |

Vftable symbol(s): `??_7CLua@@6B@`

## CLua::CLuaContext

**class** · size 0x60 (pin) · bases `CPtred` (source) · namespace `CLua` · vftable `0x142d747d8` · source `src/ms2/commonfiles/luautil.h:167` · status partial

RTTI `CLua` · TD `0x143a609e0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One lua_State with its call bookkeeping (RTTI CLua::CLuaContext, 0x60 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nTop` |  |
| +0x1c | `int` | `m_nNumParam` |  |
| +0x20 | `lua_State*` | `m_pState` |  |
| +0x28 | `CLuaLock` | `m_lock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLuaContext` | `0x140672910` | `virtual ~CLuaContext()` |

### Vftable `0x142d747d8` · subobject +0x0 · 1 slots

COL `0x1432423f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14067bbb0` | `CLuaContext::CLua::~CLua` | - |

Vftable symbol(s): `??_7CLuaContext@CLua@@6B@`

*Nested types:* `CLuaLock`

## Club::PacketInvite

**class** · size 0x38 (pin) · bases `CPtred` (source) · namespace `Club` · vftable `0x142cf3918` · source `src/ms2/commonfiles/clubcommon.h:203` · status partial

RTTI `PacketInvite` · TD `0x143a54f68` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_inviteId` | (the key of the manager's invite map) |
| +0x20 | `CStringW` | `m_20` |  |
| +0x28 | `CStringW` | `m_28` |  |
| +0x30 | `CStringW` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PacketInvite` | - | `virtual ~PacketInvite()` |

### Vftable `0x142cf3918` · subobject +0x0 · 1 slots

COL `0x143228458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140212920` | `PacketInvite::Club::~Club` | - |

Vftable symbol(s): `??_7PacketInvite@Club@@6B@`

## Club::SaveMember

**class** · size 0x48 (pin) · bases `CPtred` (source) · namespace `Club` · vftable `0x142cf3948` · source `src/ms2/commonfiles/clubcommon.h:219` · status partial

RTTI `SaveMember` · TD `0x143a54fe0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_id` |  |
| +0x20 | `unsigned char` | `m_gender` |  |
| +0x24 | `int` | `m_jobCode` |  |
| +0x28 | `int` | `m_job` |  |
| +0x2c | `int` | `m_level` |  |
| +0x30 | `int` | `m_mapId` |  |
| +0x38 | `CStringW` | `m_picture` |  |
| +0x40 | `__int64` | `m_d8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SaveMember` | - | `virtual ~SaveMember()` |

### Vftable `0x142cf3948` · subobject +0x0 · 1 slots

COL `0x1432285d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140212960` | `SaveMember::Club::~Club` | - |

Vftable symbol(s): `??_7SaveMember@Club@@6B@`

## CMaid

**class** · size 0xf8 (pin) · bases `CPtred` (source) · vftable `0x142d74b70` · source `src/ms2/commonfiles/maid.h:45` · status partial

RTTI `CMaid` · TD `0x143a60a98` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CMaid, 0xf8 bytes (deleting dtor 0x14067e8d0). One maid of the user / field maid managers.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `unsigned __int64` | `m_nId` | the map key of the maid<br>managers |
| +0x28 | `__int64` | `m_n28` |  |
| +0x30 | `int` | `m_nItemId` | the maid's item |
| +0x34 | `int` | `m_nMaidId` | the row key of the maid<br>tables (from the item data) |
| +0x38 | `__int64` | `m_t38` |  |
| +0x40 | `__int64` | `m_t40` |  |
| +0x48 | `int` | `m_nMode` |  |
| +0x4c | `int` | `m_n4c` | (sent as a byte) |
| +0x50 | `int` | `m_nMood` |  |
| +0x54 | `int` | `m_nOrder` | the affinity level |
| +0x58 | `__int64` | `m_t58` |  |
| +0x60 | `int` | `m_nExp` | the affinity experience |
| +0x68 | `ATL::CAtlArray<int>` | `m_list` |  |
| +0x88 | `__int64` | `m_nExpireTime` | the contract end |
| +0x90 | `MaidProfile` | `m_profile` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMaid` | `0x14067d2a0` | `virtual ~CMaid()` |

### Vftable `0x142d74b70` · subobject +0x0 · 1 slots

COL `0x143242648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14067e8d0` | `CMaid::~CMaid` | yes |

Vftable symbol(s): `??_7CMaid@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uitalkcinematic.cpp:849`

## CMaidDescTable

**class** · size 0x40 (pin) · bases `TSingleton<CMaidDescTable>`, `CValidData<CMaidDescTable>` (source) · vftable `0x142d752e0` (base subobject) · source `src/ms2/commonfiles/maid.h:183` · status partial

RTTI `CMaidDescTable` · TD `0x143a60ae8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CMaidDescTable, 0x40 bytes: maid id -> MaidDesc.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMaidDescTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CMaidDescTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CRBMap<int, TPtrValue<MaidDesc> >` | `m_descs` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMaidDescTable` | `0x14067f2c0` | `virtual ~CMaidDescTable(`<br>`)` |

### Vftable `0x142d752e0` · subobject +0x0 · 1 slots

COL `0x143242a58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406813f0` | `CMaidDescTable::~CMaidDescTable` | yes |

### Vftable `0x142d752f0` · subobject +0x8 · 1 slots

COL `0x143242ba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681100` | `CMaidDescTable::~CMaidDescTable` | yes |

Vftable symbol(s): `??_7CMaidDescTable@@6B?$TSingleton@VCMaidDescTable@@@@@`, `??_7CMaidDescTable@@6B?$CValidData@VCMaidDescTable@@@@@`

## CMaidExpTable

**class** · size 0x40 (pin) · bases `TSingleton<CMaidExpTable>`, `CValidData<CMaidExpTable>` (source) · vftable `0x142d75260` (base subobject) · source `src/ms2/commonfiles/maid.h:147` · status partial

RTTI `CMaidExpTable` · TD `0x143a60b38` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CMaidExpTable, 0x40 bytes: affinity level -> experience.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMaidExpTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CMaidExpTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CRBMap<int, int>` | `m_exps` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMaidExpTable` | `0x14067ea50` | `virtual ~CMaidExpTable()` |

### Vftable `0x142d75260` · subobject +0x0 · 1 slots

COL `0x1432426c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681430` | `CMaidExpTable::~CMaidExpTable` | yes |

### Vftable `0x142d75270` · subobject +0x8 · 1 slots

COL `0x143242818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14068110c` | `CMaidExpTable::~CMaidExpTable` | yes |

Vftable symbol(s): `??_7CMaidExpTable@@6B?$TSingleton@VCMaidExpTable@@@@@`, `??_7CMaidExpTable@@6B?$CValidData@VCMaidExpTable@@@@@`

## CMaidGradeJockpotTable

**class** · size 0x70 (pin) · bases `TSingleton<CMaidGradeJockpotTable>`, `CValidData<CMaidGradeJockpotTable>` (source) · vftable `0x142d75dc8` (base subobject) · source `src/ms2/commonfiles/maidgradejockpottable.h:63` · status partial

RTTI `CMaidGradeJockpotTable` · TD `0x143a60e28` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CMaidGradeJockpotTable, 0x70 bytes: TSingleton at +0, CValidData at +8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMaidGradeJockpotTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CMaidGradeJockpotTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CRBMap<int,`<br>`double>` | `m_jackpotRates` | grade -> jackpot rate |
| +0x40 | `ATL::CRBMap<int,`<br>`TPtrValue<ATL::`<br>`CAtlArray<double> > >` | `m_feelRates` | grade -> (normal, good,<br>very good) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMaidGradeJockpotTable` | `0x140684730` | `virtual`<br>`~CMaidGradeJockpotTable(`<br>`)` |

### Vftable `0x142d75dc8` · subobject +0x0 · 1 slots

COL `0x143242f68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689f60` | `CMaidGradeJockpotTable::`<br>`~CMaidGradeJockpotTable` | yes |

### Vftable `0x142d75dd8` · subobject +0x8 · 1 slots

COL `0x1432430b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689c30` | `CMaidGradeJockpotTable::`<br>`~CMaidGradeJockpotTable` | yes |

Vftable symbol(s): `??_7CMaidGradeJockpotTable@@6B?$TSingleton@VCMaidGradeJockpotTable@@@@@`, `??_7CMaidGradeJockpotTable@@6B?$CValidData@VCMaidGradeJockpotTable@@@@@`

## CMaidInfoTable

**class** · size 0x40 (pin) · bases `TSingleton<CMaidInfoTable>`, `CValidData<CMaidInfoTable>` (source) · vftable `0x142d752a0` (base subobject) · source `src/ms2/commonfiles/maid.h:166` · status partial

RTTI `CMaidInfoTable` · TD `0x143a60b10` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CMaidInfoTable, 0x40 bytes: maid id -> MaidInfo.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMaidInfoTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CMaidInfoTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CRBMap<int, TPtrValue<MaidInfo> >` | `m_infos` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMaidInfoTable` | `0x14067ee30` | `virtual ~CMaidInfoTable(`<br>`)` |

### Vftable `0x142d752a0` · subobject +0x0 · 1 slots

COL `0x143242890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681470` | `CMaidInfoTable::~CMaidInfoTable` | yes |

### Vftable `0x142d752b0` · subobject +0x8 · 1 slots

COL `0x1432429e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681118` | `CMaidInfoTable::~CMaidInfoTable` | yes |

Vftable symbol(s): `??_7CMaidInfoTable@@6B?$TSingleton@VCMaidInfoTable@@@@@`, `??_7CMaidInfoTable@@6B?$CValidData@VCMaidInfoTable@@@@@`

## CMaidManufactureMsgTable

**class** · size 0x40 (pin) · bases `TSingleton<CMaidManufactureMsgTable>`, `CValidData<CMaidManufactureMsgTable>` (source) · vftable `0x142d75320` (base subobject) · source `src/ms2/commonfiles/maid.h:200` · status partial

RTTI `CMaidManufactureMsgTable` · TD `0x143a60ab8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CMaidManufactureMsgTable, 0x40 bytes: maid id -> MaidManufactureMsg.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMaidManufactureMsgTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CMaidManufactureMsgTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CRBMap<int, TPtrValue<MaidManufactureMsg>`<br>`>` | `m_msgs` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMaidManufactureMsgTable` | `0x14067f8c0` | `virtual`<br>`~CMaidManufactureMsgTable(`<br>`)` |

### Vftable `0x142d75320` · subobject +0x0 · 1 slots

COL `0x143242c20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406814b0` | `CMaidManufactureMsgTable::`<br>`~CMaidManufactureMsgTable` | yes |

### Vftable `0x142d75330` · subobject +0x8 · 1 slots

COL `0x143242d70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681124` | `CMaidManufactureMsgTable::`<br>`~CMaidManufactureMsgTable` | yes |

Vftable symbol(s): `??_7CMaidManufactureMsgTable@@6B?$TSingleton@VCMaidManufactureMsgTable@@@@@`, `??_7CMaidManufactureMsgTable@@6B?$CValidData@VCMaidManufactureMsgTable@@@@@`

## CMaidRecipe

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d75de8` · source `src/ms2/commonfiles/maidgradejockpottable.h:41` · status partial

RTTI `CMaidRecipe` · TD `0x143a60ed8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `id` | "Id" |
| +0x1c | `int` | `workbenchType` | "WorkbenchType" |
| +0x20 | `unsigned` | `leadTimes[3]` | "LeadTimeNormal" /<br>"Good" / "VeryGood" |
| +0x2c | `int` | `maidExp` | "MaidExp" |
| +0x30 | `int` | `maidMood` | "MaidMood" |
| +0x38 | `std::vector<`<br>`TPtrValue<`<br>`MaidIngredient> >` | `ingredients` |  |
| +0x50 | `unsigned` | `productItemId` | "ProductItemID" |
| +0x54 | `int` | `productCount` | "ProductCount" |
| +0x58 | `int` | `productRank` | "ProductRank" (1..6) |
| +0x5c | `unsigned` | `productSocketDataId` | "ProductsocketDataID" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMaidRecipe` | `0x140684d80` | `virtual ~CMaidRecipe()` |

### Vftable `0x142d75de8` · subobject +0x0 · 1 slots

COL `0x143243130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689fa0` | `CMaidRecipe::~CMaidRecipe` | yes |

Vftable symbol(s): `??_7CMaidRecipe@@6B@`

## CMaidRecipeGroupTable

**class** · size 0x40 (pin) · bases `TSingleton<CMaidRecipeGroupTable>`, `CValidData<CMaidRecipeGroupTable>` (source) · vftable `0x142d75e58` (base subobject) · source `src/ms2/commonfiles/maidgradejockpottable.h:101` · status partial

RTTI `CMaidRecipeGroupTable` · TD `0x143a60dd0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CMaidRecipeGroupTable, 0x40 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMaidRecipeGroupTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CMaidRecipeGroupTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CRBMap<int,`<br>`RecipeList>` | `m_groups` | group id -> recipes sorted<br>by level |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMaidRecipeGroupTable` | `0x140685700` | `virtual`<br>`~CMaidRecipeGroupTable(`<br>`)` |

### Vftable `0x142d75e58` · subobject +0x0 · 1 slots

COL `0x143243378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689fe0` | `CMaidRecipeGroupTable::`<br>`~CMaidRecipeGroupTable` | yes |

### Vftable `0x142d75e68` · subobject +0x8 · 1 slots

COL `0x1432434c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689c3c` | `CMaidRecipeGroupTable::`<br>`~CMaidRecipeGroupTable` | yes |

Vftable symbol(s): `??_7CMaidRecipeGroupTable@@6B?$TSingleton@VCMaidRecipeGroupTable@@@@@`, `??_7CMaidRecipeGroupTable@@6B?$CValidData@VCMaidRecipeGroupTable@@@@@`

## CMaidRecipeTable

**class** · size 0x40 (pin) · bases `TSingleton<CMaidRecipeTable>`, `CValidData<CMaidRecipeTable>` (source) · vftable `0x142d75e18` (base subobject) · source `src/ms2/commonfiles/maidgradejockpottable.h:83` · status partial

RTTI `CMaidRecipeTable` · TD `0x143a60e00` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CMaidRecipeTable, 0x40 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMaidRecipeTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CMaidRecipeTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CRBMap<int, MS2Ptr<`<br>`CMaidRecipe> >` | `m_recipes` | recipe id -> recipe |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMaidRecipeTable` | `0x140684e40` | `virtual`<br>`~CMaidRecipeTable()` |

### Vftable `0x142d75e18` · subobject +0x0 · 1 slots

COL `0x1432431b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14068a020` | `CMaidRecipeTable::~CMaidRecipeTable` | yes |

### Vftable `0x142d75e28` · subobject +0x8 · 1 slots

COL `0x143243300` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689c48` | `CMaidRecipeTable::~CMaidRecipeTable` | yes |

Vftable symbol(s): `??_7CMaidRecipeTable@@6B?$TSingleton@VCMaidRecipeTable@@@@@`, `??_7CMaidRecipeTable@@6B?$CValidData@VCMaidRecipeTable@@@@@`

## CManufacture

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d76398` · source `src/ms2/commonfiles/manufacture.h:8` · status partial

RTTI `CManufacture` · TD `0x143a611d8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CManufacture (RTTI .?AVCManufacture@@, 0x40 bytes): a manufacture (crafting) record, a CPtred-derived value object with a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_18` |  |
| +0x20 | `__int64` | `m_20` |  |
| +0x28 | `int` | `m_28` |  |
| - | `int` | `m_pad_2c` |  |
| +0x30 | `__int64` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CManufacture` | `0x140693f70` | `virtual ~CManufacture()` |

### Vftable `0x142d76398` · subobject +0x0 · 1 slots

COL `0x143243940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406941b0` | `CManufacture::~CManufacture` | yes |

Vftable symbol(s): `??_7CManufacture@@6B@`

## CMarketBuyLimitHistory

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d15a78` · source `src/ms2/commonfiles/cmarketbuylimithistory.h:33` · status full

RTTI `CMarketBuyLimitHistory` · TD `0x143a554d0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // cmarketbuylimithistory.h - CMarketBuyLimitHistory (RTTI; vftable 0x142d15a78, dtor 0x14027e640, ??_G 0x14027fc30 are

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` | account id |
| +0x20 | `__int64` | `m_n20` | character id (compared only<br>for type 2) |
| +0x28 | `int` | `m_nType` | (one byte on the wire) |
| +0x2c | `int` | `m_n2c` | product id |
| +0x30 | `int` | `m_n30` | count |
| - | `int` | `m_pad_34` |  |
| +0x38 | `ATL::CAtlArray<__int64>` | `m_itemUids` |  |

### Vftable `0x142d15a78` · subobject +0x0 · 1 slots

COL `0x1432292c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fc30` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CMarketBuyLimitHistory@@6B@`

## CMasteryInteriorTable

**class** · size 0xe0 (pin) · bases `TSingleton<CMasteryInteriorTable>` (source) · vftable `0x142d70818` · source `src/ms2/commonfiles/masteryinteriortable.h:55` · status partial

RTTI `name` · TD `0x143a607b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // masteryinteriortable.h - CMasteryInteriorTable (RTTI name, 0xe0 bytes) and its row types: the ugc housing tables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMasteryInteriorTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nMaxGrade` |  |
| +0x10 | `ATL::CRBMap<int, MS2Ptr<`<br>`MasteryInteriorInfo> >` | `m_mapMastery` | by grade |
| +0x40 | `int` | `m_nMaxHeight` |  |
| +0x48 | `ATL::CRBMap<int, MS2Ptr<`<br>`ExtendHeightInfo> >` | `m_mapHeight` | by height |
| +0x78 | `int` | `m_nMaxArea` |  |
| +0x80 | `ATL::CRBMap<int, MS2Ptr<`<br>`ExtendAreaInfo> >` | `m_mapArea` | by area |
| +0xb0 | `ATL::CRBMap<__int64, MS2Ptr<`<br>`InteriorPointReward> >` | `m_mapReward` | by housing point |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMasteryInteriorTable` | `0x140661d00` | `virtual`<br>`~CMasteryInteriorTable(`<br>`)` |

### Vftable `0x142d70818` · subobject +0x0 · 1 slots

COL `0x143241eb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140664e10` | `CMasteryInteriorTable::`<br>`~CMasteryInteriorTable` | yes |

Vftable symbol(s): `??_7CMasteryInteriorTable@@6B@`

## CMasteryReceipe

**class** · size 0xc0 (pin) · bases `CPtred` (source) · vftable `0x142d71718` · source `src/ms2/commonfiles/masterytable.h:21` · status full

RTTI `CMasteryReceipe` · TD `0x143a60850` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nType` | "masteryType" |
| +0x20 | `unsigned short` | `m_nLevel` | "requireLevel" |
| +0x24 | `unsigned` | `m_nRequireMastery` | "requireMastery" |
| +0x28 | `__int64` | `m_nRequireMeso` | "requireMeso" |
| +0x30 | `ATL::CAtlArray<`<br>`unsigned>` | `m_requireQuest` | "requireQuest" |
| +0x50 | `CIngredientContainer` | `m_ingredients` | "requireItem1..5" |
| +0x80 | `unsigned` | `m_nRewardMastery` | "rewardMastery" |
| +0x84 | `unsigned` | `m_nGatheringTime` | "gatheringTime" |
| +0x88 | `unsigned` | `m_nHighPropLimit` | "highPropLimitCount" |
| +0x8c | `unsigned` | `m_nNormalPropLimit` | "normalPropLimitCount" |
| +0x90 | `CStringW` | `m_strHabitat` | names of the<br>"habitatMapId" maps |
| +0x98 | `ATL::CAtlArray<`<br>`ItemEntity>` | `m_rewards` | "rewardItem1..5" |
| +0xb8 | `int` | `m_nExceptRewardExp` | "exceptRewardExp" |

### Vftable `0x142d71718` · subobject +0x0 · 1 slots

COL `0x143241fb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14066daa0` | `CMasteryReceipe::~CMasteryReceipe` | - |

Vftable symbol(s): `??_7CMasteryReceipe@@6B@`

## CMasteryTable

**class** · size 0x328 (pin) · bases `TSingleton<CMasteryTable>`, `CValidData<CMasteryTable>` (source) · vftable `0x142d71768` (base subobject) · source `src/ms2/commonfiles/masterytable.h:51` · status partial

RTTI `CMasteryTable` · TD `0x143a60828` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CMasteryTable, 0x328 bytes: TSingleton at +0, CValidData at +8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMasteryTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CMasteryTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ATL::CAtlMap<int,`<br>`DifferentialPtr>` | `m_differentials` | grade difference -><br>factor |
| +0x58 | `ATL::CAtlMap<int,`<br>`ReceipePtr>` | `m_receipes` | recipe id -> recipe |
| +0xa0 | `ATL::CRBMap<int,`<br>`MasteryPtr>` | `m_mastery[12]` | per mastery type:<br>grade -> row |
| +0x2e0 | `ATL::CAtlMap<int,`<br>`IngredientListPtr>` | `m_ingredientReceipes` | ingredient item -><br>(recipe, amount) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMasteryTable` | `0x140669b70` | `virtual ~CMasteryTable()` |

### Vftable `0x142d71768` · subobject +0x0 · 1 slots

COL `0x143242030` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14066dae0` | `CMasteryTable::~CMasteryTable` | yes |

### Vftable `0x142d71778` · subobject +0x8 · 1 slots

COL `0x143242180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14066d9b0` | `CMasteryTable::~CMasteryTable` | yes |

Vftable symbol(s): `??_7CMasteryTable@@6B?$TSingleton@VCMasteryTable@@@@@`, `??_7CMasteryTable@@6B?$CValidData@VCMasteryTable@@@@@`

*Nested types:* `DifferentialFactor`, `Mastery`

## CMD5Checksum

**class** · size 0x60 (scan) · vftable `0x142d76ba0` · source `src/ms2/commonfiles/md5checksum.h:15` · status partial

RTTI `CMD5Checksum` · TD `0x143a61298` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // vftable 0x142d76ba0 (1 slot: scalar deleting dtor), size 0x60 (RTTI + ??_G).

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `BYTE` | `m_lpszBuffer[64]` | input buffer |
| +0x48 | `ULONG` | `m_nCount[2]` | number of bits, modulo 2^64 (lsb first) |
| +0x50 | `ULONG` | `m_lMD5[4]` | MD5 checksum |

### Vftable `0x142d76ba0` · subobject +0x0 · 1 slots

COL `0x143243ac0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406992f0` | `CMD5Checksum::~CMD5Checksum` | - |

Vftable symbol(s): `??_7CMD5Checksum@@6B@`

## CMentor

**class** · size 0x60 (pin) · bases `CPtred`, `CInOutStreamInterface` (source) · vftable `0x142d76e50` (base subobject) · source `src/ms2/commonfiles/mentor.h:36` · status full

RTTI `CMentor` · TD `0x143a612f0` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CInOutStreamInterface` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `CStringW` | `name` |  |
| - | `unsigned short` | `level` |  |
| +0x48 | `CStringW` | `guild` |  |
| - | `bool` | `online` |  |

### Vftable `0x142d76e50` · subobject +0x0 · 1 slots

COL `0x143243bb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14069b3a0` | `CMentor::~CMentor` | - |

### Vftable `0x142d76e60` · subobject +0x18 · 2 slots

COL `0x143243c60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14069b5d0` | `CMentor::vfunc_0` | - |
| 1 | `0x14069b570` | `CMentor::vfunc_1` | - |

Vftable symbol(s): `??_7CMentor@@6BCPtred@@@`, `??_7CMentor@@6BCInOutStreamInterface@@@`

## CMentorPairModePacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:49` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `ATL::CAtlArray<CPairMode>` | `entries` |  |

*Nested types:* `CPairMode`

## CMeratMarketBasketInfo

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d781f8` · source `src/ms2/commonfiles/meratmarketbasketinfo.h:32` · status partial

RTTI `CMeratMarketBasketInfo` · TD `0x143a614c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` |  |
| +0x20 | `Unk_MeratProductKey` | `m_key` |  |
| +0x30 | `__int64` | `m_n30` |  |
| +0x38 | `int` | `m_n38` | (byte) |
| +0x3c | `int` | `m_n3c` |  |
| +0x40 | `int` | `m_n40` |  |
| +0x44 | `int` | `m_n44` | (byte) |
| +0x48 | `int` | `m_n48` |  |
| +0x50 | `__int64` | `m_n50` |  |
| +0x58 | `__int64` | `m_n58` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMeratMarketBasketInfo` | `0x14069c510` | `virtual`<br>`~CMeratMarketBasketInfo(`<br>`)` |

### Vftable `0x142d781f8` · subobject +0x0 · 1 slots

COL `0x1432440d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a92d0` | `CMeratMarketBasketInfo::`<br>`~CMeratMarketBasketInfo` | yes |

Vftable symbol(s): `??_7CMeratMarketBasketInfo@@6B@`

## CMeratMarketPacket::BuyPacket

**struct** · size 0x90 (pin) · bases `CPtred` (source) · namespace `CMeratMarketPacket` · vftable `0x142d78308` · source `src/ms2/commonfiles/meratmarketbasketinfo.h:299` · status full

RTTI `BuyPacket` · TD `0x143a61598` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` | (byte) |
| +0x20 | `Unk_MeratProductKey` | `m_key` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x34 | `int` | `m_n34` |  |
| +0x38 | `__int64` | `m_n38` |  |
| +0x40 | `int` | `m_n40` |  |
| +0x44 | `int` | `m_n44` |  |
| +0x48 | `int` | `m_n48` |  |
| +0x4c | `int` | `m_n4c` | (byte) |
| +0x50 | `CStringW` | `m_str50` |  |
| +0x58 | `CStringW` | `m_str58` |  |
| +0x60 | `__int64` | `m_n60` |  |
| +0x68 | `bool` | `m_b68` |  |
| +0x6c | `int` | `m_n6c` | (byte, 0x11) |
| +0x70 | `int` | `m_n70` |  |
| +0x74 | `int` | `m_n74` |  |
| +0x78 | `int` | `m_n78` |  |
| +0x80 | `__int64` | `m_n80` |  |
| +0x88 | `int` | `m_n88` |  |

### Vftable `0x142d78308` · subobject +0x0 · 1 slots

COL `0x143244330` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9250` | `BuyPacket::CMeratMarketPacket::`<br>`~CMeratMarketPacket` | - |

Vftable symbol(s): `??_7BuyPacket@CMeratMarketPacket@@6B@`

## CMeratMarketPacket::ErrorPacket

**struct** · size 0x40 (pin) · bases `CPtred` (source) · namespace `CMeratMarketPacket` · vftable `0x142d78318` · source `src/ms2/commonfiles/meratmarketbasketinfo.h:331` · status full

RTTI `ErrorPacket` · TD `0x143a615d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` | (byte) |
| +0x1c | `int` | `m_nError` |  |
| +0x20 | `Unk_MeratProductKey` | `m_key` |  |
| +0x30 | `int` | `m_n30` | (byte) |
| +0x38 | `__int64` | `m_nValue` |  |

### Vftable `0x142d78318` · subobject +0x0 · 1 slots

COL `0x1432443b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9590` | `ErrorPacket::CMeratMarketPacket::`<br>`~CMeratMarketPacket` | - |

Vftable symbol(s): `??_7ErrorPacket@CMeratMarketPacket@@6B@`

## CMeratMarketPremium

**class** · size 0x130 (pin) · bases `TSingleton<CMeratMarketPremium>`, `CCacheData` (source) · vftable `0x142d782c8` (base subobject) · source `src/ms2/commonfiles/meratmarketbasketinfo.h:229` · status partial

RTTI `CMeratMarketPremium` · TD `0x143a61528` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMeratMarketPremium>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `CLockCriticalSection` | `s_lock` |  |
| +0x30 | `int` | `m_nShopType` | the CShopCategoryTable<br>shop (100000) |
| +0x38 | `CAtlArray<MS2Ptr<`<br>`CMeratMarketPremiumProduct>`<br>`>` | `m_products` | in file order |
| +0x58 | `CAtlMap<int, MS2Ptr<`<br>`CMeratMarketPremiumProduct>`<br>`>` | `m_productMap` | by product id |
| +0xa0 | `CAtlMap<CStringA, int,`<br>`CStringElementTraits<`<br>`CStringA> >` | `m_categoryMap` | item category -> tab id |
| +0xe8 | `CAtlMap<unsigned,`<br>`MS2Ptr<`<br>`CUgcPremiumProduct> >` | `m_ugcMap` | by UGC item id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMeratMarketPremium` | - | `virtual`<br>`~CMeratMarketPremium()` |

### Vftable `0x142d782c8` · subobject +0x0 · 1 slots

COL `0x143244200` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9310` | `CMeratMarketPremium::~CMeratMarketPremium` | yes |

### Vftable `0x142d782d8` · subobject +0x8 · 1 slots

COL `0x1432442e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9180` | `CMeratMarketPremium::~CMeratMarketPremium` | yes |

Vftable symbol(s): `??_7CMeratMarketPremium@@6B?$TSingleton@VCMeratMarketPremium@@@@@`, `??_7CMeratMarketPremium@@6BCCacheData@@@`

## CMeratMarketPremiumProduct

**class** · size 0x238 (pin) · bases `CDBPremiumProduct` (source) · vftable `0x142d78258` · source `src/ms2/commonfiles/meratmarketbasketinfo.h:154` · status partial

RTTI `CMeratMarketPremiumProduct` · TD `0x143a61468` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDBPremiumProduct` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1c8 | `int` | `m_nBuyCount` |  |
| +0x1cc | `int` | `m_nSoldCount` |  |
| +0x1d0 | `int` | `m_nHomeSoldCount` |  |
| +0x1d8 | `CRBMap<int, MS2Ptr<CDBPremiumProduct>`<br>`>` | `m_mapSub` |  |
| +0x208 | `CRBMap<int, MS2Ptr<CDBPremiumProduct>`<br>`>` | `m_mapLimit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMeratMarketPremiumProduct` | `0x1406a0510` | `virtual`<br>`~CMeratMarketPremiumProduct(`<br>`)` |

### Vftable `0x142d78258` · subobject +0x0 · 9 slots

COL `0x143243ff8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9350` | `CMeratMarketPremiumProduct::`<br>`~CMeratMarketPremiumProduct` | yes |
| 1 | `0x1406a0570` | `CMeratMarketPremiumProduct::Reset` | - |
| 2 | `0x14069ce50` | `CDBPremiumProduct::CopyFrom` | yes |
| 3 | `0x1406a1020` | `CMeratMarketPremiumProduct::Write` | - |
| 4 | `0x1406a10e0` | `CMeratMarketPremiumProduct::Read` | - |
| 5 | `0x1406a11e0` | `CMeratMarketPremiumProduct::WriteBrief` | - |
| 6 | `0x1406a1240` | `CMeratMarketPremiumProduct::ReadBrief` | - |
| 7 | `0x14069f980` | `CDBPremiumProduct::GetSalePrice` | yes |
| 8 | `0x14069fe10` | `CDBPremiumProduct::GetPoint` | yes |

Vftable symbol(s): `??_7CMeratMarketPremiumProduct@@6B@`

## CMeratMarketProduct

**class** · size 0x4b0 (pin) · bases `CPtred` (source) · vftable `0x142d782f8` · source `src/ms2/commonfiles/meratmarketbasketinfo.h:264` · status partial

RTTI `CMeratMarketProduct` · TD `0x143a61408` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_MeratProductKey` | `m_key` |  |
| +0x28 | `int` | `m_nKind` | 0 premium, 1 UGC |
| +0x30 | `CMeratMarketPremiumProduct` | `m_premium` |  |
| +0x268 | `CUgcMarketProduct` | `m_ugc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMeratMarketProduct` | `0x1406a42b0` | `virtual`<br>`~CMeratMarketProduct(`<br>`)` |

### Vftable `0x142d782f8` · subobject +0x0 · 1 slots

COL `0x143243ef8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9390` | `CMeratMarketProduct::~CMeratMarketProduct` | yes |

Vftable symbol(s): `??_7CMeratMarketProduct@@6B@`

## CMeratMarketRandomSaleData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d78328` · source `src/ms2/commonfiles/meratmarketbasketinfo.h:347` · status full

RTTI `CMeratMarketRandomSaleData` · TD `0x143a61608` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_n24` |  |
| +0x28 | `int` | `m_n28` | (1) |

### Vftable `0x142d78328` · subobject +0x0 · 1 slots

COL `0x143244430` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a93d0` | `CMeratMarketRandomSaleData::`<br>`~CMeratMarketRandomSaleData` | - |

Vftable symbol(s): `??_7CMeratMarketRandomSaleData@@6B@`

## CMS2FileString

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:257` · status full

flags: assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `FileMap` | `m_files` |  |
| - | `std::map<std::string, HANDLE>` | `m_archives` |  |
| - | `std::map<unsigned int, std::string>` | `m_names` |  |

## CNametagSymbolData

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d79fb0` · source `src/ms2/commonfiles/nametagsymboltable.h:192` · status full

RTTI `CNametagSymbolData` · TD `0x143a61988` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <symbol> row. RTTI CNametagSymbolData, 0x40 bytes, base CPtred; vftable slot 0 the deleting destructor.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned short` | `m_nId` | "id" |
| +0x1c | `NametagConditionType` | `m_eCondition` | "conditionType" |
| +0x20 | `unsigned int` | `m_nCode` | "code" (the condition value) |
| +0x28 | `CStringW` | `m_strIcon` | "icon" |
| +0x30 | `int` | `m_nHideSymbol` | "hideSymbol" |
| +0x34 | `unsigned int` | `m_nBuffId` | "buffID" |
| +0x38 | `unsigned short` | `m_nBuffLv` | "buffLv" |
| +0x3c | `int` | `m_nPushSymbol` | "pushSymbol" |

### Vftable `0x142d79fb0` · subobject +0x0 · 1 slots

COL `0x143244e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406c7270` | `CNametagSymbolData::~CNametagSymbolData` | - |

Vftable symbol(s): `??_7CNametagSymbolData@@6B@`

## CNametagSymbolTable

**class** · size 0x60 (pin) · bases `TSingleton<CNametagSymbolTable>`, `CValidData<CNametagSymbolTable>` (source) · vftable `0x142d79fe0` (base subobject) · source `src/ms2/commonfiles/nametagsymboltable.h:215` · status partial

RTTI `CNametagSymbolTable` · TD `0x143a61958` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CNametagSymbolTable, 0x60 bytes: TSingleton +0, CValidData +8, the id -> row map +0x10 and the ids in

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CNametagSymbolTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CNametagSymbolTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab05c0 |
| +0x10 | `ATL::CRBMap<unsigned short,`<br>`CNametagSymbolDataPtr>` | `m_map` | id -> row |
| +0x40 | `ATL::CAtlArray<unsigned short>` | `m_arrIds` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNametagSymbolTable` | `0x1406c5460` | `virtual`<br>`~CNametagSymbolTable(`<br>`)` |

### Vftable `0x142d79fe0` · subobject +0x0 · 1 slots

COL `0x143244e80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406c72b0` | `CNametagSymbolTable::~CNametagSymbolTable` | yes |

### Vftable `0x142d79ff0` · subobject +0x8 · 1 slots

COL `0x143244fd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406c71e0` | `CNametagSymbolTable::~CNametagSymbolTable` | yes |

Vftable symbol(s): `??_7CNametagSymbolTable@@6B?$TSingleton@VCNametagSymbolTable@@@@@`, `??_7CNametagSymbolTable@@6B?$CValidData@VCNametagSymbolTable@@@@@`

## CNpcData

**class** · size 0x520 (pin) · bases `CPtred` (source) · vftable `0x142d7b928` · source `src/ms2/commonfiles/npcdata.h:223` · status partial

RTTI `CNpcData` · TD `0x143a61a38` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CNpcData>` | 24 | -1 | 0 | 0 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x1c | `int` | `m_nFriendly` |  |
| +0x20 | `CStringA` | `m_strStringId` |  |
| +0x28 | `unsigned short` | `m_nLevel` |  |
| +0x2c | `int` | `m_nKind` |  |
| +0x30 | `int` | `m_nRace` |  |
| +0x34 | `int` | `m_nAttackGroup` |  |
| +0x38 | `int` | `m_nDefenseGroup` |  |
| +0x3c | `unsigned` | `m_nShopId` |  |
| +0x40 | `bool` | `m_bMinimap` |  |
| +0x44 | `std::bitset<31>` | `m_propertyTags` |  |
| +0x48 | `std::bitset<6>` | `m_eventTags` |  |
| +0x50 | `Unk_NpcModel` | `m_model` |  |
| +0x70 | `int` | `m_nDefenceMaterial` |  |
| +0x74 | `int` | `m_nHitImmune` |  |
| +0x78 | `int` | `m_nAbnormalImmune` |  |
| +0x7c | `int` | `m_nClass` |  |
| +0x80 | `CStringA` | `m_strRankIcon` |  |
| +0x88 | `bool` | `m_bRotationDisabled` |  |
| +0x89 | `bool` | `m_bCarePathToEnemy` |  |
| +0x8a | `bool` | `m_bTalkAni` |  |
| +0x8b | `bool` | `m_bBossNotifyDefault` |  |
| +0x8c | `bool` | `m_bBossNotify` |  |
| +0x8d | `bool` | `m_bInstallNpc` |  |
| +0x90 | `CStringA` | `m_strPortrait` |  |
| +0x98 | `float` | `m_fDamagedColorScale` |  |
| +0x9c | `float` | `m_fDamagedVibrateDuration` |  |
| +0xa0 | `float` | `m_fDamagedVibrateAmp` |  |
| +0xa4 | `float` | `m_fCheckCameraDistance` |  |
| +0xa8 | `float` | `m_fExtraCameraDistance` |  |
| +0xac | `float` | `m_fBossSoundDistance` |  |
| +0xb0 | `float` | `m_fBossSoundEndDistance` |  |
| +0xb4 | `unsigned` | `m_nEmotionId` |  |
| +0xb8 | `bool` | `m_bLookAtMyPCWhenTalking` |  |
| +0xb9 | `bool` | `m_bUseTalkMotion` |  |
| +0xc0 | `__int64` | `m_nCustomExp` |  |
| +0xc8 | `float` | `m_fShadowScale` |  |
| +0xcc | `float` | `m_fRotationSpeed` |  |
| +0xd0 | `float` | `m_fWalkSpeed` |  |
| +0xd4 | `float` | `m_fRunSpeed` |  |
| +0xd8 | `Unk_NpcStat` | `m_stat` |  |
| +0x210 | `Unk_Vec7` | `m_distance` |  |
| +0x230 | `Unk_NpcSkill` | `m_skill` |  |
| +0x278 | `Unk_NpcShape` | `m_collision` |  |
| +0x298 | `ATL::CAtlArray<MS2Ptr<`<br>`NodeCollision> >` | `m_aNodeCollision` |  |
| +0x2b8 | `ATL::CAtlArray<MS2Ptr<`<br>`NodeCollision> >` | `m_aNodeServerCollision` |  |
| +0x2d8 | `Unk_NpcCapsule` | `m_capsule` |  |
| +0x2e8 | `Unk_NpcDead` | `m_dead` |  |
| +0x340 | `Unk_NpcPush` | `m_push` |  |
| +0x350 | `Unk_NpcNormal` | `m_normal` |  |
| +0x378 | `Unk_NpcDrop` | `m_drop` |  |
| +0x400 | `Unk_NpcCorpse` | `m_corpse` |  |
| +0x458 | `Unk_NpcInteract` | `m_interact` |  |
| +0x478 | `Unk_NpcLookAt` | `m_lookAt` |  |
| +0x488 | `Unk_NpcEffect` | `m_effect` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNpcData` | `0x1406ca570` | `virtual ~CNpcData()` |
| 1 | own | `LoadXml` | `0x1406cae60` | `virtual bool LoadXml(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142d7b928` · subobject +0x0 · 2 slots

COL `0x143245048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406d62f0` | `CNpcData::~CNpcData` | yes |
| 1 | `0x1406cae60` | `CNpcData::LoadXml` | yes |

Vftable symbol(s): `??_7CNpcData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:574`

*Nested types:* `NodeCollision`

## CNpcDataTable

**class** · size 0x118 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:377` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<unsigned,`<br>`MS2Ptr<CCacheData> >` | `m_mapCache` | per npc xml file |
| +0x40 | `std::map<unsigned long,`<br>`bool>` | `m_mapLoaded` |  |
| +0x50 | `ATL::CAtlArray<MS2Ptr<`<br>`CRegionSpawnResult> >` | `m_aResult` | cached FindSpawnResult<br>results |
| +0x70 | `ATL::CAtlMap<int,`<br>`Unk_BmPtr<`<br>`CNpcRegionSpawnData> >` | `m_mapSpawn` | by npc id |
| +0xb8 | `ATL::CRBMap<CStringW,`<br>`Unk_BmBoxPtr<ATL::`<br>`CAtlArray<unsigned> > >` | `m_mapTag[2]` | main / sub tag -> npc ids |

## CNpcRegionSpawnData

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142d7b8e8` · source `src/ms2/commonfiles/npcdata.h:327` · status partial

RTTI `CNpcRegionSpawnData` · TD `0x143a61a90` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nNpcId` | npcID |
| +0x20 | `ATL::CAtlArray<`<br>`CStringW>` | `m_aTags[2]` | mainTags, +0x40 subTags<br>(trimmed pieces) |
| +0x60 | `int` | `m_nMaxSpawnCount` |  |
| +0x64 | `int` | `m_nGroupSpawnCount` |  |
| +0x68 | `int` | `m_nRareDegree` |  |
| +0x6c | `int` | `m_nDifficulty` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNpcRegionSpawnData` | `0x1406d5570` | `virtual`<br>`~CNpcRegionSpawnData(`<br>`) = default` |

### Vftable `0x142d7b8e8` · subobject +0x0 · 1 slots

COL `0x143245148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406d6330` | `CNpcRegionSpawnData::~CNpcRegionSpawnData` | yes |

Vftable symbol(s): `??_7CNpcRegionSpawnData@@6B@`

## CNpcShopData

**class** · size 0x138 (pin) · bases `CPtred` (source) · vftable `0x142d7e6f8` · source `src/ms2/commonfiles/npcshopdata.h:111` · status full

RTTI `CNpcShopData` · TD `0x143a61c48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <shop> of shop_game_info.xml with its items (RTTI .?AVCNpcShopData@@, 0x138 bytes, ctor 0x1406deb50).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nShopId` | shopID |
| +0x1c | `unsigned` | `m_nShopVersion` | shopVersion |
| +0x20 | `int` | `m_nCategoryId` | categoryID |
| +0x24 | `int` | `m_nOpenTokenPocket` | isOpenTokenPocket |
| +0x28 | `int` | `m_nMeratItemGroupId` | meratItemGroupID |
| +0x2c | `bool` | `m_bOnlySell` | isOnlySell |
| +0x30 | `int` | `m_nResetEnable` | resetEnable |
| +0x34 | `bool` | `m_bResettable` | resetEnable == 1 (or<br>an item has a sell<br>count) |
| +0x38 | `ePaymentType` | `m_eResetPaymentType` | resetPaymentType |
| +0x3c | `unsigned` | `m_nResetPaymentItemId` | resetPaymentItemID |
| +0x40 | `CString` | `m_str40` | (not read here) |
| +0x48 | `unsigned` | `m_nResetPrice` | resetPrice |
| +0x4c | `int` | `m_nResetListMax` | resetListMax (1) |
| +0x50 | `int` | `m_nResetListMin` | resetListMin (1) |
| +0x54 | `int` | `m_nDisableDisplayOrderSort` | disableDisplayOrderSort |
| +0x58 | `int` | `m_nSmartShopItemList` | isSmartShopItemList |
| +0x5c | `int` | `m_nResetByAccount` | resetByAccount |
| +0x60 | `eShopResetType` | `m_eResetType` | resetType |
| +0x64 | `bool` | `m_bResetButtonHide` | resetButtonHide |
| +0x68 | `eShopFrameType` | `m_eUIFrameType` | uiFrameType |
| +0x70 | `CString` | `m_strIconName` | iconName |
| +0x78 | `CMsTime` | `m_tmResetFixed` | resetFixedTime |
| +0x88 | `unsigned` | `m_nTotalProb` | the sum of the items'<br>prob |
| +0x90 | `ATL::CAtlArray<`<br>`MS2Ptr<CNpcShopItem>`<br>`>` | `m_aItems` |  |
| +0xb0 | `ATL::CAtlArray<`<br>`MS2Ptr<CNpcShopItem>`<br>`>` | `m_aEventItems` | checkGameEvent items |
| +0xd0 | `int` | `m_nUseLuaResetPayment` | useLuaResetPayment |
| +0xd4 | `int` | `m_nUseLuaPremiumItemRandomCount` | useLuaPremiumItemRandomCount |
| +0xd8 | `unsigned` | `m_nResetIntervalTime` | resetIntervalTime |
| +0xdc | `bool` | `m_bShowOnlyUsableItem` | showOnlyUsableItem |
| +0xdd | `bool` | `m_bHideOptionInfo` | hideOptionInfo |
| +0xde | `bool` | `m_bShowProbInfo` | showProbInfo |
| +0xe0 | `int` | `m_nNewCategoryId` | categoryID<br>(shop_specialRandom_new.xml) |
| +0xe8 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`CNpcShopItemNew> >` | `m_aNewItems` |  |
| +0x108 | `ItemDropPicker<int>` | `m_normalPicker` | item index by prob<br>(normal items) |
| +0x120 | `ItemDropPicker<int>` | `m_premiumPicker` | (premium items) |

### Vftable `0x142d7e6f8` · subobject +0x0 · 1 slots

COL `0x143245650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f1040` | `CNpcShopData::~CNpcShopData` | - |

Vftable symbol(s): `??_7CNpcShopData@@6B@`

## CNpcShopGivePointContextBase

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d441c0` · source `src/ms2/commonfiles/gameeventcontext.h:186` · status full

RTTI `CNpcShopGivePointContextBase` · TD `0x143a5b5b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_type` | 1: CNpcShopGivePointContextCNSpring |
| +0x1c | `unsigned` | `m_giveItemId` | "giveItemID" |

### Vftable `0x142d441c0` · subobject +0x0 · 1 slots

COL `0x1432374c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411b80` | `CNpcShopGivePointContextBase::`<br>`~CNpcShopGivePointContextBase` | - |

Vftable symbol(s): `??_7CNpcShopGivePointContextBase@@6B@`

## CNpcShopGivePointContextCNSpring

**class** · size 0x28 (pin) · bases `CNpcShopGivePointContextBase` (source) · vftable `0x142d441d0` · source `src/ms2/commonfiles/gameeventcontext.h:198` · status full

RTTI `CNpcShopGivePointContextCNSpring` · TD `0x143a5b5f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNpcShopGivePointContextBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `unsigned` | `m_normalPercent` | "normalPercent", in 1/10000 |
| +0x24 | `unsigned` | `m_specialPercent` | "specialPercent" |

### Vftable `0x142d441d0` · subobject +0x0 · 1 slots

COL `0x143237548` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411bc0` | `CNpcShopGivePointContextCNSpring::`<br>`~CNpcShopGivePointContextCNSpring` | - |

Vftable symbol(s): `??_7CNpcShopGivePointContextCNSpring@@6B@`

## CNpcShopItem

**class** · size 0xb8 (pin) · bases `CPtred` (source) · vftable `0x142d7e6d8` · source `src/ms2/commonfiles/npcshopdata.h:69` · status full

RTTI `CNpcShopItem` · TD `0x143a61bf8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <item> of shop_game.xml (RTTI .?AVCNpcShopItem@@, 0xb8 bytes, ctor 0x1406ddd10).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nSn` | sn |
| +0x1c | `unsigned` | `m_nItemId` | id |
| +0x20 | `ePaymentType` | `m_ePaymentType` | paymentType |
| +0x24 | `unsigned` | `m_nPaymentItemId` | paymentItemID (before<br>':') |
| +0x28 | `unsigned` | `m_nPaymentItemSub` | paymentItemID (after<br>':') |
| +0x30 | `CString` | `m_strPaymentIconTag` | paymentIconTag |
| +0x38 | `unsigned` | `m_nPrice` | price |
| +0x3c | `unsigned` | `m_nOriginalPrice` | OriginalPrice |
| +0x40 | `unsigned` | `m_nGrade` | grade |
| +0x44 | `unsigned` | `m_nSellCount` | sellCount |
| +0x48 | `unsigned` | `m_nRequireGuildTrophy` | requireGuildTrophy |
| +0x4c | `unsigned` | `m_nRequireAchieveId` | requireAchieve (id) |
| +0x50 | `unsigned` | `m_nRequireAchieveGrade` | requireAchieve (grade) |
| +0x54 | `unsigned` | `m_nRequireChampionship` | requireChampionshipInfo<br>(1) |
| +0x58 | `unsigned` | `m_nRequireChampionshipRank` | requireChampionshipInfo<br>(2) |
| +0x5c | `unsigned` | `m_nRequireGuildNpcType` | requireGuildNpc (type) |
| +0x60 | `unsigned` | `m_nRequireGuildNpcLevel` | requireGuildNpc<br>(level) |
| +0x64 | `unsigned` | `m_nRequireAlliance` | requireAlliance |
| +0x68 | `unsigned` | `m_nRequireAllianceGrade` | requireAllianceGrade |
| +0x70 | `CString` | `m_strCategory` | category |
| +0x78 | `int` | `m_nPremiumItem` | premiumItem |
| +0x7c | `unsigned` | `m_nSellUnit` | sellUnit (1) |
| +0x80 | `eItemFrameType` | `m_eFrameType` | frameType |
| +0x84 | `eShopSaleTag` | `m_eSaleTag` | saleTag |
| +0x88 | `bool` | `m_bWearForPreview` | wearForPreview |
| +0x90 | `MS2SvrPtr<`<br>`CNpcShopBuyPeriod>` | `m_spPeriod` |  |
| +0xa0 | `Unk_ShopLifeRef` | `m_spLife` |  |
| +0xb0 | `unsigned` | `m_nProb` | prob |
| +0xb4 | `bool` | `m_bCheckGameEvent` | checkGameEvent |

### Vftable `0x142d7e6d8` · subobject +0x0 · 1 slots

COL `0x143245550` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f1080` | `CNpcShopItem::~CNpcShopItem` | - |

Vftable symbol(s): `??_7CNpcShopItem@@6B@`

## CNpcShopMeratItemSvr

**class** · size 0x40 (pin) · bases `CNpcShopMeratItemBase` (source) · vftable `0x142d7e6a0` · source `src/ms2/commonfiles/npcshopdata.h:163` · status partial

RTTI `CNpcShopMeratItemSvr` · TD `0x143a61ba0` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

> // The merat (premium) item of a merat group (RTTI .?AVCNpcShopMeratItemSvr@@, 0x40 bytes, ctor 0x1406eebb0).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNpcShopMeratItemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned` | `m_nSn` | sn |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `int` | `m_38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1406f1a00` | `virtual void vfunc_1(`<br>`COutputStream* pOut)` |
| 2 | own | `vfunc_2` | `0x1406f1930` | `virtual void vfunc_2(CInPacket*`<br>`pIn)` |
| 3 | own | `vfunc_3` | `0x1406f24b0` | `virtual unsigned vfunc_3()` |

### Vftable `0x142d7e6a0` · subobject +0x0 · 4 slots

COL `0x143245448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f1140` | `CNpcShopMeratItemSvr::~CNpcShopMeratItemSvr` | - |
| 1 | `0x1406f1a00` | `CNpcShopMeratItemSvr::vfunc_1` | yes |
| 2 | `0x1406f1930` | `CNpcShopMeratItemSvr::vfunc_2` | yes |
| 3 | `0x1406f24b0` | `CNpcShopMeratItemSvr::vfunc_3` | yes |

Vftable symbol(s): `??_7CNpcShopMeratItemSvr@@6B@`

## CNpcShopProductProxy

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d52ae8` · source `src/ms2/commonfiles/guilddef_2.h:10` · status full

RTTI `CNpcShopProductProxy` · TD `0x143a5c928` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x142d52ae8` · subobject +0x0 · 1 slots

COL `0x14323a0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2ed0` | `Unk_Sdd_2ed0` | - |

Vftable symbol(s): `??_7CNpcShopProductProxy@@6B@`

## CObjectData

**class** · size 0x2e0 (pin) · bases `CCacheData` (source) · vftable `0x142d7ffb0` · source `src/ms2/commonfiles/objectdata.h:12` · status partial

RTTI `CObjectData` · TD `0x143a62038` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CObjectData, 0x2e0 bytes, CCacheData-derived, vftable 0x142d7ffb0 (the destructor only).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CObjectData>` | 40 | -1 | 0 | 0 | 64 | - |
| 2 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `unsigned` | `m_nId` |  |
| +0x30 | `FunctionCube` | `m_cube` |  |
| +0x2d0 | `ConfigurableCube` | `m_config` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CObjectData` | `0x140704e60` | `virtual ~CObjectData()` |

### Vftable `0x142d7ffb0` · subobject +0x0 · 1 slots

COL `0x143245ef8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140708f00` | `CObjectData::~CObjectData` | yes |

Vftable symbol(s): `??_7CObjectData@@6B@`

*Nested types:* `RewardItem`, `SkillObject`, `Spawner`, `Fusioner`, `FittingDoll`, `AutoState`, `FirstPcAnimation`, `AdditionalEffect`, `Reactable`, `Nurturing`, `Pvp`, `OpenWeb`, `NoticePopup`, `FunctionCube`, `ConfigurableCube`

## CObjectDataTable

**class** · size 0xf0 (pin) · bases `CCacheData`, `TSingleton<CObjectDataTable>`, `CValidData<CObjectDataTable>` (source) · vftable `0x142d80228` (base subobject) · source `src/ms2/commonfiles/objectdatatable.h:18` · status partial

RTTI `CObjectDataTable` · TD `0x143a62098` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CObjectDataTable, 0xf0 bytes: CCacheData +0, TSingleton +0x28, CValidData +0x30, the xml document

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `TSingleton<class`<br>`CObjectDataTable>` | 40 | -1 | 0 | 0 | 64 | yes |
| 4 | `CValidData<class`<br>`CObjectDataTable>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x38 | `TiXmlDocument` | `m_doc` |  |
| +0xa8 | `ATL::CAtlMap<int, DisplayPtr>` | `m_map` | id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CObjectDataTable` | `0x14070c4d0` | `virtual`<br>`~CObjectDataTable()` |

### Vftable `0x142d80228` · subobject +0x0 · 1 slots

COL `0x143246000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14070cf30` | `CObjectDataTable::~CObjectDataTable` | yes |

### Vftable `0x142d80238` · subobject +0x28 · 1 slots

COL `0x143246188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14070ce50` | `CObjectDataTable::~CObjectDataTable` | yes |

### Vftable `0x142d80248` · subobject +0x30 · 1 slots

COL `0x1432461b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14070ce5c` | `CObjectDataTable::~CObjectDataTable` | yes |

Vftable symbol(s): `??_7CObjectDataTable@@6BCCacheData@@@`, `??_7CObjectDataTable@@6B?$TSingleton@VCObjectDataTable@@@@@`, `??_7CObjectDataTable@@6B?$CValidData@VCObjectDataTable@@@@@`

*Nested types:* `Display`

## CollectItemGroupContext

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142d44200` · source `src/ms2/commonfiles/gameeventcontext.h:292` · status full

RTTI `CollectItemGroupContext` · TD `0x143a5b848` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_eventId` | (unsigned:<br>CGameEventValueCollectItemGroup::Add's<br>make_pair forwards an<br>unsigned&) |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `__int64` | `m_beginTime` |  |
| +0x28 | `__int64` | `m_endTime` |  |
| +0x30 | `CStringW` | `m_name` | info "name" |
| +0x38 | `std::vector<`<br>`ItemEntity>` | `m_conditions` | "condition" |
| +0x50 | `std::map<std::pair<`<br>`unsigned, int>,`<br>`unsigned>` | `m_conditionKeys` | (item id, rarity) -><br>amount |
| +0x60 | `ItemEntity` | `m_result` | "result" |

### Vftable `0x142d44200` · subobject +0x0 · 1 slots

COL `0x1432376d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411c00` | `CollectItemGroupContext::`<br>`~CollectItemGroupContext` | - |

Vftable symbol(s): `??_7CollectItemGroupContext@@6B@`

## CommonString

**class** · size 0xf8 (pin) · bases `CCacheData`, `TSingleton<CommonString>`, `CValidData<CommonString>` (source) · vftable `0x142d129e8` (base subobject) · source `src/ms2/commonfiles/commonstringtable.h:232` · status partial

RTTI `CommonString` · TD `0x143a55198` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The localized string table (RTTI CommonString, 0xf8 bytes, one global instance): string id -> text from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `TSingleton<class`<br>`CommonString>` | 40 | -1 | 0 | 0 | 64 | yes |
| 4 | `CValidData<class`<br>`CommonString>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `TextMap` | `m_maps[2]` |  |
| +0x98 | `ATL::CAtlMap<int, CStringW, ATL::`<br>`CDefaultElementTraits<int> >` | `m_strings` |  |
| +0xe0 | `MS2Ptr<CBanTextChecker>` | `m_spChecker` |  |
| +0xf0 | `unsigned char` | `m_bRaw` |  |
| static | `bool` | `s_bInit` | DAT_143aaccf0 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CommonString` | `0x1402293a0` | `virtual ~CommonString()` |

### Vftable `0x142d129e8` · subobject +0x0 · 1 slots

COL `0x143228c10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d5f0` | `CommonString::~CommonString` | yes |

### Vftable `0x142d129f8` · subobject +0x28 · 1 slots

COL `0x143228cf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d2b4` | `CommonString::~CommonString` | yes |

### Vftable `0x142d12a08` · subobject +0x30 · 1 slots

COL `0x143228d20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d2c0` | `CommonString::~CommonString` | yes |

Vftable symbol(s): `??_7CommonString@@6BCCacheData@@@`, `??_7CommonString@@6B?$TSingleton@VCommonString@@@@@`, `??_7CommonString@@6B?$CValidData@VCommonString@@@@@`

## CommonUserEvent::DTRewardEventContext

**class** · size 0x58 (pin) · bases `CPtred` (source) · namespace `CommonUserEvent` · vftable `0x142d444a8` · source `src/ms2/commonfiles/dtrewardeventcontext.h:19` · status full

RTTI `DTRewardEventContext::CommonUserEvent` · TD `0x143a5ba30` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // dtrewardeventcontext.h - CommonUserEvent::DTRewardEventContext (RTTI .?AVDTRewardEventContext@CommonUserEvent@@, 0x58

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_id` | the key of<br>CUserEventManager's reward<br>map |
| - | `char` | `m_pad_1c[4]` |  |
| +0x20 | `CMsTime` | `m_time` | the event end time |
| +0x30 | `unsigned short` | `m_level` |  |
| +0x32 | `unsigned char` | `m_b32` |  |
| +0x33 | `unsigned char` | `m_b33` |  |
| - | `char` | `m_pad_34[4]` |  |
| +0x38 | `ATL::CAtlArray<MS2Ptr<`<br>`EventStruct::DTReward>`<br>`>` | `m_rewards` | the reward rows |

### Vftable `0x142d444a8` · subobject +0x0 · 1 slots

COL `0x143237ad0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041bdd0` | `DTRewardEventContext::CommonUserEvent::`<br>`~CommonUserEvent` | - |

Vftable symbol(s): `??_7DTRewardEventContext@CommonUserEvent@@6B@`

## ContinentInfo

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d20398` · source `src/ms2/commonfiles/continentregiontable.h:14` · status full

RTTI `ContinentInfo` · TD `0x143a563e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <continent> row of MapContinentTable.xml. RTTI ContinentInfo, 0x28 bytes; vftable 0x142d20398 (CPtred's slots).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | attribute "id" |
| +0x1c | `int` | `m_nHideOtherWorldQuest` |  |
| +0x20 | `int` | `m_nShadowContinent` |  |
| +0x24 | `int` | `m_nRepresentWorldmapContinent` |  |

### Vftable `0x142d20398` · subobject +0x0 · 1 slots

COL `0x14322afb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c5b10` | `ContinentInfo::~ContinentInfo` | - |

Vftable symbol(s): `??_7ContinentInfo@@6B@`

## COSInfo

**class** · size 0x18 (pin) · bases `TSingleton<COSInfo>` (source) · vftable `0x142d80690` · source `src/ms2/commonfiles/os.h:27` · status partial

RTTI `COSInfo` · TD `0x143a62160` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // COSInfo from RTTI; field and query names inferred from behavior.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`COSInfo>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_OSData*` | `m_data` |  |
| - | `int` | `m_country` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~COSInfo` | - | `virtual ~COSInfo()` |

### Vftable `0x142d80690` · subobject +0x0 · 1 slots

COL `0x1432462a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14070f1a0` | `COSInfo::~COSInfo` | yes |

Vftable symbol(s): `??_7COSInfo@@6B@`

## CoupleDanceContext

**class** · size 0xa0 (pin) · bases `CPtred` (source) · vftable `0x142d415a0` · source `src/ms2/commonfiles/gameevent.h:233` · status full

RTTI `CoupleDanceContext` · TD `0x143a59e60` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_eventId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `__int64` | `m_beginTime` |  |
| +0x28 | `__int64` | `m_endTime` |  |
| +0x30 | `unsigned` | `m_goodEndCount` | goodEndBonus count (a<br>short on the wire) |
| +0x34 | `unsigned` | `m_maxRound` | play maxRound (a byte on<br>the wire) |
| +0x38 | `std::vector<std::`<br>`vector<ItemEntity> >` | `m_dailyItems` | daily items, by order |
| +0x50 | `std::vector<`<br>`ItemEntity>` | `m_goodEndItems` |  |
| +0x68 | `std::vector<Step>` | `m_steps` | one per<br>CoupleDanceStepName |
| +0x80 | `std::vector<CStringW>` | `m_dances` | dances anim |
| +0x98 | `unsigned` | `m_fieldId` | start fieldID |
| - | `int` | `m_pad_9c` |  |

### Vftable `0x142d415a0` · subobject +0x0 · 1 slots

COL `0x143232d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e9a10` | `CoupleDanceContext::~CoupleDanceContext` | - |

Vftable symbol(s): `??_7CoupleDanceContext@@6B@`

*Nested types:* `Step`

## COutPacketBuffer

**class** · size 0xf8 (pin) · bases `CPtred` (source) · vftable `0x142cf2960` · source `src/ms2/commonfiles/clientreconnectionstructs.h:68` · status partial

RTTI `COutPacketBuffer` · TD `0x143a54f20` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `volatile int` | `m_resending` |  |
| +0x1c | `int` | `m_value` |  |
| +0x20 | `volatile int` | `m_captureEnabled` |  |
| +0x24 | `unsigned` | `m_limit` |  |
| +0x28 | `volatile unsigned` | `m_capturedSize` |  |
| +0x2c | `unsigned` | `m_sequence` |  |
| +0x30 | `volatile int` | `m_pendingSize` |  |
| +0x34 | `volatile int` | `m_loopbackSize` |  |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `ATL::CAtlList<COutPacketPtr>` | `m_captured` |  |
| +0x98 | `ATL::CAtlList<COutPacketPtr>` | `m_pending` |  |
| +0xc8 | `ATL::CAtlList<COutPacketPtr>` | `m_loopback` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~COutPacketBuffer` | `0x1402088e0` | `virtual`<br>`~COutPacketBuffer()` |

### Vftable `0x142cf2960` · subobject +0x0 · 1 slots

COL `0x143228360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14020a870` | `COutPacketBuffer::~COutPacketBuffer` | yes |

Vftable symbol(s): `??_7COutPacketBuffer@@6B@`

*Other unit-local views:* `src/ms2/placeholder/coutpacketbuffer.h:6`

## COutputStream

**class** · size unknown · vftable `0x142d53bf8` · source `src/ms2/commonfiles/stream.h:44` · status partial

RTTI `COutputStream` · TD `0x143a54dd8` · 1 RTTI vftables, 17 slots · flags: size-unknown, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `WriteBool` | - | `virtual void WriteBool(bool`<br>`value) = 0` |
| 1 | own | `WriteUInt8` | - | `virtual void WriteUInt8(`<br>`unsigned char value) = 0` |
| 2 | own | `WriteInt16` | - | `virtual void WriteInt16(`<br>`short value) = 0` |
| 3 | own | `WriteInt32` | - | `virtual void WriteInt32(int`<br>`value) = 0` |
| 4 | own | `WriteInt64` | - | `virtual void WriteInt64(`<br>`__int64 value) = 0` |
| 5 | own | `WriteFloat` | - | `virtual void WriteFloat(`<br>`float value) = 0` |
| 6 | own | `WriteUnicodeStringA` | - | `virtual void`<br>`WriteUnicodeStringA(const`<br>`CString& value) = 0` |
| 7 | own | `WriteString` | - | `virtual void WriteString(`<br>`const CString& value) = 0` |
| 8 | own | `WriteUnicodeString` | - | `virtual void`<br>`WriteUnicodeString(const`<br>`CStringW& value) = 0` |
| 9 | own | `WriteBytes` | - | `virtual void WriteBytes(`<br>`const void* data,int count) =`<br>`0` |
| 10 | own | `WriteVector3` | - | `virtual void WriteVector3(`<br>`const Vector3& value) = 0` |
| 11 | own | `WriteVector3Short` | - | `virtual void`<br>`WriteVector3Short(const`<br>`Vector3& value) = 0` |
| 12 | own | `WriteShortX10` | - | `virtual void WriteShortX10(`<br>`float value) = 0` |
| 13 | own | `WriteShortX100` | - | `virtual void WriteShortX100(`<br>`float value) = 0` |
| 14 | own | `WriteShortScaled` | - | `virtual void`<br>`WriteShortScaled(float`<br>`value, int scale) = 0` |
| 15 | own | `WriteShortDiv10` | - | `virtual void WriteShortDiv10(`<br>`float value) = 0` |
| 16 | own | `WriteShortDivScaled` | - | `virtual void`<br>`WriteShortDivScaled(float`<br>`value, int scale) = 0` |

### Vftable `0x142d53bf8` · subobject +0x0 · 17 slots

COL `0x14323a560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7COutputStream@@6B@`

## CPackBuffer

**class** · size unknown · bases `ATL::CAtlArray<BYTE>` (source) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.cpp:1000` · status partial

flags: assumed-names, unit-local-view, size-unknown, no-fields

> // Three unreferenced members of a CAtlArray<BYTE> byte buffer close the TU (no caller, no RTTI; names invented).

## CPackEncodeFlags

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:25` · status full

## CPacketLogger

**class** · size 0xe0 (pin) · bases `CPtred` (source) · vftable `0x142d81520` · source `src/ms2/commonfiles/packetlogger.h:19` · status partial

RTTI `CPacketLogger` · TD `0x143a62248` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CPacketLogger recovered from RTTI; field and helper names inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x50 | `ATL::CAtlFile` | `m_file` |  |
| +0xc8 | `Unk_IntervalTimer` | `m_timer` |  |
| +0xd0 | `float` | `m_sendRate` |  |
| - | `int` | `m_sendBytes` |  |
| +0xd8 | `float` | `m_receiveRate` |  |
| - | `int` | `m_receiveBytes` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPacketLogger` | - | `virtual ~CPacketLogger()` |

### Vftable `0x142d81520` · subobject +0x0 · 1 slots

COL `0x1432465d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140717ab0` | `CPacketLogger::~CPacketLogger` | yes |

Vftable symbol(s): `??_7CPacketLogger@@6B@`

## CPackFile

**class** · size 0x128 (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:286` · status full

flags: assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::string` | `m_path` |  |
| +0x20 | `CMS2FileString` | `m_index` |  |
| +0x50 | `z_stream` | `m_stream` |  |
| +0xa8 | `unsigned __int64` | `m_remaining` |  |
| +0xb0 | `CLockCriticalSection` | `m_lock` |  |
| +0xe0 | `std::map<unsigned int,`<br>`CPackFileHeaderVerBase*>` | `m_headers` |  |
| +0xf0 | `CPackDecodeFunctor` | `m_decode` |  |
| - | `CPackDecodeFunctor` | `m_decodeShort` |  |
| +0x100 | `unsigned int` | `m_magic` |  |
| +0x108 | `std::map<unsigned int, HANDLE>` | `m_handles` |  |
| +0x118 | `LONGLONG` | `m_elapsed` |  |
| - | `LARGE_INTEGER` | `m_start` |  |

## CPackFileHeaderVer1

**class** · size 0x38 (pin) · vftable `0x142d78f48` · source `src/ms2/commonfiles/ms2filestring.h:196` · status full

RTTI `CPackFileHeaderVer1` · TD `0x143a616f8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CPackFileHeaderVer1Data` | `m_data` |  |

### Vftable `0x142d78f48` · subobject +0x0 · 1 slots

COL `0x143244698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7620` | `CPackFileHeaderVer1::~CPackFileHeaderVer1` | - |

Vftable symbol(s): `??_7CPackFileHeaderVer1@@6B@`

## CPackFileHeaderVer1Data

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:164` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_reserved` |  |
| - | `unsigned int` | `m_index` |  |
| - | `CPackEncodeFlags` | `m_encodeFlags` |  |
| - | `unsigned __int64` | `m_offset` |  |
| - | `unsigned int` | `m_encodedSize` |  |
| - | `unsigned __int64` | `m_compressedSize` |  |
| - | `unsigned __int64` | `m_size` |  |

## CPackFileHeaderVer2

**class** · size 0x30 (pin) · vftable `0x142d78f68` · source `src/ms2/commonfiles/ms2filestring.h:203` · status full

RTTI `CPackFileHeaderVer2` · TD `0x143a61750` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CPackFileHeaderVer2Data` | `m_data` |  |

### Vftable `0x142d78f68` · subobject +0x0 · 1 slots

COL `0x143244788` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7660` | `CPackFileHeaderVer2::~CPackFileHeaderVer2` | - |

Vftable symbol(s): `??_7CPackFileHeaderVer2@@6B@`

## CPackFileHeaderVer2Data

**struct** · size 0x24 (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:174` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CPackEncodeFlags` | `m_encodeFlags` |  |
| - | `unsigned int` | `m_index` |  |
| - | `unsigned int` | `m_encodedSize` |  |
| - | `unsigned __int64` | `m_compressedSize` |  |
| - | `unsigned __int64` | `m_size` |  |
| - | `unsigned __int64` | `m_offset` |  |

## CPackFileHeaderVer3

**class** · size 0x30 (pin) · vftable `0x142d78f88` · source `src/ms2/commonfiles/ms2filestring.h:210` · status full

RTTI `CPackFileHeaderVer3` · TD `0x143a617a8` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CPackFileHeaderVer3Data` | `m_data` |  |

### Vftable `0x142d78f88` · subobject +0x0 · 3 slots

COL `0x143244878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b76a0` | `CPackFileHeaderVer3::~CPackFileHeaderVer3` | - |
| 1 | `0x1406b7ad0` | `CPackFileHeaderVer3::GetExtra` | - |
| 2 | `0x1406b8030` | `CPackFileHeaderVer3::SetExtra` | - |

Vftable symbol(s): `??_7CPackFileHeaderVer3@@6B@`

## CPackFileHeaderVer3Data

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:183` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CPackEncodeFlags` | `m_encodeFlags` |  |
| - | `unsigned int` | `m_index` |  |
| - | `unsigned int` | `m_encodedSize` |  |
| - | `unsigned int` | `m_extra` |  |
| - | `unsigned __int64` | `m_compressedSize` |  |
| - | `unsigned __int64` | `m_size` |  |
| - | `unsigned __int64` | `m_offset` |  |

## CPackFileHeaderVerBase

**class** · size 0x8 (pin) · vftable `0x142d78eb8` · source `src/ms2/commonfiles/ms2filestring.h:143` · status partial

RTTI `CPackFileHeaderVerBase` · TD `0x143a616a0` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetHeaderSize` | - | `virtual unsigned int`<br>`GetHeaderSize() = 0` |
| 1 | own | `GetHeaderData` | - | `virtual void* GetHeaderData(`<br>`) = 0` |
| 2 | own | `GetIndex` | - | `virtual unsigned int GetIndex(`<br>`) = 0` |
| 3 | own | `GetEncodeFlags` | - | `virtual CPackEncodeFlags`<br>`GetEncodeFlags() = 0` |
| 4 | own | `GetOffset` | - | `virtual unsigned __int64`<br>`GetOffset() = 0` |
| 5 | own | `GetEncodedSize` | - | `virtual unsigned int`<br>`GetEncodedSize() = 0` |
| 6 | own | `GetCompressedSize` | - | `virtual unsigned __int64`<br>`GetCompressedSize() = 0` |
| 7 | own | `GetSize` | - | `virtual unsigned __int64`<br>`GetSize() = 0` |
| 8 | own | `SetIndex` | - | `virtual void SetIndex(`<br>`unsigned int index) = 0` |
| 9 | own | `SetEncodeFlags` | - | `virtual void SetEncodeFlags(`<br>`CPackEncodeFlags flags) = 0` |
| 10 | own | `SetOffset` | - | `virtual void SetOffset(`<br>`unsigned __int64 offset) = 0` |
| 11 | own | `SetEncodedSize` | - | `virtual void SetEncodedSize(`<br>`unsigned int size) = 0` |
| 12 | own | `SetCompressedSize` | - | `virtual void SetCompressedSize(`<br>`unsigned __int64 size) = 0` |
| 13 | own | `SetSize` | - | `virtual void SetSize(unsigned`<br>`__int64 size) = 0` |

### Vftable `0x142d78eb8` · subobject +0x0 · 15 slots

COL `0x1432445a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b76e0` | `CPackFileHeaderVerBase::`<br>`~CPackFileHeaderVerBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CPackFileHeaderVerBase@@6B@`

## CPackStreamVer1

**class** · size 0x48 (pin) · vftable `0x142d78f38` · source `src/ms2/commonfiles/ms2filestring.h:95` · status full

RTTI `CPackStreamVer1` · TD `0x143a616d0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CPackStreamVer1Data` | `m_data` |  |

### Vftable `0x142d78f38` · subobject +0x0 · 1 slots

COL `0x143244620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7720` | `CPackStreamVer1::~CPackStreamVer1` | - |

Vftable symbol(s): `??_7CPackStreamVer1@@6B@`

## CPackStreamVer1Data

**struct** · size 0x3c (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:60` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_reserved` |  |
| - | `unsigned __int64` | `m_tableCompressedSize` |  |
| - | `unsigned __int64` | `m_tableEncodedSize` |  |
| - | `unsigned __int64` | `m_listSize` |  |
| - | `unsigned __int64` | `m_listCompressedSize` |  |
| - | `unsigned __int64` | `m_listEncodedSize` |  |
| - | `unsigned int` | `m_fileCount` |  |
| - | `unsigned int` | `m_unknown` |  |
| - | `unsigned __int64` | `m_tableSize` |  |

## CPackStreamVer2

**class** · size 0x40 (pin) · vftable `0x142d78f58` · source `src/ms2/commonfiles/ms2filestring.h:101` · status full

RTTI `CPackStreamVer2` · TD `0x143a61728` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CPackStreamVer2Data` | `m_data` |  |

### Vftable `0x142d78f58` · subobject +0x0 · 1 slots

COL `0x143244710` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7760` | `CPackStreamVer2::~CPackStreamVer2` | - |

Vftable symbol(s): `??_7CPackStreamVer2@@6B@`

## CPackStreamVer2Data

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:71` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_fileCount` |  |
| - | `unsigned __int64` | `m_tableCompressedSize` |  |
| - | `unsigned __int64` | `m_tableEncodedSize` |  |
| - | `unsigned __int64` | `m_listSize` |  |
| - | `unsigned __int64` | `m_listCompressedSize` |  |
| - | `unsigned __int64` | `m_listEncodedSize` |  |
| - | `unsigned __int64` | `m_tableSize` |  |

## CPackStreamVer3

**class** · size 0x40 (pin) · vftable `0x142d78f78` · source `src/ms2/commonfiles/ms2filestring.h:107` · status full

RTTI `CPackStreamVer3` · TD `0x143a61780` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CPackStreamVer3Data` | `m_data` |  |

### Vftable `0x142d78f78` · subobject +0x0 · 1 slots

COL `0x143244800` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b77a0` | `CPackStreamVer3::~CPackStreamVer3` | - |

Vftable symbol(s): `??_7CPackStreamVer3@@6B@`

## CPackStreamVer3Data

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/ms2filestring.h:83` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_fileCount` |  |
| - | `unsigned int` | `m_flags` |  |
| - | `unsigned __int64` | `m_tableCompressedSize` |  |
| - | `unsigned __int64` | `m_tableEncodedSize` |  |
| - | `unsigned __int64` | `m_listSize` |  |
| - | `unsigned __int64` | `m_listCompressedSize` |  |
| - | `unsigned __int64` | `m_listEncodedSize` |  |
| - | `unsigned __int64` | `m_tableSize` |  |

## CPackStreamVerBase

**class** · size 0x10 (pin) · vftable `0x142d78e20` · source `src/ms2/commonfiles/ms2filestring.h:34` · status partial

RTTI `CPackStreamVerBase` · TD `0x143a61670` · 1 RTTI vftables, 18 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_magic` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetHeaderSize` | - | `virtual unsigned int`<br>`GetHeaderSize() = 0` |
| 1 | own | `GetHeaderData` | - | `virtual void*`<br>`GetHeaderData() = 0` |
| 2 | own | `GetTableCompressedSize` | - | `virtual unsigned __int64`<br>`GetTableCompressedSize(`<br>`) = 0` |
| 3 | own | `GetTableEncodedSize` | - | `virtual unsigned __int64`<br>`GetTableEncodedSize() =`<br>`0` |
| 4 | own | `GetListSize` | - | `virtual unsigned __int64`<br>`GetListSize() = 0` |
| 5 | own | `GetListCompressedSize` | - | `virtual unsigned __int64`<br>`GetListCompressedSize(`<br>`) = 0` |
| 6 | own | `GetListEncodedSize` | - | `virtual unsigned __int64`<br>`GetListEncodedSize() =`<br>`0` |
| 7 | own | `GetFileCount` | - | `virtual unsigned int`<br>`GetFileCount() = 0` |
| 8 | own | `GetTableSize` | - | `virtual unsigned __int64`<br>`GetTableSize() = 0` |
| 9 | own | `SetMagic` | - | `virtual void SetMagic(`<br>`unsigned int magic) = 0` |
| 10 | own | `SetTableCompressedSize` | - | `virtual void`<br>`SetTableCompressedSize(`<br>`unsigned __int64 size) =`<br>`0` |
| 11 | own | `SetTableEncodedSize` | - | `virtual void`<br>`SetTableEncodedSize(`<br>`unsigned __int64 size) =`<br>`0` |
| 12 | own | `SetListSize` | - | `virtual void SetListSize(`<br>`unsigned __int64 size) =`<br>`0` |
| 13 | own | `SetListCompressedSize` | - | `virtual void`<br>`SetListCompressedSize(`<br>`unsigned __int64 size) =`<br>`0` |
| 14 | own | `SetListEncodedSize` | - | `virtual void`<br>`SetListEncodedSize(`<br>`unsigned __int64 size) =`<br>`0` |
| 15 | own | `SetFileCount` | - | `virtual void`<br>`SetFileCount(unsigned`<br>`int count) = 0` |
| 16 | own | `SetTableSize` | - | `virtual void`<br>`SetTableSize(unsigned`<br>`__int64 size) = 0` |

### Vftable `0x142d78e20` · subobject +0x0 · 18 slots

COL `0x143244530` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b77e0` | `CPackStreamVerBase::~CPackStreamVerBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 17 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CPackStreamVerBase@@6B@`

## CPCData

**class** · size 0x440 (pin) · bases `CPtred` (source) · vftable `0x142d82370` · source `src/ms2/commonfiles/pcdata.h:20` · status partial

RTTI `names` · TD `0x143a62308` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CPCData / CPCDataPack (RTTI names): the persisted record of a player character as it travels between the servers and the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `__int64` | `m_n20` |  |
| +0x28 | `CStringW` | `m_str28` |  |
| +0x30 | `short` | `m_n30` |  |
| +0x34 | `int` | `m_n34` |  |
| +0x38 | `int` | `m_n38` |  |
| +0x3c | `int` | `m_n3c` |  |
| +0x40 | `int` | `m_n40` |  |
| +0x44 | `int` | `m_n44` | (a byte on the wire) |
| +0x48 | `unsigned char` | `m_a48[0x118]` |  |
| +0x160 | `unsigned char` | `m_a160[0x118]` |  |
| +0x278 | `unsigned char` | `m_a278[0x118]` |  |
| +0x390 | `std::map<Unk_PcMapKey,`<br>`int>` | `m_map390` | (key goes out as a short) |
| +0x3a0 | `CString` | `m_str3a0` |  |
| +0x3a8 | `CStringW` | `m_str3a8` |  |
| +0x3b0 | `CStringW` | `m_str3b0` |  |
| +0x3b8 | `CStringW` | `m_str3b8` |  |
| +0x3c0 | `CStringW` | `m_str3c0` |  |
| +0x3c8 | `int` | `m_n3c8` |  |
| +0x3cc | `int` | `m_n3cc` |  |
| +0x3d0 | `int` | `m_n3d0` |  |
| +0x3d4 | `int` | `m_n3d4` |  |
| +0x3d8 | `ATL::CAtlArray<int>` | `m_arr3d8` |  |
| +0x3f8 | `int` | `m_n3f8` |  |
| +0x3fc | `int` | `m_n3fc` |  |
| +0x400 | `__int64` | `m_n400` |  |
| +0x408 | `int` | `m_n408` |  |
| +0x40c | `int` | `m_n40c` |  |
| +0x410 | `int` | `m_an410[2]` |  |
| +0x418 | `int` | `m_n418` | (a short on the wire) |
| +0x420 | `CStringW` | `m_str420` |  |
| +0x428 | `CStringW` | `m_str428` |  |
| +0x430 | `__int64` | `m_n430` |  |
| +0x438 | `__int64` | `m_n438` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPCData` | `0x1407209c0` | `virtual ~CPCData() = default` |

### Vftable `0x142d82370` · subobject +0x0 · 1 slots

COL `0x143246818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140720b00` | `CPCData::~CPCData` | yes |

Vftable symbol(s): `??_7CPCData@@6B@`

## CPCDataPack

**class** · size 0xf0 (pin) · bases `CPtred` (source) · vftable `0x142d82380` · source `src/ms2/commonfiles/pcdata.h:72` · status partial

RTTI `names` · TD `0x143a62328` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CPCData / CPCDataPack (RTTI names): the persisted record of a player character as it travels between the servers and the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` | (not set by the ctor) |
| +0x20 | `__int64` | `m_n20` |  |
| +0x28 | `__int64` | `m_n28` |  |
| +0x30 | `CByteBuffer` | `m_bufRecord` |  |
| +0x70 | `CByteBuffer` | `m_bufItems` |  |
| +0xb0 | `CByteBuffer` | `m_bufExtra` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPCDataPack` | `0x14071f510` | `virtual ~CPCDataPack()` |

### Vftable `0x142d82380` · subobject +0x0 · 1 slots

COL `0x143246898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140720b40` | `CPCDataPack::~CPCDataPack` | yes |

Vftable symbol(s): `??_7CPCDataPack@@6B@`

## CPetCollectTable

**class** · size 0x38 (pin) · vftable `0x142d82808` · source `src/ms2/commonfiles/petgroupinfo.h:77` · status partial

RTTI `CPetCollectTable` · TD `0x143a62378` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CPetCollectTable, 0x38 bytes.

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<DWORD, int>` | `m_petGroups` |  |
| +0x18 | `std::map<int, std::vector<unsigned> >` | `m_groupPets` |  |
| +0x28 | `std::map<int, PetGroupInfoPtr>` | `m_groups` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPetCollectTable` | `0x140721130` | `virtual`<br>`~CPetCollectTable()` |

### Vftable `0x142d82808` · subobject +0x0 · 1 slots

COL `0x143246998` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140725970` | `CPetCollectTable::~CPetCollectTable` | yes |

Vftable symbol(s): `??_7CPetCollectTable@@6B@`

## CPortalData

**class** · size 0x120 (pin) · bases `CPtred` (source) · vftable `0x142d83640` · source `src/ms2/commonfiles/portaldata.h:20` · status full

RTTI `names` · TD `0x143a62560` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CPortalData / CPortalHistoryData (RTTI names). Field names inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_PDVec3 m_18,` | `m_24` |  |
| - | `int m_30, m_34, m_38, m_3c, m_40, m_44, m_48,` | `m_4c` |  |
| - | `__int64` | `m_50` |  |
| - | `Unk_PDVec3 m_58,` | `m_64` |  |
| - | `float` | `m_70` |  |
| - | `int` | `m_74` |  |
| - | `CString` | `m_78` |  |
| - | `int m_80, m_84, m_88,` | `m_8c` |  |
| - | `__int64` | `m_90` |  |
| - | `int m_98, m_9c, m_a0, m_a4, m_a8, m_ac, m_b0,` | `m_b4` |  |
| - | `CStringW m_b8,` | `m_c0` |  |
| - | `unsigned char` | `m_c8` |  |
| - | `unsigned char` | `m_c9` |  |
| - | `short` | `m_ca` |  |
| - | `int` | `m_cc` |  |
| - | `CStringW m_d0,` | `m_d8` |  |
| - | `QuestMask` | `m_e0` |  |

### Vftable `0x142d83640` · subobject +0x0 · 1 slots

COL `0x143246fa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407300a0` | `CPortalData::~CPortalData` | - |

Vftable symbol(s): `??_7CPortalData@@6B@`

## CPortalHistoryData

**class** · size 0x140 (pin) · bases `CPtred` (source) · vftable `0x142d83650` · source `src/ms2/commonfiles/portaldata.h:41` · status full

RTTI `names` · TD `0x143a62588` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CPortalData / CPortalHistoryData (RTTI names). Field names inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CPortalData` | `m_data` |  |
| - | `__int64` | `m_138` |  |

### Vftable `0x142d83650` · subobject +0x0 · 1 slots

COL `0x143247028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407300e0` | `CPortalHistoryData::~CPortalHistoryData` | - |

Vftable symbol(s): `??_7CPortalHistoryData@@6B@`

## CPortalTable

**class** · size 0x28 (pin) · bases `TSingleton<CPortalTable>` (source) · vftable `0x142d83cf0` · source `src/ms2/commonfiles/portaltable.h:43` · status partial

RTTI `CPortalTable` · TD `0x143a625e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CPortalTable, 0x28 bytes; vftable 0x142d83cf0 (+ TSingleton at 0x142d83ce0). Keys are

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CPortalTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `NameMap` | `m_names` |  |
| +0x18 | `TargetMap` | `m_targets` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPortalTable` | `0x140730180` | `virtual ~CPortalTable()` |

### Vftable `0x142d83cf0` · subobject +0x0 · 1 slots

COL `0x143247128` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140735b00` | `CPortalTable::~CPortalTable` | yes |

Vftable symbol(s): `??_7CPortalTable@@6B@`

## CPriceTable

**class** · size 0xc8 (pin) · bases `CCacheData`, `TSingleton<CPriceTable>`, `CValidData<CPriceTable>` (source) · vftable `0x142d83fe0` (base subobject) · source `src/ms2/commonfiles/pricetable.h:34` · status full

RTTI `name` · TD `0x143a62648` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, rtti-vftables

> // pricetable.h - CPriceTable (RTTI name, 0xc8 bytes): the shop price tables read from Table/shop_Maid.xml and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `TSingleton<class`<br>`CPriceTable>` | 40 | -1 | 0 | 0 | 64 | yes |
| 4 | `CValidData<class`<br>`CPriceTable>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `SalaryMap` | `m_salaries` | maid id -> salary |
| +0x80 | `HousingMap` | `m_housing` | item id -> housing price |

### Vftable `0x142d83fe0` · subobject +0x0 · 1 slots

COL `0x143247220` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407397f0` | `CPriceTable::~CPriceTable` | - |

### Vftable `0x142d83ff0` · subobject +0x28 · 1 slots

COL `0x1432473a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140739750` | `CPriceTable::~CPriceTable` | - |

### Vftable `0x142d84000` · subobject +0x30 · 1 slots

COL `0x1432473d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14073975c` | `CPriceTable::~CPriceTable` | - |

Vftable symbol(s): `??_7CPriceTable@@6BCCacheData@@@`, `??_7CPriceTable@@6B?$TSingleton@VCPriceTable@@@@@`, `??_7CPriceTable@@6B?$CValidData@VCPriceTable@@@@@`

## CPvPInfo

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d84750` · source `src/ms2/commonfiles/pvpinfo.h:13` · status partial

RTTI `CPvPInfo` · TD `0x143a62750` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // pvpinfo.h - CPvPInfo (RTTI .?AVCPvPInfo@@, CPtred, 0x3c bytes): the pvp state a player carries (kind of pvp mode, the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPoint` |  |
| +0x1c | `int` | `m_nTeam` |  |
| +0x20 | `int` | `m_nUnk20` | (-1) |
| +0x24 | `int` | `m_nKill` |  |
| +0x28 | `int` | `m_nWin` |  |
| +0x2c | `int` | `m_nLose` |  |
| +0x30 | `int` | `m_nMode` |  |
| +0x34 | `int` | `m_nUnk34` |  |
| +0x38 | `int` | `m_nStartTime` | match clock (0 = not started) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPvPInfo` | `0x1407434d0` | `virtual ~CPvPInfo()` |

### Vftable `0x142d84750` · subobject +0x0 · 1 slots

COL `0x143247548` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407441b0` | `CPvPInfo::~CPvPInfo` | yes |

Vftable symbol(s): `??_7CPvPInfo@@6B@`

## CQuestMaskTable

**class** · size 0x98 (pin) · bases `TSingleton<CQuestMaskTable>` (source) · vftable `0x142d87ad8` · source `src/ms2/commonfiles/questmasktable.h:81` · status partial

RTTI `CQuestMaskTable` · TD `0x143a62900` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // questmasktable.h - CQuestMaskTable (commonfiles\questmasktable.cpp, RTTI .?AVCQuestMaskTable@@, 0x98 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CQuestMaskTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `Unk_QmFieldMap` | `m_npcMasks` |  |
| +0x50 | `Unk_QmFieldMap` | `m_portalMasks` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestMaskTable` | `0x140764980` | `virtual ~CQuestMaskTable(`<br>`)` |

### Vftable `0x142d87ad8` · subobject +0x0 · 1 slots

COL `0x143247a10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140765e10` | `CQuestMaskTable::~CQuestMaskTable` | yes |

Vftable symbol(s): `??_7CQuestMaskTable@@6B@`

## CRankingArenaDataTable

**class** · size 0x1d0 (pin) · bases `TSingleton<CRankingArenaDataTable>`, `CValidData<CRankingArenaDataTable>` (source) · vftable `0x142d87d80` (base subobject) · source `src/ms2/commonfiles/rankugcmarketbuy.h:64` · status partial

RTTI `CRankingArenaDataTable` · TD `0x143a62a20` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CRankingArenaDataTable, 0x1d0 bytes: TSingleton at +0, CValidData at +8; the grades 1..7 (0 is unused).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CRankingArenaDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CRankingArenaDataTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab0e58 |
| +0x10 | `RankingArenaData` | `m_aGrades[8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRankingArenaDataTable` | `0x140768c10` | `virtual`<br>`~CRankingArenaDataTable(`<br>`)` |

### Vftable `0x142d87d80` · subobject +0x0 · 1 slots

COL `0x143247c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140769260` | `CRankingArenaDataTable::`<br>`~CRankingArenaDataTable` | yes |

### Vftable `0x142d87d90` · subobject +0x8 · 1 slots

COL `0x143247dd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407691c8` | `CRankingArenaDataTable::`<br>`~CRankingArenaDataTable` | yes |

Vftable symbol(s): `??_7CRankingArenaDataTable@@6B?$TSingleton@VCRankingArenaDataTable@@@@@`, `??_7CRankingArenaDataTable@@6B?$CValidData@VCRankingArenaDataTable@@@@@`

## CRankUgcMarketBuy

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d87bf0` · source `src/ms2/commonfiles/rankugcmarketbuy.h:21` · status partial

RTTI `CRankUgcMarketBuy` · TD `0x143a629f8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI CRankUgcMarketBuy, 0x48 bytes. The wire format is the field order of Write / Read.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nId` |  |
| +0x20 | `CStringW` | `m_strName` |  |
| +0x28 | `CString` | `m_strText` |  |
| +0x30 | `int` | `m_nFlag` | (one byte on the wire) |
| - | `int` | `m_pad_34` |  |
| +0x38 | `__int64` | `m_nValue` |  |
| +0x40 | `int` | `m_nCount` |  |
| - | `int` | `m_pad_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRankUgcMarketBuy` | `0x140768700` | `virtual`<br>`~CRankUgcMarketBuy()` |

### Vftable `0x142d87bf0` · subobject +0x0 · 1 slots

COL `0x143247b88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140768a80` | `CRankUgcMarketBuy::~CRankUgcMarketBuy` | yes |

Vftable symbol(s): `??_7CRankUgcMarketBuy@@6B@`

## CRankViewer

**class** · size 0x78 (pin) · bases `TSingleton<CRankViewer>` (source) · vftable `0x142d87e50` · source `src/ms2/commonfiles/rankugcmarketbuy.h:84` · status partial

RTTI `CRankViewer` · TD `0x143a62af8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CRankViewer, 0x78 bytes: the two ranking lists (kind 0 and 1 of the ranking packet) behind a lock.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CRankViewer>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `ATL::CAtlArray<MS2Ptr<CRankUgcMarketBuy> >` | `m_aKind0` |  |
| +0x58 | `ATL::CAtlArray<MS2Ptr<CRankUgcMarketBuy> >` | `m_aKind1` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRankViewer` | - | `virtual ~CRankViewer()` |

### Vftable `0x142d87e50` · subobject +0x0 · 1 slots

COL `0x143247e50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140769a50` | `CRankViewer::~CRankViewer` | yes |

Vftable symbol(s): `??_7CRankViewer@@6B@`

## CReactorDataTable

**class** · size 0x110 (scan) · bases `TSingleton<CReactorDataTable>`, `CValidData<ReactorData>` (source) · vftable `0x142f1e5c8` (base subobject) · source `src/ms2/commonfiles/reactordata.h:105` · status partial

RTTI `CReactorDataTable` · TD `0x143a8be48` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CReactorDataTable: TSingleton at +0, CValidData at +8. Its ctor/dtor are outside this unit's range.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CReactorDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<struct`<br>`ReactorData>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `CStringA` | `m_strReactorXml` | Table/reactor.xml |
| +0x18 | `CStringA` | `m_strStateXml` | Table/reactorState.xml |
| +0x20 | `CacheList` | `m_cacheFiles` |  |
| +0x50 | `CLockCriticalSection` | `m_lock` |  |
| +0x80 | `DataMap` | `m_reactors` |  |
| +0xc8 | `StateMap` | `m_states` |  |

### Vftable `0x142f1e5c8` · subobject +0x0 · 1 slots

COL `0x14329d208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498920` | `CReactorDataTable::~CReactorDataTable` | - |

### Vftable `0x142f1e5d8` · subobject +0x8 · 1 slots

COL `0x14329d358` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498324` | `CReactorDataTable::~CReactorDataTable` | - |

Vftable symbol(s): `??_7CReactorDataTable@@6B?$TSingleton@VCReactorDataTable@@@@@`, `??_7CReactorDataTable@@6B?$CValidData@VReactorData@@@@@`

## CRearrangeCrypter

**class** · size unknown · bases `IBufferCrypter` (source) · vftable `0x142cee4a0` · source `src/ms2/commonfiles/buffercryptmanager.h:53` · status partial

RTTI `CRearrangeCrypter` · TD `0x143a54738` · 1 RTTI vftables, 3 slots · flags: size-unknown, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IBufferCrypter` | 0 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x142cee4a0` · subobject +0x0 · 3 slots

COL `0x143226e60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401cd910` | `CRearrangeCrypter::Init` | - |
| 1 | `0x1401cd920` | `CRearrangeCrypter::Encrypt` | - |
| 2 | `0x1401cd9b0` | `CRearrangeCrypter::Decrypt` | - |

Vftable symbol(s): `??_7CRearrangeCrypter@@6B@`

## CRegionSpawnProb

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d7b8f8` · source `src/ms2/commonfiles/npcdata.h:343` · status partial

RTTI `CRegionSpawnProb` · TD `0x143a61ac0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_BmPtr<`<br>`CNpcRegionSpawnData>` | `m_pSpawn` |  |
| +0x28 | `float` | `m_fRate` | share of the total weight |
| +0x2c | `float` | `m_fWeight` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRegionSpawnProb` | `0x1406d5620` | `virtual`<br>`~CRegionSpawnProb() =`<br>`default` |

### Vftable `0x142d7b8f8` · subobject +0x0 · 1 slots

COL `0x1432451c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406d6370` | `CRegionSpawnProb::~CRegionSpawnProb` | yes |

Vftable symbol(s): `??_7CRegionSpawnProb@@6B@`

## CRegionSpawnResult

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d7b908` · source `src/ms2/commonfiles/npcdata.h:356` · status partial

RTTI `CRegionSpawnResult` · TD `0x143a61ae8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strTag` |  |
| +0x20 | `int` | `m_nMaxDifficulty` |  |
| +0x24 | `int` | `m_nMinDifficulty` |  |
| +0x28 | `ATL::CAtlArray<MS2Ptr<`<br>`CRegionSpawnProb> >` | `m_aProb` |  |
| +0x48 | `int` | `m_nUnused` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRegionSpawnResult` | `0x1406d5650` | `virtual`<br>`~CRegionSpawnResult()` |

### Vftable `0x142d7b908` · subobject +0x0 · 1 slots

COL `0x143245248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406d63b0` | `CRegionSpawnResult::~CRegionSpawnResult` | yes |

Vftable symbol(s): `??_7CRegionSpawnResult@@6B@`

## CSearchGuildJoin

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d52978` · source `src/ms2/commonfiles/guilddef_1.h:178` · status partial

RTTI `CSearchGuildJoin` · TD `0x143a5c558` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `f18` |  |
| - | `CStringW` | `f20` |  |
| - | `CString` | `f28` |  |
| - | `Unk_IntTriple` | `f38` |  |
| - | `int` | `f44` |  |
| - | `CStringW` | `f58` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSearchGuildJoin` | - | `virtual ~CSearchGuildJoin()` |

### Vftable `0x142d52978` · subobject +0x0 · 1 slots

COL `0x1432395a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2f10` | `Unk_Sdd_2f10` | - |

Vftable symbol(s): `??_7CSearchGuildJoin@@6B@`

## CSeasonContentsName

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d8bbe8` · source `src/ms2/commonfiles/seasondatatable.h:94` · status partial

RTTI `CSeasonContentsName` · TD `0x143a63628` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CRBMap<int,`<br>`TPtrValue<Names> >` | `m_data` | contents id -> (season -><br>name) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSeasonContentsName` | `0x140791500` | `virtual`<br>`~CSeasonContentsName(`<br>`)` |

### Vftable `0x142d8bbe8` · subobject +0x0 · 1 slots

COL `0x143249df0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407981b0` | `CSeasonContentsName::~CSeasonContentsName` | yes |

Vftable symbol(s): `??_7CSeasonContentsName@@6B@`

## CSeasonData

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142d8bba8` · source `src/ms2/commonfiles/seasondatatable.h:21` · status partial

RTTI `CSeasonData` · TD `0x143a63580` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `SeasonRankType` | `m_type` |  |
| +0x1c | `int` | `m_nSeasonID` | "id" |
| +0x20 | `CStringW` | `m_strDisplayName` | from the name table |
| +0x28 | `CStringW` | `m_strSeasonName` | "seasonName" |
| +0x30 | `CMsTime` | `m_start` | "eventStart" |
| +0x40 | `CMsTime` | `m_end` | "eventEnd" |
| +0x50 | `int` | `m_grades[7]` | "grade1".."grade7" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSeasonData` | `0x140790cf0` | `virtual ~CSeasonData()` |

### Vftable `0x142d8bba8` · subobject +0x0 · 1 slots

COL `0x143249bf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407981f0` | `CSeasonData::~CSeasonData` | yes |

Vftable symbol(s): `??_7CSeasonData@@6B@`

## CSeasonDataCurrent

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d8bbb8` · source `src/ms2/commonfiles/seasondatatable.h:39` · status partial

RTTI `CSeasonDataCurrent` · TD `0x143a635a8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CSeasonData>` | `m_spData` |  |
| +0x28 | `POSITION` | `m_position` | position of m_spData in the<br>season list |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSeasonDataCurrent` | `0x140790e10` | `virtual`<br>`~CSeasonDataCurrent()` |

### Vftable `0x142d8bbb8` · subobject +0x0 · 1 slots

COL `0x143249c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140798230` | `CSeasonDataCurrent::~CSeasonDataCurrent` | yes |

Vftable symbol(s): `??_7CSeasonDataCurrent@@6B@`

## CSeasonDataTable

**class** · size 0x148 (pin) · bases `TSingleton<CSeasonDataTable>` (source) · vftable `0x142d8bc08` · source `src/ms2/commonfiles/seasondatatable.h:108` · status partial

RTTI `CSeasonDataTable` · TD `0x143a63658` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CSeasonDataTable, 0x148 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSeasonDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CRBMap<`<br>`SeasonRankType,`<br>`TPtrValue<Seasons> >` | `m_seasons` | per category: season id<br>-> season |
| +0x38 | `std::map<`<br>`SeasonRankType,`<br>`CStringA>` | `m_typeNames` | category -> xml name |
| +0x48 | `CLockCriticalSection` | `m_lock` |  |
| +0x78 | `ATL::CRBMap<`<br>`SeasonRankType, MS2Ptr<`<br>`CSeasonDataCurrent> >` | `m_currents` |  |
| +0xa8 | `ATL::CRBMap<`<br>`SeasonRankType,`<br>`POSITION>` | `m_positions` | last position per<br>category |
| +0xd8 | `__int64` | `m_nLastUpdate` |  |
| +0xe0 | `ATL::CRBMap<`<br>`SeasonRankType, MS2Ptr<`<br>`CSeasonContentsName> >` | `m_names` |  |
| +0x110 | `int` | `m_bInitialized` |  |
| +0x118 | `ATL::CRBMap<`<br>`SeasonRankType,`<br>`TPtrValue<Rewards> >` | `m_rewards` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSeasonDataTable` | `0x140791a10` | `virtual`<br>`~CSeasonDataTable()` |

### Vftable `0x142d8bc08` · subobject +0x0 · 1 slots

COL `0x143249e70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140798270` | `CSeasonDataTable::~CSeasonDataTable` | yes |

Vftable symbol(s): `??_7CSeasonDataTable@@6B@`

*Other unit-local views:* `src/ms2/placeholder/cseasondatatable.h:10`

## CSeasonReward

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d8bbd8` · source `src/ms2/commonfiles/seasondatatable.h:74` · status partial

RTTI `CSeasonReward` · TD `0x143a63600` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nID` |  |
| +0x1c | `int` | `m_nType` |  |
| +0x20 | `CMsTime` | `m_time` |  |
| +0x30 | `ATL::CRBMap<int, MS2Ptr<`<br>`CSeasonRewardData> >` | `m_data` | key = category * 1000000 +<br>value |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSeasonReward` | `0x140791100` | `virtual ~CSeasonReward()` |

### Vftable `0x142d8bbd8` · subobject +0x0 · 1 slots

COL `0x143249d70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407982b0` | `CSeasonReward::~CSeasonReward` | yes |

Vftable symbol(s): `??_7CSeasonReward@@6B@`

## CSeasonRewardData

**class** · size 0xa8 (pin) · bases `CPtred` (source) · vftable `0x142d8bbc8` · source `src/ms2/commonfiles/seasondatatable.h:51` · status partial

RTTI `CSeasonRewardData` · TD `0x143a635d8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nRewardID` | "rewardID" |
| +0x1c | `int` | `m_nRankType` | "rankType" |
| +0x20 | `int` | `m_nRewardType` | "rewardType" |
| +0x24 | `int` | `m_nValue` | "value" |
| +0x28 | `CMsTime` | `m_startDate` | "startdate" |
| +0x38 | `CStringW` | `m_strMailSender` | "systemMailSender" |
| +0x40 | `CStringW` | `m_strMailSubject` | "systemMailSubject" |
| +0x48 | `CStringW` | `m_strMailContent` | "systemMailContent" |
| +0x50 | `__int64` | `m_nRewardMeso` | "rewardMeso" |
| +0x58 | `unsigned` | `m_nItemID[5]` | "rewardItemID1.." |
| +0x6c | `int` | `m_nItemRank[5]` |  |
| +0x80 | `int` | `m_nItemCount[5]` |  |
| +0x94 | `int` | `m_nItemDuration[5]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSeasonRewardData` | `0x140791000` | `virtual`<br>`~CSeasonRewardData()` |

### Vftable `0x142d8bbc8` · subobject +0x0 · 1 slots

COL `0x143249cf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407982f0` | `CSeasonRewardData::~CSeasonRewardData` | yes |

Vftable symbol(s): `??_7CSeasonRewardData@@6B@`

## CSEReduceSkillGroupCooltime

**class** · size 0x18 (pin) · bases `CSpecialEffectFunction` (source) · vftable `0x142d96ab8` · source `src/ms2/commonfiles/specialeffectfunctionmanager.h:23` · status full

RTTI `CSEReduceSkillGroupCooltime` · TD `0x143a65b98` · 1 RTTI vftables, 2 slots · 2 recovered slots · flags: no-fields, rtti-vftables

> // RTTI CSEReduceSkillGroupCooltime, vftable 0x142f62e30-ish (own vftable, 2 slots).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSpecialEffectFunction` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1408275a0` | `virtual bool vfunc_1(`<br>`CSpecialEffectCtx* pCtx)` |

### Vftable `0x142d96ab8` · subobject +0x0 · 2 slots

COL `0x14324cb50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140827fe0` | `CSEReduceSkillGroupCooltime::`<br>`~CSEReduceSkillGroupCooltime` | - |
| 1 | `0x1408275a0` | `CSEReduceSkillGroupCooltime::vfunc_1` | yes |

Vftable symbol(s): `??_7CSEReduceSkillGroupCooltime@@6B@`

## CShopCategoryTable

**class** · size 0xa0 (pin) · bases `TSingleton<CShopCategoryTable>`, `CValidData<CShopCategoryTable>`, `CCacheData` (source) · vftable `0x142d8e750` (base subobject) · source `src/ms2/commonfiles/shopcategorytable.h:20` · status full

RTTI `struct` · TD `0x143a64170` · 3 RTTI vftables, 3 slots · 3 recovered slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // One shop tab (RTTI struct CShopCategoryTable::TabInfo, 3 slots: dtor, Load, Write), 0x78 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CShopCategoryTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CShopCategoryTable>` | 8 | -1 | 0 | 0 | 77 | yes |
| 3 | `CCacheData` | 16 | -1 | 0 | 1 | 64 | yes |
| 4 | `CPtred` | 16 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab0fe8 |
| +0x38 | `TabMap` | `m_tabs` | category id -> its tabs |
| +0x80 | `ATL::CAtlArray<MS2Ptr<`<br>`CCacheData> >` | `m_caches` | the xml files |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CShopCategoryTable` | `0x1407caad0` | `virtual`<br>`~CShopCategoryTable()` |

### Vftable `0x142d8e750` · subobject +0x0 · 1 slots

COL `0x14324aac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407cc550` | `CShopCategoryTable::~CShopCategoryTable` | yes |

### Vftable `0x142d8e760` · subobject +0x8 · 1 slots

COL `0x14324ac28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407cc3f0` | `CShopCategoryTable::~CShopCategoryTable` | yes |

### Vftable `0x142d8e770` · subobject +0x10 · 1 slots

COL `0x14324ac50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407cc3fc` | `CShopCategoryTable::~CShopCategoryTable` | yes |

Vftable symbol(s): `??_7CShopCategoryTable@@6B?$TSingleton@VCShopCategoryTable@@@@@`, `??_7CShopCategoryTable@@6B?$CValidData@VCShopCategoryTable@@@@@`, `??_7CShopCategoryTable@@6BCCacheData@@@`

*Nested types:* `TabInfo`, `SortTabInfo`

## CSkillBookTreeTabConfig

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142d15af0` · source `src/ms2/commonfiles/skillconfig.h:26` · status full

RTTI `CSkillBookTreeTabConfig` · TD `0x143a555e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nId` | generated from the server<br>time |
| +0x20 | `CStringW` | `m_strName` |  |
| +0x28 | `ATL::CAtlMap<unsigned,`<br>`unsigned>` | `m_slots` |  |

### Vftable `0x142d15af0` · subobject +0x0 · 1 slots

COL `0x1432295c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fdf0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CSkillBookTreeTabConfig@@6B@`

## CSkillCompactControlConfig

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d15ae0` · source `src/ms2/commonfiles/skillconfig.h:14` · status full

RTTI `CSkillCompactControlConfig` · TD `0x143a555b0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // skillconfig.h - the player's saved skill window layouts: CSkillCompactControlConfig (RTTI .?AVCSkillCompactControlConfig@@, ctor

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `std::set<unsigned>` | `m_skills` |  |
| +0x30 | `__int64` | `m_30` |  |

### Vftable `0x142d15ae0` · subobject +0x0 · 1 slots

COL `0x143229548` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fe30` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CSkillCompactControlConfig@@6B@`

## CSkillCompactControlTable

**class** · size 0x10 (pin) · bases `TSingleton<CSkillCompactControlTable>`, `CValidData<CSkillCompactControlTable>` (source) · vftable `0x142e38ee8` (base subobject) · source `src/ms2/commonfiles/skillcompactcontroltable.h:61` · status partial

RTTI `CSkillCompactControlTable` · TD `0x143a77f88` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CSkillCompactControlTable, 0x10 bytes: TSingleton at +0, CValidData at +8. A TSingleton that CGameApp::InitInstance

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSkillCompactControlTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CSkillCompactControlTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSkillCompactControlTable` | `0x140dca7b0` | `virtual`<br>`~CSkillCompactControlTable(`<br>`)` |

### Vftable `0x142e38ee8` · subobject +0x0 · 1 slots

COL `0x143274368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dcbb70` | `CSkillCompactControlTable::`<br>`~CSkillCompactControlTable` | yes |

### Vftable `0x142e38ef8` · subobject +0x8 · 1 slots

COL `0x1432744b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dcb9a0` | `CSkillCompactControlTable::`<br>`~CSkillCompactControlTable` | yes |

Vftable symbol(s): `??_7CSkillCompactControlTable@@6B?$TSingleton@VCSkillCompactControlTable@@@@@`, `??_7CSkillCompactControlTable@@6B?$CValidData@VCSkillCompactControlTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/cskillcompactcontroltable.h:11`

## CSoundDataEntry

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/sounddatatable.h:14` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `nType` | +0 section: 0 eventSound, 1 programmerSound, 2<br>triggerVoiceSound |
| - | `CString` | `strName` | +8 "id" |
| +0x10 | `int` | `nLengthMs` | "lengthms" |

## CSoundDataTable

**class** · size 0x40 (pin) · bases `TSingleton<CSoundDataTable>` (source) · vftable `0x142d95d80` · source `src/ms2/commonfiles/sounddatatable.h:23` · status partial

RTTI `CSoundDataTable` · TD `0x143a659a8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI CSoundDataTable, 0x40 bytes; vftable 0x142d95d80 (+ TSingleton at 0x142d95d70). Keys are the sound ids.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSoundDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_strPath` | +8 |
| +0x10 | `SoundMap` | `m_eventSounds` |  |
| +0x20 | `SoundMap` | `m_programmerSounds` |  |
| +0x30 | `SoundMap` | `m_triggerVoiceSounds` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSoundDataTable` | `0x140817ad0` | `virtual ~CSoundDataTable(`<br>`)` |

### Vftable `0x142d95d80` · subobject +0x0 · 1 slots

COL `0x14324c7e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14081b250` | `CSoundDataTable::~CSoundDataTable` | yes |

Vftable symbol(s): `??_7CSoundDataTable@@6B@`

## CSpawnNpcGuaranteeInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d7f1e0` · source `src/ms2/commonfiles/fieldmetatable.h:143` · status full

RTTI `CSpawnNpcGuaranteeInfo` · TD `0x143a61f98` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nFieldId` |  |
| +0x1c | `int` | `m_nNpcId` |  |
| +0x20 | `CMsTime` | `m_time` |  |

### Vftable `0x142d7f1e0` · subobject +0x0 · 1 slots

COL `0x143245cb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406ffa20` | `CSpawnNpcGuaranteeInfo::`<br>`~CSpawnNpcGuaranteeInfo` | - |

Vftable symbol(s): `??_7CSpawnNpcGuaranteeInfo@@6B@`

## CSpecialEffectFunction

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142d96aa0` · source `src/ms2/commonfiles/specialeffectfunctionmanager.h:14` · status partial

RTTI `CSpecialEffectFunction` · TD `0x143a65ae8` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

> // One effect function. RTTI CSpecialEffectFunction, 0x18 bytes (CPtred only), vftable 0x142d96aa0.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140827580` | `virtual bool vfunc_1(`<br>`CSpecialEffectCtx* pCtx)` |

### Vftable `0x142d96aa0` · subobject +0x0 · 2 slots

COL `0x14324c9d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140828020` | `CSpecialEffectFunction::`<br>`~CSpecialEffectFunction` | - |
| 1 | `0x140827580` | `CSpecialEffectFunction::vfunc_1` | yes |

Vftable symbol(s): `??_7CSpecialEffectFunction@@6B@`

## CSpecialEffectFunctionManager

**class** · size 0x50 (pin) · bases `TSingleton<CSpecialEffectFunctionManager>` (source) · vftable `0x142d96a90` · source `src/ms2/commonfiles/specialeffectfunctionmanager.h:31` · status partial

RTTI `name` · TD `0x143a65b18` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // specialeffectfunctionmanager.h - CSpecialEffectFunctionManager (RTTI name): the registry of special effect functions.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSpecialEffectFunctionManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `Map` | `m_map` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSpecialEffectFunctionManager` | `0x140827910` | `virtual`<br>`~CSpecialEffectFunctionManager(`<br>`)` |

### Vftable `0x142d96a90` · subobject +0x0 · 1 slots

COL `0x14324ca58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140828060` | `CSpecialEffectFunctionManager::`<br>`~CSpecialEffectFunctionManager` | yes |

Vftable symbol(s): `??_7CSpecialEffectFunctionManager@@6B@`

## CStopWatch

**class** · size 0x20 (pin) · vftable `0x142d9b8d0` · source `src/ms2/commonfiles/timeutil.h:26` · status partial

RTTI `CStopWatch` · TD `0x143a663a0` · 1 RTTI vftables, 2 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // Class names CStopWatch / CStopWatchEx come from RTTI; every other name is invented (Unk_*, descriptive free functions).

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_start` |  |
| +0x10 | `CString` | `m_name` |  |
| +0x18 | `int` | `m_logOnExit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStopWatch` | - | `virtual ~CStopWatch()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(const char*`<br>`format, ...)` |

### Vftable `0x142d9b8d0` · subobject +0x0 · 2 slots

COL `0x14324ddf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14086d1a0` | `CStopWatch::~CStopWatch` | yes |
| 1 | `0x1408696a0` | `CStopWatch::vfunc_1` | yes |

Vftable symbol(s): `??_7CStopWatch@@6B@`

## CStopWatchEx

**class** · size 0x60 (pin) · bases `CStopWatch` (source) · vftable `0x142d9b8e8` · source `src/ms2/commonfiles/timeutil.h:45` · status partial

RTTI `CStopWatchEx` · TD `0x143a663c8` · 1 RTTI vftables, 2 slots · flags: assumed-names, rtti-vftables

> // Class names CStopWatch / CStopWatchEx come from RTTI; every other name is invented (Unk_*, descriptive free functions).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CStopWatch` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CString` | `m_message` |  |
| +0x28 | `CLockCriticalSection` | `m_lock` |  |
| +0x58 | `Unk_StopWatchCallback*` | `m_callback` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStopWatchEx` | - | `virtual ~CStopWatchEx()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(const char*`<br>`format, ...)` |

### Vftable `0x142d9b8e8` · subobject +0x0 · 2 slots

COL `0x14324de70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14086d1e0` | `CStopWatchEx::~CStopWatchEx` | yes |
| 1 | `0x1408698c0` | `CStopWatchEx::vfunc_1` | yes |

Vftable symbol(s): `??_7CStopWatchEx@@6B@`

## CStringToStringMap

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/md5checksum.cpp:118` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CAtlMap<CString, CString>` | `m_map` |  |

## CSystemMailContent

**class** · size 0x50 (pin) · bases `CCacheData`, `CValidData<CSystemMailContent>` (source) · vftable `0x142d99f28` (base subobject) · source `src/ms2/commonfiles/systemmailcontent.h:12` · status partial

RTTI `CSystemMailContent` · TD `0x143a65fb8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // systemmailcontent.h - CSystemMailContent (RTTI .?AVCSystemMailContent@@, 0x50 bytes): one <mail> row of the system mail

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CSystemMailContent>` | 48 | -1 | 0 | 0 | 64 | - |
| 2 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CSystemMailContent>` | 40 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x30 | `int` | `m_nId` | "id" |
| +0x38 | `CStringW` | `m_strSender` | "sender" |
| +0x40 | `CStringW` | `m_strSubject` | "subject" |
| +0x48 | `CStringW` | `m_strContent` | "content" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSystemMailContent` | `0x1408516c0` | `virtual`<br>`~CSystemMailContent()` |

### Vftable `0x142d99f28` · subobject +0x0 · 1 slots

COL `0x14324d4d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408523a0` | `CSystemMailContent::~CSystemMailContent` | yes |

### Vftable `0x142d99f38` · subobject +0x28 · 1 slots

COL `0x14324d660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140852310` | `CSystemMailContent::~CSystemMailContent` | yes |

Vftable symbol(s): `??_7CSystemMailContent@@6BCCacheData@@@`, `??_7CSystemMailContent@@6B?$CValidData@VCSystemMailContent@@@@@`

## CTableCrypter

**class** · size unknown · bases `IBufferCrypter` (source) · vftable `0x142cee480` · source `src/ms2/commonfiles/buffercryptmanager.h:39` · status partial

RTTI `CTableCrypter` · TD `0x143a54710` · 1 RTTI vftables, 3 slots · flags: size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IBufferCrypter` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `BYTE*` | `m_pEncryptTable` | , new BYTE[256], shuffled 0..255 |
| +0x10 | `BYTE*` | `m_pDecryptTable` | , new BYTE[256], inverse permutation |

### Vftable `0x142cee480` · subobject +0x0 · 3 slots

COL `0x143226de0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401cd6b0` | `CTableCrypter::Init` | - |
| 1 | `0x1401cd7d0` | `CTableCrypter::Encrypt` | - |
| 2 | `0x1401cd840` | `CTableCrypter::Decrypt` | - |

Vftable symbol(s): `??_7CTableCrypter@@6B@`

## CTailEffectDataTable

**class** · size 0x78 (pin) · bases `TSingleton<CTailEffectDataTable>` (source) · vftable `0x142d9a0f8` · source `src/ms2/commonfiles/taileffectdatatable.h:31` · status partial

RTTI `CTailEffectDataTable` · TD `0x143a66090` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CTailEffectDataTable, 0x78 bytes (TSingleton at +0).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CTailEffectDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `DataMap` | `m_map` |  |
| +0x50 | `CCacheData` | `m_cache` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTailEffectDataTable` | `0x140853430` | `virtual`<br>`~CTailEffectDataTable(`<br>`)` |

### Vftable `0x142d9a0f8` · subobject +0x0 · 1 slots

COL `0x14324d730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140853cf0` | `CTailEffectDataTable::~CTailEffectDataTable` | yes |

Vftable symbol(s): `??_7CTailEffectDataTable@@6B@`

## CTalkScript

**class** · size 0x90 (pin) · bases `CPtred`, `CValidData<CTalkScript>` (source) · vftable `0x142d9aa38` (base subobject) · source `src/ms2/commonfiles/talkscript.h:23` · status partial

RTTI `CTalkScript` · TD `0x143a66100` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // talkscript.h - CTalkScript (RTTI .?AVCTalkScript@@, 0x90 bytes, bases CPtred and CValidData<CTalkScript>): one talk of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CTalkScript>` | 24 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_id` | "id" |
| +0x24 | `int` | `m_npcId` |  |
| +0x28 | `int` | `m_questId` |  |
| +0x2c | `int` | `m_jobCondition` | "jobCondition" |
| +0x30 | `CStringW` | `m_tag` | "tag" |
| +0x38 | `int` | `m_popupState` |  |
| +0x3c | `int` | `m_popupProp` |  |
| +0x40 | `ATL::CAtlArray<int>` | `m_gotoConditionTalkIds` | "gotoConditionTalkID" |
| +0x60 | `int` | `m_randomPick` | "randomPick" |
| - | `int` | `m_pad64` |  |
| +0x68 | `ATL::CAtlArray<`<br>`Unk_TalkContentPtr<`<br>`CScriptContent> >` | `m_contents` |  |
| +0x88 | `bool` | `m_88` | read from a packet |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTalkScript` | `0x140855050` | `virtual ~CTalkScript()` |

### Vftable `0x142d9aa38` · subobject +0x0 · 1 slots

COL `0x14324d8b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14085a8c0` | `CTalkScript::~CTalkScript` | yes |

### Vftable `0x142d9aa48` · subobject +0x18 · 1 slots

COL `0x14324d9b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14085a620` | `CTalkScript::~CTalkScript` | yes |

Vftable symbol(s): `??_7CTalkScript@@6BCPtred@@@`, `??_7CTalkScript@@6B?$CValidData@VCTalkScript@@@@@`

*Other unit-local views:* `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:260`, `src/ms2/placeholder/ctalkscript.h:39`

## CTitle

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d9d388` · source `src/ms2/commonfiles/titletable.h:16` · status partial

RTTI `CTitleTable` · TD `0x143a664b0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // titletable.h - CTitleTable (RTTI .?AVCTitleTable@@, 0x98 bytes) and its row CTitle (0x30), recovered from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | "id" |
| +0x20 | `CStringA` | `m_strTag` | "tag" |
| +0x28 | `int` | `m_nAccount` | "account" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTitle` | `0x14087b000` | `virtual ~CTitle() = default` |

### Vftable `0x142d9d388` · subobject +0x0 · 1 slots

COL `0x14324e1e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14087b150` | `CTitle::~CTitle` | yes |

Vftable symbol(s): `??_7CTitle@@6B@`

## CTitleTable

**class** · size 0x98 (pin) · bases `TSingleton<CTitleTable>` (source) · vftable `0x142d9d3a8` · source `src/ms2/commonfiles/titletable.h:29` · status partial

RTTI `CTitleTable` · TD `0x143a664d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // titletable.h - CTitleTable (RTTI .?AVCTitleTable@@, 0x98 bytes) and its row CTitle (0x30), recovered from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CTitleTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlMap<unsigned, MS2Ptr<CTitle>>` | `m_titles` | by id |
| +0x50 | `ATL::CAtlMap<CStringA, unsigned, ATL::`<br>`CStringElementTraits<CStringA>>` | `m_tags` | id by tag |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTitleTable` | `0x14087a490` | `virtual ~CTitleTable()` |

### Vftable `0x142d9d3a8` · subobject +0x0 · 1 slots

COL `0x14324e260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14087b190` | `CTitleTable::~CTitleTable` | yes |

Vftable symbol(s): `??_7CTitleTable@@6B@`

## CTrafficOptimizer

**class** · size 0x50 (pin) · bases `TSingleton<CTrafficOptimizer>` (source) · vftable `0x142d9d520` · source `src/ms2/commonfiles/trafficoptimizer.h:38` · status partial

RTTI `name` · TD `0x143a66530` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // Recovered CTrafficOptimizer (RTTI name). Unk_* names are inferred from behaviour.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CTrafficOptimizer>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const unsigned` | `MIN_TRAFFIC` |  |
| - | `Map` | `m_map` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTrafficOptimizer` | - | `virtual ~CTrafficOptimizer(`<br>`)` |

### Vftable `0x142d9d520` · subobject +0x0 · 1 slots

COL `0x14324e358` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14087d900` | `CTrafficOptimizer::~CTrafficOptimizer` | yes |

Vftable symbol(s): `??_7CTrafficOptimizer@@6B@`

## CubeOwner

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142da0ba0` · source `src/ms2/commonfiles/ugcmapdata.h:54` · status partial

RTTI `CubeOwner` · TD `0x143a67118` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CubeOwner>` | 24 | -1 | 0 | 0 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `ownerID` |  |
| +0x28 | `CStringW` | `ownerName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CubeOwner` | - | `virtual ~CubeOwner()=default` |

### Vftable `0x142da0ba0` · subobject +0x0 · 1 slots

COL `0x143250230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408a9b90` | `CubeOwner::~CubeOwner` | yes |

Vftable symbol(s): `??_7CubeOwner@@6B@`

## CubeSalable

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142da1bc8` · source `src/ms2/commonfiles/ugcmapoptions.h:42` · status full

RTTI `CubeSalable` · TD `0x143a67210` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI CubeSalable, 0x78 bytes (vftable 0x142da1bc8).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_n18` |  |
| - | `int` | `m_n20` |  |
| - | `int` | `m_n24` |  |
| - | `int` | `m_n28` |  |
| - | `int` | `m_n2c` |  |
| - | `__int64` | `m_n30` |  |
| - | `__int64` | `m_n38` |  |
| - | `CStringW` | `m_str40` |  |
| - | `CStringW` | `m_str48` |  |
| - | `__int64` | `m_n50` |  |
| - | `unsigned char` | `m_n58` |  |
| +0x60 | `CStringW` | `m_str60` |  |
| - | `__int64` | `m_n68` |  |
| - | `unsigned char` | `m_n70` |  |

### Vftable `0x142da1bc8` · subobject +0x0 · 1 slots

COL `0x143250530` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b7530` | `CubeSalable::~CubeSalable` | - |

Vftable symbol(s): `??_7CubeSalable@@6B@`

## CUgcBannerEmptyProxy

**class** · size 0x18 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9fea8` · source `src/ms2/commonfiles/ugcdef.h:320` · status partial

RTTI `CUgcBannerEmptyProxy` · TD `0x143a66d10` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcBannerEmptyProxy` | - | `virtual`<br>`~CUgcBannerEmptyProxy(`<br>`)` |
| 1 | own | `Clear` | `0x140891e50` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x140891e60` | `virtual int CopyFrom(`<br>`const IUgcProxy*`<br>`pOther)` |
| 3 | own | `Write` | `0x140891e80` | `virtual void Write(`<br>`COutputStream&`<br>`stream) const` |
| 4 | own | `Read` | `0x140891ea0` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9fea8` · subobject +0x0 · 5 slots

COL `0x14324f618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140899f90` | `CUgcBannerEmptyProxy::~CUgcBannerEmptyProxy` | yes |
| 1 | `0x140891e50` | `CUgcBannerEmptyProxy::Clear` | yes |
| 2 | `0x140891e60` | `CUgcBannerEmptyProxy::CopyFrom` | yes |
| 3 | `0x140891e80` | `CUgcBannerEmptyProxy::Write` | yes |
| 4 | `0x140891ea0` | `CUgcBannerEmptyProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcBannerEmptyProxy@@6B@`

## CUgcBannerPost

**class** · size 0x50 (pin) · bases `CUgcBannerProxy` (source) · vftable `0x142d9fe08` · source `src/ms2/commonfiles/ugcdef.h:249` · status partial

RTTI `CUgcBannerPost` · TD `0x143a66c60` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcBannerProxy` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CUgcBannerReserveMap` | `m_reserves` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcBannerPost` | - | `virtual ~CUgcBannerPost(`<br>`)` |
| 1 | own | `Clear` | `0x1408907a0` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x1408907d0` | `virtual int CopyFrom(`<br>`const IUgcProxy* pOther)` |
| 3 | own | `Write` | `0x1408908e0` | `virtual void Write(`<br>`COutputStream& stream)`<br>`const` |
| 4 | own | `Read` | `0x1408909f0` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9fe08` · subobject +0x0 · 5 slots

COL `0x14324f3f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140899fd0` | `CUgcBannerPost::~CUgcBannerPost` | yes |
| 1 | `0x1408907a0` | `CUgcBannerPost::Clear` | yes |
| 2 | `0x1408907d0` | `CUgcBannerPost::CopyFrom` | yes |
| 3 | `0x1408908e0` | `CUgcBannerPost::Write` | yes |
| 4 | `0x1408909f0` | `CUgcBannerPost::Read` | yes |

Vftable symbol(s): `??_7CUgcBannerPost@@6B@`

## CUgcBannerProxy

**class** · size 0x20 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9fdb8` · source `src/ms2/commonfiles/ugcdef.h:195` · status partial

RTTI `CUgcBannerProxy` · TD `0x143a66be8` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nBannerId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcBannerProxy` | - | `virtual ~CUgcBannerProxy(`<br>`)` |
| 1 | own | `Clear` | `0x14088ffb0` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x14088ffd0` | `virtual int CopyFrom(`<br>`const IUgcProxy* pOther)` |
| 3 | own | `Write` | `0x140890030` | `virtual void Write(`<br>`COutputStream& stream)`<br>`const` |
| 4 | own | `Read` | `0x140890070` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9fdb8` · subobject +0x0 · 5 slots

COL `0x14324f270` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a010` | `CUgcBannerProxy::~CUgcBannerProxy` | yes |
| 1 | `0x14088ffb0` | `CUgcBannerProxy::Clear` | yes |
| 2 | `0x14088ffd0` | `CUgcBannerProxy::CopyFrom` | yes |
| 3 | `0x140890030` | `CUgcBannerProxy::Write` | yes |
| 4 | `0x140890070` | `CUgcBannerProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcBannerProxy@@6B@`

## CUgcBannerReserve

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d9fde8` · source `src/ms2/commonfiles/ugcdef.h:210` · status partial

RTTI `CUgcBannerReserve` · TD `0x143a66c10` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nBannerUid` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_n24` |  |
| +0x28 | `int` | `m_nDate` |  |
| +0x2c | `int` | `m_nHour` |  |
| +0x30 | `__int64` | `m_n30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcBannerReserve` | - | `virtual ~CUgcBannerReserve(`<br>`)` |

### Vftable `0x142d9fde8` · subobject +0x0 · 1 slots

COL `0x14324f2f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a050` | `CUgcBannerReserve::~CUgcBannerReserve` | yes |

Vftable symbol(s): `??_7CUgcBannerReserve@@6B@`

## CUgcBannerRollingImage

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142da0008` · source `src/ms2/commonfiles/ugcdef.h:607` · status partial

RTTI `CUgcBannerRollingImage` · TD `0x143a66f70` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x28 | `CStringW` | `m_strIds` | comma separated banner ids |
| +0x30 | `int` | `m_n30` |  |
| +0x38 | `__int64` | `m_n38` | start |
| +0x40 | `__int64` | `m_n40` | end |
| +0x48 | `CStringA` | `m_str48` |  |
| +0x50 | `CStringW` | `m_str50` |  |
| +0x58 | `CStringW` | `m_str58` |  |
| +0x60 | `std::set<unsigned>` | `m_fieldSet` |  |
| +0x70 | `std::set<unsigned>` | `m_idSet` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcBannerRollingImage` | `0x140897680` | `virtual`<br>`~CUgcBannerRollingImage(`<br>`)` |

### Vftable `0x142da0008` · subobject +0x0 · 1 slots

COL `0x14324fd38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a090` | `CUgcBannerRollingImage::`<br>`~CUgcBannerRollingImage` | yes |

Vftable symbol(s): `??_7CUgcBannerRollingImage@@6B@`

## CUgcBannerRollingImageProxy

**class** · size 0x30 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9fed8` · source `src/ms2/commonfiles/ugcdef.h:333` · status partial

RTTI `CUgcBannerRollingImageProxy` · TD `0x143a66d40` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::vector<unsigned int>` | `m_images` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcBannerRollingImageProxy` | - | `virtual`<br>`~CUgcBannerRollingImageProxy(`<br>`)` |
| 1 | own | `Clear` | `0x140891f50` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x140891f80` | `virtual int CopyFrom(`<br>`const IUgcProxy*`<br>`pOther)` |
| 3 | own | `Write` | `0x140891ff0` | `virtual void Write(`<br>`COutputStream&`<br>`stream) const` |
| 4 | own | `Read` | `0x1408920a0` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9fed8` · subobject +0x0 · 5 slots

COL `0x14324f6a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a0d0` | `CUgcBannerRollingImageProxy::`<br>`~CUgcBannerRollingImageProxy` | yes |
| 1 | `0x140891f50` | `CUgcBannerRollingImageProxy::Clear` | yes |
| 2 | `0x140891f80` | `CUgcBannerRollingImageProxy::CopyFrom` | yes |
| 3 | `0x140891ff0` | `CUgcBannerRollingImageProxy::Write` | yes |
| 4 | `0x1408920a0` | `CUgcBannerRollingImageProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcBannerRollingImageProxy@@6B@`

## CUgcBlueprintImageProxy

**class** · size 0x38 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9ff48` · source `src/ms2/commonfiles/ugcdef.h:367` · status partial

RTTI `CUgcBlueprintImageProxy` · TD `0x143a66dd8` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `__int64` | `m_n20` |  |
| +0x28 | `int` | `m_n28` |  |
| +0x30 | `CStringW` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcBlueprintImageProxy` | - | `virtual`<br>`~CUgcBlueprintImageProxy(`<br>`)` |
| 1 | own | `Clear` | `0x1408928d0` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x140892930` | `virtual int CopyFrom(`<br>`const IUgcProxy*`<br>`pOther)` |
| 3 | own | `Write` | `0x1408929c0` | `virtual void Write(`<br>`COutputStream&`<br>`stream) const` |
| 4 | own | `Read` | `0x140892a50` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9ff48` · subobject +0x0 · 5 slots

COL `0x14324f830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a110` | `CUgcBlueprintImageProxy::`<br>`~CUgcBlueprintImageProxy` | yes |
| 1 | `0x1408928d0` | `CUgcBlueprintImageProxy::Clear` | yes |
| 2 | `0x140892930` | `CUgcBlueprintImageProxy::CopyFrom` | yes |
| 3 | `0x1408929c0` | `CUgcBlueprintImageProxy::Write` | yes |
| 4 | `0x140892a50` | `CUgcBlueprintImageProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcBlueprintImageProxy@@6B@`

## CUgcBookMark

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d9ffd8` · source `src/ms2/commonfiles/ugcdef.h:553` · status partial

RTTI `CUgcBookMark` · TD `0x143a66ef8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `__int64` | `m_n20` |  |
| +0x28 | `CStringW` | `m_strName` |  |
| +0x30 | `CStringA` | `m_strUrl` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcBookMark` | `0x1408969f0` | `virtual ~CUgcBookMark()` |

### Vftable `0x142d9ffd8` · subobject +0x0 · 1 slots

COL `0x14324fbb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a150` | `CUgcBookMark::~CUgcBookMark` | yes |

Vftable symbol(s): `??_7CUgcBookMark@@6B@`

## CUGCBuildValidator

**class** · size 0x40 (pin) · vftable `0x142d9dba0` · source `src/ms2/commonfiles/ugcbuildvalidator.h:19` · status partial

RTTI `names` · TD `0x143a66660` · 1 RTTI vftables, 43 slots · flags: rtti-vftables

> // ugcbuildvalidator.h - CUGCBuildValidator (abstract) and CUGCBuildValidatorCli (RTTI names): validates one UGC cube

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `Unk_CubePoint` | `m_point` |  |
| +0x18 | `Cube*` | `m_pCube` | filled by vfunc_36 from<br>vfunc_34 |
| +0x20 | `CubeItemInfo*` | `m_pItem` | the item being placed |
| +0x28 | `MS2Ptr<CItemData>` | `m_itemData` |  |
| +0x38 | `int` | `m_nDirection` |  |
| +0x3c | `int` | `m_nMode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUGCBuildValidator` | `0x140880750` | `virtual`<br>`~CUGCBuildValidator()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(`<br>`int nMode, unsigned*`<br>`pErr)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(`<br>`unsigned* pErr) = 0` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`unsigned* pErr) = 0` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(`<br>`unsigned* pErr) = 0` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(`<br>`unsigned* pErr) = 0` |
| 6 | own | `vfunc_6` | - | `virtual int vfunc_6(`<br>`unsigned* pErr) = 0` |
| 7 | own | `vfunc_7` | - | `virtual int vfunc_7(`<br>`unsigned* pErr) = 0` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(`<br>`unsigned* pErr) = 0` |
| 9 | own | `vfunc_9` | - | `virtual int vfunc_9(`<br>`unsigned* pErr) = 0` |
| 10 | own | `vfunc_10` | - | `virtual int vfunc_10(`<br>`unsigned* pErr) = 0` |
| 11 | own | `vfunc_11` | - | `virtual int vfunc_11(`<br>`unsigned* pErr) = 0` |
| 12 | own | `vfunc_12` | - | `virtual int vfunc_12(`<br>`unsigned* pErr) = 0` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`unsigned* pErr) = 0` |
| 14 | own | `vfunc_14` | - | `virtual int vfunc_14(`<br>`unsigned* pErr) = 0` |
| 15 | own | `vfunc_15` | - | `virtual int vfunc_15(`<br>`unsigned* pErr) = 0` |
| 16 | own | `vfunc_16` | - | `virtual int vfunc_16(`<br>`unsigned* pErr) = 0` |
| 17 | own | `vfunc_17` | - | `virtual int vfunc_17(`<br>`unsigned* pErr) = 0` |
| 18 | own | `vfunc_18` | - | `virtual int vfunc_18(`<br>`unsigned* pErr) = 0` |
| 19 | own | `vfunc_19` | - | `virtual int vfunc_19(`<br>`unsigned* pErr) = 0` |
| 20 | own | `vfunc_20` | - | `virtual int vfunc_20(`<br>`unsigned* pErr) = 0` |
| 21 | own | `vfunc_21` | - | `virtual int vfunc_21(`<br>`unsigned* pErr) = 0` |
| 22 | own | `vfunc_22` | - | `virtual int vfunc_22(`<br>`unsigned* pErr) = 0` |
| 23 | own | `vfunc_23` | - | `virtual int vfunc_23(`<br>`unsigned* pErr) = 0` |
| 24 | own | `vfunc_24` | - | `virtual int vfunc_24(`<br>`unsigned* pErr) = 0` |
| 25 | own | `vfunc_25` | - | `virtual int vfunc_25(`<br>`unsigned* pErr) = 0` |
| 26 | own | `vfunc_26` | - | `virtual int vfunc_26(`<br>`unsigned* pErr) = 0` |
| 27 | own | `vfunc_27` | - | `virtual int vfunc_27(`<br>`unsigned* pErr) = 0` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`unsigned* pErr) = 0` |
| 29 | own | `vfunc_29` | - | `virtual int vfunc_29(`<br>`unsigned* pErr) = 0` |
| 30 | own | `vfunc_30` | - | `virtual int vfunc_30(`<br>`unsigned* pErr) = 0` |
| 31 | own | `vfunc_31` | - | `virtual int vfunc_31(`<br>`unsigned* pErr) = 0` |
| 32 | own | `vfunc_32` | `0x140880800` | `virtual int vfunc_32(`<br>`unsigned* pErr)` |
| 33 | own | `vfunc_33` | - | `virtual Cube* vfunc_33(`<br>`) = 0` |
| 34 | own | `vfunc_34` | - | `virtual Cube* vfunc_34(`<br>`) = 0` |
| 35 | own | `vfunc_35` | - | `virtual int vfunc_35(`<br>`) = 0` |
| 36 | own | `vfunc_36` | `0x140880a00` | `virtual int vfunc_36(`<br>`unsigned* pErr)` |
| 37 | own | `vfunc_37` | `0x140880c50` | `virtual int vfunc_37(`<br>`unsigned* pErr)` |
| 38 | own | `vfunc_38` | `0x140880e30` | `virtual int vfunc_38(`<br>`unsigned* pErr)` |
| 39 | own | `vfunc_39` | `0x140881050` | `virtual int vfunc_39(`<br>`unsigned* pErr)` |
| 40 | own | `vfunc_40` | `0x140881240` | `virtual int vfunc_40(`<br>`unsigned* pErr)` |
| 41 | own | `vfunc_41` | `0x140881350` | `virtual int vfunc_41(`<br>`unsigned* pErr)` |
| 42 | own | `vfunc_42` | `0x140881440` | `virtual int vfunc_42(`<br>`unsigned* pErr)` |

### Vftable `0x142d9dba0` · subobject +0x0 · 43 slots

COL `0x14324e6a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140885510` | `CUGCBuildValidator::~CUGCBuildValidator` | yes |
| 1 | `0x140880790` | `CUGCBuildValidator::vfunc_1` | yes |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 17 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 20 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 21 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 22 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 23 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 24 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 25 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 26 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 27 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 28 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 29 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 30 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 31 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 32 | `0x140880800` | `CUGCBuildValidator::vfunc_32` | yes |
| 33 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 34 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 35 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 36 | `0x140880a00` | `CUGCBuildValidator::vfunc_36` | yes |
| 37 | `0x140880c50` | `CUGCBuildValidator::vfunc_37` | yes |
| 38 | `0x140880e30` | `CUGCBuildValidator::vfunc_38` | yes |
| 39 | `0x140881050` | `CUGCBuildValidator::vfunc_39` | yes |
| 40 | `0x140881240` | `CUGCBuildValidator::vfunc_40` | yes |
| 41 | `0x140881350` | `CUGCBuildValidator::vfunc_41` | yes |
| 42 | `0x140881440` | `CUGCBuildValidator::vfunc_42` | yes |

Vftable symbol(s): `??_7CUGCBuildValidator@@6B@`

## CUGCBuildValidatorCli

**class** · size 0x48 (pin) · bases `CUGCBuildValidator` (source) · vftable `0x142d9dd00` · source `src/ms2/commonfiles/ugcbuildvalidator.h:84` · status partial

RTTI `names` · TD `0x143a66690` · 1 RTTI vftables, 43 slots · flags: rtti-vftables

> // ugcbuildvalidator.h - CUGCBuildValidator (abstract) and CUGCBuildValidatorCli (RTTI names): validates one UGC cube

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUGCBuildValidator` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `efd::SmartPointer<`<br>`Unk_Service6100017>` | `m_pCubeService` | the cube service (class<br>id 0x06100017) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUGCBuildValidatorCli` | `0x140881690` | `virtual`<br>`~CUGCBuildValidatorCli(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(`<br>`int nMode, unsigned*`<br>`pErr)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(`<br>`unsigned* pErr)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`unsigned* pErr)` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(`<br>`unsigned* pErr)` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(`<br>`unsigned* pErr)` |
| 6 | own | `vfunc_6` | - | `virtual int vfunc_6(`<br>`unsigned* pErr)` |
| 7 | own | `vfunc_7` | - | `virtual int vfunc_7(`<br>`unsigned* pErr)` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(`<br>`unsigned* pErr)` |
| 9 | own | `vfunc_9` | - | `virtual int vfunc_9(`<br>`unsigned* pErr)` |
| 10 | own | `vfunc_10` | - | `virtual int vfunc_10(`<br>`unsigned* pErr)` |
| 11 | own | `vfunc_11` | - | `virtual int vfunc_11(`<br>`unsigned* pErr)` |
| 12 | own | `vfunc_12` | - | `virtual int vfunc_12(`<br>`unsigned* pErr)` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`unsigned* pErr)` |
| 14 | own | `vfunc_14` | - | `virtual int vfunc_14(`<br>`unsigned* pErr)` |
| 15 | own | `vfunc_15` | - | `virtual int vfunc_15(`<br>`unsigned* pErr)` |
| 16 | own | `vfunc_16` | - | `virtual int vfunc_16(`<br>`unsigned* pErr)` |
| 17 | own | `vfunc_17` | - | `virtual int vfunc_17(`<br>`unsigned* pErr)` |
| 18 | own | `vfunc_18` | - | `virtual int vfunc_18(`<br>`unsigned* pErr)` |
| 19 | own | `vfunc_19` | - | `virtual int vfunc_19(`<br>`unsigned* pErr)` |
| 20 | own | `vfunc_20` | - | `virtual int vfunc_20(`<br>`unsigned* pErr)` |
| 21 | own | `vfunc_21` | - | `virtual int vfunc_21(`<br>`unsigned* pErr)` |
| 22 | own | `vfunc_22` | - | `virtual int vfunc_22(`<br>`unsigned* pErr)` |
| 23 | own | `vfunc_23` | - | `virtual int vfunc_23(`<br>`unsigned* pErr)` |
| 24 | own | `vfunc_24` | - | `virtual int vfunc_24(`<br>`unsigned* pErr)` |
| 25 | own | `vfunc_25` | - | `virtual int vfunc_25(`<br>`unsigned* pErr)` |
| 26 | own | `vfunc_26` | - | `virtual int vfunc_26(`<br>`unsigned* pErr)` |
| 27 | own | `vfunc_27` | - | `virtual int vfunc_27(`<br>`unsigned* pErr)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`unsigned* pErr)` |
| 29 | own | `vfunc_29` | - | `virtual int vfunc_29(`<br>`unsigned* pErr)` |
| 30 | own | `vfunc_30` | - | `virtual int vfunc_30(`<br>`unsigned* pErr)` |
| 31 | own | `vfunc_31` | - | `virtual int vfunc_31(`<br>`unsigned* pErr)` |
| 33 | own | `vfunc_33` | - | `virtual Cube*`<br>`vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual Cube*`<br>`vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual int vfunc_35(`<br>`)` |

### Vftable `0x142d9dd00` · subobject +0x0 · 43 slots

COL `0x14324e718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140885550` | `CUGCBuildValidatorCli::`<br>`~CUGCBuildValidatorCli` | yes |
| 1 | `0x1408816d0` | `CUGCBuildValidatorCli::vfunc_1` | yes |
| 2 | `0x140881740` | `CUGCBuildValidatorCli::vfunc_2` | yes |
| 3 | `0x1408817f0` | `CUGCBuildValidatorCli::vfunc_3` | yes |
| 4 | `0x140881a40` | `CUGCBuildValidatorCli::vfunc_4` | yes |
| 5 | `0x140881bb0` | `CUGCBuildValidatorCli::vfunc_5` | yes |
| 6 | `0x140881ca0` | `CUGCBuildValidatorCli::vfunc_6` | yes |
| 7 | `0x140881e40` | `CUGCBuildValidatorCli::vfunc_7` | yes |
| 8 | `0x140881ef0` | `CUGCBuildValidatorCli::vfunc_8` | yes |
| 9 | `0x140881f60` | `CUGCBuildValidatorCli::vfunc_9` | yes |
| 10 | `0x140882340` | `CUGCBuildValidatorCli::vfunc_10` | yes |
| 11 | `0x140882590` | `CUGCBuildValidatorCli::vfunc_11` | yes |
| 12 | `0x140882810` | `CUGCBuildValidatorCli::vfunc_12` | yes |
| 13 | `0x140882a00` | `CUGCBuildValidatorCli::vfunc_13` | yes |
| 14 | `0x1408830d0` | `CUGCBuildValidatorCli::vfunc_14` | yes |
| 15 | `0x140883370` | `CUGCBuildValidatorCli::vfunc_15` | yes |
| 16 | `0x1408834c0` | `CUGCBuildValidatorCli::vfunc_16` | yes |
| 17 | `0x1408835b0` | `CUGCBuildValidatorCli::vfunc_17` | yes |
| 18 | `0x1408836a0` | `CUGCBuildValidatorCli::vfunc_18` | yes |
| 19 | `0x140883740` | `CUGCBuildValidatorCli::vfunc_19` | yes |
| 20 | `0x1408838b0` | `CUGCBuildValidatorCli::vfunc_20` | yes |
| 21 | `0x140883bf0` | `CUGCBuildValidatorCli::vfunc_21` | yes |
| 22 | `0x140883ce0` | `CUGCBuildValidatorCli::vfunc_22` | yes |
| 23 | `0x140883dd0` | `CUGCBuildValidatorCli::vfunc_23` | yes |
| 24 | `0x140883f60` | `CUGCBuildValidatorCli::vfunc_24` | yes |
| 25 | `0x1408841e0` | `CUGCBuildValidatorCli::vfunc_25` | yes |
| 26 | `0x140884570` | `CUGCBuildValidatorCli::vfunc_26` | yes |
| 27 | `0x1408848e0` | `CUGCBuildValidatorCli::vfunc_27` | yes |
| 28 | `0x140884900` | `CUGCBuildValidatorCli::vfunc_28` | yes |
| 29 | `0x140884920` | `CUGCBuildValidatorCli::vfunc_29` | yes |
| 30 | `0x1408849f0` | `CUGCBuildValidatorCli::vfunc_30` | yes |
| 31 | `0x140884aa0` | `CUGCBuildValidatorCli::vfunc_31` | yes |
| 32 | `0x140880800` | `CUGCBuildValidator::vfunc_32` | yes |
| 33 | `0x140884b70` | `CUGCBuildValidatorCli::vfunc_33` | yes |
| 34 | `0x140884be0` | `CUGCBuildValidatorCli::vfunc_34` | yes |
| 35 | `0x140884d10` | `CUGCBuildValidatorCli::vfunc_35` | yes |
| 36 | `0x140880a00` | `CUGCBuildValidator::vfunc_36` | yes |
| 37 | `0x140880c50` | `CUGCBuildValidator::vfunc_37` | yes |
| 38 | `0x140880e30` | `CUGCBuildValidator::vfunc_38` | yes |
| 39 | `0x140881050` | `CUGCBuildValidator::vfunc_39` | yes |
| 40 | `0x140881240` | `CUGCBuildValidator::vfunc_40` | yes |
| 41 | `0x140881350` | `CUGCBuildValidator::vfunc_41` | yes |
| 42 | `0x140881440` | `CUGCBuildValidator::vfunc_42` | yes |

Vftable symbol(s): `??_7CUGCBuildValidatorCli@@6B@`

## CUgcCharBookMark

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d9ffe8` · source `src/ms2/commonfiles/ugcdef.h:682` · status partial

RTTI `CUgcCharBookMark` · TD `0x143a66f20` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<Unk_CharBookMarkOwner>` | `m_spOwner` |  |
| +0x28 | `ATL::CRBMap<Unk_MeratProductKey, MS2Ptr<`<br>`Unk_MeratEquipEntry> >` | `m_map` |  |
| +0x58 | `ATL::CAtlArray<MS2Ptr<Unk_MeratEquipEntry>`<br>`>` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcCharBookMark` | `0x140896d00` | `virtual`<br>`~CUgcCharBookMark()` |

### Vftable `0x142d9ffe8` · subobject +0x0 · 1 slots

COL `0x14324fc38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a190` | `CUgcCharBookMark::~CUgcCharBookMark` | yes |

Vftable symbol(s): `??_7CUgcCharBookMark@@6B@`

## CUGCDesignData

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142da0340` · source `src/ms2/commonfiles/ugcdesigntable.h:21` · status full

RTTI `CUGCDesignData` · TD `0x143a67058` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // One <list> row. RTTI CUGCDesignData, 0x58 bytes, base CPtred; vftable 0x142ce5ea8 (1 slot: deleting destructor).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nItemID` | "itemID" (the map key; set by the<br>loader, not by Parse) |
| +0x1c | `int` | `m_nItemGrade` | "itemGrade" |
| +0x20 | `bool` | `m_bVisible` | "visible" |
| +0x24 | `int` | `m_nPriceType` | "priceType" (1 by default) |
| +0x28 | `__int64` | `m_nPrice` | "price" |
| +0x30 | `__int64` | `m_nSalePrice` | "salePrice" |
| +0x38 | `__int64` | `m_nMarketMinPrice` | "marketMinPrice" |
| +0x40 | `__int64` | `m_nMarketMaxPrice` | "marketMaxPrice" |
| +0x48 | `int` | `m_nSaleTag` | "saleTag" |
| +0x4c | `int` | `m_nCategory` | "category" |
| +0x50 | `int` | `m_nDpOrder` | "dpOrder" |

### Vftable `0x142da0340` · subobject +0x0 · 1 slots

COL `0x14324ffb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089f020` | `CUGCDesignData::~CUGCDesignData` | - |

Vftable symbol(s): `??_7CUGCDesignData@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/ugcdef.cpp:2657`

## CUGCDesignTable

**class** · size 0xb0 (pin) · bases `TSingleton<CUGCDesignTable>`, `CCacheData`, `CValidData<CUGCDesignTable>` (source) · vftable `0x142da0370` (base subobject) · source `src/ms2/commonfiles/ugcdesigntable.h:56` · status partial

RTTI `CUGCDesignTable` · TD `0x143a67080` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI CUGCDesignTable, 0xb0 bytes: TSingleton<CUGCDesignTable> +0 (vftable 0x142ce5e60), CCacheData +8

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CUGCDesignTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CCacheData` | 8 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CUGCDesignTable>` | 48 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab22b0 set by the<br>loader (no CheckInit in this<br>unit) |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `ATL::CAtlMap<unsigned`<br>`int, CUGCDesignDataPtr>` | `m_map` | id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUGCDesignTable` | `0x14089e590` | `virtual ~CUGCDesignTable(`<br>`)` |

### Vftable `0x142da0370` · subobject +0x0 · 1 slots

COL `0x143250030` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089f060` | `CUGCDesignTable::~CUGCDesignTable` | yes |

### Vftable `0x142da0380` · subobject +0x8 · 1 slots

COL `0x143250190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089ef48` | `CUGCDesignTable::~CUGCDesignTable` | yes |

### Vftable `0x142da0390` · subobject +0x30 · 1 slots

COL `0x1432501b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089ef54` | `CUGCDesignTable::~CUGCDesignTable` | yes |

Vftable symbol(s): `??_7CUGCDesignTable@@6B?$TSingleton@VCUGCDesignTable@@@@@`, `??_7CUGCDesignTable@@6BCCacheData@@@`, `??_7CUGCDesignTable@@6B?$CValidData@VCUGCDesignTable@@@@@`

## CUgcGuildMarkProxy

**class** · size 0x28 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9fe48` · source `src/ms2/commonfiles/ugcdef.h:287` · status partial

RTTI `CUgcGuildMarkProxy` · TD `0x143a66cb0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nGuildId` |  |
| +0x20 | `CStringA` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcGuildMarkProxy` | - | `virtual`<br>`~CUgcGuildMarkProxy()` |
| 1 | own | `Clear` | `0x140891a40` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x140891a80` | `virtual int CopyFrom(`<br>`const IUgcProxy*`<br>`pOther)` |
| 3 | own | `Write` | `0x140891b00` | `virtual void Write(`<br>`COutputStream& stream)`<br>`const` |
| 4 | own | `Read` | `0x140891b40` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9fe48` · subobject +0x0 · 5 slots

COL `0x14324f508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a210` | `CUgcGuildMarkProxy::~CUgcGuildMarkProxy` | yes |
| 1 | `0x140891a40` | `CUgcGuildMarkProxy::Clear` | yes |
| 2 | `0x140891a80` | `CUgcGuildMarkProxy::CopyFrom` | yes |
| 3 | `0x140891b00` | `CUgcGuildMarkProxy::Write` | yes |
| 4 | `0x140891b40` | `CUgcGuildMarkProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcGuildMarkProxy@@6B@`

## CUgcGuildPosterProxy

**class** · size 0x30 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9fe78` · source `src/ms2/commonfiles/ugcdef.h:303` · status partial

RTTI `CUgcGuildPosterProxy` · TD `0x143a66ce0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nGuildId` |  |
| +0x20 | `int` | `m_nIndex` |  |
| +0x28 | `CStringA` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcGuildPosterProxy` | - | `virtual`<br>`~CUgcGuildPosterProxy(`<br>`)` |
| 1 | own | `Clear` | `0x140891c50` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x140891c90` | `virtual int CopyFrom(`<br>`const IUgcProxy*`<br>`pOther)` |
| 3 | own | `Write` | `0x140891d20` | `virtual void Write(`<br>`COutputStream&`<br>`stream) const` |
| 4 | own | `Read` | `0x140891d70` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9fe78` · subobject +0x0 · 5 slots

COL `0x14324f590` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a250` | `CUgcGuildPosterProxy::~CUgcGuildPosterProxy` | yes |
| 1 | `0x140891c50` | `CUgcGuildPosterProxy::Clear` | yes |
| 2 | `0x140891c90` | `CUgcGuildPosterProxy::CopyFrom` | yes |
| 3 | `0x140891d20` | `CUgcGuildPosterProxy::Write` | yes |
| 4 | `0x140891d70` | `CUgcGuildPosterProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcGuildPosterProxy@@6B@`

## CUgcItemCube

**class** · size 0x50 (pin) · bases `CUgcItemProxy` (source) · vftable `0x142d9fd58` · source `src/ms2/commonfiles/ugcdef.h:163` · status partial

RTTI `CUgcItemCube` · TD `0x143a66b98` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcItemProxy` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `egf::EntityID` | `m_entityId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcItemCube` | - | `virtual ~CUgcItemCube()` |
| 1 | own | `Clear` | `0x14088fc40` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x14088fc80` | `virtual int CopyFrom(const`<br>`IUgcProxy* pOther)` |

### Vftable `0x142d9fd58` · subobject +0x0 · 5 slots

COL `0x14324f150` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a290` | `CUgcItemCube::~CUgcItemCube` | yes |
| 1 | `0x14088fc40` | `CUgcItemCube::Clear` | yes |
| 2 | `0x14088fc80` | `CUgcItemCube::CopyFrom` | yes |
| 3 | `0x14088ee30` | `CUgcItemProxy::Write` | yes |
| 4 | `0x14088ef20` | `CUgcItemProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcItemCube@@6B@`

## CUgcItemIconPC

**class** · size 0x98 (pin) · bases `CUgcItemProxy` (source) · vftable `0x142d9fd28` · source `src/ms2/commonfiles/ugcdef.h:142` · status partial

RTTI `CUgcItemIconPC` · TD `0x143a66b70` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcItemProxy` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_nKind` |  |
| +0x4c | `int` | `m_nObjectId` |  |
| +0x50 | `int` | `m_n50` |  |
| +0x58 | `UgcItemIcon::CallBackData` | `m_callBack` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcItemIconPC` | - | `virtual ~CUgcItemIconPC(`<br>`)` |
| 1 | own | `Clear` | `0x14088f9c0` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x14088fa20` | `virtual int CopyFrom(`<br>`const IUgcProxy* pOther)` |

### Vftable `0x142d9fd28` · subobject +0x0 · 5 slots

COL `0x14324f0c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a2d0` | `CUgcItemIconPC::~CUgcItemIconPC` | yes |
| 1 | `0x14088f9c0` | `CUgcItemIconPC::Clear` | yes |
| 2 | `0x14088fa20` | `CUgcItemIconPC::CopyFrom` | yes |
| 3 | `0x14088ee30` | `CUgcItemProxy::Write` | yes |
| 4 | `0x14088ef20` | `CUgcItemProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcItemIconPC@@6B@`

## CUgcItemMusicNote

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d9ff98` · source `src/ms2/commonfiles/ugcdef.h:415` · status partial

RTTI `CUgcItemMusicNote` · TD `0x143a66e30` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_n24` | music book id |
| +0x28 | `CStringW` | `m_str28` |  |
| +0x30 | `CStringW` | `m_str30` |  |
| +0x38 | `CStringA` | `m_str38` |  |
| +0x40 | `Unk_UgcMusicInfo` | `m_info` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcItemMusicNote` | `0x140893970` | `virtual`<br>`~CUgcItemMusicNote()` |

### Vftable `0x142d9ff98` · subobject +0x0 · 1 slots

COL `0x14324f938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a350` | `CUgcItemMusicNote::~CUgcItemMusicNote` | yes |

Vftable symbol(s): `??_7CUgcItemMusicNote@@6B@`

## CUgcItemPC

**class** · size 0x50 (pin) · bases `CUgcItemProxy` (source) · vftable `0x142d9fce8` · source `src/ms2/commonfiles/ugcdef.h:103` · status partial

RTTI `CUgcItemPC` · TD `0x143a66b18` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcItemProxy` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_nSlot` |  |
| +0x4c | `int` | `m_nObjectId` | the wearer |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcItemPC` | - | `virtual ~CUgcItemPC()` |
| 1 | own | `Clear` | `0x14088f330` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x14088f370` | `virtual int CopyFrom(const`<br>`IUgcProxy* pOther)` |

### Vftable `0x142d9fce8` · subobject +0x0 · 5 slots

COL `0x14324efb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a390` | `CUgcItemPC::~CUgcItemPC` | yes |
| 1 | `0x14088f330` | `CUgcItemPC::Clear` | yes |
| 2 | `0x14088f370` | `CUgcItemPC::CopyFrom` | yes |
| 3 | `0x14088ee30` | `CUgcItemProxy::Write` | yes |
| 4 | `0x14088ef20` | `CUgcItemProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcItemPC@@6B@`

## CUgcItemProxy

**class** · size 0x48 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9fcb8` · source `src/ms2/commonfiles/ugcdef.h:79` · status partial

RTTI `CUgcItemProxy` · TD `0x143a66af0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_itemUid` |  |
| +0x20 | `int` | `m_nItemId` |  |
| +0x24 | `int` | `m_nCount` |  |
| +0x28 | `CStringW` | `m_strName` |  |
| +0x30 | `int` | `m_nRarity` |  |
| +0x38 | `__int64` | `m_uid` |  |
| +0x40 | `int` | `m_nFlags` | 1 = written as true |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcItemProxy` | - | `virtual ~CUgcItemProxy()` |
| 1 | own | `Clear` | `0x14088ed00` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x14088ed80` | `virtual int CopyFrom(const`<br>`IUgcProxy* pOther)` |
| 3 | own | `Write` | `0x14088ee30` | `virtual void Write(`<br>`COutputStream& stream)`<br>`const` |
| 4 | own | `Read` | `0x14088ef20` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9fcb8` · subobject +0x0 · 5 slots

COL `0x14324ef28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a3d0` | `CUgcItemProxy::~CUgcItemProxy` | yes |
| 1 | `0x14088ed00` | `CUgcItemProxy::Clear` | yes |
| 2 | `0x14088ed80` | `CUgcItemProxy::CopyFrom` | yes |
| 3 | `0x14088ee30` | `CUgcItemProxy::Write` | yes |
| 4 | `0x14088ef20` | `CUgcItemProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcItemProxy@@6B@`

## CUgcItemRidee

**class** · size 0x50 (pin) · bases `CUgcItemProxy` (source) · vftable `0x142d9fd88` · source `src/ms2/commonfiles/ugcdef.h:179` · status partial

RTTI `CUgcItemRidee` · TD `0x143a66bc0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcItemProxy` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `egf::EntityID` | `m_entityId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcItemRidee` | - | `virtual ~CUgcItemRidee()` |
| 1 | own | `Clear` | `0x14088fe70` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x14088feb0` | `virtual int CopyFrom(const`<br>`IUgcProxy* pOther)` |

### Vftable `0x142d9fd88` · subobject +0x0 · 5 slots

COL `0x14324f1e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a410` | `CUgcItemRidee::~CUgcItemRidee` | yes |
| 1 | `0x14088fe70` | `CUgcItemRidee::Clear` | yes |
| 2 | `0x14088feb0` | `CUgcItemRidee::CopyFrom` | yes |
| 3 | `0x14088ee30` | `CUgcItemProxy::Write` | yes |
| 4 | `0x14088ef20` | `CUgcItemProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcItemRidee@@6B@`

## CUGCMapData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142da11b0` · source `src/ms2/commonfiles/ugcmapdata.h:44` · status partial

RTTI `CUGCMapData` · TD `0x143a67170` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::map<int,Unk_UGCGroup>` | `groups` |  |
| +0x28 | `std::map<int,Unk_UGCFloor>` | `floors` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUGCMapData` | - | `virtual ~CUGCMapData()` |

### Vftable `0x142da11b0` · subobject +0x0 · 1 slots

COL `0x143250330` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b07b0` | `CUGCMapData::~CUGCMapData` | yes |

Vftable symbol(s): `??_7CUGCMapData@@6B@`

## CUGCMapPackageData

**class** · size 0x50 (pin) · bases `CCacheData` (source) · vftable `0x142da1f30` · source `src/ms2/commonfiles/ugcmappackageinfo.h:37` · status full

RTTI `CUGCMapPackageData` · TD `0x143a67358` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // One loaded package. RTTI CUGCMapPackageData, 0x50 bytes, CCacheData-derived; vftable 0x142da1f30 (1 slot).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strIndoorSizeType` | "indoorSizeType" |
| +0x30 | `ATL::CAtlArray<`<br>`UGCMapPackageInfoPtr>` | `m_cubes` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUGCMapPackageData` | `0x1408b9a60` | `virtual`<br>`~CUGCMapPackageData()` |

### Vftable `0x142da1f30` · subobject +0x0 · 1 slots

COL `0x143250930` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408ba6d0` | `CUGCMapPackageData::~CUGCMapPackageData` | yes |

Vftable symbol(s): `??_7CUGCMapPackageData@@6B@`

## CUGCMapSetItemData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142dea668` · source `src/ms2/commonfiles/ugcmapsetiteminfo.h:35` · status full

RTTI `CUGCMapSetItemData` · TD `0x143a6ebf0` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // One set (<UGCMapSetItem>). RTTI CUGCMapSetItemData, 0x38 bytes; vftable 0x142dea668 (1 slot).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGroup` | "group" |
| +0x20 | `std::map<unsigned int,`<br>`UGCMapSetItemInfoPtr>` | `m_items` | itemID -> item |
| +0x30 | `int` | `m_nMinCount` | "minCount" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUGCMapSetItemData` | `0x140b9cad0` | `virtual`<br>`~CUGCMapSetItemData()` |

### Vftable `0x142dea668` · subobject +0x0 · 1 slots

COL `0x1432631b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9cf00` | `CUGCMapSetItemData::~CUGCMapSetItemData` | yes |

Vftable symbol(s): `??_7CUGCMapSetItemData@@6B@`

## CUGCMapSetItemInfo

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142dea658` · source `src/ms2/commonfiles/ugcmapsetiteminfo.h:16` · status full

RTTI `CUGCMapSetItemInfo` · TD `0x143a6ebc0` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // One item of a set. RTTI CUGCMapSetItemInfo, 0x40 bytes; vftable 0x142dea658 (1 slot).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nItemCount` | "itemCount" |
| +0x20 | `CString` | `m_strAniIdle` | "aniIdle" |
| +0x28 | `CString` | `m_strAniWork` | "aniWork" |
| +0x30 | `CString` | `m_strEffect` | "effect" |
| +0x38 | `CString` | `m_strEffectNode` | "effectNode" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUGCMapSetItemInfo` | `0x140b9c9d0` | `virtual`<br>`~CUGCMapSetItemInfo()` |

### Vftable `0x142dea658` · subobject +0x0 · 1 slots

COL `0x143263138` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9cf40` | `CUGCMapSetItemInfo::~CUGCMapSetItemInfo` | yes |

Vftable symbol(s): `??_7CUGCMapSetItemInfo@@6B@`

## CUGCMapSetItemTable

**class** · size 0x90 (pin) · bases `CCacheData`, `TSingleton<CUGCMapSetItemTable>` (source) · vftable `0x142deaa18` (base subobject) · source `src/ms2/commonfiles/ugcmapsetiteminfo.h:65` · status partial

RTTI `CUGCMapSetItemTable` · TD `0x143a6ec20` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, rtti-vftables

> // The table. RTTI CUGCMapSetItemTable, 0x90 bytes (new'd by the singleton getter FUN_14149d810); CCacheData +0,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `TSingleton<class`<br>`CUGCMapSetItemTable>` | 40 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CLockCriticalSection` | `m_lock` |  |
| +0x60 | `Map` | `m_map` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUGCMapSetItemTable` | `0x140b9def0` | `virtual`<br>`~CUGCMapSetItemTable(`<br>`)` |

### Vftable `0x142deaa18` · subobject +0x0 · 1 slots

COL `0x143263238` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba0ef0` | `CUGCMapSetItemTable::~CUGCMapSetItemTable` | yes |

### Vftable `0x142deaa28` · subobject +0x28 · 1 slots

COL `0x143263340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ba0e58` | `CUGCMapSetItemTable::~CUGCMapSetItemTable` | yes |

Vftable symbol(s): `??_7CUGCMapSetItemTable@@6BCCacheData@@@`, `??_7CUGCMapSetItemTable@@6B?$TSingleton@VCUGCMapSetItemTable@@@@@`

## CUgcMarketProduct

**class** · size 0x248 (pin) · bases `CPtred` (source) · vftable `0x142d9ffb8` · source `src/ms2/commonfiles/ugcdef.h:472` · status partial

RTTI `CUgcMarketProduct` · TD `0x143a66e80` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x20 | `__int64` | `m_n20` |  |
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `int` | `m_n2c` | item id |
| +0x30 | `int` | `m_n30` | content kind |
| +0x34 | `int` | `m_n34` |  |
| +0x38 | `int` | `m_n38` |  |
| +0x3c | `int` | `m_n3c` |  |
| +0x40 | `int` | `m_n40` |  |
| +0x44 | `int` | `m_n44` |  |
| +0x48 | `int` | `m_n48` |  |
| +0x50 | `__int64` | `m_n50` |  |
| +0x58 | `__int64` | `m_n58` | sale start |
| +0x60 | `__int64` | `m_n60` |  |
| +0x68 | `__int64` | `m_n68` | sale end |
| +0x70 | `int` | `m_n70` |  |
| +0x78 | `__int64` | `m_n78` |  |
| +0x80 | `__int64` | `m_n80` |  |
| +0x88 | `__int64` | `m_n88` |  |
| +0x90 | `CUgcUserProxy` | `m_user` |  |
| +0xd0 | `CUgcItemLook` | `m_look` |  |
| +0x138 | `CUgcItemMusicNote` | `m_music` |  |
| +0x198 | `CBlueprintItemData` | `m_blueprint` |  |
| +0x1f0 | `int` | `m_n1f0` |  |
| +0x1f4 | `int` | `m_n1f4` |  |
| +0x1f8 | `int` | `m_n1f8` |  |
| +0x200 | `CStringW` | `m_str200` |  |
| +0x208 | `CStringW` | `m_str208` |  |
| +0x210 | `CStringW` | `m_str210` |  |
| +0x218 | `CLockCriticalSection` | `m_lock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcMarketProduct` | `0x140894bc0` | `virtual`<br>`~CUgcMarketProduct()` |

### Vftable `0x142d9ffb8` · subobject +0x0 · 1 slots

COL `0x14324fa38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a450` | `CUgcMarketProduct::~CUgcMarketProduct` | yes |

Vftable symbol(s): `??_7CUgcMarketProduct@@6B@`

## CUgcMarketSchCond

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d9ffa8` · source `src/ms2/commonfiles/ugcdef.h:439` · status partial

RTTI `CUgcMarketSchCond` · TD `0x143a66e58` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x28 | `CStringW` | `m_str28` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x34 | `int` | `m_n34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcMarketSchCond` | `0x1408941f0` | `virtual`<br>`~CUgcMarketSchCond()` |

### Vftable `0x142d9ffa8` · subobject +0x0 · 1 slots

COL `0x14324f9b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a490` | `CUgcMarketSchCond::~CUgcMarketSchCond` | yes |

Vftable symbol(s): `??_7CUgcMarketSchCond@@6B@`

## CUgcMarketSeller

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable `0x142d9ffc8` · source `src/ms2/commonfiles/ugcdef.h:530` · status partial

RTTI `CUgcMarketSeller` · TD `0x143a66ed0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `__int64` | `m_n20` |  |
| +0x28 | `CStringW` | `m_strName` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x38 | `CUgcUserProxy` | `m_user` |  |
| +0x78 | `int` | `m_n78` |  |
| +0x80 | `__int64` | `m_n80` |  |
| +0x88 | `__int64` | `m_n88` |  |
| +0x90 | `__int64` | `m_n90` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcMarketSeller` | `0x1408964c0` | `virtual`<br>`~CUgcMarketSeller()` |

### Vftable `0x142d9ffc8` · subobject +0x0 · 1 slots

COL `0x14324fb38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a4d0` | `CUgcMarketSeller::~CUgcMarketSeller` | yes |

Vftable symbol(s): `??_7CUgcMarketSeller@@6B@`

## CUgcPremiumProduct

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d782a8` · source `src/ms2/commonfiles/meratmarketbasketinfo.h:216` · status full

RTTI `CUgcPremiumProduct` · TD `0x143a614f8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nSn` |  |
| +0x1c | `unsigned` | `m_nId` |  |
| +0x20 | `unsigned` | `m_nPrice` |  |

### Vftable `0x142d782a8` · subobject +0x0 · 1 slots

COL `0x143244180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9550` | `CUgcPremiumProduct::~CUgcPremiumProduct` | - |

Vftable symbol(s): `??_7CUgcPremiumProduct@@6B@`

## CUgcPreReserve

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d9fdf8` · source `src/ms2/commonfiles/ugcdef.h:234` · status partial

RTTI `CUgcPreReserve` · TD `0x143a66c38` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nCount` |  |
| +0x20 | `CUgcBannerReserveMap` | `m_reserves` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcPreReserve` | - | `virtual ~CUgcPreReserve()` |

### Vftable `0x142d9fdf8` · subobject +0x0 · 1 slots

COL `0x14324f378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a510` | `CUgcPreReserve::~CUgcPreReserve` | yes |

Vftable symbol(s): `??_7CUgcPreReserve@@6B@`

## CUgcRegistBanner

**class** · size 0xf0 (pin) · bases `CPtred` (source) · vftable `0x142d9fe38` · source `src/ms2/commonfiles/ugcdef.h:267` · status partial

RTTI `CUgcRegistBanner` · TD `0x143a66c88` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` |  |
| +0x20 | `CUgcUserProxy` | `m_user` |  |
| +0x60 | `CUgcUploadProxy` | `m_upload` |  |
| +0x98 | `CUgcBannerPost` | `m_post` |  |
| +0xe8 | `CStringA` | `m_strUrl` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcRegistBanner` | `0x140890df0` | `virtual`<br>`~CUgcRegistBanner()` |

### Vftable `0x142d9fe38` · subobject +0x0 · 1 slots

COL `0x14324f488` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a550` | `CUgcRegistBanner::~CUgcRegistBanner` | yes |

Vftable symbol(s): `??_7CUgcRegistBanner@@6B@`

## CUgcShopBannerProxy

**class** · size 0x28 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9ff08` · source `src/ms2/commonfiles/ugcdef.h:349` · status partial

RTTI `CUgcShopBannerProxy` · TD `0x143a66d78` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringA` | `m_strKey` |  |
| +0x20 | `CStringA` | `m_strEntity` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcShopBannerProxy` | - | `virtual`<br>`~CUgcShopBannerProxy(`<br>`)` |
| 1 | own | `Clear` | `0x140892250` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x140892280` | `virtual int CopyFrom(`<br>`const IUgcProxy*`<br>`pOther)` |
| 3 | own | `Write` | `0x140892310` | `virtual void Write(`<br>`COutputStream&`<br>`stream) const` |
| 4 | own | `Read` | `0x140892350` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9ff08` · subobject +0x0 · 5 slots

COL `0x14324f728` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a590` | `CUgcShopBannerProxy::~CUgcShopBannerProxy` | yes |
| 1 | `0x140892250` | `CUgcShopBannerProxy::Clear` | yes |
| 2 | `0x140892280` | `CUgcShopBannerProxy::CopyFrom` | yes |
| 3 | `0x140892310` | `CUgcShopBannerProxy::Write` | yes |
| 4 | `0x140892350` | `CUgcShopBannerProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcShopBannerProxy@@6B@`

## CUgcUpload

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable `0x142d9ff88` · source `src/ms2/commonfiles/ugcdef.h:385` · status partial

RTTI `CUgcUpload` · TD `0x143a66e08` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` |  |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `CUgcUserProxy` | `m_user` |  |
| +0x60 | `CUgcUploadProxy` | `m_upload` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcUpload` | `0x140893600` | `virtual ~CUgcUpload()` |

### Vftable `0x142d9ff88` · subobject +0x0 · 1 slots

COL `0x14324f8b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a5d0` | `CUgcUpload::~CUgcUpload` | yes |

Vftable symbol(s): `??_7CUgcUpload@@6B@`

## CUgcUploadProxy

**class** · size 0x38 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9fc88` · source `src/ms2/commonfiles/ugcdef.h:60` · status partial

RTTI `CUgcUploadProxy` · TD `0x143a66ac8` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned __int64` | `m_uid` |  |
| +0x20 | `CString` | `m_strName` |  |
| +0x28 | `int` | `m_nType` |  |
| +0x2c | `int` | `m_nState` |  |
| +0x30 | `CString` | `m_strPath` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcUploadProxy` | - | `virtual ~CUgcUploadProxy(`<br>`)` |
| 1 | own | `Clear` | `0x14088e860` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x14088e8d0` | `virtual int CopyFrom(`<br>`const IUgcProxy* pOther)` |
| 3 | own | `Write` | `0x14088e990` | `virtual void Write(`<br>`COutputStream& stream)`<br>`const` |
| 4 | own | `Read` | `0x14088ea40` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9fc88` · subobject +0x0 · 5 slots

COL `0x14324eea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a610` | `CUgcUploadProxy::~CUgcUploadProxy` | yes |
| 1 | `0x14088e860` | `CUgcUploadProxy::Clear` | yes |
| 2 | `0x14088e8d0` | `CUgcUploadProxy::CopyFrom` | yes |
| 3 | `0x14088e990` | `CUgcUploadProxy::Write` | yes |
| 4 | `0x14088ea40` | `CUgcUploadProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcUploadProxy@@6B@`

## CUgcUserProxy

**class** · size 0x40 (pin) · bases `IUgcProxy` (source) · vftable `0x142d9fc58` · source `src/ms2/commonfiles/ugcdef.h:41` · status partial

RTTI `CUgcUserProxy` · TD `0x143a66aa0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` |  |
| +0x20 | `__int64` | `m_accountId` |  |
| +0x28 | `__int64` | `m_characterId` |  |
| +0x30 | `CString` | `m_strObjectName` | the interact object that shows the<br>image |
| +0x38 | `CStringW` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcUserProxy` | - | `virtual ~CUgcUserProxy()` |
| 1 | own | `Clear` | `0x14088e410` | `virtual void Clear()` |
| 2 | own | `CopyFrom` | `0x14088e480` | `virtual int CopyFrom(const`<br>`IUgcProxy* pOther)` |
| 3 | own | `Write` | `0x14088e540` | `virtual void Write(`<br>`COutputStream& stream)`<br>`const` |
| 4 | own | `Read` | `0x14088e5f0` | `virtual void Read(`<br>`CInPacket& packet)` |

### Vftable `0x142d9fc58` · subobject +0x0 · 5 slots

COL `0x14324ee18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a650` | `CUgcUserProxy::~CUgcUserProxy` | yes |
| 1 | `0x14088e410` | `CUgcUserProxy::Clear` | yes |
| 2 | `0x14088e480` | `CUgcUserProxy::CopyFrom` | yes |
| 3 | `0x14088e540` | `CUgcUserProxy::Write` | yes |
| 4 | `0x14088e5f0` | `CUgcUserProxy::Read` | yes |

Vftable symbol(s): `??_7CUgcUserProxy@@6B@`

## CUserChangeableItemHistory

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d15b80` · source `src/ms2/commonfiles/commonstruct_wa.h:266` · status partial

RTTI `CUserChangeableItemHistory` · TD `0x143a55748` · 1 RTTI vftables, 4 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_18, m_20, m_28,` | `m_30` |  |
| - | `int m_38, m_3c,` | `m_40` |  |
| - | `__int64` | `m_48` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(COutputStream*`<br>`out)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(CInPacket* in)` |

### Vftable `0x142d15b80` · subobject +0x0 · 4 slots

COL `0x1432299c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fe70` | `Unk_ScalarDeletingDtor` | - |
| 1 | `0x14026f6f0` | `CUserChangeableItemHistory::vfunc_1` | yes |
| 2 | `0x14026f770` | `CUserChangeableItemHistory::vfunc_2` | yes |
| 3 | `0x14026f850` | `CUserChangeableItemHistory::vfunc_3` | yes |

Vftable symbol(s): `??_7CUserChangeableItemHistory@@6B@`

## CUserConditionEventData

**class** · size 0xb8 (pin) · bases `CCacheData`, `CValidData<CUserConditionEventData>` (source) · vftable `0x142da3478` (base subobject) · source `src/ms2/commonfiles/userconditioneventdata.h:52` · status partial

RTTI `CUserConditionEventData` · TD `0x143a67498` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // userconditioneventdata.h - CUserConditionEventData (RTTI .?AVCUserConditionEventData@@, 0xb8 bytes): one <event> row of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CUserConditionEventData>` | 48 | -1 | 0 | 0 | 64 | - |
| 2 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CValidData<class`<br>`CUserConditionEventData>` | 40 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x30 | `int` | `m_nId` | "id" |
| +0x34 | `int` | `m_nGameEventId` | "gameEventID" |
| +0x38 | `Unk_UceMail` | `m_mail` |  |
| +0x70 | `Unk_UceNotify` | `m_notify` |  |
| +0xa8 | `MS2Ptr<CConditionCommonData>` | `m_spCondition` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUserConditionEventData` | `0x1408d25b0` | `virtual`<br>`~CUserConditionEventData(`<br>`)` |

### Vftable `0x142da3478` · subobject +0x0 · 1 slots

COL `0x143250c80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408d3890` | `CUserConditionEventData::`<br>`~CUserConditionEventData` | yes |

### Vftable `0x142da3488` · subobject +0x28 · 1 slots

COL `0x143250e08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408d3800` | `CUserConditionEventData::`<br>`~CUserConditionEventData` | yes |

Vftable symbol(s): `??_7CUserConditionEventData@@6BCCacheData@@@`, `??_7CUserConditionEventData@@6B?$CValidData@VCUserConditionEventData@@@@@`

## CUserMail

**class** · size 0xe0 (pin) · vftable unknown · source `src/ms2/commonfiles/usermail.h:46` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_00` |  |
| - | `int` | `m_04` |  |
| - | `__int64` | `m_08` |  |
| +0x10 | `ATL::CAtlArray<KeepPtr>` | `m_keeps` | , 5 slots |
| - | `__int64` | `m_30` |  |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `ATL::CAtlMap<__int64, MailPtr>` | `m_map` |  |
| +0xb0 | `MailArray` | `m_mails` |  |
| +0xd0 | `__int64` | `m_d0` |  |
| - | `int` | `m_d8` |  |
| - | `int` | `m_dc` |  |

## CVIPBenefitEffect

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142da6f00` · source `src/ms2/commonfiles/vipgoods.h:77` · status partial

RTTI `CVIPBenefitEffect` · TD `0x143a67798` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nEffectId` | "effectID" |
| +0x1c | `unsigned short` | `m_nEffectLevel` | "effectLevel" (ctor 1) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CVIPBenefitEffect` | `0x1408f56c0` | `virtual`<br>`~CVIPBenefitEffect()` |

### Vftable `0x142da6f00` · subobject +0x0 · 1 slots

COL `0x1432514f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f80f0` | `CVIPBenefitEffect::~CVIPBenefitEffect` | yes |

Vftable symbol(s): `??_7CVIPBenefitEffect@@6B@`

## CVIPBenefitItem

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142da6ef0` · source `src/ms2/commonfiles/vipgoods.h:61` · status partial

RTTI `CVIPBenefitItem` · TD `0x143a67770` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | "id" |
| +0x1c | `unsigned` | `m_nItemId` | "itemID" |
| +0x20 | `unsigned` | `m_nItemCount` | "itemCount" |
| +0x24 | `int` | `m_nItemRank` | "itemRank" (ctor 1) |
| +0x28 | `__int64` | `m_nItemPeriod` | "itemPeriod" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CVIPBenefitItem` | `0x1408f5640` | `virtual ~CVIPBenefitItem(`<br>`)` |

### Vftable `0x142da6ef0` · subobject +0x0 · 1 slots

COL `0x143251470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f8130` | `CVIPBenefitItem::~CVIPBenefitItem` | yes |

Vftable symbol(s): `??_7CVIPBenefitItem@@6B@`

## CVIPGoods

**class** · size 0xf0 (pin) · bases `CPtred` (source) · vftable `0x142da6ee0` · source `src/ms2/commonfiles/vipgoods.h:26` · status partial

RTTI `CVIPGoods` · TD `0x143a67750` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | "id" |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `CMsTime` | `m_salesStartDate` | "salesStartDate" |
| +0x30 | `CMsTime` | `m_salesEndDate` | "salesEndDate" |
| +0x40 | `__int64` | `m_nVipPeriod` | "vipPeriod" (hours in<br>the xml, seconds after<br>the load) |
| +0x48 | `int` | `m_nDisplayOrder` | "displayOrder" |
| +0x50 | `__int64` | `m_nPrice` | "price" |
| +0x58 | `__int64` | `m_nSalePrice` | "salePrice" |
| +0x60 | `int` | `m_nSaleTag` | "saleTag" |
| +0x64 | `Unk_VipPriceType` | `m_nPriceType` | "priceType" (0 / 1) |
| +0x68 | `int` | `m_nBuyLimit` | "buyLimit" |
| +0x6c | `int` | `m_nBuyLimitResetType` | "buyLimitResetType" |
| +0x70 | `ATL::CAtlArray<`<br>`unsigned>` | `m_bonusItemIds` | "bonusItemID" |
| +0x90 | `ATL::CAtlArray<`<br>`Unk_VipItemRank>` | `m_bonusItemRanks` | "bonusItemRank" |
| +0xb0 | `ATL::CAtlArray<`<br>`unsigned>` | `m_bonusItemCounts` | "bonusItemCount" |
| +0xd0 | `ATL::CAtlArray<`<br>`__int64>` | `m_bonusItemPeriods` | "bonusItemPeriod" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CVIPGoods` | `0x1408f51c0` | `virtual ~CVIPGoods()` |

### Vftable `0x142da6ee0` · subobject +0x0 · 1 slots

COL `0x1432513f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f8170` | `CVIPGoods::~CVIPGoods` | yes |

Vftable symbol(s): `??_7CVIPGoods@@6B@`

## CVIPTable

**class** · size 0x140 (pin) · bases `TSingleton<CVIPTable>`, `CValidData<CVIPTable>` (source) · vftable `0x142da6f30` (base subobject) · source `src/ms2/commonfiles/vipgoods.h:95` · status partial

RTTI `CVIPTable` · TD `0x143a67730` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CVIPTable (TSingleton at +0, CValidData at +8), 0x140 bytes. The three tables reload themselves when the xml

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CVIPTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CVIPTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab2630 |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `CVIPCachePtr` | `m_cacheGoods` |  |
| +0x50 | `CVIPCachePtr` | `m_cacheBenefitItems` |  |
| +0x60 | `CVIPCachePtr` | `m_cacheBenefitEffects` |  |
| +0x70 | `ATL::CAtlMap<unsigned,`<br>`CVIPGoodsPtr>` | `m_goods` |  |
| +0xb8 | `ATL::CAtlArray<`<br>`CVIPGoodsPtr>` | `m_goodsList` |  |
| +0xd8 | `ATL::CAtlMap<unsigned,`<br>`CVIPBenefitItemPtr>` | `m_benefitItems` |  |
| +0x120 | `ATL::CAtlArray<`<br>`CVIPBenefitEffectPtr>` | `m_benefitEffects` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CVIPTable` | `0x1408f5850` | `virtual ~CVIPTable()` |

### Vftable `0x142da6f30` · subobject +0x0 · 1 slots

COL `0x143251570` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f81b0` | `CVIPTable::~CVIPTable` | yes |

### Vftable `0x142da6f40` · subobject +0x8 · 1 slots

COL `0x1432516c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f7f60` | `CVIPTable::~CVIPTable` | yes |

Vftable symbol(s): `??_7CVIPTable@@6B?$TSingleton@VCVIPTable@@@@@`, `??_7CVIPTable@@6B?$CValidData@VCVIPTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/cviptable.h:11`

## CXORCrypter

**class** · size unknown · bases `IBufferCrypter` (source) · vftable `0x142cee460` · source `src/ms2/commonfiles/buffercryptmanager.h:26` · status partial

RTTI `CXORCrypter` · TD `0x143a546e8` · 1 RTTI vftables, 3 slots · flags: size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IBufferCrypter` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `BYTE*` | `m_pKey` | , new BYTE[2] |

### Vftable `0x142cee460` · subobject +0x0 · 3 slots

COL `0x143226d60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401cd3b0` | `CXORCrypter::Init` | - |
| 1 | `0x1401cd490` | `CXORCrypter::Encrypt` | - |
| 2 | `0x1401cd530` | `CXORCrypter::Decrypt` | - |

Vftable symbol(s): `??_7CXORCrypter@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles)

