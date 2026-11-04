# Shared game data (src/ms2/commonfiles) (T - W)

[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles) · 536 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## TiXmlNode

**class** · size 0x50 (scan) · bases `TiXmlBase` (source) · vftable `0x142d9bff8` · source `src/ms2/commonfiles/tinyxml.h:407` · status partial

RTTI `TiXmlNode` · TD `0x143a53940` · 1 RTTI vftables, 17 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TiXmlBase` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `TiXmlNode*` | `parent` |  |
| - | `NodeType` | `type` |  |
| - | `TiXmlNode*` | `firstChild` |  |
| - | `TiXmlNode*` | `lastChild` |  |
| - | `TIXML_STRING` | `value` |  |
| - | `TiXmlNode*` | `prev` |  |
| - | `TiXmlNode*` | `next` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TiXmlNode` | - | `virtual ~TiXmlNode()` |
| 1 | own | `Clone` | - | `virtual TiXmlNode* Clone() const = 0` |
| 2 | own | `Accept` | - | `virtual bool Accept( TiXmlVisitor*`<br>`visitor ) const = 0` |
| 3 | own | `StreamIn` | - | `virtual void StreamIn( std::istream*`<br>`in, TIXML_STRING* tag ) = 0` |

### Vftable `0x142d9bff8` · subobject +0x0 · 17 slots

COL `0x14324e1b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408727c0` | `TiXmlNode::~TiXmlNode` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14081b350` | `TiXmlNode::ToDocument` | - |
| 4 | `0x14081b360` | `TiXmlNode::ToDocument` | - |
| 5 | `0x14016a5a0` | `TiXmlDocument::ToElement` | - |
| 6 | `0x14016a5b0` | `TiXmlDocument::ToElement` | - |
| 7 | `0x14016a540` | `TiXmlDocument::ToComment` | - |
| 8 | `0x14016a550` | `TiXmlDocument::ToComment` | - |
| 9 | `0x14016a880` | `TiXmlDocument::ToUnknown` | - |
| 10 | `0x14016a890` | `TiXmlDocument::ToUnknown` | - |
| 11 | `0x14016a860` | `TiXmlDocument::ToText` | - |
| 12 | `0x14016a870` | `TiXmlDocument::ToText` | - |
| 13 | `0x14016a560` | `TiXmlDocument::ToDeclaration` | - |
| 14 | `0x14016a570` | `TiXmlDocument::ToDeclaration` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7TiXmlNode@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:1263`, `src/ms2/client/ms2/uiminimapeditdialog.cpp:46`, `src/ms2/commonfiles/achievedata.cpp:310`, `src/ms2/commonfiles/sounddatatable.cpp:45`

## TiXmlOutStream

**class** · size unknown · bases `TiXmlString` (source) · vftable unknown · source `src/ms2/commonfiles/tinystr.h:266` · status partial

flags: size-unknown, no-fields

## TiXmlParsingData

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/tinyxmlparser.cpp:182` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `TiXmlCursor` | `cursor` |  |
| - | `const char*` | `stamp` |  |
| - | `int` | `tabsize` |  |

## TiXmlText

**class** · size 0x58 (scan) · bases `TiXmlNode` (source) · vftable `0x142d9c1c8` · source `src/ms2/commonfiles/tinyxml.h:1190` · status partial

RTTI `TiXmlText` · TD `0x143a66468` · 1 RTTI vftables, 17 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TiXmlNode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `TiXmlBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `cdata` | true if this should be input and output as a CDATA<br>style text element |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Print` | - | `virtual void Print( FILE* cfile, int`<br>`depth ) const` |
| 1 | own | `Parse` | - | `virtual const char* Parse( const char* p,`<br>`TiXmlParsingData* data, TiXmlEncoding`<br>`encoding )` |
| 2 | own | `Accept` | - | `virtual bool Accept( TiXmlVisitor*`<br>`content ) const` |
| 3 | own | `Clone` | - | `virtual TiXmlNode* Clone() const` |
| 4 | own | `StreamIn` | - | `virtual void StreamIn( std::istream *`<br>`in, TIXML_STRING * tag )` |

### Vftable `0x142d9c1c8` · subobject +0x0 · 17 slots

COL `0x14324e080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140872800` | `TiXmlText::~TiXmlText` | - |
| 1 | `0x1408702d0` | `TiXmlText::Print` | yes |
| 2 | `0x140879050` | `TiXmlText::Parse` | yes |
| 3 | `0x14081b350` | `TiXmlNode::ToDocument` | - |
| 4 | `0x14081b360` | `TiXmlNode::ToDocument` | - |
| 5 | `0x14016a5a0` | `TiXmlDocument::ToElement` | - |
| 6 | `0x14016a5b0` | `TiXmlDocument::ToElement` | - |
| 7 | `0x14016a540` | `TiXmlDocument::ToComment` | - |
| 8 | `0x14016a550` | `TiXmlDocument::ToComment` | - |
| 9 | `0x14016a880` | `TiXmlDocument::ToUnknown` | - |
| 10 | `0x14016a890` | `TiXmlDocument::ToUnknown` | - |
| 11 | `0x140872bd0` | `TiXmlText::ToText` | - |
| 12 | `0x140872be0` | `TiXmlText::ToText` | - |
| 13 | `0x14016a560` | `TiXmlDocument::ToDeclaration` | - |
| 14 | `0x14016a570` | `TiXmlDocument::ToDeclaration` | - |
| 15 | `0x1408703f0` | `TiXmlText::Clone` | yes |
| 16 | `0x1408703c0` | `TiXmlText::Accept` | yes |

Vftable symbol(s): `??_7TiXmlText@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiwritemusicdialog.cpp:285`

## TiXmlUnknown

**class** · size 0x50 (scan) · bases `TiXmlNode` (source) · vftable `0x142d9c258` · source `src/ms2/commonfiles/tinyxml.h:1332` · status partial

RTTI `TiXmlUnknown` · TD `0x143a66418` · 1 RTTI vftables, 17 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TiXmlNode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `TiXmlBase` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Clone` | - | `virtual TiXmlNode* Clone() const` |
| 1 | own | `Print` | - | `virtual void Print( FILE* cfile, int`<br>`depth ) const` |
| 2 | own | `Parse` | - | `virtual const char* Parse( const char* p,`<br>`TiXmlParsingData* data, TiXmlEncoding`<br>`encoding )` |
| 3 | own | `Accept` | - | `virtual bool Accept( TiXmlVisitor*`<br>`content ) const` |
| 4 | own | `StreamIn` | - | `virtual void StreamIn( std::istream *`<br>`in, TIXML_STRING * tag )` |

### Vftable `0x142d9c258` · subobject +0x0 · 17 slots

COL `0x14324df78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140872840` | `TiXmlUnknown::~TiXmlUnknown` | - |
| 1 | `0x140870a60` | `TiXmlUnknown::Print` | yes |
| 2 | `0x1408797b0` | `TiXmlUnknown::Parse` | yes |
| 3 | `0x14081b350` | `TiXmlNode::ToDocument` | - |
| 4 | `0x14081b360` | `TiXmlNode::ToDocument` | - |
| 5 | `0x14016a5a0` | `TiXmlDocument::ToElement` | - |
| 6 | `0x14016a5b0` | `TiXmlDocument::ToElement` | - |
| 7 | `0x14016a540` | `TiXmlDocument::ToComment` | - |
| 8 | `0x14016a550` | `TiXmlDocument::ToComment` | - |
| 9 | `0x140872bf0` | `TiXmlUnknown::ToUnknown` | - |
| 10 | `0x140872c00` | `TiXmlUnknown::ToUnknown` | - |
| 11 | `0x14016a860` | `TiXmlDocument::ToText` | - |
| 12 | `0x14016a870` | `TiXmlDocument::ToText` | - |
| 13 | `0x14016a560` | `TiXmlDocument::ToDeclaration` | - |
| 14 | `0x14016a570` | `TiXmlDocument::ToDeclaration` | - |
| 15 | `0x1408709d0` | `TiXmlUnknown::Clone` | yes |
| 16 | `0x140870ae0` | `TiXmlUnknown::Accept` | yes |

Vftable symbol(s): `??_7TiXmlUnknown@@6B@`

## TPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/questmasktable.h:36` · status full

RTTI `names` · flags: offsets-incomplete

> // The exe's RTTI names the inner map TPtredDummy<CAtlMap<unsigned, TPtr<struct QuestMask>>>: the 16-byte CPtred

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `QuestMask*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/tableexporter.cpp:166`, `src/ms2/unnamed/unit_140a2a0a0_modelpropertycache.cpp:27`, `src/ms2/placeholder/fieldspawn.h:52`, `src/ms2/placeholder/tptr.h:8`

## TreeWatering_EmotionDay

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d415d0` · source `src/ms2/commonfiles/gameevent.h:1846` · status full

RTTI `TreeWatering_EmotionDay` · TD `0x143a5b488` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CMsTime` | `m_beginTime` |  |
| +0x28 | `CMsTime` | `m_endTime` |  |

### Vftable `0x142d415d0` · subobject +0x0 · 1 slots

COL `0x143236d28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb990` | `TreeWatering_EmotionDay::`<br>`~TreeWatering_EmotionDay` | - |

Vftable symbol(s): `??_7TreeWatering_EmotionDay@@6B@`

## TreeWatering_TreeResource

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d415e0` · source `src/ms2/commonfiles/gameevent.h:1853` · status full

RTTI `TreeWatering_TreeResource` · TD `0x143a5b4b8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_id` | key in TreeWateringContext::m_resources |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `CString` | `m_20` |  |

### Vftable `0x142d415e0` · subobject +0x0 · 1 slots

COL `0x143236da8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb9d0` | `TreeWatering_TreeResource::`<br>`~TreeWatering_TreeResource` | - |

Vftable symbol(s): `??_7TreeWatering_TreeResource@@6B@`

## TreeWatering_TreeStep

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d415c0` · source `src/ms2/commonfiles/gameevent.h:1861` · status full

RTTI `TreeWatering_TreeStep` · TD `0x143a59e00` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_step` | key in TreeWateringContext::m_steps |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `CMsTime` | `m_beginTime` |  |
| +0x30 | `CMsTime` | `m_endTime` |  |

### Vftable `0x142d415c0` · subobject +0x0 · 1 slots

COL `0x143232c90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eba10` | `TreeWatering_TreeStep::`<br>`~TreeWatering_TreeStep` | - |

Vftable symbol(s): `??_7TreeWatering_TreeStep@@6B@`

## TreeWateringContext

**class** · size 0x120 (pin) · bases `CPtred` (source) · vftable `0x142d415f0` · source `src/ms2/commonfiles/gameevent.h:1873` · status full

RTTI `TreeWateringContext` · TD `0x143a59dd0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nEventId` | key of the attend table<br>rows |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `ATL::CAtlMap<int,`<br>`MS2Ptr<`<br>`TreeWatering_TreeStep>`<br>`>` | `m_steps` |  |
| +0x68 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`TreeWatering_EmotionDay>`<br>`>` | `m_emotionDays` |  |
| +0x88 | `int` | `m_nDailyLimit` | waterings a day (attend<br>row 0x777) |
| - | `int` | `m_8c` |  |
| +0x90 | `int` | `m_90` | (a byte on the wire) |
| - | `int` | `m_94` |  |
| +0x98 | `int` | `m_nBonusLimit` | bonus waterings a day<br>(attend row 0x778) |
| - | `int` | `m_9c` |  |
| +0xa0 | `int` | `m_a0` | (a byte on the wire) |
| - | `int` | `m_a4` |  |
| +0xa8 | `ATL::CAtlMap<int,`<br>`MS2Ptr<`<br>`TreeWatering_TreeResource>`<br>`>` | `m_resources` |  |
| - | `int` | `m_f0` |  |
| - | `int` | `m_pad_f4` |  |
| +0xf8 | `CString` | `m_strTreeName` | the tree's world entity<br>name |
| +0x100 | `int` | `m_nWaterItemId` | item id looked up in the<br>inventory |
| - | `int` | `m_pad_104` |  |
| +0x108 | `CString` | `m_strStateWater` | state data name of the<br>water action |
| +0x110 | `CString` | `m_strStateBonus` | state data name of the<br>bonus action |
| +0x118 | `CString` | `m_str118` |  |

### Vftable `0x142d415f0` · subobject +0x0 · 1 slots

COL `0x143232c10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb950` | `TreeWateringContext::~TreeWateringContext` | - |

Vftable symbol(s): `??_7TreeWateringContext@@6B@`

## TShopPaymentAttr

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d7e668` · source `src/ms2/commonfiles/npcshopdata.h:45` · status full

RTTI `TShopPaymentAttr` · TD `0x143a61b48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // A price: payment type, item, icon tag and amount (RTTI .?AVTShopPaymentAttr@@, 0x38 bytes, ctor 0x1406dc170).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strIconTag` |  |
| +0x20 | `ePaymentType` | `m_eType` |  |
| +0x24 | `unsigned` | `m_nItemId` |  |
| +0x28 | `__int64` | `m_nAmount` |  |
| +0x30 | `int` | `m_nFeature` | (1: not gated) |

### Vftable `0x142d7e668` · subobject +0x0 · 1 slots

COL `0x143245348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f1180` | `TShopPaymentAttr::~TShopPaymentAttr` | - |

Vftable symbol(s): `??_7TShopPaymentAttr@@6B@`

## TSocketGemStoneBind

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d6ac40` · source `src/ms2/commonfiles/itemsocket.h:17` · status full

RTTI `names` · TD `0x143a60000` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // TSocketGemStoneInfo / TSocketGemStoneBind / TSocketGemStoneLock (RTTI names). Recovered from ?\itemsocket.cpp

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nCharacterId` |  |
| +0x20 | `CStringW` | `m_strName` |  |

### Vftable `0x142d6ac40` · subobject +0x0 · 1 slots

COL `0x143240838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140623a50` | `TSocketGemStoneBind::~TSocketGemStoneBind` | - |

Vftable symbol(s): `??_7TSocketGemStoneBind@@6B@`

## TSocketGemStoneInfo

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d6ac60` · source `src/ms2/commonfiles/itemsocket.h:48` · status full

RTTI `names` · TD `0x143a5ffd0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // TSocketGemStoneInfo / TSocketGemStoneBind / TSocketGemStoneLock (RTTI names). Recovered from ?\itemsocket.cpp

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGemId` | gemstone item id |
| +0x20 | `MS2Ptr<`<br>`TSocketGemStoneBind>` | `m_spBind` |  |
| +0x30 | `MS2Ptr<`<br>`TSocketGemStoneLock>` | `m_spLock` |  |
| +0x40 | `int` | `m_n40` | from the gemstone's<br>CItemTransfer |

### Vftable `0x142d6ac60` · subobject +0x0 · 1 slots

COL `0x1432407b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140623a90` | `TSocketGemStoneInfo::~TSocketGemStoneInfo` | - |

Vftable symbol(s): `??_7TSocketGemStoneInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:4805`

## TSocketGemStoneLock

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d6ac50` · source `src/ms2/commonfiles/itemsocket.h:30` · status full

RTTI `names` · TD `0x143a60030` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // TSocketGemStoneInfo / TSocketGemStoneBind / TSocketGemStoneLock (RTTI names). Recovered from ?\itemsocket.cpp

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nState` |  |
| +0x20 | `__int64` | `m_nExpireTime` |  |

### Vftable `0x142d6ac50` · subobject +0x0 · 1 slots

COL `0x1432408b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140623ad0` | `TSocketGemStoneLock::~TSocketGemStoneLock` | - |

Vftable symbol(s): `??_7TSocketGemStoneLock@@6B@`

## TUgcGetCostInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142da0018` · source `src/ms2/commonfiles/ugcdef.h:636` · status full

RTTI `TUgcGetCostInfo` · TD `0x143a66ea8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nBase` |  |
| +0x20 | `__int64` | `m_nCost` |  |
| +0x28 | `int` | `m_nLeft` |  |

### Vftable `0x142da0018` · subobject +0x0 · 1 slots

COL `0x14324fab8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a750` | `TUgcGetCostInfo::~TUgcGetCostInfo` | - |

Vftable symbol(s): `??_7TUgcGetCostInfo@@6B@`

## UGCCubeCategoryTable

**class** · size 0x140 (scan) · bases `TSingleton<UGCCubeCategoryTable>`, `CValidData<UGCCubeCategoryTable>`, `CCacheData` (source) · vftable `0x142d9e688` · source `src/ms2/commonfiles/ugccubecategorytable.h:160` · status partial

RTTI `CUGCCubeCategoryTable` · TD `0x143a666c0` · 3 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI CUGCCubeCategoryTable's namesake; 0x178 bytes, vftables 0x142d9e688 (TSingleton), 0x142d9e698 (CValidData, +8),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UGCCubeCategoryTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`UGCCubeCategoryTable>` | 8 | -1 | 0 | 0 | 77 | yes |
| 3 | `CCacheData` | 16 | -1 | 0 | 1 | 64 | yes |
| 4 | `CPtred` | 16 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `class` | `TabInfo` |  |
| static | `bool` | `s_bInit` |  |
| +0x38 | `MenuArrayPtr` | `m_menus` |  |
| +0x48 | `SortArrayPtr` | `m_sorts` |  |
| +0x58 | `TabMap` | `m_tabs` | tab tree per category |
| +0xa0 | `InteriorMap` | `m_interiors` | default interior per<br>category |
| +0xe8 | `InteriorMap` | `m_bonusInteriors` | only the ones with a<br>housing bonus |
| +0x130 | `std::set<unsigned`<br>`int>` | `m_tabCategories` | every category a tab<br>leaf refers to |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UGCCubeCategoryTable` | `0x140886380` | `virtual`<br>`~UGCCubeCategoryTable(`<br>`)` |

### Vftable `0x142d9e688` · subobject +0x0 · 1 slots

COL `0x14324e798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140889460` | `UGCCubeCategoryTable::~UGCCubeCategoryTable` | yes |

### Vftable `0x142d9e698` · subobject +0x8 · 1 slots

COL `0x14324e8f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140889080` | `UGCCubeCategoryTable::~UGCCubeCategoryTable` | yes |

### Vftable `0x142d9e6a8` · subobject +0x10 · 1 slots

COL `0x14324e920` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14088908c` | `UGCCubeCategoryTable::~UGCCubeCategoryTable` | yes |

*Nested types:* `MenuInfo`, `SortInfo`, `TabInfo`, `Interior`

## UgcItemIcon::CallBackData

**class** · size 0x40 (pin) · bases `CPtred` (source) · namespace `UgcItemIcon` · vftable `0x142d9fd18` · source `src/ms2/commonfiles/ugcdef.h:123` · status partial

RTTI `CallBackData` · TD `0x143a66b40` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` |  |
| +0x20 | `MS2Ptr<CMeratMarketSchCond>` | `m_spCond` |  |
| +0x30 | `__int64` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CallBackData` | `0x14088f450` | `virtual ~CallBackData()` |

### Vftable `0x142d9fd18` · subobject +0x0 · 1 slots

COL `0x14324f040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a690` | `CallBackData::UgcItemIcon::~UgcItemIcon` | - |

Vftable symbol(s): `??_7CallBackData@UgcItemIcon@@6B@`

## UGCMapBlock

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142da1bf8` · source `src/ms2/commonfiles/ugcmapoptions.h:79` · status full

RTTI `UGCMapBlock` · TD `0x143a67290` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI UGCMapBlock, 0x40 bytes.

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
| - | `int` | `m_n30` |  |
| - | `CStringA` | `m_str38` |  |

### Vftable `0x142da1bf8` · subobject +0x0 · 1 slots

COL `0x1432506b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b75f0` | `UGCMapBlock::~UGCMapBlock` | - |

## UGCMapBlueprintInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142da0058` · source `src/ms2/commonfiles/ugcdef.h:662` · status full

TD `0x143a67028` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x20 | `CString` | `m_strName` |  |
| +0x28 | `__int64` | `m_nTime` |  |

### Vftable `0x142da0058` · subobject +0x0 · 1 slots

COL `0x14324ff30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a790` | `UGCMapBlueprintInfo::~UGCMapBlueprintInfo` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:503`, `src/ms2/unnamed/unit_140fa9eb0_uihomesaveslotdialog.cpp:66`

## UgcMapCommendationGMEvent

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d4de98` · source `src/ms2/commonfiles/gamerule.h:130` · status full

RTTI `UgcMapCommendationGMEvent` · TD `0x143a5c1c0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` |  |
| - | `__int64` | `m_20` |  |
| - | `CStringW` | `m_28` |  |

### Vftable `0x142d4de98` · subobject +0x0 · 1 slots

COL `0x143238de8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14049f6f0` | `UgcMapCommendationGMEvent::`<br>`~UgcMapCommendationGMEvent` | - |

Vftable symbol(s): `??_7UgcMapCommendationGMEvent@@6B@`

## UGCMapDesignInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142da0048` · source `src/ms2/commonfiles/ugcdef.h:651` · status full

TD `0x143a67000` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x20 | `CString` | `m_strName` |  |
| +0x28 | `__int64` | `m_nTime` |  |

### Vftable `0x142da0048` · subobject +0x0 · 1 slots

COL `0x14324feb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a7d0` | `UGCMapDesignInfo::~UGCMapDesignInfo` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:494`

## UGCMapEnterBlockInfo

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142da1be8` · source `src/ms2/commonfiles/ugcmapoptions.h:67` · status full

RTTI `UGCMapEnterBlockInfo` · TD `0x143a67260` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI UGCMapEnterBlockInfo, 0x28 bytes (scenestategame.cpp's Unk_MyPCPortalLock).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_n18` |  |
| - | `int` | `m_n20` |  |

### Vftable `0x142da1be8` · subobject +0x0 · 1 slots

COL `0x143250630` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b7630` | `UGCMapEnterBlockInfo::~UGCMapEnterBlockInfo` | - |

## UGCMapOptions

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142da1bb8` · source `src/ms2/commonfiles/ugcmapoptions.h:21` · status full

RTTI `UGCMapOptions` · TD `0x143a671e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI UGCMapOptions, 0x80 bytes (vftable 0x142da1bb8: the dtor slot only).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `unsigned char` | `m_n48` | (default 10) |
| +0x49 | `unsigned char` | `m_n49` | (default 5) |
| +0x50 | `std::map<Unk_CMISKindB, unsigned`<br>`char>` | `m_byteOptions` |  |
| +0x60 | `std::map<Unk_CMISKindB, int>` | `m_intOptions` |  |
| +0x70 | `int` | `m_n70` |  |
| +0x74 | `int` | `m_n74` |  |
| +0x78 | `int` | `m_n78` |  |
| +0x7c | `float` | `m_f7c` | (default 1) |

### Vftable `0x142da1bb8` · subobject +0x0 · 1 slots

COL `0x1432504b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b7670` | `UGCMapOptions::~UGCMapOptions` | - |

## UGCMapPackageInfo

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142da1f20` · source `src/ms2/commonfiles/ugcmappackageinfo.h:16` · status full

RTTI `UGCMapPackageInfo` · TD `0x143a67330` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <cube> row. RTTI UGCMapPackageInfo, 0x38 bytes; vftable 0x142da1f20 (CPtred's slot).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nItemId` | "itemID" |
| +0x1c | `int` | `m_nItemCount` | "itemCount" (default 1) |
| +0x20 | `Unk_Int3` | `m_offsetCubePoint` | "offsetCubePoint3" ("x,y,z") |
| +0x2c | `float` | `m_fRotation` | "rotation" |
| +0x30 | `int` | `m_nWallDir` | "wallDir" |
| +0x34 | `bool` | `m_bNotPlace` | "isNotPlace" |

### Vftable `0x142da1f20` · subobject +0x0 · 1 slots

COL `0x1432508b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408ba710` | `UGCMapPackageInfo::~UGCMapPackageInfo` | - |

## Unk_140166410

**class** · size unknown · bases `CFeatureManager` (source) · vftable unknown · source `src/ms2/commonfiles/achievedata.cpp:325` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_140166430

**class** · size unknown · bases `CItemOptionTable` (source) · vftable unknown · source `src/ms2/commonfiles/itemsocket.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_1401a9d70

**class** · size unknown · bases `CStringTable` (source) · vftable unknown · source `src/ms2/commonfiles/arcademaindata.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_140203550

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/statesyncobject.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `T minimum,` | `maximum` |  |

## Unk_140277000

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `m_next` |  |
| - | `i64` | `m_prev` |  |
| - | `char` | `m_10[8]` |  |
| +0x18 | `char` | `m_color` |  |
| +0x19 | `char` | `m_isNil` |  |
| - | `char` | `m_1a[2]` |  |
| +0x1c | `Unk_TreeValue` | `m_value` |  |

## Unk_140277690

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.cpp:46` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `m_0` |  |
| - | `i64` | `m_cursor` |  |
| +0x10 | `i64` | `m_alloc` |  |

## Unk_1402c41d0

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:28` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c4220

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:29` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c4270

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:30` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c42c0

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:31` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c4310

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:32` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c4360

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:33` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c43a0

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:34` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c43f0

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:35` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c4450

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:36` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c44b0

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:37` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c4510

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:38` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c4570

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:39` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c45d0

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:40` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c4630

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:41` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c4690

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:42` · status stub

flags: placeholder-name, size-unknown

## Unk_1402c46f0

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/constraints.h:43` · status stub

flags: placeholder-name, size-unknown

## Unk_1403ed190

**class** · size unknown · bases `CGameEventValueExchangeScrollSale` (source) · vftable unknown · source `src/ms2/commonfiles/itemexchangescrolltable.cpp:43` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_1405e74c0

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/itemoptiondata.h:316` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nItemId` |  |
| +0x1c | `int` | `m_nRank` |  |
| - | `int` | `m_n20` |  |
| - | `int` | `m_n24` |  |
| +0x28 | `MS2Ptr<CItemOption>` | `m_spSource` |  |
| +0x38 | `MS2Ptr<CItemOption>` | `m_spResult` |  |
| +0x48 | `int` | `m_nMode` | 0: keep the source's stats,<br>1: roll |
| +0x4c | `int` | `m_nRoll` | 0: the result is a copy of<br>the source |
| +0x50 | `std::vector<std::`<br>`pair<int, int> >` | `m_vLocked` | (special, stat) pairs kept<br>from the source |
| +0x68 | `Unk_ProbabilityLog` | `m_vLogs` |  |

## Unk_1406583d0

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/logstring.h:22` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_1406aeee0

**class** · size unknown · bases `Unk_LaunchOptions` (source) · vftable unknown · source `src/ms2/commonfiles/dungeonroom.cpp:172` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_140801790

**struct** · size 0x80 (pin) · vftable unknown · source `src/ms2/commonfiles/skillleveldata.cpp:221` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_n00` |  |
| - | `int m_n08, m_n0c,` | `m_n10` |  |
| - | `short` | `m_s14` |  |
| - | `int` | `m_n18` |  |
| - | `Unk_PDVec3 m_v1c, m_v28,` | `m_v34` |  |
| - | `int` | `m_n40` |  |
| - | `float` | `m_f44` |  |
| - | `bool` | `m_b48` |  |
| - | `int m_n4c,` | `m_n50` |  |
| - | `__int64` | `m_n58` |  |
| - | `bool` | `m_b60` |  |
| - | `int` | `m_n64` |  |
| - | `CString` | `m_str68` |  |
| - | `bool` | `m_b70` |  |
| - | `__int64` | `m_n78` |  |

## Unk_A28

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:866` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `pad[5]` |  |
| - | `void*` | `p28` |  |

## Unk_AbIn

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/adbannerdata.h:20` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual unsigned short vfunc_2()` |

## Unk_AbOut

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/adbannerdata.h:13` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(unsigned short n)` |

## Unk_AchieveReward

**struct** · size 0x60 (pin) · vftable unknown · source `src/ms2/commonfiles/achievedata.h:19` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nType` | (1 item, 2 title, 3<br>statpoint, 4 skillpoint,<br>...) |
| +0x04 | `unsigned` | `m_nCode` |  |
| +0x08 | `unsigned` | `m_nValue` |  |
| +0x0c | `int` | `m_nRank` | (1 by default) |
| +0x10 | `long` | `m_nSubJob` | (1 by default) |
| - | `int` | `m_pad_14` |  |
| +0x18 | `ATL::CAtlMap<CStringA,`<br>`CStringA, ATL::`<br>`CStringElementTraitsI<`<br>`CStringA> >` | `m_mapExtra` |  |

## Unk_AdbArray

**class** · size unknown · bases `ATL::CAtlArray<Unk_AdbPtr>` (source) · vftable unknown · source `src/ms2/commonfiles/adbannerdata.h:78` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_AdbPtr

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/adbannerdata.h:55` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `AdBannerData*` | `m_p` |  |

## Unk_AdditionalFlags

**class** · size unknown · bases `StanceTable` (source) · vftable unknown · source `src/ms2/commonfiles/additionalactionadditional.cpp:376` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_AdditionalOwner

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/additionalactionadditional.h:692` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n0` |  |
| - | `int` | `m_n4` |  |
| - | `int` | `m_n8` |  |

## Unk_AdditionalState

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/additionalactionadditional.h:702` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n0` |  |
| - | `int` | `m_n4` |  |
| - | `int` | `m_n8` |  |
| - | `short` | `m_nC` |  |
| - | `int` | `m_n10` |  |
| - | `int` | `m_n14` | sent as a byte |

## Unk_AdditionalValue

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/additionalactionadditional.h:715` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_n0` |  |

## Unk_ALValue

**struct** · size 0x30 (comment) · vftable unknown · source `src/ms2/commonfiles/adventureleveltablehelper.h:84` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned long long` | `m_v` |  |

## Unk_Arr

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:443` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `data` |  |
| - | `u64` | `size` |  |
| - | `u64` | `capacity` |  |
| - | `int` | `growBy` |  |

## Unk_Arr24

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:1003` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_E24*` | `data` |  |
| - | `u64` | `size` |  |

## Unk_AsOut

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/shopcategorytable.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nMovieId` |  |
| +0x20 | `Scaleform::GFx::Value` | `m_value` |  |

## Unk_At10

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:927` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad[2]` |  |
| - | `Unk_At8` | `m` |  |

## Unk_At8

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:926` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `char` | `m[8]` |  |

## Unk_AttendGiftDataGroup

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameeventcontext.h:28` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_AttendPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/attendgiftdatagroup.h:16` · status full

RTTI `TPtr` · flags: placeholder-name, offsets-incomplete

> // 16-byte intrusive smart pointer (RTTI TPtr<T>; field 0 unused, field 1 the pointee) to a CPtred-derived object.

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiattendgiftdialog.cpp:99`

## Unk_BackoutA

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_backout.h:6` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 first, last,` | `al` |  |

## Unk_BackoutB

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_backout.h:11` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 first, last,` | `al` |  |

## Unk_BackoutC

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_backout.h:16` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 first, last,` | `al` |  |

## Unk_BackoutD

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_backout.h:21` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 first, last,` | `al` |  |

## Unk_BackoutE

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_backout.h:26` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 first, last,` | `al` |  |

## Unk_BackUpItem

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/ugcbuildvalidator.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BanChange

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/dynamicbanwordmanager.h:21` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `BannedWordData` | `data` |  |
| - | `int` | `mode` |  |

## Unk_BanConfig

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstringtable.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_0[8]` |  |
| - | `Unk_BanFlags` | `m_8` |  |

## Unk_BanConstTable

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstringtable.cpp:139` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x9cb0]` |  |
| +0x9cb0 | `Unk_ConstVal` | `m_nameMin` |  |
| +0x9d08 | `Unk_ConstVal` | `m_nameMax` |  |
| +0x9d60 | `Unk_ConstVal` | `m_guildNameMin` |  |
| +0x9db8 | `Unk_ConstVal` | `m_guildNameMax` |  |
| - | `char` | `m_pad_9e10[0x9ec0 - 0x9e10]` |  |
| +0x9ec0 | `Unk_ConstVal` | `m_cNameMin` |  |
| +0x9f18 | `Unk_ConstVal` | `m_cNameMax` |  |
| +0x9f70 | `Unk_ConstVal` | `m_wideTextMax` |  |
| - | `char` | `m_pad_9fc8[0xa0c0 - 0x9fc8]` |  |
| +0xa0c0 | `Unk_ConstVal` | `m_dNameMin` |  |
| +0xa118 | `Unk_ConstVal` | `m_dNameMax` |  |
| +0xa170 | `Unk_ConstVal` | `m_eNameMin` |  |
| +0xa1c8 | `Unk_ConstVal` | `m_eNameMax` |  |

## Unk_BannerCfg

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemgem.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x3050]` |  |
| +0x3050 | `Unk_IdleChance m_slot0, m_slot1,`<br>`m_slot2, m_slot3, m_slot4, m_slot5,`<br>`m_slot6, m_slot7, m_slot8,` | `m_slot9` |  |

*Other unit-local views:* `src/ms2/client/ms2/uibanner.cpp:44`

## Unk_BannerSN

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/ugcdef.cpp:986` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

> // The banner serial / upload serial pair of a banner upload (no RTTI; two byte-identical copies, 0x140891300 / 0x140891490).

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nBannerSN` |  |
| - | `unsigned __int64` | `m_nUploadSN` |  |

## Unk_BannerSN2

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/ugcdef.cpp:1026` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nBannerSN` |  |
| - | `unsigned __int64` | `m_nUploadSN` |  |

## Unk_BanPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/dynamicbanwordmanager.h:27` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_BanReader

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/dynamicbanwordmanager.h:9` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual unsigned short vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual unsigned vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual __int64 vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual CStringW vfunc_8()` |

## Unk_BanWriter

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/dynamicbanwordmanager.h:10` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(unsigned char)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(unsigned short)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(unsigned)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(__int64)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(const CStringW&)` |

## Unk_BasketNode

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/ugcdef.cpp:114` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x30 - 0x18]` |  |
| +0x30 | `CStringA` | `m_strItems` |  |
| - | `int` | `m_pad_38` |  |
| +0x3c | `int` | `m_nCount` |  |
| +0x40 | `ATL::CAtlList<MS2Ptr<`<br>`Unk_BasketNode> >` | `m_children` |  |

## Unk_BeautyGroupRef

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/npcshopdata.h:260` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| +0x08 | `CBeautyShopItemGroup*` | `m_p` |  |

## Unk_BindHost

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:1934` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk00` |  |
| - | `void*` | `m_unk08` |  |
| - | `volatile long` | `m_nRefs` |  |

## Unk_BindHostPtr

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:1942` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_BindHost*` | `m_pHost` |  |

## Unk_BingoNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameeventcontext.h:323` · status stub

flags: placeholder-name, size-unknown

## Unk_BlockPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/blockchecker.h:17` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_BlockRecord

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/blockchecker.h:5` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_18` |  |
| +0x20 | `__int64` | `id` |  |
| +0x28 | `int` | `kind` |  |
| - | `int` | `m_2c` |  |
| - | `void*` | `m_30` |  |
| - | `void*` | `m_38` |  |
| +0x40 | `__int64` | `expiry` |  |

## Unk_BmBoxPtr

**class** · size 0x18 (comment) · vftable unknown · source `src/ms2/commonfiles/blackmarketitemoption.h:110` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_BmItemData

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/blackmarketitemoption.h:231` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad18[0x120]` |  |
| +0x138 | `unsigned int` | `m_nGroup` |  |

## Unk_BmNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/blackmarketitemoption.h:23` · status stub

flags: placeholder-name, size-unknown

## Unk_BmPriceMgr

**class** · size unknown · bases `CLua` (source) · vftable unknown · source `src/ms2/commonfiles/blackmarketitemoption.cpp:159` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BmPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/blackmarketitemoption.h:32` · status full

RTTI `TPtr` · flags: placeholder-name, offsets-incomplete

> // 16-byte intrusive smart pointer (RTTI TPtr<T>; field 0 unused, field 1 the pointee) to a CPtred-derived object.

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_BreakEnhance

**class** · size unknown · bases `CItemSocket` (source) · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.cpp:89` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BreakFlags

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.cpp:108` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `CContentShutdown` | `flags` |  |

## Unk_BreakIngredient

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| +0x20 | `unsigned` | `count` |  |

## Unk_BreakIngredients

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.cpp:92` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |

## Unk_BreakInput

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.h:9` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual unsigned short vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual unsigned vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual __int64 vfunc_4()` |

## Unk_BreakOutput

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.h:11` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(unsigned char)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(unsigned short)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(unsigned)` |

## Unk_BreakPacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.h:10` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `Unk_BreakInput` | `input` |  |

## Unk_BreakPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.h:12` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_BreakRecipe

**class** · size unknown · bases `CLua` (source) · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_BreakTemplate

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itembreakmanager.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| - | `void*` | `p18` |  |
| - | `void*` | `p20` |  |
| - | `void*` | `p28` |  |
| - | `void*` | `p30` |  |
| - | `void*` | `p38` |  |
| - | `void*` | `p40` |  |
| - | `void*` | `p48` |  |
| - | `void*` | `p50` |  |
| - | `void*` | `p58` |  |
| - | `void*` | `p60` |  |
| - | `void*` | `p68` |  |
| - | `void*` | `p70` |  |
| - | `void*` | `p78` |  |
| - | `void*` | `p80` |  |
| - | `void*` | `p88` |  |
| - | `void*` | `p90` |  |
| - | `void*` | `p98` |  |
| - | `void*` | `pa0` |  |
| - | `void*` | `pa8` |  |
| - | `void*` | `pb0` |  |
| - | `void*` | `pb8` |  |
| - | `void*` | `pc0` |  |
| - | `void*` | `pc8` |  |
| - | `void*` | `pd0` |  |
| - | `void*` | `pd8` |  |
| - | `void*` | `pe0` |  |
| - | `void*` | `pe8` |  |
| - | `void*` | `pf0` |  |
| - | `void*` | `pf8` |  |
| - | `void*` | `p100` |  |
| - | `void*` | `p108` |  |
| - | `void*` | `p110` |  |
| - | `void*` | `p118` |  |
| - | `void*` | `p120` |  |
| - | `void*` | `p128` |  |
| - | `void*` | `p130` |  |
| +0x138 | `unsigned short` | `category` |  |

## Unk_BstrBlock

**struct** · size 0x18 (comment) · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:1985` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pData` |  |
| - | `void*` | `m_unk08` |  |
| - | `int` | `m_nRefs` |  |

## Unk_BstrHolder

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:1892` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `BSTR` | `m_bstr` |  |
| - | `char*` | `m_pszNarrow` |  |

## Unk_BstrHolderRef

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:1900` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_BstrHolder*` | `m_pHolder` |  |

## Unk_BuddyInputBase

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/buddy.cpp:16` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual unsigned vfunc_0()` |

## Unk_BuddyReadStream

**class** · size unknown · bases `CInputStream` (source) · vftable unknown · source `src/ms2/commonfiles/buddy.cpp:18` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `ReadBool` | - | `virtual bool ReadBool()` |
| 1 | own | `ReadUInt8` | - | `virtual unsigned char`<br>`ReadUInt8()` |
| 2 | own | `ReadInt16` | - | `virtual short ReadInt16()` |
| 3 | own | `ReadInt32` | - | `virtual int ReadInt32()` |
| 4 | own | `ReadInt64` | - | `virtual __int64 ReadInt64()` |
| 5 | own | `ReadFloat` | - | `virtual float ReadFloat()` |
| 6 | own | `ReadUnicodeStringA` | - | `virtual CString`<br>`ReadUnicodeStringA()` |
| 7 | own | `ReadString` | - | `virtual CString ReadString(`<br>`)` |
| 8 | own | `ReadUnicodeString` | - | `virtual CStringW`<br>`ReadUnicodeString()` |
| 9 | own | `ReadBytes` | - | `virtual void ReadBytes(void*`<br>`data, int count)` |
| 10 | own | `ReadVector3` | - | `virtual Vector3 ReadVector3(`<br>`)` |
| 11 | own | `ReadVector3Short` | - | `virtual Vector3`<br>`ReadVector3Short()` |
| 12 | own | `ReadShortX10` | - | `virtual float ReadShortX10()` |
| 13 | own | `ReadShortX100` | - | `virtual float ReadShortX100(`<br>`)` |
| 14 | own | `ReadShortScaled` | - | `virtual float ReadShortScaled(`<br>`int scale)` |
| 15 | own | `ReadShortDiv10` | - | `virtual float ReadShortDiv10(`<br>`)` |
| 16 | own | `ReadShortDivScaled` | - | `virtual float`<br>`ReadShortDivScaled(int`<br>`scale)` |

## Unk_BuffPtrView

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/clubcommon.cpp:1538` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` |  |

## Unk_CacheDataArray

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/cachedata.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<CCacheData>` | `m_array` |  |

## Unk_CacheListener

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/cachedata.cpp:68` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_CacheListener` | - | `virtual ~Unk_CacheListener(`<br>`)` |
| 1 | own | `Clone` | - | `virtual Unk_CacheListener*`<br>`Clone() = 0` |
| 2 | own | `OnChanged` | - | `virtual void OnChanged(`<br>`CString strPath, FILETIME`<br>`kTime) = 0` |

## Unk_CacheListenerPtr

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/cachedata.cpp:75` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CacheListener*` | `m_p` |  |

## Unk_CashAttendEntry

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/gameeventcontext.h:26` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_CashEnumTable

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonenum.cpp:1127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x30]` |  |

## Unk_CashReader

**class** · size unknown · bases `CIOBuffer`, `CInputStream` (source) · vftable unknown · source `src/ms2/commonfiles/cashproductdata.h:11` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_CaSlot

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/characterability.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |

## Unk_CaState

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/characterability.cpp:61` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x6c60]` |  |
| - | `Unk_CaSlot` | `m_slot` |  |

## Unk_CaSwitches

**class** · size unknown · bases `CFeatureManager` (source) · vftable unknown · source `src/ms2/commonfiles/characterability.cpp:52` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ChapterReward

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/chapterbooktable.h:18` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nType` |  |
| +0x04 | `int` | `m_nValue` | point count (types 2, 3) |
| +0x08 | `ItemEntity` | `m_item` | the item (type 1) |
| +0x38 | `long` | `m_nKind` | skill point kind (1 / 2) |

## Unk_CharBookMarkOwner

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/ugcdef.cpp:109` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CharUploadSNs

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/ugcdef.cpp:1066` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

> // The upload serials of a character (no RTTI).

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<__int64>` | `m_serials` |  |
| - | `CStringW` | `m_strCharName` |  |

## Unk_CommonBytes4

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wb.h:14` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `raw` |  |

## Unk_CommonCachedPacket

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct.h:45` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `sequence` |  |
| - | `COutPacketPtr` | `packet` |  |

## Unk_CommonFourInts

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct.h:35` · status full

flags: placeholder-name, no-fields

## Unk_CommonIntPair

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/skillconfig.h:41` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_first` |  |
| - | `int` | `m_second` |  |

## Unk_CommonLog

**class** · size unknown · bases `CLogString` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/commonfiles/commonstruct_wc.cpp:70`, `src/ms2/commonfiles/dungeonroom.cpp:139`, `src/ms2/commonfiles/gameevent.cpp:316`

## Unk_CommonOwner

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct.h:8` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `id` |  |
| - | `int` | `kind` |  |
| - | `__int64` | `alternate` |  |

## Unk_CommonPacket

**class** · size 0x38 (pin) · bases `COutPacket` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct.h:42` · status full

flags: placeholder-name, no-fields

## Unk_CommonPrice

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/commonpricerecord.h:12` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_type` | (one byte on the wire) |
| +0x04 | `int` | `m_subType` | (one byte on the wire) |
| +0x08 | `__int64` | `m_amount` |  |

## Unk_CommonPriceList

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/commonpricerecord.h:29` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<Unk_CommonPrice>` | `m_prices` |  |

## Unk_CommonPriceRecord

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/commonpricerecord.h:43` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_CommonPrice` | `m_price` |  |
| +0x10 | `__int64` | `m_usedTime` |  |

## Unk_CommonPriceRecordList

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/commonpricerecord.h:61` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<Unk_CommonPriceRecord>` | `m_records` |  |

## Unk_CommonResendQueue

**class** · size 0x68 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct.h:52` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| - | `int` | `m_totalBytes` |  |
| - | `volatile unsigned` | `m_lastPacketSeq` |  |
| +0x38 | `ATL::CAtlList<Unk_CommonCachedPacket>` | `m_packets` |  |

## Unk_CommonTimedMap

**class** · size 0x50 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct.h:24` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `selected` |  |
| - | `ATL::CAtlMap<int,__int64>` | `times` |  |

## Unk_CommonVec2

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:92` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x,` | `y` |  |

## Unk_CommonVec3

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_CommonWireRecord

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct.h:15` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `float` | `extra` |  |

## Unk_CompareStat

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/additionalactionadditional.h:194` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_f0` |  |
| - | `int` | `m_n4` | -1 |
| - | `int` | `m_n8` |  |
| - | `int` | `m_nC` |  |

## Unk_CompressedStream

**class** · size 0x88 (pin) · vftable unknown · source `src/ms2/commonfiles/stream.h:132` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CByteBuffer` | `m_raw` |  |
| - | `CByteBuffer` | `m_compressed` |  |
| +0x80 | `unsigned` | `m_threshold` |  |
| +0x84 | `bool` | `m_useCompression` |  |

## Unk_ConstraintPoint

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:24` · status full

flags: placeholder-name

## Unk_ConstructionKey

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/gamerule.h:150` · status partial

flags: placeholder-name, assumed-names, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_id` |  |
| - | `int` | `m_value` |  |

## Unk_ConstVal

**class** · size 0x58 (comment) · vftable unknown · source `src/ms2/commonfiles/commonstringtable.cpp:138` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x58]` |  |

## Unk_CountedContainer

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/guilddef_5.cpp:304` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `data` |  |
| - | `unsigned __int64` | `count` |  |

## Unk_Crc32

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/pcdata.cpp:27` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_vfptr` |  |
| - | `unsigned` | `m_nCrc` |  |
| - | `unsigned` | `m_pad` |  |

## Unk_CrsLog

**class** · size unknown · bases `CLogString` (source) · vftable unknown · source `src/ms2/commonfiles/clientreconnectionstructs.cpp:22` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_CsIngVal

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_4.cpp:192` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_IngRef*` | `first` |  |
| - | `Unk_IngRef*` | `last` |  |
| - | `Unk_IngRef*` | `end` |  |

## Unk_CsVecView

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_4.cpp:193` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_CsPtredPair` | `m_alloc` |  |

## Unk_CuArrayView

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:1841` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pData` |  |
| - | `size_t` | `m_nSize` |  |

## Unk_CubeBoxPtr

**class** · size 0x18 (comment) · vftable unknown · source `src/ms2/commonfiles/ugccubecategorytable.h:92` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_CubeNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/ugccubecategorytable.h:24` · status stub

flags: placeholder-name, size-unknown

## Unk_CubePtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/ugccubecategorytable.h:33` · status full

RTTI `TPtr` · flags: placeholder-name, offsets-incomplete

> // 16-byte intrusive smart pointer (RTTI TPtr<T>; field 0 unused, field 1 the pointee) to a CPtred-derived object.

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_DayItemContext

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/gameeventcontext.h:231` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<`<br>`unsigned>` | `m_itemIds` |  |
| - | `int` | `m_38` |  |
| +0x3c | `int` | `m_weekends` |  |
| +0x40 | `int` | `m_weekdays` |  |
| +0x44 | `int` | `m_customized` |  |
| +0x48 | `ATL::CAtlArray<int>` | `m_customizedDays` | CTime days of the week |
| +0x68 | `ATL::CAtlArray<`<br>`MS2Ptr<Period>>` | `m_periods` |  |

*Nested types:* `Period`

## Unk_DayTime

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/timeutil.h:78` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_seconds` |  |

## Unk_DefenseScore

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/luautil.h:59` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_00` |  |
| - | `int` | `m_04_pad` |  |
| - | `long long` | `m_08` |  |
| - | `long long` | `m_10` |  |
| - | `long long` | `m_18` |  |
| - | `long long` | `m_20` |  |
| - | `long long` | `m_28` |  |
| - | `long long` | `m_30` |  |
| - | `float` | `m_38` |  |
| - | `float` | `m_3c` |  |
| - | `float` | `m_40` |  |
| - | `float` | `m_44` |  |
| - | `float` | `m_48` |  |
| - | `float` | `m_4c` |  |
| - | `float` | `m_50` |  |
| - | `float` | `m_54` |  |
| - | `float` | `m_58` |  |
| - | `float` | `m_5c` |  |
| - | `float` | `m_60` |  |
| - | `float` | `m_64` |  |
| - | `long long` | `m_68` |  |
| - | `long long` | `m_70` |  |

## Unk_DropItemData

**class** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/commonfiles/itemdroptable.cpp:191` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_DtA30

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:881` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `pad[3]` |  |
| - | `CString` | `s` |  |

## Unk_DtArr20

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:916` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `pad` |  |
| - | `ATL::CAtlArray<Unk_Z16i>` | `arr` |  |

## Unk_DtArr38

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:913` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `pad[4]` |  |
| - | `i64` | `arr[1]` |  |

## Unk_DTCtxArg

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameeventdtreward.h:69` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `T*` | `m_p` |  |

## Unk_DTCtxPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameeventdtreward.h:16` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `T*` | `m_p` |  |

## Unk_DtSk20

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:922` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `s` |  |
| - | `char` | `cfg[8]` |  |

## Unk_DtSk28

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:919` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `pad[1]` |  |
| - | `CStringW` | `s` |  |
| - | `char` | `cfg[8]` |  |

## Unk_DtW30

**struct** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:880` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `pad[3]` |  |
| - | `CStringW` | `s` |  |

## Unk_DungeonTimedValue

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/dungeonrecord.h:16` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `T` | `value` | +0 |
| - | `__int64` | `expire` | +8 |

## Unk_DynSetRef

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/dynamicactiondata.h:20` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `Set*` | `m_p` |  |

## Unk_E16

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wd.h:24` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64 a,` | `b` |  |

*Other unit-local views:* `src/ms2/commonfiles/commonstruct_2.cpp:1000`, `src/ms2/commonfiles/questdata.cpp:187`, `src/ms2/unnamed/unit_1404f01e0_iteratorcomparators.cpp:63`

## Unk_E24

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:1001` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64 a, b,` | `c` |  |

## Unk_EnchantHistory

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/itemenchantinfo.h:69` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `itemId` |  |
| - | `int` | `extra` |  |

## Unk_EnchantItemData

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/enchantscrolldata.h:49` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_000[0x290]` |  |
| +0x290 | `CStringW` | `m_strFunction` | "EnchantScroll" for scroll items |
| - | `void*` | `m_pad_298` |  |
| - | `void*` | `m_pad_2a0` |  |
| - | `void*` | `m_pad_2a8` |  |
| +0x2b0 | `char` | `m_params` | the function params (Unk_CommandArgs) |

## Unk_EnchantKeyTraits

**struct** · size unknown · bases `ATL::CElementTraits<int>` (source) · vftable unknown · source `src/ms2/commonfiles/itemenchantinfo.h:78` · status partial

flags: placeholder-name, size-unknown

## Unk_EnchantPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemenchantinfo.h:23` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_EnchantRates

**class** · size unknown · bases `CItemEnchantUtil` (source) · vftable unknown · source `src/ms2/commonfiles/item.cpp:88` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/commonfiles/itemoptiondata_3.cpp:137`

## Unk_EnchantRead

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemenchantinfo.h:15` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual bool vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual __int64 vfunc_4()` |

*Other unit-local views:* `src/ms2/unnamed/unit_140266860_sharedptredrecords.cpp:28`

## Unk_EnchantStatSet

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/itemenchantlimittable.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nUnk18` |  |
| +0x20 | `Unk_EnchantMap` | `m_stats` |  |

## Unk_EnchantWrite

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemenchantinfo.h:7` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0(bool)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(unsigned char)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(int)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(__int64)` |

*Other unit-local views:* `src/ms2/unnamed/unit_140266860_sharedptredrecords.cpp:19`

## Unk_EpicRestartRange

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/gamerule.h:112` · status partial

flags: placeholder-name, assumed-names, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_lo` |  |
| - | `unsigned` | `m_hi` |  |

## Unk_EventBase

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:21` · status stub

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/commonfiles/usereventcontext.h:22`

## Unk_EventCore

**struct** · size 0x50 (pin) · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:54` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CMsTime` | `time` |  |
| - | `int` | `mode` |  |

## Unk_EventCounters

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:129` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| - | `void*` | `p18` |  |
| - | `void*` | `p20` |  |
| +0x28 | `__int64` | `value` |  |

## Unk_EventExtra

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:69` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_0,` | `m_8` |  |

## Unk_EventHolder

**struct** · size unknown · bases `CPtred`, `Unk_EventPayload` (source) · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:8` · status partial

flags: placeholder-name, size-unknown

## Unk_EventItem

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:63` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `rarity` |  |
| - | `int` | `kind` |  |
| - | `__int64` | `time` |  |

## Unk_EventPayload

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:7` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `value` |  |

## Unk_EventPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:25` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_EventReward40

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:117` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| - | `void*` | `p18` |  |
| - | `void*` | `p20` |  |
| - | `void*` | `p28` |  |
| - | `void*` | `p30` |  |
| - | `void*` | `p38` |  |
| +0x40 | `Unk_EventPtr<Unk_EventPayload>` | `r40` |  |

## Unk_EventRewardList

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:110` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| - | `void*` | `p18` |  |
| - | `void*` | `p20` |  |
| - | `void*` | `p28` |  |
| - | `void*` | `p30` |  |
| +0x38 | `ATL::CAtlArray<Unk_EventPtr<EventStruct::`<br>`DTReward>>` | `rewards` |  |

## Unk_EventRewards

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:95` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `void*` | `p8` |  |
| - | `void*` | `p10` |  |
| - | `void*` | `p18` |  |
| - | `Unk_EventPtr<Unk_EventPayload>` | `r20` |  |
| - | `__int64` | `n30` |  |

## Unk_ExchangeItemRef

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/itemexchangescrolltable.h:21` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nId` | "id" |
| - | `int` | `m_nRank` | "rank" |
| - | `int` | `m_nCount` | "count" |

## Unk_ExpBase

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/commonfiles/exptable.h:35` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_n1` |  |
| - | `__int64` | `m_n3` |  |
| - | `__int64` | `m_n7` |  |
| - | `__int64` | `m_n4` |  |
| - | `__int64` | `m_n6` |  |

## Unk_ExpCurve

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/exptable.h:20` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `std::vector<__int64>` | `m_values` | the values of level 1..n |
| +0x18 | `__int64` | `m_nBase` | the value of level 0 |

## Unk_False

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:942` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const bool` | `value` |  |

## Unk_FieldNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/fieldmetatable.h:23` · status stub

flags: placeholder-name, size-unknown

## Unk_FieldObjectDropContext

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/gameeventcontext.h:209` · status full

RTTI `or` · flags: placeholder-name, assumed-names

> // Three event setting types the client never constructs (no vftable, RTTI or caller of the methods; the period array

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<unsigned>` | `m_fieldIds` |  |
| +0x38 | `ATL::CAtlArray<unsigned>` | `m_objectIds` |  |
| +0x58 | `ATL::CAtlArray<unsigned>` | `m_itemIds` |  |
| +0x78 | `unsigned` | `m_percent` |  |

## Unk_FieldObjectDropListContext

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/gameeventcontext.h:220` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<unsigned>` | `m_fieldIds` |  |
| +0x38 | `ATL::CAtlArray<unsigned>` | `m_objectIds` |  |
| +0x58 | `ATL::CAtlArray<unsigned>` | `m_itemIds` |  |
| +0x78 | `ATL::CAtlArray<unsigned>` | `m_percents` |  |

## Unk_FieldPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/fieldmetatable.h:33` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_FieldTaxi

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/fieldmetatable.h:119` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nField` |  |
| - | `unsigned int` | `m_nHomePrivilege` |  |

## Unk_FieldTimeSpan

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/fieldmetatable.h:106` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nStart` |  |
| - | `__int64` | `m_nEnd` |  |

## Unk_FileArchive

**class** · size 0x128 (pin) · vftable unknown · source `src/ms2/commonfiles/filesystem.h:36` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::string` | `path` |  |
| +0x20 | `Unk_FileArchiveIndex` | `index` |  |
| - | `unsigned char` | `remaining[0xd8]` |  |

## Unk_FileArchiveEntry

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/commonfiles/filesystem.h:20` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `index` |  |
| - | `std::string` | `metadata` |  |

## Unk_FileArchiveIndex

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/commonfiles/filesystem.h:26` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Entries` | `entries` |  |
| - | `unsigned char` | `otherMaps[0x20]` |  |

## Unk_FileFailure

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/filesystem.cpp:219` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CFileSystem*` | `owner` |  |
| - | `const std::string&` | `path` |  |

## Unk_FishRange

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/fishsimultedata.h:23` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nMin` |  |
| - | `unsigned` | `m_nMax` |  |

## Unk_FmtBuf

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/chapterbooktable.cpp:103` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_FmtBufBase` | `m_kBuf` |  |

## Unk_FmtBufBase

**class** · size 0x210 (pin) · vftable unknown · source `src/ms2/commonfiles/chapterbooktable.cpp:86` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `size_t` | `m_nSize` |  |
| - | `size_t` | `m_nCapacity` |  |
| - | `char*` | `m_pData` |  |
| - | `char` | `m_aInline[500]` |  |

## Unk_FmtStringRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/chapterbooktable.cpp:75` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const char*` | `m_pszData` |  |
| - | `size_t` | `m_nSize` |  |

## Unk_FmtVal

**struct** · size unknown · bases `fmt::internal::Value` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:331` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `type` |  |

## Unk_FmtWriter

**class** · size unknown · bases `Unk_FmtWriterBase` (source) · vftable unknown · source `src/ms2/commonfiles/chapterbooktable.cpp:121` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_FmtBuf*` | `m_pBuf` |  |
| - | `void*` | `m_unk20` | the exe's frame holds at least 0x28 bytes<br>for the writer |

## Unk_FmtWriterBase

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/chapterbooktable.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_aState[3]` |  |

## Unk_GachaLess

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itementityless.h:8` · status stub

flags: placeholder-name, size-unknown

## Unk_GameEventIntRange

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/gameevent.h:2008` · status full

flags: placeholder-name, assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_min` |  |
| - | `int` | `m_max` |  |

## Unk_GameEventStrPair

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/gameevent.h:2001` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_0` |  |
| - | `CStringW` | `m_8` |  |

## Unk_GameEventTokenId

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventadventurelevelbonusexprate.cpp:229` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_0` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1403e9650_gameeventcomdatglue.cpp:414`

## Unk_GameEventValue258

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:108` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `int` | `m_value` |  |

## Unk_GameEventValue408

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:184` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_set` |  |
| +0x04 | `unsigned` | `m_value` |  |

## Unk_GameEventValue8

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:25` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `int` | `m_value` |  |

## Unk_GameEventValue88

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:50` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `int` | `m_value` |  |

## Unk_GameEventValueC50

**class** · size 0x48 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:474` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `__int64` | `m_beginTime` |  |
| +0x38 | `__int64` | `m_endTime` |  |
| +0x40 | `int` | `m_value` |  |

## Unk_GameEventValueDayItem

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:365` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned, MS2Ptr<`<br>`Unk_DayItemContext> >` | `m_contexts` |  |

## Unk_GameEventValueDungeonGroup

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:62` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::map<Unk_DungeonGroupType, std::pair<`<br>`int, int> >` | `m_groups` |  |

## Unk_GameEventValueFieldObjectDrop

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:375` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned, MS2Ptr<`<br>`Unk_FieldObjectDropContext> >` | `m_contexts` |  |

## Unk_GameEventValueFieldObjectDropList

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:385` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned, MS2Ptr<`<br>`Unk_FieldObjectDropListContext> >` | `m_contexts` |  |

## Unk_GameEventValueFieldObjectDropList2

**class** · size 0x78 (pin) · bases `Unk_GameEventValueFieldObjectDropList` (source) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:395` · status full

flags: placeholder-name, no-fields

## Unk_GameEventValueIdLists

**class** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:144` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ATL::CAtlMap<unsigned, Unk_FieldIdListPtr>` | `m_lists` |  |

## Unk_GameEventValueIdSet

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:353` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::set<unsigned>` | `m_ids` |  |

## Unk_GameEventValueSum

**class** · size 0x48 (pin) · vftable unknown · source `src/ms2/commonfiles/gameeventvalue.h:37` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `int` | `m_sum` |  |
| +0x38 | `std::map<unsigned, unsigned>` | `m_values` | event id -> value |

## Unk_GameRuleC00Context

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/gamerule.h:140` · status partial

flags: placeholder-name, assumed-names, size-unknown, no-fields

## Unk_GameRuleRateMap

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/gamerule.h:54` · status partial

flags: placeholder-name, assumed-names, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<K, unsigned long>` | `m_0` | key -> the largest rate |
| - | `std::map<K, std::map<unsigned`<br>`long, unsigned long> >` | `m_10` | key -> event id -> rate |

## Unk_GEBoxPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameeventcontext.h:325` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_GEIn

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameevent.h:90` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `Unk_GEReader` | `reader` | embedded at +8 |

## Unk_GEManagerA

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameeventlobbymap.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x8e8]` |  |
| - | `int` | `m_lobbyMap` |  |

## Unk_GEManagerB

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameeventlobbymap.cpp:31` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x408]` |  |
| - | `Unk_GESub` | `m_sub` |  |

## Unk_GemItemDataFlags

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemgem.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x78]` |  |
| +0x78 | `bool` | `m_bGemItem` |  |

## Unk_GEOut

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameevent.h:65` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `WriteBool` | - | `virtual void WriteBool(bool value)` |
| 1 | own | `WriteByte` | - | `virtual void WriteByte(unsigned`<br>`char value)` |
| 2 | own | `WriteShort` | - | `virtual void WriteShort(unsigned`<br>`short value)` |
| 3 | own | `WriteInt` | - | `virtual void WriteInt(int value)` |
| 4 | own | `WriteInt64` | - | `virtual void WriteInt64(__int64`<br>`value)` |
| 5 | own | `WriteFloat` | - | `virtual void WriteFloat(float`<br>`value)` |
| 6 | own | `WriteStringA` | - | `virtual void WriteStringA(const`<br>`CStringA& value)` |
| 7 | own | `WriteStringA7` | - | `virtual void WriteStringA7(const`<br>`CStringA& value)` |
| 8 | own | `WriteStringW` | - | `virtual void WriteStringW(const`<br>`CStringW& value)` |

## Unk_GEReader

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameevent.h:77` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `ReadBool` | - | `virtual bool ReadBool()` |
| 1 | own | `ReadByte` | - | `virtual unsigned char ReadByte()` |
| 2 | own | `ReadShort` | - | `virtual unsigned short ReadShort()` |
| 3 | own | `ReadInt` | - | `virtual int ReadInt()` |
| 4 | own | `ReadInt64` | - | `virtual __int64 ReadInt64()` |
| 5 | own | `ReadFloat` | - | `virtual float ReadFloat()` |
| 6 | own | `ReadStringA` | - | `virtual CStringA ReadStringA()` |
| 7 | own | `ReadStringA7` | - | `virtual CStringA ReadStringA7()` |
| 8 | own | `ReadStringW` | - | `virtual CStringW ReadStringW()` |

## Unk_GFRecord

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/gloabalfactor.cpp:221` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_n0` |  |
| +0x08 | `__int64` | `m_n1` |  |
| +0x10 | `CStringW` | `m_str` |  |

## Unk_GiftInput

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemgift.h:6` · status partial

flags: placeholder-name, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual unsigned int vfunc_3()` |

## Unk_GiftItem

**struct** · size unknown · bases `CItemData` (source) · vftable unknown · source `src/ms2/commonfiles/itemgift.cpp:13` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_GiftOutput

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemgift.h:5` · status partial

flags: placeholder-name, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(unsigned int)` |

## Unk_GuildArr3

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:286` · status stub

flags: placeholder-name, size-unknown

## Unk_GuildArray

**struct** · size 0x20 (pin) · bases `ATL::CAtlArray<unsigned char>` (source) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:32` · status full

flags: placeholder-name

## Unk_GuildBlob

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:270` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `q[N/8]` |  |

## Unk_GuildCharacter

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:45` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_00,` | `m_08` |  |
| - | `char` | `m_pad10[4]` |  |
| +0x14 | `unsigned char` | `m_14` |  |
| - | `char` | `m_pad15[0x17]` |  |
| +0x2c | `int` | `m_2c` |  |
| - | `char` | `m_pad30[4]` |  |
| +0x34 | `unsigned short` | `m_34` |  |
| - | `char` | `m_pad36[2]` |  |
| - | `int m_38, m_3c,` | `m_40` |  |
| - | `char` | `m_pad44[0x54]` |  |
| - | `int m_98, m_9c,` | `m_a0` |  |
| - | `char` | `m_pada4[4]` |  |
| +0xa8 | `__int64` | `m_a8` |  |
| - | `char` | `m_padb0[0x20]` |  |
| +0xd0 | `int` | `m_d0` |  |
| +0xd4 | `Unk_IntTriple` | `m_d4` |  |

## Unk_GuildHist

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:315` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `a` |  |
| - | `__int64` | `b` |  |
| - | `CStringW` | `text` |  |

## Unk_GuildHistText

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_4.h:17` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `a` |  |
| - | `__int64` | `b` |  |
| - | `CStringW` | `text` |  |

## Unk_GuildMapLock

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:39` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_GuildMemberData

**class** · size 0x90 (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:203` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `f10` |  |
| - | `unsigned short` | `f1c` |  |
| - | `Unk_IntTriple` | `f2c` |  |
| - | `__int64` | `f48` |  |
| - | `CLockCriticalSection` | `lock` |  |
| - | `CStringW` | `name` |  |
| - | `CString` | `code` |  |

## Unk_GuildNameLock

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:41` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_GuildPair

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:271` · status stub

flags: placeholder-name, size-unknown

## Unk_GuildProfile

**class** · size 0xf0 (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:86` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `p00` |  |
| - | `CStringW` | `name` |  |
| - | `CString` | `code` |  |
| - | `int` | `f18` |  |
| - | `CString` | `f30` |  |
| - | `CStringW` | `f48` |  |
| - | `int` | `f60` |  |
| - | `CStringW` | `f78` |  |
| - | `Unk_GuildArray` | `array` |  |

## Unk_GuildRef

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:267` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `void*` | `p` |  |

## Unk_GuildSeason

**class** · size 0x50 (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:72` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `id` |  |
| - | `CStringW` | `name` |  |
| - | `int` | `points[8]` |  |

## Unk_GuildShopOffer

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/guilddef_2.h:34` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `f18` |  |
| - | `unsigned` | `f1c` |  |
| - | `unsigned` | `f20` |  |
| - | `__int64` | `f28` |  |

## Unk_GuildStrEntry

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:274` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `name` |  |
| - | `__int64` | `value` |  |
| - | `CStringW` | `text` |  |

## Unk_GuildStrRec

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:281` · status full

flags: placeholder-name

## Unk_HistList

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:294` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_head` |  |
| - | `size_t` | `m_size` |  |

## Unk_HistRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:280` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |
| - | `CUserChangeableItemHistory*` | `m_p` |  |

## Unk_Holder10

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:717` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64 pad0,` | `pad1` |  |
| - | `Unk_RecB` | `rec` |  |

## Unk_Holder10R

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:720` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64 pad0,` | `pad1` |  |
| - | `Unk_Ref16` | `r` |  |

## Unk_IngContRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:120` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |
| - | `CIngredientContainer*` | `m_p` |  |

## Unk_IngHolder

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:126` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |
| - | `Unk_IngContRef` | `m_container` |  |

## Unk_IngRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:22` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |
| - | `CIngredientInfo*` | `m_p` |  |

## Unk_IngVec

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:37` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_begin` |  |
| - | `void*` | `m_end` |  |
| - | `void*` | `m_cap` |  |

## Unk_InnerA

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:707` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_InnerB

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:708` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_Int3

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/ugcmappackageinfo.h:12` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int x, y,` | `z` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141126bd0_containeriteratorcomparisons.cpp:178`

## Unk_IntArr

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:224` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_data` |  |
| - | `size_t m_size, m_alloc,` | `m_grow` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140267c10_tripletintoperations.cpp:13`

## Unk_IntBox

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:726` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `v` |  |

## Unk_IntHolder

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:723` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `v` |  |
| - | `int` | `pad[3]` |  |
| - | `int` | `x` |  |

## Unk_IntOptionEntry

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:1398` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk00` |  |
| - | `bool` | `m_bSet` |  |
| - | `unsigned char` | `m_unk09[0x47]` |  |
| - | `int` | `m_nValue` |  |

## Unk_IntTriple

**class** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/guilddef_1.h:16` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_v[3]` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140267ba0_tripletintclear.cpp:12`, `src/ms2/unnamed/unit_140267c10_tripletintoperations.cpp:19`, `src/ms2/unnamed/unit_140267e40_tripletintstream.cpp:13`

## Unk_It

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:15` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1404f01e0_iteratorcomparators.cpp:14`

## Unk_ItemAbleTwin

**struct** · size unknown · vftable `0x142cef880` · source `src/ms2/commonfiles/commonstruct_2.cpp:761` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_o18_0` | - | `virtual unsigned int vfunc_o18_0()`<br>`= 0` |
| 1 | own | `vfunc_o18_1` | - | `virtual int vfunc_o18_1() = 0` |
| 2 | own | `vfunc_o18_2` | - | `virtual unsigned int vfunc_o18_2()`<br>`= 0` |
| 3 | own | `vfunc_o18_3` | - | `virtual bool vfunc_o18_3() = 0` |

Vftable symbol(s): `??_7Unk_ItemAbleTwin@@6B@`

## Unk_ItemOptionPicker

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemoptiondata.h:178` · status partial

flags: placeholder-name, assumed-names, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<unsigned, Entry>` | `m_entries` |  |
| - | `unsigned` | `m_total` |  |

*Nested types:* `Entry`

## Unk_ItemOptionPreset

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/itemoptiondata.h:335` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nItemId` |  |
| +0x1c | `int` | `m_nRank` |  |
| +0x20 | `int` | `m_nType` | the random context's type |
| +0x28 | `ATL::CAtlArray<CString>` | `m_names` |  |

## Unk_ItemTagRewardContext

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/gamerule.h:142` · status full

flags: placeholder-name, assumed-names

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::set<CStringW>` | `m_tags` |  |
| +0x28 | `std::vector<ItemEntity>` | `m_items` |  |

## Unk_ItemVec

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:149` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_begin` |  |
| - | `void*` | `m_end` |  |
| - | `void*` | `m_cap` |  |

## Unk_JobNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/jobconditiontable.h:14` · status stub

flags: placeholder-name, size-unknown

## Unk_JobPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/jobconditiontable.h:23` · status full

RTTI `TPtr` · flags: placeholder-name, offsets-incomplete

> // 16-byte intrusive smart pointer (RTTI TPtr<T>; field 0 unused, field 1 the pointee) to a CPtred-derived object.

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_LapenAddFodder

**struct** · size unknown · bases `Unk_LapenItem` (source) · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.h:133` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_10[4]` |  |
| - | `int` | `m_nAmount` |  |

## Unk_LapenEquip

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.h:97` · status partial

flags: placeholder-name, assumed-names, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nSlot` |  |
| - | `__int64` | `m_nUid` |  |

## Unk_LapenEquipped

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.h:103` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nSlot` |  |
| - | `char` | `m_pad_04[0xc]` |  |
| - | `int` | `m_nItem` |  |

## Unk_LapenIngIter

**struct** · size unknown · bases `Unk_LapenIngIterBase` (source) · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.cpp:89` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_LapenIngIterBase

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.cpp:83` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_IngRef*` | `m_p` |  |

## Unk_LapenItem

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.h:115` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nUid` |  |
| - | `int` | `m_nItem` |  |
| - | `int` | `m_nSlot` |  |

## Unk_LapenPreview

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.h:139` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| - | `int` | `m_nRate` |  |

## Unk_LapenUnequip

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.h:109` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nSlot` |  |

## Unk_LapenUpgrade

**struct** · size unknown · bases `Unk_LapenItem` (source) · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.h:121` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlMap<unsigned __int64, unsigned>` | `m_fodder` |  |
| - | `char` | `m_pad_58[4]` |  |
| - | `unsigned` | `m_nTail` |  |

## Unk_LapenUpgradeResult

**struct** · size unknown · bases `Unk_LapenItem` (source) · vftable unknown · source `src/ms2/commonfiles/itemlapensharddata.h:127` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_10[0x48]` |  |
| - | `bool` | `m_bSuccess` |  |

## Unk_List

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:444` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `head` |  |
| - | `void*` | `tail` |  |
| - | `void*` | `free` |  |
| - | `void*` | `blocks` |  |
| - | `u64` | `count` |  |
| - | `int` | `blockSize` |  |

## Unk_ListA

**struct** · size unknown · bases `Unk_List` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:677` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_ListB

**struct** · size unknown · bases `Unk_List` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:675` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_ListBox

**struct** · size unknown · bases `CPtred` (source) · vftable `0x142d15c08` · source `src/ms2/commonfiles/commonstruct_2.cpp:541` · status partial

flags: placeholder-name, unit-local-view, vtable-slots-unknown, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_List` | `value` |  |

Vftable symbol(s): `??_7Unk_ListBox@@6B@`

## Unk_LoginA

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/classobject.cpp:105` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nType` |  |
| - | `CString` | `m_s08` |  |
| - | `CString` | `m_s10` |  |
| - | `unsigned` | `m_n18` |  |
| - | `Unk_LoginMachineId` | `m_id` |  |
| - | `int` | `m_n2c` |  |
| - | `int` | `m_n30` |  |
| - | `CString` | `m_s38` |  |

## Unk_LoginB

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/classobject.cpp:140` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nType` |  |
| - | `CString` | `m_s08` |  |
| - | `CString` | `m_s10` |  |
| - | `unsigned` | `m_n18` |  |
| - | `int` | `m_n1c` |  |
| - | `Unk_LoginMachineId` | `m_id` |  |
| - | `int` | `m_n30` |  |
| - | `int` | `m_n34` |  |

## Unk_LoginC

**struct** · size 0x78 (pin) · vftable unknown · source `src/ms2/commonfiles/classobject.cpp:175` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nType` |  |
| - | `int` | `m_n04` |  |
| - | `__int64` | `m_n08` |  |
| - | `ATL::CAtlArray<char>` | `m_blob10` |  |
| - | `ATL::CAtlArray<char>` | `m_blob30` |  |
| - | `unsigned` | `m_n50` |  |
| - | `int` | `m_n54` |  |
| - | `Unk_LoginMachineId` | `m_id` |  |
| - | `int` | `m_n68` |  |
| - | `int` | `m_n6c` |  |
| - | `unsigned` | `m_n70` |  |

## Unk_LoginD

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/commonfiles/classobject.cpp:216` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nType` |  |
| - | `__int64` | `m_n08` |  |
| - | `CString` | `m_s10` |  |
| - | `unsigned` | `m_n18` |  |
| - | `int` | `m_n1c` |  |
| - | `Unk_LoginMachineId` | `m_id` |  |
| - | `int` | `m_n30` |  |
| - | `int` | `m_n34` |  |
| - | `CString` | `m_s38` |  |
| - | `unsigned` | `m_n40` |  |

## Unk_LoginEnter

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/classobject.cpp:256` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nAccount` |  |
| - | `int` | `m_n08` |  |
| - | `int` | `m_n0c` |  |
| - | `Unk_LoginMachineId` | `m_id` |  |

## Unk_LoginHello

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/classobject.cpp:84` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned m_nVersion, m_nLocale,` | `m_nBuild` |  |

## Unk_LoginMachineId

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/classobject.cpp:72` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_data[16]` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiserverlistdialog.cpp:151`

## Unk_LogInPacket

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/packetlogger.h:8` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p00` |  |
| - | `void*` | `p08` |  |
| +0x10 | `int` | `flags` |  |
| - | `int` | `p14` |  |
| - | `void*` | `p18` |  |
| - | `void*` | `p20` |  |
| - | `void*` | `p28` |  |
| - | `void*` | `p30` |  |
| - | `void*` | `p38` |  |
| - | `int` | `p40` |  |
| +0x44 | `int` | `length` |  |
| - | `int` | `p48` |  |
| +0x4c | `int` | `sequence` |  |

## Unk_LoginPing

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/classobject.cpp:279` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nValue` |  |
| - | `short` | `m_nCode` |  |

## Unk_LogOutPacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/packetlogger.h:18` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_LuaState

**class** · size unknown · bases `CLua` (source) · vftable unknown · source `src/ms2/commonfiles/killcount.cpp:17` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MaidLimitSlot

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/maidgradejockpottable.cpp:63` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_MaidRule

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/maidgradejockpottable.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x5180]` |  |
| - | `Unk_MaidLimitSlot` | `m_limit` |  |

## Unk_MailPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/usermail.h:11` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad_00` |  |
| - | `T*` | `p` |  |

## Unk_MentorDetailPacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:128` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `CStringW` | `name` |  |
| +0x10 | `Unk_MentorPtr<CMentor>` | `mentor` |  |

## Unk_MentorEmptyPacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:106` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |

## Unk_MentorIdPacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:120` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `__int64` | `id` |  |

## Unk_MentorListPacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:90` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `nProtocol` |  |
| - | `ATL::CAtlArray<Unk_MentorPtr<CMentor>>` | `entries` |  |

## Unk_MentorNamePacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:114` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `__int64` | `id` |  |
| +0x10 | `CStringW` | `name` |  |

## Unk_MentorReader

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:65` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual unsigned int vfunc_3()` |

## Unk_MentorResultPacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:98` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `value` |  |

## Unk_MentorTwoIdPacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:146` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |

## Unk_MentorTwoValuePacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:140` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| +0x10 | `__int64` | `id` |  |

## Unk_MentorValuePacket

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:134` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `protocol` |  |
| - | `int` | `value` |  |
| - | `__int64` | `id` |  |

## Unk_MentorWriter

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/mentor.h:77` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(unsigned int)` |

## Unk_MeratConfig

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:119` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p00` |  |
| +0x08 | `Unk_MeratFlagSet` | `m_flags` |  |

*Other unit-local views:* `src/ms2/client/ms2/uimeratmarketdialog.cpp:274`

## Unk_MeratDefaultIcon

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xc0]` |  |
| - | `CStringA` | `m_strIcon` |  |

## Unk_MeratHomeLayout

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:175` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `TiXmlDocument` | `m_meratDoc` |  |
| +0x70 | `CAtlList<int>` | `m_meratItems` |  |
| +0xa0 | `TiXmlDocument` | `m_premiumDoc` |  |
| +0x110 | `CAtlList<int>` | `m_premiumItems` |  |
| +0x140 | `TiXmlDocument` | `m_designersDoc` |  |

## Unk_MeratItemOwner

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nId` |  |
| +0x08 | `int` | `m_nType` |  |

## Unk_MeratItemUgc

**class** · size unknown · bases `CItemUgc` (source) · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:139` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcItemLook` | `m_look` |  |
| +0x80 | `CBlueprintItemData` | `m_blueprint` |  |

## Unk_MeratJobLimit

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:167` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x98]` |  |
| +0x98 | `unsigned` | `m_nJobFlags` |  |

## Unk_MeratLog

**class** · size unknown · bases `CLogString` (source) · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:192` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MeratMusicScore

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:150` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` | a music book id |
| +0x20 | `CStringW` | `m_str20` |  |
| +0x28 | `CStringW` | `m_str28` |  |
| +0x30 | `CString` | `m_str30` |  |
| +0x38 | `int` | `m_n38` |  |
| +0x40 | `__int64` | `m_n40` |  |
| +0x48 | `__int64` | `m_n48` |  |
| +0x50 | `int` | `m_nNoteType` |  |
| +0x58 | `__int64` | `m_nNoteId` |  |

## Unk_MeratPriceTable

**class** · size unknown · bases `CLua` (source) · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:110` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_MeratProductKey

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/meratproductkey.h:11` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nPremiumId` |  |
| +0x08 | `unsigned __int64` | `m_nUgcId` | (unsigned: the key text formats<br>it as ULONG_LONG, 0x1409b0470) |

## Unk_MinBytes

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:17` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `length` |  |

## Unk_MinUtf8

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:5` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `length` |  |

## Unk_MinWide

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:11` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `length` |  |

## Unk_MmSaleCtx

**struct** · size unknown · bases `PreminmMarketSaleEventContext` (source) · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_MusicNoteBlock

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/item.h:93` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n00` |  |
| - | `int` | `m_pad04` |  |
| - | `__int64` | `m_n08` |  |
| - | `__int64` | `m_n10` |  |
| +0x18 | `CStringW` | `m_str18` |  |

## Unk_MusicScoreInfo

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:1805` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad00[0x20]` |  |
| +0x20 | `int` | `m_n20` |  |
| - | `int` | `m_n24` |  |
| +0x28 | `CStringW` | `m_str28` |  |
| +0x30 | `CStringW` | `m_str30` |  |
| +0x38 | `CString` | `m_str38` |  |
| +0x40 | `Unk_MusicNoteBlock` | `m_note` |  |

## Unk_MusicSrcView

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/ugcdef.cpp:150` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| - | `int` | `m_n18` |  |
| - | `int` | `m_n1c` |  |
| - | `CStringW` | `m_str20` |  |
| - | `CStringW` | `m_str28` |  |
| - | `CStringA` | `m_str30` |  |
| - | `char` | `m_pad_38[0x18]` |  |
| - | `int` | `m_n50` |  |
| - | `__int64` | `m_n58` |  |
| - | `__int64` | `m_n60` |  |
| - | `CStringW` | `m_str68` |  |

## Unk_Mv30

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:478` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `a` |  |
| - | `void*` | `b` |  |
| - | `void*` | `c` |  |
| - | `void*` | `d` |  |
| - | `void*` | `e` |  |
| - | `void*` | `f` |  |

## Unk_NametagActor

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/nametagsymboltable.h:33` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x11c8 - 8]` |  |
| - | `int` | `m_nGmGrade` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79()` |
| 80 | own | `vfunc_80` | - | `virtual void vfunc_80()` |
| 81 | own | `vfunc_81` | - | `virtual void vfunc_81()` |
| 82 | own | `vfunc_82` | - | `virtual void vfunc_82()` |
| 83 | own | `vfunc_83` | - | `virtual void vfunc_83()` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84()` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85()` |
| 86 | own | `vfunc_86` | - | `virtual void vfunc_86()` |
| 87 | own | `vfunc_87` | - | `virtual void vfunc_87()` |
| 88 | own | `vfunc_88` | - | `virtual void vfunc_88()` |
| 89 | own | `vfunc_89` | - | `virtual void vfunc_89()` |
| 90 | own | `vfunc_90` | - | `virtual void vfunc_90()` |
| 91 | own | `vfunc_91` | - | `virtual void vfunc_91()` |
| 92 | own | `vfunc_92` | - | `virtual void vfunc_92()` |
| 93 | own | `vfunc_93` | - | `virtual void vfunc_93()` |
| 94 | own | `vfunc_94` | - | `virtual void vfunc_94()` |
| 95 | own | `vfunc_95` | - | `virtual void vfunc_95()` |
| 96 | own | `vfunc_96` | - | `virtual void vfunc_96()` |
| 97 | own | `vfunc_97` | - | `virtual void vfunc_97()` |
| 98 | own | `vfunc_98` | - | `virtual void vfunc_98()` |
| 99 | own | `vfunc_99` | - | `virtual void vfunc_99()` |
| 100 | own | `vfunc_100` | - | `virtual void vfunc_100()` |
| 101 | own | `vfunc_101` | - | `virtual void vfunc_101()` |
| 102 | own | `vfunc_102` | - | `virtual void vfunc_102()` |
| 103 | own | `vfunc_103` | - | `virtual void vfunc_103()` |
| 104 | own | `vfunc_104` | - | `virtual void vfunc_104()` |
| 105 | own | `vfunc_105` | - | `virtual void vfunc_105()` |
| 106 | own | `vfunc_106` | - | `virtual void vfunc_106()` |
| 107 | own | `vfunc_107` | - | `virtual void vfunc_107()` |
| 108 | own | `vfunc_108` | - | `virtual void vfunc_108()` |
| 109 | own | `vfunc_109` | - | `virtual void vfunc_109()` |
| 110 | own | `vfunc_110` | - | `virtual void vfunc_110()` |
| 111 | own | `vfunc_111` | - | `virtual void vfunc_111()` |
| 112 | own | `vfunc_112` | - | `virtual void vfunc_112()` |
| 113 | own | `vfunc_113` | - | `virtual void vfunc_113()` |
| 114 | own | `vfunc_114` | - | `virtual void vfunc_114()` |
| 115 | own | `vfunc_115` | - | `virtual void vfunc_115()` |
| 116 | own | `vfunc_116` | - | `virtual void vfunc_116()` |
| 117 | own | `vfunc_117` | - | `virtual void vfunc_117()` |
| 118 | own | `vfunc_118` | - | `virtual void vfunc_118()` |
| 119 | own | `vfunc_119` | - | `virtual void vfunc_119()` |
| 120 | own | `vfunc_120` | - | `virtual void vfunc_120()` |
| 121 | own | `vfunc_121` | - | `virtual void vfunc_121()` |
| 122 | own | `vfunc_122` | - | `virtual void vfunc_122()` |
| 123 | own | `vfunc_123` | - | `virtual void vfunc_123()` |
| 124 | own | `vfunc_124` | - | `virtual void vfunc_124()` |
| 125 | own | `vfunc_125` | - | `virtual void vfunc_125()` |
| 126 | own | `vfunc_126` | - | `virtual void vfunc_126()` |
| 127 | own | `vfunc_127` | - | `virtual void vfunc_127()` |
| 128 | own | `vfunc_128` | - | `virtual void vfunc_128()` |
| 129 | own | `vfunc_129` | - | `virtual void vfunc_129()` |
| 130 | own | `vfunc_130` | - | `virtual void vfunc_130()` |
| 131 | own | `vfunc_131` | - | `virtual void vfunc_131()` |
| 132 | own | `vfunc_132` | - | `virtual void vfunc_132()` |
| 133 | own | `vfunc_133` | - | `virtual void vfunc_133()` |
| 134 | own | `vfunc_134` | - | `virtual void vfunc_134()` |
| 135 | own | `vfunc_135` | - | `virtual void vfunc_135()` |
| 136 | own | `vfunc_136` | - | `virtual void vfunc_136()` |
| 137 | own | `vfunc_137` | - | `virtual void vfunc_137()` |
| 138 | own | `vfunc_138` | - | `virtual void vfunc_138()` |
| 139 | own | `vfunc_139` | - | `virtual void vfunc_139()` |
| 140 | own | `vfunc_140` | - | `virtual void vfunc_140()` |
| 141 | own | `vfunc_141` | - | `virtual unsigned int vfunc_141()` |

## Unk_NametagChar

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/nametagsymboltable.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xd0 - 0x18]` |  |
| - | `Unk_NametagScore` | `m_score` |  |

## Unk_NametagFlags

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/nametagsymboltable.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x30]` |  |
| - | `unsigned char` | `m_bEnabled` |  |

## Unk_NametagScore

**class** · size unknown · bases `Unk_IntTriple` (source) · vftable unknown · source `src/ms2/commonfiles/nametagsymboltable.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NarrowLimit

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:7` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `maximum` |  |

## Unk_NarrowMaximum

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:19` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `maximum` |  |

## Unk_NpcCapsule

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:94` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_fRadius` |  |
| - | `float` | `m_fHeight` |  |
| - | `int` | `m_nIgnore` |  |

## Unk_NpcCorpse

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:167` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nHitAble` |  |
| - | `Unk_NpcShape` | `m_shape` |  |
| - | `ATL::CAtlArray<int>` | `m_aRotation` |  |
| - | `CStringA` | `m_strCorpseEffect` |  |
| - | `float` | `m_fOffsetNametag` |  |
| - | `float` | `m_fAdded` |  |

## Unk_NpcDead

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:118` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_fTime` |  |
| - | `ATL::CAtlArray<CStringA>` | `m_aDefaultAction` |  |
| - | `ATL::CAtlArray<CStringA>` | `m_aUpAction` |  |
| - | `unsigned` | `m_nRevival` |  |
| - | `int` | `m_nCount` |  |
| - | `float` | `m_fLifeTime` |  |
| - | `unsigned` | `m_nExtendRoomTime` |  |

## Unk_NpcDrop

**struct** · size 0x88 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:147` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_fDropHeight` |  |
| - | `float` | `m_fDropDistanceBase` |  |
| - | `int` | `m_nDropDistanceRandom` |  |
| - | `float` | `m_fFireVelocity` |  |
| - | `std::vector<unsigned>` | `m_aGlobalDropBoxId` |  |
| - | `std::vector<unsigned>` | `m_aGlobalDeadDropBoxId` |  |
| - | `std::vector<unsigned>` | `m_aIndividualDropBoxId` |  |
| - | `std::vector<unsigned>` | `m_aGlobalHitDropBoxId` |  |
| - | `std::vector<unsigned>` | `m_aIndividualHitDropBoxId` |  |

## Unk_NpcEffect

**struct** · size 0x98 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:182` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<unsigned>` | `m_aCodes` |  |
| - | `ATL::CAtlArray<unsigned short>` | `m_aLevels` |  |
| - | `std::vector<std::pair<int, int> >` | `m_aGroups` |  |
| - | `ATL::CAtlArray<unsigned>` | `m_aRewardCodes` |  |
| - | `ATL::CAtlArray<unsigned short>` | `m_aRewardLevels` |  |

## Unk_NpcInteract

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:196` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nCastingTime` |  |
| - | `unsigned` | `m_nCoolTime` |  |
| - | `CStringA` | `m_strFunction` |  |
| - | `CStringA` | `m_strCastingAnimation` |  |
| - | `bool` | `m_bShowCastingBar` |  |

## Unk_NpcLookAt

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:210` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n0` |  |
| - | `int` | `m_n1` |  |
| - | `bool` | `m_b0` |  |
| - | `bool` | `m_b1` |  |

## Unk_NpcModel

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:33` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringA` | `m_strKfm` |  |
| - | `float` | `m_fScale` |  |
| - | `float` | `m_fAniSpeed` |  |
| - | `int` | `m_nSpawnAlphaAnimation` |  |
| - | `Vector3` | `m_vOffset` |  |

## Unk_NpcNormal

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:136` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlArray<std::pair<CStringA, int>`<br>`>` | `m_aActions` |  |
| - | `int` | `m_nMoveArea` |  |

## Unk_NpcPush

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:106` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_fBack` |  |
| - | `float` | `m_fUp` |  |
| - | `float` | `m_fKnockback` |  |

## Unk_NpcRecord

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/fieldmetatable.cpp:107` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NpcShape

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:78` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringA` | `m_strShape` |  |
| - | `float` | `m_fWidth` |  |
| - | `float` | `m_fHeight` |  |
| - | `float` | `m_fDepth` |  |
| - | `int` | `m_nWidthOffset` |  |
| - | `int` | `m_nDepthOffset` |  |
| - | `int` | `m_nHeightOffset` |  |

## Unk_NpcShopLog

**class** · size unknown · bases `CLogString` (source) · vftable unknown · source `src/ms2/commonfiles/npcshopdata.cpp:171` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_NpcSkill

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:64` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<unsigned>` | `m_aIds` |  |
| - | `std::vector<unsigned short>` | `m_aLevels` |  |
| - | `std::vector<unsigned>` | `m_aProbs` |  |

## Unk_NpcStat

**struct** · size 0x138 (pin) · vftable unknown · source `src/ms2/commonfiles/npcdata.h:47` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_aBase[35]` |  |
| - | `float` | `m_fScaleStatRate` |  |
| - | `__int64` | `m_nScaleBaseTap` |  |
| - | `__int64` | `m_nScaleBaseDef` |  |
| - | `float` | `m_fScaleBaseSpaRate` |  |

## Unk_OffenseScore

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/luautil.h:43` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_00` |  |
| - | `int` | `m_04_pad` |  |
| - | `long long` | `m_08` |  |
| - | `long long` | `m_10` |  |
| - | `float` | `m_18` |  |
| - | `int` | `m_1c_pad` |  |
| - | `long long` | `m_20` |  |
| - | `long long` | `m_28` |  |
| - | `long long` | `m_30` |  |
| - | `long long` | `m_38` |  |
| - | `float` | `m_40` |  |
| - | `float` | `m_44` |  |
| - | `float` | `m_48` |  |
| - | `int` | `m_4c_pad` |  |
| - | `long long` | `m_50` |  |
| - | `long long` | `m_58` |  |
| - | `long long` | `m_60` |  |
| - | `float` | `m_68` |  |
| - | `float` | `m_6c` |  |
| - | `float` | `m_70` |  |
| - | `float` | `m_74` |  |
| - | `float` | `m_78` |  |
| - | `float` | `m_7c` |  |
| - | `float` | `m_80` |  |
| - | `float` | `m_84` |  |
| - | `float` | `m_88` |  |
| - | `float` | `m_8c` |  |
| - | `float` | `m_90` |  |
| - | `float` | `m_94` |  |
| - | `float` | `m_98` |  |
| - | `int` | `m_9c_pad` |  |
| - | `long long` | `m_a0` |  |
| - | `int` | `m_a8` |  |
| - | `int` | `m_ac_pad` |  |
| - | `long long` | `m_b0` |  |
| - | `float` | `m_b8` |  |
| - | `float` | `m_bc` |  |

## Unk_OptionMgr

**class** · size unknown · bases `CItemOptionTable` (source) · vftable unknown · source `src/ms2/commonfiles/itemdroptable.cpp:185` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_OSData

**struct** · size 0xe0 (pin) · vftable unknown · source `src/ms2/commonfiles/os.h:18` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `OSVERSIONINFOEXA` | `version` |  |
| +0xa0 | `SYSTEM_INFO` | `system` |  |
| +0xd0 | `int` | `kind` |  |
| - | `int` | `family` |  |
| +0xd8 | `bool` | `isNT` |  |
| - | `bool` | `is64` |  |

## Unk_OSInput

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/os.h:55` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual bool vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual unsigned short vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual unsigned int vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual unsigned __int64 vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual float vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual double vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual CString vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual CStringW vfunc_8()` |

## Unk_OSNumber

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/os.h:54` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `value` |  |
| - | `bool` | `flag` |  |

## Unk_P8

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:182` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `v` |  |

## Unk_PairHolder

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_PairMember` | `pair` |  |

## Unk_PairI64B

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_WcIt` | `first` |  |
| - | `char` | `second` |  |

## Unk_PairMember

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:54` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `c` |  |

## Unk_PairU32

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.cpp:101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `first` |  |
| - | `unsigned` | `second` |  |

## Unk_PayloadReader

**struct** · size unknown · bases `Unk_SPDReader` (source) · vftable unknown · source `src/ms2/commonfiles/classobject.cpp:68` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_PetGroupPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/petgroupinfo.h:26` · status full

RTTI `TPtr` · flags: placeholder-name, offsets-incomplete

> // 16-byte intrusive smart pointer (RTTI TPtr<T>; field 0 unused, field 1 the pointee) to a CPtred-derived object.

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_PetLock

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:71` · status full

flags: placeholder-name, no-fields

*Other unit-local views:* `src/ms2/commonfiles/gameeventvalue.cpp:305`, `src/ms2/commonfiles/gamerule.cpp:303`, `src/ms2/commonfiles/guilddef_1.cpp:20`, `src/ms2/commonfiles/shopeventmanager.cpp:35`, `src/ms2/commonfiles/ugcdef.cpp:141`, `src/ms2/commonfiles/usereventmanager.cpp:38`, `src/ms2/unnamed/unit_1401f9eb0_packetpayloadserializers.cpp:220`

## Unk_PktIn

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/fieldproperty.h:14` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `Unk_PktStream` | `m_stream` |  |

## Unk_PktNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/coutpacketptr.h:15` · status stub

flags: placeholder-name, size-unknown

## Unk_PktOut

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/fieldproperty.h:12` · status partial

flags: placeholder-name, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `WriteU8` | - | `virtual void WriteU8(unsigned char v)` |

## Unk_PktPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/coutpacketptr.h:19` · status partial

flags: placeholder-name, assumed-names, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_PktSerializable

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/packet.cpp:49` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0(COutputStream&) =`<br>`0` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(CInputStream&) =`<br>`0` |

## Unk_PktStream

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/fieldproperty.h:13` · status partial

flags: placeholder-name, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `ReadU8` | - | `virtual unsigned char ReadU8()` |

## Unk_PositionConstraint

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:26` · status full

flags: placeholder-name

## Unk_PriceHolder

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemdata.cpp:108` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `unknown0[0xa020]` |  |
| +0xa020 | `ATL::CAtlArray<Unk_PriceRow*>` | `prices` |  |

## Unk_PriceHousing

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/pricetable.h:25` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bBuy` | "ugcHousingBuy" |
| - | `__int64` | `m_nDefaultPrice` | "ugcHousingDefaultPrice" |
| - | `int` | `m_nMoneyType` | "ugcHousingMoneyType" |

## Unk_PriceSalary

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/pricetable.h:16` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nType` | "SalaryType" |
| - | `int` | `m_nAmount` | "SalaryAmount" |

## Unk_ProdRef

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:330` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |
| - | `ChangeableProductInfo*` | `m_p` |  |

## Unk_ProxyInput

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/userproxy.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual bool vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual short vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual __int64 vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual float vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6()` |

## Unk_ProxyPacketPrefix

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/userproxy.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_ProxyInput` | `input` |  |

## Unk_ProxyStaticMap

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.cpp:105` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `size_t` | `m_20` |  |

## Unk_ProxyStaticTreeA

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.cpp:87` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `size_t` | `m_8` |  |

## Unk_ProxyStaticTreeB

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.cpp:96` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `size_t` | `m_8` |  |

## Unk_Q8

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:53` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `v` |  |

## Unk_QmChecker

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/questmasktable.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `IsSatisfied` | - | `virtual int IsSatisfied(QuestMask*`<br>`pMask)` |

## Unk_QmPlayer

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/questmasktable.cpp:619` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |

## Unk_QmPlayerState

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/questmasktable.cpp:98` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| +0x10 | `Unk_QmChecker` | `m_checker` |  |

## Unk_QmPortal

**struct** · size 0x148 (pin) · vftable unknown · source `src/ms2/commonfiles/questmasktable.h:72` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x20]` |  |
| +0x20 | `int` | `m_nKey` |  |
| - | `char` | `m_pad_24[0x108 - 0x24]` |  |
| +0x108 | `QuestMask` | `m_mask` |  |

## Unk_QmRange

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/questmasktable.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int a, b, c,` | `d` |  |

## Unk_QuadInt

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/ugcdef.cpp:2787` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

> // A zeroed 64-bit value and an int (no RTTI; the constructor only calls the initializer).

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_n00` |  |
| - | `int` | `m_n08` |  |

## Unk_QueryObj

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/ugcbuildvalidator.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_QueryObj` | - | `virtual ~Unk_QueryObj()` |
| 1 | own | `vf1` | - | `virtual void vf1()` |
| 2 | own | `vf2` | - | `virtual void vf2()` |
| 3 | own | `vf3` | - | `virtual void vf3()` |
| 4 | own | `vf4` | - | `virtual void vf4()` |
| 5 | own | `FUN_x28` | - | `virtual bool FUN_x28(unsigned`<br>`nId, void* pOut)` |

## Unk_QuestCondition

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/questdata.cpp:192` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| - | `unsigned` | `m_result` |  |
| - | `Unk_Arr16` | `m_list` |  |

## Unk_QuestIdIs

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/questdata.cpp:2013` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const int*` | `m_pKey` |  |

## Unk_QuestIdOrder

**struct** · size unknown · bases `Unk_BinaryFunction` (source) · vftable unknown · source `src/ms2/commonfiles/questdata.cpp:2669` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_QuestIdsPtrView

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/questdata.cpp:2224` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_reserved` |  |
| +0x08 | `ATL::CAtlArray<unsigned>*` | `m_p` |  |

## Unk_QuestLevelAbove

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/questdata.cpp:2035` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const int*` | `m_pLevel` |  |

## Unk_QuestLevelAbove2

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/questdata.cpp:2042` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const int*` | `m_pLevel` |  |

## Unk_QuestLevelFree

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/questdata.cpp:2029` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const int*` | `m_pLevel` |  |

## Unk_QuestMaskRange

**struct** · size unknown · bases `Unk_Z16i` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_tail.inl:74` · status partial

flags: placeholder-name, size-unknown

## Unk_QuestMaskView

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/interactobjectdata.cpp:64` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00[4]` |  |
| +0x20 | `ATL::CAtlArray<Unk_MaskEntry>` | `m_aMask` |  |

## Unk_QuestPrevIs

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/questdata.cpp:2019` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `const int*` | `m_pKey` |  |

## Unk_QuestRewardCalc

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/questmasktable.cpp:660` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_enabled` | ctor 1: 0 = the reward is not<br>paid (value 0) |
| +0x04 | `unsigned short` | `m_level` | the local player's level |
| +0x06 | `unsigned short` | `m_guildNpcLevel` | the guild's npc level<br>(CGuildInfo key 6) |
| +0x08 | `__int64` | `m_value` |  |
| +0x10 | `float` | `m_bonus` | the result is m_value * (1 +<br>m_bonus) |

## Unk_RangeBytes

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:21` · status full

flags: placeholder-name

## Unk_RangeProperty

**class** · size 0x78 (pin) · bases `Unk_RangeShape` (source) · vftable unknown · source `src/ms2/commonfiles/additionalactionadditional.h:175` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int m_n40, m_n44, m_n48,` | `m_n4c` |  |
| +0x50 | `int m_n50, m_n54, m_n58,` | `m_n5c` |  |
| +0x60 | `int m_n60, m_n64, m_n68,` | `m_n6c` |  |
| +0x70 | `int` | `m_n70` |  |

## Unk_RangeShape

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/additionalactionadditional.h:157` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nType` |  |
| +0x08 | `CString` | `m_str` |  |
| +0x10 | `float m_f10, m_f14, m_f18,` | `m_f1c` | (copied one by one in<br>0x1401945c0) |
| +0x20 | `efd::Point3` | `m_pt20` |  |
| +0x2c | `efd::Point3` | `m_pt2c` |  |
| +0x38 | `float` | `m_f38` |  |

## Unk_RangeUtf8

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:9` · status full

flags: placeholder-name

## Unk_Rec48

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:457` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `a` |  |
| - | `void*` | `b` |  |
| - | `int` | `n` |  |
| - | `float x, y,` | `z` |  |
| - | `u64` | `id` |  |
| - | `void*` | `c` |  |
| - | `int` | `d` |  |
| - | `int` | `e` |  |
| - | `void*` | `f` |  |
| - | `void*` | `g` |  |

## Unk_RecA

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:711` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `v` |  |
| - | `Unk_InnerA` | `in` |  |

## Unk_RecB

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:712` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `v` |  |
| - | `Unk_InnerB` | `in` |  |

## Unk_Ref16

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:183` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |
| - | `void*` | `m_p` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140266860_sharedptredrecords.cpp:77`, `src/ms2/unnamed/unit_140267670_additionaleffectcontext.cpp:15`

## Unk_RefRec

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:735` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `a` |  |
| - | `Unk_Ref16` | `r` |  |
| - | `int` | `flag` |  |
| - | `int` | `pad1c` |  |
| - | `i64 pad20, pad28,` | `tail` |  |

## Unk_RefT

**struct** · size unknown · bases `Unk_Ref16` (source) · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:509` · status partial

flags: placeholder-name, unit-local-view, size-unknown

*Other unit-local views:* `src/ms2/unnamed/unit_140267670_additionaleffectcontext.cpp:16`

## Unk_RegionTagHit

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/npcdata.cpp:992` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nMain` |  |
| - | `int` | `m_nSub` |  |

## Unk_RewardMap

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:134` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_head` |  |
| - | `size_t` | `m_size` |  |

## Unk_RewardPair

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.cpp:311` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `key` |  |
| - | `int` | `value` |  |

## Unk_Rgb3b

**class** · size 0x3 (comment) · vftable unknown · source `src/ms2/commonfiles/tinyxmlhelper.cpp:39` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char r, g,` | `b` |  |

*Other unit-local views:* `src/ms2/commonfiles/fieldproperty.h:17`, `src/ms2/unnamed/unit_1406c3700_fieldrgbcolor.cpp:25`

## Unk_RuAux

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/gameeventreturnuser.cpp:17` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RuManager

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameeventreturnuser.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x448]` |  |
| - | `Unk_RuMentoring` | `m_448` |  |

## Unk_SaleCtxPtrView

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/meratmarketbasketinfo.cpp:671` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `Unk_MmSaleCtx*` | `m_p` |  |

## Unk_SaRow

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:1562` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| +0x08 | `int` | `m_nValueType` | eOptionValue (0 none, 2 percent) |
| - | `int` | `m_0c` |  |
| +0x10 | `CStringW` | `m_strFormat` |  |
| +0x18 | `CStringW` | `m_strName` |  |

## Unk_SATypeInfo

**struct** · size 0x20 (comment) · vftable unknown · source `src/ms2/commonfiles/additionalactionadditional.cpp:384` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `int` | `m_bAllowAdditional` |  |
| - | `int` | `m_c` |  |
| - | `void*` | `m_10` |  |
| - | `void*` | `m_18` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiitemmergeoptiondialog.cpp:276`

## Unk_ScriptChoice

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/scriptptr.h:34` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_text` | "text" |
| +0x08 | `CStringA` | `m_goto` | "goto" |
| +0x10 | `CStringA` | `m_gotoFail` | "gotoFail" |

## Unk_ScriptPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/scriptptr.h:9` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad_00` |  |
| - | `T*` | `p` |  |

## Unk_ServerClock

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/timeutil.h:15` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_ShopLifeRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:199` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |
| - | `NpcShopItemLife*` | `m_p` |  |

## Unk_ShutdownInput

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/contentshutdown.cpp:11` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_ShutdownInput` | - | `virtual ~Unk_ShutdownInput(`<br>`)` |
| 1 | own | `Decode1` | - | `virtual unsigned char`<br>`Decode1()` |
| 2 | own | `Decode2` | - | `virtual unsigned short`<br>`Decode2()` |

## Unk_ShutdownOutput

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/contentshutdown.cpp:10` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_ShutdownOutput` | - | `virtual ~Unk_ShutdownOutput(`<br>`)` |
| 1 | own | `Encode1` | - | `virtual void Encode1(`<br>`unsigned char)` |
| 2 | own | `Encode2` | - | `virtual void Encode2(`<br>`unsigned short)` |

## Unk_SkillBlock150

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/skilloverlapcompare.h:135` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `SkillMagicControl` | `m_eEnable` | "enable" |
| +0x04 | `float` | `m_fMoveSpeed` |  |
| +0x08 | `float` | `m_fDuration` |  |
| +0x0c | `float` | `m_fMaxDistance` |  |

## Unk_SkillBlock160

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/skilloverlapcompare.h:149` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fMaxDegree` |  |
| +0x04 | `float` | `m_fMaxDistance` |  |
| +0x08 | `float` | `m_fMaxHeight` |  |
| +0x0c | `int` | `m_nUseMove` | "autoTargetUseMove" |

## Unk_SkillBlock170

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/skilloverlapcompare.h:164` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fUp` | "up" |
| +0x04 | `float` | `m_fBack` | "back" |

## Unk_SkillBlockA4

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/skilloverlapcompare.h:100` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_nInputSkill` | "inputSkill" |
| +0x04 | `unsigned` | `m_nOutputSkill` | "outputSkill" |
| +0x08 | `bool` | `m_bComboSkill` |  |
| +0x09 | `bool` | `m_bChargingSkill` |  |
| +0x0a | `bool` | `m_bDisableChargingAttackSkipFrame` |  |
| +0x0b | `bool` | `m_b0b` |  |

## Unk_SkillBlockB0

**struct** · size 0xa0 (pin) · vftable unknown · source `src/ms2/commonfiles/skilloverlapcompare.h:119` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrCheckEffectID` |  |
| +0x20 | `ATL::CAtlArray<`<br>`unsigned short>` | `m_arrCheckEffectLevel` |  |
| +0x40 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrCheckEffectOverlapCount` |  |
| +0x60 | `std::vector<`<br>`SkillCompareSign>` | `m_vCheckEffectCompareFunc` | (default Equals) |
| +0x78 | `ATL::CAtlArray<`<br>`unsigned>` | `m_arrChangeSkillID` |  |
| +0x98 | `SkillAutoChange` | `m_eAutoChange` |  |
| - | `int` | `m_n9c` |  |

## Unk_SkillFlags

**class** · size unknown · bases `StanceTable` (source) · vftable unknown · source `src/ms2/commonfiles/skilloverlapcompare.cpp:134` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SkillOverlapCondition

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/additionalactionadditional.h:209` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_b0` | a range check is set |
| +0x04 | `unsigned` | `m_nTargetCheckRange` |  |
| +0x08 | `unsigned` | `m_nTargetCheckMinRange` |  |
| +0x0c | `unsigned` | `m_nTargetInRangeCount` |  |
| +0x10 | `unsigned` | `m_nTargetFriendly` |  |
| +0x14 | `int` | `m_nTargetCountSign` | a SkillCompareSign |

## Unk_SkillSensor

**struct** · size 0x60 (pin) · bases `Unk_RangeShape` (source) · vftable unknown · source `src/ms2/commonfiles/skilloverlapcompare.h:176` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `unsigned` | `m_nSensorStartDelay` |  |
| +0x44 | `unsigned` | `m_nSensorSplashStartDelay` |  |
| +0x48 | `int` | `m_nSensorForceInvokeByInterval` |  |
| +0x4c | `unsigned` | `m_nTargetHasBuffID` |  |
| +0x50 | `unsigned` | `m_nTargetHasBuffOverlapCount` |  |
| +0x54 | `unsigned` | `m_nTargetHasNotBuffID` |  |
| +0x58 | `int` | `m_nTargetHasBuffOwner` |  |

## Unk_SkillWeapon

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/skilloverlapcompare.h:45` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nRightHand` | "rh" |
| +0x04 | `int` | `m_nLeftHand` | "lh" |

## Unk_SockItemMsg

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:856` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bValid` | +0 |
| - | `MS2Ptr<CItem>` | `m_spItem` | +8 |
| +0x18 | `int` | `m_nByte` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140f7d060_itemsocketsystempagesocketunlock.cpp:152`

## Unk_SockItemOne

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:867` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bFlag` | +0 |
| - | `__int64` | `m_nUid` | +8 |
| +0x10 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0x20 | `int` | `m_nByte` |  |

## Unk_SockItemPair

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:862` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<CItem>` | `m_spA` | +0 |
| +0x10 | `MS2Ptr<CItem>` | `m_spB` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140c4ffa0_itemsocketsystempagesockettransfer.cpp:110`

## Unk_SockMsg

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:822` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pVtbl` |  |
| - | `__int64` | `m_nUid` |  |
| - | `int` | `m_nByte` |  |

## Unk_SockMsgF

**struct** · size unknown · bases `Unk_SockMsg` (source) · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:832` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nExtra` |  |
| +0x20 | `float` | `m_fValue` |  |

## Unk_SockMsgGem

**struct** · size unknown · bases `Unk_SockMsg` (source) · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:837` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<TSocketGemStoneInfo>` | `m_spGem` |  |
| - | `__int64` | `m_n28` |  |
| - | `int` | `m_nB30` |  |
| - | `bool` | `m_bB34` |  |

## Unk_SockMsgI64

**struct** · size unknown · bases `Unk_SockMsg` (source) · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:828` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nExtra` |  |

## Unk_SockUidCountSlot

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:616` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nUid` |  |
| - | `__int64` | `m_nCount` |  |
| - | `int` | `m_nSlot` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140c47c80_gemstoneswappage.cpp:117`

## Unk_SockUidIntByte

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:629` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nUid` |  |
| - | `int` | `m_nValue` |  |
| - | `int` | `m_nByte` |  |

## Unk_SockUidList

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:635` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nUid` |  |
| - | `std::vector<__int64>` | `m_aUids` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140f7d060_itemsocketsystempagesocketunlock.cpp:146`

## Unk_SockUidPair

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemsocketsystemutil.cpp:624` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nFirst` |  |
| - | `__int64` | `m_nSecond` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140c4ffa0_itemsocketsystempagesockettransfer.cpp:105`

## Unk_SPD0

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:21` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `type` |  |
| - | `__int64` | `value` |  |
| - | `CStringW` | `s1` |  |
| - | `CStringW` | `s2` |  |

## Unk_SPDA

**class** · size 0x28 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:26` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_00` |  |
| - | `unsigned char` | `type` |  |
| - | `__int64` | `value` |  |
| - | `CStringW` | `s1` |  |
| - | `CStringW` | `s2` |  |

## Unk_SPDB

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:36` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `type` |  |
| - | `__int64` | `id` |  |
| - | `__int64` | `value` |  |
| - | `CStringW` | `s1` |  |
| - | `CStringW` | `s2` |  |
| - | `unsigned char` | `kind` |  |
| - | `int` | `flag` |  |
| - | `__int64` | `extra` |  |

## Unk_SPDByteRange

**struct** · size 0x2 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:9` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char lo,` | `hi` |  |

## Unk_SPDC

**class** · size 0x14 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:44` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int a, b, c,` | `d` |  |
| - | `unsigned char` | `e` |  |

*Other unit-local views:* `src/ms2/client/ms2/gamesocket.cpp:143`

## Unk_SPDE

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:52` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `kind` |  |
| - | `CStringW` | `name` |  |

## Unk_SPDF

**class** · size 0x58 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:60` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `a` |  |
| - | `int` | `b` |  |
| - | `__int64` | `c` |  |
| - | `CStringW` | `name` |  |
| - | `__int64` | `d` |  |
| - | `int` | `e` |  |
| - | `unsigned int` | `f` |  |
| - | `unsigned char` | `g` |  |
| - | `__int64 h, i,` | `j` |  |
| - | `int k,` | `l` |  |
| - | `__int64` | `m` |  |

## Unk_SPDG

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:69` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `a` |  |
| - | `__int64` | `b` |  |
| - | `__int64` | `c` |  |
| - | `CStringW` | `d` |  |

## Unk_SPDH

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:77` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `a` |  |
| - | `CStringW` | `b` |  |

## Unk_SPDI

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:85` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `kind` |  |
| - | `__int64` | `x` |  |
| - | `int` | `a` |  |
| - | `short` | `b` |  |
| - | `int c, d,` | `e` |  |
| - | `CStringW` | `s` |  |

## Unk_SPDJ

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:93` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `a` |  |

## Unk_SPDK

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:100` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `a` |  |
| - | `unsigned int` | `b` |  |
| - | `int` | `c` |  |

## Unk_SPDReader

**class** · size unknown · bases `CIOBuffer`, `CInputStream` (source) · vftable unknown · source `src/ms2/commonfiles/serverpacketdef.h:14` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_StatOptPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/stat.cpp:80` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_StlTag

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.h:11` · status stub

flags: placeholder-name, size-unknown

*Other unit-local views:* `src/ms2/commonfiles/commonstruct_wd.h:13`

## Unk_StopWatchCallback

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/timeutil.h:24` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Invoke` | - | `virtual void Invoke()` |

## Unk_Str16

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:332` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64 w0,` | `w1` |  |

## Unk_StreamTest

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/stream.cpp:31` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `byte` |  |
| - | `int` | `number` |  |
| - | `CStringW` | `text` |  |

## Unk_StreamWrapper

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/stream.h:155` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad00` |  |
| - | `void*` | `m_pad08` |  |
| - | `void*` | `m_pad10` |  |
| +0x18 | `Unk_CompressedStream` | `m_stream` |  |
| +0xa0 | `bool` | `m_dirty` |  |

## Unk_StringMgr

**class** · size unknown · bases `CommonString` (source) · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:114` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_StringOptionEntry

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:1407` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk00` |  |
| - | `bool` | `m_bSet` |  |
| - | `unsigned char` | `m_unk09[0x47]` |  |
| - | `CString` | `m_strValue` |  |

*Other unit-local views:* `src/ms2/client/ms2/stateidle.cpp:87`, `src/ms2/client/ms2/uibeautyshopdialog.cpp:345`, `src/ms2/client/ms2/uitencentcashchargedialog.cpp:40`

## Unk_StrVec

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:82` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_begin` |  |
| - | `void*` | `m_end` |  |
| - | `void*` | `m_cap` |  |

*Other unit-local views:* `src/ms2/client/ms2/loadingimagetable.cpp:62`

## Unk_TalkContentPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/scriptptr.h:42` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad_00` |  |
| - | `T*` | `p` |  |

## Unk_TimeFormat

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/commonutil.cpp:119` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CTime` | `m_time` |  |
| - | `CString` | `m_strFormat` |  |

## Unk_TimeRange

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/commonfiles/timeutil.h:65` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int startHour, startMinute, endHour,` | `endMinute` |  |

## Unk_TIter

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wd.h:20` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_TNode*` | `node` |  |

## Unk_TIterBool

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wd.h:22` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_TNode*` | `node` |  |
| - | `bool` | `inserted` |  |

## Unk_TiXmlAttribute

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdatastruct.cpp:150` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `unknown00[7]` | TiXmlBase, document, name,<br>value, prev |
| +0x38 | `Unk_TiXmlAttribute*` | `next` |  |

*Other unit-local views:* `src/ms2/commonfiles/skillleveldata.cpp:119`, `src/ms2/commonfiles/xmldata.cpp:16`

## Unk_TiXmlAttributeSet

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/itemdatastruct.cpp:158` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_TiXmlAttribute` | `sentinel` |  |

*Other unit-local views:* `src/ms2/commonfiles/skillleveldata.cpp:127`, `src/ms2/commonfiles/xmldata.cpp:24`

## Unk_TNode

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wd.h:16` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_TNode*` | `left` |  |
| - | `Unk_TNode*` | `parent` |  |
| - | `Unk_TNode*` | `right` |  |
| - | `char` | `color` |  |
| - | `char` | `isnil` |  |

## Unk_TOEntity

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/trafficoptimizer.h:19` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual Unk_TOList* vfunc_6()` |

## Unk_TOField

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/trafficoptimizer.h:25` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_TOList

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/trafficoptimizer.h:18` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `count` |  |
| - | `unsigned` | `pad_04` |  |
| - | `Unk_TORecord` | `records[1]` |  |

## Unk_TOPtr

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/trafficoptimizer.h:26` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_TORecord

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/trafficoptimizer.h:16` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `id` |  |
| - | `unsigned` | `pad_04` |  |
| - | `void*` | `pad_08` |  |
| - | `void*` | `pad_10` |  |
| - | `void*` | `pad_18` |  |

## Unk_TOTraits

**struct** · size unknown · bases `ATL::CElementTraits<unsigned int>` (source) · vftable unknown · source `src/ms2/commonfiles/trafficoptimizer.h:9` · status partial

flags: placeholder-name, size-unknown

## Unk_TreeLayout

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_3.cpp:301` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::_Compressed_pair<std::less<int>,`<br>`Unk_TreeInnerPair, true>` | `_Mypair` |  |

## Unk_TreeValue

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.h:40` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `key` |  |
| - | `int` | `value` |  |

## Unk_TrigPvpA

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/commonfiles/pvpinfo.h:58` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_0` |  |
| - | `unsigned __int64 m_8,` | `m_10` |  |
| - | `int m_18,` | `m_1c` |  |
| - | `__int64` | `m_20` |  |
| - | `unsigned __int64 m_28,` | `m_30` |  |
| - | `int m_38,` | `m_3c` |  |

*Other unit-local views:* `src/ms2/client/ms2/triggerservice.cpp:155`

## Unk_TrigPvpB

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/commonfiles/pvpinfo.h:68` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_0` |  |
| - | `unsigned __int64 m_8,` | `m_10` |  |
| - | `int m_18,` | `m_1c` |  |
| - | `__int64` | `m_20` |  |
| - | `unsigned __int64 m_28,` | `m_30` |  |
| - | `int m_38, m_3c, m_40,` | `m_44` |  |

*Other unit-local views:* `src/ms2/client/ms2/triggerservice.cpp:164`

## Unk_TrophyKey

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/itemdatatable.h:59` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_nId` |  |
| +0x04 | `unsigned` | `m_nLevel` |  |

## Unk_Tup8

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:184` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `v` |  |

## Unk_TVal

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wd.h:18` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_TNode*` | `head` |  |
| - | `u64` | `size` |  |

## Unk_UceAttachment

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/commonfiles/userconditioneventdata.h:17` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nJob` | "job" |
| +0x04 | `unsigned` | `m_nItemId` | "itemID" |
| +0x08 | `int` | `m_nItemRank` | "itemRank" (1 by default) |
| +0x0c | `unsigned` | `m_nItemCount` | "itemCount" |
| - | `int` | `m_pad_10` |  |

## Unk_UceMail

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/userconditioneventdata.h:29` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nUseMail` | "useMail" |
| +0x04 | `int` | `m_nContext` | "context" |
| +0x08 | `ATL::CAtlArray<Unk_UceAttachment>` | `m_attachments` |  |
| +0x28 | `__int64` | `m_nMeso` | "meso" |
| +0x30 | `__int64` | `m_nMerat` | "merat" |

## Unk_UceNotify

**struct** · size 0x38 (pin) · vftable unknown · source `src/ms2/commonfiles/userconditioneventdata.h:41` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nUseNotify` | "useNotify" |
| +0x04 | `int` | `m_nPreview` | "preview" |
| +0x08 | `CString` | `m_strDescKey` | "descKey" |
| +0x10 | `CString` | `m_strDescArg` | "descArg" |
| +0x18 | `ATL::CAtlArray<Unk_UceAttachment>` | `m_attachments` |  |

## Unk_UGCFloor

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/ugcmapdata.h:38` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `startHeight` |  |
| - | `int` | `field4` |  |

## Unk_UGCGroup

**struct** · size 0xc0 (pin) · vftable unknown · source `src/ms2/commonfiles/ugcmapdata.h:11` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `contractPrice` |  |
| - | `unsigned` | `contractPriceItemCode` |  |
| - | `int` | `extensionPrice` |  |
| - | `unsigned` | `extensionPriceItemCode` |  |
| +0x38 | `CString` | `previewIcon` |  |
| - | `int` | `buildingType` |  |
| +0x48 | `std::vector<unsigned>` | `privilegeNPC` |  |
| - | `unsigned` | `trophyID` |  |
| +0xa8 | `bool` | `adminOnly` |  |
| - | `int` | `triggerCount` |  |
| +0xb0 | `CString` | `indoorSizeType` |  |
| - | `int` | `useCouponEvent` |  |

## Unk_UgcItemInfoView

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/ugcdef.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x40]` |  |
| - | `CStringW` | `m_strName` |  |
| - | `int` | `m_nRarity` |  |

## Unk_UgcMusicInfo

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/ugcdef.h:404` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_n00` |  |
| +0x08 | `__int64` | `m_n08` |  |
| +0x10 | `__int64` | `m_n10` |  |
| +0x18 | `CStringW` | `m_str18` |  |

## Unk_UgcNullKey

**struct** · size 0x8 (comment) · vftable unknown · source `src/ms2/commonfiles/ugcdesigntable.cpp:32` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `m_nValue` |  |

## Unk_UgcPhysSvc

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/ugcmapdata_1.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |

## Unk_UgcRideeMgr

**class** · size unknown · bases `Unk_SingletonObj` (source) · vftable unknown · source `src/ms2/commonfiles/item.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_UIntArr

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/commonstruct_wa.h:216` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_data` |  |
| - | `size_t m_size, m_alloc,` | `m_grow` |  |

## Unk_UIPair

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:1015` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `first` |  |
| - | `int` | `second` |  |

## Unk_UserProxy

**class** · size 0x350 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:188` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_0,` | `m_8` |  |
| - | `int` | `m_10` |  |
| - | `unsigned char` | `m_14` |  |
| - | `__int64` | `m_18` |  |
| - | `int` | `m_20` |  |
| - | `unsigned char` | `m_24` |  |
| - | `int m_28, m_2c,` | `m_30` |  |
| - | `short` | `m_34` |  |
| - | `int m_38, m_3c, m_40, m_44,` | `m_48` |  |
| - | `unsigned short` | `m_4c` |  |
| - | `__int64` | `m_50` |  |
| - | `int` | `m_58[2]` |  |
| - | `__int64 m_60, m_68,` | `m_70` |  |
| - | `unsigned char` | `m_78` |  |
| - | `__int64 m_80,` | `m_88` |  |
| - | `int` | `m_90` |  |
| +0x94 | `Unk_UserProxyBits` | `m_94` |  |
| - | `int m_98, m_9c,` | `m_a0` |  |
| - | `__int64 m_a8, m_b0,` | `m_b8` |  |
| - | `int` | `m_c0` |  |
| +0xc4 | `Vector3` | `m_c4` |  |
| - | `int` | `m_d0` |  |
| +0xd4 | `Unk_UserProxyColor` | `m_d4` |  |
| +0xe0 | `Unk_UserProxyLabel` | `m_e0[3]` |  |
| +0x140 | `int` | `m_140[12]` |  |
| +0x170 | `std::set<unsigned`<br>`__int64>` | `m_170` | unsigned: erase(key)<br>0x1404bfb40 / find(key)<br>0x1404c0270 compare with<br>less<unsigned __int64><br>0x14044 |
| +0x180 | `int` | `m_180` |  |
| - | `bool` | `m_184` |  |
| - | `__int64` | `m_188` |  |
| - | `int m_190,` | `m_194` |  |
| - | `__int64` | `m_198` |  |
| - | `CString` | `m_1a0` |  |
| - | `int` | `m_1a8` |  |
| - | `short` | `m_1ac` |  |
| - | `__int64` | `m_1b0` |  |
| - | `ATL::CAtlList<__int64>`<br>`m_1b8,` | `m_1e8` |  |
| - | `CString` | `m_218` |  |
| - | `ATL::CAtlArray<MS2Ptr<`<br>`CItem>> m_220, m_240,` | `m_260` |  |
| - | `__int64 m_280,` | `m_288` |  |
| +0x290 | `CLockCriticalSection` | `m_290` |  |
| - | `CStringW m_2c0,` | `m_2c8` |  |
| - | `CString` | `m_2d0` |  |
| - | `CStringW` | `m_2d8` |  |
| +0x2e0 | `Club::UserClub` | `m_2e0` |  |
| - | `CStringW` | `m_328` |  |
| +0x330 | `Unk_UserProxyPtr<`<br>`CPlatformProxy>` | `m_330` |  |
| +0x340 | `Unk_UserProxyPtr<`<br>`CUserPlayInfoProxy>` | `m_340` |  |

## Unk_UserProxyBits

**class** · size 0x1 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:100` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_bits[1]` | Genuine packed seven-bit array, not<br>padding. |

## Unk_UserProxyClubPacket

**struct** · size 0x68 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:150` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64 m_0,` | `m_8` |  |
| - | `CStringW` | `m_10` |  |
| - | `__int64` | `m_18` |  |
| - | `Club::UserClub` | `m_20` |  |

## Unk_UserProxyColor

**class** · size 0xc (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:89` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_0, m_4,` | `m_8` |  |

## Unk_UserProxyConstLock

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:79` · status full

flags: placeholder-name, no-fields

## Unk_UserProxyFlagsPacket

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:131` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_0` |  |
| - | `int m_8,` | `m_c` |  |
| - | `unsigned short` | `m_10` |  |

## Unk_UserProxyItemData

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/commonfiles/item.h:81` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`Unk_UserProxyItemData* pSrc)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(__int64)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(CInputStream*)` |

## Unk_UserProxyLabel

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:114` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_0` |  |
| - | `int m_8, m_c,` | `m_10` |  |
| - | `__int64` | `m_18` |  |

## Unk_UserProxyPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:10` · status full

flags: placeholder-name, no-fields

## Unk_UserProxyStatsPacket

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:141` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_0` |  |
| - | `int m_8, m_c,` | `m_10` |  |

## Unk_UserProxySummaryPacket

**struct** · size 0xa8 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:164` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_0` |  |
| - | `CStringW` | `m_8` |  |
| - | `unsigned char` | `m_10` |  |
| - | `int` | `m_14` |  |
| - | `short` | `m_18` |  |
| - | `int m_1c,` | `m_20` |  |
| - | `unsigned char` | `m_24` |  |
| - | `__int64` | `m_28` |  |
| - | `CStringW` | `m_30` |  |
| - | `CString` | `m_38` |  |
| - | `Club::UserClub` | `m_40` |  |
| - | `Unk_UserProxyPtr<CPlatformProxy>` | `m_88` |  |
| - | `CString` | `m_98` |  |
| - | `__int64` | `m_a0` |  |

## Unk_UserProxyTriggerText

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/commonfiles/userproxy.h:338` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW m_0,` | `m_8` |  |
| +0x10 | `int` | `m_10` |  |

## Unk_V3

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:740` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_VDtor

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:239` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_VDtor` | - | `virtual ~Unk_VDtor()` |

## Unk_Vec3f

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/fieldproperty.h:18` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1406c3700_fieldrgbcolor.cpp:19`

## Unk_VftableEmitTag

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/gameevent.h:24` · status stub

flags: placeholder-name, size-unknown

## Unk_WcIt

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.cpp:103` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `node` |  |

## Unk_WcPtrFn

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.cpp:160` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `ptr` |  |
| - | `void*` | `fn` |  |

## Unk_WcPtrPair

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.h:64` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `m_0` |  |

## Unk_WcSelf

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_wc.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64` | `m_0` |  |

## Unk_WideMaximum

**struct** · size 0x4 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:13` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `maximum` |  |

## Unk_WideRange

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/commonfiles/constraints.h:15` · status full

flags: placeholder-name

## Unk_Z16

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:573` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64 a,` | `b` |  |

## Unk_Z16i

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/questmasktable.h:16` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int a, b, c,` | `d` |  |

*Other unit-local views:* `src/ms2/commonfiles/commonstruct_2.cpp:745`

## Unk_Z24

**struct** · size unknown · vftable unknown · source `src/ms2/commonfiles/commonstruct_2.cpp:627` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `i64 a, b,` | `c` |  |

## UnlimitedEnchantOption

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142da3010` · source `src/ms2/commonfiles/unlimitedenchantoption.h:18` · status full

RTTI `UnlimitedEnchantOption` · TD `0x143a673b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The stat options of one slot / grade. RTTI UnlimitedEnchantOption, 0x38 bytes, base CPtred, vftable 0x142da3010.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `StatMap` | `m_stats` |  |
| +0x28 | `SpecialMap` | `m_specials` |  |

### Vftable `0x142da3010` · subobject +0x0 · 1 slots

COL `0x143250a38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408ccb50` | `UnlimitedEnchantOption::`<br>`~UnlimitedEnchantOption` | - |

Vftable symbol(s): `??_7UnlimitedEnchantOption@@6B@`

## UnlimitedEnchantTable

**class** · size 0x68 (pin) · bases `TSingleton<UnlimitedEnchantTable>`, `CValidData<UnlimitedEnchantTable>` (source) · vftable `0x142da3040` (base subobject) · source `src/ms2/commonfiles/unlimitedenchantoption.h:42` · status partial

RTTI `UnlimitedEnchantTable` · TD `0x143a673e8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // The table. RTTI UnlimitedEnchantTable, 0x68 bytes: TSingleton +0, CValidData +8, slot -> grade -> option map +0x10 and the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UnlimitedEnchantTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`UnlimitedEnchantTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bValid` | DAT_143ab24e8 |
| +0x10 | `std::map<int, GradeMap>` | `m_options` | slot -> grade |
| +0x20 | `std::vector<unsigned>` | `m_cost1` |  |
| +0x38 | `std::vector<unsigned>` | `m_cost2` |  |
| +0x50 | `std::vector<unsigned>` | `m_cost3` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UnlimitedEnchantTable` | `0x1408c3750` | `virtual`<br>`~UnlimitedEnchantTable(`<br>`)` |

### Vftable `0x142da3040` · subobject +0x0 · 1 slots

COL `0x143250ab8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408ccb90` | `UnlimitedEnchantTable::`<br>`~UnlimitedEnchantTable` | yes |

### Vftable `0x142da3050` · subobject +0x8 · 1 slots

COL `0x143250c08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408cc9b8` | `UnlimitedEnchantTable::`<br>`~UnlimitedEnchantTable` | yes |

Vftable symbol(s): `??_7UnlimitedEnchantTable@@6B?$TSingleton@VUnlimitedEnchantTable@@@@@`, `??_7UnlimitedEnchantTable@@6B?$CValidData@VUnlimitedEnchantTable@@@@@`

## UserEventContext

**class** · size unknown · vftable unknown · source `src/ms2/commonfiles/usereventcontext.h:73` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_EventCore` | `data` |  |
| +0x50 | `ATL::CAtlArray<Unk_EventItem>` | `items` |  |
| +0x70 | `ATL::CAtlArray<Unk_EventExtra>` | `extras` |  |

## WeddingHallReservationFee

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d15b50` · source `src/ms2/commonfiles/commonstruct_wa.h:182` · status partial

RTTI `WeddingHallReservationFee` · TD `0x143a556c8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_values[4]` |  |
| - | `__int64` | `m_total` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingHallReservationFee` | `0x14026e750` | `virtual`<br>`~WeddingHallReservationFee(`<br>`)` |

### Vftable `0x142d15b50` · subobject +0x0 · 1 slots

COL `0x143229848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402801b0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7WeddingHallReservationFee@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - commonfiles](Class-Atlas---commonfiles)

