# Recovered placeholders (src/ms2/placeholder) (T - W)

[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder) · 210 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## TiXmlPrinter

**class** · size 0x28 (pin) · bases `TiXmlVisitor` (source) · vftable `0x142d781a8` · source `src/ms2/placeholder/tixmlprinter.h:111` · status partial

RTTI `TiXmlPrinter` · TD `0x143a613e0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TiXmlVisitor` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `depth` |  |
| +0x0c | `bool` | `simpleTextPrint` |  |
| +0x10 | `TiXmlString` | `buffer` |  |
| +0x18 | `TiXmlString` | `indent` |  |
| +0x20 | `TiXmlString` | `lineBreak` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `VisitEnter` | `0x140871b80` | `virtual bool VisitEnter(const`<br>`TiXmlDocument& doc)` |
| 1 | own | `VisitExit` | `0x140871ba0` | `virtual bool VisitExit(const`<br>`TiXmlDocument& doc)` |
| 2 | own | `VisitEnter` | `0x140871bc0` | `virtual bool VisitEnter(const`<br>`TiXmlElement& element, const`<br>`TiXmlAttribute* firstAttribute)` |
| 3 | own | `VisitExit` | `0x140871d60` | `virtual bool VisitExit(const`<br>`TiXmlElement& element)` |
| 4 | own | `Visit` | `0x140871e20` | `virtual bool Visit(const`<br>`TiXmlDeclaration& declaration)` |
| 5 | own | `Visit` | `0x140871e80` | `virtual bool Visit(const`<br>`TiXmlText& text)` |
| 6 | own | `Visit` | `0x140871fd0` | `virtual bool Visit(const`<br>`TiXmlComment& comment)` |
| 7 | own | `Visit` | `0x140872050` | `virtual bool Visit(const`<br>`TiXmlUnknown& unknown)` |

### Vftable `0x142d781a8` · subobject +0x0 · 9 slots

COL `0x143243e78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a95d0` | `TiXmlPrinter::~TiXmlPrinter` | - |
| 1 | `0x140871bc0` | `TiXmlPrinter::VisitEnter` | yes |
| 2 | `0x140871b80` | `TiXmlPrinter::VisitEnter` | yes |
| 3 | `0x140871d60` | `TiXmlPrinter::VisitExit` | yes |
| 4 | `0x140871ba0` | `TiXmlPrinter::VisitExit` | yes |
| 5 | `0x140872050` | `TiXmlPrinter::Visit` | yes |
| 6 | `0x140871fd0` | `TiXmlPrinter::Visit` | yes |
| 7 | `0x140871e80` | `TiXmlPrinter::Visit` | yes |
| 8 | `0x140871e20` | `TiXmlPrinter::Visit` | yes |

Vftable symbol(s): `??_7TiXmlPrinter@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/tinyxml.h:1721`

## TiXmlString

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/tixmlprinter.h:17` · status full

flags: assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Rep*` | `rep_` |  |
| static | `Rep` | `nullrep_` |  |

*Other unit-local views:* `src/ms2/commonfiles/tinystr.h:35`

*Nested types:* `Rep`

## TiXmlVisitor

**class** · size 0x8 (scan) · vftable `0x142d78158` · source `src/ms2/placeholder/tixmlprinter.h:84` · status partial

RTTI `TiXmlVisitor` · TD `0x143a613b8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

### Vftable `0x142d78158` · subobject +0x0 · 9 slots

COL `0x143243e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9610` | `TiXmlVisitor::~TiXmlVisitor` | - |
| 1 | `0x1406ae1e0` | `TiXmlVisitor::VisitEnter` | - |
| 2 | `0x1406ae1d0` | `TiXmlVisitor::VisitEnter` | - |
| 3 | `0x1406ae210` | `TiXmlVisitor::VisitExit` | - |
| 4 | `0x1406ae200` | `TiXmlVisitor::VisitExit` | - |
| 5 | `0x1406ae1c0` | `TiXmlVisitor::Visit` | - |
| 6 | `0x1406ae190` | `TiXmlVisitor::Visit` | - |
| 7 | `0x1406ae1b0` | `TiXmlVisitor::Visit` | - |
| 8 | `0x1406ae1a0` | `TiXmlVisitor::Visit` | - |

Vftable symbol(s): `??_7TiXmlVisitor@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/tinyxml.h:110`

## TPtredDummy

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/placeholder/tptreddummy.h:9` · status partial

RTTI `V?$TPtredDummy::V?$CRBMap::HV?$TPtr::VCSeasonData` · flags: size-unknown, offsets-incomplete

> // tptreddummy.h - TPtredDummy<T> (RTTI name, e.g. .?AV?$TPtredDummy@V?$CRBMap@HV?$TPtr@VCSeasonData@@...): the heap box

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `T` | `value` |  |

## TPtrValue

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/tptrvalue.h:18` · status partial

flags: assumed-names, size-unknown, offsets-incomplete

> // tptrvalue.h - PLACEHOLDER for TPtrValue<T> (RTTI-less; the smart pointer to the value inside a TPtredDummy<T> box).

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## TransparencyMaterial

**class** · size 0x38 (pin) · bases `NiRefObject` (source) · vftable `0x142f882e8` · source `src/ms2/placeholder/transparencymaterial.h:21` · status partial

RTTI `names` · TD `0x143a6a568` · 1 RTTI vftables, 5 slots · flags: assumed-names, rtti-vftables

> // transparencymaterial.h - PLACEHOLDER for TransparencyMaterial / TransparencyStandardMaterial (RTTI names). NOT an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `NiRenderObject*` | `m_pGeometry` |  |
| +0x18 | `efd::SmartPointer<NiAlphaProperty>` | `m_spAlpha` |  |
| +0x20 | `efd::SmartPointer<`<br>`NiVertexColorProperty>` | `m_spVertexColor` |  |
| +0x28 | `efd::SmartPointer<NiMaterialProperty>` | `m_spMaterial` |  |
| +0x30 | `efd::SmartPointer<NiZBufferProperty>` | `m_spZBuffer` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TransparencyMaterial` | `0x141860060` | `virtual`<br>`~TransparencyMaterial(`<br>`)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`const NiBound& kBound)`<br>`= 0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`) = 0` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`float fAlpha) = 0` |

### Vftable `0x142f882e8` · subobject +0x0 · 5 slots

COL `0x1432bac60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141860ac0` | `TransparencyMaterial::~TransparencyMaterial` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7TransparencyMaterial@@6B@`

## TransparencyStandardMaterial

**class** · size 0x38 (pin) · bases `TransparencyMaterial` (source) · vftable `0x142dc3b48` · source `src/ms2/placeholder/transparencymaterial.h:42` · status partial

RTTI `names` · TD `0x143a6a530` · 1 RTTI vftables, 5 slots · flags: assumed-names, no-fields, rtti-vftables

> // transparencymaterial.h - PLACEHOLDER for TransparencyMaterial / TransparencyStandardMaterial (RTTI names). NOT an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TransparencyMaterial` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x141860b20` | `virtual void vfunc_2(const`<br>`NiBound& kBound)` |
| 3 | own | `vfunc_3` | `0x141860bd0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141860bf0` | `virtual void vfunc_4(float fAlpha)` |

### Vftable `0x142dc3b48` · subobject +0x0 · 5 slots

COL `0x143258a10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a178e0` | `TransparencyStandardMaterial::`<br>`~TransparencyStandardMaterial` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141860b20` | `TransparencyStandardMaterial::vfunc_2` | yes |
| 3 | `0x141860bd0` | `TransparencyStandardMaterial::vfunc_3` | yes |
| 4 | `0x141860bf0` | `TransparencyStandardMaterial::vfunc_4` | yes |

Vftable symbol(s): `??_7TransparencyStandardMaterial@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubemotionmanager.cpp:66`

## TUserCommandInfo

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142efb0b0` · source `src/ms2/placeholder/tusercommandinfo.h:5` · status partial

RTTI `TUserCommandInfo` · TD `0x143a884a8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI TUserCommandInfo, source field names inferred from chatCommand.xml.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `function` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TUserCommandInfo` | - | `virtual ~TUserCommandInfo()`<br>`= default` |

### Vftable `0x142efb0b0` · subobject +0x0 · 1 slots

COL `0x143293df8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413714d0` | `TUserCommandInfo::~TUserCommandInfo` | yes |

Vftable symbol(s): `??_7TUserCommandInfo@@6B@`

## UGCCubePalette

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142e3e7d0` · source `src/ms2/placeholder/ugccubepalette.h:27` · status full

TD `0x143a78d58` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ItemMap` | `mapItems` | the cube items of the item table that are not<br>stocked or owned |

### Vftable `0x142e3e7d0` · subobject +0x0 · 1 slots

COL `0x143276040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140df5d30` | `UGCCubePalette::~UGCCubePalette` | - |

*Nested types:* `UGCCube`

## UIBottomCenterAlignManager

**class** · size 0x8 (pin) · bases `TSingleton<UIBottomCenterAlignManager>` (source) · vftable `0x142df0168` · source `src/ms2/placeholder/uibottomcenteralignmanager.h:10` · status partial

RTTI `UIBottomCenterAlignManager` · TD `0x143a6fb48` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // uibottomcenteralignmanager.h - PLACEHOLDER for UIBottomCenterAlignManager (RTTI .?AVUIBottomCenterAlignManager@@, 0x8 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIBottomCenterAlignManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBottomCenterAlignManager` | `0x140bc1700` | `virtual`<br>`~UIBottomCenterAlignManager(`<br>`)` |

### Vftable `0x142df0168` · subobject +0x0 · 1 slots

COL `0x1432648a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc19a0` | `UIBottomCenterAlignManager::`<br>`~UIBottomCenterAlignManager` | yes |

## UIBuddyEventDispatcher

**class** · size 0x28 (pin) · bases `TSingleton<UIBuddyEventDispatcher>` (source) · vftable `0x142f96518` · source `src/ms2/placeholder/uibuddyeventdispatcher.h:14` · status partial

RTTI `UIBuddyEventDispatcher` · TD `0x143a98590` · 1 RTTI vftables, 15 slots · flags: assumed-names, rtti-vftables

> // uibuddyeventdispatcher.h - PLACEHOLDER for UIBuddyEventDispatcher (RTTI .?AVUIBuddyEventDispatcher@@, 0x28 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIBuddyEventDispatcher>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<`<br>`UIBuddyEventListener*>` | `m_8` | the registered listeners |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBuddyEventDispatcher` | `0x1418d9400` | `virtual`<br>`~UIBuddyEventDispatcher(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1418d9570` | `virtual void vfunc_1(`<br>`__int64 nId)` |
| 2 | own | `vfunc_2` | `0x1418d9600` | `virtual void vfunc_2(`<br>`__int64 nId)` |
| 3 | own | `vfunc_3` | `0x1418d9690` | `virtual void vfunc_3(`<br>`__int64 nId)` |
| 4 | own | `vfunc_4` | `0x1418d9720` | `virtual void vfunc_4(`<br>`__int64 nId, int n)` |
| 5 | own | `vfunc_5` | `0x1418d97b0` | `virtual void vfunc_5(`<br>`__int64 nId)` |
| 6 | own | `vfunc_6` | `0x1418d9840` | `virtual void vfunc_6(`<br>`__int64 nId)` |
| 7 | own | `vfunc_7` | `0x1418d98d0` | `virtual void vfunc_7(`<br>`__int64 nId)` |
| 8 | own | `vfunc_8` | `0x1418d9960` | `virtual void vfunc_8(`<br>`__int64 nId)` |
| 9 | own | `vfunc_9` | `0x1418d99f0` | `virtual void vfunc_9(`<br>`__int64 nId)` |
| 10 | own | `vfunc_10` | `0x1418d9a80` | `virtual void vfunc_10(`<br>`__int64 nId, int n)` |
| 11 | own | `vfunc_11` | `0x1418d9b10` | `virtual void vfunc_11(`<br>`__int64 nId)` |
| 12 | own | `vfunc_12` | `0x1418d9ba0` | `virtual void vfunc_12(`<br>`__int64 nId)` |
| 13 | own | `vfunc_13` | `0x1418d9c30` | `virtual void vfunc_13(`<br>`__int64 nId)` |
| 14 | own | `vfunc_14` | `0x1418d9cc0` | `virtual void vfunc_14(`<br>`)` |

### Vftable `0x142f96518` · subobject +0x0 · 15 slots

COL `0x1432bdc00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418d9e50` | `UIBuddyEventDispatcher::`<br>`~UIBuddyEventDispatcher` | yes |
| 1 | `0x1418d9570` | `UIBuddyEventDispatcher::vfunc_1` | yes |
| 2 | `0x1418d9600` | `UIBuddyEventDispatcher::vfunc_2` | yes |
| 3 | `0x1418d9690` | `UIBuddyEventDispatcher::vfunc_3` | yes |
| 4 | `0x1418d9720` | `UIBuddyEventDispatcher::vfunc_4` | yes |
| 5 | `0x1418d97b0` | `UIBuddyEventDispatcher::vfunc_5` | yes |
| 6 | `0x1418d9840` | `UIBuddyEventDispatcher::vfunc_6` | yes |
| 7 | `0x1418d98d0` | `UIBuddyEventDispatcher::vfunc_7` | yes |
| 8 | `0x1418d9960` | `UIBuddyEventDispatcher::vfunc_8` | yes |
| 9 | `0x1418d99f0` | `UIBuddyEventDispatcher::vfunc_9` | yes |
| 10 | `0x1418d9a80` | `UIBuddyEventDispatcher::vfunc_10` | yes |
| 11 | `0x1418d9b10` | `UIBuddyEventDispatcher::vfunc_11` | yes |
| 12 | `0x1418d9ba0` | `UIBuddyEventDispatcher::vfunc_12` | yes |
| 13 | `0x1418d9c30` | `UIBuddyEventDispatcher::vfunc_13` | yes |
| 14 | `0x1418d9cc0` | `UIBuddyEventDispatcher::vfunc_14` | yes |

## UIBuddyEventListener

**class** · size 0x8 (pin) · vftable `0x142f96488` · source `src/ms2/placeholder/uibuddyeventlistener.h:9` · status partial

RTTI `UIBuddyEventListener` · TD `0x143a756f0` · 1 RTTI vftables, 15 slots · flags: assumed-names, no-fields, rtti-vftables

> // uibuddyeventlistener.h - PLACEHOLDER for UIBuddyEventListener (RTTI .?AVUIBuddyEventListener@@): the 8-byte (vftable only)

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBuddyEventListener` | `0x1418d9390` | `virtual`<br>`~UIBuddyEventListener(`<br>`)` |

### Vftable `0x142f96488` · subobject +0x0 · 15 slots

COL `0x1432bdbd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418d9e90` | `UIBuddyEventListener::~UIBuddyEventListener` | yes |
| 1 | `0x140d13cd0` | `UIBuddyEventListener::vfunc_buddy_1` | - |
| 2 | `0x140d13cf0` | `UIBuddyEventListener::vfunc_buddy_2` | - |
| 3 | `0x140d13cc0` | `UIBuddyEventListener::vfunc_buddy_3` | - |
| 4 | `0x1418da220` | `UIBuddyEventListener::vfunc_buddy_4` | - |
| 5 | `0x140d13d10` | `UIBuddyEventListener::vfunc_buddy_5` | - |
| 6 | `0x140d13d00` | `UIBuddyEventListener::vfunc_buddy_6` | - |
| 7 | `0x1418d8ff0` | `UIBuddyEventListener::vfunc_buddy_7` | - |
| 8 | `0x140d13ce0` | `UIBuddyEventListener::vfunc_buddy_8` | - |
| 9 | `0x140d13d40` | `UIBuddyEventListener::vfunc_buddy_9` | - |
| 10 | `0x140d13d50` | `UIBuddyEventListener::vfunc_buddy_10` | - |
| 11 | `0x140d13d30` | `UIBuddyEventListener::vfunc_buddy_11` | - |
| 12 | `0x140d13d60` | `UIBuddyEventListener::vfunc_buddy_12` | - |
| 13 | `0x140d13d70` | `UIBuddyEventListener::vfunc_buddy_13` | - |
| 14 | `0x140d13d20` | `UIBuddyEventListener::vfunc_buddy_14` | - |

## UIBuiltInDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142f96f50` · source `src/ms2/placeholder/uibuiltindialog.h:12` · status partial

RTTI `UIBuiltInDialog` · TD `0x143a859d8` · 2 RTTI vftables, 85 slots · flags: assumed-names, no-fields, rtti-vftables

> // uibuiltindialog.h - PLACEHOLDER for UIBuiltInDialog (RTTI .?AVUIBuiltInDialog@@, 0x178 bytes), the base of the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIBuiltInDialog` | `0x1418dd000` | `virtual ~UIBuiltInDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1418dd040` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x1418dd150` | `virtual void OnLoadInit(`<br>`)` |
| 67 | own | `vfunc_67` | `0x1418dd090` | `virtual void vfunc_67()` |

### Vftable `0x142f96f50` · subobject +0x0 · 84 slots

COL `0x1432bde90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418dd180` | `UIBuiltInDialog::~UIBuiltInDialog` | yes |
| 1 | `0x1418dd040` | `UIBuiltInDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1418dd150` | `UIBuiltInDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141925a50` | `UIDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x1419257b0` | `UIDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x141924a10` | `UIDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1418dd090` | `UIBuiltInDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142f971f8` · subobject +0x18 · 1 slots

COL `0x1432bdeb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

## UICommon::CMyPCKeyInputController

**class** · size 0x48 (pin) · namespace `UICommon` · vftable `0x142f9cae8` · source `src/ms2/placeholder/cmypckeyinputcontroller.h:15` · status partial

RTTI `CMyPCKeyInputController` · TD `0x143a98a10` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cmypckeyinputcontroller.h - PLACEHOLDER for UICommon::CMyPCKeyInputController (RTTI, 72 bytes, vftable

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::set<int>` | `m_move` |  |
| +0x18 | `std::set<int>` | `m_skill` |  |
| +0x28 | `std::set<int>` | `m_attack` |  |
| +0x38 | `int` | `m_nMove` |  |
| +0x3c | `int` | `m_nSkill` |  |
| +0x40 | `int` | `m_nAttack` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMyPCKeyInputController` | `0x141900e70` | `virtual`<br>`~CMyPCKeyInputController(`<br>`)` |

### Vftable `0x142f9cae8` · subobject +0x0 · 1 slots

COL `0x1432be8b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141904a30` | `CMyPCKeyInputController::UICommon::`<br>`~UICommon` | - |

Vftable symbol(s): `??_7CMyPCKeyInputController@UICommon@@6B@`

## UIDamageFont

**class** · size 0x80 (pin) · bases `UIObject` (source) · vftable `0x142e418c8` · source `src/ms2/placeholder/uidamagefont.h:25` · status partial

RTTI `UIDamageFont` · TD `0x143a6de98` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

> // UIDamageFont: RTTI .?AVUIDamageFont@@, 0x80 bytes. One "DamageFont_<name>" swf.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `CString` | `m_strName` |  |
| +0x70 | `MS2Ptr<TDamageFontAttr>` | `m_spAttr` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDamageFont` | `0x140e0dd20` | `virtual ~UIDamageFont() =`<br>`default` |
| 1 | own | `GetTypeName` | `0x140e0db60` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e0dbb0` | `virtual void OnLoadComplete(`<br>`)` |

### Vftable `0x142e418c8` · subobject +0x0 · 52 slots

COL `0x143276820` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e0ddf0` | `UIDamageFont::~UIDamageFont` | yes |
| 1 | `0x140e0db60` | `UIDamageFont::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e0dbb0` | `UIDamageFont::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422dc710` | `UISwfEntity::vfunc_28` | - |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x1422dc7b0` | `UISwfEntity::vfunc_32` | - |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x1422dc8c0` | `UISwfEntity::vfunc_41` | - |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e0de30` | `UIDamageFont::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142e41a70` · subobject +0x18 · 1 slots

COL `0x1432768b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/unnamed/unit_140e0da60_uidamagefont.cpp:31`

## UIDialogEventDispatcher

**class** · size 0x28 (pin) · bases `TSingleton<UIDialogEventDispatcher>` (source) · vftable `0x142fa1980` · source `src/ms2/placeholder/uidialogeventdispatcher.h:13` · status partial

RTTI `UIDialogEventDispatcher` · TD `0x143a7a2e0` · 1 RTTI vftables, 5 slots · flags: assumed-names, rtti-vftables

> // uidialogeventdispatcher.h - PLACEHOLDER for UIDialogEventDispatcher (RTTI .?AVUIDialogEventDispatcher@@, 0x28 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIDialogEventDispatcher>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<`<br>`UIDialogEventListener*>` | `m_8` | the registered listeners |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDialogEventDispatcher` | `0x141928000` | `virtual`<br>`~UIDialogEventDispatcher(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141928170` | `virtual void vfunc_1(`<br>`int)` |
| 2 | own | `vfunc_2` | `0x141928200` | `virtual void vfunc_2(`<br>`int)` |
| 3 | own | `vfunc_3` | `0x141928290` | `virtual void vfunc_3(`<br>`void*)` |
| 4 | own | `vfunc_4` | `0x141928320` | `virtual void vfunc_4(`<br>`void*)` |

### Vftable `0x142fa1980` · subobject +0x0 · 5 slots

COL `0x1432bf840` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419284b0` | `UIDialogEventDispatcher::`<br>`~UIDialogEventDispatcher` | yes |
| 1 | `0x141928170` | `UIDialogEventDispatcher::vfunc_1` | yes |
| 2 | `0x141928200` | `UIDialogEventDispatcher::vfunc_2` | yes |
| 3 | `0x141928290` | `UIDialogEventDispatcher::vfunc_3` | yes |
| 4 | `0x141928320` | `UIDialogEventDispatcher::vfunc_4` | yes |

## UIDialogEventListener

**class** · size 0x8 (pin) · vftable `0x142fa1940` · source `src/ms2/placeholder/uidialogeventlistener.h:13` · status partial

RTTI `UIDialogEventListener` · TD `0x143a7bf90` · 1 RTTI vftables, 5 slots · flags: assumed-names, no-fields, rtti-vftables

> // uidialogeventlistener.h - PLACEHOLDER for UIDialogEventListener (RTTI .?AVUIDialogEventListener@@), the 8-byte

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDialogEventListener` | `0x141927f90` | `virtual`<br>`~UIDialogEventListener(`<br>`)` |

### Vftable `0x142fa1940` · subobject +0x0 · 5 slots

COL `0x1432bf818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419284f0` | `UIDialogEventListener::`<br>`~UIDialogEventListener` | yes |
| 1 | `0x140e99b00` | `UIDialogEventListener::vfunc_dl_1` | - |
| 2 | `0x140e99af0` | `UIDialogEventListener::vfunc_dl_2` | - |
| 3 | `0x140e99b20` | `UIDialogEventListener::vfunc_dl_3` | - |
| 4 | `0x140e99b10` | `UIDialogEventListener::vfunc_dl_4` | - |

## UIEntityEventDispatcher

**class** · size 0x28 (pin) · bases `TSingleton<UIEntityEventDispatcher>` (source) · vftable `0x142fa36e8` · source `src/ms2/placeholder/uientityeventdispatcher.h:17` · status partial

RTTI `UIEntityEventDispatcher` · TD `0x143a992d8` · 1 RTTI vftables, 6 slots · flags: assumed-names, rtti-vftables

> // uientityeventdispatcher.h - PLACEHOLDER for UIEntityEventDispatcher (RTTI .?AVUIEntityEventDispatcher@@, 0x28 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIEntityEventDispatcher>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<`<br>`UIEntityEventListener*>` | `m_listeners` | the registered listeners |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIEntityEventDispatcher` | - | `virtual`<br>`~UIEntityEventDispatcher(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`const egf::EntityID&`<br>`evt)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`const egf::EntityID&`<br>`evt)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`MS2Ptr<CProxyGameObject>`<br>`p)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`MS2Ptr<CProxyGameObject>`<br>`p)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`MS2Ptr<CProxyGameObject>`<br>`p, int n)` |

### Vftable `0x142fa36e8` · subobject +0x0 · 6 slots

COL `0x1432bfe18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141930ea0` | `UIEntityEventDispatcher::`<br>`~UIEntityEventDispatcher` | yes |
| 1 | `0x1419309e0` | `UIEntityEventDispatcher::vfunc_1` | yes |
| 2 | `0x141930a90` | `UIEntityEventDispatcher::vfunc_2` | yes |
| 3 | `0x141930b40` | `UIEntityEventDispatcher::vfunc_3` | yes |
| 4 | `0x141930c00` | `UIEntityEventDispatcher::vfunc_4` | yes |
| 5 | `0x141930cc0` | `UIEntityEventDispatcher::vfunc_5` | yes |

## UIEntityEventListener

**class** · size 0x8 (pin) · vftable `0x142fa36a0` · source `src/ms2/placeholder/uientityeventlistener.h:15` · status partial

RTTI `UIEntityEventListener` · TD `0x143a726d0` · 1 RTTI vftables, 6 slots · flags: assumed-names, no-fields, rtti-vftables

> // uientityeventlistener.h - PLACEHOLDER for UIEntityEventListener (RTTI .?AVUIEntityEventListener@@): the 8-byte (vftable

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIEntityEventListener` | - | `virtual`<br>`~UIEntityEventListener(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`void*)` |
| 2 | own | `vfunc_o70_2` | - | `virtual void vfunc_o70_2(`<br>`const void*)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`MS2Ptr<CProxyGameObject>`<br>`spActor)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`MS2Ptr<CProxyGameObject>`<br>`spActor)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`MS2Ptr<CProxyGameObject>`<br>`spActor, int)` |

### Vftable `0x142fa36a0` · subobject +0x0 · 6 slots

COL `0x1432bfdf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141930ee0` | `UIEntityEventListener::`<br>`~UIEntityEventListener` | yes |
| 1 | `0x141930750` | `UIEntityEventListener::vfunc_1` | yes |
| 2 | `0x141930770` | `UIEntityEventListener::vfunc_o70_2` | yes |
| 3 | `0x141930790` | `UIEntityEventListener::vfunc_3` | yes |
| 4 | `0x1419307c0` | `UIEntityEventListener::vfunc_4` | yes |
| 5 | `0x1419307f0` | `UIEntityEventListener::vfunc_5` | yes |

## UIHeadUpDisplay

**class** · size 0x70 (pin) · bases `UIObject` (source) · vftable `0x142faffc0` · source `src/ms2/placeholder/uiheadupdisplay.h:16` · status full

RTTI `UIHeadUpDisplay` · TD `0x143a6ec90` · 2 RTTI vftables, 53 slots · 52 recovered slots · flags: assumed-names, rtti-vftables

> // uiheadupdisplay.h - PLACEHOLDER for UIHeadUpDisplay (RTTI .?AVUIHeadUpDisplay@@, 0x70 bytes), the base of ~35 HUD

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `int` | `m_68` | shown (vfunc_2 / vfunc_3) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHeadUpDisplay` | `0x141986bc0` | `virtual ~UIHeadUpDisplay(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141986c00` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x141986cc0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x141986d00` | `virtual void vfunc_3()` |
| 41 | own | `vfunc_41` | `0x141986c50` | `virtual void vfunc_41(`<br>`const Scaleform::GFx::`<br>`Value& root)` |

### Vftable `0x142faffc0` · subobject +0x0 · 52 slots

COL `0x1432c13c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141986d40` | `UIHeadUpDisplay::~UIHeadUpDisplay` | yes |
| 1 | `0x141986c00` | `UIHeadUpDisplay::GetTypeName` | yes |
| 2 | `0x141986cc0` | `UIHeadUpDisplay::vfunc_2` | yes |
| 3 | `0x141986d00` | `UIHeadUpDisplay::vfunc_3` | yes |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14131ec00` | `UIObject::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422dc710` | `UISwfEntity::vfunc_28` | - |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x1422dc7b0` | `UISwfEntity::vfunc_32` | - |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141986c50` | `UIHeadUpDisplay::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141986d80` | `UIHeadUpDisplay::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fb0168` · subobject +0x18 · 1 slots

COL `0x1432c13f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UIItemEventListener

**class** · size 0x8 (scan) · vftable `0x142fba630` · source `src/ms2/placeholder/uiitemeventlistener.h:9` · status partial

TD `0x143a70370` · 1 RTTI vftables, 35 slots · flags: no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemEventListener` | `0x1419cad40` | `virtual`<br>`~UIItemEventListener(`<br>`)` |
| 1 | own | `vfunc_il1` | `0x1419cad60` | `virtual int vfunc_il1(`<br>`)` |

### Vftable `0x142fba630` · subobject +0x0 · 35 slots

COL `0x1432c2f28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419cc570` | `UIItemEventListener::~UIItemEventListener` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140c255d0` | `UIItemEventListener::vfunc_3` | - |
| 4 | `0x140be54a0` | `UIItemEventListener::vfunc_4` | - |
| 5 | `0x140be54b0` | `UIItemEventListener::vfunc_5` | - |
| 6 | `0x140be54c0` | `UIItemEventListener::vfunc_il6` | - |
| 7 | `0x140be54e0` | `UIItemEventListener::vfunc_il7` | - |
| 8 | `0x140be54d0` | `UIItemEventListener::vfunc_il8` | - |
| 9 | `0x140be54f0` | `UIItemEventListener::vfunc_9` | - |
| 10 | `0x140be5520` | `UIItemEventListener::vfunc_10` | - |
| 11 | `0x140be5510` | `UIItemEventListener::vfunc_il11` | - |
| 12 | `0x140be5530` | `UICharacterCreateDialog::vfunc_12` | yes |
| 13 | `0x140be5500` | `UIItemEventListener::vfunc_il13` | - |
| 14 | `0x140be5570` | `UIItemEventListener::vfunc_14` | - |
| 15 | `0x140be55a0` | `UIItemEventListener::vfunc_15` | - |
| 16 | `0x140be5580` | `UIItemEventListener::vfunc_16` | - |
| 17 | `0x140be5590` | `UIItemEventListener::vfunc_17` | - |
| 18 | `0x140be5540` | `UIItemEventListener::vfunc_18` | - |
| 19 | `0x140be5560` | `UIItemEventListener::vfunc_19` | - |
| 20 | `0x140be5550` | `UIItemEventListener::vfunc_20` | - |
| 21 | `0x140be95e0` | `UIItemEventListener::vfunc_21` | - |
| 22 | `0x140be5420` | `UIItemEventListener::vfunc_22` | - |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x140be5410` | `UIItemEventListener::vfunc_24` | - |
| 25 | `0x140be5430` | `UIItemEventListener::vfunc_25` | - |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

## UIMeratMarketCommon::TDirtyPremiumSale

**class** · size 0x38 (pin) · bases `CPtred` (source) · namespace `UIMeratMarketCommon` · vftable `0x142ee8040` · source `src/ms2/placeholder/tdirtypremiumsale.h:14` · status full

RTTI `TDirtyPremiumSale` · TD `0x143a87428` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // tdirtypremiumsale.h - PLACEHOLDER for UIMeratMarketCommon::TDirtyPremiumSale (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<unsigned>` | `m_ids` |  |

### Vftable `0x142ee8040` · subobject +0x0 · 1 slots

COL `0x1432912f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413152f0` | `TDirtyPremiumSale::UIMeratMarketCommon::`<br>`~UIMeratMarketCommon` | - |

Vftable symbol(s): `??_7TDirtyPremiumSale@UIMeratMarketCommon@@6B@`

## UIMeratMarketCommon::WeaponType

**class** · size 0x20 (pin) · bases `CPtred` (source) · namespace `UIMeratMarketCommon` · vftable `0x142e64738` · source `src/ms2/placeholder/uimeratmarketweapontype.h:17` · status full

RTTI `WeaponType::UIMeratMarketCommon` · TD `0x143a7c4e8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // uimeratmarketweapontype.h - PLACEHOLDER for UIMeratMarketCommon::WeaponType (RTTI .?AVWeaponType@UIMeratMarketCommon@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` | first weapon category |
| +0x1c | `int` | `m_n1c` | second weapon category |

### Vftable `0x142e64738` · subobject +0x0 · 1 slots

COL `0x14327cae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ec3730` | `WeaponType::UIMeratMarketCommon::`<br>`~UIMeratMarketCommon` | - |

Vftable symbol(s): `??_7WeaponType@UIMeratMarketCommon@@6B@`

## UIPopupEntity

**class** · size 0xd8 (pin) · bases `UIObject` (source) · vftable `0x142fd3268` · source `src/ms2/placeholder/uipopupentity.h:129` · status partial

RTTI `UIPopupEntity` · TD `0x143a99370` · 2 RTTI vftables, 63 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // uipopupentity.h - PLACEHOLDER for UIPopupEntity (RTTI .?AVUIPopupEntity@@, 0xd8 bytes), the base of the popup

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `Unk_PopupOwner*` | `m_68` | owner (the object the popup hangs on) |
| +0x70 | `void*` | `m_70` | cached effect record of the owner (looked<br>up by m_78) |
| +0x78 | `CString` | `m_78` | "Eff_UI" |
| - | `int` | `m_80` |  |
| - | `int` | `m_84` | active flag (vfunc_56) |
| - | `int` | `m_88` |  |
| - | `int` | `m_8c` |  |
| - | `int` | `m_90` | timer period |
| +0x94 | `float` | `m_94` | range limit (vfunc_58) |
| +0x98 | `Timer` | `m_98` |  |
| +0xd0 | `int` | `m_d0` | UI type id (set in OnLoadInit) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPopupEntity` | `0x141a7cc10` | `virtual ~UIPopupEntity()` |
| 1 | own | `GetTypeName` | `0x141a7cca0` | `virtual CString`<br>`GetTypeName()` |
| 15 | own | `vfunc_15` | `0x141a7cdf0` | `virtual void vfunc_15()` |
| 20 | own | `OnLoadInit` | `0x141a7cd90` | `virtual void OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141a7cdd0` | `virtual void OnLoadComplete(`<br>`)` |
| 41 | own | `vfunc_41` | `0x141a7d3a0` | `virtual void vfunc_41(`<br>`const Scaleform::GFx::`<br>`Value& root)` |
| 48 | own | `vfunc_48` | `0x141a7d450` | `virtual int vfunc_48()` |
| 52 | own | `vfunc_52` | `0x141a7ccf0` | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | `0x141a7cf60` | `virtual void vfunc_53(`<br>`const NiPoint3& kPos)` |
| 54 | own | `vfunc_54` | `0x141a7cf80` | `virtual void vfunc_54(int`<br>`nMode)` |
| 55 | own | `vfunc_55` | `0x141a7cff0` | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | `0x141a7d080` | `virtual int vfunc_56()` |
| 57 | own | `vfunc_57` | `0x141a7d0c0` | `virtual int vfunc_57(int`<br>`nForce)` |
| 58 | own | `vfunc_58` | `0x141a7d1f0` | `virtual int vfunc_58()` |
| 59 | own | `vfunc_59` | `0x141a7d250` | `virtual float vfunc_59()` |
| 60 | own | `vfunc_60` | `0x141a7d260` | `virtual Unk_PopupPos`<br>`vfunc_60()` |
| 61 | own | `vfunc_61` | `0x141a7d360` | `virtual float vfunc_61()` |

### Vftable `0x142fd3268` · subobject +0x0 · 62 slots

COL `0x1432c60e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a7d410` | `UIPopupEntity::~UIPopupEntity` | yes |
| 1 | `0x141a7cca0` | `UIPopupEntity::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141a7cdf0` | `UIPopupEntity::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141a7cd90` | `UIPopupEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a7cdd0` | `UIPopupEntity::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422dc710` | `UISwfEntity::vfunc_28` | - |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x1422dc7b0` | `UISwfEntity::vfunc_32` | - |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141a7d3a0` | `UIPopupEntity::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141a7d450` | `UIPopupEntity::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141a7ccf0` | `UIPopupEntity::vfunc_52` | yes |
| 53 | `0x141a7cf60` | `UIPopupEntity::vfunc_53` | yes |
| 54 | `0x141a7cf80` | `UIPopupEntity::vfunc_54` | yes |
| 55 | `0x141a7cff0` | `UIPopupEntity::vfunc_55` | yes |
| 56 | `0x141a7d080` | `UIPopupEntity::vfunc_56` | yes |
| 57 | `0x141a7d0c0` | `UIPopupEntity::vfunc_57` | yes |
| 58 | `0x141a7d1f0` | `UIPopupEntity::vfunc_58` | yes |
| 59 | `0x141a7d250` | `UIPopupEntity::vfunc_59` | yes |
| 60 | `0x141a7d260` | `UIPopupEntity::vfunc_60` | yes |
| 61 | `0x141a7d360` | `UIPopupEntity::vfunc_61` | yes |

### Vftable `0x142fd3460` · subobject +0x18 · 1 slots

COL `0x1432c6108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UIRecallScrollNotifyDialog

**class** · size 0x218 (pin) · bases `UIBuiltInDialog` (source) · vftable `0x142ed4ae0` · source `src/ms2/placeholder/uirecallscrollnotifydialog.h:19` · status partial

RTTI `UIRecallScrollNotifyDialog` · TD `0x143a6fb10` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uirecallscrollnotifydialog.h - UIRecallScrollNotifyDialog (RTTI .?AVUIRecallScrollNotifyDialog@@, 0x218 bytes, UI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIBuiltInDialog` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `Unk_IntervalTimer` | `m_tick` | 1 s timer |
| +0x180 | `CMsTime` | `m_times[3]` | expiry of each popup (0 =<br>none) |
| +0x1b0 | `CStringW` | `m_names[3]` | sender name |
| +0x1c8 | `int` | `m_fields[3]` | field id |
| +0x1d8 | `MS2Ptr<ASMovieClip>` | `m_clips[3]` |  |
| +0x208 | `int` | `m_nOffset` | (SetOffset) |
| +0x20c | `bool` | `m_bActive` | (IsActive) |
| +0x210 | `int` | `m_nCount` | popups showing |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x14129bc10` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x14129c140` | `virtual int vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x14129bd50` | `virtual void OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x14129bdd0` | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x14129bd70` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x14129c170` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x14129c0b0` | `virtual void vfunc_43()` |
| 65 | own | `vfunc_65` | `0x14129bc60` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x14129bc90` | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | `0x14129c610` | `virtual void vfunc_72()` |

### Vftable `0x142ed4ae0` · subobject +0x0 · 84 slots

COL `0x14328f3d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14129ce30` | `UIRecallScrollNotifyDialog::`<br>`~UIRecallScrollNotifyDialog` | - |
| 1 | `0x14129bc10` | `UIRecallScrollNotifyDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x14129c140` | `UIRecallScrollNotifyDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14129bd50` | `UIRecallScrollNotifyDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14129bdd0` | `UIRecallScrollNotifyDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14129bd70` | `UIRecallScrollNotifyDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14129c170` | `UIRecallScrollNotifyDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x14129c0b0` | `UIRecallScrollNotifyDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14129ce70` | `UIRecallScrollNotifyDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141923ed0` | `UIDialog::vfunc_54` | yes |
| 55 | `0x1419247d0` | `UIDialog::vfunc_55` | yes |
| 56 | `0x141924810` | `UIDialog::vfunc_56` | yes |
| 57 | `0x141924830` | `UIDialog::vfunc_57` | yes |
| 58 | `0x141924850` | `UIDialog::vfunc_58` | yes |
| 59 | `0x141924870` | `UIDialog::vfunc_59` | yes |
| 60 | `0x141924890` | `UIDialog::vfunc_60` | yes |
| 61 | `0x1419248e0` | `UIDialog::vfunc_61` | yes |
| 62 | `0x141924900` | `UIDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x14129bc60` | `UIRecallScrollNotifyDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x14129bc90` | `UIRecallScrollNotifyDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x14129c610` | `UIRecallScrollNotifyDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142ed4d88` · subobject +0x18 · 1 slots

COL `0x14328f4f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2179`

## UIStatusEventDispatcher

**class** · size 0x28 (pin) · bases `TSingleton<UIStatusEventDispatcher>` (source) · vftable `0x142fe5b20` · source `src/ms2/placeholder/uistatuseventdispatcher.h:13` · status partial

RTTI `UIStatusEventDispatcher` · TD `0x143a9d3e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // uistatuseventdispatcher.h - UIStatusEventDispatcher (RTTI .?AVUIStatusEventDispatcher@@, 0x28 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIStatusEventDispatcher>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<UIStatusEventListener*>` | `m_listeners` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIStatusEventDispatcher` | `0x141b0ccb0` | `virtual`<br>`~UIStatusEventDispatcher(`<br>`)` |

### Vftable `0x142fe5b20` · subobject +0x0 · 1 slots

COL `0x1432c8f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b0e520` | `UIStatusEventDispatcher::`<br>`~UIStatusEventDispatcher` | yes |

## UIStatusEventListener

**class** · size 0x8 (pin) · vftable `0x142fe5a08` · source `src/ms2/placeholder/uistatuseventlistener.h:13` · status partial

RTTI `UIStatusEventListener` · TD `0x143a6bd40` · 1 RTTI vftables, 32 slots · flags: assumed-names, no-fields, rtti-vftables

> // uistatuseventlistener.h - PLACEHOLDER for UIStatusEventListener (RTTI .?AVUIStatusEventListener@@), the 8-byte

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIStatusEventListener` | `0x141b0cc20` | `virtual`<br>`~UIStatusEventListener(`<br>`)` |
| 1 | own | `vfunc_oa0_1` | `0x141b0cc40` | `virtual int`<br>`vfunc_oa0_1()` |
| 2 | own | `vfunc_oa0_2` | `0x140aa6d70` | `virtual void`<br>`vfunc_oa0_2()` |
| 5 | own | `vfunc_oa0_5` | `0x140aa6d80` | `virtual void`<br>`vfunc_oa0_5(int a1,`<br>`int a2)` |
| 6 | own | `vfunc_oa0_6` | `0x140aa6d90` | `virtual void`<br>`vfunc_oa0_6(void* a1,`<br>`void* a2)` |
| 7 | own | `vfunc_oa0_7` | `0x140aa6de0` | `virtual void`<br>`vfunc_oa0_7(int a1,`<br>`CStringW s)` |
| 8 | own | `vfunc_oa0_8` | `0x140aa6e60` | `virtual void`<br>`vfunc_oa0_8(CStringW`<br>`s)` |
| 10 | own | `vfunc_oa0_10` | `0x140aa6da0` | `virtual void`<br>`vfunc_oa0_10(CStringW`<br>`s)` |
| 11 | own | `vfunc_oa0_11` | `0x140aa6e50` | `virtual void`<br>`vfunc_oa0_11(void*`<br>`a1)` |
| 12 | own | `vfunc_oa0_12` | `0x140aa6ed0` | `virtual void`<br>`vfunc_oa0_12(int a1)` |
| 13 | own | `vfunc_oa0_13` | `0x140aa6ee0` | `virtual void`<br>`vfunc_oa0_13(void*`<br>`a1)` |
| 14 | own | `vfunc_oa0_14` | `0x140aa6e30` | `virtual void`<br>`vfunc_oa0_14(void*`<br>`a1, int a2)` |
| 15 | own | `vfunc_oa0_15` | `0x140aa6e40` | `virtual void`<br>`vfunc_oa0_15(void*`<br>`a1, int a2)` |
| 16 | own | `vfunc_oa0_16` | `0x140aa6dd0` | `virtual void`<br>`vfunc_oa0_16(void*`<br>`a1, int a2)` |
| 17 | own | `vfunc_oa0_17` | `0x140aa6e10` | `virtual void`<br>`vfunc_oa0_17(void*`<br>`a1, int a2)` |
| 18 | own | `vfunc_oa0_18` | `0x140aa6e20` | `virtual void`<br>`vfunc_oa0_18(void*`<br>`a1, int a2)` |
| 19 | own | `vfunc_oa0_19` | `0x140aa6dc0` | `virtual void`<br>`vfunc_oa0_19(void*`<br>`a1, int a2)` |
| 20 | own | `vfunc_oa0_20` | `0x140aa6e80` | `virtual void`<br>`vfunc_oa0_20(int a1)` |
| 21 | own | `vfunc_oa0_21` | `0x140aa6eb0` | `virtual void`<br>`vfunc_oa0_21()` |
| 22 | own | `vfunc_oa0_22` | `0x140aa6f20` | `virtual void`<br>`vfunc_oa0_22()` |
| 23 | own | `vfunc_oa0_23` | `0x140aa6f10` | `virtual void`<br>`vfunc_oa0_23()` |
| 24 | own | `vfunc_oa0_24` | `0x140aa6f30` | `virtual void`<br>`vfunc_oa0_24(int a1)` |
| 25 | own | `vfunc_oa0_25` | `0x140aa6f00` | `virtual void`<br>`vfunc_oa0_25(void*`<br>`a1)` |
| 26 | own | `vfunc_oa0_26` | `0x140aa6ef0` | `virtual void`<br>`vfunc_oa0_26(void*`<br>`a1)` |
| 27 | own | `vfunc_oa0_27` | `0x140aa6e90` | `virtual void`<br>`vfunc_oa0_27(int a1,`<br>`int a2)` |
| 28 | own | `vfunc_oa0_28` | `0x140aa6ea0` | `virtual void`<br>`vfunc_oa0_28()` |
| 29 | own | `vfunc_oa0_29` | `0x140aa6ec0` | `virtual void`<br>`vfunc_oa0_29()` |
| 30 | own | `vfunc_oa0_30` | `0x140aa6d50` | `virtual void`<br>`vfunc_oa0_30(int a1)` |
| 31 | own | `vfunc_oa0_31` | `0x140aa6d60` | `virtual void`<br>`vfunc_oa0_31(void*`<br>`a1)` |

### Vftable `0x142fe5a08` · subobject +0x0 · 32 slots

COL `0x1432c8f18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b0e560` | `UIStatusEventListener::`<br>`~UIStatusEventListener` | yes |
| 1 | `0x141b0cc40` | `UIStatusEventListener::vfunc_oa0_1` | yes |
| 2 | `0x140aa6d70` | `UIStatusEventListener::vfunc_oa0_2` | yes |
| 3 | `0x140ba4fc0` | `UIStatusEventListener::vfunc_oa0_3` | - |
| 4 | `0x140ba4fe0` | `UIStatusEventListener::vfunc_oa0_4` | - |
| 5 | `0x140aa6d80` | `UIStatusEventListener::vfunc_oa0_5` | yes |
| 6 | `0x140aa6d90` | `UIStatusEventListener::vfunc_oa0_6` | yes |
| 7 | `0x140aa6de0` | `UIStatusEventListener::vfunc_oa0_7` | yes |
| 8 | `0x140aa6e60` | `UIStatusEventListener::vfunc_oa0_8` | yes |
| 9 | `0x140ba4fd0` | `UIStatusEventListener::vfunc_oa0_9` | - |
| 10 | `0x140aa6da0` | `UIStatusEventListener::vfunc_oa0_10` | yes |
| 11 | `0x140aa6e50` | `UIStatusEventListener::vfunc_oa0_11` | yes |
| 12 | `0x140aa6ed0` | `UIStatusEventListener::vfunc_oa0_12` | yes |
| 13 | `0x140aa6ee0` | `UIStatusEventListener::vfunc_oa0_13` | yes |
| 14 | `0x140aa6e30` | `UIStatusEventListener::vfunc_oa0_14` | yes |
| 15 | `0x140aa6e40` | `UIStatusEventListener::vfunc_oa0_15` | yes |
| 16 | `0x140aa6dd0` | `UIStatusEventListener::vfunc_oa0_16` | yes |
| 17 | `0x140aa6e10` | `UIStatusEventListener::vfunc_oa0_17` | yes |
| 18 | `0x140aa6e20` | `UIStatusEventListener::vfunc_oa0_18` | yes |
| 19 | `0x140aa6dc0` | `UIStatusEventListener::vfunc_oa0_19` | yes |
| 20 | `0x140aa6e80` | `UIStatusEventListener::vfunc_oa0_20` | yes |
| 21 | `0x140aa6eb0` | `UIStatusEventListener::vfunc_oa0_21` | yes |
| 22 | `0x140aa6f20` | `UIStatusEventListener::vfunc_oa0_22` | yes |
| 23 | `0x140aa6f10` | `UIStatusEventListener::vfunc_oa0_23` | yes |
| 24 | `0x140aa6f30` | `UIStatusEventListener::vfunc_oa0_24` | yes |
| 25 | `0x140aa6f00` | `UIStatusEventListener::vfunc_oa0_25` | yes |
| 26 | `0x140aa6ef0` | `UIStatusEventListener::vfunc_oa0_26` | yes |
| 27 | `0x140aa6e90` | `UIStatusEventListener::vfunc_oa0_27` | yes |
| 28 | `0x140aa6ea0` | `UIStatusEventListener::vfunc_oa0_28` | yes |
| 29 | `0x140aa6ec0` | `UIStatusEventListener::vfunc_oa0_29` | yes |
| 30 | `0x140aa6d50` | `UIStatusEventListener::vfunc_oa0_30` | yes |
| 31 | `0x140aa6d60` | `UIStatusEventListener::vfunc_oa0_31` | yes |

## UISwfEntityManager

**class** · size 0x260 (pin) · bases `efd::MemObject`, `SingletonClass<UISwfEntityManager>` (source) · vftable `0x143112518` · source `src/ms2/placeholder/uiswfentitymanager.h:23` · status partial

RTTI `UISwfEntityManager` · TD `0x143aa0020` · 1 RTTI vftables, 22 slots · flags: assumed-names, rtti-vftables

> // uiswfentitymanager.h - PLACEHOLDER for UISwfEntityManager (RTTI .?AVUISwfEntityManager@@, vftable 0x143112518)

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | yes |
| 2 | `SingletonClass<`<br>`class`<br>`UISwfEntityManager>` | 9 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x09 | `bool` | `m_09` | (shares the empty<br>SingletonClass base's<br>byte) |
| +0x0a | `bool` | `m_0a` |  |
| +0x10 | `CAtlMap<CString,`<br>`POSITION,`<br>`CStringElementTraitsI<`<br>`CString> >` | `m_mapLoaded` | key (no case) -><br>m_listLoaded position |
| +0x58 | `CRBMap<MS2Ptr<`<br>`UISwfEntity>,`<br>`POSITION>` | `m_mapEntities` | entity -> m_listEntities<br>position |
| +0x88 | `CAtlList<MS2Ptr<`<br>`UISceneEntity> >` | `m_listScenes` |  |
| +0xb8 | `CAtlList<MS2Ptr<`<br>`UISwfEntity> >` | `m_listEntities` | every registered entity |
| +0xe8 | `CAtlList<MS2Ptr<`<br>`UISwfEntity> >` | `m_listLoaded` | entities with a loaded<br>movie |
| +0x118 | `CAtlList<MS2Ptr<`<br>`UISwfEntity> >` | `m_listLayers[5]` | the dialogs of each<br>layer (top first) |
| +0x208 | `CAtlMap<CString,`<br>`POSITION,`<br>`CStringElementTraitsI<`<br>`CString> >` | `m_mapUnloading` | key -> m_listLoaded<br>position, dropped next<br>tick |
| +0x258 | `CString` | `m_258` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISwfEntityManager` | `0x1422d0af0` | `virtual`<br>`~UISwfEntityManager()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | - | `virtual bool vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(`<br>`CString strKey,`<br>`Scaleform::GFx::`<br>`Value vRoot)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`CString strKey,`<br>`Scaleform::GFx::`<br>`Value vRoot)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(`<br>`CString strKey,`<br>`Scaleform::GFx::`<br>`Value vRoot, float`<br>`fTime)` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10(`<br>`CString strKey,`<br>`Scaleform::GFx::`<br>`Value vRoot, void* p)` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(`<br>`CString strKey,`<br>`Scaleform::GFx::`<br>`Value vRoot, float x,`<br>`float y)` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(`<br>`const CString& a1,`<br>`const CString& a2,`<br>`const CString& a3)` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(`<br>`const CString& a1,`<br>`float a2, const void*`<br>`a3)` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14(`<br>`void* p, float x, float`<br>`y)` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(`<br>`void* p, float x, float`<br>`y)` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16(`<br>`void* p, float x, float`<br>`y)` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17(`<br>`void* p, float x, float`<br>`y)` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18(`<br>`void* p, float x, float`<br>`y)` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(`<br>`void* p, float x, float`<br>`y)` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20(`<br>`void* p, float x, float`<br>`y)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(`<br>`void* p, float x, float`<br>`y, float f)` |

### Vftable `0x143112518` · subobject +0x0 · 22 slots

COL `0x1432cf808` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422d57c0` | `UISwfEntityManager::~UISwfEntityManager` | yes |
| 1 | `0x1422d2330` | `UISwfEntityManager::vfunc_1` | yes |
| 2 | `0x1422d23b0` | `UISwfEntityManager::vfunc_2` | yes |
| 3 | `0x1422d2520` | `UISwfEntityManager::vfunc_3` | yes |
| 4 | `0x1422d2690` | `UISwfEntityManager::vfunc_4` | yes |
| 5 | `0x1422d2720` | `UISwfEntityManager::vfunc_5` | yes |
| 6 | `0x1422d27d0` | `UISwfEntityManager::vfunc_6` | yes |
| 7 | `0x1422d2870` | `UISwfEntityManager::vfunc_7` | yes |
| 8 | `0x1422d29a0` | `UISwfEntityManager::vfunc_8` | yes |
| 9 | `0x1422d2a30` | `UISwfEntityManager::vfunc_9` | yes |
| 10 | `0x1422d2c20` | `UISwfEntityManager::vfunc_10` | yes |
| 11 | `0x1422d2cc0` | `UISwfEntityManager::vfunc_11` | yes |
| 12 | `0x1422d2d70` | `UISwfEntityManager::vfunc_12` | yes |
| 13 | `0x1422d2f40` | `UISwfEntityManager::vfunc_13` | yes |
| 14 | `0x1422d3110` | `UISwfEntityManager::vfunc_14` | yes |
| 15 | `0x1422d3300` | `UISwfEntityManager::vfunc_15` | yes |
| 16 | `0x1422d34f0` | `UISwfEntityManager::vfunc_16` | yes |
| 17 | `0x1422d36e0` | `UISwfEntityManager::vfunc_17` | yes |
| 18 | `0x1422d38d0` | `UISwfEntityManager::vfunc_18` | yes |
| 19 | `0x1422d3ac0` | `UISwfEntityManager::vfunc_19` | yes |
| 20 | `0x1422d3cb0` | `UISwfEntityManager::vfunc_20` | yes |
| 21 | `0x1422d3ea0` | `UISwfEntityManager::vfunc_21` | yes |

## UITalkManager

**class** · size 0xe8 (pin) · bases `TSingleton<UITalkManager>` (source) · vftable `0x142fe8a10` · source `src/ms2/placeholder/uitalkmanager.h:48` · status partial

RTTI `UITalkManager` · TD `0x143a9d720` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // The reward block of the open talk (RTTI UITalkManager::CTalkRewardData, 0x58 bytes, base CPtred).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UITalkManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nTalking` |  |
| +0x0c | `int` | `m_nNpcId` |  |
| +0x10 | `MS2Ptr<CTalkScript>` | `m_spScript` |  |
| +0x20 | `Unk_TalkIdState` | `m_ids` |  |
| +0x48 | `int` | `m_48` |  |
| +0x4c | `unsigned` | `m_nLastTick` |  |
| +0x50 | `unsigned char` | `m_nFlags` |  |
| +0x54 | `int` | `m_nParam` |  |
| +0x58 | `int` | `m_nPage` |  |
| +0x5c | `int` | `m_nSound` |  |
| +0x60 | `CTalkRewardData` | `m_reward` |  |
| +0xb8 | `Unk_TalkIdList` | `m_openedDialogs` |  |
| +0xd8 | `int` | `m_nSpecialNpc` |  |
| +0xdc | `int` | `m_nPending` |  |
| +0xe0 | `int` | `m_nSubMode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UITalkManager` | `0x141b1dd30` | `virtual ~UITalkManager()` |
| 1 | own | `vfunc_1` | `0x141b223d0` | `virtual const void* vfunc_1(`<br>`)` |

### Vftable `0x142fe8a10` · subobject +0x0 · 2 slots

COL `0x1432c96d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b22390` | `UITalkManager::~UITalkManager` | yes |
| 1 | `0x141b223d0` | `UITalkManager::vfunc_1` | yes |

*Nested types:* `CTalkRewardData`

## UIUGCEventDispatcher

**class** · size 0x28 (pin) · bases `TSingleton<UIUGCEventDispatcher>` (source) · vftable `0x142fece28` · source `src/ms2/placeholder/uiugceventdispatcher.h:13` · status partial

RTTI `UIUGCEventDispatcher` · TD `0x143a9db40` · 1 RTTI vftables, 8 slots · flags: assumed-names, rtti-vftables

> // uiugceventdispatcher.h - PLACEHOLDER for UIUGCEventDispatcher (RTTI .?AVUIUGCEventDispatcher@@, 0x28 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIUGCEventDispatcher>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<`<br>`UIUGCEventListener*>` | `m_8` | the registered listeners |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCEventDispatcher` | `0x141b38b90` | `virtual`<br>`~UIUGCEventDispatcher(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141b38d00` | `virtual void vfunc_1(`<br>`void* p, CString str)` |
| 2 | own | `vfunc_2` | `0x141b38dd0` | `virtual void vfunc_2(`<br>`void* p, CString str)` |
| 3 | own | `vfunc_3` | `0x141b38ea0` | `virtual void vfunc_3(`<br>`void* p, void* q)` |
| 4 | own | `vfunc_4` | `0x141b38f30` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x141b38fc0` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x141b39040` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x141b390c0` | `virtual void vfunc_7(`<br>`int n)` |

### Vftable `0x142fece28` · subobject +0x0 · 8 slots

COL `0x1432ca280` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b39250` | `UIUGCEventDispatcher::~UIUGCEventDispatcher` | yes |
| 1 | `0x141b38d00` | `UIUGCEventDispatcher::vfunc_1` | yes |
| 2 | `0x141b38dd0` | `UIUGCEventDispatcher::vfunc_2` | yes |
| 3 | `0x141b38ea0` | `UIUGCEventDispatcher::vfunc_3` | yes |
| 4 | `0x141b38f30` | `UIUGCEventDispatcher::vfunc_4` | yes |
| 5 | `0x141b38fc0` | `UIUGCEventDispatcher::vfunc_5` | yes |
| 6 | `0x141b39040` | `UIUGCEventDispatcher::vfunc_6` | yes |
| 7 | `0x141b390c0` | `UIUGCEventDispatcher::vfunc_7` | yes |

## UIUGCEventListener

**class** · size 0x8 (pin) · vftable `0x142fecdd0` · source `src/ms2/placeholder/uiugceventlistener.h:13` · status partial

RTTI `UIUGCEventListener` · TD `0x143a6fa50` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

> // RTTI .?AVUIUGCEventListener@@, vftable 0x142fecdd0, ctor 0x141b38b00, dtor 0x141b38b20 (virtual, scalar deleting 0x141b39290),

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCEventListener` | `0x141b38b20` | `virtual`<br>`~UIUGCEventListener()` |

### Vftable `0x142fecdd0` · subobject +0x0 · 8 slots

COL `0x1432ca258` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b39290` | `UIUGCEventListener::~UIUGCEventListener` | yes |
| 1 | `0x140bc0ab0` | `UIUGCEventListener::vfunc_ugc_1` | - |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

## UIVideoContents

**class** · size 0x78 (pin) · bases `UIObject` (source) · vftable `0x142ef50c8` · source `src/ms2/placeholder/uivideocontents.h:50` · status full

RTTI `UIVideoContents` · TD `0x143a882b8` · 2 RTTI vftables, 56 slots · 55 recovered slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // uivideocontents.h - PLACEHOLDER for UIVideoContents (RTTI .?AVUIVideoContents@@, 0x78 bytes). NOT an original

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `float` | `m_68` | volume (2nd argument of vfunc_52) |
| - | `int` | `m_pad_6c` |  |
| +0x70 | `CString` | `m_strPath` | video path (1st argument of vfunc_52) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIVideoContents` | `0x14135b3e0` | `virtual ~UIVideoContents(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14135aaf0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x14135af90` | `virtual int vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x14135af20` | `virtual void`<br>`OnLoadComplete()` |
| 41 | own | `vfunc_41` | `0x14135b0a0` | `virtual void vfunc_41(`<br>`const Scaleform::GFx::`<br>`Value& root)` |
| 48 | own | `vfunc_48` | `0x14135b420` | `virtual int vfunc_48()` |
| 52 | own | `vfunc_52` | `0x14135ab40` | `virtual int vfunc_52(`<br>`const CString& strPath,`<br>`float fVolume)` |
| 53 | own | `vfunc_53` | `0x14135ad10` | `virtual int vfunc_53()` |
| 54 | own | `vfunc_54` | `0x14135adc0` | `virtual int vfunc_54(`<br>`float fTimeout)` |

### Vftable `0x142ef50c8` · subobject +0x0 · 55 slots

COL `0x143293908` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135b3e0` | `UIVideoContents::~UIVideoContents` | yes |
| 1 | `0x14135aaf0` | `UIVideoContents::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x14135af90` | `UIVideoContents::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14135af20` | `UIVideoContents::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422dc710` | `UISwfEntity::vfunc_28` | - |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x1422dc7b0` | `UISwfEntity::vfunc_32` | - |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x14135b0a0` | `UIVideoContents::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14135b420` | `UIVideoContents::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x14135ab40` | `UIVideoContents::vfunc_52` | yes |
| 53 | `0x14135ad10` | `UIVideoContents::vfunc_53` | yes |
| 54 | `0x14135adc0` | `UIVideoContents::vfunc_54` | yes |

### Vftable `0x142ef5288` · subobject +0x18 · 1 slots

COL `0x1432939a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UIWorldMap::AddtionalInfo

**class** · size 0x40 (pin) · bases `CPtred` (source) · namespace `UIWorldMap` · vftable `0x142ffa048` · source `src/ms2/placeholder/uiworldmap.h:117` · status full

RTTI `AddtionalInfo::UIWorldMap` · TD `0x143a9ead8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVAddtionalInfo@UIWorldMap@@ (sic), 0x40 bytes, vftable 0x142ffa048, ctor 0x141badb80, ??_G 0x141bb0180.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` |  |
| +0x1c | `IntPair` | `m_1c` |  |
| +0x28 | `std::vector<TooltipEntry>` | `m_28` | the quest lines (FUN_141b58670) |

### Vftable `0x142ffa048` · subobject +0x0 · 1 slots

COL `0x1432cc3d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bb0180` | `AddtionalInfo::UIWorldMap::~UIWorldMap` | - |

Vftable symbol(s): `??_7AddtionalInfo@UIWorldMap@@6B@`

*Nested types:* `IntPair`

## UIWorldMap::DisplaySetting

**class** · size 0x30 (pin) · bases `CPtred` (source) · namespace `UIWorldMap` · vftable `0x142ffa088` · source `src/ms2/placeholder/uiworldmap.h:70` · status full

RTTI `DisplaySetting::UIWorldMap` · TD `0x143a9eba0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The display filter of the world map (embedded in UIWorldMapDialog at +0x1d8). RTTI .?AVDisplaySetting@UIWorldMap@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18[5]` | indexed (/Od imul) flags: [0..2] from the game option<br>bytes |

### Vftable `0x142ffa088` · subobject +0x0 · 1 slots

COL `0x1432cc5d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bb0200` | `DisplaySetting::UIWorldMap::~UIWorldMap` | - |

Vftable symbol(s): `??_7DisplaySetting@UIWorldMap@@6B@`

## UIWorldMap::DungeonInfo

**class** · size 0x20 (pin) · bases `CPtred` (source) · namespace `UIWorldMap` · vftable `0x142ffa058` · source `src/ms2/placeholder/uiworldmap.h:83` · status full

RTTI `DungeonInfo::UIWorldMap` · TD `0x143a9eb08` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVDungeonInfo@UIWorldMap@@, 0x20 bytes, vftable 0x142ffa058, ctor 0x141badca0. Embedded in IconInfo at +0x48.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` |  |
| +0x1c | `bool` | `m_1c` |  |
| +0x1d | `bool` | `m_1d` |  |

### Vftable `0x142ffa058` · subobject +0x0 · 1 slots

COL `0x1432cc458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bb0240` | `DungeonInfo::UIWorldMap::~UIWorldMap` | - |

Vftable symbol(s): `??_7DungeonInfo@UIWorldMap@@6B@`

## UIWorldMap::FieldSearchInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · namespace `UIWorldMap` · vftable `0x142ffa078` · source `src/ms2/placeholder/uiworldmap.h:134` · status full

RTTI `FieldSearchInfo::UIWorldMap` · TD `0x143a9eb68` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVFieldSearchInfo@UIWorldMap@@, 0x30 bytes, vftable 0x142ffa078, ctor 0x141badcf0, ??_G 0x141bb0280.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | the field id |
| +0x20 | `CStringW` | `m_20` | the display name (string table 3) |
| +0x28 | `int` | `m_28` | the mapped id |
| +0x2c | `int` | `m_2c` |  |

### Vftable `0x142ffa078` · subobject +0x0 · 1 slots

COL `0x1432cc558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bb0280` | `FieldSearchInfo::UIWorldMap::~UIWorldMap` | - |

Vftable symbol(s): `??_7FieldSearchInfo@UIWorldMap@@6B@`

## UIWorldMap::IconInfo

**class** · size 0xc8 (pin) · bases `CPtred` (source) · namespace `UIWorldMap` · vftable `0x142ffa068` · source `src/ms2/placeholder/uiworldmap.h:95` · status full

RTTI `IconInfo::UIWorldMap` · TD `0x143a9eb38` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The icons of a field (boss, portals, party, buddies, quests). RTTI .?AVIconInfo@UIWorldMap@@, 0xc8 bytes, vftable

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | the field id |
| +0x20 | `Rect` | `m_20` | the boss: +0x20 npc id, +0x28<br>channels, +0x40 kind (1 field<br>boss, 2) |
| +0x48 | `DungeonInfo` | `m_48` |  |
| +0x68 | `std::vector<std::pair<`<br>`CStringW, CStringW> >` | `m_68` | portals (line, times line) |
| +0x80 | `std::vector<TooltipEntry>` | `m_80` | the npc lines (FUN_141b58830) |
| +0x98 | `std::vector<std::pair<`<br>`CStringW, CStringW> >` | `m_98` | party members (name line,<br>channel line) |
| +0xb0 | `std::vector<std::pair<`<br>`CStringW, CStringW> >` | `m_b0` | buddies (name line, channel<br>line) |

### Vftable `0x142ffa068` · subobject +0x0 · 1 slots

COL `0x1432cc4d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bb02c0` | `IconInfo::UIWorldMap::~UIWorldMap` | - |

Vftable symbol(s): `??_7IconInfo@UIWorldMap@@6B@`

*Nested types:* `Rect`

## UIWorldMap::MapTile

**class** · size 0x80 (pin) · bases `CPtred` (source) · namespace `UIWorldMap` · vftable `0x142ffa038` · source `src/ms2/placeholder/uiworldmap.h:37` · status full

RTTI `MapTile::UIWorldMap` · TD `0x143a9eaa8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // A field (map) tile of the world map. RTTI .?AVMapTile@UIWorldMap@@, 0x80 bytes, vftable 0x142ffa038, ctor 0x141badd30

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | tile type |
| +0x1c | `int` | `m_1c` |  |
| +0x20 | `bool` | `m_20` |  |
| +0x21 | `bool` | `m_21` |  |
| +0x24 | `int` | `m_24` |  |
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `int` | `m_30` |  |
| +0x34 | `unsigned` | `m_34` | the tile key (unsigned map key in WorldMapManager) |
| +0x38 | `int` | `m_38` |  |
| +0x40 | `CString` | `m_40` |  |
| +0x48 | `CString` | `m_48` |  |
| +0x50 | `unsigned` | `m_50` | distance to the current tile (unsigned compares) |
| +0x54 | `int` | `m_54` |  |
| +0x58 | `int` | `m_58` |  |
| +0x5c | `int` | `m_5c` |  |
| +0x60 | `CString` | `m_60` |  |
| +0x68 | `int` | `m_68` |  |
| +0x6c | `int` | `m_6c` |  |
| +0x70 | `int` | `m_70` | dungeon room id (UIWorldMapDialog<br>"OnMouseClickTile") |
| +0x74 | `int` | `m_74` |  |
| +0x78 | `CString` | `m_78` |  |

### Vftable `0x142ffa038` · subobject +0x0 · 1 slots

COL `0x1432cc358` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bb0300` | `MapTile::UIWorldMap::~UIWorldMap` | - |

Vftable symbol(s): `??_7MapTile@UIWorldMap@@6B@`

## UIWorldMap::TooltipEntry

**struct** · size 0x18 (pin) · namespace `UIWorldMap` · vftable unknown · source `src/ms2/placeholder/uiworldmap.h:24` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_0` | the id (quest / npc), the duplicate key |
| +0x04 | `int` | `m_4` | kind (format strings 0x720..0x723; 1..5 quest<br>states) |
| +0x08 | `CStringW` | `m_8` | the line |
| +0x10 | `short` | `m_10` |  |

## UIWorldShareInfoEventDispatcher

**class** · size 0x28 (pin) · bases `TSingleton<UIWorldShareInfoEventDispatcher>` (source) · vftable `0x142ef6ae0` · source `src/ms2/placeholder/uiworldshareinfoeventdispatcher.h:23` · status partial

RTTI `UIWorldShareInfoEventDispatcher` · TD `0x143a88370` · 1 RTTI vftables, 2 slots · flags: assumed-names, rtti-vftables

> // uiworldshareinfoeventdispatcher.h - PLACEHOLDER for UIWorldShareInfoEventDispatcher (RTTI .?AVUIWorldShareInfoEventDispatcher@@, 0x28 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIWorldShareInfoEventDispatcher>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<`<br>`UIWorldShareInfoEventListener*>` | `m_listeners` | the registered listeners |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWorldShareInfoEventDispatcher` | - | `virtual`<br>`~UIWorldShareInfoEventDispatcher(`<br>`)` |
| 1 | own | `vfunc_1` | `0x14135fe40` | `virtual void vfunc_1(`<br>`__int64 n, int a, int`<br>`b)` |

### Vftable `0x142ef6ae0` · subobject +0x0 · 2 slots

COL `0x143293d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135fff0` | `UIWorldShareInfoEventDispatcher::`<br>`~UIWorldShareInfoEventDispatcher` | yes |
| 1 | `0x14135fe40` | `UIWorldShareInfoEventDispatcher::vfunc_1` | yes |

## UIWorldShareInfoEventListener

**class** · size 0x8 (pin) · vftable `0x142ef6ab8` · source `src/ms2/placeholder/uiworldshareinfoeventdispatcher.h:14` · status partial

RTTI `UIWorldShareInfoEventListener` · TD `0x143a7bb28` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

> // The 8-byte interface the world-share widgets implement (RTTI .?AVUIWorldShareInfoEventListener@@).

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWorldShareInfoEventListener` | `0x14135fc60` | `virtual`<br>`~UIWorldShareInfoEventListener(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1413603c0` | `virtual void vfunc_1(`<br>`__int64 n, int a, int`<br>`b)` |

### Vftable `0x142ef6ab8` · subobject +0x0 · 2 slots

COL `0x143293cd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141360030` | `UIWorldShareInfoEventListener::`<br>`~UIWorldShareInfoEventListener` | yes |
| 1 | `0x1413603c0` | `UIWorldShareInfoEventListener::vfunc_1` | yes |

## UniqueSwfIDCreator

**class** · size 0x118 (pin) · bases `efd::MemObject`, `SingletonClass<UniqueSwfIDCreator>` (source) · vftable `0x14311a568` · source `src/ms2/placeholder/uniqueswfidcreator.h:20` · status full

RTTI `UniqueSwfIDCreator` · TD `0x143aa0828` · 1 RTTI vftables, 3 slots · 3 recovered slots · flags: assumed-names, rtti-vftables

> // uniqueswfidcreator.h - PLACEHOLDER for UniqueSwfIDCreator (RTTI .?AVUniqueSwfIDCreator@@, vftable 0x14311a568, 0x118

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | yes |
| 2 | `SingletonClass<`<br>`class`<br>`UniqueSwfIDCreator>` | 9 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `ATL::CAtlList<CString>` | `m_list10` | ids FUN_1422f6c90 removes |
| +0x40 | `ATL::CAtlMap<CString,`<br>`unsigned int, ATL::`<br>`CStringElementTraits<`<br>`CString> >` | `m_mapCount` | name -> last counter |
| +0x88 | `ATL::CAtlList<CString>` | `m_listIds` | ids from FUN_1422f6d50 |
| +0xb8 | `ATL::CRBMap<CString,`<br>`unsigned int>` | `m_mapExtCount` | "<name>.<ext>" -> last<br>counter |
| +0xe8 | `ATL::CRBMap<CString,`<br>`long>` | `m_mapFixed` | fixed names (value 1) |

### Vftable `0x14311a568` · subobject +0x0 · 3 slots

COL `0x1432d1780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f7060` | `UniqueSwfIDCreator::GetClassDesc` | - |
| 1 | `0x1422f70f0` | `UniqueSwfIDCreator::TypeCast` | - |
| 2 | `0x1422f7140` | `UniqueSwfIDCreator::TypeCast` | - |

Vftable symbol(s): `??_7UniqueSwfIDCreator@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_14013acc0_gfxuilibraryinitializers.cpp:58`

## Unk_140165cf0

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/xmlattr.h:27` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00[7]` |  |
| +0x38 | `Unk_TiXmlString` | `m_value` |  |

*Other unit-local views:* `src/ms2/client/ms2/addresstable.cpp:54`, `src/ms2/client/ms2/cameramoveeffectparam.cpp:27`, `src/ms2/client/ms2/effectdummy.cpp:19`, `src/ms2/client/ms2/fogeffectparam.cpp:35`, `src/ms2/client/ms2/triggercli.h:21`, `src/ms2/commonfiles/adventureleveltablehelper.cpp:150`, `src/ms2/commonfiles/banktable.cpp:35`, `src/ms2/commonfiles/chapterbooktable.cpp:61`, `src/ms2/commonfiles/fielddata.cpp:300`, `src/ms2/commonfiles/loginbgbgmdata.cpp:37`, `src/ms2/commonfiles/masteryinteriortable.cpp:38`, `src/ms2/commonfiles/skillcompactcontroltable.cpp:56`

## Unk_140659080

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/placeholder/cthread_startup.h:5` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CThread*` | `owner` |  |
| - | `void*` | `user` |  |
| - | `DWORD` | `flags` |  |
| +0x18 | `HANDLE` | `ready` |  |
| - | `HANDLE` | `resume` |  |
| +0x28 | `DWORD` | `error` |  |

*Other unit-local views:* `src/ms2/commonfiles/logstring.cpp:28`

## Unk_AppFramework

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/ecrcameraservice.h:46` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `efd::SmartPointer<`<br>`Unk_ServiceManager>` | `m_spServiceManager` |  |

## Unk_ASVideoPlayer

**class** · size 0x80 (pin) · bases `ASVideo` (source) · vftable `0x143116770` · source `src/ms2/placeholder/uivideocontents.h:18` · status partial

RTTI `ASVideoPlayer` · flags: placeholder-name, no-fields

> // The AS video player clip ("m_videoPlayer"): ASVideoPlayer (RTTI .?AVASVideoPlayer@@, base ASVideo, vftable 0x143116770:

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_ASVideoPlayer` | `0x1422e9330` | `virtual`<br>`~Unk_ASVideoPlayer()` |

Vftable symbol(s): `??_7Unk_ASVideoPlayer@@6B@`

## Unk_BgDispBase

**class** · size unknown · bases `Unk_BgHandleRef` (source) · vftable unknown · source `src/ms2/placeholder/gfxrenderhandle.h:142` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/gfxmoviebackground.cpp:287`

## Unk_BgDispHandle

**class** · size unknown · bases `Unk_BgDispBase` (source) · vftable unknown · source `src/ms2/placeholder/gfxrenderhandle.h:147` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/gfxmoviebackground.cpp:293`

## Unk_BgHal

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/gfxrenderhandle.h:12` · status partial

flags: placeholder-name, size-unknown, no-fields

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
| 67 | own | `vfunc_67` | - | `virtual Unk_BgTarget* vfunc_67(`<br>`IDirect3DSurface9* pSurface, int`<br>`nFlags)` |

*Other unit-local views:* `src/ms2/client/ms2/gfxmoviebackground.cpp:71`

## Unk_BgHandleRef

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/gfxrenderhandle.h:136` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_GFxHandleObj*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/gfxmoviebackground.cpp:281`

## Unk_Bitset

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/bitset.h:15` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_Bitset8

**struct** · size 0x1 (pin) · vftable unknown · source `src/ms2/placeholder/partybits.h:26` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_bits[1]` |  |

## Unk_BlockEntry

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/unk_blocklist.h:15` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strKey` | the control name |
| +0x08 | `CStringW` | `m_strName` | the text |
| +0x10 | `CStringW` | `m_strExtra` |  |
| +0x18 | `unsigned` | `m_nFlags` |  |
| +0x1c | `bool` | `m_bEnabled` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1401ba840_blocklistrecordlist.cpp:17`

## Unk_BlockList

**class** · size 0x28 (pin) · vftable unknown · source `src/ms2/placeholder/unk_blocklist.h:29` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `std::vector<Unk_BlockEntry>` | `m_entries` |  |
| +0x18 | `unsigned` | `m_nId` |  |
| +0x1c | `unsigned` | `m_nMode` |  |
| +0x20 | `bool` | `m_bEnabled` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1401ba840_blocklistrecordlist.cpp:32`

## Unk_CaAbilityList

**class** · size 0x30 (comment) · vftable unknown · source `src/ms2/placeholder/abilitytable.h:25` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x30]` |  |

## Unk_CaAbilityRow

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/placeholder/abilitytable.h:13` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x1c | `int` | `m_nCategory` |  |
| +0x20 | `unsigned short` | `m_nRequireLevel` |  |
| - | `unsigned short` | `m_pad_22` |  |
| +0x24 | `int` | `m_nSkillId` |  |
| +0x28 | `unsigned short` | `m_nSkillLevel` |  |

## Unk_CaCategoryRow

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/placeholder/abilitytable.h:36` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `CStringW` | `m_strName` | sent with "buildCategory" |
| +0x28 | `CStringW` | `m_strTooltip` | shown in the tooltip of the<br>category icon |
| +0x30 | `Unk_CaAbilityList` | `m_abilities` |  |

## Unk_CachedEntity

**class** · size 0xf0 (comment) · bases `egf::Entity` (source) · vftable unknown · source `src/ms2/placeholder/propertycache.h:35` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc8 | `bool` | `m_bCaching` |  |
| +0xd0 | `efd::map<unsigned,`<br>`Unk_PropertyCacheEntry>` | `m_mapCache` |  |
| +0xe0 | `efd::map<unsigned, efd::map<efd::`<br>`utf8string, Unk_PropertyCacheEntry> >` | `m_mapKeyedCache` |  |

*Other unit-local views:* `src/ms2/client/ms2/alphaanimation.cpp:165`, `src/ms2/client/ms2/bosstargetcamera.cpp:102`, `src/ms2/client/ms2/cubecraft_3.cpp:115`, `src/ms2/client/ms2/cubemotionmanager.cpp:59`, `src/ms2/client/ms2/entityworldmanager.cpp:161`, `src/ms2/client/ms2/functioncubeobject.cpp:1440`, `src/ms2/client/ms2/lighteffectparam.cpp:113`, `src/ms2/client/ms2/worldservice_1.cpp:10720`

## Unk_CashShopRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/cashshopref.h:9` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk0` |  |
| - | `UICashShopDialog*` | `m_pDialog` |  |

## Unk_CaTable

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/abilitytable.h:47` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_CharEquip

**struct** · size 0xc (pin) · bases `efd::Color` (source) · vftable unknown · source `src/ms2/placeholder/tcreatecharinfo.h:18` · status full

flags: placeholder-name

## Unk_CommandChat

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/commandchat.h:13` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `state` |  |
| +0x04 | `int` | `kind` | (4 = whisper) |
| +0x08 | `CStringW` | `message` |  |
| +0x10 | `CStringW` | `target` | the whisper recipient |
| +0x18 | `__int64` | `value` |  |

## Unk_CommonPacketLogEntry

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/packetlogqueue.h:5` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `time` |  |

## Unk_CommonPosition

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/placeholder/billboardinfo.h:6` · status full

flags: placeholder-name

## Unk_ConstColor

**struct** · size 0x4 (comment) · vftable unknown · source `src/ms2/placeholder/clientconstants.h:19` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `argb` |  |

## Unk_CriticalSectionLock

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/clockcriticalsection.h:17` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_CtsContentList

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/ctalkscript.h:19` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `void*` | `m_10` |  |
| - | `void*` | `m_18` |  |

## Unk_CtsIdList

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/ctalkscript.h:30` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `void*` | `m_10` |  |
| - | `void*` | `m_18` |  |

## Unk_CubePaletteFilter

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/ugccubepalette.h:8` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `category` |  |
| - | `CStringW` | `text` |  |

## Unk_CubePoint

**struct** · size unknown · bases `Unk_Int3` (source) · vftable unknown · source `src/ms2/placeholder/cube.h:15` · status partial

flags: placeholder-name, size-unknown

## Unk_CubeTextRecord

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/cube.h:20` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `field0` |  |
| - | `CStringW` | `text8` |  |
| - | `CStringW` | `text18` |  |

## Unk_DayTimeRange

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/daytimerange.h:8` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_DayTime` | `m_start` |  |
| - | `Unk_DayTime` | `m_end` |  |

## Unk_DcLevelRange

**class** · size 0x4 (pin) · vftable unknown · source `src/ms2/placeholder/dclevelrange.h:6` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned short` | `m_nLow` |  |
| +0x02 | `unsigned short` | `m_nHigh` |  |

## Unk_DetectHit

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cbasecollision.h:25` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nMode` |  |
| - | `NiPoint3` | `m_kMetric` |  |

## Unk_DetectRange

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cdetectcontext.h:16` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xd4]` |  |
| +0xd4 | `int` | `m_nBuffFilter` | buff id the target must carry (0: any) |
| - | `char` | `m_pad_d8[0xe0 - 0xd8]` |  |
| +0xe0 | `int` | `m_bBuffFromOwner` | the buff must come from the searching<br>actor |
| +0xe4 | `int` | `m_nFilterMode` | 0: off, 2: keep only the filtered<br>targets, 3: same unless none passes |
| +0xe8 | `int` | `m_bSameParty` | filter: same party id |
| +0xec | `int` | `m_bSameGuild` | filter: same guild name |
| +0xf0 | `int` | `m_nStatKind` | stat sort: the stat index |
| +0xf4 | `int` | `m_nStatSort` | stat sort: 0 off, 1/2 value desc/asc,<br>3/4 ratio desc/asc |
| +0xf8 | `int` | `m_nQueryFlags` | passed to the world query (target<br>filter flags) |

## Unk_EfdMatrix3

**struct** · size 0x24 (pin) · vftable unknown · source `src/ms2/placeholder/nipoint3.h:56` · status full

flags: placeholder-name

## Unk_FieldSpawnPair

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/fieldspawn.h:40` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `mapCode` |  |
| - | `int` | `spawnPointId` |  |

## Unk_FishRecord

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/placeholder/fishingmanager.h:42` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_bOff` | recording is off |
| +0x04 | `int` | `m_nTry` |  |
| +0x08 | `int` | `m_nSuccess` |  |
| +0x10 | `ATL::CAtlMap<unsigned, int>` | `m_counts` | catches per fish id |

## Unk_GameEventIntValue

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cgameeventvaluemanager.h:91` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_value` |  |

## Unk_GameEventLockedValue

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cgameeventvaluemanager.h:85` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| - | `char` | `m_pad_30[N - 0x30]` |  |

## Unk_GcCondList

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/cguidecondition.h:475` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CAtlArray<Unk_GcCondRef>` | `m_arr` | dtor 0x1413875d0 releases the<br>conditions |

## Unk_GcCondRef

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/cguidecondition.h:459` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pRc` |  |
| - | `CGuideCondition*` | `m_p` |  |

## Unk_GcOptBool

**struct** · size 0x2 (pin) · vftable unknown · source `src/ms2/placeholder/cguidecondition.h:501` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bSet` |  |
| - | `bool` | `m_bValue` |  |

## Unk_GcOptInt

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/cguidecondition.h:485` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bSet` |  |
| - | `int` | `m_nValue` |  |

## Unk_GcOptVec3

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/cguidecondition.h:492` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bSet` |  |
| - | `float` | `m_x` |  |
| - | `float` | `m_y` |  |
| - | `float` | `m_z` |  |

## Unk_GemEquipReq

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/pcgemequip.h:65` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nItemUid` |  |
| - | `unsigned char` | `m_nSlot` |  |

## Unk_GemUnequipReq

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/pcgemequip.h:71` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_nSlot` |  |

## Unk_GeRange

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/cguidecondition.h:23` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nMin` |  |
| - | `int` | `m_nMax` |  |

## Unk_GFxHandleObj

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/gfxrenderhandle.h:109` · status partial

flags: placeholder-name, size-unknown, no-fields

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
| 14 | own | `vfunc_14` | - | `virtual Unk_BgTarget* vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17(Unk_BgTarget*`<br>`pTarget, bool bFlag)` |

*Other unit-local views:* `src/ms2/client/ms2/gfxmoviebackground.cpp:255`

## Unk_GfxImage

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/casyncimageloader.h:95` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `AddRef` | - | `virtual void AddRef()` |
| 2 | own | `Release` | - | `virtual void Release()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `GetSize` | - | `virtual Unk_ImgSize* GetSize(`<br>`Unk_ImgSize* pOut)` |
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
| 24 | own | `vfunc_24` | - | `virtual void* vfunc_24(void* pCtx)` |

## Unk_GfxRef

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/casyncimageloader.h:126` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_GfxImage*` | `m_p` |  |

## Unk_GFxUIHal

**class** · size 0xa7a0 (pin) · bases `Scaleform::RefCountBase<Unk_GFxUIHal, Scaleform::StatRender_Mem>` (source) · vftable `0x14319d760` · source `src/ms2/placeholder/gfxrenderer2d.h:58` · status partial

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_10[0xa7a0 - 0x10]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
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
| 52 | own | `vfunc_52` | - | `virtual void* vfunc_52(`<br>`)` |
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
| 63 | own | `InitHAL` | `0x142741e90` | `virtual bool InitHAL(`<br>`const Scaleform::`<br>`Render::D3D9::`<br>`HALInitParams& params)` |
| 64 | own | `ShutdownHAL` | `0x1427423e0` | `virtual bool ShutdownHAL(`<br>`)` |
| 65 | own | `PrepareForReset` | `0x1427422c0` | `virtual void`<br>`PrepareForReset()` |
| 66 | own | `RestoreAfterReset` | `0x142742360` | `virtual bool`<br>`RestoreAfterReset()` |

## Unk_GFxUIManager

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/gfxrenderhelpers.h:15` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_GFxUIRenderer2D

**class** · size 0x18 (pin) · bases `Scaleform::RefCountBase<Unk_GFxUIRenderer2D, Scaleform::StatRender_Mem>` (source) · vftable unknown · source `src/ms2/placeholder/gfxrenderer2d.h:92` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `void*` | `m_pImpl` | Renderer2DImpl* |

## Unk_GoAutoLoot

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cgameoption.h:39` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n[5]` |  |

## Unk_GoChroma

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cgameoption.h:45` · status stub

flags: placeholder-name, size-unknown

## Unk_GoConnect

**struct** · size 0x58 (pin) · vftable unknown · source `src/ms2/placeholder/cgameoption.h:24` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_str00` |  |
| +0x08 | `CStringW` | `m_str08` |  |
| +0x10 | `CString` | `m_str10` |  |
| +0x18 | `CString` | `m_str18` |  |
| +0x20 | `CStringW` | `m_str20` |  |
| +0x28 | `int` | `m_n28[4]` | (written by the ctor) |
| +0x38 | `ATL::CAtlArray<void*>` | `m_arr` |  |

## Unk_GoEtc

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cgameoption.h:42` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n00` |  |
| - | `int` | `m_n04` |  |
| - | `__int64` | `m_n08` |  |
| - | `__int64` | `m_n10Time` |  |
| - | `__int64` | `m_n18Time` |  |
| - | `int` | `m_n20` |  |
| - | `int` | `m_n24` |  |
| - | `int` | `m_n28` |  |
| - | `int` | `m_n2c` |  |
| - | `int` | `m_n30` |  |
| - | `int` | `m_n34` |  |

## Unk_GrNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/tptrvalue.h:13` · status stub

flags: placeholder-name, size-unknown

## Unk_GuideCube

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/cguidecondition.h:292` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Vector3` | `vPos` |  |
| - | `float` | `fRange` |  |

## Unk_ImgPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/placeholder/casyncimageloader.h:27` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_ImgSize

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/casyncimageloader.h:80` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_w` |  |
| - | `int` | `m_h` |  |

## Unk_InstanceIdList

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/meshinstancing.h:29` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::list<egf::EntityID>` | `m_list` |  |

## Unk_InstancingCell

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/meshinstancing.h:16` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int x, y,` | `z` |  |
| - | `int` | `size` |  |

## Unk_InstancingScale

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/meshinstancing.h:27` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_InteractReqItem

**struct** · size 0x8 (pin) · bases `std::pair<unsigned, unsigned short>` (source) · vftable unknown · source `src/ms2/placeholder/cinteractobjectdata.h:25` · status full

flags: placeholder-name

## Unk_IntervalTimer

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/intervaltimer.h:8` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nInterval` |  |
| - | `unsigned int` | `m_nLast` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140268010_sharedstatemap.cpp:24`

## Unk_InventoryItemKey

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/placeholder/inventoryitemkey.h:9` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_id` |  |
| - | `int` | `m_rarity` |  |
| - | `int` | `m_extra` |  |

## Unk_ItemUgcInfo

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/citem.h:395` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `__int64` | `m_nUgcUid` | compared by CloneCube::vfunc_61 |
| - | `char` | `m_pad_38[0x38]` |  |
| +0x70 | `CString` | `m_strName` | cached UGC file name (avatarcube.cpp) |

## Unk_LdRowPtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/placeholder/cloadingdescriptiontable.h:19` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_LockGuard

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/clockcriticalsection.h:13` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## Unk_MailAttachPtr

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/cmailtypes.h:25` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `CMailAttachItem*` | `p` |  |

## Unk_MailBenefit

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/placeholder/cmailtypes.h:120` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nType` |  |
| - | `int` | `m_nSub` |  |
| - | `char` | `m_pad_08[0x10]` |  |

## Unk_MailBenefitList

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/cmailtypes.h:128` · status full

flags: placeholder-name, no-fields

## Unk_MailTimeRange

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/cmailtypes.h:107` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nBegin` |  |
| - | `__int64` | `m_nClaim` |  |

## Unk_MailTpl

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/placeholder/cmailtypes.h:81` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x20]` |  |
| - | `CStringW` | `m_str38` |  |
| - | `CStringW` | `m_str40` |  |
| +0x48 | `CStringW` | `m_str48` |  |
| - | `char` | `m_pad_50[0x28]` |  |

## Unk_MeratViewOpt

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/asmeratmarketproduct.h:21` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_bDebug` |  |
| +0x08 | `MS2Ptr<Unk_MeratFilter>` | `m_spFilter` |  |

## Unk_MergeNormalMap

**class** · size 0x48 (pin) · bases `ATL::CAtlMap<MergeNormalOption, CItemMergeOptionVariation>` (source) · vftable unknown · source `src/ms2/placeholder/citemmergeoptionproxy.h:75` · status full

flags: placeholder-name, no-fields

## Unk_MergeRange

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/citemmergeoptionproxy.h:28` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nMin` |  |
| - | `int` | `m_nMax` |  |

## Unk_MergeSpecialMap

**class** · size 0x48 (pin) · bases `ATL::CAtlMap<MergeSpecialOption, CItemMergeOptionVariation>` (source) · vftable unknown · source `src/ms2/placeholder/citemmergeoptionproxy.h:84` · status full

flags: placeholder-name, no-fields

## Unk_MeshInstanceEntry

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/placeholder/meshinstancing.h:59` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `egf::Entity*` | `entity` |  |
| - | `NiPointer<NiNode>` | `clone` |  |
| - | `NiPointer<NiNode>` | `original` |  |
| - | `efd::vector<NiPointer<NiMeshHWInstance>>` | `instances` |  |

## Unk_MeshInstancingConfig

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/placeholder/meshinstancing.h:41` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::AssetID` | `asset` |  |
| - | `bool flags30, flags31,` | `flags32` |  |
| - | `unsigned` | `unknown34` |  |
| - | `Unk_InstanceIdList` | `ids` |  |
| - | `Unk_InstancingCell` | `unknown48` |  |
| - | `Unk_InstancingScale` | `unknown58` |  |
| - | `unsigned` | `unknown64` |  |
| - | `int` | `activeCount` |  |

## Unk_MesoLimits

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cmesomarketman.h:36` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `char` | `m_bLoaded` |  |
| +0x04 | `float` | `m_fRateA` |  |
| +0x08 | `float` | `m_fRateB` |  |
| - | `char` | `m_pad0C[4]` |  |
| +0x10 | `__int64` | `m_nBase` |  |
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1C` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_n24` |  |
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `int` | `m_nMin` |  |
| +0x30 | `int` | `m_nMax` |  |

## Unk_NiMatrix3

**struct** · size 0x24 (pin) · bases `Unk_EfdMatrix3` (source) · vftable unknown · source `src/ms2/placeholder/nipoint3.h:74` · status full

flags: placeholder-name

## Unk_NiPoint3

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/placeholder/nipoint3.h:46` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_NoticeCallback

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/effectquery.h:17` · status partial

flags: placeholder-name, assumed-names, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_NoticeCallback` | - | `virtual ~Unk_NoticeCallback(`<br>`)` |
| 1 | own | `Clone` | - | `virtual Unk_NoticeCallback*`<br>`Clone() const = 0` |

## Unk_NoticeCallbackPtr

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/effectquery.h:26` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_NoticeCallback*` | `m_p` |  |

## Unk_NpcBeam

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/placeholder/cnpc.h:43` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_bActive` |  |
| +0x04 | `efd::Point3` | `m_a` |  |
| +0x10 | `efd::Point3` | `m_b` |  |
| +0x1c | `float` | `m_f1c` |  |
| +0x20 | `float` | `m_fWidth` |  |
| +0x24 | `float` | `m_fLength` |  |
| +0x28 | `CStringA` | `m_strLabel` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_14160a7f0.cpp:169`

## Unk_PartyBitRef

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/partybits.h:17` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_Bitset8*` | `m_pBits` |  |
| - | `int` | `m_nPos` |  |

## Unk_PartyBits

**struct** · size 0x1 (pin) · bases `Unk_Bitset8` (source) · vftable unknown · source `src/ms2/placeholder/partybits.h:36` · status full

flags: placeholder-name

## Unk_PartyRecruitRequest

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/cmatchpartyrecruit.h:27` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `title` |  |
| - | `unsigned char` | `kind` |  |
| - | `int` | `fieldId` |  |

## Unk_PCEquipSet

**struct** · size 0x198 (pin) · vftable unknown · source `src/ms2/placeholder/fittingdollpc.h:32` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `unknown0[0x188]` |  |
| +0x188 | `MS2Ptr<`<br>`CEquipmentSlotLayerInfo>` | `m_spTitle` | (new<br>CEquipmentSlotLayerInfo(2)) |

## Unk_PCItemSlots4

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/placeholder/fittingdollpc.h:97` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<CItem>` | `m_aItems[4]` |  |

## Unk_PetFlags

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/placeholder/ccpetinfopacket.h:40` · status full

flags: placeholder-name

*Other unit-local views:* `src/ms2/client/ms2/tabcontentspetcompose.cpp:166`, `src/ms2/client/ms2/tabcontentspetevolution.cpp:140`, `src/ms2/client/ms2/tabcontentspetremakeoption.cpp:163`

## Unk_PetIdentity

**struct** · size 0x50 (pin) · vftable unknown · source `src/ms2/placeholder/ccpetinfopacket.h:7` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `name` |  |
| - | `__int64` | `id` |  |
| - | `int` | `value` |  |
| - | `short` | `level` |  |
| +0x20 | `CLockCriticalSection` | `lock` |  |

## Unk_PetManagerEmpty

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/cpetmanager.h:76` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_PetOption

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/placeholder/ccpetinfopacket.h:24` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `type` |  |
| - | `float` | `value` |  |
| - | `int` | `enabled` |  |

## Unk_PetOptions

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/placeholder/ccpetinfopacket.h:30` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlMap<unsigned int,Unk_PetOption>` | `map` |  |

## Unk_PetRow

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/placeholder/cpet.h:13` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nF18` | (1: the pet takes part in the summon<br>button state; petmanager.cpp) |
| - | `char` | `m_pad_1c[0x9c - 0x1c]` |  |
| +0x9c | `float` | `m_fScaleBonus` | added to the pet's body height<br>(vfunc_89) |
| +0xa0 | `int` | `m_nSlots` | the pet inventory's slot count<br>(petmanager.cpp) |

*Other unit-local views:* `src/ms2/client/ms2/statesummon.cpp:59`, `src/ms2/client/ms2/tabcontentspetcompose.cpp:111`, `src/ms2/client/ms2/tabcontentspetinfo.cpp:141`, `src/ms2/client/ms2/uiitempetstudydialog.cpp:83`

## Unk_PodArray

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/podarray.h:17` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `T*` | `m_pData` |  |
| - | `size_t` | `m_nSize` |  |
| - | `size_t` | `m_nMaxSize` |  |
| - | `int` | `m_nGrowBy` |  |

## Unk_PopupOwner

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/uipopupentity.h:34` · status partial

flags: placeholder-name, assumed-names, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `s1` | - | `virtual void s1()` |
| 2 | own | `s2` | - | `virtual void s2()` |
| 3 | own | `s3` | - | `virtual void s3()` |
| 4 | own | `s4` | - | `virtual void s4()` |
| 5 | own | `s5` | - | `virtual void s5()` |
| 6 | own | `s6` | - | `virtual void s6()` |
| 7 | own | `s7` | - | `virtual void s7()` |
| 8 | own | `s8` | - | `virtual void s8()` |
| 9 | own | `s9` | - | `virtual void s9()` |
| 10 | own | `s10` | - | `virtual void s10()` |
| 11 | own | `s11` | - | `virtual void s11()` |
| 12 | own | `s12` | - | `virtual void s12()` |
| 13 | own | `s13` | - | `virtual void s13()` |
| 14 | own | `s14` | - | `virtual void s14()` |
| 15 | own | `s15` | - | `virtual void s15()` |
| 16 | own | `s16` | - | `virtual void s16()` |
| 17 | own | `s17` | - | `virtual void s17()` |
| 18 | own | `s18` | - | `virtual void s18()` |
| 19 | own | `s19` | - | `virtual void s19()` |
| 20 | own | `s20` | - | `virtual void s20()` |
| 21 | own | `s21` | - | `virtual void s21()` |
| 22 | own | `s22` | - | `virtual void s22()` |
| 23 | own | `s23` | - | `virtual void s23()` |
| 24 | own | `s24` | - | `virtual void s24()` |
| 25 | own | `s25` | - | `virtual void s25()` |
| 26 | own | `s26` | - | `virtual void s26()` |
| 27 | own | `s27` | - | `virtual void s27()` |
| 28 | own | `s28` | - | `virtual void s28()` |
| 29 | own | `s29` | - | `virtual void s29()` |
| 30 | own | `s30` | - | `virtual void s30()` |
| 31 | own | `s31` | - | `virtual void s31()` |
| 32 | own | `s32` | - | `virtual void s32()` |
| 33 | own | `s33` | - | `virtual void s33()` |
| 34 | own | `s34` | - | `virtual void s34()` |
| 35 | own | `s35` | - | `virtual void s35()` |
| 36 | own | `s36` | - | `virtual void s36()` |
| 37 | own | `s37` | - | `virtual void s37()` |
| 38 | own | `s38` | - | `virtual void s38()` |
| 39 | own | `s39` | - | `virtual void s39()` |
| 40 | own | `s40` | - | `virtual void s40()` |
| 41 | own | `s41` | - | `virtual void s41()` |
| 42 | own | `s42` | - | `virtual void s42()` |
| 43 | own | `s43` | - | `virtual void s43()` |
| 44 | own | `s44` | - | `virtual void s44()` |
| 45 | own | `s45` | - | `virtual void s45()` |
| 46 | own | `s46` | - | `virtual void s46()` |
| 47 | own | `s47` | - | `virtual void s47()` |
| 48 | own | `s48` | - | `virtual void s48()` |
| 49 | own | `s49` | - | `virtual void s49()` |
| 50 | own | `s50` | - | `virtual void s50()` |
| 51 | own | `s51` | - | `virtual void s51()` |
| 52 | own | `s52` | - | `virtual void s52()` |
| 53 | own | `s53` | - | `virtual void s53()` |
| 54 | own | `s54` | - | `virtual void s54()` |
| 55 | own | `s55` | - | `virtual void s55()` |
| 56 | own | `s56` | - | `virtual void s56()` |
| 57 | own | `s57` | - | `virtual void s57()` |
| 58 | own | `s58` | - | `virtual void s58()` |
| 59 | own | `s59` | - | `virtual void s59()` |
| 60 | own | `s60` | - | `virtual void s60()` |
| 61 | own | `s61` | - | `virtual void s61()` |
| 62 | own | `s62` | - | `virtual void s62()` |
| 63 | own | `s63` | - | `virtual void s63()` |
| 64 | own | `s64` | - | `virtual void s64()` |
| 65 | own | `s65` | - | `virtual void s65()` |
| 66 | own | `s66` | - | `virtual void s66()` |
| 67 | own | `s67` | - | `virtual void s67()` |
| 68 | own | `s68` | - | `virtual void s68()` |
| 69 | own | `s69` | - | `virtual void s69()` |
| 70 | own | `s70` | - | `virtual void s70()` |
| 71 | own | `s71` | - | `virtual void s71()` |
| 72 | own | `s72` | - | `virtual void s72()` |
| 73 | own | `s73` | - | `virtual void s73()` |
| 74 | own | `s74` | - | `virtual void s74()` |
| 75 | own | `s75` | - | `virtual void s75()` |
| 76 | own | `s76` | - | `virtual void s76()` |
| 77 | own | `s77` | - | `virtual void s77()` |
| 78 | own | `s78` | - | `virtual void s78()` |
| 79 | own | `s79` | - | `virtual void s79()` |
| 80 | own | `s80` | - | `virtual void s80()` |
| 81 | own | `s81` | - | `virtual void s81()` |
| 82 | own | `vfunc_82` | - | `virtual MS2Ptr<Unk_PopupTarget>`<br>`vfunc_82()` |
| 83 | own | `s83` | - | `virtual void s83()` |
| 84 | own | `s84` | - | `virtual void s84()` |
| 85 | own | `s85` | - | `virtual void s85()` |
| 86 | own | `s86` | - | `virtual void s86()` |
| 87 | own | `s87` | - | `virtual void s87()` |
| 88 | own | `s88` | - | `virtual void s88()` |
| 89 | own | `vfunc_89` | - | `virtual float vfunc_89()` |

## Unk_PopupPos

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/placeholder/uipopupentity.h:21` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_PPRes

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/postprocesseffect.h:89` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_ProxyValue88

**class** · size 0x1c (pin) · vftable unknown · source `src/ms2/placeholder/cproxygameobject.h:14` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad_00` |  |
| - | `int` | `m_pad_04` |  |
| - | `int` | `m_pad_08` |  |
| - | `int` | `m_pad_0c` |  |
| - | `int` | `m_pad_10` |  |
| - | `int` | `m_pad_14` |  |
| - | `int` | `m_pad_18` |  |

## Unk_ProxyValueD0

**class** · size 0xc (pin) · vftable unknown · source `src/ms2/placeholder/cproxygameobject.h:25` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad_00` |  |
| - | `int` | `m_pad_04` |  |
| - | `int` | `m_pad_08` |  |

## Unk_RankData

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/gamerankingcli.h:42` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nRank` |  |
| +0x04 | `int` | `m_nRankType` |  |
| +0x08 | `__int64` | `m_nPoint` |  |
| +0x10 | `int` | `m_nRankPoint` |  |
| +0x14 | `int` | `m_nPvpGrade` |  |
| - | `char` | `m_pad_18[8]` |  |
| +0x20 | `__int64` | `m_nMarkId` | (0 = the mark is a file of<br>the web service) |
| +0x28 | `__int64` | `m_nAccountSN` |  |
| +0x30 | `__int64` | `m_nCharSN` |  |
| +0x38 | `CStringW` | `m_cname` |  |
| +0x40 | `CStringW` | `m_pbname` |  |
| +0x48 | `CStringW` | `m_gname` |  |
| +0x50 | `CStringW` | `m_gbname` |  |
| +0x58 | `CStringW` | `m_registerationDate` |  |
| - | `char` | `m_pad_60[8]` |  |
| +0x68 | `CStringW` | `m_attackTime` |  |
| +0x70 | `CStringW` | `m_pvpGradeName` |  |
| +0x78 | `CStringW` | `m_markFile` |  |
| +0x80 | `CStringW` | `m_homename` |  |
| - | `char` | `m_pad_88[0x20]` |  |
| +0xa8 | `Unk_RankMember` | `m_party[10]` |  |

## Unk_RankDataPtr

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/gamerankingcli.h:152` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `Unk_RankData*` | `m_p` |  |

## Unk_RankInfoPtr

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/placeholder/gamerankingcli.h:132` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_p` |  |

## Unk_RankJson

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/gamerankingcli.h:121` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_p` |  |

## Unk_RankKey

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/placeholder/gamerankingcli.h:18` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_0` |  |
| - | `int` | `m_4` |  |
| - | `int` | `m_8` |  |

## Unk_RankListHandle

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/gamerankingcli.h:112` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_p` |  |

## Unk_RankMember

**struct** · size 0x40 (pin) · vftable unknown · source `src/ms2/placeholder/gamerankingcli.h:32` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_name` |  |
| - | `void*` | `m_pad_08` |  |
| +0x10 | `int` | `m_nJob` |  |
| +0x14 | `int` | `m_nLevel` |  |
| - | `char` | `m_pad_18[0x28]` |  |

## Unk_RankPageReq

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/gamerankingcli.h:142` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `void*` | `m_p` |  |

## Unk_RankReply

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/gamerankingcli.h:97` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_08[0x10]` |  |
| +0x18 | `int` | `m_nRankType` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

## Unk_RemakeLockOpt

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/citemremakeoptionpacket.h:26` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nIndex` | the option index |
| +0x04 | `int` | `m_nValue` | its value |

## Unk_RemakeOptionList50

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/placeholder/citemremakeoptionpacket.h:38` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_first` |  |
| - | `void*` | `m_last` |  |
| - | `void*` | `m_end` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_140267390_remakeoptioncontext.cpp:17`

## Unk_RemakeStat

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/itemremakeoption.h:21` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_nMode` |  |
| +0x08 | `MS2Ptr<CItem>` | `m_item` |  |
| +0x18 | `bool` | `m_bFinal` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiitemremakescrolldialog.cpp:90`, `src/ms2/unnamed/unit_14129cfa0_itemremakeoptiondialog.cpp:156`

## Unk_ScenePtr

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/placeholder/sceneptr.h:9` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad_00` |  |
| - | `T*` | `p` |  |

## Unk_SEAttrMap

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/cspecialeffectctx.h:16` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_unk` |  |

## Unk_SEParam

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/cspecialeffectctx.h:22` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `Unk_SEAttrMap` | `m_attrs` |  |

## Unk_ServiceManager

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/ecrcameraservice.h:26` · status partial

flags: placeholder-name, size-unknown, no-fields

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
| 14 | own | `GetSystemService` | - | `virtual efd::ISystemService*`<br>`GetSystemService(efd::UInt32`<br>`idSysSer) const` |

## Unk_ShutdownEventVftableTag

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cshutdownevent.h:58` · status stub

flags: placeholder-name, assumed-names, size-unknown

## Unk_ShutdownUGCUploadInfo

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cgameeventvaluemanager.h:50` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `std::set<Unk_UGCUploadType>` | `m_ids` |  |
| +0x10 | `BOOL` | `m_bFlag` |  |

*Other unit-local views:* `src/ms2/commonfiles/gameevent.cpp:4534`

## Unk_SingletonObj1

**class** · size unknown · bases `Client::Constants` (source) · vftable unknown · source `src/ms2/placeholder/clientconstants.h:847` · status partial

flags: placeholder-name, size-unknown, no-fields

*Other unit-local views:* `src/ms2/unnamed/unit_1414a1c30.cpp:88`

## Unk_SkillUsePayload

**struct** · size 0x68 (pin) · vftable unknown · source `src/ms2/placeholder/skillusepayload.h:24` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nCastId` |  |
| +0x08 | `int` | `m_nTick` |  |
| +0x0c | `int` | `m_nSkillId` |  |
| +0x10 | `short` | `m_nLevel` |  |
| +0x12 | `unsigned char` | `m_nMotion` |  |
| +0x14 | `Unk_SkillUseVec3` | `m_ptPos` |  |
| +0x20 | `Unk_SkillUseVec3` | `m_ptDir` |  |
| +0x2c | `Unk_SkillUseVec3` | `m_ptRot` |  |
| +0x38 | `float` | `m_fCooldown` |  |
| +0x3c | `int` | `m_nElapsed` | the client's elapsed time |
| +0x40 | `bool` | `m_bAE` | CSkillRecord +0xae |
| +0x48 | `__int64` | `m_n48` | CSkillRecord::FUN_1417599c0 |
| +0x50 | `bool` | `m_bAttached` | the cast is attached to an<br>npc node (feature 0xae) |
| +0x54 | `int` | `m_nAttachId` | the npc's object id |
| +0x58 | `CString` | `m_strAttachNode` | the node name |
| +0x60 | `__int64` | `m_n60` | CSkillRecord::FUN_1417599e0<br>(the cooldown key) |

## Unk_SkillUseVec3

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/placeholder/skillusepayload.h:16` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_SmartRecommendShops

**class** · size 0xa0 (pin) · bases `CCacheData` (source) · vftable `0x142d95648` · source `src/ms2/placeholder/csmartrecommendshoptable.h:43` · status partial

RTTI `CRecommendTableCache` · flags: placeholder-name, assumed-names

> // The loaded rows (RTTI .?AVCRecommendTableCache@@, 0xa0 bytes): a cache record (file path / write time) with the

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ATL::CAtlMap<unsigned int, MS2Ptr<`<br>`CRecommendItem> >` | `m_items` |  |
| +0x70 | `CLockCriticalSection` | `m_lock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_SmartRecommendShops` | `0x140816620` | `virtual`<br>`~Unk_SmartRecommendShops(`<br>`) = default` |

Vftable symbol(s): `??_7Unk_SmartRecommendShops@@6B@`

## Unk_SocketNew

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/socketptr.h:22` · status stub

flags: placeholder-name, size-unknown

## Unk_SocketPtr

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/socketptr.h:24` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pad` |  |
| - | `T*` | `p` |  |

## Unk_SsQuickEntry

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/placeholder/ssquickentry.h:7` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nSkillId` |  |
| +0x08 | `__int64` | `m_nItemUid` |  |
| +0x10 | `int` | `m_nItemId` |  |

## Unk_StateDataArg

**class** · size 0xb8 (pin) · bases `CPtred` (source) · vftable unknown · source `src/ms2/placeholder/stateweddingemotion.h:18` · status full

RTTI `StateSyncObject` · flags: placeholder-name, offsets-incomplete

> // The state-sync record that StateData slots 1/2 carry (RTTI .?AVStateSyncObject@@, exe name Unk_StateDataArg).

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x58]` |  |
| +0x70 | `CString` | `m_strAnim` | animation name |
| - | `char` | `m_pad_78[0x40]` |  |

*Other unit-local views:* `src/ms2/client/ms2/state.cpp:144`, `src/ms2/client/ms2/statebannerdata.cpp:31`, `src/ms2/client/ms2/statecashcalldata.cpp:35`, `src/ms2/client/ms2/statecoupleemotion.cpp:56`, `src/ms2/client/ms2/statedatagrabtarget.cpp:24`, `src/ms2/client/ms2/stateemotionidle.cpp:65`, `src/ms2/client/ms2/statefishingdata.cpp:59`, `src/ms2/client/ms2/stateholddata.cpp:36`, `src/ms2/client/ms2/statehomeconvenient.cpp:32`, `src/ms2/client/ms2/stateobserver.cpp:77`, `src/ms2/client/ms2/stateplayinstrumentdata.cpp:44`, `src/ms2/client/ms2/statereact.cpp:32`

## Unk_SyncWeddingEmotion

**class** · size unknown · bases `Unk_StateDataArg` (source) · vftable unknown · source `src/ms2/placeholder/stateweddingemotion.h:30` · status partial

RTTI `StateSyncObjectWeddingEmotion` · flags: placeholder-name, size-unknown, offsets-incomplete

> // RTTI .?AVStateSyncObjectWeddingEmotion@@: the sync record as the wedding-emotion state uses it (the +0xb8 fields

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb8 | `bool` | `m_bB8` | mirrored m_b18 |
| +0xb9 | `bool` | `m_bB9` | mirrored m_b2c |
| - | `char` | `m_pad_ba[2]` |  |
| +0xbc | `int` | `m_nBC` | duration (s) |
| +0xc0 | `int` | `m_nC0` |  |
| +0xc4 | `bool` | `m_bC4` |  |
| - | `char` | `m_pad_c5[3]` |  |

## Unk_TalkIdList

**class** · size 0x20 (pin) · bases `ATL::CAtlArray<unsigned>` (source) · vftable unknown · source `src/ms2/placeholder/uitalkmanager.h:24` · status full

flags: placeholder-name, no-fields

## Unk_TalkIdState

**class** · size 0x28 (pin) · vftable unknown · source `src/ms2/placeholder/uitalkmanager.h:30` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nPos` |  |
| +0x08 | `Unk_TalkIdList` | `m_ids` |  |

## Unk_TalkItemList

**class** · size 0x20 (pin) · bases `ATL::CAtlArray<MS2Ptr<CItem> >` (source) · vftable unknown · source `src/ms2/placeholder/uitalkmanager.h:43` · status full

flags: placeholder-name, no-fields

## Unk_TargetPtr

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/statecoupleemotion.h:49` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_TextFormat

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/textformat.h:8` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CStringW` | `m_str` |  |
| - | `int m_nArg,` | `m_nPos` |  |

*Other unit-local views:* `src/ms2/client/ms2/ms2.cpp:1523`

## Unk_TiXmlString

**struct** · size 0x12 (comment) · vftable unknown · source `src/ms2/placeholder/xmlattr.h:19` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Rep*` | `m_rep` |  |

*Other unit-local views:* `src/ms2/commonfiles/sounddatatable.cpp:44`

*Nested types:* `Rep`

## Unk_UgcBoxPtr

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/cugcmanager.h:66` · status partial

flags: placeholder-name, assumed-names, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_UgcNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/cugcmanager.h:59` · status stub

flags: placeholder-name, size-unknown

## Unk_UtilFloat3

**struct** · size 0xc (comment) · vftable unknown · source `src/ms2/placeholder/skillusepayload.h:10` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:7759`, `src/ms2/client/ms2/util.cpp:193`

## Unk_Vec4

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/unkvec47.h:4` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_x` |  |
| - | `float` | `m_y` |  |
| - | `float` | `m_z` |  |
| - | `float` | `m_w` |  |

## Unk_Vec7

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/unkvec47.h:14` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float m_a, m_b, m_c, m_d, m_e, m_f,` | `m_g` |  |

## Unk_WebBrowserMessage

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/cwebbrowserservice.h:38` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `nIndex` |  |
| - | `CefRefPtr<CefProcessMessage>` | `message` |  |

## Unk_WeddingLog

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/placeholder/weddingproxy.h:43` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned int` | `m_nType` |  |
| +0x08 | `__int64` | `m_nTime` |  |
| +0x10 | `__int64` | `m_nAmount` |  |

## Unk_WeddingLogList

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/weddingproxy.h:53` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::list<Unk_WeddingLog>` | `m_list` |  |

## Unk_WeddingPartner

**struct** · size 0x50 (pin) · vftable unknown · source `src/ms2/placeholder/weddingproxy.h:20` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `__int64` | `m_nCharacterId` |  |
| +0x38 | `__int64` | `m_nAccountId` |  |
| +0x40 | `CStringW` | `m_strName` | the character name |
| +0x48 | `bool` | `m_bOnline` |  |

## Unk_XmlElementIterator

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/xmlattr.h:57` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_140165cf0*` | `m_p` |  |

## Unk_XmlNode

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/datatable_impl.h:17` · status stub

flags: placeholder-name, size-unknown, no-fields

## UnlimitedEnchantInfo

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142da24b0` · source `src/ms2/placeholder/unlimitedenchantinfo.h:12` · status full

RTTI `name` · TD `0x143a67388` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // unlimitedenchantinfo.h - UnlimitedEnchantInfo (RTTI name), the third record of CItemStatus (+0x38): the unlimited

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_bChanged` |  |
| +0x1c | `int` | `m_nItemId` |  |
| +0x20 | `int` | `m_nRarity` |  |
| +0x24 | `int` | `m_nLevel` |  |
| +0x28 | `OptionMap` | `m_options` |  |
| +0x38 | `SecondaryMap` | `m_secondary` |  |

### Vftable `0x142da24b0` · subobject +0x0 · 1 slots

COL `0x1432509b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408c0800` | `UnlimitedEnchantInfo::~UnlimitedEnchantInfo` | - |

Vftable symbol(s): `??_7UnlimitedEnchantInfo@@6B@`

## UserPlayCommonInfoData

**class** · size 0xc0 (pin) · bases `CPtred` (source) · vftable `0x142da6400` · source `src/ms2/placeholder/cuserplayinfoproxy.h:5` · status partial

RTTI `UserPlayCommonInfoData` · TD `0x143a676a8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` |  |
| - | `unsigned short` | `m_1c` |  |
| - | `int` | `m_20` |  |
| - | `int` | `m_24` |  |
| - | `__int64` | `m_28` |  |
| - | `__int64` | `m_30` |  |
| - | `__int64` | `m_38` |  |
| - | `__int64` | `m_40` |  |
| - | `__int64` | `m_48` |  |
| - | `__int64` | `m_50` |  |
| - | `__int64` | `m_58` |  |
| - | `__int64` | `m_60` |  |
| - | `int` | `m_68` |  |
| - | `int` | `m_6c` |  |
| - | `int` | `m_70` |  |
| - | `int` | `m_74` |  |
| - | `__int64` | `m_78` |  |
| - | `int` | `m_80` |  |
| - | `int` | `m_84` |  |
| - | `int` | `m_88` |  |
| - | `int` | `m_8c` |  |
| - | `int` | `m_90` |  |
| - | `int` | `m_94` |  |
| - | `int` | `m_98` |  |
| - | `int` | `m_9c` |  |
| - | `int` | `m_a0` |  |
| - | `int` | `m_a4` |  |
| - | `int` | `m_a8` |  |
| - | `int` | `m_ac` |  |
| - | `int` | `m_b0` |  |
| - | `int` | `m_b4` |  |
| - | `int` | `m_b8` |  |
| +0xbc | `int` | `m_bc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UserPlayCommonInfoData` | - | `virtual`<br>`~UserPlayCommonInfoData(`<br>`) = default` |

### Vftable `0x142da6400` · subobject +0x0 · 1 slots

COL `0x143251270` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f2b30` | `UserPlayCommonInfoData::`<br>`~UserPlayCommonInfoData` | yes |

Vftable symbol(s): `??_7UserPlayCommonInfoData@@6B@`

## UserUGCMapInfo

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142da1c08` · source `src/ms2/placeholder/userugcmapinfo.h:15` · status full

RTTI `UserUGCMapInfo` · TD `0x143a672b8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // The house info (RTTI UserUGCMapInfo, CPtred, 0x48 bytes; ctor 0x1408b3f10, dtor 0x1408b3fe0).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` | the owner's character id |
| - | `int` | `m_n1c` |  |
| - | `int` | `m_n20` |  |
| - | `int` | `m_n24` |  |
| +0x28 | `CStringW` | `m_str28` |  |
| +0x30 | `__int64` | `m_n30` | compared to detect a changed house |
| - | `__int64` | `m_n38` |  |
| - | `unsigned char` | `m_n40` |  |

### Vftable `0x142da1c08` · subobject +0x0 · 1 slots

COL `0x143250730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b76b0` | `UserUGCMapInfo::~UserUGCMapInfo` | - |

Vftable symbol(s): `??_7UserUGCMapInfo@@6B@`

## Vector3

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/placeholder/nipoint3.h:14` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

*Other unit-local views:* `src/ms2/client/ms2/cubecraft_3.cpp:106`, `src/ms2/unnamed/unit_141682f80.cpp:26`

## WebGuide

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142ff5700` · source `src/ms2/placeholder/webguide.h:14` · status full

RTTI `names` · TD `0x143a9e720` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // webguide.h - WebGuide / WebGuideTable (RTTI names): Table/WebGuide.xml, <v dialogName webUrl/> rows keyed by the dialog

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strDialogName` | "dialogName" |
| +0x20 | `CString` | `m_strWebUrl` | "webUrl" |

### Vftable `0x142ff5700` · subobject +0x0 · 1 slots

COL `0x1432cbba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b82210` | `WebGuide::~WebGuide` | - |

Vftable symbol(s): `??_7WebGuide@@6B@`

## WebGuideTable

**class** · size 0x88 (pin) · bases `DataTableMap<WebGuide, CString, ATL::CStringElementTraits<CString> >`, `TSingleton<WebGuideTable>` (source) · vftable `0x142ff5780` (base subobject) · source `src/ms2/placeholder/webguide.h:28` · status full

RTTI `names` · TD `0x143a9e740` · 2 RTTI vftables, 4 slots · flags: vtable-base-only, no-fields, rtti-vftables

> // webguide.h - WebGuide / WebGuideTable (RTTI names): Table/WebGuide.xml, <v dialogName webUrl/> rows keyed by the dialog

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DataTableMap<class`<br>`WebGuide, class ATL:`<br>`:CStringT<char,`<br>`class StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`>, class ATL::`<br>`CStringElementTraits<`<br>`class ATL::CStringT<`<br>`char, class`<br>`StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`>>>` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `DataTableBase<class`<br>`WebGuide>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `DataTable<class`<br>`WebGuide>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`WebGuideTable>` | 128 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x142ff5780` · subobject +0x0 · 3 slots

COL `0x1432cbc28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b82890` | `DataTableMap::Add` | - |
| 1 | `0x141b82910` | `DataTable::Loaded` | - |
| 2 | `0x141b82290` | `DataTableBase::Create` | - |

### Vftable `0x142ff57a0` · subobject +0x80 · 1 slots

COL `0x1432cbe40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b8217c` | `WebGuideTable::~WebGuideTable` | - |

Vftable symbol(s): `??_7WebGuideTable@@6B?$DataTableMap@VWebGuide@@V?$CStringT@DV?$StrTraitMFC_DLL@DV?$ChTraitsCRT@D@ATL@@@@@ATL@@V?$CStringElementTraits@V?$CStringT@DV?$StrTraitMFC_DLL@DV?$ChTraitsCRT@D@ATL@@@@@ATL@@@3@@@@`, `??_7WebGuideTable@@6B?$TSingleton@VWebGuideTable@@@@@`

## WeddingCompleteRewardItem

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142da9750` · source `src/ms2/placeholder/weddingpackage.h:34` · status partial

RTTI `WeddingCompleteRewardItem` · TD `0x143a679f8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ItemEntity` | `m_item` |  |
| +0x48 | `bool` | `m_bNightReward` | "nightReward" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingCompleteRewardItem` | `0x140906540` | `virtual`<br>`~WeddingCompleteRewardItem(`<br>`)` |

### Vftable `0x142da9750` · subobject +0x0 · 1 slots

COL `0x143251c80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140918010` | `WeddingCompleteRewardItem::`<br>`~WeddingCompleteRewardItem` | yes |

Vftable symbol(s): `??_7WeddingCompleteRewardItem@@6B@`

## WeddingEmotionData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142da7cf0` · source `src/ms2/placeholder/weddingemotiontable.h:18` · status partial

RTTI `WeddingEmotionData` · TD `0x143a678f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::vector<CString>` | `m_anim` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingEmotionData` | `0x140903120` | `virtual`<br>`~WeddingEmotionData()` |

### Vftable `0x142da7cf0` · subobject +0x0 · 1 slots

COL `0x1432519b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140904d40` | `WeddingEmotionData::~WeddingEmotionData` | yes |

Vftable symbol(s): `??_7WeddingEmotionData@@6B@`

*Other unit-local views:* `src/ms2/placeholder/stateweddingemotion.h:82`

## WeddingEmotionTable

**class** · size 0x20 (pin) · bases `TSingleton<WeddingEmotionTable>`, `CValidData<WeddingEmotionTable>` (source) · vftable `0x142da7d20` (base subobject) · source `src/ms2/placeholder/weddingemotiontable.h:29` · status partial

RTTI `WeddingEmotionTable` · TD `0x143a67920` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // weddingemotiontable.h - PLACEHOLDER for WeddingEmotionTable (RTTI .?AVWeddingEmotionTable@@, 0x20 bytes) and its row

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`WeddingEmotionTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`WeddingEmotionTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143a.... |
| +0x10 | `std::map<unsigned, MS2Ptr<`<br>`WeddingEmotionData> >` | `m_map` | by code |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingEmotionTable` | `0x1409031e0` | `virtual`<br>`~WeddingEmotionTable(`<br>`)` |

### Vftable `0x142da7d20` · subobject +0x0 · 1 slots

COL `0x143251a38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140904d80` | `WeddingEmotionTable::~WeddingEmotionTable` | yes |

### Vftable `0x142da7d30` · subobject +0x8 · 1 slots

COL `0x143251b88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140904c68` | `WeddingEmotionTable::~WeddingEmotionTable` | yes |

Vftable symbol(s): `??_7WeddingEmotionTable@@6B?$TSingleton@VWeddingEmotionTable@@@@@`, `??_7WeddingEmotionTable@@6B?$CValidData@VWeddingEmotionTable@@@@@`

## WeddingExpData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142da9790` · source `src/ms2/placeholder/weddingtable.h:33` · status partial

RTTI `WeddingExpData` · TD `0x143a67aa0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nGrade` | "grade" |
| +0x20 | `__int64` | `m_nValue` | "value" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingExpData` | `0x140907360` | `virtual ~WeddingExpData(`<br>`)` |

### Vftable `0x142da9790` · subobject +0x0 · 1 slots

COL `0x143251e80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140918050` | `WeddingExpData::~WeddingExpData` | yes |

Vftable symbol(s): `??_7WeddingExpData@@6B@`

## WeddingGuest

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142da79a0` · source `src/ms2/placeholder/weddingguest.h:13` · status partial

RTTI `WeddingGuest` · TD `0x143a678c8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // weddingguest.h - PLACEHOLDER for WeddingGuest (RTTI .?AVWeddingGuest@@, weddingproxy.cpp, 0x38 bytes, vftable with the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_nKind` | (written as a short) |
| +0x20 | `__int64` | `m_n20` |  |
| +0x28 | `__int64` | `m_n28` |  |
| +0x30 | `CStringW` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingGuest` | `0x140900310` | `virtual ~WeddingGuest()` |

### Vftable `0x142da79a0` · subobject +0x0 · 1 slots

COL `0x143251938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140902300` | `WeddingGuest::~WeddingGuest` | yes |

Vftable symbol(s): `??_7WeddingGuest@@6B@`

## WeddingHallData

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142da9760` · source `src/ms2/placeholder/weddingpackage.h:46` · status partial

RTTI `WeddingPackage` · TD `0x143a67a28` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // weddingpackage.h - PLACEHOLDER for WeddingPackage (RTTI .?AVWeddingPackage@@, 0x30 bytes), WeddingHallData (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nGrade` | "grade" |
| +0x20 | `__int64` | `m_nMerat` | "merat" (the price) |
| +0x28 | `CString` | `m_strVideoPath` | "videoPath" |
| +0x30 | `CStringW` | `m_strDesc` | "desc" |
| +0x38 | `CStringW` | `m_strIllust` | "mcillust" |
| +0x40 | `std::vector<MS2Ptr<`<br>`WeddingRewardItem> >` | `m_items` | <weddingItem> (merged by<br>item and rank) |
| +0x58 | `std::vector<MS2Ptr<`<br>`WeddingCompleteRewardItem>`<br>`>` | `m_completeItems` | <weddingCompleteItem> |
| +0x70 | `unsigned int` | `m_nFieldId` | "fieldID" |
| +0x74 | `unsigned int` | `m_nNightFieldId` | "nightFieldID" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingHallData` | - | `virtual ~WeddingHallData()` |

### Vftable `0x142da9760` · subobject +0x0 · 1 slots

COL `0x143251d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140918090` | `WeddingHallData::~WeddingHallData` | yes |

Vftable symbol(s): `??_7WeddingHallData@@6B@`

## WeddingHallTicket

**class** · size 0xa0 (pin) · bases `CPtred` (source) · vftable `0x142da7990` · source `src/ms2/placeholder/weddinghallticket.h:18` · status partial

RTTI `WeddingHallTicket` · TD `0x143a678a0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // weddinghallticket.h - PLACEHOLDER for WeddingHallTicket (RTTI .?AVWeddingHallTicket@@, weddingproxy.cpp, 0xa0 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned __int64` | `m_nWeddingHallSN` |  |
| +0x20 | `int` | `m_nPackageId` |  |
| +0x24 | `int` | `m_nHallId` |  |
| +0x28 | `bool` | `m_bPublic` |  |
| +0x30 | `unsigned __int64` | `m_nBookingAccSN` |  |
| +0x38 | `unsigned __int64` | `m_nBookingCharSN` |  |
| +0x40 | `__int64` | `m_nTime` | the wedding time |
| +0x48 | `CStringW` | `m_strGroom` |  |
| +0x50 | `CStringW` | `m_strBride` |  |
| +0x58 | `WeddingHallReservationFee` | `m_fee` |  |
| +0x98 | `unsigned int` | `m_nReservationCouponId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingHallTicket` | `0x1408ffa10` | `virtual`<br>`~WeddingHallTicket()` |

### Vftable `0x142da7990` · subobject +0x0 · 1 slots

COL `0x1432518b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140902340` | `WeddingHallTicket::~WeddingHallTicket` | yes |

Vftable symbol(s): `??_7WeddingHallTicket@@6B@`

## WeddingMaintenanceData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142da97a0` · source `src/ms2/placeholder/weddingtable.h:46` · status partial

RTTI `WeddingMaintenanceData` · TD `0x143a67ac8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nWorld` | "world" (0: every world) |
| +0x1c | `unsigned int` | `m_nDayOfWeek` | "dayOfWeek" |
| +0x20 | `Unk_DayTime` | `m_startTime` |  |
| +0x24 | `Unk_DayTime` | `m_endTime` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingMaintenanceData` | `0x140907470` | `virtual`<br>`~WeddingMaintenanceData(`<br>`)` |

### Vftable `0x142da97a0` · subobject +0x0 · 1 slots

COL `0x143251f00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409180d0` | `WeddingMaintenanceData::`<br>`~WeddingMaintenanceData` | yes |

Vftable symbol(s): `??_7WeddingMaintenanceData@@6B@`

## WeddingManager

**class** · size 0x228 (pin) · bases `TSingleton<WeddingManager>` (source) · vftable `0x142ff7b40` · source `src/ms2/placeholder/weddingmanager.h:25` · status partial

RTTI `WeddingManager` · TD `0x143a9e970` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // weddingmanager.h - PLACEHOLDER for WeddingManager (RTTI .?AVWeddingManager@@, 0x228 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`WeddingManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `WeddingProxy` | `m_proxy` |  |
| +0x148 | `WeddingHallTicket` | `m_ticket` |  |
| +0x1e8 | `std::set<std::pair<`<br>`unsigned __int64,`<br>`unsigned __int64> >` | `m_invited` |  |
| +0x1f8 | `int` | `m_nStep` | 0 |
| +0x1fc | `int` | `m_nStepMax` | 3 |
| +0x200 | `CStringW` | `m_strTarget` | the proposed-to /<br>proposing name |
| +0x208 | `CStringW` | `m_strPartner` |  |
| +0x210 | `bool` | `m_bTicketsDirty` |  |
| +0x218 | `std::map<unsigned`<br>`__int64,`<br>`WeddingHallTicket>` | `m_tickets` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingManager` | `0x141b836b0` | `virtual ~WeddingManager(`<br>`)` |

### Vftable `0x142ff7b40` · subobject +0x0 · 1 slots

COL `0x1432cbf08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b8ec00` | `WeddingManager::~WeddingManager` | yes |

Vftable symbol(s): `??_7WeddingManager@@6B@`

## WeddingPackage

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142da9770` · source `src/ms2/placeholder/weddingpackage.h:73` · status partial

RTTI `WeddingPackage` · TD `0x143a67a50` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // weddingpackage.h - PLACEHOLDER for WeddingPackage (RTTI .?AVWeddingPackage@@, 0x30 bytes), WeddingHallData (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `unsigned int` | `m_nPlanner` | "planner" |
| +0x20 | `std::map<int, MS2Ptr<WeddingHallData>`<br>`>` | `m_halls` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingPackage` | - | `virtual ~WeddingPackage()` |

### Vftable `0x142da9770` · subobject +0x0 · 1 slots

COL `0x143251d80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140918110` | `WeddingPackage::~WeddingPackage` | yes |

Vftable symbol(s): `??_7WeddingPackage@@6B@`

## WeddingProxy

**class** · size 0x140 (pin) · bases `CPtred` (source) · vftable `0x142da7980` · source `src/ms2/placeholder/weddingproxy.h:66` · status partial

RTTI `WeddingProxy` · TD `0x143a67878` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // weddingproxy.h - PLACEHOLDER for WeddingProxy (RTTI .?AVWeddingProxy@@, 0x140 bytes), the own character's wedding

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `int` | `m_nState` | the wedding progress state |
| +0x28 | `__int64` | `m_n28` | the state's time |
| +0x30 | `__int64` | `m_n30` | the marriage time |
| +0x38 | `Unk_WeddingPartner` | `m_groom` |  |
| +0x88 | `Unk_WeddingPartner` | `m_bride` |  |
| +0xd8 | `CLockCriticalSection` | `m_lock` |  |
| +0x108 | `CStringW` | `m_strMessageW1` |  |
| +0x110 | `CStringW` | `m_strMessageW0` |  |
| +0x118 | `CString` | `m_strMessageA1` |  |
| +0x120 | `CString` | `m_strMessageA0` |  |
| +0x128 | `__int64` | `m_nMeso` |  |
| +0x130 | `Unk_WeddingLogList` | `m_log` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingProxy` | `0x1408feb00` | `virtual ~WeddingProxy()` |

### Vftable `0x142da7980` · subobject +0x0 · 1 slots

COL `0x143251838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140902380` | `WeddingProxy::~WeddingProxy` | yes |

Vftable symbol(s): `??_7WeddingProxy@@6B@`

## WeddingRewardData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142da9780` · source `src/ms2/placeholder/weddingtable.h:19` · status partial

RTTI `WeddingRewardData` · TD `0x143a67a78` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | "type" |
| +0x20 | `__int64` | `m_nRewardExp` | "rewardExp" |
| +0x28 | `int` | `m_nRewardLimit` | "rewardLimit" (1: once a day, 2: once a<br>month) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingRewardData` | `0x140907240` | `virtual`<br>`~WeddingRewardData()` |

### Vftable `0x142da9780` · subobject +0x0 · 1 slots

COL `0x143251e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140918150` | `WeddingRewardData::~WeddingRewardData` | yes |

Vftable symbol(s): `??_7WeddingRewardData@@6B@`

## WeddingRewardItem

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142da9740` · source `src/ms2/placeholder/weddingpackage.h:21` · status partial

RTTI `WeddingRewardItem` · TD `0x143a679d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ItemEntity` | `m_item` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingRewardItem` | `0x140906400` | `virtual`<br>`~WeddingRewardItem()` |

### Vftable `0x142da9740` · subobject +0x0 · 1 slots

COL `0x143251c00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140918190` | `WeddingRewardItem::~WeddingRewardItem` | yes |

Vftable symbol(s): `??_7WeddingRewardItem@@6B@`

## WeddingSkillData

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142da97b0` · source `src/ms2/placeholder/weddingtable.h:62` · status partial

RTTI `WeddingSkillData` · TD `0x143a67af8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nType` | "type" (0 passive, 1 item) |
| +0x20 | `int` | `m_nRequireGrade` | "requireGrade" |
| +0x24 | `int` | `m_nMaxCount` | "maxCount" |
| +0x28 | `unsigned int` | `m_nAdditionalEffectId` | "additionalEffectID" |
| +0x2c | `float` | `m_fStartValue` | "startValue" |
| +0x30 | `float` | `m_fAddValue` | "addValue" |
| +0x38 | `ItemEntity` | `m_item` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingSkillData` | `0x140907980` | `virtual`<br>`~WeddingSkillData()` |

### Vftable `0x142da97b0` · subobject +0x0 · 1 slots

COL `0x143251f80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409181d0` | `WeddingSkillData::~WeddingSkillData` | yes |

Vftable symbol(s): `??_7WeddingSkillData@@6B@`

## WeddingTable

**class** · size 0x60 (pin) · bases `TSingleton<WeddingTable>`, `CValidData<WeddingTable>` (source) · vftable `0x142da97e0` (base subobject) · source `src/ms2/placeholder/weddingtable.h:83` · status partial

RTTI `WeddingTable` · TD `0x143a67b20` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // weddingtable.h - PLACEHOLDER for WeddingTable (RTTI .?AVWeddingTable@@, 0x60 bytes) and its row classes

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`WeddingTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`WeddingTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `std::map<int, MS2Ptr<`<br>`WeddingPackage> >` | `m_packages` | weddingPackage.xml |
| +0x20 | `std::map<int, MS2Ptr<`<br>`WeddingRewardData> >` | `m_rewards` | weddingReward.xml |
| +0x30 | `std::map<int, MS2Ptr<`<br>`WeddingExpData> >` | `m_exps` | weddingExp.xml |
| +0x40 | `std::list<MS2Ptr<`<br>`WeddingMaintenanceData> >` | `m_maintenance` | weddingMaintenance.xml |
| +0x50 | `std::map<int, MS2Ptr<`<br>`WeddingSkillData> >` | `m_skills` | weddingSkill.xml |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~WeddingTable` | `0x140907c90` | `virtual ~WeddingTable()` |

### Vftable `0x142da97e0` · subobject +0x0 · 1 slots

COL `0x143252000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140918210` | `WeddingTable::~WeddingTable` | yes |

### Vftable `0x142da97f0` · subobject +0x8 · 1 slots

COL `0x143252150` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140917d3c` | `WeddingTable::~WeddingTable` | yes |

Vftable symbol(s): `??_7WeddingTable@@6B?$TSingleton@VWeddingTable@@@@@`, `??_7WeddingTable@@6B?$CValidData@VWeddingTable@@@@@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder)

