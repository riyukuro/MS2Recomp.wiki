# RTTI only (game types with no source view) (0-9 - D)

[Class Atlas](Class-Atlas) · [Class Atlas - rtti-only](Class-Atlas---rtti-only) · 311 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## _cef_browser_settings_t

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `_cef_browser_settings_t` · TD `0x143a9e558` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## _cef_key_event_t

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `_cef_key_event_t` · TD `0x143a91a40` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## _cef_main_args_t

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `_cef_main_args_t` · TD `0x143a9e5f0` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## _cef_mouse_event_t

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `_cef_mouse_event_t` · TD `0x143a91aa8` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## _cef_rect_t

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `_cef_rect_t` · TD `0x143a919d8` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## _cef_settings_t

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `_cef_settings_t` · TD `0x143a9e4e8` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## _cef_window_info_t

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `_cef_window_info_t` · TD `0x143a9e680` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## _com_error

**class** · size 0x20 (scan) · vftable `0x142f51f40` · source - (RTTI only) · status rtti-only

RTTI `_com_error` · TD `0x143a93168` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

### Vftable `0x142f51f40` · subobject +0x0 · 1 slots

COL `0x1432af8c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b03f0` | `_com_error::~_com_error` | - |

## `bool __cdecl NodeHelper::FindNode(class NiAVObject *, class NiAVObject *)'::`2'::SceneNodeFunctor

**class** · size unknown · bases `efd::MemObject` (RTTI) · namespace ``bool __cdecl NodeHelper::FindNode(NiAVObject *, NiAVObject *)'::`2'` · vftable `0x142f0c848` · source - (RTTI only) · status rtti-only

RTTI ``bool __cdecl NodeHelper::FindNode(class NiAVObject *, class NiAVObject *)'::`2'::SceneNodeFunctor` · TD `0x143a8a310` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f0c848` · subobject +0x0 · 1 slots

COL `0x1432989e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413fc180` | `FUN_1413fc180` | - |

## ASDragSlot

**class** · size 0x88 (scan) · bases `ASUIComponent`, `ASMovieClip`, `ASSprite`, `ASDisplayObjectContainer`, `ASInteractiveObject`, `ASDisplayObject`, `ASEventDispatcher`, `AScript`, `CPtred` (RTTI) · vftable `0x14311a5a0` · source - (RTTI only) · status rtti-only

RTTI `ASDragSlot` · TD `0x143aa02f0` · 1 RTTI vftables, 25 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 2 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 7 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 8 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 9 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311a5a0` · subobject +0x0 · 25 slots

COL `0x1432d1880` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f7210` | `ASDragSlot::~ASDragSlot` | - |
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

## ASGraphics

**class** · size 0x40 (scan) · bases `AScript`, `CPtred` (RTTI) · vftable `0x14311a670` · source - (RTTI only) · status rtti-only

RTTI `ASGraphics` · TD `0x143aa0898` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311a670` · subobject +0x0 · 1 slots

COL `0x1432d18a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f72d0` | `ASGraphics::~ASGraphics` | - |

## ASMDragTarget

**class** · size 0x88 (scan) · bases `ASDragSlot`, `ASUIComponent`, `ASMovieClip`, `ASSprite`, `ASDisplayObjectContainer`, `ASInteractiveObject`, `ASDisplayObject`, `ASEventDispatcher`, `AScript`, `CPtred` (RTTI) · vftable `0x143115488` · source - (RTTI only) · status rtti-only

RTTI `ASMDragTarget` · TD `0x143aa02c8` · 1 RTTI vftables, 25 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASDragSlot` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143115488` · subobject +0x0 · 25 slots

COL `0x1432d0368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e48c0` | `ASMDragTarget::~ASMDragTarget` | - |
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

## ASScene

**class** · size 0x88 (scan) · bases `ASGameEntity`, `ASUIComponent`, `ASMovieClip`, `ASSprite`, `ASDisplayObjectContainer`, `ASInteractiveObject`, `ASDisplayObject`, `ASEventDispatcher`, `AScript`, `CPtred` (RTTI) · vftable `0x14311a6c0` · source - (RTTI only) · status rtti-only

RTTI `ASScene` · TD `0x143aa0440` · 1 RTTI vftables, 26 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASGameEntity` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `ASUIComponent` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `ASMovieClip` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `ASSprite` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `ASDisplayObjectContainer` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `ASInteractiveObject` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 8 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 9 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 10 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311a6c0` · subobject +0x0 · 26 slots

COL `0x1432d1930` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f7480` | `ASScene::~ASScene` | - |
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

## ASTextFieldEx

**class** · size 0x40 (scan) · bases `AScript`, `CPtred` (RTTI) · vftable `0x143115898` · source - (RTTI only) · status rtti-only

RTTI `ASTextFieldEx` · TD `0x143aa0338` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143115898` · subobject +0x0 · 1 slots

COL `0x1432d05a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e52c0` | `ASTextFieldEx::~ASTextFieldEx` | - |

## ASTooltipManager

**class** · size 0x40 (scan) · bases `AScript`, `CPtred` (RTTI) · vftable `0x14310bbe0` · source - (RTTI only) · status rtti-only

RTTI `ASTooltipManager` · TD `0x143a9fe28` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14310bbe0` · subobject +0x0 · 1 slots

COL `0x1432ceb78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c64d0` | `ASTooltipManager::~ASTooltipManager` | - |

## ASURLRequest

**class** · size 0x40 (scan) · bases `AScript`, `CPtred` (RTTI) · vftable `0x143115ac8` · source - (RTTI only) · status rtti-only

RTTI `ASURLRequest` · TD `0x143aa0360` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143115ac8` · subobject +0x0 · 1 slots

COL `0x1432d0628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e5a30` | `ASURLRequest::~ASURLRequest` | - |

## ASVideoPlayer

**class** · size 0x80 (scan) · bases `ASVideo`, `ASDisplayObject`, `ASEventDispatcher`, `AScript`, `CPtred` (RTTI) · vftable `0x143116770` · source - (RTTI only) · status rtti-only

RTTI `ASVideoPlayer` · TD `0x143aa0488` · 1 RTTI vftables, 6 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ASVideo` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `ASDisplayObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `ASEventDispatcher` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143116770` · subobject +0x0 · 6 slots

COL `0x1432d0b80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e9a00` | `Unk_ASVideoPlayer::~Unk_ASVideoPlayer` | yes |
| 1 | `0x1422bf8c0` | `ASDisplayObject::vfunc_1` | yes |
| 2 | `0x1422bf840` | `ASDisplayObject::vfunc_2` | yes |
| 3 | `0x1422bfc60` | `ASDisplayObject::vfunc_3` | yes |
| 4 | `0x1422bfbd0` | `ASDisplayObject::vfunc_4` | yes |
| 5 | `0x1422c1560` | `ASDisplayObject::vfunc_5` | yes |

## AtlasRecord

**class** · size 0x28 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x14311b748` · source - (RTTI only) · status rtti-only

RTTI `AtlasRecord` · TD `0x143aa0ca0` · 1 RTTI vftables, 2 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b748` · subobject +0x0 · 2 slots

COL `0x1432d2430` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423038c0` | `AtlasRecord::~AtlasRecord` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

## CAchieveUIData::SpecialRewardDesc

**class** · size 0x30 (scan) · bases `CPtred` (RTTI) · namespace `CAchieveUIData` · vftable `0x142dacfd8` · source - (RTTI only) · status rtti-only

RTTI `CAchieveUIData::SpecialRewardDesc` · TD `0x143a67e20` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dacfd8` · subobject +0x0 · 1 slots

COL `0x1432526a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140941090` | `SpecialRewardDesc::CAchieveUIData::`<br>`~CAchieveUIData` | - |

## CBanTextChecker::CheckerErrStringPackage

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · namespace `CBanTextChecker` · vftable `0x142d12998` · source - (RTTI only) · status rtti-only

RTTI `CBanTextChecker::CheckerErrStringPackage` · TD `0x143a55210` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d12998` · subobject +0x0 · 1 slots

COL `0x143228b90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d5b0` | `CheckerErrStringPackage::CBanTextChecker:`<br>`:~CBanTextChecker` | - |

## CBlackMarketTable::StatInfo

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · namespace `CBlackMarketTable` · vftable `0x142ceded0` · source - (RTTI only) · status rtti-only

RTTI `CBlackMarketTable::StatInfo` · TD `0x143a544a0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ceded0` · subobject +0x0 · 1 slots

COL `0x1432269e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5ee0` | `StatInfo::CBlackMarketTable::`<br>`~CBlackMarketTable` | - |

## CBlackMarketTable::TabInfo

**class** · size 0x70 (scan) · bases `CPtred` (RTTI) · namespace `CBlackMarketTable` · vftable `0x142cedec0` · source - (RTTI only) · status rtti-only

RTTI `CBlackMarketTable::TabInfo` · TD `0x143a54470` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142cedec0` · subobject +0x0 · 1 slots

COL `0x143226968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5f20` | `TabInfo::CBlackMarketTable::`<br>`~CBlackMarketTable` | - |

## CCached<class efd::SmartPointer<class NiAVObject>>

**class** · size 0x50 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f2e168` · source - (RTTI only) · status rtti-only

RTTI `CCached<class efd::SmartPointer<class NiAVObject>>` · TD `0x143a8dd80` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f2e168` · subobject +0x0 · 2 slots

COL `0x1432a19a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14155c5c0` | `CCached::~CCached` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

## CCached<class efd::SmartPointer<class NiTexture>>

**class** · size 0x50 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f2e258` · source - (RTTI only) · status rtti-only

RTTI `CCached<class efd::SmartPointer<class NiTexture>>` · TD `0x143a8ddd0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f2e258` · subobject +0x0 · 2 slots

COL `0x1432a19c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14155c620` | `CCached::~CCached` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

## CCCharacterManagementPacket::Create

**class** · size 0x78 (scan) · bases `CPtred` (RTTI) · namespace `CCCharacterManagementPacket` · vftable `0x142f98ad0` · source - (RTTI only) · status rtti-only

RTTI `CCCharacterManagementPacket::Create` · TD `0x143a986e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f98ad0` · subobject +0x0 · 1 slots

COL `0x1432be238` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418e8090` | `Create::CCCharacterManagementPacket::`<br>`~CCCharacterManagementPacket` | - |

## CCharacterMeshMerger::TexNode

**class** · size 0x38 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · namespace `CCharacterMeshMerger` · vftable `0x142ea5de8` · source - (RTTI only) · status rtti-only

RTTI `CCharacterMeshMerger::TexNode` · TD `0x143a81d88` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ea5de8` · subobject +0x0 · 2 slots

COL `0x1432867a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14106a900` | `TexNode::CCharacterMeshMerger::`<br>`~CCharacterMeshMerger` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

## CCItemColoringPacket::ChangeColorItem

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · namespace `CCItemColoringPacket` · vftable `0x142cf1fb0` · source - (RTTI only) · status rtti-only

RTTI `CCItemColoringPacket::ChangeColorItem` · TD `0x143a54d98` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142cf1fb0` · subobject +0x0 · 1 slots

COL `0x143227f90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140203dd0` | `ChangeColorItem::CCItemColoringPacket::`<br>`~CCItemColoringPacket` | - |

## CCItemColoringPacket::ChangeColors

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · namespace `CCItemColoringPacket` · vftable `0x142fb6c48` · source - (RTTI only) · status rtti-only

RTTI `CCItemColoringPacket::ChangeColors` · TD `0x143a9a168` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fb6c48` · subobject +0x0 · 1 slots

COL `0x1432c2430` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419b3460` | `ChangeColors::CCItemColoringPacket::`<br>`~CCItemColoringPacket` | - |

## CClubDataTable::ClubBuffData

**class** · size 0x30 (scan) · bases `CPtred` (RTTI) · namespace `CClubDataTable` · vftable `0x142cf39c0` · source - (RTTI only) · status rtti-only

RTTI `CClubDataTable::ClubBuffData` · TD `0x143a550b8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142cf39c0` · subobject +0x0 · 1 slots

COL `0x143228850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402128a0` | `ClubBuffData::CClubDataTable::`<br>`~CClubDataTable` | - |

## CCMailPacket::GiftNew

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · namespace `CCMailPacket` · vftable `0x142f5f9f8` · source - (RTTI only) · status rtti-only

RTTI `CCMailPacket::GiftNew` · TD `0x143a94ae8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f5f9f8` · subobject +0x0 · 1 slots

COL `0x1432b2d08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141747790` | `GiftNew::CCMailPacket::~CCMailPacket` | - |

## CCMailPacket::MailNew

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CCMailPacket` · vftable `0x142f5fa08` · source - (RTTI only) · status rtti-only

RTTI `CCMailPacket::MailNew` · TD `0x143a94b18` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f5fa08` · subobject +0x0 · 1 slots

COL `0x1432b2d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417477d0` | `MailNew::CCMailPacket::~CCMailPacket` | - |

## CConditionCommon::CConditionDef

**class** · size 0x30 (scan) · bases `CPtred` (RTTI) · namespace `CConditionCommon` · vftable `0x142d19298` · source - (RTTI only) · status rtti-only

RTTI `CConditionCommon::CConditionDef` · TD `0x143a55b78` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d19298` · subobject +0x0 · 1 slots

COL `0x14322a068` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402a5d80` | `CConditionDef::CConditionCommon::`<br>`~CConditionCommon` | - |

## CCoupleEmotionData::AnimationData

**class** · size 0x68 (scan) · bases `CPtred` (RTTI) · namespace `CCoupleEmotionData` · vftable `0x142d20b18` · source - (RTTI only) · status rtti-only

RTTI `CCoupleEmotionData::AnimationData` · TD `0x143a564f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d20b18` · subobject +0x0 · 1 slots

COL `0x14322b278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c9240` | `AnimationData::CCoupleEmotionData::`<br>`~CCoupleEmotionData` | - |

## CCPetInfoPacket::Info

**class** · size 0xd8 (scan) · bases `CPtred` (RTTI) · namespace `CCPetInfoPacket` · vftable `0x142cf1fa0` · source - (RTTI only) · status rtti-only

RTTI `CCPetInfoPacket::Info` · TD `0x143a54d68` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142cf1fa0` · subobject +0x0 · 1 slots

COL `0x143227f10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140203e10` | `Info::CCPetInfoPacket::~CCPetInfoPacket` | - |

## CException

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CException` · TD `0x143a95468` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CFileException

**class** · size 0x20 (scan) · bases `CException`, `CObject` (RTTI) · vftable `0x142f633d8` · source - (RTTI only) · status rtti-only

RTTI `CFileException` · TD `0x143a95490` · 1 RTTI vftables, 8 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CException` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f633d8` · subobject +0x0 · 8 slots

COL `0x1432b4750` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748eec` | `FUN_142748eec` | - |
| 1 | `0x141772c40` | `CFileException::~CFileException` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x142748ed4` | `FUN_142748ed4` | - |
| 6 | `0x142748ef2` | `FUN_142748ef2` | - |
| 7 | `0x142748eda` | `FUN_142748eda` | - |

## CGameEventValueBattlePetSpawn::SpawnContext

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · namespace `CGameEventValueBattlePetSpawn` · vftable `0x142d492f0` · source - (RTTI only) · status rtti-only

RTTI `CGameEventValueBattlePetSpawn::SpawnContext` · TD `0x143a5bfb0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d492f0` · subobject +0x0 · 1 slots

COL `0x1432389f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14044abc0` | `SpawnContext::CGameEventValueBattlePetSpawn:`<br>`:~CGameEventValueBattlePetSpawn` | - |

## CGameEventValueIDIPEvent::IDIPEventContext

**class** · size 0x30 (scan) · bases `CPtred` (RTTI) · namespace `CGameEventValueIDIPEvent` · vftable `0x142d49300` · source - (RTTI only) · status rtti-only

RTTI `CGameEventValueIDIPEvent::IDIPEventContext` · TD `0x143a5c000` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d49300` · subobject +0x0 · 1 slots

COL `0x143238a70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14044ab40` | `IDIPEventContext::CGameEventValueIDIPEvent:`<br>`:~CGameEventValueIDIPEvent` | - |

## CGameEventValueItemTradeRestriction::RestrictionData

**class** · size 0x1c8 (scan) · bases `CPtred` (RTTI) · namespace `CGameEventValueItemTradeRestriction` · vftable `0x142d49310` · source - (RTTI only) · status rtti-only

RTTI `CGameEventValueItemTradeRestriction::RestrictionData` · TD `0x143a5c040` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d49310` · subobject +0x0 · 1 slots

COL `0x143238af0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14044ab80` | `RestrictionData::`<br>`CGameEventValueItemTradeRestriction::`<br>`~CGameEventValueItemTradeRestriction` | - |

## CGemTombStoneData::TModelAttr

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · namespace `CGemTombStoneData` · vftable `0x142d63548` · source - (RTTI only) · status rtti-only

RTTI `CGemTombStoneData::TModelAttr` · TD `0x143a5e560` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d63548` · subobject +0x0 · 1 slots

COL `0x14323ded0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af9c0` | `TModelAttr::CGemTombStoneData::`<br>`~CGemTombStoneData` | - |

## CGuildStorage::CGuildStroageHistory

**class** · size 0x80 (scan) · bases `CPtred` (RTTI) · namespace `CGuildStorage` · vftable `0x142d529d8` · source - (RTTI only) · status rtti-only

RTTI `CGuildStorage::CGuildStroageHistory` · TD `0x143a5c698` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d529d8` · subobject +0x0 · 1 slots

COL `0x1432399a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2d10` | `Unk_Sdd_2d10` | - |

## CGuildXmlData::GuildEvent

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CGuildXmlData` · vftable `0x142d52a78` · source - (RTTI only) · status rtti-only

RTTI `CGuildXmlData::GuildEvent` · TD `0x143a5c830` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d52a78` · subobject +0x0 · 1 slots

COL `0x143239e68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2f50` | `Unk_Sdd_2f50` | - |

## CGuildXmlData::GuildHouse

**class** · size 0x68 (scan) · bases `CPtred` (RTTI) · namespace `CGuildXmlData` · vftable `0x142d52a88` · source - (RTTI only) · status rtti-only

RTTI `CGuildXmlData::GuildHouse` · TD `0x143a5c860` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d52a88` · subobject +0x0 · 1 slots

COL `0x143239ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2f90` | `Unk_Sdd_2f90` | - |

## CGuildXmlData::GuildNpc

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · namespace `CGuildXmlData` · vftable `0x142d52a98` · source - (RTTI only) · status rtti-only

RTTI `CGuildXmlData::GuildNpc` · TD `0x143a5c890` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d52a98` · subobject +0x0 · 1 slots

COL `0x143239f68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2fd0` | `Unk_Sdd_2fd0` | - |

## CGuildXmlData::GuildProperty

**class** · size 0x70 (scan) · bases `CPtred` (RTTI) · namespace `CGuildXmlData` · vftable `0x142d52a58` · source - (RTTI only) · status rtti-only

RTTI `CGuildXmlData::GuildProperty` · TD `0x143a5c7c8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d52a58` · subobject +0x0 · 1 slots

COL `0x143239d68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f3010` | `Unk_Sdd_3010` | - |

## CGuildXmlData::GuildRaid

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CGuildXmlData` · vftable `0x142d52aa8` · source - (RTTI only) · status rtti-only

RTTI `CGuildXmlData::GuildRaid` · TD `0x143a5c8c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d52aa8` · subobject +0x0 · 1 slots

COL `0x143239fe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f3050` | `Unk_Sdd_3050` | - |

## CGuildXmlData::GuildRaidReward

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · namespace `CGuildXmlData` · vftable `0x142d52ab8` · source - (RTTI only) · status rtti-only

RTTI `CGuildXmlData::GuildRaidReward` · TD `0x143a5c8f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d52ab8` · subobject +0x0 · 1 slots

COL `0x14323a068` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f3090` | `Unk_Sdd_3090` | - |

## CGuildXmlData::GuildSkill

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · namespace `CGuildXmlData` · vftable `0x142d52a68` · source - (RTTI only) · status rtti-only

RTTI `CGuildXmlData::GuildSkill` · TD `0x143a5c800` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d52a68` · subobject +0x0 · 1 slots

COL `0x143239de8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f30d0` | `Unk_Sdd_30d0` | - |

## CItemDataTable::ItemTagParam

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CItemDataTable` · vftable `0x142d5f4e0` · source - (RTTI only) · status rtti-only

RTTI `CItemDataTable::ItemTagParam` · TD `0x143a5d578` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d5f4e0` · subobject +0x0 · 1 slots

COL `0x14323bfc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056f260` | `ItemTagParam::CItemDataTable::`<br>`~CItemDataTable` | - |

## CItemDefaultData::TDefaultItems

**class** · size 0x1d0 (scan) · bases `CPtred` (RTTI) · namespace `CItemDefaultData` · vftable `0x142d5fd08` · source - (RTTI only) · status rtti-only

RTTI `CItemDefaultData::TDefaultItems` · TD `0x143a5d9f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d5fd08` · subobject +0x0 · 1 slots

COL `0x14323c240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405877f0` | `TDefaultItems::CItemDefaultData::`<br>`~CItemDefaultData` | - |

## CItemEnchantLimitTable::EnchantLimit

**class** · size 0x20 (scan) · bases `CPtred` (RTTI) · namespace `CItemEnchantLimitTable` · vftable `0x142d603c0` · source - (RTTI only) · status rtti-only

RTTI `CItemEnchantLimitTable::EnchantLimit` · TD `0x143a5dd28` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d603c0` · subobject +0x0 · 1 slots

COL `0x14323c7e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14058f2f0` | `EnchantLimit::CItemEnchantLimitTable::`<br>`~CItemEnchantLimitTable` | - |

## CItemOptionTable::ProbabilityFromRank

**class** · size 0x30 (scan) · bases `CPtred` (RTTI) · namespace `CItemOptionTable` · vftable `0x142d691a8` · source - (RTTI only) · status rtti-only

RTTI `CItemOptionTable::ProbabilityFromRank` · TD `0x143a5f028` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d691a8` · subobject +0x0 · 1 slots

COL `0x14323f840` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140608190` | `ProbabilityFromRank::CItemOptionTable::`<br>`~CItemOptionTable` | - |

## CJobConditionTable::NpcJobData

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CJobConditionTable` · vftable `0x142d6ca20` · source - (RTTI only) · status rtti-only

RTTI `CJobConditionTable::NpcJobData` · TD `0x143a603c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d6ca20` · subobject +0x0 · 1 slots

COL `0x1432412b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406369a0` | `NpcJobData::CJobConditionTable::`<br>`~CJobConditionTable` | - |

## CKeyTable::stKeyData

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · namespace `CKeyTable` · vftable `0x142f12dd0` · source - (RTTI only) · status rtti-only

RTTI `CKeyTable::stKeyData` · TD `0x143a8abe8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f12dd0` · subobject +0x0 · 1 slots

COL `0x14329a130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141436340` | `stKeyData::CKeyTable::~CKeyTable` | - |

## ClassFunHandler<class TFunctor<bool, class ParamList<struct HWND__*, class EmptyParam>>, class CUIService *, bool (__cdecl CUIService::*)(struct HWND__*)>

**class** · size 0x20 (scan) · bases `FunctorImpl<bool, class ParamList<struct HWND__*, class EmptyParam>>`, `FunctorImplBase<bool>` (RTTI) · vftable `0x142fe2640` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<bool, class ParamList<struct HWND__*, class EmptyParam>>, class CUIService *, bool (__cdecl CUIService::*)(struct HWND__*)>` · TD `0x143a9cc30` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<bool,`<br>`class ParamList<`<br>`struct HWND__*, class`<br>`EmptyParam>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`bool>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fe2640` · subobject +0x0 · 3 slots

COL `0x1432c88e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aee5f0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x141aeeda0` | `ClassFunHandler::Clone` | - |
| 2 | `0x141aee560` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<int, class EmptyParam>, class CMeratMarketMan *, int (__cdecl CMeratMarketMan::*)(void)>

**class** · size 0x18 (scan) · bases `FunctorImpl<int, class EmptyParam>`, `FunctorImplBase<int>` (RTTI) · vftable `0x142e23c18` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<int, class EmptyParam>, class CMeratMarketMan *, int (__cdecl CMeratMarketMan::*)(void)>` · TD `0x143a750d0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<int,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e23c18` · subobject +0x0 · 3 slots

COL `0x14326e400` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf9630` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x140cf9a30` | `ClassFunHandler::Clone` | - |
| 2 | `0x140cf94c0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<int, class EmptyParam>, class UIChangeJobDialog *, int (__cdecl UIChangeJobDialog::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<int, class EmptyParam>`, `FunctorImplBase<int>` (RTTI) · vftable `0x142e23cb8` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<int, class EmptyParam>, class UIChangeJobDialog *, int (__cdecl UIChangeJobDialog::*)(void)>` · TD `0x143a75300` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<int,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e23cb8` · subobject +0x0 · 3 slots

COL `0x14326e6a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf9670` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x140cf9a80` | `ClassFunHandler::Clone` | - |
| 2 | `0x140cf94e0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<int, class EmptyParam>, class UIDailyMissionDialog *, int (__cdecl UIDailyMissionDialog::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<int, class EmptyParam>`, `FunctorImplBase<int>` (RTTI) · vftable `0x142e23c98` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<int, class EmptyParam>, class UIDailyMissionDialog *, int (__cdecl UIDailyMissionDialog::*)(void)>` · TD `0x143a75290` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<int,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e23c98` · subobject +0x0 · 3 slots

COL `0x14326e620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf96b0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x140cf9ad0` | `ClassFunHandler::Clone` | - |
| 2 | `0x140cf9510` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<int, class EmptyParam>, class UILevelUpPackageDialog *, int (__cdecl UILevelUpPackageDialog::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<int, class EmptyParam>`, `FunctorImplBase<int>` (RTTI) · vftable `0x142e23c38` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<int, class EmptyParam>, class UILevelUpPackageDialog *, int (__cdecl UILevelUpPackageDialog::*)(void)>` · TD `0x143a75140` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<int,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e23c38` · subobject +0x0 · 3 slots

COL `0x14326e488` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf96f0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x140cf9b20` | `ClassFunHandler::Clone` | - |
| 2 | `0x140cf9540` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<int, class EmptyParam>, class UIMentoringDialog *, int (__cdecl UIMentoringDialog::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<int, class EmptyParam>`, `FunctorImplBase<int>` (RTTI) · vftable `0x142e23c78` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<int, class EmptyParam>, class UIMentoringDialog *, int (__cdecl UIMentoringDialog::*)(void)>` · TD `0x143a75220` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<int,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e23c78` · subobject +0x0 · 3 slots

COL `0x14326e598` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf9730` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x140cf9b70` | `ClassFunHandler::Clone` | - |
| 2 | `0x140cf9570` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<int, class EmptyParam>, class UIPaybackDialog *, int (__cdecl UIPaybackDialog::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<int, class EmptyParam>`, `FunctorImplBase<int>` (RTTI) · vftable `0x142e23cd8` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<int, class EmptyParam>, class UIPaybackDialog *, int (__cdecl UIPaybackDialog::*)(void)>` · TD `0x143a75370` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<int,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e23cd8` · subobject +0x0 · 3 slots

COL `0x14326e730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf9770` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x140cf9bc0` | `ClassFunHandler::Clone` | - |
| 2 | `0x140cf95a0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<int, class EmptyParam>, class UITimeRunEventDialog *, int (__cdecl UITimeRunEventDialog::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<int, class EmptyParam>`, `FunctorImplBase<int>` (RTTI) · vftable `0x142e23c58` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<int, class EmptyParam>, class UITimeRunEventDialog *, int (__cdecl UITimeRunEventDialog::*)(void)>` · TD `0x143a751b0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<int,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e23c58` · subobject +0x0 · 3 slots

COL `0x14326e510` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf97b0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x140cf9c10` | `ClassFunHandler::Clone` | - |
| 2 | `0x140cf95d0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<unsigned int, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class EmptyParam>>>, class CEffectService *, unsigned int (__cdecl CEffectService::*)(class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &)>

**class** · size 0x20 (scan) · bases `FunctorImpl<unsigned int, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class EmptyParam>>>`, `FunctorImplBase<unsigned int>` (RTTI) · vftable `0x142ebbaf0` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<unsigned int, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class EmptyParam>>>, class CEffectService *, unsigned int (__cdecl CEffectService::*)(class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &)>` · TD `0x143a837d0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<unsigned`<br>`int, class ParamList<`<br>`class ATL::CStringT<`<br>`char, class`<br>`StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`> const &, class`<br>`ParamList<class ATL:`<br>`:CStringT<char,`<br>`class StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`> const &, class`<br>`EmptyParam>>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`unsigned int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ebbaf0` · subobject +0x0 · 3 slots

COL `0x14328a9e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411b0ed0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x1411b1870` | `ClassFunHandler::Clone` | - |
| 2 | `0x1411b0dc0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<unsigned long, class ParamList<unsigned long, class ParamList<unsigned char *, class ParamList<unsigned long, class ParamList<unsigned char **, class ParamList<unsigned long, class EmptyParam>>>>>>, class CFileSystem *, unsigned long (__cdecl CFileSystem::*)(unsigned long, unsigned char *, unsigned long, unsigned char **, unsigned long)>

**class** · size 0x18 (scan) · bases `FunctorImpl<unsigned long, class ParamList<unsigned long, class ParamList<unsigned char *, class ParamList<unsigned long, class ParamList<unsigned char **, class ParamList<unsigned long, class EmptyParam>>>>>>`, `FunctorImplBase<unsigned long>` (RTTI) · vftable `0x142d33d28` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<unsigned long, class ParamList<unsigned long, class ParamList<unsigned char *, class ParamList<unsigned long, class ParamList<unsigned char **, class ParamList<unsigned long, class EmptyParam>>>>>>, class CFileSystem *, unsigned long (__cdecl CFileSystem::*)(unsigned long, unsigned char *, unsigned long, unsigned char **, unsigned long)>` · TD `0x143a598f0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<unsigned`<br>`long, class ParamList<`<br>`unsigned long, class`<br>`ParamList<unsigned`<br>`char *, class`<br>`ParamList<unsigned`<br>`long, class ParamList<`<br>`unsigned char **,`<br>`class ParamList<`<br>`unsigned long, class`<br>`EmptyParam>>>>>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`unsigned long>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d33d28` · subobject +0x0 · 3 slots

COL `0x1432320c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8830` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x1403a90d0` | `ClassFunHandler::Clone` | - |
| 2 | `0x1403a84d0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class CAutoFindTaxiStation *, void (__cdecl CAutoFindTaxiStation::*)(void)>

**class** · size 0x18 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142dbfbe0` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class CAutoFindTaxiStation *, void (__cdecl CAutoFindTaxiStation::*)(void)>` · TD `0x143a69ef0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dbfbe0` · subobject +0x0 · 3 slots

COL `0x143257780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f21d0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x1409f2330` | `ClassFunHandler::Clone` | - |
| 2 | `0x1409f21b0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class CEffectService *, void (__cdecl CEffectService::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142ebbb10` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class CEffectService *, void (__cdecl CEffectService::*)(void)>` · TD `0x143a83920` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ebbb10` · subobject +0x0 · 3 slots

COL `0x14328aa68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411b0f10` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x1411b18c0` | `ClassFunHandler::Clone` | - |
| 2 | `0x1411b0e00` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class CFlyByCameraMode *, void (__cdecl CFlyByCameraMode::*)(void)>

**class** · size 0x18 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142ec3910` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class CFlyByCameraMode *, void (__cdecl CFlyByCameraMode::*)(void)>` · TD `0x143a84640` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ec3910` · subobject +0x0 · 3 slots

COL `0x14328c918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121ff50` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x1412200d0` | `ClassFunHandler::Clone` | - |
| 2 | `0x14121fec0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class CGameOption *, void (__cdecl CGameOption::*)(void)>

**class** · size 0x18 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142ec70b0` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class CGameOption *, void (__cdecl CGameOption::*)(void)>` · TD `0x143a84d40` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ec70b0` · subobject +0x0 · 3 slots

COL `0x14328d790` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141245990` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x141245a50` | `ClassFunHandler::Clone` | - |
| 2 | `0x141245970` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class CNifLoadingService *, void (__cdecl CNifLoadingService::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142f2e288` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class CNifLoadingService *, void (__cdecl CNifLoadingService::*)(void)>` · TD `0x143a8dee0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f2e288` · subobject +0x0 · 3 slots

COL `0x1432a1c28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14155c680` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x14155cee0` | `ClassFunHandler::Clone` | - |
| 2 | `0x14155c570` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class COptimizer *, void (__cdecl COptimizer::*)(void)>

**class** · size 0x18 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142fff020` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class COptimizer *, void (__cdecl COptimizer::*)(void)>` · TD `0x143a9f590` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fff020` · subobject +0x0 · 3 slots

COL `0x1432cd6f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bf99d0` | `Unk_WsVa18::~Unk_WsVa18` | - |
| 1 | `0x141bfb7c0` | `ClassFunHandler::Clone` | - |
| 2 | `0x141bf9900` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class CUIService *, void (__cdecl CUIService::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142fe2660` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class CUIService *, void (__cdecl CUIService::*)(void)>` · TD `0x143a9ccc0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fe2660` · subobject +0x0 · 3 slots

COL `0x1432c8968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aee5b0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x141aeed50` | `ClassFunHandler::Clone` | - |
| 2 | `0x141aee530` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class EntityWorldManager *, void (__cdecl EntityWorldManager::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142ebe270` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class EntityWorldManager *, void (__cdecl EntityWorldManager::*)(void)>` · TD `0x143a83f20` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ebe270` · subobject +0x0 · 3 slots

COL `0x14328b780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411d78d0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x1411d7e50` | `ClassFunHandler::Clone` | - |
| 2 | `0x1411d7890` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class MS2RenderService *, void (__cdecl MS2RenderService::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142f25498` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class MS2RenderService *, void (__cdecl MS2RenderService::*)(void)>` · TD `0x143a8d0b0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f25498` · subobject +0x0 · 3 slots

COL `0x14329f8a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efb30` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x1414f03f0` | `ClassFunHandler::Clone` | - |
| 2 | `0x1414efa00` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class MS2SceneGraphService *, void (__cdecl MS2SceneGraphService::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142f267b0` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class MS2SceneGraphService *, void (__cdecl MS2SceneGraphService::*)(void)>` · TD `0x143a8d320` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f267b0` · subobject +0x0 · 3 slots

COL `0x14329fec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414fc320` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x1414fcbd0` | `ClassFunHandler::Clone` | - |
| 2 | `0x1414fc0a0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class UIGameMenuDialog *, void (__cdecl UIGameMenuDialog::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142e23bf8` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class UIGameMenuDialog *, void (__cdecl UIGameMenuDialog::*)(void)>` · TD `0x143a75060` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e23bf8` · subobject +0x0 · 3 slots

COL `0x14326e378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf97f0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x140cf9c60` | `ClassFunHandler::Clone` | - |
| 2 | `0x140cf9600` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class EmptyParam>, class WorldService *, void (__cdecl WorldService::*)(void)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class EmptyParam>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142fff000` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class EmptyParam>, class WorldService *, void (__cdecl WorldService::*)(void)>` · TD `0x143a9f520` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class EmptyParam>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fff000` · subobject +0x0 · 3 slots

COL `0x1432cd668` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bf9a10` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x141bfb810` | `ClassFunHandler::Clone` | - |
| 2 | `0x141bf9920` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class EmptyParam>>, class CNodeViewerDlg *, void (__cdecl CNodeViewerDlg::*)(class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>)>

**class** · size 0x18 (scan) · bases `FunctorImpl<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class EmptyParam>>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142e12678` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class EmptyParam>>, class CNodeViewerDlg *, void (__cdecl CNodeViewerDlg::*)(class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>)>` · TD `0x143a731a0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class ParamList<`<br>`class ATL::CStringT<`<br>`char, class`<br>`StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`>, class EmptyParam>`<br>`>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e12678` · subobject +0x0 · 3 slots

COL `0x14326a360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c7faf0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x140c7fbd0` | `ClassFunHandler::Clone` | - |
| 2 | `0x140c7fa90` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<struct _FILETIME, class EmptyParam>>>, class CFileSystem *, void (__cdecl CFileSystem::*)(class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, struct _FILETIME)>

**class** · size 0x18 (scan) · bases `FunctorImpl<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<struct _FILETIME, class EmptyParam>>>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142f46870` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<struct _FILETIME, class EmptyParam>>>, class CFileSystem *, void (__cdecl CFileSystem::*)(class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, struct _FILETIME)>` · TD `0x143a921a0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class ParamList<`<br>`class ATL::CStringT<`<br>`char, class`<br>`StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`>, class ParamList<`<br>`struct _FILETIME,`<br>`class EmptyParam>>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f46870` · subobject +0x0 · 3 slots

COL `0x1432ad5a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141629520` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x1416299d0` | `ClassFunHandler::Clone` | - |
| 2 | `0x1416293d0` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class ParamList<int, class EmptyParam>>, class UISceneLogin *, void (__cdecl UISceneLogin::*)(int)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class ParamList<int, class EmptyParam>>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142fe03c0` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class ParamList<int, class EmptyParam>>, class UISceneLogin *, void (__cdecl UISceneLogin::*)(int)>` · TD `0x143a9c8e0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class ParamList<int,`<br>`class EmptyParam>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fe03c0` · subobject +0x0 · 3 slots

COL `0x1432c8188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ad0260` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x141ad0340` | `ClassFunHandler::Clone` | - |
| 2 | `0x141ad0220` | `ClassFunHandler::Invoke` | - |

## ClassFunHandler<class TFunctor<void, class ParamList<void *, class EmptyParam>>, class CFilePreload *, void (__cdecl CFilePreload::*)(void *)>

**class** · size 0x20 (scan) · bases `FunctorImpl<void, class ParamList<void *, class EmptyParam>>`, `FunctorImplBase<void>` (RTTI) · vftable `0x142ec2448` · source - (RTTI only) · status rtti-only

RTTI `ClassFunHandler<class TFunctor<void, class ParamList<void *, class EmptyParam>>, class CFilePreload *, void (__cdecl CFilePreload::*)(void *)>` · TD `0x143a843d0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<void,`<br>`class ParamList<void`<br>`*, class EmptyParam>`<br>`>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ec2448` · subobject +0x0 · 3 slots

COL `0x14328c288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412150e0` | `ClassFunHandler::~ClassFunHandler` | yes |
| 1 | `0x141215580` | `ClassFunHandler::Clone` | - |
| 2 | `0x141214fd0` | `ClassFunHandler::Invoke` | - |

## CListBox

**class** · size 0xe8 (scan) · bases `CWnd`, `CCmdTarget`, `CObject` (RTTI) · vftable `0x142f84df8` · source - (RTTI only) · status rtti-only

RTTI `CListBox` · TD `0x143a971e0` · 1 RTTI vftables, 98 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f84df8` · subobject +0x0 · 98 slots

COL `0x1432ba2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748f46` | `FUN_142748f46` | - |
| 1 | `0x141854d60` | `CListBox::~CListBox` | - |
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
| 23 | `0x14274895e` | `FUN_14274895e` | - |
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
| 75 | `0x142748f82` | `FUN_142748f82` | - |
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
| 91 | `0x142748f4c` | `FUN_142748f4c` | - |
| 92 | `0x142748f58` | `FUN_142748f58` | - |
| 93 | `0x142748f5e` | `FUN_142748f5e` | - |
| 94 | `0x142748f64` | `FUN_142748f64` | - |
| 95 | `0x142748f6a` | `FUN_142748f6a` | - |
| 96 | `0x142748f70` | `FUN_142748f70` | - |
| 97 | `0x142748f76` | `FUN_142748f76` | - |

## CLoadingImageTable::LoadingImage

**class** · size 0x68 (scan) · bases `CPtred` (RTTI) · namespace `CLoadingImageTable` · vftable `0x142e2bed8` · source - (RTTI only) · status rtti-only

RTTI `CLoadingImageTable::LoadingImage` · TD `0x143a75e38` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e2bed8` · subobject +0x0 · 1 slots

COL `0x14326f990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d47820` | `LoadingImage::CLoadingImageTable::`<br>`~CLoadingImageTable` | - |

## CLoadingImageTable::LoadingMovie

**class** · size 0x30 (scan) · bases `CPtred` (RTTI) · namespace `CLoadingImageTable` · vftable `0x142e2bee8` · source - (RTTI only) · status rtti-only

RTTI `CLoadingImageTable::LoadingMovie` · TD `0x143a75e70` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e2bee8` · subobject +0x0 · 1 slots

COL `0x14326fa10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d47860` | `LoadingMovie::CLoadingImageTable::`<br>`~CLoadingImageTable` | - |

## CLua::CLuaContext::CLuaLock

**class** · size 0x38 (scan) · bases `CLockCriticalSection`, `_RTL_CRITICAL_SECTION` (RTTI) · namespace `CLua::CLuaContext` · vftable `0x142d747b8` · source - (RTTI only) · status rtti-only

RTTI `CLua::CLuaContext::CLuaLock` · TD `0x143a60a08` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CLockCriticalSection` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `_RTL_CRITICAL_SECTION` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d747b8` · subobject +0x0 · 3 slots

COL `0x143242470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14067bbf0` | `CLuaLock::CLuaContext::CLua::~CLua` | - |
| 1 | `0x1406729c0` | `CLua::CLuaContext::CLuaLock::vfunc_1` | - |
| 2 | `0x140672a20` | `CLua::CLuaContext::CLuaLock::vfunc_2` | - |

## CMasteryTable::DifferentialFactor

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CMasteryTable` · vftable `0x142d71758` · source - (RTTI only) · status rtti-only

RTTI `CMasteryTable::DifferentialFactor` · TD `0x143a60918` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d71758` · subobject +0x0 · 1 slots

COL `0x143242278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14066dc20` | `DifferentialFactor::CMasteryTable::`<br>`~CMasteryTable` | - |

## CMasteryTable::Mastery

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · namespace `CMasteryTable` · vftable `0x142d71748` · source - (RTTI only) · status rtti-only

RTTI `CMasteryTable::Mastery` · TD `0x143a608e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d71748` · subobject +0x0 · 1 slots

COL `0x1432421f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14066dc60` | `Mastery::CMasteryTable::~CMasteryTable` | - |

## CMentorPairModePacket::CPairMode

**class** · size 0x18 (scan) · bases `CInOutStreamInterface` (RTTI) · namespace `CMentorPairModePacket` · vftable `0x142d76e38` · source - (RTTI only) · status rtti-only

RTTI `CMentorPairModePacket::CPairMode` · TD `0x143a61310` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInOutStreamInterface` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d76e38` · subobject +0x0 · 2 slots

COL `0x143243c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14069b600` | `CMentorPairModePacket::CPairMode::vfunc_0` | - |
| 1 | `0x14069b5a0` | `CMentorPairModePacket::CPairMode::vfunc_1` | - |

## CMenu

**class** · size 0x10 (scan) · bases `CObject` (RTTI) · vftable `0x142ff7e68` · source - (RTTI only) · status rtti-only

RTTI `CMenu` · TD `0x143a9e9d0` · 1 RTTI vftables, 7 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ff7e68` · subobject +0x0 · 7 slots

COL `0x1432cc080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1427490fc` | `FUN_1427490fc` | - |
| 1 | `0x141b93cf0` | `CMenu::~CMenu` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x14274910e` | `FUN_14274910e` | - |
| 6 | `0x142749114` | `FUN_142749114` | - |

## CMeratMarketPacket::UgcAddProduct

**class** · size 0x48 (scan) · bases `CMeratMarketPacket::UgcAddProductBase`, `CPtred` (RTTI) · namespace `CMeratMarketPacket` · vftable `0x142ee92f0` · source - (RTTI only) · status rtti-only

RTTI `CMeratMarketPacket::UgcAddProduct` · TD `0x143a874e0` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMeratMarketPacket:`<br>`:UgcAddProductBase` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ee92f0` · subobject +0x0 · 3 slots

COL `0x143291a58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14131d330` | `UgcAddProduct::CMeratMarketPacket::`<br>`~CMeratMarketPacket` | - |
| 1 | `0x1401fe630` | `CMeratMarketPacket::UgcAddProduct::`<br>`vfunc_1` | - |
| 2 | `0x1401fe680` | `CMeratMarketPacket::UgcAddProduct::`<br>`vfunc_2` | - |

## CMeratMarketPacket::UgcAddProductBase

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · namespace `CMeratMarketPacket` · vftable `0x142ee92d0` · source - (RTTI only) · status rtti-only

RTTI `CMeratMarketPacket::UgcAddProductBase` · TD `0x143a874a0` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ee92d0` · subobject +0x0 · 3 slots

COL `0x1432919d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14131d370` | `UgcAddProductBase::CMeratMarketPacket::`<br>`~CMeratMarketPacket` | - |
| 1 | `0x1401fe3d0` | `CMeratMarketPacket::UgcAddProductBase::`<br>`vfunc_1` | - |
| 2 | `0x1401fe4a0` | `CMeratMarketPacket::UgcAddProductBase::`<br>`vfunc_2` | - |

## CMeratMarketPacket::UgcResaleProduct

**class** · size 0x48 (scan) · bases `CMeratMarketPacket::UgcAddProductBase`, `CPtred` (RTTI) · namespace `CMeratMarketPacket` · vftable `0x142ee9310` · source - (RTTI only) · status rtti-only

RTTI `CMeratMarketPacket::UgcResaleProduct` · TD `0x143a87518` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMeratMarketPacket:`<br>`:UgcAddProductBase` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ee9310` · subobject +0x0 · 3 slots

COL `0x143291ae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14131d3b0` | `UgcResaleProduct::CMeratMarketPacket::`<br>`~CMeratMarketPacket` | - |
| 1 | `0x1401fe6e0` | `CMeratMarketPacket::UgcResaleProduct::`<br>`vfunc_1` | - |
| 2 | `0x1401fe730` | `CMeratMarketPacket::UgcResaleProduct::`<br>`vfunc_2` | - |

## CMesoMarketProduct

**class** · size 0x58 (scan) · bases `CPtred` (RTTI) · vftable `0x142d78378` · source - (RTTI only) · status rtti-only

RTTI `CMesoMarketProduct` · TD `0x143a61640` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d78378` · subobject +0x0 · 1 slots

COL `0x1432444b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406aee40` | `CMesoMarketProduct::~CMesoMarketProduct` | - |

## CMFCPropertyGridProperty

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CMFCPropertyGridProperty` · TD `0x143a972d0` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CNMCOClientObject

**class** · size 0x1f0 (scan) · bases `CNMSingleton<class CNMCOClientObject>` (RTTI) · vftable `0x142f435c8` · source - (RTTI only) · status rtti-only

RTTI `CNMCOClientObject` · TD `0x143a91658` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSingleton<class`<br>`CNMCOClientObject>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f435c8` · subobject +0x0 · 1 slots

COL `0x1432ab7e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4d10` | `FUN_1415f4d10` | - |

## CNMCSChatSession

**class** · size 0x1d8 (scan) · bases `CNMGSGeneralSession` (RTTI) · vftable `0x142f435e8` · source - (RTTI only) · status rtti-only

RTTI `CNMCSChatSession` · TD `0x143a916b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMGSGeneralSession` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f435e8` · subobject +0x0 · 1 slots

COL `0x1432ab8d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f52d0` | `FUN_1415f52d0` | - |

## CNMFDSFileDownloadSession

**class** · size 0x1d8 (scan) · bases `CNMGSGeneralSession` (RTTI) · vftable `0x142f436d8` · source - (RTTI only) · status rtti-only

RTTI `CNMFDSFileDownloadSession` · TD `0x143a917b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMGSGeneralSession` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f436d8` · subobject +0x0 · 1 slots

COL `0x1432abbc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6490` | `FUN_1415f6490` | - |

## CNMFUSFileUploadSession

**class** · size 0x1d8 (scan) · bases `CNMGSGeneralSession` (RTTI) · vftable `0x142f436e8` · source - (RTTI only) · status rtti-only

RTTI `CNMFUSFileUploadSession` · TD `0x143a917e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMGSGeneralSession` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f436e8` · subobject +0x0 · 1 slots

COL `0x1432abc48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6610` | `FUN_1415f6610` | - |

## CNMGSGeneralSession

**class** · size 0x1d8 (scan) · vftable `0x142f435d8` · source - (RTTI only) · status rtti-only

RTTI `CNMGSGeneralSession` · TD `0x143a91680` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

### Vftable `0x142f435d8` · subobject +0x0 · 1 slots

COL `0x1432ab860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6950` | `FUN_1415f6950` | - |

## CNMSingleton<class CNMCOClientObject>

**class** · size 0x8 (scan) · vftable `0x142f435b8` · source - (RTTI only) · status rtti-only

RTTI `CNMSingleton<class CNMCOClientObject>` · TD `0x143a8df90` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f435b8` · subobject +0x0 · 1 slots

COL `0x1432a1db0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f47d0` | `NMScalarDelete_1415f47d0` | - |

## CNMSingleton<class CNMManager>

**class** · size 0x8 (scan) · vftable `0x142f436b8` · source - (RTTI only) · status rtti-only

RTTI `CNMSingleton<class CNMManager>` · TD `0x143a91778` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f436b8` · subobject +0x0 · 1 slots

COL `0x1432abba0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4810` | `NMScalarDelete_1415f4810` | - |

## CNMWSWBSession

**class** · size 0x1d8 (scan) · bases `CNMGSGeneralSession` (RTTI) · vftable `0x142f436f8` · source - (RTTI only) · status rtti-only

RTTI `CNMWSWBSession` · TD `0x143a91810` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMGSGeneralSession` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f436f8` · subobject +0x0 · 1 slots

COL `0x1432abcc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9210` | `FUN_1415f9210` | - |

## CNpcData::NodeCollision

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · namespace `CNpcData` · vftable `0x142d7b918` · source - (RTTI only) · status rtti-only

RTTI `CNpcData::NodeCollision` · TD `0x143a61b18` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d7b918` · subobject +0x0 · 1 slots

COL `0x1432452c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406d63f0` | `NodeCollision::CNpcData::~CNpcData` | - |

## CObject

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObject` · TD `0x143a68ca0` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class AdditionalLevelData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class AdditionalLevelData>` · TD `0x143a53d18` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CAchieve>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CAchieve>` · TD `0x143a53880` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CAchieveCondition>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CAchieveCondition>` · TD `0x143a537f8` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CAchieveData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CAchieveData>` · TD `0x143a539d0` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CFieldData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CFieldData>` · TD `0x143a578b0` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CItemData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CItemData>` · TD `0x143a5d1f0` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CNpcData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CNpcData>` · TD `0x143a61a58` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CObjectData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CObjectData>` · TD `0x143a62060` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CRideeData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CRideeData>` · TD `0x143a63498` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CSystemMailContent>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CSystemMailContent>` · TD `0x143a65fe8` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class Cube>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class Cube>` · TD `0x143a671b8` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CubeOwner>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CubeOwner>` · TD `0x143a67138` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class CUserConditionEventData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class CUserConditionEventData>` · TD `0x143a674d0` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class HideAndSeek::ObjectData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class HideAndSeek::ObjectData>` · TD `0x143a5c9d8` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectCount<class SkillData>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CObjectCount<class SkillData>` · TD `0x143a64598` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CObjectDataTable::Display

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CObjectDataTable` · vftable `0x142d80218` · source - (RTTI only) · status rtti-only

RTTI `CObjectDataTable::Display` · TD `0x143a62130` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d80218` · subobject +0x0 · 1 slots

COL `0x143246228` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14070cf70` | `Display::CObjectDataTable::`<br>`~CObjectDataTable` | - |

## Common::Constants::Object

**class** · size 0x50 (scan) · namespace `Common::Constants` · vftable `0x142d1ea80` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Object` · TD `0x143a55d68` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, size-scan

### Vftable `0x142d1ea80` · subobject +0x0 · 2 slots

COL `0x14322a370` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402bec10` | `Object::Constants::Common::~Common` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<__int64>

**class** · size 0x60 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eb28` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<__int64>` · TD `0x143a56120` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eb28` · subobject +0x0 · 2 slots

COL `0x14322ab30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be950` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<bool>

**class** · size 0x58 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eb88` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<bool>` · TD `0x143a561b8` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eb88` · subobject +0x0 · 2 slots

COL `0x14322ac30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be990` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>

**class** · size 0x60 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eb10` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>` · TD `0x143a560b0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eb10` · subobject +0x0 · 2 slots

COL `0x14322aab0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be810` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>>

**class** · size 0x60 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1ebb8` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>>` · TD `0x143a561f0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1ebb8` · subobject +0x0 · 2 slots

COL `0x14322acb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be850` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<class efd::Point3>

**class** · size 0x68 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eaf8` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<class efd::Point3>` · TD `0x143a56068` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eaf8` · subobject +0x0 · 2 slots

COL `0x14322aa30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be910` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<class std::vector<int, class std::allocator<int>>>

**class** · size 0x80 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1ebd0` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<class std::vector<int, class std::allocator<int>>>` · TD `0x143a56270` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1ebd0` · subobject +0x0 · 2 slots

COL `0x14322ad30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be890` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<class std::vector<unsigned int, class std::allocator<unsigned int>>>

**class** · size 0x80 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eb70` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<class std::vector<unsigned int, class std::allocator<unsigned int>>>` · TD `0x143a56160` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eb70` · subobject +0x0 · 2 slots

COL `0x14322abb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be8d0` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<float>

**class** · size 0x58 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eab0` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<float>` · TD `0x143a55fc0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eab0` · subobject +0x0 · 2 slots

COL `0x14322a8b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be710` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<int>

**class** · size 0x58 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eac8` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<int>` · TD `0x143a55ff8` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eac8` · subobject +0x0 · 2 slots

COL `0x14322a930` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be650` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<struct MS2Color>

**class** · size 0x58 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1ec28` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<struct MS2Color>` · TD `0x143a56300` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1ec28` · subobject +0x0 · 2 slots

COL `0x14322ae30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be750` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<struct MS2Colors>

**class** · size 0x90 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1ec40` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<struct MS2Colors>` · TD `0x143a56340` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1ec40` · subobject +0x0 · 2 slots

COL `0x14322aeb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be790` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<struct MS2Tick>

**class** · size 0x58 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1ea98` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<struct MS2Tick>` · TD `0x143a55f80` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1ea98` · subobject +0x0 · 2 slots

COL `0x14322a830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be7d0` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<unsigned int>

**class** · size 0x58 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eae0` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<unsigned int>` · TD `0x143a56030` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eae0` · subobject +0x0 · 2 slots

COL `0x14322a9b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be690` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<unsigned long>

**class** · size 0x58 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1ec88` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<unsigned long>` · TD `0x143a56380` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1ec88` · subobject +0x0 · 2 slots

COL `0x14322af30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be6d0` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Value<unsigned short>

**class** · size 0x58 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1ebe8` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Value<unsigned short>` · TD `0x143a562c8` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1ebe8` · subobject +0x0 · 2 slots

COL `0x14322adb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be610` | `Value::~Value` | - |
| 1 | `0x1402b7530` | `Common::Constants::Object::vfunc_1` | - |

## Common::Constants::Values<__int64>

**class** · size 0x70 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eb58` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Values<__int64>` · TD `0x143a55dd0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eb58` · subobject +0x0 · 2 slots

COL `0x14322a468` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402bead0` | `Values::~Values` | - |
| 1 | `0x1402c3730` | `Values::vfunc_1` | - |

## Common::Constants::Values<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>

**class** · size 0x70 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1ec70` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Values<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>` · TD `0x143a55ec0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1ec70` · subobject +0x0 · 2 slots

COL `0x14322a660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402bea90` | `Values::~Values` | - |
| 1 | `0x1402c3700` | `Values::vfunc_1` | - |

## Common::Constants::Values<int>

**class** · size 0x70 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eb40` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Values<int>` · TD `0x143a55d98` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eb40` · subobject +0x0 · 2 slots

COL `0x14322a3e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be9d0` | `Values::~Values` | - |
| 1 | `0x1402c3670` | `Values::vfunc_1` | - |

## Common::Constants::Values<struct MS2Color>

**class** · size 0x70 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1ec58` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Values<struct MS2Color>` · TD `0x143a55e78` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1ec58` · subobject +0x0 · 2 slots

COL `0x14322a5e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402bea50` | `Values::~Values` | - |
| 1 | `0x1402c36d0` | `Values::vfunc_1` | - |

## Common::Constants::Values<unsigned int>

**class** · size 0x70 (scan) · bases `Common::Constants::Object` (RTTI) · namespace `Common::Constants` · vftable `0x142d1eba0` · source - (RTTI only) · status rtti-only

RTTI `Common::Constants::Values<unsigned int>` · TD `0x143a55e08` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants:`<br>`:Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d1eba0` · subobject +0x0 · 2 slots

COL `0x14322a4e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402bea10` | `Values::~Values` | - |
| 1 | `0x1402c36a0` | `Values::vfunc_1` | - |

## cPhysXTerrainWrapper

**class** · size 0x60 (scan) · bases `iFaceVertexMesh` (RTTI) · vftable `0x142f49860` · source - (RTTI only) · status rtti-only

RTTI `cPhysXTerrainWrapper` · TD `0x143a927e8` · 1 RTTI vftables, 8 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `iFaceVertexMesh` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f49860` · subobject +0x0 · 8 slots

COL `0x1432ae098` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14164b7e0` | `cPhysXTerrainWrapper::~cPhysXTerrainWrapper` | - |
| 1 | `0x141649d60` | `cPhysXTerrainWrapper::faces` | - |
| 2 | `0x141649d90` | `cPhysXTerrainWrapper::vertices` | - |
| 3 | `0x141649db0` | `cPhysXTerrainWrapper::vertexIndex` | - |
| 4 | `0x141649f40` | `cPhysXTerrainWrapper::vertexX` | - |
| 5 | `0x141649f80` | `cPhysXTerrainWrapper::vertexY` | - |
| 6 | `0x141649fc0` | `cPhysXTerrainWrapper::vertexZ` | - |
| 7 | `0x14164a000` | `cPhysXTerrainWrapper::faceAttribute` | - |

## CProgressCtrl

**class** · size 0xe8 (scan) · bases `CWnd`, `CCmdTarget`, `CObject` (RTTI) · vftable `0x142f85500` · source - (RTTI only) · status rtti-only

RTTI `CProgressCtrl` · TD `0x143a97228` · 1 RTTI vftables, 93 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f85500` · subobject +0x0 · 93 slots

COL `0x1432ba3f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748f88` | `FUN_142748f88` | - |
| 1 | `0x141855530` | `CProgressCtrl::~CProgressCtrl` | - |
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
| 23 | `0x14274895e` | `FUN_14274895e` | - |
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
| 91 | `0x142748f8e` | `FUN_142748f8e` | - |
| 92 | `0x142748f94` | `FUN_142748f94` | - |

## CPtredAccessorBase

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CPtredAccessorBase` · TD `0x143a621f8` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CQuestData::GroupPickData

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CQuestData` · vftable `0x142d87158` · source - (RTTI only) · status rtti-only

RTTI `CQuestData::GroupPickData` · TD `0x143a62860` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d87158` · subobject +0x0 · 1 slots

COL `0x1432477c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140759ea0` | `GroupPickData::CQuestData::~CQuestData` | - |

## CQuestData::NavigationData

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · namespace `CQuestData` · vftable `0x142d87148` · source - (RTTI only) · status rtti-only

RTTI `CQuestData::NavigationData` · TD `0x143a62830` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d87148` · subobject +0x0 · 1 slots

COL `0x143247748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140759ee0` | `NavigationData::CQuestData::~CQuestData` | - |

## CQuestData::NavigationTarget

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · namespace `CQuestData` · vftable `0x142d87138` · source - (RTTI only) · status rtti-only

RTTI `CQuestData::NavigationTarget` · TD `0x143a627f8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d87138` · subobject +0x0 · 1 slots

COL `0x1432476c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140759f20` | `NavigationTarget::CQuestData::~CQuestData` | - |

## CQuestData::QuestRewardItem

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CQuestData` · vftable `0x142d87128` · source - (RTTI only) · status rtti-only

RTTI `CQuestData::QuestRewardItem` · TD `0x143a627c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d87128` · subobject +0x0 · 1 slots

COL `0x143247648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140759fa0` | `QuestRewardItem::CQuestData::~CQuestData` | - |

## CQuestNavigationMap::TraceTarget

**class** · size 0xf0 (scan) · bases `CPtred` (RTTI) · namespace `CQuestNavigationMap` · vftable `0x142e14e78` · source - (RTTI only) · status rtti-only

RTTI `CQuestNavigationMap::TraceTarget` · TD `0x143a73648` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e14e78` · subobject +0x0 · 1 slots

COL `0x14326ac60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c94a60` | `TraceTarget::CQuestNavigationMap::`<br>`~CQuestNavigationMap` | - |

## Crash::CBase

**class** · size unknown · namespace `Crash` · vftable `0x142e1c810` · source - (RTTI only) · status rtti-only

RTTI `Crash::CBase` · TD `0x143a741c8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class

### Vftable `0x142e1c810` · subobject +0x0 · 1 slots

COL `0x14326c868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Crash::CDerived

**class** · size unknown · bases `Crash::CBase` (RTTI) · namespace `Crash` · vftable `0x142e1c820` · source - (RTTI only) · status rtti-only

RTTI `Crash::CDerived` · TD `0x143a741a0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Crash::CBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e1c820` · subobject +0x0 · 1 slots

COL `0x14326c798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ccaad0` | `Crash::CDerived::vfunc_0` | - |

## CRecommendTableCache

**class** · size 0xa0 (scan) · bases `CCacheData`, `CPtred` (RTTI) · vftable `0x142d95648` · source - (RTTI only) · status rtti-only

RTTI `CRecommendTableCache` · TD `0x143a65950` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d95648` · subobject +0x0 · 1 slots

COL `0x14324c6d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408167b0` | `Unk_SmartRecommendShops::`<br>`~Unk_SmartRecommendShops` | yes |

## CSceneStateMulti::BackUpCharacterInfo

**class** · size 0x70 (scan) · bases `CPtred` (RTTI) · namespace `CSceneStateMulti` · vftable `0x142f60860` · source - (RTTI only) · status rtti-only

RTTI `CSceneStateMulti::BackUpCharacterInfo` · TD `0x143a95060` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f60860` · subobject +0x0 · 1 slots

COL `0x1432b38f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417506b0` | `BackUpCharacterInfo::CSceneStateMulti::`<br>`~CSceneStateMulti` | - |

## CServerListTable::ServerInfo

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · namespace `CServerListTable` · vftable `0x142f61058` · source - (RTTI only) · status rtti-only

RTTI `CServerListTable::ServerInfo` · TD `0x143a95190` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f61058` · subobject +0x0 · 1 slots

COL `0x1432b3da0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141752330` | `ServerInfo::CServerListTable::`<br>`~CServerListTable` | - |

## CShopCategoryTable::SortTabInfo

**class** · size 0x80 (scan) · bases `CShopCategoryTable::TabInfo`, `CPtred` (RTTI) · namespace `CShopCategoryTable` · vftable `0x142d8e730` · source - (RTTI only) · status rtti-only

RTTI `CShopCategoryTable::SortTabInfo` · TD `0x143a64138` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CShopCategoryTable:`<br>`:TabInfo` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8e730` · subobject +0x0 · 3 slots

COL `0x14324ad48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407cc590` | `SortTabInfo::CShopCategoryTable::`<br>`~CShopCategoryTable` | - |
| 1 | `0x1407ca590` | `CShopCategoryTable::SortTabInfo::Load` | - |
| 2 | `0x1407ca770` | `CShopCategoryTable::SortTabInfo::Write` | - |

## CShopCategoryTable::TabInfo

**class** · size 0x78 (scan) · bases `CPtred` (RTTI) · namespace `CShopCategoryTable` · vftable `0x142d8e710` · source - (RTTI only) · status rtti-only

RTTI `CShopCategoryTable::TabInfo` · TD `0x143a64100` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8e710` · subobject +0x0 · 3 slots

COL `0x14324acc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407cc5d0` | `TabInfo::CShopCategoryTable::`<br>`~CShopCategoryTable` | - |
| 1 | `0x1407ca080` | `CShopCategoryTable::TabInfo::Load` | - |
| 2 | `0x1407ca3a0` | `CShopCategoryTable::TabInfo::Write` | - |

## CShutdownEventKeyCountMap<unsigned int, int>

**class** · size 0x58 (scan) · bases `CPtred` (RTTI) · vftable `0x142d499d0` · source - (RTTI only) · status rtti-only

RTTI `CShutdownEventKeyCountMap<unsigned int, int>` · TD `0x143a5c0e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d499d0` · subobject +0x0 · 1 slots

COL `0x143238bf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14046ed60` | `CShutdownEventKeyCountMap::`<br>`~CShutdownEventKeyCountMap` | - |

## CSidePopupTalkTable::PopupData

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · namespace `CSidePopupTalkTable` · vftable `0x142e5b4d0` · source - (RTTI only) · status rtti-only

RTTI `CSidePopupTalkTable::PopupData` · TD `0x143a7bdd8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e5b4d0` · subobject +0x0 · 1 slots

COL `0x14327ba38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e91830` | `PopupData::CSidePopupTalkTable::`<br>`~CSidePopupTalkTable` | - |

## CSkillMagicControlGuide::SkillContext

**class** · size 0x68 (scan) · bases `CPtred` (RTTI) · namespace `CSkillMagicControlGuide` · vftable `0x142f5fb08` · source - (RTTI only) · status rtti-only

RTTI `CSkillMagicControlGuide::SkillContext` · TD `0x143a94cf0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f5fb08` · subobject +0x0 · 1 slots

COL `0x1432b2f48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141747990` | `Unk_SkillMagicInfo::~Unk_SkillMagicInfo` | - |

## CSkillSystem::stEmotion

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · namespace `CSkillSystem` · vftable `0x142f62e20` · source - (RTTI only) · status rtti-only

RTTI `CSkillSystem::stEmotion` · TD `0x143a953e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f62e20` · subobject +0x0 · 1 slots

COL `0x1432b44d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14176cfe0` | `stEmotion::CSkillSystem::~CSkillSystem` | - |

## CStoryBookData::BookPage

**class** · size 0x30 (scan) · bases `CPtred` (RTTI) · namespace `CStoryBookData` · vftable `0x142f7ebe0` · source - (RTTI only) · status rtti-only

RTTI `CStoryBookData::BookPage` · TD `0x143a96ad0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f7ebe0` · subobject +0x0 · 1 slots

COL `0x1432b8e58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180cd60` | `BookPage::CStoryBookData::~CStoryBookData` | - |

## CStringTable::CDesc

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · namespace `CStringTable` · vftable `0x142f80470` · source - (RTTI only) · status rtti-only

RTTI `CStringTable::CDesc` · TD `0x143a96e00` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f80470` · subobject +0x0 · 1 slots

COL `0x1432b9870` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141817370` | `CDesc::CStringTable::~CStringTable` | - |

## CStringTable::CDesc::DescValue

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CStringTable::CDesc` · vftable `0x142f80460` · source - (RTTI only) · status rtti-only

RTTI `CStringTable::CDesc::DescValue` · TD `0x143a96d38` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f80460` · subobject +0x0 · 1 slots

COL `0x1432b9620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418175f0` | `DescValue::CDesc::CStringTable::`<br>`~CStringTable` | - |

## CStringTable::CLevelDesc

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · namespace `CStringTable` · vftable `0x142f80480` · source - (RTTI only) · status rtti-only

RTTI `CStringTable::CLevelDesc` · TD `0x143a96e30` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f80480` · subobject +0x0 · 1 slots

COL `0x1432b98f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418173f0` | `CLevelDesc::CStringTable::~CStringTable` | - |

## CStringTable::CStringCache

**class** · size 0xb8 (scan) · bases `CPtred` (RTTI) · namespace `CStringTable` · vftable `0x142f80450` · source - (RTTI only) · status rtti-only

RTTI `CStringTable::CStringCache` · TD `0x143a96dd0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f80450` · subobject +0x0 · 1 slots

COL `0x1432b97f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141817570` | `CStringCache::CStringTable::~CStringTable` | - |

## CSystemInfo

**class** · size unknown · vftable `0x143135128` · source - (RTTI only) · status rtti-only

RTTI `CSystemInfo` · TD `0x143aab328` · 1 RTTI vftables, 1 slots · flags: rtti-only

### Vftable `0x143135128` · subobject +0x0 · 1 slots

COL `0x1432df1e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423ae810` | `FUN_1423ae810` | - |

## CTailEffectObject::TailEffectInfo

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `CTailEffectObject` · vftable `0x142dd42c0` · source - (RTTI only) · status rtti-only

RTTI `CTailEffectObject::TailEffectInfo` · TD `0x143a6c398` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dd42c0` · subobject +0x0 · 1 slots

COL `0x14325cf38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad0cf0` | `TailEffectInfo::CTailEffectObject::`<br>`~CTailEffectObject` | - |

## CTreeCtrl

**class** · size 0xe8 (scan) · bases `CWnd`, `CCmdTarget`, `CObject` (RTTI) · vftable `0x142f86ab0` · source - (RTTI only) · status rtti-only

RTTI `CTreeCtrl` · TD `0x143a97358` · 1 RTTI vftables, 91 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f86ab0` · subobject +0x0 · 91 slots

COL `0x1432ba7b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1427490c0` | `FUN_1427490c0` | - |
| 1 | `0x141858fd0` | `CTreeCtrl::~CTreeCtrl` | - |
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
| 12 | `0x1427490d2` | `FUN_1427490d2` | - |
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
| 23 | `0x14274895e` | `FUN_14274895e` | - |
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

## CUgcDownloadLoad::CUgcLoadData

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · namespace `CUgcDownloadLoad` · vftable `0x142f89378` · source - (RTTI only) · status rtti-only

RTTI `CUgcDownloadLoad::CUgcLoadData` · TD `0x143a97738` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f89378` · subobject +0x0 · 1 slots

COL `0x1432bb218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14186e6d0` | `CUgcLoadData::CUgcDownloadLoad::`<br>`~CUgcDownloadLoad` | - |

## CUserTrigger

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · vftable `0x142da64d0` · source - (RTTI only) · status rtti-only

RTTI `CUserTrigger` · TD `0x143a67708` · 1 RTTI vftables, 1 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142da64d0` · subobject +0x0 · 1 slots

COL `0x143251370` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f4f40` | `CUserTrigger::~CUserTrigger` | - |

## Customize::BeautyShopContext

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `Customize` · vftable `0x142e1da68` · source - (RTTI only) · status rtti-only

RTTI `Customize::BeautyShopContext` · TD `0x143a74240` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e1da68` · subobject +0x0 · 1 slots

COL `0x14326c968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cd52a0` | `BeautyShopContext::Customize::~Customize` | - |

## Customize::CloneItems

**class** · size 0xd0 (scan) · bases `CPtred` (RTTI) · namespace `Customize` · vftable `0x142e1da88` · source - (RTTI only) · status rtti-only

RTTI `Customize::CloneItems` · TD `0x143a742a8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e1da88` · subobject +0x0 · 1 slots

COL `0x14326ca68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cd5360` | `CloneItems::Customize::~Customize` | - |

## Customize::EditItems

**class** · size 0x58 (scan) · bases `CPtred` (RTTI) · namespace `Customize` · vftable `0x142e1da78` · source - (RTTI only) · status rtti-only

RTTI `Customize::EditItems` · TD `0x143a74278` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e1da78` · subobject +0x0 · 1 slots

COL `0x14326c9e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cd53e0` | `EditItems::Customize::~Customize` | - |

## Customize::Equipment

**class** · size 0x50 (scan) · bases `CPtred` (RTTI) · namespace `Customize` · vftable `0x142e1da98` · source - (RTTI only) · status rtti-only

RTTI `Customize::Equipment` · TD `0x143a742d8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e1da98` · subobject +0x0 · 1 slots

COL `0x14326cae8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cd5420` | `Equipment::Customize::~Customize` | - |

## CValidData<class CAchieveCategory>

**class** · size 0x8 (scan) · vftable `0x142dad008` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CAchieveCategory>` · TD `0x143a67e58` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dad008` · subobject +0x0 · 1 slots

COL `0x143252848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140940ed0` | `CValidData::~CValidData` | - |

## CValidData<class CAchieveData>

**class** · size 0x8 (scan) · vftable `0x142ce68b0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CAchieveData>` · TD `0x143a53a30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ce68b0` · subobject +0x0 · 1 slots

COL `0x143225328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140165030` | `CValidData::~CValidData` | - |

## CValidData<class CAchieveUIData>

**class** · size 0x8 (scan) · vftable `0x142dacfc8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CAchieveUIData>` · TD `0x143a67de8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dacfc8` · subobject +0x0 · 1 slots

COL `0x143252678` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140940f10` | `CValidData::~CValidData` | - |

## CValidData<class CAddressTable>

**class** · size 0x8 (scan) · vftable `0x142db1d40` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CAddressTable>` · TD `0x143a688e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142db1d40` · subobject +0x0 · 1 slots

COL `0x143254090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14097a1f0` | `CValidData::~CValidData` | - |

## CValidData<class CAdventureLevelTable>

**class** · size 0x8 (scan) · vftable `0x142ceb9c8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CAdventureLevelTable>` · TD `0x143a53eb0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ceb9c8` · subobject +0x0 · 1 slots

COL `0x143225ce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14019d3b0` | `CValidData::~CValidData` | - |

## CValidData<class CArcadeDataTable>

**class** · size 0x8 (scan) · vftable `0x142f1e578` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CArcadeDataTable>` · TD `0x143a8be10` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f1e578` · subobject +0x0 · 1 slots

COL `0x14329d1e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414983a0` | `CValidData::~CValidData` | - |

## CValidData<class CBankTable>

**class** · size 0x8 (scan) · vftable `0x142cecdb0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CBankTable>` · TD `0x143a540d8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cecdb0` · subobject +0x0 · 1 slots

COL `0x1432262a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b52c0` | `CValidData::~CValidData` | - |

## CValidData<class CBanTextChecker>

**class** · size 0x8 (scan) · vftable `0x142d12988` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CBanTextChecker>` · TD `0x143a550f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d12988` · subobject +0x0 · 1 slots

COL `0x1432288d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d2f0` | `CValidData::~CValidData` | - |

## CValidData<class CBlackMarketTable>

**class** · size 0x8 (scan) · vftable `0x142cedeb0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CBlackMarketTable>` · TD `0x143a54438` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cedeb0` · subobject +0x0 · 1 slots

COL `0x143226940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5c20` | `CValidData::~CValidData` | - |

## CValidData<class CChapterUIData>

**class** · size 0x8 (scan) · vftable `0x142f58538` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CChapterUIData>` · TD `0x143a94710` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f58538` · subobject +0x0 · 1 slots

COL `0x1432b21b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416e8d00` | `CValidData::~CValidData` | - |

## CValidData<class CCharacterAbilityTable>

**class** · size 0x8 (scan) · vftable `0x142cefe10` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CCharacterAbilityTable>` · TD `0x143a54b78` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cefe10` · subobject +0x0 · 1 slots

COL `0x143227aa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401e13d0` | `CValidData::~CValidData` | - |

## CValidData<class CChatEmoticonTable>

**class** · size 0x8 (scan) · vftable `0x142cf1318` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CChatEmoticonTable>` · TD `0x143a54ce0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cf1318` · subobject +0x0 · 1 slots

COL `0x143227e68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401f1bf0` | `CValidData::~CValidData` | - |

## CValidData<class CContinentRegionTable>

**class** · size 0x8 (scan) · vftable `0x142d203b8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CContinentRegionTable>` · TD `0x143a56450` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d203b8` · subobject +0x0 · 1 slots

COL `0x14322b1d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c5a10` | `CValidData::~CValidData` | - |

## CValidData<class CCoupleEmotionTable>

**class** · size 0x8 (scan) · vftable `0x142d20b48` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CCoupleEmotionTable>` · TD `0x143a56568` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d20b48` · subobject +0x0 · 1 slots

COL `0x14322b498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c91c0` | `CValidData::~CValidData` | - |

## CValidData<class CDynamicActionData>

**class** · size 0x8 (scan) · vftable `0x142d29088` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CDynamicActionData>` · TD `0x143a572d0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d29088` · subobject +0x0 · 1 slots

COL `0x14322d338` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140347f80` | `CValidData::~CValidData` | - |

## CValidData<class CEmotionManager>

**class** · size 0x8 (scan) · vftable `0x142ebcea0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CEmotionManager>` · TD `0x143a83b00` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ebcea0` · subobject +0x0 · 1 slots

COL `0x14328afe0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c0250` | `CValidData::~CValidData` | - |

## CValidData<class CExpTable>

**class** · size 0x8 (scan) · vftable `0x142d2a560` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CExpTable>` · TD `0x143a57548` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d2a560` · subobject +0x0 · 1 slots

COL `0x14322d970` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140356b40` | `CValidData::~CValidData` | - |

## CValidData<class CFameTable>

**class** · size 0x8 (scan) · vftable `0x142d2b6c0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CFameTable>` · TD `0x143a576e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d2b6c0` · subobject +0x0 · 1 slots

COL `0x14322deb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035eff0` | `CValidData::~CValidData` | - |

## CValidData<class CFeatureManager>

**class** · size 0x8 (scan) · vftable `0x142d2e288` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CFeatureManager>` · TD `0x143a57790` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d2e288` · subobject +0x0 · 1 slots

COL `0x14322dfd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14036f290` | `CValidData::~CValidData` | - |

## CValidData<class CFieldBannerData>

**class** · size 0x8 (scan) · vftable `0x142ced0c0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CFieldBannerData>` · TD `0x143a54138` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ced0c0` · subobject +0x0 · 1 slots

COL `0x1432263f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b80c0` | `CValidData::~CValidData` | - |

## CValidData<class CFieldFeatureChecker>

**class** · size 0x8 (scan) · vftable `0x142d7f1b0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CFieldFeatureChecker>` · TD `0x143a61f58` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d7f1b0` · subobject +0x0 · 1 slots

COL `0x143245c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406ff860` | `CValidData::~CValidData` | - |

## CValidData<class CFieldMetaTable>

**class** · size 0x8 (scan) · vftable `0x142d7f200` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CFieldMetaTable>` · TD `0x143a62000` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d7f200` · subobject +0x0 · 1 slots

COL `0x143245ed0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406ff8a0` | `CValidData::~CValidData` | - |

## CValidData<class CFishingTable>

**class** · size 0x8 (scan) · vftable `0x142d34700` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CFishingTable>` · TD `0x143a59b20` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d34700` · subobject +0x0 · 1 slots

COL `0x1432325f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b3cc0` | `CValidData::~CValidData` | - |

## CValidData<class CGloabalFactor>

**class** · size 0x8 (scan) · vftable `0x142d4e4c8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CGloabalFactor>` · TD `0x143a5c3e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d4e4c8` · subobject +0x0 · 1 slots

COL `0x143239280` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404c3dd0` | `CValidData::~CValidData` | - |

## CValidData<class CGuildXmlData>

**class** · size 0x8 (scan) · vftable `0x142d52a48` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CGuildXmlData>` · TD `0x143a5c790` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d52a48` · subobject +0x0 · 1 slots

COL `0x143239d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2510` | `Unk_Sdd_2510` | - |

## CValidData<class CIndividualArenaDataTable>

**class** · size 0x8 (scan) · vftable `0x142d55bb8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CIndividualArenaDataTable>` · TD `0x143a5cc10` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d55bb8` · subobject +0x0 · 1 slots

COL `0x14323aa48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14051b040` | `CValidData::~CValidData` | - |

## CValidData<class CInstrumentDataTable>

**class** · size 0x8 (scan) · vftable `0x142d83458` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CInstrumentDataTable>` · TD `0x143a62520` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d83458` · subobject +0x0 · 1 slots

COL `0x143246f80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14072d600` | `CValidData::~CValidData` | - |

## CValidData<class CInteractObjectData>

**class** · size 0x8 (scan) · vftable `0x142d56890` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CInteractObjectData>` · TD `0x143a5cc80` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d56890` · subobject +0x0 · 1 slots

COL `0x14323aba0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140521300` | `CValidData::~CValidData` | - |

## CValidData<class CItemChangeBeautyTable>

**class** · size 0x8 (scan) · vftable `0x142d58ca0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemChangeBeautyTable>` · TD `0x143a5d190` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d58ca0` · subobject +0x0 · 1 slots

COL `0x14323b618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14053a2b0` | `CValidData::~CValidData` | - |

## CValidData<class CItemData>

**class** · size 0x8 (scan) · vftable `0x142d598d0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemData>` · TD `0x143a5d228` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d598d0` · subobject +0x0 · 1 slots

COL `0x14323b7e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405413c0` | `CValidData::~CValidData` | - |

## CValidData<class CItemDataTable>

**class** · size 0x8 (scan) · vftable `0x142d5f4d0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemDataTable>` · TD `0x143a5d540` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d5f4d0` · subobject +0x0 · 1 slots

COL `0x14323bf98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056ebc0` | `CValidData::~CValidData` | - |

## CValidData<class CItemEnchantLimitTable>

**class** · size 0x8 (scan) · vftable `0x142d603b0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemEnchantLimitTable>` · TD `0x143a5dce8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d603b0` · subobject +0x0 · 1 slots

COL `0x14323c7b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14058f150` | `CValidData::~CValidData` | - |

## CValidData<class CItemEnchantTransformTable>

**class** · size 0x8 (scan) · vftable `0x142d609a8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemEnchantTransformTable>` · TD `0x143a5de20` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d609a8` · subobject +0x0 · 1 slots

COL `0x14323ca80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405930b0` | `CValidData::~CValidData` | - |

## CValidData<class CItemExchangeScrollTable>

**class** · size 0x8 (scan) · vftable `0x142d60dd8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemExchangeScrollTable>` · TD `0x143a5df60` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d60dd8` · subobject +0x0 · 1 slots

COL `0x14323cdc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140595da0` | `CValidData::~CValidData` | - |

## CValidData<class CItemExtractionTable>

**class** · size 0x8 (scan) · vftable `0x142d61068` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemExtractionTable>` · TD `0x143a5e040` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d61068` · subobject +0x0 · 1 slots

COL `0x14323d068` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405979f0` | `CValidData::~CValidData` | - |

## CValidData<class CItemGemPropertyTable>

**class** · size 0x8 (scan) · vftable `0x142d63500` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemGemPropertyTable>` · TD `0x143a5e520` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d63500` · subobject +0x0 · 1 slots

COL `0x14323dea8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af780` | `CValidData::~CValidData` | - |

## CValidData<class CItemGemStoneUpgradeTable>

**class** · size 0x8 (scan) · vftable `0x142d639c0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemGemStoneUpgradeTable>` · TD `0x143a5e630` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d639c0` · subobject +0x0 · 1 slots

COL `0x14323e340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b2680` | `CValidData::~CValidData` | - |

## CValidData<class CItemLapenshardTable>

**class** · size 0x8 (scan) · vftable `0x142d644b8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemLapenshardTable>` · TD `0x143a5e760` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d644b8` · subobject +0x0 · 1 slots

COL `0x14323e798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b7150` | `CValidData::~CValidData` | - |

## CValidData<class CItemMergeOptionTable>

**class** · size 0x8 (scan) · vftable `0x142d65298` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemMergeOptionTable>` · TD `0x143a5eab0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d65298` · subobject +0x0 · 1 slots

COL `0x14323f0c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405c4e10` | `CValidData::~CValidData` | - |

## CValidData<class CItemOptionTable>

**class** · size 0x8 (scan) · vftable `0x142d69198` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemOptionTable>` · TD `0x143a5eff0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d69198` · subobject +0x0 · 1 slots

COL `0x14323f818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607c30` | `CValidData::~CValidData` | - |

## CValidData<class CItemRemakeScrollTable>

**class** · size 0x8 (scan) · vftable `0x142d69f80` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemRemakeScrollTable>` · TD `0x143a5fc78` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d69f80` · subobject +0x0 · 1 slots

COL `0x143240110` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061ae50` | `CValidData::~CValidData` | - |

## CValidData<class CItemRePackingScrollTable>

**class** · size 0x8 (scan) · vftable `0x142d6a398` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemRePackingScrollTable>` · TD `0x143a5ff90` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6a398` · subobject +0x0 · 1 slots

COL `0x143240790` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061e210` | `CValidData::~CValidData` | - |

## CValidData<class CItemSocketScrollTable>

**class** · size 0x8 (scan) · vftable `0x142d6aff8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CItemSocketScrollTable>` · TD `0x143a60160` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6aff8` · subobject +0x0 · 1 slots

COL `0x143240c98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406256b0` | `CValidData::~CValidData` | - |

## CValidData<class CJobConditionTable>

**class** · size 0x8 (scan) · vftable `0x142d6ca10` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CJobConditionTable>` · TD `0x143a60380` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6ca10` · subobject +0x0 · 1 slots

COL `0x143241290` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406368a0` | `CValidData::~CValidData` | - |

## CValidData<class CLoadingDescriptionTable>

**class** · size 0x8 (scan) · vftable `0x142f1e4b8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CLoadingDescriptionTable>` · TD `0x143a8bc68` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f1e4b8` · subobject +0x0 · 1 slots

COL `0x14329cc88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414983e0` | `CValidData::~CValidData` | - |

## CValidData<class CLoadingImageTable>

**class** · size 0x8 (scan) · vftable `0x142e2bec8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CLoadingImageTable>` · TD `0x143a75df8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e2bec8` · subobject +0x0 · 1 slots

COL `0x14326f968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d476a0` | `CValidData::~CValidData` | - |

## CValidData<class CMaidDescTable>

**class** · size 0x8 (scan) · vftable `0x142d752d0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CMaidDescTable>` · TD `0x143a60c78` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d752d0` · subobject +0x0 · 1 slots

COL `0x143242bf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681130` | `CValidData::~CValidData` | - |

## CValidData<class CMaidExpTable>

**class** · size 0x8 (scan) · vftable `0x142d75250` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CMaidExpTable>` · TD `0x143a60b98` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75250` · subobject +0x0 · 1 slots

COL `0x143242868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681170` | `CValidData::~CValidData` | - |

## CValidData<class CMaidGradeJockpotTable>

**class** · size 0x8 (scan) · vftable `0x142d75db8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CMaidGradeJockpotTable>` · TD `0x143a60e98` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75db8` · subobject +0x0 · 1 slots

COL `0x143243108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689c60` | `CValidData::~CValidData` | - |

## CValidData<class CMaidInfoTable>

**class** · size 0x8 (scan) · vftable `0x142d75290` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CMaidInfoTable>` · TD `0x143a60c08` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75290` · subobject +0x0 · 1 slots

COL `0x143242a30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406811b0` | `CValidData::~CValidData` | - |

## CValidData<class CMaidManufactureMsgTable>

**class** · size 0x8 (scan) · vftable `0x142d75310` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CMaidManufactureMsgTable>` · TD `0x143a60cf0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75310` · subobject +0x0 · 1 slots

COL `0x143242dc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406811f0` | `CValidData::~CValidData` | - |

## CValidData<class CMaidRecipeGroupTable>

**class** · size 0x8 (scan) · vftable `0x142d75e48` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CMaidRecipeGroupTable>` · TD `0x143a60fb0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75e48` · subobject +0x0 · 1 slots

COL `0x143243518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689ca0` | `CValidData::~CValidData` | - |

## CValidData<class CMaidRecipeTable>

**class** · size 0x8 (scan) · vftable `0x142d75e08` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CMaidRecipeTable>` · TD `0x143a60f38` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75e08` · subobject +0x0 · 1 slots

COL `0x143243350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689ce0` | `CValidData::~CValidData` | - |

## CValidData<class CMasteryTable>

**class** · size 0x8 (scan) · vftable `0x142d71738` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CMasteryTable>` · TD `0x143a608b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d71738` · subobject +0x0 · 1 slots

COL `0x1432421d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14066d9e0` | `CValidData::~CValidData` | - |

## CValidData<class CNametagSymbolTable>

**class** · size 0x8 (scan) · vftable `0x142d79fd0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CNametagSymbolTable>` · TD `0x143a619f8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d79fd0` · subobject +0x0 · 1 slots

COL `0x143245020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406c71f0` | `CValidData::~CValidData` | - |

## CValidData<class CObjectDataTable>

**class** · size 0x8 (scan) · vftable `0x142d80208` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CObjectDataTable>` · TD `0x143a620f8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d80208` · subobject +0x0 · 1 slots

COL `0x143246200` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14070ce70` | `CValidData::~CValidData` | - |

## CValidData<class CommonEffectDummy>

**class** · size 0x8 (scan) · vftable `0x142dc66d0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CommonEffectDummy>` · TD `0x143a6ab00` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dc66d0` · subobject +0x0 · 1 slots

COL `0x1432597f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a40600` | `CValidData::~CValidData` | - |

## CValidData<class CommonResource>

**class** · size 0x8 (scan) · vftable `0x142e1c770` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CommonResource>` · TD `0x143a740d0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e1c770` · subobject +0x0 · 1 slots

COL `0x14326c550` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cca510` | `CValidData::~CValidData` | - |

## CValidData<class CommonString>

**class** · size 0x8 (scan) · vftable `0x142d129d8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CommonString>` · TD `0x143a55160` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d129d8` · subobject +0x0 · 1 slots

COL `0x1432289c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d330` | `CValidData::~CValidData` | - |

## CValidData<class CooltimeManager>

**class** · size 0x8 (scan) · vftable `0x142dc6978` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CooltimeManager>` · TD `0x143a6ab98` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dc6978` · subobject +0x0 · 1 slots

COL `0x1432599c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a421f0` | `CValidData::~CValidData` | - |

## CValidData<class CostumeSetTable>

**class** · size 0x8 (scan) · vftable `0x142d589c0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CostumeSetTable>` · TD `0x143a5d0c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d589c0` · subobject +0x0 · 1 slots

COL `0x14323b3d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140537090` | `CValidData::~CValidData` | - |

## CValidData<class CPetDataTable>

**class** · size 0x8 (scan) · vftable `0x142d82d80` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CPetDataTable>` · TD `0x143a62420` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d82d80` · subobject +0x0 · 1 slots

COL `0x143246cb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140729b00` | `CValidData::~CValidData` | - |

## CValidData<class CPriceTable>

**class** · size 0x8 (scan) · vftable `0x142d83fd0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CPriceTable>` · TD `0x143a626a8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d83fd0` · subobject +0x0 · 1 slots

COL `0x143247420` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140739770` | `CValidData::~CValidData` | - |

## CValidData<class CQuestTable>

**class** · size 0x8 (scan) · vftable `0x142f57958` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CQuestTable>` · TD `0x143a94650` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f57958` · subobject +0x0 · 1 slots

COL `0x1432b1f18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416e3d70` | `CValidData::~CValidData` | - |

## CValidData<class CQuestUIData>

**class** · size 0x8 (scan) · vftable `0x142f58508` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CQuestUIData>` · TD `0x143a946d8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f58508` · subobject +0x0 · 1 slots

COL `0x1432b2068` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416e8d40` | `CValidData::~CValidData` | - |

## CValidData<class CRankingArenaDataTable>

**class** · size 0x8 (scan) · vftable `0x142d87d70` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CRankingArenaDataTable>` · TD `0x143a62ab8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d87d70` · subobject +0x0 · 1 slots

COL `0x143247e28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407691e0` | `CValidData::~CValidData` | - |

## CValidData<class CRewardPreviewTable>

**class** · size 0x8 (scan) · vftable `0x142e386f8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CRewardPreviewTable>` · TD `0x143a77eb8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e386f8` · subobject +0x0 · 1 slots

COL `0x143274100` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dc63b0` | `CValidData::~CValidData` | - |

## CValidData<class CScriptTable>

**class** · size 0x8 (scan) · vftable `0x142e9da00` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CScriptTable>` · TD `0x143a81108` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e9da00` · subobject +0x0 · 1 slots

COL `0x1432853e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410217b0` | `CValidData::~CValidData` | - |

## CValidData<class CServerListTable>

**class** · size 0x8 (scan) · vftable `0x142f61048` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CServerListTable>` · TD `0x143a95158` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f61048` · subobject +0x0 · 1 slots

COL `0x1432b3d78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141752230` | `CValidData::~CValidData` | - |

## CValidData<class CServerStringGroup>

**class** · size 0x8 (scan) · vftable `0x142d9d788` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CServerStringGroup>` · TD `0x143a665c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d9d788` · subobject +0x0 · 1 slots

COL `0x14324e580` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14087f670` | `CValidData::~CValidData` | - |

## CValidData<class CShopCategoryTable>

**class** · size 0x8 (scan) · vftable `0x142d8e700` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CShopCategoryTable>` · TD `0x143a641e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d8e700` · subobject +0x0 · 1 slots

COL `0x14324aca0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407cc410` | `CValidData::~CValidData` | - |

## CValidData<class CSkillCompactControlTable>

**class** · size 0x8 (scan) · vftable `0x142e38ed8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CSkillCompactControlTable>` · TD `0x143a78030` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e38ed8` · subobject +0x0 · 1 slots

COL `0x143274508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dcb9b0` | `CValidData::~CValidData` | - |

## CValidData<class CSkillSetTable>

**class** · size 0x8 (scan) · vftable `0x142d947a0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CSkillSetTable>` · TD `0x143a65650` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d947a0` · subobject +0x0 · 1 slots

COL `0x14324c160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14080a4d0` | `CValidData::~CValidData` | - |

## CValidData<class CSmartPushTable>

**class** · size 0x8 (scan) · vftable `0x142d951e0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CSmartPushTable>` · TD `0x143a65820` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d951e0` · subobject +0x0 · 1 slots

COL `0x14324c5a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140812690` | `CValidData::~CValidData` | - |

## CValidData<class CSmartRecommendShopTable>

**class** · size 0x8 (scan) · vftable `0x142f1e538` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CSmartRecommendShopTable>` · TD `0x143a8bd98` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f1e538` · subobject +0x0 · 1 slots

COL `0x14329d018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498420` | `CValidData::~CValidData` | - |

## CValidData<class CSpecialDungeonDataTable>

**class** · size 0x8 (scan) · vftable `0x142f1e4f8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CSpecialDungeonDataTable>` · TD `0x143a8bd18` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f1e4f8` · subobject +0x0 · 1 slots

COL `0x14329ce50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498460` | `CValidData::~CValidData` | - |

## CValidData<class CStoryBookTable>

**class** · size 0x8 (scan) · vftable `0x142f7ec10` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CStoryBookTable>` · TD `0x143a96b38` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f7ec10` · subobject +0x0 · 1 slots

COL `0x1432b9078` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180cce0` | `CValidData::~CValidData` | - |

## CValidData<class CStringTable>

**class** · size 0x8 (scan) · vftable `0x142f80440` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CStringTable>` · TD `0x143a96d00` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f80440` · subobject +0x0 · 1 slots

COL `0x1432b95a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418172b0` | `CValidData::~CValidData` | - |

## CValidData<class CSystemMailContent>

**class** · size 0x8 (scan) · vftable `0x142d99f18` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CSystemMailContent>` · TD `0x143a66028` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d99f18` · subobject +0x0 · 1 slots

COL `0x14324d688` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140852320` | `CValidData::~CValidData` | - |

## CValidData<class CTalkScript>

**class** · size 0x8 (scan) · vftable `0x142d9aa28` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CTalkScript>` · TD `0x143a66158` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d9aa28` · subobject +0x0 · 1 slots

COL `0x14324d9d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14085a680` | `CValidData::~CValidData` | - |

## CValidData<class CUGCDesignTable>

**class** · size 0x8 (scan) · vftable `0x142da0360` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CUGCDesignTable>` · TD `0x143a670e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142da0360` · subobject +0x0 · 1 slots

COL `0x143250208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089ef60` | `CValidData::~CValidData` | - |

## CValidData<class CUserConditionEventData>

**class** · size 0x8 (scan) · vftable `0x142da3468` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CUserConditionEventData>` · TD `0x143a67510` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142da3468` · subobject +0x0 · 1 slots

COL `0x143250e30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408d3810` | `CValidData::~CValidData` | - |

## CValidData<class CVIPTable>

**class** · size 0x8 (scan) · vftable `0x142da6f20` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CVIPTable>` · TD `0x143a677f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142da6f20` · subobject +0x0 · 1 slots

COL `0x143251710` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f7f70` | `CValidData::~CValidData` | - |

## CValidData<class CWeaponActionTable>

**class** · size 0x8 (scan) · vftable `0x142ff4720` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class CWeaponActionTable>` · TD `0x143a9e3e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ff4720` · subobject +0x0 · 1 slots

COL `0x1432cb360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b751c0` | `CValidData::~CValidData` | - |

## CValidData<class DungeonRoomTable>

**class** · size 0x8 (scan) · vftable `0x142d28aa0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class DungeonRoomTable>` · TD `0x143a57230` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d28aa0` · subobject +0x0 · 1 slots

COL `0x14322d160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140335f60` | `CValidData::~CValidData` | - |

## CValidData<class EffectSkipMgr>

**class** · size 0x8 (scan) · vftable `0x142ebc248` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class EffectSkipMgr>` · TD `0x143a839e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ebc248` · subobject +0x0 · 1 slots

COL `0x14328ac90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411bb510` | `CValidData::~CValidData` | - |

## CValidData<class FieldWarDataTable>

**class** · size 0x8 (scan) · vftable `0x142d2fdb0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class FieldWarDataTable>` · TD `0x143a57d30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d2fdb0` · subobject +0x0 · 1 slots

COL `0x14322ef10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140388480` | `CValidData::~CValidData` | - |

## CValidData<class ItemDropTable>

**class** · size 0x8 (scan) · vftable `0x142d24b88` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class ItemDropTable>` · TD `0x143a56910` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d24b88` · subobject +0x0 · 1 slots

COL `0x14322c0d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302340` | `CValidData::~CValidData` | - |

## CValidData<class JobTable>

**class** · size 0x8 (scan) · vftable `0x142d6e098` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class JobTable>` · TD `0x143a604d0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6e098` · subobject +0x0 · 1 slots

COL `0x1432416d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140648a30` | `CValidData::~CValidData` | - |

## CValidData<class LoginBgBgmTable>

**class** · size 0x8 (scan) · vftable `0x142dcc2b0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class LoginBgBgmTable>` · TD `0x143a6b160` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dcc2b0` · subobject +0x0 · 1 slots

COL `0x14325ab18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a76a20` | `CValidData::~CValidData` | - |

## CValidData<class PaybackTable>

**class** · size 0x8 (scan) · vftable `0x142d820e0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class PaybackTable>` · TD `0x143a622d0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d820e0` · subobject +0x0 · 1 slots

COL `0x1432467f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14071d710` | `CValidData::~CValidData` | - |

## CValidData<class QuestDataTable>

**class** · size 0x8 (scan) · vftable `0x142d87188` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class QuestDataTable>` · TD `0x143a628c8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d87188` · subobject +0x0 · 1 slots

COL `0x1432479e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140759be0` | `CValidData::~CValidData` | - |

## CValidData<class SetItemTable>

**class** · size 0x8 (scan) · vftable `0x142d8e128` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class SetItemTable>` · TD `0x143a640c8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d8e128` · subobject +0x0 · 1 slots

COL `0x14324aaa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407c75d0` | `CValidData::~CValidData` | - |

## CValidData<class SoundPropertyMgr>

**class** · size 0x8 (scan) · vftable `0x142f69210` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class SoundPropertyMgr>` · TD `0x143a95830` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f69210` · subobject +0x0 · 1 slots

COL `0x1432b5270` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417a34a0` | `CValidData::~CValidData` | - |

## CValidData<class UGCCubeCategoryTable>

**class** · size 0x8 (scan) · vftable `0x142d9e638` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class UGCCubeCategoryTable>` · TD `0x143a66730` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d9e638` · subobject +0x0 · 1 slots

COL `0x14324e970` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408890a0` | `CValidData::~CValidData` | - |

## CValidData<class UIDungeonCategoryTable>

**class** · size 0x8 (scan) · vftable `0x142dfb1d0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class UIDungeonCategoryTable>` · TD `0x143a70e38` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dfb1d0` · subobject +0x0 · 1 slots

COL `0x143266728` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c09630` | `CValidData::~CValidData` | - |

## CValidData<class UIJobChangeDialog>

**class** · size 0x8 (scan) · vftable `0x142fbc9d8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class UIJobChangeDialog>` · TD `0x143a9a9b8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142fbc9d8` · subobject +0x0 · 1 slots

COL `0x1432c3438` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419dce00` | `CValidData::~CValidData` | - |

## CValidData<class UnlimitedEnchantTable>

**class** · size 0x8 (scan) · vftable `0x142da3030` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class UnlimitedEnchantTable>` · TD `0x143a67458` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142da3030` · subobject +0x0 · 1 slots

COL `0x143250c58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408cc9d0` | `CValidData::~CValidData` | - |

## CValidData<class WeddingEmotionTable>

**class** · size 0x8 (scan) · vftable `0x142da7d10` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class WeddingEmotionTable>` · TD `0x143a67990` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142da7d10` · subobject +0x0 · 1 slots

COL `0x143251bd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140904c80` | `CValidData::~CValidData` | - |

## CValidData<class WeddingTable>

**class** · size 0x8 (scan) · vftable `0x142da97d0` · source - (RTTI only) · status rtti-only

RTTI `CValidData<class WeddingTable>` · TD `0x143a67b80` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142da97d0` · subobject +0x0 · 1 slots

COL `0x1432521a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140917d50` | `CValidData::~CValidData` | - |

## CValidData<struct ReactorData>

**class** · size 0x8 (scan) · vftable `0x142f1e5b8` · source - (RTTI only) · status rtti-only

RTTI `CValidData<struct ReactorData>` · TD `0x143a8bea8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f1e5b8` · subobject +0x0 · 1 slots

COL `0x14329d3a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498360` | `CValidData::~CValidData` | - |

## DataTable<class PCActionGroup>

**class** · size unknown · vftable `0x142dae548` · source - (RTTI only) · status rtti-only

RTTI `DataTable<class PCActionGroup>` · TD `0x143a68018` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template

### Vftable `0x142dae548` · subobject +0x0 · 3 slots

COL `0x143252d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14094e800` | `DataTable::Loaded` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## DataTable<class WebGuide>

**class** · size unknown · vftable `0x142ff5710` · source - (RTTI only) · status rtti-only

RTTI `DataTable<class WebGuide>` · TD `0x143a9e878` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template

### Vftable `0x142ff5710` · subobject +0x0 · 3 slots

COL `0x1432cbeb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x141b82910` | `DataTable::Loaded` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## DataTableBase<class WebGuide>

**class** · size unknown · bases `DataTable<class WebGuide>` (RTTI) · vftable `0x142ff5730` · source - (RTTI only) · status rtti-only

RTTI `DataTableBase<class WebGuide>` · TD `0x143a9e840` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DataTable<class`<br>`WebGuide>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ff5730` · subobject +0x0 · 3 slots

COL `0x1432cbe90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x141b82910` | `DataTable::Loaded` | - |
| 2 | `0x141b82290` | `DataTableBase::Create` | - |

## DataTableMap<class WebGuide, class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CStringElementTraits<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>

**class** · size unknown · bases `DataTableBase<class WebGuide>`, `DataTable<class WebGuide>` (RTTI) · vftable `0x142ff5750` · source - (RTTI only) · status rtti-only

RTTI `DataTableMap<class WebGuide, class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CStringElementTraits<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>` · TD `0x143a9e770` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DataTableBase<class`<br>`WebGuide>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `DataTable<class`<br>`WebGuide>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ff5750` · subobject +0x0 · 3 slots

COL `0x1432cbe68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b82890` | `DataTableMap::Add` | - |
| 1 | `0x141b82910` | `DataTable::Loaded` | - |
| 2 | `0x141b82290` | `DataTableBase::Create` | - |

## Delegate<bool __cdecl(class ItemColorEx const &, class TPtr<class CItemData>)>::DelegateImpl<struct std::pair<class CItemExtraData *, bool (__cdecl CItemExtraData::*)(class ItemColorEx const &, class TPtr<class CItemData>)>>

**class** · size 0x18 (scan) · bases `Delegate<bool __cdecl(class ItemColorEx const &, class TPtr<class CItemData>)>::DelegateImplBase` (RTTI) · vftable `0x142f11a30` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class ItemColorEx const &, class TPtr<class CItemData>)>::DelegateImpl<struct std::pair<class CItemExtraData *, bool (__cdecl CItemExtraData::*)(class ItemColorEx const &, class TPtr<class CItemData>)>>` · TD `0x143a8aa90` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class`<br>`ItemColorEx const &,`<br>`class TPtr<class`<br>`CItemData>)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f11a30` · subobject +0x0 · 4 slots

COL `0x143299f38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414277c0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x1414281e0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x1414283c0` | `DelegateImpl::Invoke` | - |
| 3 | `0x1414284a0` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class ItemColorEx const &, class TPtr<class CItemData>)>::DelegateImplBase

**class** · size 0x8 (scan) · vftable `0x142f11a08` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class ItemColorEx const &, class TPtr<class CItemData>)>::DelegateImplBase` · TD `0x143a8aa20` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

### Vftable `0x142f11a08` · subobject +0x0 · 4 slots

COL `0x143299ec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141427840` | `DelegateImplBase::Delegate::~Delegate` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<bool (__cdecl *)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>

**class** · size 0x10 (scan) · bases `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` (RTTI) · vftable `0x142defff0` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<bool (__cdecl *)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>` · TD `0x143a6f770` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class`<br>`Scaleform::GFx::`<br>`Value *, class ASData`<br>`&, class TPtr<struct`<br>`TMarketBillDataParam>`<br>`)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142defff0` · subobject +0x0 · 4 slots

COL `0x143264628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc0580` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140bc0ee0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140bc10c0` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x140bc1480` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIAdPushLimitedDialog *, bool (__cdecl UIAdPushLimitedDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` (RTTI) · vftable `0x142e400a0` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIAdPushLimitedDialog *, bool (__cdecl UIAdPushLimitedDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>` · TD `0x143a78f10` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class`<br>`Scaleform::GFx::`<br>`Value *, class ASData`<br>`&, class TPtr<struct`<br>`TMarketBillDataParam>`<br>`)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e400a0` · subobject +0x0 · 4 slots

COL `0x143276380` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e04d00` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140e04ee0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140e04fa0` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x140e051a0` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UICashShopDialog *, bool (__cdecl UICashShopDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` (RTTI) · vftable `0x142ea2438` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UICashShopDialog *, bool (__cdecl UICashShopDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>` · TD `0x143a817e0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class`<br>`Scaleform::GFx::`<br>`Value *, class ASData`<br>`&, class TPtr<struct`<br>`TMarketBillDataParam>`<br>`)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ea2438` · subobject +0x0 · 4 slots

COL `0x1432860b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14103c160` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141040340` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x1410404a0` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x141040870` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIMailListDialog *, bool (__cdecl UIMailListDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` (RTTI) · vftable `0x142fbefe8` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIMailListDialog *, bool (__cdecl UIMailListDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>` · TD `0x143a9ac30` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class`<br>`Scaleform::GFx::`<br>`Value *, class ASData`<br>`&, class TPtr<struct`<br>`TMarketBillDataParam>`<br>`)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fbefe8` · subobject +0x0 · 4 slots

COL `0x1432c3ce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ea5d0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x1419ebc00` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x1419ebd00` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x1419ebfa0` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIMeratMarketDialog *, bool (__cdecl UIMeratMarketDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` (RTTI) · vftable `0x142ee8678` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIMeratMarketDialog *, bool (__cdecl UIMeratMarketDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>` · TD `0x143a869c0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class`<br>`Scaleform::GFx::`<br>`Value *, class ASData`<br>`&, class TPtr<struct`<br>`TMarketBillDataParam>`<br>`)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ee8678` · subobject +0x0 · 4 slots

COL `0x143291958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141315070` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141316a30` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x141316cc0` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x1413173f0` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIShopDialog *, bool (__cdecl UIShopDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` (RTTI) · vftable `0x142fe5898` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIShopDialog *, bool (__cdecl UIShopDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>` · TD `0x143a9d110` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class`<br>`Scaleform::GFx::`<br>`Value *, class ASData`<br>`&, class TPtr<struct`<br>`TMarketBillDataParam>`<br>`)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fe5898` · subobject +0x0 · 4 slots

COL `0x1432c8d18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b09ff0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141b0bc30` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x141b0c230` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x141b0c7e0` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIVIPGoodsShopDialog *, bool (__cdecl UIVIPGoodsShopDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` (RTTI) · vftable `0x142e913e8` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIVIPGoodsShopDialog *, bool (__cdecl UIVIPGoodsShopDialog::*)(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>>` · TD `0x143a800c0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class`<br>`Scaleform::GFx::`<br>`Value *, class ASData`<br>`&, class TPtr<struct`<br>`TMarketBillDataParam>`<br>`)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e913e8` · subobject +0x0 · 4 slots

COL `0x1432838d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fbf9e0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140fc02c0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140fc0410` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x140fc0610` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase

**class** · size 0x8 (scan) · vftable `0x142deffc8` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class Scaleform::GFx::Value *, class ASData &, class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` · TD `0x143a6f6e0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

### Vftable `0x142deffc8` · subobject +0x0 · 4 slots

COL `0x1432645b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc0780` | `DelegateImplBase::Delegate::~Delegate` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIMeratMarketDialog *, bool (__cdecl UIMeratMarketDialog::*)(class TPtr<struct TMarketBillDataParam>)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` (RTTI) · vftable `0x142ee8600` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>)>::DelegateImpl<struct std::pair<class UIMeratMarketDialog *, bool (__cdecl UIMeratMarketDialog::*)(class TPtr<struct TMarketBillDataParam>)>>` · TD `0x143a86e80` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ee8600` · subobject +0x0 · 4 slots

COL `0x1432917d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413150b0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141316a90` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x141316d40` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x141317450` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase

**class** · size 0x8 (scan) · vftable `0x142ee84c0` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>)>::DelegateImplBase` · TD `0x143a86e20` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

### Vftable `0x142ee84c0` · subobject +0x0 · 4 slots

COL `0x143291468` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141315270` | `DelegateImplBase::Delegate::~Delegate` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<bool (__cdecl *)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>

**class** · size 0x10 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142df0090` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<bool (__cdecl *)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>` · TD `0x143a6f2d0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142df0090` · subobject +0x0 · 4 slots

COL `0x143264728` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc05c0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140bc0f40` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140bc1140` | `DelegateImpl::Invoke` | - |
| 3 | `0x140bc1500` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIAdPushLimitedDialog *, bool (__cdecl UIAdPushLimitedDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142e40078` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIAdPushLimitedDialog *, bool (__cdecl UIAdPushLimitedDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>` · TD `0x143a79010` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e40078` · subobject +0x0 · 4 slots

COL `0x143276300` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e04d40` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140e04f40` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140e05020` | `DelegateImpl::Invoke` | - |
| 3 | `0x140e05200` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UICashShopDialog *, bool (__cdecl UICashShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142ea2410` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UICashShopDialog *, bool (__cdecl UICashShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>` · TD `0x143a818e0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ea2410` · subobject +0x0 · 4 slots

COL `0x143286030` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14103c1a0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x1410403a0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x141040520` | `DelegateImpl::Invoke` | - |
| 3 | `0x1410408d0` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIMailListDialog *, bool (__cdecl UIMailListDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142fbefc0` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIMailListDialog *, bool (__cdecl UIMailListDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>` · TD `0x143a9ad30` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fbefc0` · subobject +0x0 · 4 slots

COL `0x1432c3c60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ea610` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x1419ebc60` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x1419ebd80` | `DelegateImpl::Invoke` | - |
| 3 | `0x1419ec000` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIMeratMarketDialog *, bool (__cdecl UIMeratMarketDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142ee8628` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIMeratMarketDialog *, bool (__cdecl UIMeratMarketDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>` · TD `0x143a86cb0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ee8628` · subobject +0x0 · 4 slots

COL `0x143291858` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413150f0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141316af0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x141316db0` | `DelegateImpl::Invoke` | - |
| 3 | `0x1413174b0` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIShopDialog *, bool (__cdecl UIShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142fe58c0` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIShopDialog *, bool (__cdecl UIShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>` · TD `0x143a9cfa0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fe58c0` · subobject +0x0 · 4 slots

COL `0x1432c8d98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b0a030` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141b0bc90` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x141b0c2b0` | `DelegateImpl::Invoke` | - |
| 3 | `0x141b0c840` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIVIPGoodsShopDialog *, bool (__cdecl UIVIPGoodsShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142e913c0` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImpl<struct std::pair<class UIVIPGoodsShopDialog *, bool (__cdecl UIVIPGoodsShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>>` · TD `0x143a801c0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e913c0` · subobject +0x0 · 4 slots

COL `0x143283850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fbfa20` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140fc0320` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140fc0490` | `DelegateImpl::Invoke` | - |
| 3 | `0x140fc0670` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImplBase

**class** · size 0x8 (scan) · vftable `0x142df0068` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &)>::DelegateImplBase` · TD `0x143a6f210` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

### Vftable `0x142df0068` · subobject +0x0 · 4 slots

COL `0x1432644c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc07c0` | `DelegateImplBase::Delegate::~Delegate` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImpl<bool (__cdecl *)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>

**class** · size 0x10 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142df0040` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImpl<bool (__cdecl *)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>` · TD `0x143a6f510` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &,`<br>`class ATL::CStringT<`<br>`wchar_t, class`<br>`StrTraitMFC_DLL<`<br>`wchar_t, class ATL::`<br>`ChTraitsCRT<wchar_t>`<br>`>> const &, class`<br>`ATL::CStringT<`<br>`wchar_t, class`<br>`StrTraitMFC_DLL<`<br>`wchar_t, class ATL::`<br>`ChTraitsCRT<wchar_t>`<br>`>> const &)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142df0040` · subobject +0x0 · 4 slots

COL `0x1432646a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc0600` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140bc0fa0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140bc11b0` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x140bc1580` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImpl<struct std::pair<class UICashShopDialog *, bool (__cdecl UICashShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142ea2460` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImpl<struct std::pair<class UICashShopDialog *, bool (__cdecl UICashShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>>` · TD `0x143a815f0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &,`<br>`class ATL::CStringT<`<br>`wchar_t, class`<br>`StrTraitMFC_DLL<`<br>`wchar_t, class ATL::`<br>`ChTraitsCRT<wchar_t>`<br>`>> const &, class`<br>`ATL::CStringT<`<br>`wchar_t, class`<br>`StrTraitMFC_DLL<`<br>`wchar_t, class ATL::`<br>`ChTraitsCRT<wchar_t>`<br>`>> const &)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ea2460` · subobject +0x0 · 4 slots

COL `0x143286130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14103c1e0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141040400` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x141040590` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x141040930` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImpl<struct std::pair<class UIMeratMarketDialog *, bool (__cdecl UIMeratMarketDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142ee8650` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImpl<struct std::pair<class UIMeratMarketDialog *, bool (__cdecl UIMeratMarketDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>>` · TD `0x143a86ac0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &,`<br>`class ATL::CStringT<`<br>`wchar_t, class`<br>`StrTraitMFC_DLL<`<br>`wchar_t, class ATL::`<br>`ChTraitsCRT<wchar_t>`<br>`>> const &, class`<br>`ATL::CStringT<`<br>`wchar_t, class`<br>`StrTraitMFC_DLL<`<br>`wchar_t, class ATL::`<br>`ChTraitsCRT<wchar_t>`<br>`>> const &)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ee8650` · subobject +0x0 · 4 slots

COL `0x1432918d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141315130` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141316b50` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x141316e20` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x141317510` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImpl<struct std::pair<class UIShopDialog *, bool (__cdecl UIShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImplBase` (RTTI) · vftable `0x142fe58e8` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImpl<struct std::pair<class UIShopDialog *, bool (__cdecl UIShopDialog::*)(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>>` · TD `0x143a9cdb0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(class TPtr<`<br>`struct`<br>`TMarketBillDataParam>`<br>`, class ATL::`<br>`CAtlMap<enum`<br>`ePayType, __int64,`<br>`class ATL::`<br>`CElementTraits<enum`<br>`ePayType>, class`<br>`ATL::CElementTraits<`<br>`__int64>> const &,`<br>`class ATL::CStringT<`<br>`wchar_t, class`<br>`StrTraitMFC_DLL<`<br>`wchar_t, class ATL::`<br>`ChTraitsCRT<wchar_t>`<br>`>> const &, class`<br>`ATL::CStringT<`<br>`wchar_t, class`<br>`StrTraitMFC_DLL<`<br>`wchar_t, class ATL::`<br>`ChTraitsCRT<wchar_t>`<br>`>> const &)>::`<br>`DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fe58e8` · subobject +0x0 · 4 slots

COL `0x1432c8e18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b0a070` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141b0bcf0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x141b0c320` | `DelegateImpl::vfunc_2` | - |
| 3 | `0x141b0c8a0` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImplBase

**class** · size 0x8 (scan) · vftable `0x142df0018` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(class TPtr<struct TMarketBillDataParam>, class ATL::CAtlMap<enum ePayType, __int64, class ATL::CElementTraits<enum ePayType>, class ATL::CElementTraits<__int64>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>> const &)>::DelegateImplBase` · TD `0x143a6f410` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

### Vftable `0x142df0018` · subobject +0x0 · 4 slots

COL `0x143264538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bc0800` | `DelegateImplBase::Delegate::~Delegate` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<bool (__cdecl *)(int, class CMsgBoxData const &)>

**class** · size 0x10 (scan) · bases `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImplBase` (RTTI) · vftable `0x142de1f70` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<bool (__cdecl *)(int, class CMsgBoxData const &)>` · TD `0x143a6e370` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(int, class`<br>`CMsgBoxData const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142de1f70` · subobject +0x0 · 4 slots

COL `0x143262008` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b76cd0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140b76d90` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140b76df0` | `DelegateImpl::Invoke` | - |
| 3 | `0x140b76e60` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class BlackMarketPageItemRegister *, bool (__cdecl BlackMarketPageItemRegister::*)(int, class CMsgBoxData const &)>>

**class** · size 0x18 (scan) · bases `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImplBase` (RTTI) · vftable `0x142e712c8` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class BlackMarketPageItemRegister *, bool (__cdecl BlackMarketPageItemRegister::*)(int, class CMsgBoxData const &)>>` · TD `0x143a7d300` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(int, class`<br>`CMsgBoxData const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e712c8` · subobject +0x0 · 4 slots

COL `0x14327e820` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f17ad0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140f181e0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140f182d0` | `DelegateImpl::Invoke` | - |
| 3 | `0x140f18440` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class BlackMarketPageItemSearch *, bool (__cdecl BlackMarketPageItemSearch::*)(int, class CMsgBoxData const &)>>

**class** · size 0x18 (scan) · bases `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImplBase` (RTTI) · vftable `0x142e71278` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class BlackMarketPageItemSearch *, bool (__cdecl BlackMarketPageItemSearch::*)(int, class CMsgBoxData const &)>>` · TD `0x143a7d470` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(int, class`<br>`CMsgBoxData const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e71278` · subobject +0x0 · 4 slots

COL `0x14327e720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f17b10` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140f18240` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140f18310` | `DelegateImpl::Invoke` | - |
| 3 | `0x140f184a0` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class BlackMarketPageMesoRegister *, bool (__cdecl BlackMarketPageMesoRegister::*)(int, class CMsgBoxData const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImplBase` (RTTI) · vftable `0x142e72be8` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class BlackMarketPageMesoRegister *, bool (__cdecl BlackMarketPageMesoRegister::*)(int, class CMsgBoxData const &)>>` · TD `0x143a7d5a0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(int, class`<br>`CMsgBoxData const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e72be8` · subobject +0x0 · 4 slots

COL `0x14327ed38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f209d0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140f20cc0` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140f20f00` | `DelegateImpl::Invoke` | - |
| 3 | `0x140f21290` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class BlackMarketPageMesoSearch *, bool (__cdecl BlackMarketPageMesoSearch::*)(int, class CMsgBoxData const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImplBase` (RTTI) · vftable `0x142e72b70` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class BlackMarketPageMesoSearch *, bool (__cdecl BlackMarketPageMesoSearch::*)(int, class CMsgBoxData const &)>>` · TD `0x143a7d7b0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(int, class`<br>`CMsgBoxData const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e72b70` · subobject +0x0 · 4 slots

COL `0x14327ebb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f20ad0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140f20e40` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140f20fd0` | `DelegateImpl::Invoke` | - |
| 3 | `0x140f21410` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class CCashMarketMan *, bool (__cdecl CCashMarketMan::*)(int, class CMsgBoxData const &)>>

**class** · size 0x18 (scan) · bases `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImplBase` (RTTI) · vftable `0x142dd89a0` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class CCashMarketMan *, bool (__cdecl CCashMarketMan::*)(int, class CMsgBoxData const &)>>` · TD `0x143a6cbb0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(int, class`<br>`CMsgBoxData const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dd89a0` · subobject +0x0 · 4 slots

COL `0x14325e6c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b0a2e0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140b0cd80` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140b0cde0` | `DelegateImpl::Invoke` | - |
| 3 | `0x140b0ce50` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class CClubClientManager *, bool (__cdecl CClubClientManager::*)(int, class CMsgBoxData const &)>>

**class** · size 0x18 (scan) · bases `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImplBase` (RTTI) · vftable `0x142ddad38` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class CClubClientManager *, bool (__cdecl CClubClientManager::*)(int, class CMsgBoxData const &)>>` · TD `0x143a6cd90` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(int, class`<br>`CMsgBoxData const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddad38` · subobject +0x0 · 4 slots

COL `0x14325ecd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b19e90` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x140b1d180` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x140b1d1e0` | `DelegateImpl::Invoke` | - |
| 3 | `0x140b1d250` | `DelegateImpl::vfunc_3` | - |

## Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class CGameOptionInputDefault *, bool (__cdecl CGameOptionInputDefault::*)(int, class CMsgBoxData const &)>>

**class** · size 0x20 (scan) · bases `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImplBase` (RTTI) · vftable `0x142ec8908` · source - (RTTI only) · status rtti-only

RTTI `Delegate<bool __cdecl(int, class CMsgBoxData const &)>::DelegateImpl<struct std::pair<class CGameOptionInputDefault *, bool (__cdecl CGameOptionInputDefault::*)(int, class CMsgBoxData const &)>>` · TD `0x143a84e50` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Delegate<bool`<br>`__cdecl(int, class`<br>`CMsgBoxData const &)>`<br>`::DelegateImplBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ec8908` · subobject +0x0 · 4 slots

COL `0x14328dba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412540d0` | `DelegateImpl::~DelegateImpl` | - |
| 1 | `0x141255780` | `DelegateImpl::vfunc_1` | - |
| 2 | `0x1412557e0` | `DelegateImpl::Invoke` | - |
| 3 | `0x141255860` | `DelegateImpl::vfunc_3` | - |

---
[Class Atlas](Class-Atlas) · [Class Atlas - rtti-only](Class-Atlas---rtti-only)

