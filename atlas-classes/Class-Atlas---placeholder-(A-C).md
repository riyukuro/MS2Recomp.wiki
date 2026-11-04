# Recovered placeholders (src/ms2/placeholder) (A - C)

[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder) · 130 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## AdditionalEffectEventCtx

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142d15a48` · source `src/ms2/placeholder/commonstructptred.h:85` · status full

RTTI `AdditionalEffectEventCtx` · TD `0x143a55398` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI AdditionalEffectEventCtx (vftable 0x142d15a48; ctors 0x140267670/0x1402676d0/0x140267750, dtor 0x1402677e0,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_18` |  |
| +0x20 | `__int64` | `m_20` |  |
| +0x28 | `__int64` | `m_28` |  |
| +0x30 | `__int64` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `float` | `m_rate` |  |
| +0x4c | `int` | `m_count` | (1 after Reset) |
| +0x50 | `int` | `m_50` |  |
| +0x54 | `short` | `m_54` |  |
| +0x58 | `int` | `m_58` |  |
| +0x5c | `int` | `m_5c` |  |
| +0x60 | `int` | `m_60` |  |
| +0x68 | `MS2Ptr<CAdditionalEvent>` | `m_event` |  |

### Vftable `0x142d15a48` · subobject +0x0 · 1 slots

COL `0x143228f48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027f9f0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7AdditionalEffectEventCtx@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140267670_additionaleffectcontext.cpp:40`

## ApplyEffect

**class** · size 0x70 (pin) · bases `TSingleton<ApplyEffect>` (source) · vftable `0x142db5b70` · source `src/ms2/placeholder/applyeffect.h:23` · status partial

RTTI `ApplyEffect` · TD `0x143a69438` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // applyeffect.h - PLACEHOLDER for ApplyEffect (RTTI .?AVApplyEffect@@, 0x70 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`ApplyEffect>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `float` | `m_fFogNear` |  |
| +0x0c | `float` | `m_fFogFar` |  |
| +0x10 | `unsigned int` | `m_uiFogColor` |  |
| +0x18 | `efd::SmartPointer<`<br>`MS2OuterGlowMaterialSwapProcessor>` | `m_spOuterGlow` |  |
| +0x20 | `efd::SmartPointer<`<br>`MS2MaterialSwapProcessor>` | `m_spMaterialSwap` |  |
| +0x28 | `ClickMap` | `m_clicks` | processor each click<br>had before the swap |
| +0x58 | `efd::SmartPointer<`<br>`SoftParticlesManager>` | `m_spSoftParticles` |  |
| +0x60 | `EffectMap` | `m_effects` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ApplyEffect` | `0x1409a3810` | `virtual ~ApplyEffect()` |

### Vftable `0x142db5b70` · subobject +0x0 · 1 slots

COL `0x143255f70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409a85b0` | `ApplyEffect::~ApplyEffect` | yes |

Vftable symbol(s): `??_7ApplyEffect@@6B@`

## ASArgList

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/placeholder/asdata.h:85` · status full

flags: assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |

## ASArray

**class** · size 0x40 (scan) · bases `ASObj` (source) · vftable `0x142defc88` · source `src/ms2/placeholder/asobj.h:73` · status partial

RTTI `ASArray` · TD `0x143a6f9d8` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASArray` | `0x1422bbc30` | `virtual ~ASArray()` |

### Vftable `0x142defc88` · subobject +0x0 · 1 slots

COL `0x143264130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc0700` | `ASArray::~ASArray` | yes |

Vftable symbol(s): `??_7ASArray@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiitemdropinfodialog.cpp:126`

## ASBillData

**class** · size 0x50 (pin) · bases `ASObj` (source) · vftable `0x142db6708` · source `src/ms2/placeholder/asbilldata.h:15` · status partial

RTTI `ASBillData` · TD `0x143a694f0` · 1 RTTI vftables, 10 slots · flags: assumed-names, rtti-vftables

> // asbilldata.h - PLACEHOLDER for ASBillData (RTTI .?AVASBillData@@, 0x50 bytes), the C++ side of one row of the merat

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `bool` | `m_b40` |  |
| +0x44 | `int` | `m_n44` | 1 |
| +0x48 | `bool` | `m_b48` |  |
| +0x4c | `int` | `m_n4c` | 0x11 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASBillData` | `0x1409ab8d0` | `virtual ~ASBillData()` |
| 1 | own | `vfunc_1` | `0x1409abd60` | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | `0x1409abd70` | `virtual __int64 vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1409abe30` | `virtual __int64 vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1409abef0` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x1409abf10` | `virtual int vfunc_5()` |
| 6 | own | `vfunc_6` | `0x1409abf50` | `virtual __int64 vfunc_6()` |
| 7 | own | `vfunc_7` | `0x1409abf60` | `virtual __int64 vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1409abf70` | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | `0x1409abf90` | `virtual __int64 vfunc_9()` |

### Vftable `0x142db6708` · subobject +0x0 · 10 slots

COL `0x1432561c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409b0290` | `ASBillData::~ASBillData` | yes |
| 1 | `0x1409abd60` | `ASBillData::vfunc_1` | yes |
| 2 | `0x1409abd70` | `ASBillData::vfunc_2` | yes |
| 3 | `0x1409abe30` | `ASBillData::vfunc_3` | yes |
| 4 | `0x1409abef0` | `ASBillData::vfunc_4` | yes |
| 5 | `0x1409abf10` | `ASBillData::vfunc_5` | yes |
| 6 | `0x1409abf50` | `ASBillData::vfunc_6` | yes |
| 7 | `0x1409abf60` | `ASBillData::vfunc_7` | yes |
| 8 | `0x1409abf70` | `ASBillData::vfunc_8` | yes |
| 9 | `0x1409abf90` | `ASBillData::vfunc_9` | yes |

Vftable symbol(s): `??_7ASBillData@@6B@`

## ASButton

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x14310ce80` · source `src/ms2/placeholder/asbutton.h:11` · status partial

RTTI `ASButton` · TD `0x143a9fea8` · 1 RTTI vftables, 25 slots · flags: assumed-names, no-fields, rtti-vftables

> // asbutton.h - PLACEHOLDER for ASButton (RTTI .?AVASButton@@, vftable 0x1432cee40) and ASCheckBox (RTTI .?AVASCheckBox@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASButton` | `0x1422cde30` | `virtual ~ASButton()` |
| 3 | own | `vfunc_3` | `0x1422c7260` | `#ifndef MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_3(int`<br>`nVisible)` |
| 16 | own | `vfunc_16` | `0x1422c7ec0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1422c7f00` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1422c7f40` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1422c7f80` | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | `0x1422c7fc0` | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | `0x1422c8000` | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x1422c8040` | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | `0x1422c8080` | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(bool`<br>`bInvalidate)` |

### Vftable `0x14310ce80` · subobject +0x0 · 25 slots

COL `0x1432cee40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422ce470` | `ASButton::~ASButton` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASButton@@6B@`

## ASButtonBar

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x143115210` · source `src/ms2/placeholder/asbuttonbar.h:16` · status partial

RTTI `ASButtonBar` · TD `0x143aa0258` · 1 RTTI vftables, 25 slots · flags: assumed-names, no-fields, rtti-vftables

> // asbuttonbar.h - PLACEHOLDER for ASButtonBar (RTTI .?AVASButtonBar@@, an ASUIComponent; ctor 0x1422e2cd0, vftable

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASButtonBar` | `0x1422e2d20` | `virtual ~ASButtonBar()` |
| 16 | own | `vfunc_16` | - | `#ifndef MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(bool`<br>`bRefresh)` |

### Vftable `0x143115210` · subobject +0x0 · 25 slots

COL `0x1432d0148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e4450` | `ASButtonBar::~ASButtonBar` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASButtonBar@@6B@`

## ASButtonGroup

**class** · size 0x80 (pin) · bases `ASEventDispatcher` (source) · vftable `0x1431165f8` · source `src/ms2/placeholder/asbuttongroup.h:14` · status partial

RTTI `ASButtonGroup` · TD `0x143aa0460` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // asbuttongroup.h - PLACEHOLDER for ASButtonGroup (RTTI .?AVASButtonGroup@@, vftable 0x1431165f8 with the scalar

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASButtonGroup` | `0x1422e8970` | `virtual ~ASButtonGroup()` |

### Vftable `0x1431165f8` · subobject +0x0 · 1 slots

COL `0x1432d0af0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e92a0` | `ASButtonGroup::~ASButtonGroup` | yes |

Vftable symbol(s): `??_7ASButtonGroup@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiweddinghallreservationpageschedule.cpp:61`

## ASCheckBox

**class** · size 0x88 (pin) · bases `ASButton` (source) · vftable `0x14310d2b0` · source `src/ms2/placeholder/asbutton.h:55` · status partial

RTTI `ASButton` · TD `0x143a9ff10` · 1 RTTI vftables, 25 slots · flags: assumed-names, no-fields, rtti-vftables

> // asbutton.h - PLACEHOLDER for ASButton (RTTI .?AVASButton@@, vftable 0x1432cee40) and ASCheckBox (RTTI .?AVASCheckBox@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASButton` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASCheckBox` | `0x1422ceb40` | `virtual ~ASCheckBox()` |

### Vftable `0x14310d2b0` · subobject +0x0 · 25 slots

COL `0x1432cf090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422ceb40` | `ASCheckBox::~ASCheckBox` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASCheckBox@@6B@`

## ASCoreList

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x143113210` · source `src/ms2/placeholder/ascorelist.h:19` · status partial

RTTI `ASCoreList` · TD `0x143a9ff88` · 1 RTTI vftables, 26 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASCoreList` | `0x1422dcc70` | `virtual ~ASCoreList()` |
| 23 | own | `vfunc_23` | `0x1422dd090` | `#ifdef MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_23()` |
| 25 | own | `vfunc_25` | `0x1422dcd30` | `virtual void vfunc_25(const`<br>`Scaleform::GFx::Value& data)` |

### Vftable `0x143113210` · subobject +0x0 · 26 slots

COL `0x1432cf980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422de550` | `ASCoreList::~ASCoreList` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422dd090` | `ASCoreList::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422dcd30` | `ASCoreList::vfunc_25` | yes |

Vftable symbol(s): `??_7ASCoreList@@6B@`

## AScript

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142db7e28` · source `src/ms2/placeholder/ascript.h:93` · status partial

RTTI `AScript` · TD `0x143a69518` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // ascript.h - PLACEHOLDER for AScript (RTTI .?AVAScript@@, 64 bytes, base CPtred, vftable 0x142db7e28) and the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `Scaleform::GFx::Value` | `m_value` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AScript` | `0x1422ba860` | `virtual ~AScript()` |

### Vftable `0x142db7e28` · subobject +0x0 · 1 slots

COL `0x143256b80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409bb9a0` | `AScript::~AScript` | yes |

Vftable symbol(s): `??_7AScript@@6B@`

## ASData

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x143109b30` · source `src/ms2/placeholder/asdata.h:34` · status full

RTTI `ASData` · TD `0x143a9fb48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlList<Scaleform::GFx::Value>` | `m_args` |  |

### Vftable `0x143109b30` · subobject +0x0 · 1 slots

COL `0x1432ce478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b9730` | `ASData::~ASData` | - |

Vftable symbol(s): `??_7ASData@@6B@`

## ASDataProvider

**class** · size 0x40 (pin) · bases `ASArray` (source) · vftable `0x142defc98` · source `src/ms2/placeholder/asobj.h:128` · status partial

RTTI `ASDataProvider` · TD `0x143a6f9f8` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

> // ASDataProvider: an ASArray with its own vftable (RTTI ASDataProvider : ASArray : AScript : CPtred), same 0x40 layout.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASArray` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASDataProvider` | `0x1422df070` | `virtual ~ASDataProvider(`<br>`)` |

### Vftable `0x142defc98` · subobject +0x0 · 1 slots

COL `0x1432641b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc0740` | `ASDataProvider::~ASDataProvider` | yes |

Vftable symbol(s): `??_7ASDataProvider@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiitemdropinfodialog.cpp:129`

## ASDialog

**class** · size 0x88 (pin) · bases `ASWindow` (source) · vftable `0x143115e20` · source `src/ms2/placeholder/aswindow.h:23` · status full

RTTI `ASWindow` · TD `0x143a6ef08` · 1 RTTI vftables, 26 slots · 26 recovered slots · flags: assumed-names, no-fields, rtti-vftables

> // aswindow.h - PLACEHOLDER for ASWindow (RTTI .?AVASWindow@@, an ASGameEntity, vftable 0x143115d48) and ASDialog (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASWindow` | 0 | -1 | 0 | 10 | 64 | yes |
| 2 | `ASGameEntity` | 0 | -1 | 0 | 9 | 64 | - |
| 3 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 4 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 5 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 6 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 8 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 9 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 10 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 11 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASDialog` | `0x1422e6430` | `virtual ~ASDialog()` |

### Vftable `0x143115e20` · subobject +0x0 · 26 slots

COL `0x1432d0848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e6460` | `ASDialog::~ASDialog` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422de610` | `ASGameEntity::vfunc_25` | yes |

Vftable symbol(s): `??_7ASDialog@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiadpushlimiteddialog.cpp:57`, `src/ms2/client/ms2/uibeautyshopdialog.cpp:2287`, `src/ms2/client/ms2/uibingoeventdialog.cpp:142`, `src/ms2/client/ms2/uibossrewardpreviewdialog.cpp:32`, `src/ms2/client/ms2/uibuddyeventlistener.cpp:89`, `src/ms2/client/ms2/uicameraeditdialog.cpp:568`, `src/ms2/client/ms2/uicharacterlistdialog.cpp:232`, `src/ms2/client/ms2/uichatemoticondialog.cpp:105`, `src/ms2/client/ms2/uicommon.cpp:1455`, `src/ms2/client/ms2/uicoupleactiondialog.cpp:152`, `src/ms2/client/ms2/uidecoeditdialog.cpp:32`, `src/ms2/client/ms2/uidialog.cpp:79`

## ASDisplayObject

**class** · size 0x80 (pin) · bases `ASEventDispatcher` (source) · vftable `0x14310ad10` · source `src/ms2/placeholder/asdisplayobject.h:73` · status full

RTTI `ASDisplayObject` · TD `0x143a69630` · 1 RTTI vftables, 6 slots · 6 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASDisplayObject` | `0x1422bf810` | `virtual ~ASDisplayObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1422bf8c0` | `virtual void vfunc_1(int`<br>`a1, int a2, int a3, int a4,`<br>`int a5)` |
| 2 | own | `vfunc_2` | `0x1422bf840` | `virtual void vfunc_2(int`<br>`a1, int a2, int a3)` |
| 3 | own | `vfunc_3` | `0x1422bfc60` | `virtual void vfunc_3(int`<br>`nVisible)` |
| 4 | own | `vfunc_4` | `0x1422bfbd0` | `virtual void vfunc_4(`<br>`bool b)` |
| 5 | own | `vfunc_5` | `0x1422c1560` | `virtual ASStage* vfunc_5(`<br>`)` |

### Vftable `0x14310ad10` · subobject +0x0 · 6 slots

COL `0x1432ce898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c19a0` | `ASDisplayObject::~ASDisplayObject` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |

Vftable symbol(s): `??_7ASDisplayObject@@6B@`

## ASDisplayObjectContainer

**class** · size 0x80 (scan) · bases `ASInteractiveObject` (source) · vftable `0x14310bed8` · source `src/ms2/placeholder/asdisplayobject.h:183` · status partial

RTTI `ASDisplayObjectContainer` · TD `0x143a695d0` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASDisplayObjectContainer` | `0x1422c65c0` | `virtual`<br>`~ASDisplayObjectContainer(`<br>`)` |

### Vftable `0x14310bed8` · subobject +0x0 · 6 slots

COL `0x1432cec00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c7070` | `ASDisplayObjectContainer::`<br>`~ASDisplayObjectContainer` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |

Vftable symbol(s): `??_7ASDisplayObjectContainer@@6B@`

## ASDropdownMenu

**class** · size 0x88 (pin) · bases `ASButton` (source) · vftable `0x143113d70` · source `src/ms2/placeholder/ascorelist.h:117` · status partial

RTTI `ASDropdownMenu` · TD `0x143aa0090` · 1 RTTI vftables, 25 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASButton` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASDropdownMenu` | - | `virtual ~ASDropdownMenu()` |

### Vftable `0x143113d70` · subobject +0x0 · 25 slots

COL `0x1432cf9f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e0780` | `ASDropdownMenu::~ASDropdownMenu` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422dfb50` | `ASDropdownMenu::vfunc_23` | - |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASDropdownMenu@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimessenger.cpp:449`, `src/ms2/placeholder/asdropdownmenu.h:12`

## ASEvent

**class** · size 0x40 (pin) · bases `AScript` (source) · vftable `0x143114c90` · source `src/ms2/placeholder/asevent.h:12` · status partial

RTTI `ASEvent` · TD `0x143aa01c0` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // asevent.h - PLACEHOLDER for ASEvent (RTTI .?AVASEvent@@, an AScript wrapping a new flash.events.Event; vftable

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASEvent` | `0x1422e22a0` | `virtual ~ASEvent()` |

### Vftable `0x143114c90` · subobject +0x0 · 1 slots

COL `0x1432cff10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e2bd0` | `ASEvent::~ASEvent` | yes |

Vftable symbol(s): `??_7ASEvent@@6B@`

## ASEventDispatcher

**class** · size 0x80 (pin) · bases `AScript` (source) · vftable `0x14310b510` · source `src/ms2/placeholder/asdisplayobject.h:35` · status full

RTTI `ASEventDispatcher` · TD `0x143a69658` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `ATL::CAtlArray<`<br>`Scaleform::Ptr<`<br>`ASEventHandlerCtx> >` | `m_listeners` | FUN_1422c3600's AS<br>listeners |
| +0x60 | `ATL::CAtlArray<`<br>`Scaleform::Ptr<`<br>`ASEventHandlerCtx> >` | `m_members` | FUN_1422c3180's AS member<br>functions |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASEventDispatcher` | `0x1422c3100` | `virtual`<br>`~ASEventDispatcher()` |

### Vftable `0x14310b510` · subobject +0x0 · 1 slots

COL `0x1432ceab0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c44e0` | `ASEventDispatcher::~ASEventDispatcher` | yes |

Vftable symbol(s): `??_7ASEventDispatcher@@6B@`

## ASEventHandlerCtx

**class** · size 0x40 (scan) · bases `Scaleform::GFx::FunctionHandler` (source) · vftable `0x14310b4f8` · source `src/ms2/placeholder/asdisplayobject.h:20` · status partial

RTTI `ASEventHandlerCtx` · TD `0x143a9fdd8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // ASEventHandlerCtx (RTTI .?AVASEventHandlerCtx@@, 0x40 bytes, base Scaleform::GFx::FunctionHandler): an AS function

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`FunctionHandler` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`FunctionHandler, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `CString` | `m_strType` | event type / member name |
| +0x18 | `Scaleform::GFx::Value` | `m_func` | the AS function object |
| +0x38 | `Callback` | `m_cb` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Call` | `0x1422c3060` | `virtual void Call(const Params&`<br>`params)` |

### Vftable `0x14310b4f8` · subobject +0x0 · 2 slots

COL `0x1432cea10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c4520` | `ASEventHandlerCtx::~ASEventHandlerCtx` | - |
| 1 | `0x1422c3060` | `ASEventHandlerCtx::Call` | yes |

Vftable symbol(s): `??_7ASEventHandlerCtx@@6B@`

## ASFunction

**class** · size 0x48 (pin) · bases `AScript` (source) · vftable `0x14310c638` · source `src/ms2/placeholder/asfunction.h:26` · status partial

RTTI `ASFunction` · TD `0x143a9fe50` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // asfunction.h - PLACEHOLDER for ASFunction (RTTI .?AVASFunction@@, an AScript wrapping an AS function object that

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `Scaleform::Ptr<Scaleform::GFx::`<br>`FunctionHandler>` | `m_spHandler` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASFunction` | `0x1422c85b0` | `virtual ~ASFunction()` |

### Vftable `0x14310c638` · subobject +0x0 · 1 slots

COL `0x1432cec50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c8720` | `ASFunction::~ASFunction` | yes |

Vftable symbol(s): `??_7ASFunction@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/asitemslot.cpp:268`, `src/ms2/client/ms2/uiitemcoloringdialog.cpp:100`, `src/ms2/client/ms2/uiitemexchangescrolldialog.cpp:49`, `src/ms2/client/ms2/uimeratmarketdialog.cpp:277`, `src/ms2/client/ms2/uiminimapentity.cpp:237`, `src/ms2/client/ms2/uiquesteventlistener.cpp:96`, `src/ms2/client/ms2/uiservice.cpp:3142`, `src/ms2/client/ms2/uishopdialog.cpp:470`, `src/ms2/client/ms2/uiugcitemeditdialog.cpp:129`, `src/ms2/client/ms2/uiworldmapdialog.cpp:138`, `src/ms2/client/ms2/uiwritemusicdialog.cpp:265`

## ASFunctionHandlerCtx

**class** · size 0x18 (pin) · bases `Scaleform::GFx::FunctionHandler` (source) · vftable `0x14310c620` · source `src/ms2/placeholder/asfunction.h:13` · status partial

RTTI `ASFunctionHandlerCtx` · TD `0x143a9fe78` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`FunctionHandler` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`FunctionHandler, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Call` | `0x1422c8400` | `virtual void Call(const Params&`<br>`params)` |

### Vftable `0x14310c620` · subobject +0x0 · 2 slots

COL `0x1432cecd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c8760` | `ASFunctionHandlerCtx::~ASFunctionHandlerCtx` | - |
| 1 | `0x1422c8400` | `ASFunctionHandlerCtx::Call` | yes |

Vftable symbol(s): `??_7ASFunctionHandlerCtx@@6B@`

## ASGameEntity

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x1431132f8` · source `src/ms2/placeholder/asgameentity.h:13` · status partial

RTTI `ASGameEntity` · TD `0x143a6ed60` · 1 RTTI vftables, 26 slots · flags: assumed-names, no-fields, rtti-vftables

> // asgameentity.h - PLACEHOLDER for ASGameEntity (RTTI .?AVASGameEntity@@, base ASUIComponent (its ctor calls

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASGameEntity` | `0x1422de5e0` | `virtual ~ASGameEntity()` |
| 3 | own | `vfunc_3` | `0x1422c7260` | `#ifndef`<br>`MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_3(int`<br>`nVisible)` |
| 16 | own | `vfunc_16` | `0x1422c7ec0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1422c7f00` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1422c7f40` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1422c7f80` | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | `0x1422c7fc0` | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | `0x1422c8000` | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x1422c8040` | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | `0x1422c8080` | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(bool`<br>`bRefresh)` |
| 25 | own | `vfunc_25` | `0x1422de610` | `#endif virtual void vfunc_25(`<br>`)` |

### Vftable `0x1431132f8` · subobject +0x0 · 26 slots

COL `0x1432cf9a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422de640` | `ASGameEntity::~ASGameEntity` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422de610` | `ASGameEntity::vfunc_25` | yes |

Vftable symbol(s): `??_7ASGameEntity@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiattendgiftdialog.cpp:191`, `src/ms2/client/ms2/uicameramodehelpdialog.cpp:18`, `src/ms2/client/ms2/uicommunitypopup.cpp:26`, `src/ms2/client/ms2/uidarkstreamscoredialog.cpp:24`, `src/ms2/client/ms2/uihomepassworddialog.cpp:25`, `src/ms2/client/ms2/uipvpguildteamdialog.cpp:97`, `src/ms2/client/ms2/uipvpguildteamresultdialog.cpp:39`, `src/ms2/client/ms2/uipvprankduelresultdialog.cpp:42`, `src/ms2/client/ms2/uipvprankingdialog.cpp:31`, `src/ms2/client/ms2/uipvpresultdialog.cpp:31`, `src/ms2/client/ms2/uipvpteamresultdialog.cpp:40`, `src/ms2/client/ms2/uipvpteamscoredialog.cpp:24`

## ASGaugeControl

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x142db7938` · source `src/ms2/placeholder/asgaugecontrol.h:9` · status partial

RTTI `ASGaugeControl` · TD `0x143a69848` · 1 RTTI vftables, 25 slots · flags: assumed-names, no-fields, rtti-vftables

> // asgaugecontrol.h - PLACEHOLDER for ASGaugeControl (RTTI .?AVASGaugeControl@@, an ASUIComponent, 0x88 bytes): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASGaugeControl` | `0x1409b9f30` | `virtual ~ASGaugeControl(`<br>`)` |

### Vftable `0x142db7938` · subobject +0x0 · 25 slots

COL `0x143256a28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409ba190` | `ASGaugeControl::~ASGaugeControl` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASGaugeControl@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/asgaugecontrol.cpp:20`

## ASIndexEvent

**class** · size 0x40 (pin) · bases `ASEvent` (source) · vftable `0x143114cc0` · source `src/ms2/placeholder/asevent.h:59` · status full

RTTI `ASIndexEvent` · TD `0x143aa0230` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143114cc0` · subobject +0x0 · 1 slots

COL `0x1432d00b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e2c10` | `ASIndexEvent::~ASIndexEvent` | - |

Vftable symbol(s): `??_7ASIndexEvent@@6B@`

## ASInteractiveObject

**class** · size 0x80 (scan) · bases `ASDisplayObject` (source) · vftable `0x143113738` · source `src/ms2/placeholder/asdisplayobject.h:154` · status partial

RTTI `ASInteractiveObject` · TD `0x143a69600` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

> // ASInteractiveObject (RTTI .?AVASInteractiveObject@@, 0x80, vftable 0x143113738: only the dtor is overridden). Recovered

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASInteractiveObject` | `0x1422de6d0` | `virtual`<br>`~ASInteractiveObject(`<br>`)` |

### Vftable `0x143113738` · subobject +0x0 · 6 slots

COL `0x1432cf9d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dee80` | `ASInteractiveObject::~ASInteractiveObject` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |

Vftable symbol(s): `??_7ASInteractiveObject@@6B@`

## ASItemBag

**class** · size 0x88 (pin) · bases `ASTileCacheList` (source) · vftable `0x143111800` · source `src/ms2/placeholder/asmultiselecttilecachelist.h:31` · status full

RTTI `ASTileCacheList` · TD `0x143a7f428` · 1 RTTI vftables, 26 slots · 26 recovered slots · flags: assumed-names, no-fields, rtti-vftables

> // asmultiselecttilecachelist.h - PLACEHOLDER for ASTileCacheList (RTTI .?AVASTileCacheList@@ -> ASTileList), ASItemBag

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASTileCacheList` | 0 | -1 | 0 | 11 | 64 | yes |
| 2 | `ASTileList` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `ASCoreList` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 7 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 8 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 9 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 10 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 11 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 12 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASItemBag` | `0x1422cf7b0` | `virtual ~ASItemBag()` |

### Vftable `0x143111800` · subobject +0x0 · 26 slots

COL `0x1432cf510` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422cfbb0` | `ASItemBag::~ASItemBag` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422dd090` | `ASCoreList::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422cf610` | `ASTileCacheList::vfunc_25` | yes |

Vftable symbol(s): `??_7ASItemBag@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140f7d060_itemsocketsystempagesocketunlock.cpp:134`

## ASItemRendererBase

**class** · size 0x88 (pin) · bases `ASListItemRenderer` (source) · vftable `0x143114810` · source `src/ms2/placeholder/ascorelist.h:105` · status full

RTTI `ASItemRendererBase` · TD `0x143aa0190` · 1 RTTI vftables, 25 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASListItemRenderer` | 0 | -1 | 0 | 10 | 64 | yes |
| 2 | `ASButton` | 0 | -1 | 0 | 9 | 64 | - |
| 3 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 4 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 5 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 6 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 8 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 9 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 10 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 11 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143114810` · subobject +0x0 · 25 slots

COL `0x1432cfe38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e2000` | `ASItemRendererBase::~ASItemRendererBase` | - |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASItemRendererBase@@6B@`

## ASItemSlot

**class** · size 0x98 (pin) · bases `ASUIComponent` (source) · vftable `0x142db7e38` · source `src/ms2/placeholder/asitemslot.h:16` · status partial

RTTI `ASItemSlot` · TD `0x143a69a28` · 1 RTTI vftables, 26 slots · flags: assumed-names, rtti-vftables

> // asitemslot.h - PLACEHOLDER for ASItemSlot (RTTI .?AVASItemSlot@@, 0x98 bytes, base ASUIComponent, vftable 0x142db7e38,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `int` | `m_itemId` |  |
| +0x8c | `int` | `m_rarity` |  |
| +0x90 | `int` | `m_nCount` |  |
| +0x94 | `bool` | `m_bLocked` | shown with the lock icon |
| +0x95 | `bool` | `m_bPreview` | click preview on; the tooltip compares |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASItemSlot` | `0x1409ba410` | `virtual ~ASItemSlot()` |
| 3 | own | `vfunc_3` | `0x1422c7260` | `#ifndef MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_3(int`<br>`nVisible)` |
| 16 | own | `vfunc_16` | `0x1422c7ec0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1422c7f00` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1422c7f40` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1422c7f80` | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | `0x1422c7fc0` | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | `0x1422c8000` | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x1422c8040` | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | `0x1422c8080` | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(bool`<br>`bRefresh)` |
| 25 | own | `vfunc_25` | - | `#endif virtual void vfunc_25(`<br>`Scaleform::GFx::Value**`<br>`ppOut)` |

### Vftable `0x142db7e38` · subobject +0x0 · 26 slots

COL `0x143256ba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409bb920` | `ASItemSlot::~ASItemSlot` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1409ba800` | `ASItemSlot::vfunc_25` | yes |

Vftable symbol(s): `??_7ASItemSlot@@6B@`

## ASLabel

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x143115700` · source `src/ms2/placeholder/aslabel.h:9` · status partial

RTTI `ASLabel` · TD `0x143aa0318` · 1 RTTI vftables, 25 slots · flags: assumed-names, no-fields, rtti-vftables

> // aslabel.h - PLACEHOLDER for ASLabel (RTTI .?AVASLabel@@): the C++ wrapper of a GFx label component (a text clip

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASLabel` | `0x1422e49d0` | `virtual ~ASLabel()` |
| 3 | own | `vfunc_3` | `0x1422c7260` | `#ifndef MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_3(int`<br>`nVisible)` |
| 16 | own | `vfunc_16` | `0x1422c7ec0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1422c7f00` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1422c7f40` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1422c7f80` | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | `0x1422c7fc0` | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | `0x1422c8000` | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x1422c8040` | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | `0x1422c8080` | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(bool`<br>`bInvalidate)` |

### Vftable `0x143115700` · subobject +0x0 · 25 slots

COL `0x1432d04d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e4f90` | `ASLabel::~ASLabel` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASLabel@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uishopdialog.cpp:150`

## ASListEvent

**class** · size 0x40 (pin) · bases `ASEvent` (source) · vftable `0x143114cb0` · source `src/ms2/placeholder/asevent.h:43` · status full

RTTI `ASListEvent` · TD `0x143aa0208` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143114cb0` · subobject +0x0 · 1 slots

COL `0x1432d0028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e2c50` | `ASListEvent::~ASListEvent` | - |

Vftable symbol(s): `??_7ASListEvent@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiadditionalcontroldialog.cpp:57`, `src/ms2/client/ms2/uiselectitemboxdialog.cpp:53`

## ASListItemRenderer

**class** · size 0x88 (pin) · bases `ASButton` (source) · vftable `0x143114740` · source `src/ms2/placeholder/ascorelist.h:89` · status partial

RTTI `ASListItemRenderer` · TD `0x143aa0160` · 1 RTTI vftables, 25 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASButton` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASListItemRenderer` | `0x1422e1ca0` | `virtual`<br>`~ASListItemRenderer()` |

### Vftable `0x143114740` · subobject +0x0 · 25 slots

COL `0x1432cfd68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e2040` | `ASListItemRenderer::~ASListItemRenderer` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASListItemRenderer@@6B@`

## ASLoader

**class** · size 0x90 (pin) · bases `ASDisplayObjectContainer` (source) · vftable `0x143115a90` · source `src/ms2/placeholder/asdisplayobject.h:287` · status partial

RTTI `ASLoader` · TD `0x143aa0388` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x80 | `MS2Ptr<`<br>`ASEventDispatcher>` | `m_spContentLoaderInfo` | the AS LoaderInfo (its<br>"complete" event) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASLoader` | `0x1422e5440` | `virtual ~ASLoader()` |

### Vftable `0x143115a90` · subobject +0x0 · 6 slots

COL `0x1432d06b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e59f0` | `ASLoader::~ASLoader` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |

Vftable symbol(s): `??_7ASLoader@@6B@`

## ASMeratMarketBuyBillData

**class** · size 0x90 (pin) · bases `ASBillData` (source) · vftable `0x142e53710` · source `src/ms2/placeholder/asmeratmarketbuybilldata.h:14` · status partial

RTTI `ASMeratMarketBuyBillData` · TD `0x143a6b920` · 1 RTTI vftables, 10 slots · flags: assumed-names, rtti-vftables

> // asmeratmarketbuybilldata.h - PLACEHOLDER for ASMeratMarketBuyBillData (RTTI .?AVASMeratMarketBuyBillData@@, 0x90 bytes),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASBillData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `int` | `m_n50` |  |
| +0x58 | `unsigned __int64` | `m_n58` |  |
| +0x60 | `MS2Ptr<`<br>`CMeratMarketProduct>` | `m_spProduct` | what the row was built<br>from |
| +0x70 | `bool` | `m_b70` |  |
| +0x74 | `int` | `m_n74` |  |
| +0x78 | `int` | `m_n78` |  |
| +0x80 | `MS2Ptr<`<br>`CMeratMarketPremiumProduct>` | `m_spPremium` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMeratMarketBuyBillData` | `0x140e70310` | `virtual`<br>`~ASMeratMarketBuyBillData(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1409acc30` | `virtual int vfunc_1(`<br>`)` |
| 6 | own | `vfunc_6` | `0x1409accb0` | `virtual __int64`<br>`vfunc_6()` |
| 7 | own | `vfunc_7` | `0x1409acdc0` | `virtual __int64`<br>`vfunc_7()` |
| 9 | own | `vfunc_9` | `0x1409aced0` | `virtual __int64`<br>`vfunc_9()` |

### Vftable `0x142e53710` · subobject +0x0 · 10 slots

COL `0x143279b90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e70410` | `ASMeratMarketBuyBillData::`<br>`~ASMeratMarketBuyBillData` | yes |
| 1 | `0x1409acc30` | `ASMeratMarketBuyBillData::vfunc_1` | yes |
| 2 | `0x1409abd70` | `ASBillData::vfunc_2` | yes |
| 3 | `0x1409abe30` | `ASBillData::vfunc_3` | yes |
| 4 | `0x1409abef0` | `ASBillData::vfunc_4` | yes |
| 5 | `0x1409abf10` | `ASBillData::vfunc_5` | yes |
| 6 | `0x1409accb0` | `ASMeratMarketBuyBillData::vfunc_6` | yes |
| 7 | `0x1409acdc0` | `ASMeratMarketBuyBillData::vfunc_7` | yes |
| 8 | `0x1409abf70` | `ASBillData::vfunc_8` | yes |
| 9 | `0x1409aced0` | `ASMeratMarketBuyBillData::vfunc_9` | yes |

Vftable symbol(s): `??_7ASMeratMarketBuyBillData@@6B@`

## ASMeratMarketHomeProduct

**class** · size 0x60 (pin) · bases `ASMeratMarketLimitedProduct` (source) · vftable `0x142db9370` · source `src/ms2/placeholder/asmeratmarketproduct.h:109` · status partial

RTTI `ASMeratMarketHomeProduct` · TD `0x143a69b38` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

> // RTTI: ASMeratMarketHomeProduct : ASMeratMarketLimitedProduct : ASMeratMarketProductBase : AScript : CPtred;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASMeratMarketLimitedProduct` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `ASMeratMarketProductBase` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1409bfd70` | `virtual bool vfunc_1(MS2Ptr<`<br>`Unk_MeratEquipEntry> spEntry,`<br>`const Unk_MeratViewOpt* pOpt)` |
| 4 | own | `vfunc_4` | `0x1409c00e0` | `virtual bool vfunc_4()` |
| 6 | own | `vfunc_6` | `0x1409c0140` | `virtual void vfunc_6(bool`<br>`bSoldOut)` |
| 7 | own | `vfunc_7` | `0x1409c0170` | `virtual void vfunc_7(MS2Ptr<`<br>`Unk_MeratEquipEntry> spEntry)` |
| 8 | own | `vfunc_8` | `0x1409c0430` | `virtual void vfunc_8(`<br>`Unk_MeratPremium& premium)` |

### Vftable `0x142db9370` · subobject +0x0 · 9 slots

COL `0x143257060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409c1540` | `ASMeratMarketHomeProduct::`<br>`~ASMeratMarketHomeProduct` | - |
| 1 | `0x1409bfd70` | `ASMeratMarketHomeProduct::vfunc_1` | yes |
| 2 | `0x1409be1f0` | `ASMeratMarketLimitedProduct::vfunc_2` | yes |
| 3 | `0x1409bc350` | `ASMeratMarketProductBase::vfunc_3` | yes |
| 4 | `0x1409c00e0` | `ASMeratMarketHomeProduct::vfunc_4` | yes |
| 5 | `0x1409be4a0` | `ASMeratMarketLimitedProduct::vfunc_5` | yes |
| 6 | `0x1409c0140` | `ASMeratMarketHomeProduct::vfunc_6` | yes |
| 7 | `0x1409c0170` | `ASMeratMarketHomeProduct::vfunc_7` | yes |
| 8 | `0x1409c0430` | `ASMeratMarketHomeProduct::vfunc_8` | yes |

Vftable symbol(s): `??_7ASMeratMarketHomeProduct@@6B@`

## ASMeratMarketLimitedProduct

**class** · size 0x60 (pin) · bases `ASMeratMarketProductBase` (source) · vftable `0x142db9320` · source `src/ms2/placeholder/asmeratmarketproduct.h:87` · status partial

RTTI `ASMeratMarketHomeProduct` · TD `0x143a69b00` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

> // RTTI: ASMeratMarketHomeProduct : ASMeratMarketLimitedProduct : ASMeratMarketProductBase : AScript : CPtred;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASMeratMarketProductBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMeratMarketLimitedProduct` | `0x1409bde70` | `virtual`<br>`~ASMeratMarketLimitedProduct(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1409bdea0` | `virtual bool vfunc_1(`<br>`MS2Ptr<`<br>`Unk_MeratEquipEntry>`<br>`spEntry, const`<br>`Unk_MeratViewOpt*`<br>`pOpt)` |
| 2 | own | `vfunc_2` | `0x1409be1f0` | `virtual bool vfunc_2(`<br>`MS2Ptr<`<br>`Unk_MeratEquipEntry>`<br>`spEntry)` |
| 4 | own | `vfunc_4` | `0x1409be390` | `virtual bool vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x1409be4a0` | `virtual bool vfunc_5(`<br>`)` |
| 7 | own | `vfunc_7` | `0x1409be500` | `virtual void vfunc_7(`<br>`MS2Ptr<`<br>`Unk_MeratEquipEntry>`<br>`spEntry)` |
| 8 | own | `vfunc_8` | `0x1409bfc20` | `virtual void vfunc_8(`<br>`Unk_MeratPremium&`<br>`premium)` |

### Vftable `0x142db9320` · subobject +0x0 · 9 slots

COL `0x143256fd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409c1580` | `ASMeratMarketLimitedProduct::`<br>`~ASMeratMarketLimitedProduct` | yes |
| 1 | `0x1409bdea0` | `ASMeratMarketLimitedProduct::vfunc_1` | yes |
| 2 | `0x1409be1f0` | `ASMeratMarketLimitedProduct::vfunc_2` | yes |
| 3 | `0x1409bc350` | `ASMeratMarketProductBase::vfunc_3` | yes |
| 4 | `0x1409be390` | `ASMeratMarketLimitedProduct::vfunc_4` | yes |
| 5 | `0x1409be4a0` | `ASMeratMarketLimitedProduct::vfunc_5` | yes |
| 6 | `0x1409bc450` | `ASMeratMarketProductBase::vfunc_6` | yes |
| 7 | `0x1409be500` | `ASMeratMarketLimitedProduct::vfunc_7` | yes |
| 8 | `0x1409bfc20` | `ASMeratMarketLimitedProduct::vfunc_8` | yes |

Vftable symbol(s): `??_7ASMeratMarketLimitedProduct@@6B@`

## ASMeratMarketProduct

**class** · size 0x60 (pin) · bases `ASMeratMarketProductBase` (source) · vftable `0x142db92e0` · source `src/ms2/placeholder/asmeratmarketproduct.h:73` · status partial

RTTI `ASMeratMarketHomeProduct` · TD `0x143a69ad0` · 1 RTTI vftables, 7 slots · flags: assumed-names, no-fields, rtti-vftables

> // RTTI: ASMeratMarketHomeProduct : ASMeratMarketLimitedProduct : ASMeratMarketProductBase : AScript : CPtred;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASMeratMarketProductBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1409bc8b0` | `virtual bool vfunc_1(MS2Ptr<`<br>`Unk_MeratEquipEntry> spEntry,`<br>`const Unk_MeratViewOpt* pOpt)` |
| 4 | own | `vfunc_4` | `0x1409bd8e0` | `virtual bool vfunc_4()` |

### Vftable `0x142db92e0` · subobject +0x0 · 7 slots

COL `0x143256f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409c15c0` | `ASMeratMarketProduct::~ASMeratMarketProduct` | - |
| 1 | `0x1409bc8b0` | `ASMeratMarketProduct::vfunc_1` | yes |
| 2 | `0x1409bc320` | `ASMeratMarketProductBase::vfunc_2` | yes |
| 3 | `0x1409bc350` | `ASMeratMarketProductBase::vfunc_3` | yes |
| 4 | `0x1409bd8e0` | `ASMeratMarketProduct::vfunc_4` | yes |
| 5 | `0x1409bc440` | `ASMeratMarketProductBase::vfunc_5` | yes |
| 6 | `0x1409bc450` | `ASMeratMarketProductBase::vfunc_6` | yes |

Vftable symbol(s): `??_7ASMeratMarketProduct@@6B@`

## ASMeratMarketProductBase

**class** · size 0x60 (pin) · bases `ASObj` (source) · vftable `0x142db92a0` · source `src/ms2/placeholder/asmeratmarketproduct.h:27` · status partial

RTTI `ASMeratMarketHomeProduct` · TD `0x143a69aa0` · 1 RTTI vftables, 7 slots · flags: assumed-names, rtti-vftables

> // RTTI: ASMeratMarketHomeProduct : ASMeratMarketLimitedProduct : ASMeratMarketProductBase : AScript : CPtred;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_nIndex` |  |
| +0x48 | `MS2Ptr<Unk_MeratBanner>` | `m_spBanner` |  |
| +0x58 | `int` | `m_nProductType` | 0 plain, 1 limited, 2<br>home |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1(MS2Ptr<`<br>`Unk_MeratEquipEntry> spEntry, const`<br>`Unk_MeratViewOpt* pOpt)` |
| 2 | own | `vfunc_2` | - | `virtual bool vfunc_2(MS2Ptr<`<br>`Unk_MeratEquipEntry> spEntry)` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3(MS2Ptr<`<br>`Unk_MeratEquipEntry> spEntry, const`<br>`CString& strBg)` |
| 4 | own | `vfunc_4` | - | `virtual bool vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual bool vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(bool bSoldOut)` |

### Vftable `0x142db92a0` · subobject +0x0 · 7 slots

COL `0x143256eb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409c1600` | `ASMeratMarketProductBase::`<br>`~ASMeratMarketProductBase` | - |
| 1 | `0x1409bc2c0` | `ASMeratMarketProductBase::vfunc_1` | yes |
| 2 | `0x1409bc320` | `ASMeratMarketProductBase::vfunc_2` | yes |
| 3 | `0x1409bc350` | `ASMeratMarketProductBase::vfunc_3` | yes |
| 4 | `0x1409bc430` | `ASMeratMarketProductBase::vfunc_4` | yes |
| 5 | `0x1409bc440` | `ASMeratMarketProductBase::vfunc_5` | yes |
| 6 | `0x1409bc450` | `ASMeratMarketProductBase::vfunc_6` | yes |

Vftable symbol(s): `??_7ASMeratMarketProductBase@@6B@`

## ASMouseCursor

**class** · size 0x90 (pin) · bases `ASGameEntity` (source) · vftable `0x14310d408` · source `src/ms2/placeholder/asmousecursor.h:15` · status partial

RTTI `ASMouseCursor` · TD `0x143a9ff38` · 1 RTTI vftables, 26 slots · flags: assumed-names, rtti-vftables

> // asmousecursor.h - PLACEHOLDER for ASMouseCursor (RTTI .?AVASMouseCursor@@, vftable 0x14310d408, the ASGameEntity slots):

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASGameEntity` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `int` | `m_bDisabled` | set: the AS clip is not used (no AS calls) |
| +0x8c | `int` | `m_nMode` | the cursor mode (0 = none, 1 = AS clip, 2 =<br>system) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMouseCursor` | `0x1422cebf0` | `virtual ~ASMouseCursor()` |

### Vftable `0x14310d408` · subobject +0x0 · 26 slots

COL `0x1432cf158` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422cf020` | `ASMouseCursor::~ASMouseCursor` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422de610` | `ASGameEntity::vfunc_25` | yes |

Vftable symbol(s): `??_7ASMouseCursor@@6B@`

## ASMovieClip

**class** · size 0x80 (pin) · bases `ASSprite` (source) · vftable `0x14310b160` · source `src/ms2/placeholder/asdisplayobject.h:238` · status full

RTTI `ASMovieClip` · TD `0x143a69588` · 1 RTTI vftables, 16 slots · 16 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMovieClip` | `0x1422c2de0` | `virtual ~ASMovieClip()` |
| 6 | own | `vfunc_6` | `0x1422c20a0` | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | `0x1422c20e0` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1422c2120` | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | `0x1422c2160` | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | `0x1422c21a0` | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | `0x1422c21e0` | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | `0x1422c2260` | `virtual void vfunc_12(int`<br>`nFrame)` |
| 13 | own | `vfunc_13` | `0x1422c2220` | `virtual void vfunc_13(const`<br>`CString& strLabel)` |
| 14 | own | `vfunc_14` | `0x1422c22d0` | `virtual void vfunc_14(int`<br>`nFrame)` |
| 15 | own | `vfunc_15` | `0x1422c2290` | `virtual void vfunc_15(const`<br>`CString& strLabel)` |

### Vftable `0x14310b160` · subobject +0x0 · 16 slots

COL `0x1432ce8c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c2de0` | `ASMovieClip::~ASMovieClip` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |

Vftable symbol(s): `??_7ASMovieClip@@6B@`

## ASMovieClipLoader

**class** · size 0x80 (pin) · bases `ASEventDispatcher` (source) · vftable `0x143111c90` · source `src/ms2/placeholder/asmoviecliploader.h:9` · status partial

RTTI `ASMovieClipLoader` · TD `0x143a9fff8` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // asmoviecliploader.h - PLACEHOLDER for ASMovieClipLoader (RTTI .?AVASMovieClipLoader@@, 0x80 bytes, base ASEventDispatcher,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMovieClipLoader` | `0x1422d0040` | `virtual`<br>`~ASMovieClipLoader()` |

### Vftable `0x143111c90` · subobject +0x0 · 1 slots

COL `0x1432cf778` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422d0920` | `ASMovieClipLoader::~ASMovieClipLoader` | yes |

Vftable symbol(s): `??_7ASMovieClipLoader@@6B@`

## ASMultiSelectTileCacheList

**class** · size 0x88 (pin) · bases `ASItemBag` (source) · vftable `0x1431118d8` · source `src/ms2/placeholder/asmultiselecttilecachelist.h:42` · status partial

RTTI `ASMultiSelectTileCacheList` · TD `0x143a7f448` · 1 RTTI vftables, 26 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASItemBag` | 0 | -1 | 0 | 12 | 64 | yes |
| 2 | `ASTileCacheList` | 0 | -1 | 0 | 11 | 64 | - |
| 3 | `ASTileList` | 0 | -1 | 0 | 10 | 64 | - |
| 4 | `ASCoreList` | 0 | -1 | 0 | 9 | 64 | - |
| 5 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 6 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 7 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 8 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 9 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 10 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 11 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 12 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 13 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASMultiSelectTileCacheList` | `0x1422cf8f0` | `virtual`<br>`~ASMultiSelectTileCacheList(`<br>`)` |
| 16 | own | `vfunc_16` | `0x1422c7ec0` | `#ifndef`<br>`MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_16(`<br>`)` |
| 17 | own | `vfunc_17` | `0x1422c7f00` | `virtual void vfunc_17(`<br>`)` |
| 18 | own | `vfunc_18` | `0x1422c7f40` | `virtual void vfunc_18(`<br>`)` |
| 19 | own | `vfunc_19` | `0x1422c7f80` | `virtual void vfunc_19(`<br>`)` |
| 20 | own | `vfunc_20` | `0x1422c7fc0` | `virtual void vfunc_20(`<br>`)` |
| 21 | own | `vfunc_21` | `0x1422c8000` | `virtual void vfunc_21(`<br>`)` |
| 22 | own | `vfunc_22` | `0x1422c8040` | `virtual void vfunc_22(`<br>`)` |
| 23 | own | `vfunc_23` | `0x1422dd090` | `virtual void vfunc_23(`<br>`)` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(`<br>`bool bValidate)` |
| 25 | own | `vfunc_25` | `0x1422cf610` | `virtual void vfunc_25(`<br>`const Scaleform::`<br>`GFx::Value& data)` |

### Vftable `0x1431118d8` · subobject +0x0 · 26 slots

COL `0x1432cf5e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422cfbf0` | `ASMultiSelectTileCacheList::`<br>`~ASMultiSelectTileCacheList` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422dd090` | `ASCoreList::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422cf610` | `ASTileCacheList::vfunc_25` | yes |

Vftable symbol(s): `??_7ASMultiSelectTileCacheList@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140f7d060_itemsocketsystempagesocketunlock.cpp:137`

## ASObj

**class** · size 0x40 (pin) · bases `AScript` (source) · vftable `0x142db7e28` · source `src/ms2/placeholder/asobj.h:12` · status partial

RTTI `ASObj` · flags: assumed-names, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASObj` | - | `virtual ~ASObj()` |

Vftable symbol(s): `??_7ASObj@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uidteventdialog.cpp:57`, `src/ms2/client/ms2/uiitemdropinfodialog.cpp:122`

## ASRadioButton

**class** · size 0x88 (pin) · bases `ASButton` (source) · vftable `0x14310cf50` · source `src/ms2/placeholder/asradiobutton.h:9` · status partial

RTTI `ASRadioButton` · TD `0x143a9fec8` · 1 RTTI vftables, 25 slots · flags: assumed-names, no-fields, rtti-vftables

> // asradiobutton.h - PLACEHOLDER for ASRadioButton (RTTI .?AVASRadioButton@@, an ASButton, vftable 0x14310cf50). NOT an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASButton` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASRadioButton` | `0x1422ce500` | `virtual ~ASRadioButton()` |

### Vftable `0x14310cf50` · subobject +0x0 · 25 slots

COL `0x1432cef00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422ce530` | `ASRadioButton::~ASRadioButton` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASRadioButton@@6B@`

## ASScrollingList

**class** · size 0x88 (pin) · bases `ASCoreList` (source) · vftable `0x143114518` · source `src/ms2/placeholder/ascorelist.h:74` · status partial

RTTI `ASScrollingList` · TD `0x143aa0138` · 1 RTTI vftables, 26 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASCoreList` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASScrollingList` | `0x1422e1770` | `virtual ~ASScrollingList(`<br>`)` |

### Vftable `0x143114518` · subobject +0x0 · 26 slots

COL `0x1432cfc98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e1b60` | `ASScrollingList::~ASScrollingList` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422dd090` | `ASCoreList::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422dcd30` | `ASCoreList::vfunc_25` | yes |

Vftable symbol(s): `??_7ASScrollingList@@6B@`

## ASScrollPanel

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x142db93d8` · source `src/ms2/placeholder/asscrollpanel.h:9` · status partial

RTTI `ASScrollPanel` · TD `0x143a69b68` · 1 RTTI vftables, 25 slots · flags: assumed-names, no-fields, rtti-vftables

> // asscrollpanel.h - PLACEHOLDER for ASScrollPanel (RTTI .?AVASScrollPanel@@, an ASUIComponent, 0x88 bytes; ctor

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASScrollPanel` | - | `virtual ~ASScrollPanel()` |

### Vftable `0x142db93d8` · subobject +0x0 · 25 slots

COL `0x1432570f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409c1be0` | `ASScrollPanel::~ASScrollPanel` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASScrollPanel@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/asitemslot.cpp:556`

## ASSlider

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x14310d1e0` · source `src/ms2/placeholder/asslider.h:11` · status full

RTTI `ASSlider` · TD `0x143a9fef0` · 1 RTTI vftables, 25 slots · 25 recovered slots · flags: assumed-names, no-fields, rtti-vftables

> // asslider.h - PLACEHOLDER for ASSlider (RTTI .?AVASSlider@@, vftable 0x14310d1e0, 25 slots = the ASUIComponent slots,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASSlider` | `0x1422ce5c0` | `virtual ~ASSlider()` |
| 3 | own | `vfunc_3` | `0x1422c7260` | `#ifndef MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_3(int`<br>`nVisible)` |
| 16 | own | `vfunc_16` | `0x1422c7ec0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1422c7f00` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1422c7f40` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1422c7f80` | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | `0x1422c7fc0` | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | `0x1422c8000` | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x1422c8040` | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | `0x1422c8080` | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(bool`<br>`bInvalidate)` |

### Vftable `0x14310d1e0` · subobject +0x0 · 25 slots

COL `0x1432cefc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422cea80` | `ASSlider::~ASSlider` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASSlider@@6B@`

## ASSlot

**class** · size 0x40 (pin) · bases `ASObj` (source) · vftable `0x142db7fe8` · source `src/ms2/placeholder/asslot.h:18` · status partial

RTTI `ASSlot` · TD `0x143a69a80` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // asslot.h - PLACEHOLDER for ASSlot (RTTI .?AVASSlot@@, base ASObj, 0x40 bytes): the AS item slot data object (code in

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASSlot` | - | `virtual ~ASSlot()` |

### Vftable `0x142db7fe8` · subobject +0x0 · 1 slots

COL `0x143256d30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409bb960` | `ASSlot::~ASSlot` | yes |

Vftable symbol(s): `??_7ASSlot@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiattendgiftdialog.cpp:142`

## ASSprite

**class** · size 0x80 (pin) · bases `ASDisplayObjectContainer` (source) · vftable `0x143115c78` · source `src/ms2/placeholder/asdisplayobject.h:225` · status full

RTTI `ASSprite` · TD `0x143a695b0` · 1 RTTI vftables, 6 slots · 16 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASSprite` | `0x1422e5c30` | `virtual ~ASSprite()` |

### Vftable `0x143115c78` · subobject +0x0 · 6 slots

COL `0x1432d0758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e6020` | `ASSprite::~ASSprite` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |

Vftable symbol(s): `??_7ASSprite@@6B@`

## ASStage

**class** · size 0x80 (scan) · bases `ASDisplayObjectContainer` (source) · vftable `0x143111a78` · source `src/ms2/placeholder/asdisplayobject.h:208` · status partial

RTTI `ASStage` · TD `0x143a9ffd8` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

> // ASStage (RTTI .?AVASStage@@, 0x80, vftable 0x143111a78, ctor 0x1422cfcb0): the movie's stage; slot 5 returns itself.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASStage` | `0x1422cfd00` | `virtual ~ASStage()` |
| 5 | own | `vfunc_5` | `0x1422cff80` | `virtual ASStage* vfunc_5()` |

### Vftable `0x143111a78` · subobject +0x0 · 6 slots

COL `0x1432cf6d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422cffb0` | `ASStage::~ASStage` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422cff80` | `ASStage::vfunc_5` | yes |

Vftable symbol(s): `??_7ASStage@@6B@`

## ASStat

**class** · size 0x100 (pin) · bases `ASObj` (source) · vftable `0x142dbf760` · source `src/ms2/placeholder/asstat.h:12` · status partial

RTTI `ASStat` · TD `0x143a69db8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // asstat.h - PLACEHOLDER for ASStat (RTTI .?AVASStat@@, base ASObj, 0x100 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `Scaleform::GFx::Value` | `m_title` |  |
| +0x60 | `Scaleform::GFx::Value` | `m_hidden` |  |
| +0x80 | `Scaleform::GFx::Value` | `m_random` |  |
| +0xa0 | `Scaleform::GFx::Value` | `m_special` |  |
| +0xc0 | `Scaleform::GFx::Value` | `m_compare` |  |
| +0xe0 | `Scaleform::GFx::Value` | `m_essential` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASStat` | - | `virtual ~ASStat() = default` |

### Vftable `0x142dbf760` · subobject +0x0 · 1 slots

COL `0x143257410` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f0890` | `ASStat::~ASStat` | yes |

Vftable symbol(s): `??_7ASStat@@6B@`

## ASTextArea

**class** · size 0x88 (pin) · bases `ASTextInput` (source) · vftable `0x143115388` · source `src/ms2/placeholder/astextarea.h:12` · status partial

RTTI `ASTextArea` · TD `0x143aa02a0` · 1 RTTI vftables, 25 slots · flags: assumed-names, no-fields, rtti-vftables

> // astextarea.h - PLACEHOLDER for ASTextArea (RTTI .?AVASTextArea@@, vftable 0x143115388), the C++ wrapper of a GFx

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASTextInput` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASTextArea` | - | `virtual ~ASTextArea()` |

### Vftable `0x143115388` · subobject +0x0 · 25 slots

COL `0x1432d0298` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e4780` | `ASTextArea::~ASTextArea` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASTextArea@@6B@`

## ASTextEvent

**class** · size 0x40 (pin) · bases `ASEvent` (source) · vftable `0x143114ca0` · source `src/ms2/placeholder/asevent.h:34` · status full

RTTI `ASTextEvent` · TD `0x143aa01e0` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASEvent` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143114ca0` · subobject +0x0 · 1 slots

COL `0x1432cff98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e2c90` | `ASTextEvent::~ASTextEvent` | - |

Vftable symbol(s): `??_7ASTextEvent@@6B@`

## ASTextField

**class** · size 0x80 (pin) · bases `ASInteractiveObject` (source) · vftable `0x14310bab0` · source `src/ms2/placeholder/astextfield.h:14` · status partial

RTTI `ASTextField` · TD `0x143a9fe00` · 1 RTTI vftables, 6 slots · flags: assumed-names, no-fields, rtti-vftables

> // astextfield.h - PLACEHOLDER for ASTextField (RTTI .?AVASTextField@@, vftable 0x14310bab0), the C++ wrapper of a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASTextField` | `0x1422c4c50` | `virtual ~ASTextField()` |

### Vftable `0x14310bab0` · subobject +0x0 · 6 slots

COL `0x1432cead8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c5f40` | `ASTextField::~ASTextField` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |

Vftable symbol(s): `??_7ASTextField@@6B@`

## ASTextInput

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x1431142f8` · source `src/ms2/placeholder/astextinput.h:15` · status partial

RTTI `ASTextInput` · TD `0x143aa00b8` · 1 RTTI vftables, 25 slots · flags: assumed-names, no-fields, rtti-vftables

> // astextinput.h - PLACEHOLDER for ASTextInput (RTTI .?AVASTextInput@@, vftable 0x1431142f8), the C++ wrapper of a CLIK

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASTextInput` | `0x1422e0810` | `virtual ~ASTextInput()` |
| 24 | own | `TI_V` | - | `#ifndef MS2_ASUICOMPONENT_SLOTS`<br>`#define TI_V(n) virtual void`<br>`vfunc_##n(); TI_V(16) TI_V(`<br>`17) TI_V(18) TI_V(19) TI_V(`<br>`20) TI_V(21) TI_V(22) TI_V(`<br>`23) #undef TI_V virtual void`<br>`vfunc_24(` |

### Vftable `0x1431142f8` · subobject +0x0 · 25 slots

COL `0x1432cfac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e15a0` | `ASTextInput::~ASTextInput` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASTextInput@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiugccubepalettedialog.cpp:423`

## ASTileCacheList

**class** · size 0x88 (pin) · bases `ASTileList` (source) · vftable `0x143111728` · source `src/ms2/placeholder/asmultiselecttilecachelist.h:17` · status full

RTTI `ASTileCacheList` · TD `0x143a9ffb0` · 1 RTTI vftables, 26 slots · 26 recovered slots · flags: assumed-names, no-fields, rtti-vftables

> // asmultiselecttilecachelist.h - PLACEHOLDER for ASTileCacheList (RTTI .?AVASTileCacheList@@ -> ASTileList), ASItemBag

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASTileList` | 0 | -1 | 0 | 10 | 64 | yes |
| 2 | `ASCoreList` | 0 | -1 | 0 | 9 | 64 | - |
| 3 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 4 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 5 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 6 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 8 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 9 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 10 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 11 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASTileCacheList` | `0x1422cf5e0` | `virtual ~ASTileCacheList(`<br>`)` |
| 25 | own | `vfunc_25` | `0x1422cf610` | `#ifdef`<br>`MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_25(`<br>`const Scaleform::GFx::`<br>`Value& data)` |

### Vftable `0x143111728` · subobject +0x0 · 26 slots

COL `0x1432cf438` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422cfc30` | `ASTileCacheList::~ASTileCacheList` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422dd090` | `ASCoreList::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422cf610` | `ASTileCacheList::vfunc_25` | yes |

Vftable symbol(s): `??_7ASTileCacheList@@6B@`

## ASTileList

**class** · size 0x88 (pin) · bases `ASCoreList` (source) · vftable `0x143111650` · source `src/ms2/placeholder/astilelist.h:11` · status partial

RTTI `ASTileList` · TD `0x143a9ff60` · 1 RTTI vftables, 26 slots · flags: assumed-names, no-fields, rtti-vftables

> // astilelist.h - PLACEHOLDER for ASTileList (RTTI .?AVASTileList@@ -> ASCoreList -> ASUIComponent), the C++ wrapper of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASCoreList` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASTileList` | `0x1422cf380` | `virtual ~ASTileList()` |

### Vftable `0x143111650` · subobject +0x0 · 26 slots

COL `0x1432cf2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422cfc70` | `ASTileList::~ASTileList` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422dd090` | `ASCoreList::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422dcd30` | `ASCoreList::vfunc_25` | yes |

Vftable symbol(s): `??_7ASTileList@@6B@`

## ASTriggerState

**class** · size 0x88 (pin) · bases `ASUIComponent` (source) · vftable `0x142dbf4c0` · source `src/ms2/placeholder/astriggerstate.h:11` · status full

RTTI `ASTriggerState` · TD `0x143a69d90` · 1 RTTI vftables, 25 slots · 25 recovered slots · flags: assumed-names, no-fields, rtti-vftables

> // astriggerstate.h - PLACEHOLDER for ASTriggerState (RTTI .?AVASTriggerState@@, vftable 0x142dbf4c0, 25 slots), the AS

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | yes |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASTriggerState` | `0x1409f0130` | `virtual ~ASTriggerState(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1422c7260` | `virtual void vfunc_3(int`<br>`nVisible)` |
| 4 | own | `vfunc_4` | `0x1422c7230` | `virtual void vfunc_4(bool`<br>`b)` |
| 16 | own | `vfunc_16` | `0x1422c7ec0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1422c7f00` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1422c7f40` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1422c7f80` | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | `0x1422c7fc0` | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | `0x1422c8000` | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x1422c8040` | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | `0x1422c8080` | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(`<br>`bool bRefresh)` |

### Vftable `0x142dbf4c0` · subobject +0x0 · 25 slots

COL `0x143257348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f0160` | `ASTriggerState::~ASTriggerState` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASTriggerState@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/astriggerstate.cpp:13`

## ASUIComponent

**class** · size 0x88 (pin) · bases `ASMovieClip` (source) · vftable `0x14310c4d8` · source `src/ms2/placeholder/asuicomponent.h:10` · status partial

RTTI `ASUIComponent` · TD `0x143a69870` · 1 RTTI vftables, 25 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 7 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 8 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x80 | `bool` | `m_bTooltip` | the tooltip is registered (RegisterTooltip/7e70) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASUIComponent` | `0x1422c7200` | `virtual ~ASUIComponent()` |
| 3 | own | `vfunc_3` | `0x1422c7260` | `#ifdef`<br>`MS2_ASUICOMPONENT_SLOTS`<br>`virtual void vfunc_3(int`<br>`nVisible)` |
| 4 | own | `vfunc_4` | `0x1422c7230` | `virtual void vfunc_4(bool`<br>`b)` |
| 16 | own | `vfunc_16` | `0x1422c7ec0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1422c7f00` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1422c7f40` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1422c7f80` | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | `0x1422c7fc0` | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | `0x1422c8000` | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x1422c8040` | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | `0x1422c8080` | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1422c80c0` | `virtual void vfunc_24(bool`<br>`bInvalidate)` |

### Vftable `0x14310c4d8` · subobject +0x0 · 25 slots

COL `0x1432cec28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c82a0` | `ASUIComponent::~ASUIComponent` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |

Vftable symbol(s): `??_7ASUIComponent@@6B@`

## ASVideo

**class** · size 0x80 (pin) · bases `ASDisplayObject` (source) · vftable `0x14311a8a0` · source `src/ms2/placeholder/asvideo.h:9` · status partial

RTTI `ASVideo` · TD `0x143aa04b0` · 1 RTTI vftables, 6 slots · flags: assumed-names, no-fields, rtti-vftables

> // asvideo.h - PLACEHOLDER for ASVideo (RTTI .?AVASVideo@@, an ASDisplayObject, vftable 0x14311a8a0), the wrapper of an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASVideo` | `0x1422f7510` | `virtual ~ASVideo()` |

### Vftable `0x14311a8a0` · subobject +0x0 · 6 slots

COL `0x1432d19f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f7770` | `ASVideo::~ASVideo` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |

Vftable symbol(s): `??_7ASVideo@@6B@`

## ASWindow

**class** · size 0x88 (pin) · bases `ASGameEntity` (source) · vftable `0x143115d48` · source `src/ms2/placeholder/aswindow.h:11` · status full

RTTI `ASWindow` · TD `0x143a85278` · 1 RTTI vftables, 26 slots · 26 recovered slots · flags: assumed-names, no-fields, rtti-vftables

> // aswindow.h - PLACEHOLDER for ASWindow (RTTI .?AVASWindow@@, an ASGameEntity, vftable 0x143115d48) and ASDialog (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASGameEntity` | 0 | -1 | 0 | 9 | 64 | yes |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASWindow` | `0x1422e61c0` | `virtual ~ASWindow()` |

### Vftable `0x143115d48` · subobject +0x0 · 26 slots

COL `0x1432d0780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e63a0` | `ASWindow::~ASWindow` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422c7260` | `ASDragSlot::vfunc_3` | yes |
| 4 | `0x1422c7230` | `ASItemSlot::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |
| 6 | `0x1422c20a0` | `ASMovieClip::vfunc_6` | yes |
| 7 | `0x1422c20e0` | `ASMovieClip::vfunc_7` | yes |
| 8 | `0x1422c2120` | `ASMovieClip::vfunc_8` | yes |
| 9 | `0x1422c2160` | `ASMovieClip::vfunc_9` | yes |
| 10 | `0x1422c21a0` | `ASMovieClip::vfunc_10` | yes |
| 11 | `0x1422c21e0` | `ASMovieClip::vfunc_11` | yes |
| 12 | `0x1422c2260` | `ASMovieClip::vfunc_12` | yes |
| 13 | `0x1422c2220` | `ASMovieClip::vfunc_13` | yes |
| 14 | `0x1422c22d0` | `ASMovieClip::vfunc_14` | yes |
| 15 | `0x1422c2290` | `ASMovieClip::vfunc_15` | yes |
| 16 | `0x1422c7ec0` | `ASDragSlot::vfunc_16` | yes |
| 17 | `0x1422c7f00` | `ASDragSlot::vfunc_17` | yes |
| 18 | `0x1422c7f40` | `ASDragSlot::vfunc_18` | yes |
| 19 | `0x1422c7f80` | `ASDragSlot::vfunc_19` | yes |
| 20 | `0x1422c7fc0` | `ASDragSlot::vfunc_20` | yes |
| 21 | `0x1422c8000` | `ASDragSlot::vfunc_21` | yes |
| 22 | `0x1422c8040` | `ASDragSlot::vfunc_22` | yes |
| 23 | `0x1422c8080` | `ASDragSlot::vfunc_23` | yes |
| 24 | `0x1422c80c0` | `ASDragSlot::vfunc_24` | yes |
| 25 | `0x1422de610` | `ASGameEntity::vfunc_25` | yes |

Vftable symbol(s): `??_7ASWindow@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uidialog.cpp:91`, `src/ms2/unnamed/unit_141274d10_uihelpers.cpp:546`

## AttendGiftDataTable

**class** · size 0x18 (pin) · bases `TSingleton<AttendGiftDataTable>` (source) · vftable `0x142cec8c8` · source `src/ms2/placeholder/attendgiftdatatable.h:10` · status partial

RTTI `AttendGiftDataTable` · TD `0x143a53fc0` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // attendgiftdatatable.h - PLACEHOLDER for AttendGiftDataTable (RTTI .?AVAttendGiftDataTable@@, 0x18 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`AttendGiftDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_8[0x18 - 0x8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~AttendGiftDataTable` | - | `virtual`<br>`~AttendGiftDataTable()` |

### Vftable `0x142cec8c8` · subobject +0x0 · 1 slots

COL `0x143225f08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b1680` | `AttendGiftDataTable::~AttendGiftDataTable` | yes |

Vftable symbol(s): `??_7AttendGiftDataTable@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/attendgiftdatagroup.h:95`

## BillBoardInfo

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142d15b30` · source `src/ms2/placeholder/billboardinfo.h:12` · status partial

RTTI `name` · TD `0x143a55670` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // BillBoardInfo: RTTI name; field names inferred from its wire representation.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `unsigned short` | `type` |  |
| - | `bool` | `enabled` |  |
| +0x6c | `Unk_CommonPosition` | `position` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BillBoardInfo` | - | `virtual ~BillBoardInfo() =`<br>`default` |

### Vftable `0x142d15b30` · subobject +0x0 · 1 slots

COL `0x143229748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fa70` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7BillBoardInfo@@6B@`

## BlindManager

**class** · size 0x20 (pin) · bases `TSingleton<BlindManager>` (source) · vftable `0x142dc4928` · source `src/ms2/placeholder/blindmanager.h:12` · status partial

RTTI `BlindManager` · TD `0x143a6a688` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // blindmanager.h - BlindManager (RTTI .?AVBlindManager@@, 0x20 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`BlindManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::vector<BlindList*>` | `m_lists` | six lists, one per blind type |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~BlindManager` | `0x140a24ef0` | `virtual ~BlindManager()` |

### Vftable `0x142dc4928` · subobject +0x0 · 1 slots

COL `0x143258cf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a284e0` | `BlindManager::~BlindManager` | yes |

Vftable symbol(s): `??_7BlindManager@@6B@`

*Nested types:* `BlindEntry`

## CAdBannerManagerCli

**class** · size 0x70 (pin) · bases `CAdBannerManager`, `TSingleton<CAdBannerManagerCli>` (source) · vftable `0x142db0db0` · source `src/ms2/placeholder/cadbannermanagercli.h:12` · status partial

RTTI `CAdBannerManagerCli` · TD `0x143a686c0` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // cadbannermanagercli.h - PLACEHOLDER for CAdBannerManagerCli (RTTI .?AVCAdBannerManagerCli@@, 0x70 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CAdBannerManager` | 8 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CAdBannerManagerCli>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAdBannerManagerCli` | `0x14096b350` | `virtual`<br>`~CAdBannerManagerCli(`<br>`)` |

### Vftable `0x142db0db0` · subobject +0x0 · 1 slots

COL `0x143253c18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14096ba70` | `CAdBannerManagerCli::~CAdBannerManagerCli` | yes |

Vftable symbol(s): `??_7CAdBannerManagerCli@@6B@`

## CAdventureLevelMissionData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142ceae90` · source `src/ms2/placeholder/csadventurelevelmission.h:12` · status full

RTTI `CAdventureLevelMissionData` · TD `0x143a53e08` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // vftable 0x142d8c5c0, one slot: the deleting dtor 0x1407ab500) and CAdventureLevelMissionData (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_progress` |  |
| +0x1c | `bool` | `m_complete` |  |
| +0x20 | `__int64` | `m_20` |  |

### Vftable `0x142ceae90` · subobject +0x0 · 1 slots

COL `0x143225ac0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140195820` | `CAdventureLevelMissionData::`<br>`~CAdventureLevelMissionData` | - |

Vftable symbol(s): `??_7CAdventureLevelMissionData@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/adventureleveltablehelper.h:15`

## CAllianceQuest

**class** · size 0x80 (pin) · bases `CStoryQuest` (source) · vftable `0x142f57698` (base subobject) · source `src/ms2/placeholder/questkinds.h:79` · status full

RTTI `CAllianceQuest` · TD `0x143a945a0` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CStoryQuest` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CQuest` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f57698` · subobject +0x0 · 20 slots

COL `0x1432b1b50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416dd090` | `CAllianceQuest::~CAllianceQuest` | - |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x141810350` | `CAllianceQuest::GetFlag` | - |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x14180f5c0` | `CStoryQuest::FUN_140d73960` | - |
| 5 | `0x14180fa50` | `CStoryQuest::FUN_140d73950` | - |
| 6 | `0x14180fa70` | `CStoryQuest::FUN_140d73970` | - |
| 7 | `0x14180fbb0` | `CStoryQuest::FUN_140d738e0` | - |
| 8 | `0x14180fbe0` | `CStoryQuest::FUN_140d738c0` | - |
| 9 | `0x14180fc30` | `CStoryQuest::FUN_140d738d0` | - |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x1416dd670` | `CAllianceQuest::GetQuestType` | - |
| 16 | `0x141810210` | `CAllianceQuest::DecodeStart` | - |
| 17 | `0x14180f290` | `CStoryQuest::DecodeProgress` | - |
| 18 | `0x1418102b0` | `CAllianceQuest::Complete` | - |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142f57740` · subobject +0x18 · 11 slots

COL `0x1432b1c50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CAllianceQuest@@6BCPtred@@@`, `??_7CAllianceQuest@@6BCQuestCommon@@@`

## CArcadeDataTable

**class** · size 0xe8 (pin) · bases `TSingleton<CArcadeDataTable>`, `CValidData<CArcadeDataTable>` (source) · vftable `0x142f1e588` (base subobject) · source `src/ms2/placeholder/carcadedatatable.h:53` · status full

RTTI `CArcadeDataTable` · TD `0x143a53ef0` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // carcadedatatable.h - PLACEHOLDER for CArcadeDataTable (RTTI .?AVCArcadeDataTable@@, 0xe8 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CArcadeDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CArcadeDataTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `MainMap` | `m_mapMain` |  |
| +0x58 | `RecordMap` | `m_mapRecord` |  |
| +0xa0 | `RewardMap` | `m_mapReward` | (MAX_ROUND slots per arcade) |

### Vftable `0x142f1e588` · subobject +0x0 · 1 slots

COL `0x14329d040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498840` | `CArcadeDataTable::~CArcadeDataTable` | - |

### Vftable `0x142f1e598` · subobject +0x8 · 1 slots

COL `0x14329d190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14149830c` | `CArcadeDataTable::~CArcadeDataTable` | - |

Vftable symbol(s): `??_7CArcadeDataTable@@6B?$TSingleton@VCArcadeDataTable@@@@@`, `??_7CArcadeDataTable@@6B?$CValidData@VCArcadeDataTable@@@@@`

## CArcadeMainData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142cec318` · source `src/ms2/placeholder/carcadedatatable.h:17` · status full

RTTI `CArcadeMainData` · TD `0x143a53f18` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <arcadeGame> row of Table/arcadeGame.xml (RTTI CArcadeMainData, 0x30 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `int` | `m_nSortingOrder` | "sortingOrder" |
| +0x20 | `CStringW` | `m_strArcadeBanner` | "arcadeBanner" |
| +0x28 | `unsigned` | `m_nTargetField` | "targetField" |
| +0x2c | `bool` | `m_bIsEventArcade` | "isEventArcade" |

### Vftable `0x142cec318` · subobject +0x0 · 1 slots

COL `0x143225d08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401a94c0` | `CArcadeMainData::~CArcadeMainData` | - |

Vftable symbol(s): `??_7CArcadeMainData@@6B@`

## CArcadeRewardData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142cec328` · source `src/ms2/placeholder/carcadedatatable.h:33` · status full

RTTI `CArcadeRewardData` · TD `0x143a53f40` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <reward> row of Table/Server/arcadeReward.xml (RTTI CArcadeRewardData, 0x30 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nArcadeId` | the <arcadeGame> "arcadeId" |
| +0x1c | `int` | `m_nRound` | "round" |
| +0x20 | `float` | `m_fExpRate` | "expRate" |
| +0x28 | `__int64` | `m_nMeso` | "meso" |

### Vftable `0x142cec328` · subobject +0x0 · 1 slots

COL `0x143225d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401a9500` | `CArcadeRewardData::~CArcadeRewardData` | - |

Vftable symbol(s): `??_7CArcadeRewardData@@6B@`

## CAsyncImageLoader

**class** · size 0x98 (pin) · bases `CThread`, `TSingleton<CAsyncImageLoader>` (source) · vftable `0x142dc9bf0` (base subobject) · source `src/ms2/placeholder/casyncimageloader.h:162` · status partial

RTTI `CAsyncImageLoader` · TD `0x143a6ae08` · 2 RTTI vftables, 3 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // casyncimageloader.h - PLACEHOLDER for CAsyncImageLoader (RTTI .?AVCAsyncImageLoader@@, 0x98 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CAsyncImageLoader>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `bool` | `m_20` | stop the thread |
| +0x28 | `HANDLE` | `m_28` | event: wakes the thread up for the<br>exit |
| +0x30 | `HANDLE` | `m_30` | semaphore: counts the queued requests |
| +0x38 | `CLockCriticalSection` | `m_38` | guards the three lists |
| +0x68 | `ParamList` | `m_68` | requests not read yet |
| +0x78 | `ParamList` | `m_78` | requests that are read |
| +0x88 | `ParamList` | `m_88` | requests waiting to be bound |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CAsyncImageLoader` | `0x140a58900` | `virtual`<br>`~CAsyncImageLoader()` |
| 1 | own | `vfunc_1` | `0x140a58d70` | `virtual unsigned int`<br>`vfunc_1(void*,`<br>`Unk_140659080&)` |

### Vftable `0x142dc9bf0` · subobject +0x0 · 2 slots

COL `0x14325a168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5ae30` | `CAsyncImageLoader::~CAsyncImageLoader` | yes |
| 1 | `0x140a58d70` | `CAsyncImageLoader::vfunc_1` | yes |

### Vftable `0x142dc9c08` · subobject +0x18 · 1 slots

COL `0x14325a268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5ada0` | `CAsyncImageLoader::~CAsyncImageLoader` | yes |

Vftable symbol(s): `??_7CAsyncImageLoader@@6BCThread@@@`, `??_7CAsyncImageLoader@@6B?$TSingleton@VCAsyncImageLoader@@@@@`

## CBannerUrlGetter

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/placeholder/cbannerurlgetter.h:13` · status full

flags: assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nKind` | UGC download kind (0xcd) |
| - | `CString` | `m_str08` |  |
| +0x10 | `CString` | `m_strUrl` | banner url (the download key) |
| +0x18 | `CString` | `m_strLinkType` | compared with "link" |
| +0x20 | `CString` | `m_strLink` | the link to open |
| +0x28 | `bool` | `m_bReady` | the file is downloaded |
| +0x30 | `CString` | `m_strPath` | the downloaded file |

## CBaseCollision

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142dc1928` · source `src/ms2/placeholder/cbasecollision.h:31` · status full

RTTI `CBaseCollision` · TD `0x143a6a1d8` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

> // cbasecollision.h - CBaseCollision (RTTI .?AVCBaseCollision@@, vftable 0x142dc1928, 8 slots): base of the debug-visible

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `Vector3` | `m_ptPos` |  |
| +0x28 | `Vector3` | `m_ptSize` | (size / half extents) |
| +0x34 | `Vector3` | `m_ptDir` |  |
| +0x40 | `int` | `m_nShape` | shape kind (the hole cylinder stores 4) |
| +0x44 | `NiColorA` | `m_kColor` | wire color (red) |
| +0x54 | `bool` | `m_b54` |  |
| +0x58 | `int` | `m_n58` |  |
| +0x60 | `CStringA` | `m_strName` |  |
| +0x68 | `NiMeshPtr` | `m_spMesh` |  |
| +0x70 | `int` | `m_bBuilt` | vfunc_5 has run |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBaseCollision` | `0x1409fbed0` | `virtual ~CBaseCollision(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1409fbf20` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x1409fbff0` | `virtual void vfunc_2(`<br>`Vector3 ptPos, const`<br>`NiMatrix3& kRot, float`<br>`fScale)` |
| 3 | own | `vfunc_3` | `0x1409fbfa0` | `virtual void vfunc_3(`<br>`Vector3 ptPos, Vector3`<br>`ptDir, float fScale)` |
| 4 | own | `vfunc_4` | `0x1409fc040` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5() =`<br>`0` |
| 6 | own | `vfunc_6` | - | `virtual float vfunc_6() =`<br>`0` |
| 7 | own | `vfunc_7` | `0x1409fc050` | `virtual int vfunc_7(efd:`<br>`:SmartPointer<GameObject>`<br>`spSelf, efd::`<br>`SmartPointer<GameObject>`<br>`spTarget)` |

### Vftable `0x142dc1928` · subobject +0x0 · 8 slots

COL `0x143258040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a009a0` | `CBaseCollision::~CBaseCollision` | yes |
| 1 | `0x1409fbf20` | `CBaseCollision::vfunc_1` | yes |
| 2 | `0x1409fbff0` | `CBaseCollision::vfunc_2` | yes |
| 3 | `0x1409fbfa0` | `CBaseCollision::vfunc_3` | yes |
| 4 | `0x1409fc040` | `CBaseCollision::vfunc_4` | yes |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x1409fc050` | `CBaseCollision::vfunc_7` | yes |

Vftable symbol(s): `??_7CBaseCollision@@6B@`

## CBlackMarketMan

**class** · size 0x128 (pin) · bases `TSingleton<CBlackMarketMan>` (source) · vftable `0x142dc44a8` · source `src/ms2/placeholder/cblackmarketman.h:20` · status partial

RTTI `CBlackMarketMan` · TD `0x143a6a628` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // cblackmarketman.h - PLACEHOLDER for CBlackMarketMan (RTTI .?AVCBlackMarketMan@@, 0x128 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CBlackMarketMan>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `ProductList` | `m_listSearch` | the search result in server<br>order |
| +0x68 | `ProductMap` | `m_mapSearch` | by product id |
| +0xb0 | `ProductMap` | `m_mapOwn` | by product id |
| +0xf8 | `int` | `m_nF8` |  |
| - | `int` | `m_padFC` |  |
| +0x100 | `CMsTime` | `m_tmA` |  |
| +0x110 | `CMsTime` | `m_tmB` |  |
| +0x120 | `int` | `m_nReload` | set when a search page<br>replaces the list |
| - | `int` | `m_pad124` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBlackMarketMan` | `0x140a20590` | `virtual ~CBlackMarketMan(`<br>`)` |

### Vftable `0x142dc44a8` · subobject +0x0 · 1 slots

COL `0x143258bf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a236a0` | `CBlackMarketMan::~CBlackMarketMan` | yes |

Vftable symbol(s): `??_7CBlackMarketMan@@6B@`

## CBlueprintItemData

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d9ff38` · source `src/ms2/placeholder/blueprintitemdata.h:13` · status partial

RTTI `CBlueprintItemData` · TD `0x143a66da8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // blueprintitemdata.h - CBlueprintItemData (RTTI .?AVCBlueprintItemData@@, owner commonfiles\ugcdef.cpp), the blueprint

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_n24` |  |
| +0x28 | `int` | `m_n28` |  |
| +0x30 | `__int64` | `m_n30` |  |
| +0x38 | `int` | `m_n38` |  |
| +0x40 | `__int64` | `m_n40` |  |
| +0x48 | `__int64` | `m_n48` |  |
| +0x50 | `CStringW` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBlueprintItemData` | `0x140892430` | `virtual`<br>`~CBlueprintItemData()` |

### Vftable `0x142d9ff38` · subobject +0x0 · 1 slots

COL `0x14324f7b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140899e90` | `CBlueprintItemData::~CBlueprintItemData` | yes |

Vftable symbol(s): `??_7CBlueprintItemData@@6B@`

## CBossTargetCameraData

**class** · size 0x58 (pin) · bases `CMapCameraData` (source) · vftable `0x142dd5cc0` · source `src/ms2/placeholder/mapcameradata.h:50` · status partial

RTTI `CBossTargetCameraData` · TD `0x143a6a960` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMapCameraData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `float` | `m_distanceOffset` | "distanceOffset" (ctor 500.0) |
| +0x3c | `float` | `m_detachDistance` | "detachDistance" (ctor 800.0) |
| +0x40 | `float` | `m_zoomOut` | "zoomOut" (ctor 2000.0) |
| +0x44 | `float` | `m_viewOffsetZ` | "viewOffsetZ" (ctor 200.0) |
| +0x48 | `float` | `m_lerpSpeedMin` | "lerpSpeedMin" (ctor 0.001) |
| +0x4c | `float` | `m_lerpSpeedMax` | "lerpSpeedMax" (ctor 0.005) |
| +0x50 | `float` | `m_lerpDelayDistanceMin` | "lerpDelayDistanceMin" (ctor<br>1000.0) |
| +0x54 | `float` | `m_lerpDelayDistanceMax` | "lerpDelayDistanceMax" (ctor<br>2000.0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBossTargetCameraData` | - | `virtual`<br>`~CBossTargetCameraData(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x140ae9070` | `virtual void vfunc_1(`<br>`void* pParam)` |

### Vftable `0x142dd5cc0` · subobject +0x0 · 2 slots

COL `0x14325dac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae92f0` | `CBossTargetCameraData::`<br>`~CBossTargetCameraData` | yes |
| 1 | `0x140ae9070` | `CBossTargetCameraData::vfunc_1` | yes |

Vftable symbol(s): `??_7CBossTargetCameraData@@6B@`

## CBoxCollision

**class** · size 0x150 (pin) · bases `CBaseCollision` (source) · vftable `0x142dd4fd8` · source `src/ms2/placeholder/cboxcollision.h:17` · status partial

RTTI `name` · TD `0x143a6c5e0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // cboxcollision.h - CBoxCollision (RTTI name; 0x150 bytes, ctor 0x140ada4c0, vftable 0x142dd4fd8): the oriented-box

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseCollision` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `Vector3` | `m_ptBox` | size: length (x, centred), width,<br>height |
| +0x84 | `Vector3` | `m_ptMin` | local bounds |
| +0x90 | `Vector3` | `m_ptMax` |  |
| +0x9c | `NxBounds3` | `m_kBounds` |  |
| +0xb4 | `NxBox` | `m_kBox` | center, extents, rotation |
| +0xf0 | `NxVec3` | `m_akCorners[8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBoxCollision` | `0x140ada5a0` | `virtual ~CBoxCollision()` |
| 2 | own | `vfunc_2` | `0x140ada910` | `virtual void vfunc_2(`<br>`Vector3 ptPos, const`<br>`NiMatrix3& kRot, float`<br>`fScale)` |
| 3 | own | `vfunc_3` | `0x140ada620` | `virtual void vfunc_3(`<br>`Vector3 ptPos, Vector3`<br>`ptDir, float fScale)` |
| 4 | own | `vfunc_4` | `0x140adab30` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140adae20` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x140adae00` | `virtual float vfunc_6()` |

### Vftable `0x142dd4fd8` · subobject +0x0 · 8 slots

COL `0x14325d598` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140adc070` | `CBoxCollision::~CBoxCollision` | yes |
| 1 | `0x1409fbf20` | `CBaseCollision::vfunc_1` | yes |
| 2 | `0x140ada910` | `CBoxCollision::vfunc_2` | yes |
| 3 | `0x140ada620` | `CBoxCollision::vfunc_3` | yes |
| 4 | `0x140adab30` | `CBoxCollision::vfunc_4` | yes |
| 5 | `0x140adae20` | `CBoxCollision::vfunc_5` | yes |
| 6 | `0x140adae00` | `CBoxCollision::vfunc_6` | yes |
| 7 | `0x1409fc050` | `CBaseCollision::vfunc_7` | yes |

Vftable symbol(s): `??_7CBoxCollision@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/skillcollisionmanager.cpp:65`, `src/ms2/client/ms2/worldservice_4.cpp:210`

## CBreakableObject

**class** · size 0x2c0 (pin) · bases `CPtred`, `CGlobalKeyTextCallback` (source) · vftable `0x142dd5448` (base subobject) · source `src/ms2/placeholder/cbreakableobject.h:26` · status partial

RTTI `CBreakableObject` · TD `0x143a6c688` · 2 RTTI vftables, 8 slots · flags: vtable-base-only, rtti-vftables

> // cbreakableobject.h - CBreakableObject (RTTI .?AVCBreakableObject@@, 0x2c0 bytes, ctor 0x140add560): a breakable or

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CGlobalKeyTextCallback` | 24 | -1 | 0 | 1 | 64 | yes |
| 3 | `NiActorManager::`<br>`CallbackObject` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CString` | `m_strName` |  |
| +0x28 | `egf::EntityPtr` | `m_spEntity` |  |
| +0x30 | `int` | `m_nState` |  |
| +0x38 | `MS2Ptr<CBoxCollision>` | `m_spBox` |  |
| +0x48 | `bool` | `m_bHittable` |  |
| +0x4c | `int` | `m_nHitSound` |  |
| +0x50 | `Timer` | `m_kHitTimer` |  |
| +0x88 | `Timer` | `m_kFadeTimer` |  |
| +0xc0 | `bool` | `m_bShadow` |  |
| +0xc1 | `bool` | `m_bC1` |  |
| +0xc2 | `bool` | `m_bPhysics` |  |
| +0xc4 | `unsigned int` | `m_nTombId` |  |
| +0xc8 | `ATL::CAtlArray<`<br>`CString>` | `m_aReviveAnims` |  |
| +0xe8 | `ATL::CAtlArray<`<br>`CString>` | `m_aRegenAnims` |  |
| +0x108 | `ATL::CAtlArray<`<br>`CString>` | `m_aDamageAnims` |  |
| +0x128 | `efd::utf8string` | `m_strIdleAnim` |  |
| +0x148 | `efd::Point3` | `m_ptPos` |  |
| +0x154 | `efd::Point3` | `m_ptSize` |  |
| +0x160 | `efd::Point3` | `m_ptRot` | (z: the yaw in degrees) |
| +0x16c | `efd::Point3` | `m_ptRotBase` |  |
| +0x178 | `NxActor*` | `m_pActor` |  |
| +0x180 | `int` | `m_bTombStone` |  |
| +0x184 | `int` | `m_n184` |  |
| +0x188 | `int` | `m_bActorDirty` |  |
| +0x18c | `efd::Point3` | `m_ptPosBase` |  |
| +0x198 | `egfPhysX::`<br>`EntityActorDataPtr` | `m_spActorData` |  |
| +0x1a0 | `efd::Point3` | `m_ptMoveDir` |  |
| +0x1ac | `float` | `m_fMoveDelay` |  |
| +0x1b0 | `float` | `m_fSpeed` |  |
| +0x1b4 | `float` | `m_fMoveTime` |  |
| +0x1b8 | `float` | `m_afWait[2]` | the waits at the two<br>ends |
| +0x1c0 | `int` | `m_nMoveMode` | (1 one way, 2 turn<br>back) |
| +0x1c4 | `int` | `m_bHasAnim` |  |
| +0x1c8 | `efd::Point3` | `m_ptVelocity` |  |
| +0x1d4 | `float` | `m_fTimeScale` |  |
| +0x1d8 | `unsigned short` | `m_nGroup` | the PhysX collision<br>group |
| +0x1dc | `int` | `m_n1dc` |  |
| +0x1e0 | `int` | `m_nPhaseStart` |  |
| +0x1e4 | `int` | `m_nPhase` |  |
| +0x1e8 | `int` | `m_nPhaseTime` | (not initialised by the<br>ctor) |
| +0x1ec | `int` | `m_nSyncA` |  |
| +0x1f0 | `int` | `m_nSyncB` |  |
| +0x1f4 | `unsigned int` | `m_nSyncC` |  |
| +0x1f8 | `CString` | `m_strDeadEffect` |  |
| +0x200 | `bool` | `m_bTombEffects` |  |
| +0x208 | `CString` | `m_strIdleEffect` |  |
| +0x210 | `CString` | `m_strRegenEffect` |  |
| +0x218 | `CString` | `m_strDamageEffect` |  |
| +0x220 | `CString` | `m_strReviveEffect` |  |
| +0x228 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_aEffects` | the playing effect ids |
| +0x248 | `bool` | `m_bDetached` |  |
| +0x250 | `Timer` | `m_kDetachTimer` |  |
| +0x288 | `Timer` | `m_kStateTimer` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBreakableObject` | `0x140adda30` | `virtual`<br>`~CBreakableObject()` |
| 1 | own | `vfunc_1` | `0x140ade120` | `virtual int vfunc_1(`<br>`egf::Entity* pEntity,`<br>`int nState)` |
| 2 | own | `EndOfSequence` | `0x140adf920` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |

### Vftable `0x142dd5448` · subobject +0x0 · 2 slots

COL `0x14325d798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae1970` | `CBreakableObject::~CBreakableObject` | yes |
| 1 | `0x140ade120` | `CBreakableObject::vfunc_1` | yes |

### Vftable `0x142dd5460` · subobject +0x18 · 6 slots

COL `0x14325d878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae1960` | `CBreakableObject::~CBreakableObject` | yes |
| 1 | `0x140997f20` | `CGlobalKeyTextCallback::AnimActivated` | yes |
| 2 | `0x140997f40` | `CGlobalKeyTextCallback::AnimDeactivated` | yes |
| 3 | `0x140997f60` | `CGlobalKeyTextCallback::AnimCompleted` | yes |
| 4 | `0x140997f80` | `CGlobalKeyTextCallback::TextKeyEvent` | yes |
| 5 | `0x140adf920` | `CBreakableObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CBreakableObject@@6BCPtred@@@`, `??_7CBreakableObject@@6BCGlobalKeyTextCallback@@@`

## CBufferCryptManager

**class** · size 0x58 (pin) · bases `TSingleton<CBufferCryptManager>` (source) · vftable `0x142cee500` · source `src/ms2/placeholder/cbuffercryptmanager.h:5` · status partial

RTTI `name` · TD `0x143a547a0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CBufferCryptManager: RTTI name; ctor 0x1401cdc50, deleting dtor allocation size 0x58.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CBufferCryptManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `IBufferCrypter*` | `m_crypters[4]` |  |
| +0x28 | `CTableCrypter` | `m_tableCrypter` |  |
| - | `CRearrangeCrypter` | `m_rearrangeCrypter` |  |
| +0x48 | `CXORCrypter` | `m_xorCrypter` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CBufferCryptManager` | - | `virtual`<br>`~CBufferCryptManager()` |

### Vftable `0x142cee500` · subobject +0x0 · 1 slots

COL `0x143226f58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401cdfd0` | `CBufferCryptManager::~CBufferCryptManager` | yes |

Vftable symbol(s): `??_7CBufferCryptManager@@6B@`

## CCacheData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142ceee48` · source `src/ms2/placeholder/ccachedata.h:13` · status partial

RTTI `CCacheData` · TD `0x143a53a08` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // ccachedata.h - PLACEHOLDER for CCacheData (RTTI .?AVCCacheData@@, 0x28 bytes, base CPtred, vftable 0x142ceee48,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `FILETIME` | `m_ftWrite` | last-write time at load |
| +0x20 | `CString` | `m_strPath` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCacheData` | `0x1401d1100` | `virtual ~CCacheData()` |

### Vftable `0x142ceee48` · subobject +0x0 · 1 slots

COL `0x143227140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d2d10` | `CCacheData::~CCacheData` | yes |

Vftable symbol(s): `??_7CCacheData@@6B@`

## CCapExtraData

**class** · size 0x90 (pin) · bases `CItemExtraData` (source) · vftable `0x142d61768` · source `src/ms2/placeholder/citemextradata.h:103` · status partial

RTTI `CCapExtraData` · TD `0x143a5e120` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemExtraData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x58 | `float` | `m_f58` |  |
| +0x5c | `Vector3` | `m_aPt0[1]` |  |
| +0x68 | `Vector3` | `m_aPt1[1]` |  |
| +0x74 | `Vector3` | `m_aPt2[1]` |  |
| +0x80 | `Vector3` | `m_aPt3[1]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(const`<br>`CItemExtraData*)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(const`<br>`CItemExtraData*)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(CItemData*)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(COutputStream&)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(CInputStream&)` |

### Vftable `0x142d61768` · subobject +0x0 · 9 slots

COL `0x14323d2a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14059cf70` | `CCapExtraData::~CCapExtraData` | - |
| 1 | `0x140598f70` | `CItemExtraData::vfunc_1` | yes |
| 2 | `0x14059bda0` | `CCapExtraData::vfunc_2` | yes |
| 3 | `0x14059b7c0` | `CCapExtraData::vfunc_3` | yes |
| 4 | `0x14059b580` | `CCapExtraData::vfunc_4` | yes |
| 5 | `0x14059b8f0` | `CCapExtraData::vfunc_5` | yes |
| 6 | `0x14059ba20` | `CCapExtraData::vfunc_6` | yes |
| 7 | `0x1405992d0` | `CItemExtraData::vfunc_7` | yes |
| 8 | `0x140599340` | `CItemExtraData::vfunc_8` | yes |

Vftable symbol(s): `??_7CCapExtraData@@6B@`

## CCashCallManager

**class** · size 0x8 (pin) · bases `TSingleton<CCashCallManager>` (source) · vftable `0x142dd75f0` · source `src/ms2/placeholder/ccashcallmanager.h:12` · status partial

RTTI `CCashCallManager` · TD `0x143a6ca18` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

> // ccashcallmanager.h - CCashCallManager (RTTI .?AVCCashCallManager@@, 0x8 bytes). NOT an original header (name from the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CCashCallManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCashCallManager` | `0x140b03080` | `virtual`<br>`~CCashCallManager()` |

### Vftable `0x142dd75f0` · subobject +0x0 · 1 slots

COL `0x14325e198` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b047c0` | `CCashCallManager::~CCashCallManager` | yes |

Vftable symbol(s): `??_7CCashCallManager@@6B@`

## CCashMarketMan

**class** · size 0x100 (pin) · bases `TSingleton<CCashMarketMan>` (source) · vftable `0x142dd8990` · source `src/ms2/placeholder/ccashmarketman.h:22` · status partial

RTTI `CCashMarketMan` · TD `0x143a6cc40` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // ccashmarketman.h - PLACEHOLDER for CCashMarketMan (RTTI .?AVCCashMarketMan@@, 0x100 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CCashMarketMan>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nPage` | page of the cash inventory |
| - | `int` | `m_pad_c` |  |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `ATL::CAtlMap<int,`<br>`MS2Ptr<CCashSaleProduct>`<br>`>` | `m_mapSale` | by product id |
| +0x88 | `ATL::CAtlArray<MS2Ptr<`<br>`CCashSaleProduct> >` | `m_aSale` |  |
| +0xa8 | `ATL::CAtlArray<MS2Ptr<`<br>`CCashInventoryProduct> >` | `m_aInv` |  |
| +0xc8 | `bool` | `m_bFlag` |  |
| +0xd0 | `ATL::CRBMap<unsigned`<br>`int, MS2Ptr<`<br>`CMarketBuyLimitHistory> >` | `m_mapLimit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCashMarketMan` | `0x140b05f20` | `virtual ~CCashMarketMan(`<br>`)` |

### Vftable `0x142dd8990` · subobject +0x0 · 1 slots

COL `0x14325e5d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b0a3e0` | `CCashMarketMan::~CCashMarketMan` | yes |

Vftable symbol(s): `??_7CCashMarketMan@@6B@`

## CCCompareItemPacket

**class** · size 0x308 (pin) · bases `CCCreateItemPacket` (source) · vftable `0x142fb7d18` · source `src/ms2/placeholder/cccreateitempacket.h:21` · status full

RTTI `CCCompareItemPacket` · TD `0x143a9a420` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCCreateItemPacket` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x300 | `int` | `compareValue` |  |

### Vftable `0x142fb7d18` · subobject +0x0 · 3 slots

COL `0x1432c27d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401fb6b0` | `CCCompareItemPacket::vfunc_0` | - |
| 1 | `0x1401fb700` | `CCCompareItemPacket::vfunc_1` | - |
| 2 | `0x1401fb620` | `CCCreateItemPacket::vfunc_2` | yes |

Vftable symbol(s): `??_7CCCompareItemPacket@@6B@`

## CCCreateItemPacket

**class** · size 0x300 (pin) · vftable `0x142edfae8` · source `src/ms2/placeholder/cccreateitempacket.h:8` · status partial

RTTI `CCCreateItemPacket` · TD `0x143a86540` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `ATL::CAtlMap<Unk_PacketOptionA,`<br>`Unk_PayloadPtr<BaseOption>>` | `optionsA[5]` |  |
| +0x198 | `ATL::CAtlMap<Unk_PacketOptionB,`<br>`Unk_PayloadPtr<BaseOption>>` | `optionsB[5]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0(COutputStream&)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(void*)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |

### Vftable `0x142edfae8` · subobject +0x0 · 3 slots

COL `0x143290770` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401fac20` | `CCCreateItemPacket::vfunc_0` | yes |
| 1 | `0x1401fb0a0` | `CCCreateItemPacket::vfunc_1` | yes |
| 2 | `0x1401fb620` | `CCCreateItemPacket::vfunc_2` | yes |

Vftable symbol(s): `??_7CCCreateItemPacket@@6B@`

## CCefMS2ClientApp

**class** · size 0x48 (pin) · bases `CefApp`, `CefBrowserProcessHandler`, `CefRenderProcessHandler` (source) · vftable `0x142e1b0f0` (base subobject) · source `src/ms2/placeholder/ccefms2clientapp.h:10` · status partial

RTTI `CCefMS2ClientApp` · TD `0x143a74070` · 4 RTTI vftables, 24 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // ccefms2clientapp.h - PLACEHOLDER for CCefMS2ClientApp (RTTI .?AVCCefMS2ClientApp@@, 0x48 bytes: `new` in

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefApp` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |
| 3 | `CefBrowserProcessHandler` | 16 | -1 | 0 | 1 | 77 | yes |
| 4 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |
| 5 | `CefRenderProcessHandler` | 32 | -1 | 0 | 1 | 77 | yes |
| 6 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x34 | `bool` | `m_bImeRequest` |  |
| +0x35 | `bool` | `m_bEditableFocus` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCefMS2ClientApp` | `0x140cbfea0` | `virtual`<br>`~CCefMS2ClientApp()` |

### Vftable `0x142e1b0f0` · subobject +0x0 · 5 slots

COL `0x14326c368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cc0190` | `CCefMS2ClientApp::`<br>`OnBeforeCommandLineProcessing` | - |
| 1 | `0x140cc1c30` | `CefApp::OnRegisterCustomSchemes` | - |
| 2 | `0x140cc19d0` | `CefApp::GetResourceBundleHandler` | - |
| 3 | `0x140cc1800` | `CCefMS2ClientApp::GetBrowserProcessHandler` | - |
| 4 | `0x140cc1930` | `CCefMS2ClientApp::GetRenderProcessHandler` | - |

### Vftable `0x142e1b120` · subobject +0x10 · 5 slots

COL `0x14326c460` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cc1b60` | `CefBrowserProcessHandler::`<br>`OnContextInitialized` | - |
| 1 | `0x140cc1a90` | `CefBrowserProcessHandler::`<br>`OnBeforeChildProcessLaunch` | - |
| 2 | `0x140cc1c40` | `CefBrowserProcessHandler::`<br>`OnRenderProcessThreadCreated` | - |
| 3 | `0x140cc18f0` | `CefBrowserProcessHandler::GetPrintHandler` | - |
| 4 | `0x140cc1c80` | `CefBrowserProcessHandler::`<br>`OnScheduleMessagePumpWork` | - |

### Vftable `0x142e1b150` · subobject +0x20 · 10 slots

COL `0x14326c488` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cc1c60` | `CefRenderProcessHandler::`<br>`OnRenderThreadCreated` | - |
| 1 | `0x140cc02d0` | `CCefMS2ClientApp::OnWebKitInitialized` | - |
| 2 | `0x140cc1ae0` | `CefRenderProcessHandler::OnBrowserCreated` | - |
| 3 | `0x140cc1b00` | `CefRenderProcessHandler::OnBrowserDestroyed` | - |
| 4 | `0x140cc18b0` | `CefRenderProcessHandler::GetLoadHandler` | - |
| 5 | `0x140cc1b20` | `CefRenderProcessHandler::OnContextCreated` | - |
| 6 | `0x140cc1b70` | `CefRenderProcessHandler::OnContextReleased` | - |
| 7 | `0x140cc1c90` | `CefRenderProcessHandler::OnUncaughtException` | - |
| 8 | `0x140cc03f0` | `CCefMS2ClientApp::OnFocusedNodeChanged` | - |
| 9 | `0x140cc04b0` | `CCefMS2ClientApp::OnProcessMessageReceived` | - |

### Vftable `0x142e1b1a8` · subobject +0x40 · 4 slots

COL `0x14326c4b0` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cc156c` | `CCefMS2ClientApp::AddRef` | - |
| 1 | `0x140cc1ce8` | `CCefMS2ClientApp::Release` | - |
| 2 | `0x140cc1a20` | `CCefMS2ClientApp::HasOneRef` | - |
| 3 | `0x140cc1380` | `CCefMS2ClientApp::~CCefMS2ClientApp` | yes |

Vftable symbol(s): `??_7CCefMS2ClientApp@@6BCefApp@@@`, `??_7CCefMS2ClientApp@@6BCefBrowserProcessHandler@@@`, `??_7CCefMS2ClientApp@@6BCefRenderProcessHandler@@@`, `??_7CCefMS2ClientApp@@6BCefBaseRefCounted@@@`

## CCharacterAbilityManager

**class** · size 0x48 (pin) · bases `TSingleton<CCharacterAbilityManager>` (source) · vftable `0x142e74e08` · source `src/ms2/placeholder/ccharacterabilitymanager.h:17` · status partial

RTTI `CCharacterAbilityManager` · TD `0x143a7dd58` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // ccharacterabilitymanager.h - PLACEHOLDER for CCharacterAbilityManager (RTTI .?AVCCharacterAbilityManager@@, 0x48 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CCharacterAbilityManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlList<unsigned>` | `m_abilities` | learned ability ids |
| +0x38 | `__int64` | `m_nResetTime` |  |
| +0x40 | `int` | `m_nPoints` |  |
| - | `int` | `m_pad_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCharacterAbilityManager` | `0x140f29a90` | `virtual`<br>`~CCharacterAbilityManager(`<br>`)` |

### Vftable `0x142e74e08` · subobject +0x0 · 1 slots

COL `0x14327f278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f2cd70` | `CCharacterAbilityManager::`<br>`~CCharacterAbilityManager` | yes |

Vftable symbol(s): `??_7CCharacterAbilityManager@@6B@`

## CCinematicContent

**class** · size 0xc8 (pin) · bases `CScriptContent` (source) · vftable `0x142d8aeb0` · source `src/ms2/placeholder/cinematiccontent.h:32` · status partial

RTTI `CCinematicContent` · TD `0x143a63558` · 1 RTTI vftables, 7 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // cinematiccontent.h - PLACEHOLDER for CCinematicContent (RTTI .?AVCCinematicContent@@, base CScriptContent : CPtred,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CScriptContent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_buttonSet` |  |
| +0x34 | `int` | `m_questId` |  |
| +0x38 | `int` | `m_openTalkReward` |  |
| - | `int` | `m_pad3c` |  |
| +0x40 | `CStringA` | `m_movie` |  |
| +0x48 | `int` | `m_functionId` |  |
| +0x4c | `int` | `m_redirect` |  |
| +0x50 | `int` | `m_otherNpcTalk` |  |
| +0x54 | `int` | `m_myTalk` |  |
| +0x58 | `CStringA` | `m_leftIllust` |  |
| +0x60 | `CStringA` | `m_rightIllust` |  |
| +0x68 | `CStringA` | `m_speakerIllust` |  |
| +0x70 | `int` | `m_speakerNpc` |  |
| - | `int` | `m_pad74` |  |
| +0x78 | `CStringA` | `m_imagePlate` |  |
| +0x80 | `CStringA` | `m_screenEffectMovie` |  |
| +0x88 | `CStringA` | `m_screenEffectAction` |  |
| +0x90 | `unsigned` | `m_screenEffectValue` |  |
| - | `int` | `m_pad94` |  |
| +0x98 | `Unk_ScriptPtr<`<br>`CCinematicDistractor>` | `m_distractors` |  |
| +0xa8 | `void*` | `m_events0` | CAtlArray (0x20) |
| +0xa8 | `void*` | `m_events8` | CAtlArray (0x20) |
| +0xa8 | `void*` | `m_events10` | CAtlArray (0x20) |
| +0xa8 | `void*` | `m_events18` | CAtlArray (0x20) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCinematicContent` | - | `virtual ~CCinematicContent(`<br>`)` |

### Vftable `0x142d8aeb0` · subobject +0x0 · 7 slots

COL `0x143249b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14078f460` | `CCinematicContent::~CCinematicContent` | yes |
| 1 | `0x14078e3a0` | `CCinematicContent::vfunc_1` | - |
| 2 | `0x14078de70` | `CCinematicContent::vfunc_2` | - |
| 3 | `0x14078e3b0` | `CCinematicContent::vfunc_3` | - |
| 4 | `0x14078e6f0` | `CCinematicContent::vfunc_4` | - |
| 5 | `0x14078ea30` | `CCinematicContent::vfunc_5` | - |
| 6 | `0x14078ead0` | `CCinematicContent::vfunc_6` | - |

Vftable symbol(s): `??_7CCinematicContent@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/scriptcontent.h:73`

## CCItemColoringPacket

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/ccitemcoloringpacket.h:7` · status stub

flags: size-unknown, no-fields

*Nested types:* `ChangeColorItem`, `ChangeColors`

## CCItemExchangeScrollPacket::ExchangeRequest

**class** · size 0x30 (pin) · bases `CPtred` (source) · namespace `CCItemExchangeScrollPacket` · vftable `0x142e7ce50` · source `src/ms2/placeholder/ccitemexchangescrollpacket.h:15` · status partial

RTTI `ExchangeRequest` · TD `0x143a7e2f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_uidScroll` |  |
| +0x20 | `__int64` | `m_uidTarget` |  |
| +0x28 | `int` | `m_nMakeCount` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ExchangeRequest` | `0x140f56690` | `virtual ~ExchangeRequest(`<br>`) = default` |

### Vftable `0x142e7ce50` · subobject +0x0 · 1 slots

COL `0x143280678` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f568a0` | `ExchangeRequest::CCItemExchangeScrollPacket:`<br>`:~CCItemExchangeScrollPacket` | - |

Vftable symbol(s): `??_7ExchangeRequest@CCItemExchangeScrollPacket@@6B@`

## CCItemExchangeScrollPacket::ForceFillIngredient

**class** · size 0x30 (pin) · bases `CPtred` (source) · namespace `CCItemExchangeScrollPacket` · vftable `0x142d6a050` · source `src/ms2/placeholder/ccitemexchangescrollpacket.h:25` · status partial

RTTI `ForceFillIngredient` · TD `0x143a7e340` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_uidScroll` |  |
| +0x20 | `__int64` | `m_uidTarget` |  |
| +0x28 | `int` | `m_nCount` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ForceFillIngredient` | `0x140f566b0` | `virtual`<br>`~ForceFillIngredient(`<br>`) = default` |

### Vftable `0x142e7ce60` · subobject +0x0 · 1 slots

COL `0x1432806f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f568e0` | `ForceFillIngredient::`<br>`CCItemExchangeScrollPacket::`<br>`~CCItemExchangeScrollPacket` | - |

Vftable symbol(s): `??_7ForceFillIngredient@CCItemRemakeOptionPacket@@6B@`, `??_7ForceFillIngredient@CCItemSocketSystemPacket@@6B@`, `??_7ForceFillIngredient@CCItemExchangeScrollPacket@@6B@`

## CCItemRemakeOptionPacket::ApplyOptionBase

**class** · size 0x10 (pin) · namespace `CCItemRemakeOptionPacket` · vftable `0x142d6a030` · source `src/ms2/placeholder/citemremakeoptionpacket.h:79` · status partial

RTTI `ApplyOptionBase` · TD `0x143a5fdb8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `__int64` | `m_uid` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ApplyOptionBase` | `0x1406176c0` | `virtual ~ApplyOptionBase(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1406176e0` | `virtual void vfunc_1(`<br>`COutputStream& out)` |
| 2 | own | `vfunc_2` | `0x140617720` | `virtual void vfunc_2(`<br>`CInPacket& in)` |

### Vftable `0x142d6a030` · subobject +0x0 · 3 slots

COL `0x143240350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061aed0` | `ApplyOptionBase::CCItemRemakeOptionPacket:`<br>`:~CCItemRemakeOptionPacket` | - |
| 1 | `0x1406176e0` | `CCItemRemakeOptionPacket::ApplyOptionBase:`<br>`:vfunc_1` | yes |
| 2 | `0x140617720` | `CCItemRemakeOptionPacket::ApplyOptionBase:`<br>`:vfunc_2` | yes |

Vftable symbol(s): `??_7ApplyOptionBase@CCItemRemakeOptionPacket@@6B@`

## CCItemRemakeOptionPacket::ApplyOptionClient

**class** · size 0x20 (pin) · bases `ApplyOptionBase` (source) · namespace `CCItemRemakeOptionPacket` · vftable `0x142d6a070` · source `src/ms2/placeholder/citemremakeoptionpacket.h:101` · status partial

RTTI `ApplyOptionClient` · TD `0x143a5fe50` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCItemRemakeOptionPacket:`<br>`:ApplyOptionBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `MS2Ptr<CItem>` | `m_item` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ApplyOptionClient` | `0x1406178e0` | `virtual`<br>`~ApplyOptionClient()` |
| 1 | own | `vfunc_1` | `0x140617940` | `virtual void vfunc_1(`<br>`COutputStream& out)` |
| 2 | own | `vfunc_2` | `0x140617970` | `virtual void vfunc_2(`<br>`CInPacket& in)` |

### Vftable `0x142d6a070` · subobject +0x0 · 3 slots

COL `0x143240440` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061af10` | `ApplyOptionClient::CCItemRemakeOptionPacket:`<br>`:~CCItemRemakeOptionPacket` | - |
| 1 | `0x140617940` | `CCItemRemakeOptionPacket::ApplyOptionClient:`<br>`:vfunc_1` | yes |
| 2 | `0x140617970` | `CCItemRemakeOptionPacket::ApplyOptionClient:`<br>`:vfunc_2` | yes |

Vftable symbol(s): `??_7ApplyOptionClient@CCItemRemakeOptionPacket@@6B@`

## CCItemRemakeOptionPacket::ForceFillIngredient

**class** · size 0x18 (pin) · namespace `CCItemRemakeOptionPacket` · vftable `0x142d6a050` · source `src/ms2/placeholder/citemremakeoptionpacket.h:90` · status partial

RTTI `ForceFillIngredient` · TD `0x143a5fe00` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `__int64` | `m_uid` |  |
| +0x10 | `int` | `m_count` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ForceFillIngredient` | `0x1406177b0` | `virtual`<br>`~ForceFillIngredient(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1406177d0` | `virtual void vfunc_1(`<br>`COutputStream& out)` |
| 2 | own | `vfunc_2` | `0x140617820` | `virtual void vfunc_2(`<br>`CInPacket& in)` |

### Vftable `0x142d6a050` · subobject +0x0 · 3 slots

COL `0x1432403c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061b050` | `ForceFillIngredient::`<br>`CCItemRemakeOptionPacket::`<br>`~CCItemRemakeOptionPacket` | - |
| 1 | `0x1406177d0` | `CCItemRemakeOptionPacket::`<br>`ForceFillIngredient::vfunc_1` | yes |
| 2 | `0x140617820` | `CCItemRemakeOptionPacket::`<br>`ForceFillIngredient::vfunc_2` | yes |

Vftable symbol(s): `??_7ForceFillIngredient@CCItemRemakeOptionPacket@@6B@`, `??_7ForceFillIngredient@CCItemSocketSystemPacket@@6B@`, `??_7ForceFillIngredient@CCItemExchangeScrollPacket@@6B@`

## CCItemRemakeOptionPacket::RemakeOption

**class** · size 0x40 (pin) · bases `RemakeOptionBase` (source) · namespace `CCItemRemakeOptionPacket` · vftable `0x142d69ff0` · source `src/ms2/placeholder/citemremakeoptionpacket.h:59` · status partial

RTTI `RemakeOption` · TD `0x143a5fd30` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCItemRemakeOptionPacket:`<br>`:RemakeOptionBase` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `Unk_RemakeOptionList50` | `m_options` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RemakeOption` | `0x140617340` | `virtual ~RemakeOption()` |
| 1 | own | `vfunc_1` | `0x140617380` | `virtual void vfunc_1(`<br>`COutputStream& out)` |
| 2 | own | `vfunc_2` | `0x140617450` | `virtual void vfunc_2(`<br>`CInPacket& in)` |

### Vftable `0x142d69ff0` · subobject +0x0 · 3 slots

COL `0x143240238` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061b090` | `RemakeOption::CCItemRemakeOptionPacket::`<br>`~CCItemRemakeOptionPacket` | - |
| 1 | `0x140617380` | `CCItemRemakeOptionPacket::RemakeOption::`<br>`vfunc_1` | yes |
| 2 | `0x140617450` | `CCItemRemakeOptionPacket::RemakeOption::`<br>`vfunc_2` | yes |

Vftable symbol(s): `??_7RemakeOption@CCItemRemakeOptionPacket@@6B@`, `??_7RemakeOption@CCItemRemakeOptionScrollPacket@@6B@`

## CCItemRemakeOptionPacket::RemakeOptionBase

**class** · size 0x28 (pin) · bases `CPtred` (source) · namespace `CCItemRemakeOptionPacket` · vftable `0x142d69fd0` · source `src/ms2/placeholder/citemremakeoptionpacket.h:48` · status partial

RTTI `RemakeOptionBase` · TD `0x143a5fcf0` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_18` |  |
| - | `__int64` | `m_20` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RemakeOptionBase` | `0x140617200` | `virtual`<br>`~RemakeOptionBase()` |
| 1 | own | `vfunc_1` | `0x140617230` | `virtual void vfunc_1(`<br>`COutputStream& out)` |
| 2 | own | `vfunc_2` | `0x140617280` | `virtual void vfunc_2(`<br>`CInPacket& in)` |

### Vftable `0x142d69fd0` · subobject +0x0 · 3 slots

COL `0x1432401b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061b110` | `RemakeOptionBase::CCItemRemakeOptionPacket:`<br>`:~CCItemRemakeOptionPacket` | - |
| 1 | `0x140617230` | `CCItemRemakeOptionPacket::RemakeOptionBase:`<br>`:vfunc_1` | yes |
| 2 | `0x140617280` | `CCItemRemakeOptionPacket::RemakeOptionBase:`<br>`:vfunc_2` | yes |

Vftable symbol(s): `??_7RemakeOptionBase@CCItemRemakeOptionPacket@@6B@`

## CCItemRemakeOptionPacket::RemakeOptionDebug

**class** · size 0x48 (pin) · bases `RemakeOption` (source) · namespace `CCItemRemakeOptionPacket` · vftable `0x142d6a010` · source `src/ms2/placeholder/citemremakeoptionpacket.h:69` · status partial

RTTI `RemakeOptionDebug` · TD `0x143a5fd70` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCItemRemakeOptionPacket:`<br>`:RemakeOption` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CCItemRemakeOptionPacket:`<br>`:RemakeOptionBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_kind` |  |
| +0x44 | `int` | `m_value` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1406175b0` | `virtual void vfunc_1(`<br>`COutputStream& out)` |
| 2 | own | `vfunc_2` | `0x140617610` | `virtual void vfunc_2(CInPacket&`<br>`in)` |

### Vftable `0x142d6a010` · subobject +0x0 · 3 slots

COL `0x1432402c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061b150` | `RemakeOptionDebug::CCItemRemakeOptionPacket:`<br>`:~CCItemRemakeOptionPacket` | - |
| 1 | `0x1406175b0` | `CCItemRemakeOptionPacket::RemakeOptionDebug:`<br>`:vfunc_1` | yes |
| 2 | `0x140617610` | `CCItemRemakeOptionPacket::RemakeOptionDebug:`<br>`:vfunc_2` | yes |

Vftable symbol(s): `??_7RemakeOptionDebug@CCItemRemakeOptionPacket@@6B@`

## CCItemRemakeOptionScrollPacket::RemakeOption

**class** · size 0x40 (pin) · namespace `CCItemRemakeOptionScrollPacket` · vftable `0x142d69ff0` · source `src/ms2/placeholder/citemremakeoptionpacket.h:116` · status partial

RTTI `RemakeOption` · TD `0x143a5fea0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `__int64` | `m_scrollUid` |  |
| +0x10 | `__int64` | `m_itemUid` |  |
| +0x18 | `__int64` | `m_ingredientUid` |  |
| +0x20 | `Unk_RemakeOptionList50` | `m_options` |  |
| +0x38 | `bool` | `m_bLocked` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RemakeOption` | `0x140617a50` | `virtual ~RemakeOption()` |
| 1 | own | `vfunc_1` | `0x140617a90` | `virtual void vfunc_1(`<br>`COutputStream& out)` |
| 2 | own | `vfunc_2` | `0x140617bb0` | `virtual void vfunc_2(`<br>`CInPacket& in)` |

### Vftable `0x142d6a090` · subobject +0x0 · 3 slots

COL `0x1432404c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061b0d0` | `RemakeOption::CCItemRemakeOptionScrollPacket:`<br>`:~CCItemRemakeOptionScrollPacket` | - |
| 1 | `0x140617a90` | `CCItemRemakeOptionScrollPacket::`<br>`RemakeOption::vfunc_1` | yes |
| 2 | `0x140617bb0` | `CCItemRemakeOptionScrollPacket::`<br>`RemakeOption::vfunc_2` | yes |

Vftable symbol(s): `??_7RemakeOption@CCItemRemakeOptionPacket@@6B@`, `??_7RemakeOption@CCItemRemakeOptionScrollPacket@@6B@`

## CClientHardwareInfo

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d15b40` · source `src/ms2/placeholder/cclienthardwareinfo.h:7` · status partial

RTTI `name` · TD `0x143a55698` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CClientHardwareInfo: RTTI name; layout from ctor 0x14026e470 and accessors.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `CStringW` | `m_hardware` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CClientHardwareInfo` | - | `virtual`<br>`~CClientHardwareInfo() =`<br>`default` |

### Vftable `0x142d15b40` · subobject +0x0 · 1 slots

COL `0x1432297c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fb30` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CClientHardwareInfo@@6B@`

## CCNPlatformProxy

**class** · size 0x80 (pin) · bases `CPlatformProxy` (source) · vftable `0x142da5fd0` · source `src/ms2/placeholder/cplatformproxy.h:150` · status partial

RTTI `CCNPlatformProxy` · TD `0x143a67658` · 1 RTTI vftables, 62 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPlatformProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_28` |  |
| - | `int` | `m_30` |  |
| - | `__int64` | `m_38` |  |
| - | `float` | `m_40` |  |
| - | `int m_44,` | `m_48` |  |
| - | `float` | `m_4c` |  |
| - | `int` | `m_50` |  |
| - | `__int64` | `m_58` |  |
| - | `int` | `m_60` |  |
| - | `__int64` | `m_68` |  |
| - | `int m_70, m_74,` | `m_78` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCNPlatformProxy` | - | `virtual ~CCNPlatformProxy()`<br>`= default` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`CPlatformProxy *p)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`COutputStream &s)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`CInputStream &s)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`COutputStream &s)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`CInPacket &p)` |
| 8 | own | `vfunc_8` | - | `virtual __int64 vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(__int64`<br>`p)` |
| 18 | own | `vfunc_18` | - | `virtual __int64 vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(__int64`<br>`p)` |
| 20 | own | `vfunc_20` | - | `virtual int vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(int p)` |
| 22 | own | `vfunc_22` | - | `virtual int vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(int p)` |
| 24 | own | `vfunc_24` | - | `virtual float vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(float`<br>`p)` |
| 26 | own | `vfunc_26` | - | `virtual int vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27(int p)` |
| 28 | own | `vfunc_28` | - | `virtual __int64 vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29(__int64`<br>`p)` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual int vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(int p)` |
| 33 | own | `vfunc_33` | - | `virtual __int64 vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34(__int64`<br>`p)` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36(int p)` |
| 37 | own | `vfunc_37` | - | `virtual int vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual int vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39(int p)` |
| 58 | own | `vfunc_58` | - | `virtual CString vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(CString`<br>`p)` |
| 60 | own | `vfunc_60` | - | `virtual int vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61(int p)` |

### Vftable `0x142da5fd0` · subobject +0x0 · 62 slots

COL `0x143251160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f29b0` | `CCNPlatformProxy::~CCNPlatformProxy` | yes |
| 1 | `0x1408e7f50` | `CCNPlatformProxy::vfunc_1` | yes |
| 2 | `0x1408e8030` | `CCNPlatformProxy::vfunc_2` | yes |
| 3 | `0x1408e8150` | `CCNPlatformProxy::vfunc_3` | yes |
| 4 | `0x1408e82b0` | `CCNPlatformProxy::vfunc_4` | yes |
| 5 | `0x1408e8410` | `CCNPlatformProxy::vfunc_5` | yes |
| 6 | `0x1408e8490` | `CCNPlatformProxy::vfunc_6` | yes |
| 7 | `0x1408f4660` | `CPlatformProxy::vfunc_7` | yes |
| 8 | `0x1408f37d0` | `CCNPlatformProxy::vfunc_8` | yes |
| 9 | `0x1408f4430` | `CCNPlatformProxy::vfunc_9` | yes |
| 10 | `0x1408f3790` | `CPlatformProxy::vfunc_10` | yes |
| 11 | `0x1408f4410` | `CPlatformProxy::vfunc_11` | yes |
| 12 | `0x1408f35d0` | `CPlatformProxy::vfunc_12` | yes |
| 13 | `0x1408f4280` | `CPlatformProxy::vfunc_13` | yes |
| 14 | `0x1408f3560` | `CPlatformProxy::vfunc_14` | yes |
| 15 | `0x1408f4230` | `CPlatformProxy::vfunc_15` | yes |
| 16 | `0x1408f3830` | `CPlatformProxy::vfunc_16` | yes |
| 17 | `0x1408f44f0` | `CPlatformProxy::vfunc_17` | yes |
| 18 | `0x1408f34f0` | `CCNPlatformProxy::vfunc_18` | yes |
| 19 | `0x1408f4160` | `CCNPlatformProxy::vfunc_19` | yes |
| 20 | `0x1408f33d0` | `CCNPlatformProxy::vfunc_20` | yes |
| 21 | `0x1408f4060` | `CCNPlatformProxy::vfunc_21` | yes |
| 22 | `0x1408f31a0` | `CCNPlatformProxy::vfunc_22` | yes |
| 23 | `0x1408f3d60` | `CCNPlatformProxy::vfunc_23` | yes |
| 24 | `0x1408f32f0` | `CCNPlatformProxy::vfunc_24` | yes |
| 25 | `0x1408f3f60` | `CCNPlatformProxy::vfunc_25` | yes |
| 26 | `0x1408f3a40` | `CCNPlatformProxy::vfunc_26` | yes |
| 27 | `0x1408f40a0` | `CCNPlatformProxy::vfunc_27` | yes |
| 28 | `0x1408f33f0` | `CCNPlatformProxy::vfunc_28` | yes |
| 29 | `0x1408e8560` | `CCNPlatformProxy::vfunc_29` | yes |
| 30 | `0x1408e8590` | `CCNPlatformProxy::vfunc_30` | yes |
| 31 | `0x1408f3a60` | `CCNPlatformProxy::vfunc_31` | yes |
| 32 | `0x1408f40e0` | `CCNPlatformProxy::vfunc_32` | yes |
| 33 | `0x1408f3410` | `CCNPlatformProxy::vfunc_33` | yes |
| 34 | `0x1408e85d0` | `CCNPlatformProxy::vfunc_34` | yes |
| 35 | `0x1408e8600` | `CCNPlatformProxy::vfunc_35` | yes |
| 36 | `0x1408e8640` | `CCNPlatformProxy::vfunc_36` | yes |
| 37 | `0x1408e8660` | `CCNPlatformProxy::vfunc_37` | yes |
| 38 | `0x1408e8680` | `CCNPlatformProxy::vfunc_38` | yes |
| 39 | `0x1408e86a0` | `CCNPlatformProxy::vfunc_39` | yes |
| 40 | `0x1408f2fe0` | `CPlatformProxy::vfunc_40` | yes |
| 41 | `0x1408f3b90` | `CPlatformProxy::vfunc_41` | yes |
| 42 | `0x1408f3090` | `CPlatformProxy::vfunc_42` | yes |
| 43 | `0x1408f3c10` | `CPlatformProxy::vfunc_43` | yes |
| 44 | `0x1408f3110` | `CPlatformProxy::vfunc_44` | yes |
| 45 | `0x1408f3c80` | `CPlatformProxy::vfunc_45` | yes |
| 46 | `0x1408f3130` | `CPlatformProxy::vfunc_46` | yes |
| 47 | `0x1408f3cf0` | `CPlatformProxy::vfunc_47` | yes |
| 48 | `0x1408f3900` | `CPlatformProxy::vfunc_48` | yes |
| 49 | `0x1408f45b0` | `CPlatformProxy::vfunc_49` | yes |
| 50 | `0x1408f32d0` | `CPlatformProxy::vfunc_50` | yes |
| 51 | `0x1408f3f40` | `CPlatformProxy::vfunc_51` | yes |
| 52 | `0x1408f3860` | `CPlatformProxy::vfunc_52` | yes |
| 53 | `0x1408f4520` | `CPlatformProxy::vfunc_53` | yes |
| 54 | `0x1408f3160` | `CPlatformProxy::vfunc_54` | yes |
| 55 | `0x1408f3d20` | `CPlatformProxy::vfunc_55` | yes |
| 56 | `0x1408f3190` | `CPlatformProxy::vfunc_56` | yes |
| 57 | `0x1408f3d50` | `CPlatformProxy::vfunc_57` | yes |
| 58 | `0x1408f3310` | `CCNPlatformProxy::vfunc_58` | yes |
| 59 | `0x1408f3fb0` | `CCNPlatformProxy::vfunc_59` | yes |
| 60 | `0x1408f34b0` | `CCNPlatformProxy::vfunc_60` | yes |
| 61 | `0x1408f4110` | `CCNPlatformProxy::vfunc_61` | yes |

Vftable symbol(s): `??_7CCNPlatformProxy@@6B@`

## CConditionCommon

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d192a8` · source `src/ms2/placeholder/cconditioncommon.h:78` · status partial

RTTI `CConditionDef::CConditionCommon` · TD `0x143a53838` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // A named condition type of the table (RTTI .?AVCConditionDef@CConditionCommon@@, 0x30 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nCount` |  |
| +0x20 | `CConditionCommonData*` | `m_pData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CConditionCommon` | `0x14029f000` | `virtual`<br>`~CConditionCommon()` |
| 1 | own | `vfunc_1` | `0x14029f040` | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | `0x14029f070` | `virtual __int64 vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x14029f090` | `virtual int vfunc_3(`<br>`CConditionCommonData*`<br>`pData)` |
| 4 | own | `vfunc_4` | `0x14029f0d0` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x14029f110` | `virtual int vfunc_5(`<br>`__int64 nValue)` |
| 6 | own | `vfunc_6` | `0x14029f180` | `virtual int vfunc_6(`<br>`__int64 nValue)` |
| 7 | own | `vfunc_7` | `0x14029f1f0` | `virtual int vfunc_7(`<br>`__int64 nValue)` |

### Vftable `0x142d192a8` · subobject +0x0 · 8 slots

COL `0x14322a040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402a5d00` | `CConditionCommon::~CConditionCommon` | yes |
| 1 | `0x14029f040` | `CConditionCommon::vfunc_1` | yes |
| 2 | `0x14029f070` | `CConditionCommon::vfunc_2` | yes |
| 3 | `0x14029f090` | `CConditionCommon::vfunc_3` | yes |
| 4 | `0x14029f0d0` | `CConditionCommon::vfunc_4` | yes |
| 5 | `0x14029f110` | `CConditionCommon::vfunc_5` | yes |
| 6 | `0x14029f180` | `CConditionCommon::vfunc_6` | yes |
| 7 | `0x14029f1f0` | `CConditionCommon::vfunc_7` | yes |

Vftable symbol(s): `??_7CConditionCommon@@6B@`

*Nested types:* `CConditionDef`

## CConditionCommonData

**class** · size 0x130 (pin) · bases `CPtred` (source) · vftable `0x142d19288` · source `src/ms2/placeholder/cconditioncommon.h:54` · status partial

RTTI `CConditionCommonData` · TD `0x143a55b48` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // The condition data of an achievement / quest condition (RTTI, 0x130 bytes, base CPtred, vftable 0x142d19288).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | (0 = no condition) |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `__int64` | `m_nGoal` | count needed to complete |
| +0x28 | `CConditionParam` | `m_code` |  |
| +0xa8 | `CConditionParam` | `m_target` |  |
| +0x128 | `int` | `m_nPartyCount` |  |
| +0x12c | `int` | `m_nGuildPartyCount` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CConditionCommonData` | `0x14029e8e0` | `virtual`<br>`~CConditionCommonData(`<br>`)` |

### Vftable `0x142d19288` · subobject +0x0 · 1 slots

COL `0x143229fc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402a5d40` | `CConditionCommonData::~CConditionCommonData` | yes |

Vftable symbol(s): `??_7CConditionCommonData@@6B@`

## CConditionParam

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142d19278` · source `src/ms2/placeholder/cconditioncommon.h:23` · status partial

RTTI `CConditionParam` · TD `0x143a559d0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // One parameter of a condition ("code" or "target" attribute). RTTI .?AVCConditionParam@@ (0x80 bytes, vftable with the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::bitset<4>` | `m_flags` |  |
| +0x1c | `int` | `m_nMin` |  |
| +0x20 | `int` | `m_nMax` |  |
| +0x28 | `CString` | `m_strText` |  |
| +0x30 | `ATL::CAtlArray<__int64>` | `m_ids` |  |
| +0x50 | `ATL::CAtlArray<Unk_FieldTimeSpan>` | `m_ranges` |  |
| +0x70 | `CConditionDictPtr` | `m_dict` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CConditionParam` | `0x14029e0a0` | `virtual ~CConditionParam(`<br>`)` |

### Vftable `0x142d19278` · subobject +0x0 · 1 slots

COL `0x143229ec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402a5dc0` | `CConditionParam::~CConditionParam` | yes |

Vftable symbol(s): `??_7CConditionParam@@6B@`

## CContentShutdownManager

**class** · size 0x1e0 (pin) · bases `TSingleton<CContentShutdownManager>` (source) · vftable `0x142e1c7d8` · source `src/ms2/placeholder/ccontentshutdownmanager.h:10` · status partial

RTTI `CContentShutdownManager` · TD `0x143a74130` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // ccontentshutdownmanager.h - PLACEHOLDER for CContentShutdownManager (RTTI .?AVCContentShutdownManager@@, 0x1e0 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CContentShutdownManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CContentShutdown` | `m_flags` | (0x1d4 bytes) |
| - | `int` | `m_pad_1dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CContentShutdownManager` | - | `virtual`<br>`~CContentShutdownManager(`<br>`)` |

### Vftable `0x142e1c7d8` · subobject +0x0 · 1 slots

COL `0x14326c6a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cca800` | `CContentShutdownManager::`<br>`~CContentShutdownManager` | yes |

Vftable symbol(s): `??_7CContentShutdownManager@@6B@`

## CCoupleEmotionData

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d20b28` · source `src/ms2/placeholder/ccoupleemotiontable.h:20` · status partial

RTTI `CCoupleEmotionData` · TD `0x143a564c0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <coupleEmotion> row. RTTI CCoupleEmotionData, 0x58 bytes, base CPtred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_nId` | "id" |
| +0x20 | `CString` | `m_strTeleportEffect` | "teleport_effect" |
| +0x28 | `ATL::CRBMap<`<br>`unsigned int, MS2Ptr<`<br>`AnimationData> >` | `m_anis` | low gender \| high<br>gender << 16 -><br>animations |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCoupleEmotionData` | `0x1402c6c90` | `virtual`<br>`~CCoupleEmotionData()` |

### Vftable `0x142d20b28` · subobject +0x0 · 1 slots

COL `0x14322b1f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c9280` | `CCoupleEmotionData::~CCoupleEmotionData` | yes |

Vftable symbol(s): `??_7CCoupleEmotionData@@6B@`

*Nested types:* `AnimationData`

## CCoupleEmotionTable

**class** · size 0x40 (pin) · bases `TSingleton<CCoupleEmotionTable>`, `CValidData<CCoupleEmotionTable>` (source) · vftable `0x142d20b58` (base subobject) · source `src/ms2/placeholder/ccoupleemotiontable.h:56` · status partial

RTTI `CCoupleEmotionTable` · TD `0x143a56490` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // ccoupleemotiontable.h - CCoupleEmotionTable (RTTI .?AVCCoupleEmotionTable@@, 0x40 bytes) and its rows

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CCoupleEmotionTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CCoupleEmotionTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aad160 |
| +0x10 | `ATL::CRBMap<unsigned int, MS2Ptr<`<br>`CCoupleEmotionData> >` | `m_data` | id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCoupleEmotionTable` | `0x1402c6ee0` | `virtual`<br>`~CCoupleEmotionTable(`<br>`)` |

### Vftable `0x142d20b58` · subobject +0x0 · 1 slots

COL `0x14322b2f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c92c0` | `CCoupleEmotionTable::~CCoupleEmotionTable` | yes |

### Vftable `0x142d20b68` · subobject +0x8 · 1 slots

COL `0x14322b448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c91b0` | `CCoupleEmotionTable::~CCoupleEmotionTable` | yes |

Vftable symbol(s): `??_7CCoupleEmotionTable@@6B?$TSingleton@VCCoupleEmotionTable@@@@@`, `??_7CCoupleEmotionTable@@6B?$CValidData@VCCoupleEmotionTable@@@@@`

## CCPetInfoPacket

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/ccpetinfopacket.h:45` · status partial

flags: assumed-names, size-unknown, no-fields

> // CCPetInfoPacket::Info from RTTI; member type names are descriptive placeholders.

*Other unit-local views:* `src/ms2/client/ms2/stateidle.cpp:142`

*Nested types:* `Info`

## CCylinderCollision

**class** · size 0xc8 (pin) · bases `CBaseCollision` (source) · vftable `0x142ea6ff8` · source `src/ms2/placeholder/ccylindercollision.h:7` · status partial

RTTI `name` · TD `0x143a823a8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // ccylindercollision.h - CCylinderCollision (RTTI name; 0xc8 bytes, ctor 0x141083230): the upright cylinder collision

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseCollision` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `NiMeshPtr` | `m_spTopMesh` |  |
| +0x80 | `NiMeshPtr` | `m_spBottomMesh` |  |
| +0x88 | `NiMeshPtr` | `m_spLineMesh` |  |
| +0x90 | `NiMeshPtr` | `m_aspMeshes[4]` |  |
| +0xb0 | `float` | `m_radius` |  |
| +0xb4 | `Vector3` | `m_center` |  |
| +0xc0 | `float` | `m_height` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCylinderCollision` | `0x141083320` | `virtual`<br>`~CCylinderCollision()` |
| 1 | own | `vfunc_1` | `0x1410846a0` | `virtual void vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1410833c0` | `virtual void vfunc_3(`<br>`Vector3 pos, Vector3`<br>`rot, float scale)` |
| 5 | own | `vfunc_5` | `0x1410834d0` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x141083450` | `virtual float vfunc_6(`<br>`)` |

### Vftable `0x142ea6ff8` · subobject +0x0 · 8 slots

COL `0x143287610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141084970` | `CCylinderCollision::~CCylinderCollision` | yes |
| 1 | `0x1410846a0` | `CCylinderCollision::vfunc_1` | yes |
| 2 | `0x1409fbff0` | `CBaseCollision::vfunc_2` | yes |
| 3 | `0x1410833c0` | `CCylinderCollision::vfunc_3` | yes |
| 4 | `0x1409fc040` | `CBaseCollision::vfunc_4` | yes |
| 5 | `0x1410834d0` | `CCylinderCollision::vfunc_5` | yes |
| 6 | `0x141083450` | `CCylinderCollision::vfunc_6` | yes |
| 7 | `0x1409fc050` | `CBaseCollision::vfunc_7` | yes |

Vftable symbol(s): `??_7CCylinderCollision@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:552`, `src/ms2/client/ms2/skillcollisionmanager.cpp:76`, `src/ms2/client/ms2/stateskill.cpp:2655`, `src/ms2/unnamed/unit_141083230_cylindercollision.cpp:19`

## CDailyMission

**class** · size 0x78 (pin) · bases `CQuest` (source) · vftable `0x142e307d8` (base subobject) · source `src/ms2/placeholder/questkinds.h:92` · status partial

RTTI `CDailyMission` · TD `0x143a76520` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CQuest` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDailyMission` | `0x140d72ab0` | `virtual ~CDailyMission()` |

### Vftable `0x142e307d8` · subobject +0x0 · 20 slots

COL `0x1432706c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d73780` | `CDailyMission::~CDailyMission` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x140d73960` | `CQuest::FUN_140d73960` | yes |
| 5 | `0x140d73950` | `CQuest::FUN_140d73950` | yes |
| 6 | `0x140d73970` | `CQuest::FUN_140d73970` | yes |
| 7 | `0x140d738e0` | `CQuest::FUN_140d738e0` | yes |
| 8 | `0x140d738c0` | `CQuest::FUN_140d738c0` | yes |
| 9 | `0x140d738d0` | `CQuest::FUN_140d738d0` | yes |
| 10 | `0x140d72af0` | `CDailyMission::ShowProgress` | - |
| 11 | `0x140d72c20` | `CDailyMission::PlayAcceptSound` | - |
| 12 | `0x140d72c00` | `CDailyMission::PlayProgressSound` | - |
| 13 | `0x140d72c10` | `CDailyMission::PlayRewardSound` | - |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x140d73900` | `CDailyMission::GetQuestType` | - |
| 16 | `0x1416c7960` | `CQuest::DecodeStart` | yes |
| 17 | `0x1416c7a60` | `CQuest::DecodeProgress` | yes |
| 18 | `0x140d72c70` | `CDailyMission::Complete` | - |
| 19 | `0x140d72c30` | `CDailyMission::ShowExpired` | - |

### Vftable `0x142e30880` · subobject +0x18 · 11 slots

COL `0x143270830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CDailyMission@@6BCPtred@@@`, `??_7CDailyMission@@6BCQuestCommon@@@`

## CDebugHelper

**class** · size 0x40 (pin) · bases `TSingleton<CDebugHelper>` (source) · vftable `0x142eb4740` · source `src/ms2/placeholder/cdebughelper.h:12` · status partial

RTTI `CDebugHelper` · TD `0x143a82d60` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // cdebughelper.h - CDebugHelper (RTTI .?AVCDebugHelper@@, vftable at 0x14116bdc0's ctor): TSingleton that draws debug point /

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CDebugHelper>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `NiNode*` | `m_pRoot` |  |
| +0x10 | `ATL::CAtlList<NiMeshPtr>` | `m_meshes` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDebugHelper` | `0x14116be20` | `virtual ~CDebugHelper()` |

### Vftable `0x142eb4740` · subobject +0x0 · 1 slots

COL `0x143288f08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14116d080` | `CDebugHelper::~CDebugHelper` | yes |

Vftable symbol(s): `??_7CDebugHelper@@6B@`

## CDecalExtraData

**class** · size 0x68 (pin) · bases `CItemExtraData` (source) · vftable `0x142d616c8` · source `src/ms2/placeholder/citemextradata.h:77` · status partial

RTTI `CDecalExtraData` · TD `0x143a5e0d0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemExtraData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x58 | `float m_f58, m_f5c, m_f60,` | `m_f64` | the decal block values (scale /<br>offset) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(const`<br>`CItemExtraData*)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(const`<br>`CItemExtraData*)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(CItemData*)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(COutputStream&)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(CInputStream&)` |

### Vftable `0x142d616c8` · subobject +0x0 · 9 slots

COL `0x14323d190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14059cfb0` | `CDecalExtraData::~CDecalExtraData` | - |
| 1 | `0x140598f70` | `CItemExtraData::vfunc_1` | yes |
| 2 | `0x14059a7d0` | `CDecalExtraData::vfunc_2` | yes |
| 3 | `0x14059a620` | `CDecalExtraData::vfunc_3` | yes |
| 4 | `0x14059a480` | `CDecalExtraData::vfunc_4` | yes |
| 5 | `0x14059a6b0` | `CDecalExtraData::vfunc_5` | yes |
| 6 | `0x14059a740` | `CDecalExtraData::vfunc_6` | yes |
| 7 | `0x1405992d0` | `CItemExtraData::vfunc_7` | yes |
| 8 | `0x140599340` | `CItemExtraData::vfunc_8` | yes |

Vftable symbol(s): `??_7CDecalExtraData@@6B@`

## CDetectContext

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142dc1918` · source `src/ms2/placeholder/cdetectcontext.h:32` · status full

RTTI `CDetectContext` · TD `0x143a6a1b0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // cdetectcontext.h - CDetectContext (RTTI .?AVCDetectContext@@, 0x90 bytes, ctor 0x1409fbb80, dtor 0x140a004f0): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `GameObject*` | `m_pOwner` | the searching actor |
| +0x20 | `Unk_DetectRange*` | `m_pRange` |  |
| +0x28 | `efd::Point3` | `m_kPos` | search origin |
| +0x34 | `efd::Point3` | `m_kRight` | side axis (set by the<br>shape) |
| +0x40 | `efd::Point3` | `m_kDir` | forward axis (set by<br>the shape) |
| +0x50 | `ATL::CAtlArray<efd:`<br>`:SmartPointer<`<br>`GameObject> >` | `m_arrTargets` | the hits |
| +0x70 | `int` | `m_nTargetKind` | world query kind |
| +0x74 | `int` | `m_nSortMode` | 0 shuffle, 1/2 lateral,<br>3/4 forward, 5/6 facing |
| +0x78 | `int` | `m_n78` |  |
| +0x7c | `int` | `m_bRideToRider` | a hit mount counts as<br>its rider (put first) |
| +0x80 | `ATL::CAtlMap<`<br>`unsigned int, float>*` | `m_pExclude` | object ids to skip |
| +0x88 | `int` | `m_bUseAllAnchors` | test every anchor box<br>(GameObject::vfunc_28) |

### Vftable `0x142dc1918` · subobject +0x0 · 1 slots

COL `0x143257fc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a009e0` | `CDetectContext::~CDetectContext` | - |

Vftable symbol(s): `??_7CDetectContext@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:533`

## CDirWatcher

**class** · size 0x28 (pin) · bases `CThread`, `TSingleton<CDirWatcher>` (source) · vftable `0x142ceee68` (base subobject) · source `src/ms2/placeholder/cdirwatcher.h:22` · status partial

RTTI `CDirWatcher` · TD `0x143a548a0` · 2 RTTI vftables, 3 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // cdirwatcher.h - PLACEHOLDER for CDirWatcher (RTTI .?AVCDirWatcher@@, 0x28 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CDirWatcher>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_20[0x28 - 0x20]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDirWatcher` | - | `virtual ~CDirWatcher()` |

### Vftable `0x142ceee68` · subobject +0x0 · 2 slots

COL `0x143227168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d2d50` | `CDirWatcher::~CDirWatcher` | yes |
| 1 | `0x1401d19b0` | `CDirWatcher::vfunc_1` | - |

### Vftable `0x142ceee80` · subobject +0x18 · 1 slots

COL `0x143227218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d2cbc` | `CDirWatcher::~CDirWatcher` | yes |

Vftable symbol(s): `??_7CDirWatcher@@6BCThread@@@`, `??_7CDirWatcher@@6B?$TSingleton@VCDirWatcher@@@@@`

*Other unit-local views:* `src/ms2/commonfiles/cachedata.cpp:51`

## CDrawDebugString

**class** · size 0x168 (pin) · bases `NiVisualTrackerBase` (source) · vftable `0x142eb85a8` · source `src/ms2/placeholder/cdrawdebugstring.h:15` · status partial

RTTI `CDrawDebugString` · TD `0x143a830d8` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

> // cdrawdebugstring.h - CDrawDebugString (RTTI .?AVCDrawDebugString@@): one line of text of the in-game debug overlay

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiVisualTrackerBase` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `NiVisualTrackerBase::`<br>`ScreenText*` | `m_pText` |  |
| +0x148 | `NiVisualTrackerBase::`<br>`ScreenText*` | `m_pShadow` | (drawn one pixel down-right<br>in black) |
| +0x150 | `CString` | `m_strLabel` |  |
| +0x15c | `NiPoint3` | `m_kPoint` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDrawDebugString` | `0x14118b670` | `virtual`<br>`~CDrawDebugString()` |
| 1 | own | `Draw` | `0x14118b780` | `virtual void Draw()` |

### Vftable `0x142eb85a8` · subobject +0x0 · 4 slots

COL `0x143289a60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14118c3d0` | `CDrawDebugString::~CDrawDebugString` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141fd3680` | `NiVisualTrackerBase::Update` | - |
| 3 | `0x14118b780` | `CDrawDebugString::Draw` | yes |

Vftable symbol(s): `??_7CDrawDebugString@@6B@`

## CEditCameraMode

**class** · size 0x88 (pin) · bases `CFreeCameraMode` (source) · vftable `0x142eb92b0` · source `src/ms2/placeholder/freecameramode.h:33` · status partial

RTTI `CEditCameraMode` · TD `0x143a83210` · 1 RTTI vftables, 37 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CFreeCameraMode` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEditCameraMode` | `0x1411988b0` | `virtual ~CEditCameraMode(`<br>`)` |
| 8 | own | `vfunc_8` | `0x1411988e0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x141198f00` | `virtual void vfunc_9()` |

### Vftable `0x142eb92b0` · subobject +0x0 · 37 slots

COL `0x143289ef0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411990f0` | `CEditCameraMode::~CEditCameraMode` | yes |
| 1 | `0x141199130` | `CEditCameraMode::vfunc_1` | - |
| 2 | `0x141199140` | `CEditCameraMode::vfunc_2` | - |
| 3 | `0x140afd570` | `CCameraMode::vfunc_3` | yes |
| 4 | `0x140afd5d0` | `CCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x141222d20` | `CFreeCameraMode::vfunc_6` | yes |
| 7 | `0x141222d60` | `CFreeCameraMode::vfunc_7` | yes |
| 8 | `0x1411988e0` | `CEditCameraMode::vfunc_8` | yes |
| 9 | `0x141198f00` | `CEditCameraMode::vfunc_9` | yes |
| 10 | `0x140afd780` | `CCameraMode::vfunc_10` | yes |
| 11 | `0x140afd790` | `CCameraMode::vfunc_11` | yes |
| 12 | `0x140afd7f0` | `CCameraMode::vfunc_12` | yes |
| 13 | `0x140afd830` | `CCameraMode::vfunc_13` | yes |
| 14 | `0x140afd870` | `CCameraMode::vfunc_14` | yes |
| 15 | `0x140afd8a0` | `CCameraMode::vfunc_15` | yes |
| 16 | `0x140afd8c0` | `CCameraMode::vfunc_16` | yes |
| 17 | `0x140afd8f0` | `CCameraMode::vfunc_17` | yes |
| 18 | `0x140afd910` | `CCameraMode::vfunc_18` | yes |
| 19 | `0x140afd950` | `CCameraMode::vfunc_19` | yes |
| 20 | `0x140afd970` | `CCameraMode::vfunc_20` | yes |
| 21 | `0x140afd9a0` | `CCameraMode::vfunc_21` | yes |
| 22 | `0x140afd9d0` | `CCameraMode::vfunc_22` | yes |
| 23 | `0x140afd9e0` | `CCameraMode::vfunc_23` | yes |
| 24 | `0x140afd9f0` | `CCameraMode::vfunc_24` | yes |
| 25 | `0x140afda10` | `CCameraMode::vfunc_25` | yes |
| 26 | `0x140afda20` | `CCameraMode::vfunc_26` | yes |
| 27 | `0x140afda50` | `CCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x140afda80` | `CCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x140afe2c0` | `CCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x140afe350` | `CCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140afe360` | `CCameraMode::vfunc_35` | yes |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |

Vftable symbol(s): `??_7CEditCameraMode@@6B@`

## CEpicQuest

**class** · size 0x80 (pin) · bases `CStoryQuest` (source) · vftable `0x142f7f000` (base subobject) · source `src/ms2/placeholder/questkinds.h:28` · status partial

RTTI `CEpicQuest` · TD `0x143a96c00` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CStoryQuest` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CQuest` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEpicQuest` | - | `virtual ~CEpicQuest()` |

### Vftable `0x142f7f000` · subobject +0x0 · 20 slots

COL `0x1432b90f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418107b0` | `CEpicQuest::~CEpicQuest` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x14180f5c0` | `CStoryQuest::FUN_140d73960` | - |
| 5 | `0x14180fa50` | `CStoryQuest::FUN_140d73950` | - |
| 6 | `0x14180fa70` | `CStoryQuest::FUN_140d73970` | - |
| 7 | `0x14180fbb0` | `CStoryQuest::FUN_140d738e0` | - |
| 8 | `0x14180fbe0` | `CStoryQuest::FUN_140d738c0` | - |
| 9 | `0x14180fc30` | `CStoryQuest::FUN_140d738d0` | - |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x141810930` | `CEpicQuest::GetQuestType` | - |
| 16 | `0x14180f0d0` | `CStoryQuest::DecodeStart` | - |
| 17 | `0x14180f290` | `CStoryQuest::DecodeProgress` | - |
| 18 | `0x14180f2c0` | `CStoryQuest::Complete` | - |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142f7f0a8` · subobject +0x18 · 11 slots

COL `0x1432b9188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CEpicQuest@@6BCPtred@@@`, `??_7CEpicQuest@@6BCQuestCommon@@@`

## CEquipmentSlotLayerInfo

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142ec0268` · source `src/ms2/placeholder/cequipmentslotlayerinfo.h:11` · status full

RTTI `CEquipmentSlotLayerInfo` · TD `0x143a84168` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // cequipmentslotlayerinfo.h - PLACEHOLDER for CEquipmentSlotLayerInfo (RTTI .?AVCEquipmentSlotLayerInfo@@, 0x58 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CMsTime` | `m_start` | (CMsTime(0) in the ctor) |
| +0x28 | `CMsTime` | `m_end` |  |
| +0x38 | `bool` | `m_bActive` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_nKind` | the ctor argument |
| +0x44 | `bool` | `m_bBusy` |  |
| +0x48 | `int` | `m_48` |  |
| +0x4c | `Unk_IntervalTimer` | `m_timer` | (ctor 0x140517b00) |
| - | `int` | `m_pad_54` |  |

### Vftable `0x142ec0268` · subobject +0x0 · 1 slots

COL `0x14328b988` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411f85a0` | `CEquipmentSlotLayerInfo::`<br>`~CEquipmentSlotLayerInfo` | - |

Vftable symbol(s): `??_7CEquipmentSlotLayerInfo@@6B@`

## CEventMission

**class** · size 0x80 (pin) · bases `CQuest` (source) · vftable `0x142e309e8` (base subobject) · source `src/ms2/placeholder/questkinds.h:117` · status partial

RTTI `CEventMission` · TD `0x143a765b8` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CQuest` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_78` | the data's +0x350 flag (1 = level package, 2 = stamp<br>event) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEventMission` | `0x140d730d0` | `virtual ~CEventMission()` |

### Vftable `0x142e309e8` · subobject +0x0 · 20 slots

COL `0x143270910` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d737c0` | `CEventMission::~CEventMission` | yes |
| 1 | `0x140d73110` | `CEventMission::Init` | - |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x140d73960` | `CQuest::FUN_140d73960` | yes |
| 5 | `0x140d73950` | `CQuest::FUN_140d73950` | yes |
| 6 | `0x140d73970` | `CQuest::FUN_140d73970` | yes |
| 7 | `0x140d738e0` | `CQuest::FUN_140d738e0` | yes |
| 8 | `0x140d738c0` | `CQuest::FUN_140d738c0` | yes |
| 9 | `0x140d738d0` | `CQuest::FUN_140d738d0` | yes |
| 10 | `0x140d73340` | `CEventMission::ShowProgress` | - |
| 11 | `0x140d73420` | `CEventMission::PlayAcceptSound` | - |
| 12 | `0x140d73400` | `CEventMission::PlayProgressSound` | - |
| 13 | `0x140d73410` | `CEventMission::PlayRewardSound` | - |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x140d73910` | `CEventMission::GetQuestType` | - |
| 16 | `0x1416c7960` | `CQuest::DecodeStart` | yes |
| 17 | `0x1416c7a60` | `CQuest::DecodeProgress` | yes |
| 18 | `0x140d73190` | `CEventMission::Complete` | - |
| 19 | `0x140d73430` | `CEventMission::ShowExpired` | - |

### Vftable `0x142e30a90` · subobject +0x18 · 11 slots

COL `0x1432709a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CEventMission@@6BCPtred@@@`, `??_7CEventMission@@6BCQuestCommon@@@`

## CEventQuest

**class** · size 0x80 (pin) · bases `CStoryQuest` (source) · vftable `0x142f7f210` (base subobject) · source `src/ms2/placeholder/questkinds.h:46` · status partial

RTTI `CEventQuest` · TD `0x143a96c50` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CStoryQuest` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CQuest` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEventQuest` | - | `virtual ~CEventQuest()` |

### Vftable `0x142f7f210` · subobject +0x0 · 20 slots

COL `0x1432b9270` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418107f0` | `CEventQuest::~CEventQuest` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x14180f5c0` | `CStoryQuest::FUN_140d73960` | - |
| 5 | `0x14180fa50` | `CStoryQuest::FUN_140d73950` | - |
| 6 | `0x14180fa70` | `CStoryQuest::FUN_140d73970` | - |
| 7 | `0x14180fbb0` | `CStoryQuest::FUN_140d738e0` | - |
| 8 | `0x14180fbe0` | `CStoryQuest::FUN_140d738c0` | - |
| 9 | `0x14180fc30` | `CStoryQuest::FUN_140d738d0` | - |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x141810940` | `CEventQuest::GetQuestType` | - |
| 16 | `0x14180f0d0` | `CStoryQuest::DecodeStart` | - |
| 17 | `0x14180f290` | `CStoryQuest::DecodeProgress` | - |
| 18 | `0x14180f2c0` | `CStoryQuest::Complete` | - |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142f7f2b8` · subobject +0x18 · 11 slots

COL `0x1432b9308` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CEventQuest@@6BCPtred@@@`, `??_7CEventQuest@@6BCQuestCommon@@@`

## CExplorer1

**class** · size 0x110 (pin) · bases `CWnd` (source) · vftable `0x142dd7968` · source `src/ms2/placeholder/cexplorer1.h:11` · status full

RTTI `CExplorer1` · TD `0x143a6cae8` · 1 RTTI vftables, 91 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // cexplorer1.h - PLACEHOLDER for CExplorer1 (RTTI .?AVCExplorer1@@, 0x110 bytes): the MFC ActiveX wrapper of the IE

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWnd` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_unkE8[0x28]` | not touched by the ctor |

### Vftable `0x142dd7968` · subobject +0x0 · 91 slots

COL `0x14325e398` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d753b0` | `CExplorer1::GetRuntimeClass` | - |
| 1 | `0x140b052a0` | `CExplorer1::~CExplorer1` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x1427488fe` | `FUN_1427488fe` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x142748b02` | `FUN_142748b02` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x1427489ca` | `FUN_1427489ca` | - |
| 17 | `0x142748934` | `FUN_142748934` | - |
| 18 | `0x14274893a` | `FUN_14274893a` | - |
| 19 | `0x142748940` | `FUN_142748940` | - |
| 20 | `0x142748946` | `FUN_142748946` | - |
| 21 | `0x14274894c` | `FUN_14274894c` | - |
| 22 | `0x142748958` | `FUN_142748958` | - |
| 23 | `0x140b05360` | `CExplorer1::Create` | - |
| 24 | `0x14274896a` | `FUN_14274896a` | - |
| 25 | `0x142748964` | `FUN_142748964` | - |
| 26 | `0x142748970` | `FUN_142748970` | - |
| 27 | `0x142748976` | `FUN_142748976` | - |
| 28 | `0x14274897c` | `FUN_14274897c` | - |
| 29 | `0x142748988` | `FUN_142748988` | - |
| 30 | `0x14274898e` | `FUN_14274898e` | - |
| 31 | `0x14274899a` | `FUN_14274899a` | - |
| 32 | `0x1427489a0` | `FUN_1427489a0` | - |
| 33 | `0x1427489a6` | `FUN_1427489a6` | - |
| 34 | `0x1427489ac` | `FUN_1427489ac` | - |
| 35 | `0x1427489b2` | `FUN_1427489b2` | - |
| 36 | `0x1427489b8` | `FUN_1427489b8` | - |
| 37 | `0x1427489be` | `FUN_1427489be` | - |
| 38 | `0x1427489c4` | `FUN_1427489c4` | - |
| 39 | `0x1427489d0` | `FUN_1427489d0` | - |
| 40 | `0x1427489d6` | `FUN_1427489d6` | - |
| 41 | `0x1427489dc` | `FUN_1427489dc` | - |
| 42 | `0x1427489e2` | `FUN_1427489e2` | - |
| 43 | `0x1427489e8` | `FUN_1427489e8` | - |
| 44 | `0x1427489ee` | `FUN_1427489ee` | - |
| 45 | `0x1427489f4` | `FUN_1427489f4` | - |
| 46 | `0x1427489fa` | `FUN_1427489fa` | - |
| 47 | `0x142748a00` | `FUN_142748a00` | - |
| 48 | `0x142748a06` | `FUN_142748a06` | - |
| 49 | `0x142748a0c` | `FUN_142748a0c` | - |
| 50 | `0x142748a12` | `FUN_142748a12` | - |
| 51 | `0x142748a18` | `FUN_142748a18` | - |
| 52 | `0x142748a1e` | `FUN_142748a1e` | - |
| 53 | `0x142748a24` | `FUN_142748a24` | - |
| 54 | `0x142748a2a` | `FUN_142748a2a` | - |
| 55 | `0x142748a30` | `FUN_142748a30` | - |
| 56 | `0x142748a36` | `FUN_142748a36` | - |
| 57 | `0x142748a3c` | `FUN_142748a3c` | - |
| 58 | `0x142748a42` | `FUN_142748a42` | - |
| 59 | `0x142748a48` | `FUN_142748a48` | - |
| 60 | `0x142748a4e` | `FUN_142748a4e` | - |
| 61 | `0x142748a54` | `FUN_142748a54` | - |
| 62 | `0x142748a5a` | `FUN_142748a5a` | - |
| 63 | `0x142748a60` | `FUN_142748a60` | - |
| 64 | `0x142748a66` | `FUN_142748a66` | - |
| 65 | `0x142748a6c` | `FUN_142748a6c` | - |
| 66 | `0x14098a440` | `CWnd::DoDataExchange` | - |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748a72` | `FUN_142748a72` | - |
| 70 | `0x142748a78` | `FUN_142748a78` | - |
| 71 | `0x142748a7e` | `FUN_142748a7e` | - |
| 72 | `0x142748a84` | `FUN_142748a84` | - |
| 73 | `0x142748a90` | `FUN_142748a90` | - |
| 74 | `0x142748a96` | `FUN_142748a96` | - |
| 75 | `0x142748a9c` | `FUN_142748a9c` | - |
| 76 | `0x142748aa2` | `FUN_142748aa2` | - |
| 77 | `0x142748aa8` | `FUN_142748aa8` | - |
| 78 | `0x142748aae` | `FUN_142748aae` | - |
| 79 | `0x142748ab4` | `FUN_142748ab4` | - |
| 80 | `0x142748aba` | `FUN_142748aba` | - |
| 81 | `0x142748ac0` | `FUN_142748ac0` | - |
| 82 | `0x142748ac6` | `FUN_142748ac6` | - |
| 83 | `0x142748acc` | `FUN_142748acc` | - |
| 84 | `0x142748ad2` | `FUN_142748ad2` | - |
| 85 | `0x142748ad8` | `FUN_142748ad8` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748af6` | `FUN_142748af6` | - |
| 90 | `0x142748afc` | `FUN_142748afc` | - |

Vftable symbol(s): `??_7CExplorer1@@6B@`

## CFieldMaidManager

**class** · size 0x38 (pin) · bases `TSingleton<CFieldMaidManager>` (source) · vftable `0x142ecfaf8` · source `src/ms2/placeholder/cfieldmaidmanager.h:15` · status partial

RTTI `CFieldMaidManager` · TD `0x143a85340` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cfieldmaidmanager.h - PLACEHOLDER for CFieldMaidManager (RTTI .?AVCFieldMaidManager@@, 0x38 bytes). NOT an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CFieldMaidManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CRBMap<unsigned __int64, MS2Ptr<`<br>`CMaid>>` | `m_mapMaid` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldMaidManager` | - | `virtual ~CFieldMaidManager(`<br>`)` |

### Vftable `0x142ecfaf8` · subobject +0x0 · 1 slots

COL `0x14328e550` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14127f410` | `CFieldMaidManager::~CFieldMaidManager` | yes |

Vftable symbol(s): `??_7CFieldMaidManager@@6B@`

## CFieldMission

**class** · size 0x78 (pin) · bases `CQuest` (source) · vftable `0x142e308e0` (base subobject) · source `src/ms2/placeholder/questkinds.h:107` · status partial

RTTI `CFieldMission` · TD `0x143a76590` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CQuest` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldMission` | `0x140d72db0` | `virtual ~CFieldMission()` |

### Vftable `0x142e308e0` · subobject +0x0 · 20 slots

COL `0x143270858` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d73800` | `CFieldMission::~CFieldMission` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x140d73960` | `CQuest::FUN_140d73960` | yes |
| 5 | `0x140d73950` | `CQuest::FUN_140d73950` | yes |
| 6 | `0x140d73970` | `CQuest::FUN_140d73970` | yes |
| 7 | `0x140d738e0` | `CQuest::FUN_140d738e0` | yes |
| 8 | `0x140d738c0` | `CQuest::FUN_140d738c0` | yes |
| 9 | `0x140d738d0` | `CQuest::FUN_140d738d0` | yes |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x140d73920` | `CFieldMission::GetQuestType` | - |
| 16 | `0x1416c7960` | `CQuest::DecodeStart` | yes |
| 17 | `0x1416c7a60` | `CQuest::DecodeProgress` | yes |
| 18 | `0x140d72df0` | `CFieldMission::Complete` | - |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142e30988` · subobject +0x18 · 11 slots

COL `0x1432708e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CFieldMission@@6BCPtred@@@`, `??_7CFieldMission@@6BCQuestCommon@@@`

## CFieldQuest

**class** · size 0x80 (pin) · bases `CStoryQuest` (source) · vftable `0x142f7f420` (base subobject) · source `src/ms2/placeholder/questkinds.h:64` · status partial

RTTI `CFieldQuest` · TD `0x143a96ca0` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CStoryQuest` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CQuest` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldQuest` | - | `virtual ~CFieldQuest()` |

### Vftable `0x142f7f420` · subobject +0x0 · 20 slots

COL `0x1432b93f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141810830` | `CFieldQuest::~CFieldQuest` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1418100c0` | `CFieldQuest::GetFlag` | - |
| 3 | `0x141810070` | `CFieldQuest::GetTrackingState` | - |
| 4 | `0x14180f5c0` | `CStoryQuest::FUN_140d73960` | - |
| 5 | `0x14180fa50` | `CStoryQuest::FUN_140d73950` | - |
| 6 | `0x14180fa70` | `CStoryQuest::FUN_140d73970` | - |
| 7 | `0x14180fbb0` | `CStoryQuest::FUN_140d738e0` | - |
| 8 | `0x14180fbe0` | `CStoryQuest::FUN_140d738c0` | - |
| 9 | `0x1418101a0` | `CFieldQuest::FUN_140d738d0` | - |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x141810950` | `CFieldQuest::GetQuestType` | - |
| 16 | `0x14180f0d0` | `CStoryQuest::DecodeStart` | - |
| 17 | `0x14180f290` | `CStoryQuest::DecodeProgress` | - |
| 18 | `0x141810140` | `CFieldQuest::Complete` | - |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142f7f4c8` · subobject +0x18 · 11 slots

COL `0x1432b9488` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CFieldQuest@@6BCPtred@@@`, `??_7CFieldQuest@@6BCQuestCommon@@@`

## CFieldSpawnTag

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d2ef68` · source `src/ms2/placeholder/fieldspawn.h:26` · status partial

RTTI `CFieldSpawnTag` · TD `0x143a57860` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `mapCode` |  |
| - | `int` | `spawnPointId` |  |
| +0x20 | `CStringW` | `tag` |  |
| - | `int difficulty, difficultyMin,`<br>`population, coolTime, removed,` | `petPopulation` |  |
| - | `unsigned` | `petSpawnProbability` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldSpawnTag` | - | `virtual ~CFieldSpawnTag() =`<br>`default` |

### Vftable `0x142d2ef68` · subobject +0x0 · 1 slots

COL `0x14322e2a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140377a10` | `CFieldSpawnTag::~CFieldSpawnTag` | yes |

Vftable symbol(s): `??_7CFieldSpawnTag@@6B@`

## CFish

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142e1eb50` · source `src/ms2/placeholder/fishingmanager.h:26` · status full

RTTI `CFish` · TD `0x143a744b0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // A fish of the current spot as the server sends it (packet 0x73 modes 7 / 8): RTTI CFish, vftable 0x142e1eb50 (the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | fish id (the map key) |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `unsigned` | `m_nSize` | the caught size |
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `int` | `m_bNew` | first catch of this fish |

### Vftable `0x142e1eb50` · subobject +0x0 · 1 slots

COL `0x14326cc38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cdfab0` | `CFish::~CFish` | - |

Vftable symbol(s): `??_7CFish@@6B@`

## CFishingManager

**class** · size 0x1c0 (pin) · bases `TSingleton<CFishingManager>`, `ICastingEventListener` (source) · vftable `0x142e1eb28` (base subobject) · source `src/ms2/placeholder/fishingmanager.h:55` · status partial

RTTI `CFishingManager` · TD `0x143a744d0` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, rtti-vftables

> // fishingmanager.h - CFishingManager (RTTI .?AVCFishingManager@@: TSingleton<CFishingManager> +0,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CFishingManager>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_bFishing` | the player is in fishing<br>mode |
| +0x18 | `ATL::CAtlArray<`<br>`unsigned>` | `m_marks` | the cube mark effects |
| +0x38 | `ATL::CAtlMap<`<br>`unsigned, MS2Ptr<`<br>`CFishCube> >` | `m_cubes` | the fishing cubes by<br>grid cell |
| +0x80 | `ATL::CAtlMap<`<br>`unsigned, MS2Ptr<`<br>`CFish> >` | `m_fishes` | the fishes of the spot<br>by id |
| +0xc8 | `int` | `m_bAutoFishing` |  |
| +0xcc | `int` | `m_bGreat` | the bite is a great one |
| +0xd0 | `unsigned` | `m_nBiteEnd` | the bite window ends<br>(server time) |
| +0xd4 | `unsigned` | `m_nReelSound` | the reel sound effect |
| +0xd8 | `Timer` | `m_resultTimer` |  |
| +0x110 | `Timer` | `m_startTimer` |  |
| +0x148 | `unsigned __int64` | `m_uidRod` |  |
| +0x150 | `int` | `m_nAutoCount` |  |
| +0x154 | `int` | `m_nBaitId` |  |
| +0x158 | `Unk_IntervalTimer` | `m_tick` |  |
| +0x160 | `Unk_FishRecord` | `m_record` |  |
| +0x1b8 | `int` | `m_bCountdown` | show the remaining bite<br>time |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFishingManager` | `0x140cd96c0` | `virtual ~CFishingManager(`<br>`)` |

### Vftable `0x142e1eb28` · subobject +0x0 · 1 slots

COL `0x14326ccb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cdfaf0` | `CFishingManager::~CFishingManager` | yes |

### Vftable `0x142e1eb38` · subobject +0x8 · 2 slots

COL `0x14326cdb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cdab60` | `CFishingManager::OnCastingFinished` | - |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7CFishingManager@@6B?$TSingleton@VCFishingManager@@@@@`, `??_7CFishingManager@@6BICastingEventListener@@@`

## CFreeCameraMode

**class** · size 0x88 (pin) · bases `CCameraMode` (source) · vftable `0x142ec3e38` · source `src/ms2/placeholder/freecameramode.h:13` · status partial

RTTI `CFreeCameraMode` · TD `0x143a83238` · 1 RTTI vftables, 37 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `Vector3` | `m_78` |  |
| - | `int` | `m_pad_84` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFreeCameraMode` | `0x141222290` | `virtual ~CFreeCameraMode(`<br>`)` |
| 6 | own | `vfunc_6` | `0x141222d20` | `virtual void vfunc_6(int`<br>`n)` |
| 7 | own | `vfunc_7` | `0x141222d60` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1412222c0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x141222b80` | `virtual void vfunc_9()` |

### Vftable `0x142ec3e38` · subobject +0x0 · 37 slots

COL `0x14328cb50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141222d90` | `CFreeCameraMode::~CFreeCameraMode` | yes |
| 1 | `0x141222dd0` | `CFreeCameraMode::vfunc_1` | - |
| 2 | `0x141222de0` | `CFreeCameraMode::vfunc_2` | - |
| 3 | `0x140afd570` | `CCameraMode::vfunc_3` | yes |
| 4 | `0x140afd5d0` | `CCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x141222d20` | `CFreeCameraMode::vfunc_6` | yes |
| 7 | `0x141222d60` | `CFreeCameraMode::vfunc_7` | yes |
| 8 | `0x1412222c0` | `CFreeCameraMode::vfunc_8` | yes |
| 9 | `0x141222b80` | `CFreeCameraMode::vfunc_9` | yes |
| 10 | `0x140afd780` | `CCameraMode::vfunc_10` | yes |
| 11 | `0x140afd790` | `CCameraMode::vfunc_11` | yes |
| 12 | `0x140afd7f0` | `CCameraMode::vfunc_12` | yes |
| 13 | `0x140afd830` | `CCameraMode::vfunc_13` | yes |
| 14 | `0x140afd870` | `CCameraMode::vfunc_14` | yes |
| 15 | `0x140afd8a0` | `CCameraMode::vfunc_15` | yes |
| 16 | `0x140afd8c0` | `CCameraMode::vfunc_16` | yes |
| 17 | `0x140afd8f0` | `CCameraMode::vfunc_17` | yes |
| 18 | `0x140afd910` | `CCameraMode::vfunc_18` | yes |
| 19 | `0x140afd950` | `CCameraMode::vfunc_19` | yes |
| 20 | `0x140afd970` | `CCameraMode::vfunc_20` | yes |
| 21 | `0x140afd9a0` | `CCameraMode::vfunc_21` | yes |
| 22 | `0x140afd9d0` | `CCameraMode::vfunc_22` | yes |
| 23 | `0x140afd9e0` | `CCameraMode::vfunc_23` | yes |
| 24 | `0x140afd9f0` | `CCameraMode::vfunc_24` | yes |
| 25 | `0x140afda10` | `CCameraMode::vfunc_25` | yes |
| 26 | `0x140afda20` | `CCameraMode::vfunc_26` | yes |
| 27 | `0x140afda50` | `CCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x140afda80` | `CCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x140afe2c0` | `CCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x140afe350` | `CCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140afe360` | `CCameraMode::vfunc_35` | yes |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |

Vftable symbol(s): `??_7CFreeCameraMode@@6B@`

## CGameEventValueManager

**class** · size 0x1480 (pin) · bases `TSingleton<CGameEventValueManager>` (source) · vftable `0x142d499e0` · source `src/ms2/placeholder/cgameeventvaluemanager.h:96` · status partial

RTTI `CGameEventValueManager` · TD `0x143a5c120` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cgameeventvaluemanager.h - PLACEHOLDER for CGameEventValueManager (RTTI .?AVCGameEventValueManager@@, 0x1480 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGameEventValueManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `Unk_GameEventValue8` | `m_8` |  |
| +0x40 | `Unk_GameEventValueSum` | `m_40` |  |
| +0x88 | `Unk_GameEventValue88` | `m_88` |  |
| +0xc0 | `Unk_GameEventValueDungeonGroup` | `m_dungeonGroup` |  |
| +0x100 | `CGameEventValueGuildSkillSale` | `m_guildSkillSale` |  |
| +0x138 | `CGameEventValueGuildPersonalSk`<br>`illSale` | `m_guildPersonalSkillSale` |  |
| +0x170 | `CGameEventValueGuildExp` | `m_guildExp` |  |
| +0x1a8 | `CGameEventValueGuildFund` | `m_guildFund` |  |
| +0x1e0 | `CGameEventValueGuildCoin` | `m_guildCoin` |  |
| +0x218 | `CGameEventValueMasteryReward` | `m_masteryReward` |  |
| +0x258 | `Unk_GameEventValue258` | `m_258` |  |
| +0x290 | `CGameEventValueMeratMarketOpenTab` | `m_meratMarketOpenTab` |  |
| +0x2c8 | `CGameEventValueMasteryReduce` | `m_masteryReduce` |  |
| +0x2d0 | `Unk_GameEventValueIdLists` | `m_2d0` |  |
| +0x348 | `CGameEventValueItemBox` | `m_itemBox` |  |
| +0x388 | `CGameEventValueSaleItemsRestricted` | `m_saleItemsRestricted` |  |
| +0x408 | `Unk_GameEventValue408` | `m_408` |  |
| +0x410 | `CGameEventValueDungeonHelperBonus` | `m_dungeonHelperBonus` |  |
| +0x448 | `CGameEventValueMentoring` | `m_mentoring` |  |
| +0x458 | `CGameEventValueDungeonBuff` | `m_dungeonBuff` |  |
| +0x4a8 | `CGameEventValueBattlePetSpawn` | `m_battlePetSpawn` |  |
| +0x5e8 | `CGameEventValueIDIPEvent` | `m_idipEvent` |  |
| +0x660 | `CGameEventValueStarShop` | `m_starShop` |  |
| +0x698 | `CGameEventValueNpcShopTalk` | `m_npcShopTalk` |  |
| +0x710 | `CGameEventValueNpcShopGivePoint` | `m_npcShopGivePoint` |  |
| +0x788 | `CGameEventValueNpcShopResetPri`<br>`ceSale` | `m_npcShopResetPriceSale` |  |
| +0x800 | `CGameEventValueDungeonOpenPeriod` | `m_dungeonOpenPeriod` |  |
| +0x878 | `Unk_GameEventValueIdSet` | `m_878` |  |
| +0x8b8 | `Unk_GameEventValueDayItem` | `m_8b8` |  |
| +0x930 | `Unk_GameEventValueFieldObjectDrop` | `m_930` |  |
| +0x9a8 | `Unk_GameEventValueFieldObjectD`<br>`ropList` | `m_9a8` |  |
| +0xa20 | `Unk_GameEventValueFieldObjectD`<br>`ropList2` | `m_a20` |  |
| +0xa98 | `CGameEventValueBurningLevelup` | `m_burningLevelup` |  |
| +0xad8 | `CGameEventValuePublicTest` | `m_publicTest` |  |
| +0xae0 | `CGameEventValueCoupleDance` | `m_coupleDance` |  |
| +0xb20 | `CGameEventValueFestival` | `m_festival` |  |
| +0xb98 | `CGameEventValueFieldEffect` | `m_fieldEffect` |  |
| +0xbd8 | `CGameEventValueExchangeScrollSale` | `m_exchangeScrollSale` |  |
| +0xc50 | `Unk_GameEventValueC50` | `m_c50` |  |
| +0xc98 | `CGameEventValueItemTradeRestri`<br>`ction` | `m_itemTradeRestriction` |  |
| +0xcf8 | `CGameEventValueCollectItemGroup` | `m_collectItemGroup` |  |
| +0xd38 | `CGameEventValueArcadeOpen` | `m_arcadeOpen` |  |
| +0xd78 | `CGameEventValueBingo` | `m_bingoEvent` |  |
| +0xdb8 | `CGameEventValueLimitedQuantity` | `m_limitedQuantity` |  |
| +0xe08 | `CGameEventValueEventShopNpc` | `m_eventShopNpc` |  |
| +0xe58 | `CShutdownEventDropBox` | `m_shutdownDropBox` |  |
| +0xeb0 | `CShutdownEventInteractObject` | `m_shutdownInteractObjectId` |  |
| +0xf08 | `CShutdownEventQuest` | `m_shutdownQuest` |  |
| +0xfe0 | `CShutdownEventItemTransfer` | `m_shutdownItemTransfer` |  |
| +0x1070 | `CShutdownEventFunctionItem` | `m_shutdownFunctionItem` |  |
| +0x10c8 | `CShutdownEventKeyCountMapUInt` | `m_shutdownSkillItem` |  |
| +0x1120 | `CShutdownEventCoupleEmotion` | `m_shutdownCoupleEmotion` |  |
| +0x11b0 | `CShutdownEventItemRemakeOption` | `m_shutdownItemRemakeOption` |  |
| +0x1240 | `CShutdownEventKeySetA` | `m_1240` |  |
| +0x1280 | `CShutdownEventKeySetC` | `m_1280` |  |
| +0x12c0 | `CShutdownEventKeySetB` | `m_12c0` |  |
| +0x1300 | `CShutdownEventSet1300` | `m_1300` |  |
| +0x1340 | `CShutdownEventBillboard` | `m_shutdownBillboard` |  |
| +0x1380 | `CShutdownEventUGCBanner` | `m_shutdownUGCBanner` |  |
| +0x13c0 | `CShutdownEventUGCUpload` | `m_shutdownUGCUpload` |  |
| +0x1400 | `CShutdownEventUnkDualSet` | `m_1400` |  |
| +0x1450 | `CShutdownEventGroup` | `m_shutdownGroup` |  |
| +0x08 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_8` |  |
| +0x40 | `Unk_GameEventLockedValue<`<br>`0x48>` | `m_40` |  |
| +0x88 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_88` |  |
| +0xc0 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_c0` |  |
| +0x100 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_guildSkillSale` |  |
| +0x138 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_guildPersonalSkillSale` |  |
| +0x170 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_guildExp` |  |
| +0x1a8 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_guildFund` |  |
| +0x1e0 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_guildCoin` |  |
| +0x218 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_masteryReward` |  |
| +0x258 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_258` |  |
| +0x290 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_meratMarketOpenTab` |  |
| +0x2c8 | `Unk_GameEventIntValue` | `m_masteryReduce` |  |
| +0x2d0 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_2d0` |  |
| +0x348 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_itemBox` |  |
| +0x388 | `Unk_GameEventLockedValue<`<br>`0x80>` | `m_saleItemsRestricted` |  |
| +0x408 | `char` | `m_pad_408[0x8]` |  |
| +0x410 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_dungeonHelperBonus` |  |
| +0x448 | `char` | `m_pad_448[0x10]` |  |
| +0x458 | `Unk_GameEventLockedValue<`<br>`0x50>` | `m_458` |  |
| +0x4a8 | `Unk_GameEventLockedValue<`<br>`0x140>` | `m_battlePetSpawn` |  |
| +0x5e8 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_5e8` |  |
| +0x660 | `Unk_GameEventLockedValue<`<br>`0x38>` | `m_starShop` |  |
| +0x698 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_npcShopTalk` |  |
| +0x710 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_npcShopGivePoint` |  |
| +0x788 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_npcShopResetPriceSale` |  |
| +0x800 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_dungeonOpenPeriod` |  |
| +0x878 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_878` |  |
| +0x8b8 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_8b8` |  |
| +0x930 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_930` |  |
| +0x9a8 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_9a8` |  |
| +0xa20 | `char` | `m_pad_a20[0x78]` |  |
| +0xa98 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_burningLevelup` |  |
| +0xad8 | `Unk_GameEventIntValue` | `m_publicTest` |  |
| +0xae0 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_coupleDance` |  |
| +0xb20 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_festival` |  |
| +0xb98 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_fieldEffect` |  |
| +0xbd8 | `Unk_GameEventLockedValue<`<br>`0x78>` | `m_exchangeScrollSale` |  |
| +0xc50 | `Unk_GameEventLockedValue<`<br>`0x48>` | `m_c50` |  |
| +0xc98 | `Unk_GameEventLockedValue<`<br>`0x60>` | `m_itemTradeRestriction` |  |
| +0xcf8 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_collectItemGroup` |  |
| +0xd38 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_arcadeOpen` |  |
| +0xd78 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_bingoEvent` |  |
| +0xdb8 | `Unk_GameEventLockedValue<`<br>`0x50>` | `m_db8` |  |
| +0xe08 | `Unk_GameEventLockedValue<`<br>`0x50>` | `m_e08` |  |
| +0xe58 | `CShutdownEventDropBox` | `m_shutdownDropBox` |  |
| +0xeb0 | `CShutdownEventInteractObject` | `m_shutdownInteractObjectId` |  |
| +0xf08 | `char` | `m_pad_f08[0xd8]` |  |
| +0xfe0 | `char` | `m_pad_fe0[0x90]` |  |
| +0x1070 | `CShutdownEventFunctionItem` | `m_shutdownFunctionItem` |  |
| +0x10c8 | `CShutdownEventKeyCountMapUInt` | `m_shutdownSkillItem` |  |
| +0x1120 | `char` | `m_pad_1120[0x90]` |  |
| +0x11b0 | `char` | `m_pad_11b0[0x90]` |  |
| +0x1240 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_1240` |  |
| +0x1280 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_1280` |  |
| +0x12c0 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_12c0` |  |
| +0x1300 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_1300` |  |
| +0x1340 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_shutdownBillboard` |  |
| +0x1380 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_shutdownUGCBanner` |  |
| +0x13c0 | `Unk_GameEventLockedValue<`<br>`0x40>` | `m_shutdownUGCUpload` |  |
| +0x1400 | `Unk_GameEventLockedValue<`<br>`0x50>` | `m_1400` |  |
| +0x1450 | `char` | `m_pad_1450[0x30]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameEventValueManager` | `0x14046cc20` | `virtual`<br>`~CGameEventValueManager(`<br>`)` |

### Vftable `0x142d499e0` · subobject +0x0 · 1 slots

COL `0x143238c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14046ee60` | `CGameEventValueManager::`<br>`~CGameEventValueManager` | yes |

Vftable symbol(s): `??_7CGameEventValueManager@@6B@`

## CGameMenuDef

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142e23bc8` · source `src/ms2/placeholder/cgamemenutable.h:40` · status full

RTTI `CGameMenuDef` · TD `0x143a74f70` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x20 | `CString` | `m_strName` | "worldmap", ... |
| +0x28 | `int` | `m_28` |  |
| +0x30 | `TFunctor<void,`<br>`EmptyParam>` | `m_onClick` |  |
| +0x38 | `TFunctor<int,`<br>`EmptyParam>` | `m_hasNew` |  |
| +0x40 | `TFunctor<int,`<br>`EmptyParam>` | `m_isEnabled` |  |
| +0x48 | `CStringW` | `m_strTooltip` | string key |
| +0x50 | `CStringW` | `m_strDisabledTooltip` | string key |
| +0x58 | `int` | `m_nKeyBind` | key table command |
| +0x60 | `CString` | `m_strLabel` | "$s_gamemenu_btn_..." |
| +0x68 | `int` | `m_nUiId` | dialog opened by the<br>entry |

### Vftable `0x142e23bc8` · subobject +0x0 · 1 slots

COL `0x14326e108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf98f0` | `CGameMenuDef::~CGameMenuDef` | - |

Vftable symbol(s): `??_7CGameMenuDef@@6B@`

## CGameMenuItem

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142e23b80` · source `src/ms2/placeholder/cgamemenutable.h:61` · status full

RTTI `CGameMenuItem` · TD `0x143a74f48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | CGameMenuDef id |
| +0x20 | `ATL::CAtlArray<`<br>`MS2Ptr<CGameMenuItem>`<br>`>` | `m_children` |  |
| +0x40 | `int` | `m_nRow` |  |
| +0x44 | `int` | `m_nCol` |  |
| +0x48 | `int` | `m_nOnlyRPG` |  |
| +0x4c | `EGameMenuFilter` | `m_eFilterType` |  |
| +0x50 | `CStringW` | `m_strFilterValue` |  |
| +0x58 | `int` | `m_nFilterEventId` | m_strFilterValue as a<br>number |

### Vftable `0x142e23b80` · subobject +0x0 · 1 slots

COL `0x14326e088` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf9930` | `CGameMenuItem::~CGameMenuItem` | - |

Vftable symbol(s): `??_7CGameMenuItem@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder)

