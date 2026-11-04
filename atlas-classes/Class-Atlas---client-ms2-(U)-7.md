# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 38 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## UINpcCreateDialog

**class** · size 0x1c0 (pin) · bases `UIDialog`, `UIEntityEventListener` (source) · vftable `0x142fcfb20` · source `src/ms2/client/ms2/uinpccreatedialog.h:46` · status partial

RTTI `UINpcCreateDialog` · TD `0x143a9b8e8` · 3 RTTI vftables, 91 slots · flags: rtti-vftables

> // UINpcCreateDialog ("NpcCreateDialog", UI type 0x4e46, RTTI .?AVUINpcCreateDialog@@, 0x1c0 bytes): the debug "create an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIEntityEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `std::vector<`<br>`CStringW>` | `m_files` | the npc ids |
| +0x198 | `int` | `m_nPendingNpc` | npc to walk to (0 =<br>none) |
| +0x19c | `bool` | `m_bFilesRead` |  |
| +0x19d | `bool` | `m_bEntriesBuilt` |  |
| +0x1a0 | `CStringW` | `m_strFilter` | the last search filter |
| +0x1a8 | `std::vector<`<br>`Unk_NpcEntry>` | `m_entries` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UINpcCreateDialog` | `0x141a6a590` | `virtual`<br>`~UINpcCreateDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141a6a680` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141a6a730` | `virtual int`<br>`vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x141a6a6d0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 1 | UIEntityEventListener | `vfunc_1` | `0x141a6b030` | `virtual void`<br>`vfunc_1(void*`<br>`pEvt)` |
| 3 | UIEntityEventListener | `vfunc_3` | `0x141a6b1a0` | `virtual void`<br>`vfunc_3(MS2Ptr<`<br>`CProxyGameObject>`<br>`spActor)` |

### Vftable `0x142fcfb20` · subobject +0x0 · 84 slots

COL `0x1432c5888` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a6d600` | `UINpcCreateDialog::~UINpcCreateDialog` | yes |
| 1 | `0x141a6a680` | `UINpcCreateDialog::GetTypeName` | yes |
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
| 13 | `0x141a6a730` | `UINpcCreateDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a6a6d0` | `UINpcCreateDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a6a870` | `UINpcCreateDialog::vfunc_28` | yes |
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
| 48 | `0x141a6d640` | `UINpcCreateDialog::vfunc_48` | - |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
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

### Vftable `0x142fcfdc8` · subobject +0x18 · 1 slots

COL `0x1432c5930` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fcfdd8` · subobject +0x178 · 6 slots

COL `0x1432c5958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a6d5b0` | `UINpcCreateDialog::~UINpcCreateDialog` | yes |
| 1 | `0x141a6b030` | `UINpcCreateDialog::vfunc_1` | yes |
| 2 | `0x141930770` | `UIEntityEventListener::vfunc_o70_2` | yes |
| 3 | `0x141a6b1a0` | `UINpcCreateDialog::vfunc_3` | yes |
| 4 | `0x1419307c0` | `UIEntityEventListener::vfunc_4` | yes |
| 5 | `0x1419307f0` | `UIEntityEventListener::vfunc_5` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2041`

## UINpcDuelHPBarDialog

**class** · size 0x198 (pin) · bases `UIDialog` (source) · vftable `0x142e52340` · source `src/ms2/client/ms2/uinpcduelhpbardialog.h:12` · status partial

RTTI `UINpcDuelHPBarDialog` · TD `0x143a687a8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uinpcduelhpbardialog.h - UINpcDuelHPBarDialog (RTTI .?AVUINpcDuelHPBarDialog@@, 0x198 bytes, UI id 0x4f62, swf

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nObjectId` | object id of the duel npc |
| +0x17c | `unsigned int` | `m_nEndTick` | tick at which the duel ends |
| +0x180 | `int` | `m_nBarCount` | hp bars of the npc (1 =<br>single) |
| +0x188 | `MS2Ptr<ASEffectManager>` | `m_effects` | buff icon container |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UINpcDuelHPBarDialog` | `0x140e6b850` | `virtual`<br>`~UINpcDuelHPBarDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e6b8a0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e6b9e0` | `virtual void`<br>`OnLoadComplete()` |
| 43 | own | `vfunc_43` | `0x140e6c6c0` | `virtual void vfunc_43(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140e6b8f0` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140e6b950` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e52340` · subobject +0x0 · 84 slots

COL `0x143279780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e6d260` | `UINpcDuelHPBarDialog::~UINpcDuelHPBarDialog` | yes |
| 1 | `0x140e6b8a0` | `UINpcDuelHPBarDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e6b9e0` | `UINpcDuelHPBarDialog::OnLoadComplete` | yes |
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
| 43 | `0x140e6c6c0` | `UINpcDuelHPBarDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e6d2a0` | `UINpcDuelHPBarDialog::vfunc_48` | - |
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
| 67 | `0x140e6b8f0` | `UINpcDuelHPBarDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140e6b950` | `UINpcDuelHPBarDialog::vfunc_72` | yes |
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

### Vftable `0x142e525e8` · subobject +0x18 · 1 slots

COL `0x143279820` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2284`

## UINpcPreviewDialog

**class** · size 0x1d8 (pin) · bases `UIDialog` (source) · vftable `0x142fd04c0` · source `src/ms2/client/ms2/uinpcpreviewdialog.h:41` · status partial

RTTI `UINpcPreviewDialog` · TD `0x143a9b910` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // UINpcPreviewDialog ("NpcPreviewDialog", UI type 0x4e89, RTTI .?AVUINpcPreviewDialog@@, 0x1d8 bytes): the debug "npc

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nNpcId` | the selected npc |
| +0x17c | `int` | `m_nActorOid` | object id of the preview<br>npc (0 = none) |
| +0x180 | `ATL::CAtlArray<`<br>`Unk_NpRow>` | `m_rows` |  |
| +0x1a0 | `ATL::CRBMap<unsigned`<br>`int, CStringW>` | `m_names` | npc id -> name |
| +0x1d0 | `int` | `m_bPending` | the animation names still<br>have to be listed |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141a6e100` | `virtual CString GetTypeName()` |
| 15 | own | `vfunc_15` | `0x141a6e510` | `virtual void vfunc_15()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const Scaleform:`<br>`:GFx::Value* pArgs, unsigned`<br>`int nArgs)` |
| 67 | own | `vfunc_67` | `0x141a6e150` | `virtual void vfunc_67()` |

### Vftable `0x142fd04c0` · subobject +0x0 · 84 slots

COL `0x1432c5980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a71b00` | `UINpcPreviewDialog::~UINpcPreviewDialog` | - |
| 1 | `0x141a6e100` | `UINpcPreviewDialog::GetTypeName` | yes |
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
| 15 | `0x141a6e510` | `UINpcPreviewDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a6e190` | `UINpcPreviewDialog::vfunc_28` | yes |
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
| 48 | `0x141a71e20` | `UINpcPreviewDialog::vfunc_48` | - |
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
| 67 | `0x141a6e150` | `UINpcPreviewDialog::vfunc_67` | yes |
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

### Vftable `0x142fd0768` · subobject +0x18 · 1 slots

COL `0x1432c5a20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2051`, `src/ms2/client/ms2/uitalkcinematic.cpp:81`

## UIObject

**class** · size 0x68 (pin) · bases `UISwfEntity` (source) · vftable `0x142ee9d58` · source `src/ms2/client/ms2/uiobject.h:16` · status partial

RTTI `UIObject` · TD `0x143a59c28` · 2 RTTI vftables, 53 slots · flags: no-fields, rtti-vftables

> // uiobject.h - UIObject (RTTI .?AVUIObject@@, 0x68 bytes, no fields of its own), the base of every game UI object

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIObject` | `0x14131e1a0` | `virtual ~UIObject()` |
| 1 | own | `GetTypeName` | `0x14131e1e0` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x14131eae0` | `virtual void OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x14131ec00` | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x14131ed10` | `virtual void vfunc_26()` |
| 42 | own | `vfunc_42` | `0x14131ee90` | `virtual void vfunc_42(`<br>`GfxException* pException)` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, const CString&`<br>`strMethod, ASData* pArgs)` |
| 47 | own | `vfunc_47` | `0x14131edb0` | `virtual void vfunc_47(int`<br>`n)` |
| 48 | own | `vfunc_48` | - | `virtual int vfunc_48() = 0` |
| 49 | own | `vfunc_49` | `0x14131edf0` | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 50 | own | `vfunc_50` | `0x14131ee10` | `virtual void vfunc_50(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51(`<br>`const Scaleform::GFx::`<br>`FunctionHandler::Params&`<br>`params)` |

### Vftable `0x142ee9d58` · subobject +0x0 · 52 slots

COL `0x143291d80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14131f400` | `UIObject::~UIObject` | yes |
| 1 | `0x14131e1e0` | `UIObject::GetTypeName` | yes |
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
| 41 | `0x1422dc8c0` | `UISwfEntity::vfunc_41` | - |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142ee9f00` · subobject +0x18 · 1 slots

COL `0x143291da8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UIObjectCreateDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142eea108` · source `src/ms2/client/ms2/uiobjectcreatedialog.h:21` · status partial

RTTI `UIObjectCreateDialog` · TD `0x143a87718` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // UIObjectCreateDialog ("ObjectCreateDialog", UI type 0x4ed0, RTTI .?AVUIObjectCreateDialog@@, 0x178 bytes = UIDialog):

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
| 0 | own | `~UIObjectCreateDialog` | `0x1413203e0` | `virtual`<br>`~UIObjectCreateDialog(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x14131f700` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x14131f7a0` | `virtual int vfunc_13(`<br>`)` |
| 20 | own | `OnLoadInit` | `0x14131f750` | `virtual void`<br>`OnLoadInit()` |
| 26 | own | `vfunc_26` | `0x14131f780` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |

### Vftable `0x142eea108` · subobject +0x0 · 84 slots

COL `0x143291e50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141320480` | `UIObjectCreateDialog::~UIObjectCreateDialog` | yes |
| 1 | `0x14131f700` | `UIObjectCreateDialog::GetTypeName` | yes |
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
| 13 | `0x14131f7a0` | `UIObjectCreateDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131f750` | `UIObjectCreateDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131f780` | `UIObjectCreateDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14131f800` | `UIObjectCreateDialog::vfunc_28` | yes |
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
| 48 | `0x141320530` | `UIObjectCreateDialog::vfunc_48` | - |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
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

### Vftable `0x142eea3b0` · subobject +0x18 · 1 slots

COL `0x143291ef0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2072`

## UIObjectStoreDialog

**class** · size 0x1a0 (pin) · bases `UIDialog`, `UIStatusEventListener` (source) · vftable `0x142fd0970` · source `src/ms2/client/ms2/uiobjectstoredialog.h:13` · status partial

RTTI `UIObjectStoreDialog` · TD `0x143a847a8` · 3 RTTI vftables, 118 slots · flags: rtti-vftables

> // uiobjectstoredialog.h - UIObjectStoreDialog (RTTI .?AVUIObjectStoreDialog@@, 0x1a0 bytes, UIDialog + UIStatusEventListener,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `CString` | `m_180` | the bag id (starts as the dialog name) |
| +0x188 | `int` | `m_188` | the inventory was open when this opened |
| +0x190 | `CString` | `m_190` | the store key |
| +0x198 | `int` | `m_198` | the item type |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIObjectStoreDialog` | `0x141a72550` | `virtual`<br>`~UIObjectStoreDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141a725e0` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x141a729d0` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141a72a60` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141a72dd0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 54 | own | `vfunc_54` | `0x141a729a0` | `virtual int`<br>`vfunc_54(void*`<br>`pCfg)` |
| 65 | own | `vfunc_65` | `0x141a72690` | `virtual int`<br>`vfunc_65()` |
| 66 | own | `vfunc_66` | `0x141a726e0` | `virtual void`<br>`vfunc_66()` |
| 67 | own | `vfunc_67` | `0x141a72860` | `virtual void`<br>`vfunc_67()` |
| 84 | own | `vfunc_84` | `0x141a72630` | `virtual void`<br>`vfunc_84(const`<br>`CString& strKey,`<br>`int nItemType)` |
| 0 | IMessageListener | `OnMessage` | `0x141a72d80` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |
| 1 | o178 | `vfunc_oa0_1` | `0x141a72e50` | `virtual int`<br>`vfunc_oa0_1()` |
| 7 | o178 | `vfunc_oa0_7` | `0x141a72f00` | `virtual void`<br>`vfunc_oa0_7(int`<br>`a1, CStringW s)` |
| 9 | o178 | `vfunc_oa0_9` | `0x141a72ea0` | `virtual void`<br>`vfunc_oa0_9(`<br>`unsigned short`<br>`a1)` |

### Vftable `0x142fd0970` · subobject +0x0 · 85 slots

COL `0x1432c5a48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a73290` | `UIObjectStoreDialog::~UIObjectStoreDialog` | yes |
| 1 | `0x141a725e0` | `UIObjectStoreDialog::GetTypeName` | yes |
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
| 20 | `0x141a729d0` | `UIObjectStoreDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a72a60` | `UIObjectStoreDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a72dd0` | `UIObjectStoreDialog::vfunc_28` | yes |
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
| 48 | `0x141a732d0` | `UIObjectStoreDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141923c90` | `UIDialog::vfunc_53` | yes |
| 54 | `0x141a729a0` | `UIObjectStoreDialog::vfunc_54` | yes |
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
| 65 | `0x141a72690` | `UIObjectStoreDialog::vfunc_65` | yes |
| 66 | `0x141a726e0` | `UIObjectStoreDialog::vfunc_66` | yes |
| 67 | `0x141a72860` | `UIObjectStoreDialog::vfunc_67` | yes |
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
| 84 | `0x141a72630` | `UIObjectStoreDialog::vfunc_84` | yes |

### Vftable `0x142fd0c20` · subobject +0x18 · 1 slots

COL `0x1432c5af0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a72d80` | `UIObjectStoreDialog::OnMessage` | yes |

### Vftable `0x142fd0c30` · subobject +0x178 · 32 slots

COL `0x1432c5b18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a73284` | `UIObjectStoreDialog::~UIObjectStoreDialog` | yes |
| 1 | `0x141a72e50` | `UIObjectStoreDialog::vfunc_oa0_1` | yes |
| 2 | `0x140aa6d70` | `UIStatusEventListener::vfunc_oa0_2` | yes |
| 3 | `0x140ba4fc0` | `UIStatusEventListener::vfunc_oa0_3` | - |
| 4 | `0x140ba4fe0` | `UIStatusEventListener::vfunc_oa0_4` | - |
| 5 | `0x140aa6d80` | `UIStatusEventListener::vfunc_oa0_5` | yes |
| 6 | `0x140aa6d90` | `UIStatusEventListener::vfunc_oa0_6` | yes |
| 7 | `0x141a72f00` | `UIObjectStoreDialog::vfunc_oa0_7` | yes |
| 8 | `0x140aa6e60` | `UIStatusEventListener::vfunc_oa0_8` | yes |
| 9 | `0x141a72ea0` | `UIObjectStoreDialog::vfunc_oa0_9` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/functioncubeobject.cpp:319`, `src/ms2/client/ms2/uiservice.cpp:2111`

## UIObserveDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142fd0e78` · source `src/ms2/client/ms2/uiobservedialog.h:14` · status partial

RTTI `UIObserveDialog` · TD `0x143a8d9b8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiobservedialog.h - UIObserveDialog (RTTI .?AVUIObserveDialog@@, 0x188 bytes: UIDialog + the observed player's name),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `CStringW` | `m_strName` | observed player's name |
| +0x180 | `bool` | `m_bCenterCamera` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIObserveDialog` | `0x141a73750` | `virtual ~UIObserveDialog(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x141a73360` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141a734d0` | `virtual int vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x141a733b0` | `virtual void OnLoadInit(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x141a733e0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned int`<br>`nArgs)` |
| 48 | own | `vfunc_48` | `0x141a737c0` | `virtual int vfunc_48()` |
| 67 | own | `vfunc_67` | `0x141a73580` | `virtual void vfunc_67()` |

### Vftable `0x142fd0e78` · subobject +0x0 · 84 slots

COL `0x1432c5b40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a73780` | `UIObserveDialog::~UIObserveDialog` | yes |
| 1 | `0x141a73360` | `UIObserveDialog::GetTypeName` | yes |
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
| 13 | `0x141a734d0` | `UIObserveDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141a733b0` | `UIObserveDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a733e0` | `UIObserveDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a73540` | `UIObserveDialog::vfunc_28` | yes |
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
| 48 | `0x141a737c0` | `UIObserveDialog::vfunc_48` | yes |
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
| 67 | `0x141a73580` | `UIObserveDialog::vfunc_67` | yes |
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

### Vftable `0x142fd1120` · subobject +0x18 · 1 slots

COL `0x1432c5be0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:830`, `src/ms2/client/ms2/uiservice.cpp:2123`

## UIOtherPetSystemDialog

**class** · size 0x1f8 (pin) · bases `UIPetSystemDialog` (source) · vftable `0x142e527c8` · source `src/ms2/client/ms2/uiotherpetsystemdialog.h:13` · status partial

RTTI `UIOtherPetSystemDialog` · TD `0x143a73c98` · 3 RTTI vftables, 122 slots · flags: rtti-vftables

> // uiotherpetsystemdialog.h - UIOtherPetSystemDialog (RTTI .?AVUIOtherPetSystemDialog@@, 0x1f8 bytes, base

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIPetSystemDialog` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 7 | `UIItemEventListener` | 376 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1e0 | `int` | `m_1e0` | the owner (game object id) |
| +0x1e8 | `MS2Ptr<CItem>` | `m_1e8` | the pet item |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140e6d450` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e6d580` | `virtual void OnLoadComplete(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140e6d540` | `virtual void vfunc_67()` |
| 84 | own | `vfunc_84` | `0x140e6d650` | `virtual int vfunc_84()` |
| 85 | own | `vfunc_85` | `0x140e6d660` | `virtual MS2Ptr<CItem>`<br>`vfunc_85()` |

### Vftable `0x142e527c8` · subobject +0x0 · 86 slots

COL `0x143279848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e6da50` | `UIOtherPetSystemDialog::`<br>`~UIOtherPetSystemDialog` | - |
| 1 | `0x140e6d450` | `UIOtherPetSystemDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e6d580` | `UIOtherPetSystemDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x140e74360` | `UIPetSystemDialog::vfunc_25` | yes |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e74120` | `UIPetSystemDialog::vfunc_28` | yes |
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
| 45 | `0x140e74090` | `UIPetSystemDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e6dc30` | `UIOtherPetSystemDialog::vfunc_48` | - |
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
| 65 | `0x140e735e0` | `UIPetSystemDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140e6d540` | `UIOtherPetSystemDialog::vfunc_67` | yes |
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
| 79 | `0x140e74480` | `UIPetSystemDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x140e74420` | `UIPetSystemDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x140e6d650` | `UIOtherPetSystemDialog::vfunc_84` | yes |
| 85 | `0x140e6d660` | `UIOtherPetSystemDialog::vfunc_85` | yes |

### Vftable `0x142e52a80` · subobject +0x18 · 1 slots

COL `0x143279980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e52a90` · subobject +0x178 · 35 slots

COL `0x1432799a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e6da04` | `UIOtherPetSystemDialog::`<br>`~UIOtherPetSystemDialog` | - |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140e744e0` | `UIPetSystemDialog::vfunc_3` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/tabcontentspetinfo.cpp:173`, `src/ms2/client/ms2/uiservice.cpp:2253`

## UIOxQuizDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e52c70` · source `src/ms2/client/ms2/uioxquizdialog.h:11` · status partial

RTTI `UIOxQuizDialog` · TD `0x143a78ee0` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

> // uioxquizdialog.h - UIOxQuizDialog (RTTI .?AVUIOxQuizDialog@@, 0x180 bytes, base UIDialog, UI id 0x4f7d, swf

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bEnable` | set by the OX quiz manager |
| +0x178 | `unsigned` | `m_178` | tick the cool time started at |
| +0x17c | `float` | `m_17c` | the cool time (seconds), 10 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIOxQuizDialog` | `0x140e6e490` | `virtual ~UIOxQuizDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e6e4d0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e6e550` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140e6e580` | `virtual int vfunc_28(`<br>`const char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 65 | own | `vfunc_65` | `0x140e6e520` | `virtual int vfunc_65()` |

### Vftable `0x142e52c70` · subobject +0x0 · 84 slots

COL `0x1432799d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e6eae0` | `UIOxQuizDialog::~UIOxQuizDialog` | yes |
| 1 | `0x140e6e4d0` | `UIOxQuizDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e6e550` | `UIOxQuizDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e6e580` | `UIOxQuizDialog::vfunc_28` | yes |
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
| 48 | `0x140e6eb20` | `UIOxQuizDialog::vfunc_48` | - |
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
| 65 | `0x140e6e520` | `UIOxQuizDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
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

### Vftable `0x142e52f18` · subobject +0x18 · 1 slots

COL `0x143279a70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2300`, `src/ms2/unnamed/unit_140dfef30_ugcoxevent.cpp:50`

## UIPartyDialog

**class** · size 0x1e8 (pin) · bases `UIDialog` (source) · vftable `0x142fd2460` · source `src/ms2/client/ms2/uipartydialog.h:48` · status partial

RTTI `UIPartyDialog` · TD `0x143a6b7e8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // panel of the party window), UIPartyDialog (RTTI .?AVUIPartyDialog@@, 0x1e8, UI id 0x4e33?, swf "PartyDialog"),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `MS2Ptr<ASButton>` | `m_enterDungeon` | "m_enterDungeon" |
| +0x188 | `MS2Ptr<ASButton>` | `m_recall` | "m_recall" |
| +0x198 | `MS2Ptr<ASButton>` | `m_createClub` | "m_createClub" |
| +0x1a8 | `MS2Ptr<ASButton>` | `m_giveUpDungeon` | "m_giveUpDungeon" |
| +0x1b8 | `MS2Ptr<ASMovieClip>` | `m_dungeonName` | "m_dungeonName" |
| +0x1c8 | `MS2Ptr<ASPartyVotePage>` | `m_vote` | "m_partyVote" |
| +0x1d8 | `Unk_IntervalTimer` | `m_timer` |  |
| +0x1e0 | `unsigned int` | `m_deadline` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPartyDialog` | `0x141a74c50` | `virtual`<br>`~UIPartyDialog()` |
| 1 | own | `GetTypeName` | `0x141a74d00` | `virtual CString`<br>`GetTypeName()` |
| 15 | own | `vfunc_15` | `0x141a769d0` | `virtual void`<br>`vfunc_15()` |
| 22 | own | `OnLoadComplete` | `0x141a75a80` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141a767d0` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141a76a80` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 45 | own | `vfunc_45` | `0x141a76ff0` | `virtual void`<br>`vfunc_45(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`const CString&`<br>`strMethod, ASData*`<br>`pArgs)` |
| 48 | own | `vfunc_48` | `0x141a7aa70` | `virtual int`<br>`vfunc_48()` |
| 0 | IMessageListener | `OnMessage` | `0x141a774d0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fd2460` · subobject +0x0 · 84 slots

COL `0x1432c5c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a7aa30` | `UIPartyDialog::~UIPartyDialog` | yes |
| 1 | `0x141a74d00` | `UIPartyDialog::GetTypeName` | yes |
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
| 15 | `0x141a769d0` | `UIPartyDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a75a80` | `UIPartyDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141a767d0` | `UIPartyDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a76a80` | `UIPartyDialog::vfunc_28` | yes |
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
| 45 | `0x141a76ff0` | `UIPartyDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141a7aa70` | `UIPartyDialog::vfunc_48` | yes |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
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

### Vftable `0x142fd2708` · subobject +0x18 · 1 slots

COL `0x1432c5d28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a774d0` | `UIPartyDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2090`, `src/ms2/placeholder/partyuidialogs.h:14`

## UIPartyDPSDialog

**class** · size 0x1a0 (pin) · bases `UIDialog` (source) · vftable `0x142fd2b18` · source `src/ms2/client/ms2/uipartydialog.h:109` · status partial

TD `0x143a923f0` · 2 RTTI vftables, 85 slots · flags: assumed-names, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `Unk_IntervalTimer` | `m_tick` |  |
| +0x180 | `std::vector<MS2Ptr<`<br>`CPartyMember> >` | `m_members` | the ranking |
| +0x198 | `int` | `m_nGroup` | battle record group (1) |
| +0x19c | `int` | `m_nMode` | value kind shown |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPartyDPSDialog` | `0x141a7b100` | `virtual`<br>`~UIPartyDPSDialog()` |
| 1 | own | `GetTypeName` | `0x141a7b150` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141a7bc10` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x141a7bc70` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 48 | own | `vfunc_48` | `0x141a7c4b0` | `virtual int vfunc_48()` |
| 67 | own | `vfunc_67` | `0x141a7bbf0` | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | `0x141a7c210` | `virtual void vfunc_72()` |

### Vftable `0x142fd2b18` · subobject +0x0 · 84 slots

COL `0x1432c5f50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a7c470` | `UIPartyDPSDialog::~UIPartyDPSDialog` | yes |
| 1 | `0x141a7b150` | `UIPartyDPSDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a7bc10` | `UIPartyDPSDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a7bc70` | `UIPartyDPSDialog::vfunc_28` | yes |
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
| 48 | `0x141a7c4b0` | `UIPartyDPSDialog::vfunc_48` | yes |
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
| 67 | `0x141a7bbf0` | `UIPartyDPSDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141a7c210` | `UIPartyDPSDialog::vfunc_72` | yes |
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

### Vftable `0x142fd2dc0` · subobject +0x18 · 1 slots

COL `0x1432c5ff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2125`, `src/ms2/placeholder/partyuidialogs.h:6`

## UIPartySearchDialog

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142e87c48` · source `src/ms2/client/ms2/uipartysearchdialog.h:14` · status partial

RTTI `UIPartySearchDialog` · TD `0x143a7f768` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uipartysearchdialog.h - UIPartySearchDialog (RTTI .?AVUIPartySearchDialog@@, 0x190 bytes, UI id 0x4eda, swf

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_178` | a search is queued |
| +0x17c | `unsigned int` | `m_17c` | tick of the last search |
| +0x180 | `MS2Ptr<CMatchPartyRecruitSchCond>` | `m_180` | the search condition |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPartySearchDialog` | `0x140f8c530` | `virtual`<br>`~UIPartySearchDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f8c580` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x140f8ca80` | `virtual int`<br>`vfunc_13()` |
| 15 | own | `vfunc_15` | `0x140f8c9c0` | `virtual void`<br>`vfunc_15()` |
| 22 | own | `OnLoadComplete` | `0x140f8c740` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x140f8c970` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x140f8cdf0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x140f8c5d0` | `virtual int`<br>`vfunc_65()` |
| 73 | own | `vfunc_73` | `0x140f8c650` | `virtual int`<br>`vfunc_73()` |
| 79 | own | `vfunc_79` | `0x140f8c6b0` | `virtual void`<br>`vfunc_79(void*`<br>`pEvent)` |
| 0 | IMessageListener | `OnMessage` | `0x140f8cc10` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e87c48` · subobject +0x0 · 84 slots

COL `0x1432820a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f8fda0` | `UIPartySearchDialog::~UIPartySearchDialog` | yes |
| 1 | `0x140f8c580` | `UIPartySearchDialog::GetTypeName` | yes |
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
| 13 | `0x140f8ca80` | `UIPartySearchDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x140f8c9c0` | `UIPartySearchDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140f8c740` | `UIPartySearchDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140f8c970` | `UIPartySearchDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f8cdf0` | `UIPartySearchDialog::vfunc_28` | yes |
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
| 48 | `0x140f900f0` | `UIPartySearchDialog::vfunc_48` | - |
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
| 65 | `0x140f8c5d0` | `UIPartySearchDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x140f8c650` | `UIPartySearchDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x140f8c6b0` | `UIPartySearchDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e87ef0` · subobject +0x18 · 1 slots

COL `0x143282148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f8cc10` | `UIPartySearchDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uipartysearchregisterdialog.cpp:52`, `src/ms2/client/ms2/uiservice.cpp:2176`

## UIPartySearchRegisterDialog

**class** · size 0x228 (pin) · bases `UIModalDialog` (source) · vftable `0x142eeacc0` · source `src/ms2/client/ms2/uipartysearchregisterdialog.h:29` · status partial

RTTI `UIPartySearchRegisterDialog` · TD `0x143a87818` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uipartysearchregisterdialog.h - UIPartySearchRegisterDialog (RTTI .?AVUIPartySearchRegisterDialog@@, 0x228 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIModalDialog` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `Unk_PsRegState` | `m_180` | the title being registered |
| +0x190 | `Unk_PsRegState` | `m_190` | the title last registered |
| +0x1a0 | `Unk_PsRegState` | `m_1a0` |  |
| +0x1b0 | `MS2Ptr<ASDropdownMenu>` | `m_1b0` | m_maxUserCountCombo |
| +0x1c0 | `MS2Ptr<ASTextInput>` | `m_1c0` | m_inputTitle |
| +0x1d0 | `MS2Ptr<ASCheckBox>` | `m_1d0` | m_checkAllowAutoJoin |
| +0x1e0 | `MS2Ptr<ASButton>` | `m_1e0` | m_btnRegister |
| +0x1f0 | `MS2Ptr<ASButton>` | `m_1f0` | m_btnRemove |
| +0x200 | `ATL::CAtlArray<CStringW>` | `m_200` | random title templates |
| +0x220 | `CStringW` | `m_220` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPartySearchRegisterDialog` | `0x1413207b0` | `virtual`<br>`~UIPartySearchRegisterDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1413208b0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141321960` | `virtual int`<br>`vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x1413209d0` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141320a10` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x1413218d0` | `virtual void`<br>`vfunc_26()` |
| 67 | own | `vfunc_67` | `0x141320900` | `virtual void`<br>`vfunc_67()` |
| 73 | own | `vfunc_73` | `0x141320940` | `virtual int`<br>`vfunc_73()` |
| 0 | IMessageListener | `OnMessage` | `0x141321b30` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142eeacc0` · subobject +0x0 · 84 slots

COL `0x143291f18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141322930` | `UIPartySearchRegisterDialog::`<br>`~UIPartySearchRegisterDialog` | yes |
| 1 | `0x1413208b0` | `UIPartySearchRegisterDialog::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141a55380` | `UIModalDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141321960` | `UIPartySearchRegisterDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1413209d0` | `UIPartySearchRegisterDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141320a10` | `UIPartySearchRegisterDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1413218d0` | `UIPartySearchRegisterDialog::vfunc_26` | yes |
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
| 47 | `0x141a556d0` | `UIModalDialog::vfunc_47` | yes |
| 48 | `0x1413229a0` | `UIPartySearchRegisterDialog::vfunc_48` | - |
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
| 67 | `0x141320900` | `UIPartySearchRegisterDialog::vfunc_67` | yes |
| 68 | `0x141a555e0` | `UIModalDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141320940` | `UIPartySearchRegisterDialog::vfunc_73` | yes |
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

### Vftable `0x142eeaf68` · subobject +0x18 · 1 slots

COL `0x143291fc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141321b30` | `UIPartySearchRegisterDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2177`, `src/ms2/placeholder/partyuidialogs.h:9`

## UIPaybackDialog

**class** · size 0x180 (pin) · bases `UIDialog`, `UIStatusEventListener` (source) · vftable `0x142e53350` · source `src/ms2/client/ms2/uipaybackdialog.h:18` · status partial

RTTI `UIPaybackDialog` · TD `0x143a6b950` · 3 RTTI vftables, 117 slots · flags: no-fields, rtti-vftables

> // uipaybackdialog.h - UIPaybackDialog (RTTI .?AVUIPaybackDialog@@, 0x180 bytes, bases UIDialog and UIStatusEventListener

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPaybackDialog` | `0x140e6ed70` | `virtual ~UIPaybackDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e6ee70` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e6ef20` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140e6efe0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned int`<br>`nArgs)` |
| 67 | own | `vfunc_67` | `0x140e6eec0` | `virtual void vfunc_67()` |

### Vftable `0x142e53350` · subobject +0x0 · 84 slots

COL `0x143279a98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e70450` | `UIPaybackDialog::~UIPaybackDialog` | yes |
| 1 | `0x140e6ee70` | `UIPaybackDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e6ef20` | `UIPaybackDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e6efe0` | `UIPaybackDialog::vfunc_28` | yes |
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
| 48 | `0x140e70550` | `UIPaybackDialog::vfunc_48` | - |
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
| 67 | `0x140e6eec0` | `UIPaybackDialog::vfunc_67` | yes |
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

### Vftable `0x142e535f8` · subobject +0x18 · 1 slots

COL `0x143279b40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e53608` · subobject +0x178 · 32 slots

COL `0x143279b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e703c0` | `UIPaybackDialog::~UIPaybackDialog` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/paybackmanagerclient.cpp:49`, `src/ms2/client/ms2/uiservice.cpp:2318`, `src/ms2/placeholder/uipaybackdialog.h:8`

## UIPcBangDialog

**class** · size 0x2b8 (pin) · bases `UIDialog` (source) · vftable `0x142eebaa0` · source `src/ms2/client/ms2/uipcbangdialog.h:49` · status partial

RTTI `UIPcBangDialog` · TD `0x143a87a30` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uipcbangdialog.h - UIPcBangDialog (RTTI .?AVUIPcBangDialog@@, 0x2b8 bytes; UI type 0x4ecf "PcBangDialog"): the PC

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nState` | 1 once the info packet<br>arrived |
| +0x17c | `unsigned char` | `m_nGrade` | PC bang grade (0: not a<br>PC bang) |
| +0x180 | `int` | `m_bGiftOrderDirty` | m_giftOrder must be<br>rebuilt |
| +0x184 | `unsigned` | `m_nStartTime` | server time the session<br>started |
| +0x188 | `int` | `m_nPlayTime` | play time before the<br>session (ms) |
| +0x18c | `Unk_PartyBits` | `m_received` | received play-time<br>bonuses (bit per tier) |
| +0x190 | `CString` | `m_strBanner` | the banner file shown |
| +0x198 | `int` | `m_nBuffId` | the PC bang buff<br>(additional effect id) |
| +0x1a0 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`PlayBonusItemGift> >` | `m_playBonus` | play-time bonus tiers |
| +0x1c0 | `ATL::CRBMap<`<br>`unsigned, MS2Ptr<`<br>`ItemGiftPcBang> >` | `m_gifts` | PC bang gift items by<br>gift id |
| +0x1f0 | `std::vector<MS2Ptr<`<br>`ItemGiftPcBang> >` | `m_giftOrder` | m_gifts in display<br>order |
| +0x208 | `int` | `m_nReceivable` | reached but not<br>received tiers |
| +0x20c | `Unk_PcBangTimer` | `m_playTimeTimer` | 30 s |
| +0x214 | `Unk_PcBangTimer` | `m_receivableTimer` | 10 s |
| +0x220 | `CBannerUrlGetter` | `m_banner` |  |
| +0x258 | `MS2Ptr<ASTileList>` | `m_spGiftList` | "m_giftList" |
| +0x268 | `MS2Ptr<ASMovieClip>` | `m_spBanner` | "m_banner" |
| +0x278 | `ATL::CAtlArray<`<br>`MS2Ptr<ASMovieClip>`<br>`>` | `m_rows` | "m_timeBonus{0}" |
| +0x298 | `ATL::CAtlArray<`<br>`MS2Ptr<ASButton> >` | `m_getButtons` | "itemGetButton" of each<br>row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPcBangDialog` | `0x1413230d0` | `virtual ~UIPcBangDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141323490` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x1413234e0` | `virtual void OnLoadInit()` |
| 26 | own | `vfunc_26` | `0x141323910` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141323e20` | `virtual int vfunc_28(`<br>`const char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 49 | own | `vfunc_49` | `0x1413239a0` | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 72 | own | `vfunc_72` | `0x141323d60` | `virtual void vfunc_72()` |

### Vftable `0x142eebaa0` · subobject +0x0 · 84 slots

COL `0x143292068` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141329500` | `UIPcBangDialog::~UIPcBangDialog` | yes |
| 1 | `0x141323490` | `UIPcBangDialog::GetTypeName` | yes |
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
| 20 | `0x1413234e0` | `UIPcBangDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141323910` | `UIPcBangDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141323e20` | `UIPcBangDialog::vfunc_28` | yes |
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
| 48 | `0x1413298e0` | `UIPcBangDialog::vfunc_48` | - |
| 49 | `0x1413239a0` | `UIPcBangDialog::vfunc_49` | yes |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141323d60` | `UIPcBangDialog::vfunc_72` | yes |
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

### Vftable `0x142eebd48` · subobject +0x18 · 1 slots

COL `0x143292108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2166`, `src/ms2/client/ms2/uiupperhuddialog.cpp:346`

## UIPCInfoDialog

**class** · size 0x1e8 (pin) · bases `UIDialog`, `UIUGCEventListener`, `IUIAvatarEventListener` (source) · vftable `0x142eed528` · source `src/ms2/client/ms2/uipcinfodialog.h:22` · status partial

RTTI `UIPCInfoDialog` · TD `0x143a87c58` · 4 RTTI vftables, 120 slots · flags: rtti-vftables

> // (equipment, gems, stats, profile, guild, wedding); UIMyInfoDialog derives from it. RTTI .?AVUIPCInfoDialog@@

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIUGCEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `IUIAvatarEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x188 | `__int64` | `m_188` | the character asked for |
| +0x190 | `MS2Ptr<PCInfo>` | `m_spInfo` |  |
| +0x1a0 | `CString` | `m_strEquipBag` | "PcInfoDialog.Equip" |
| +0x1a8 | `CString` | `m_strGemBag` | "PcInfoDialog.Gem" |
| +0x1b0 | `int` | `m_nTab` |  |
| +0x1b8 | `MS2Ptr<ASButton>` | `m_spMyNews` | "m_myNews" |
| +0x1c8 | `MS2Ptr<UIAvatarBase>` | `m_spAvatar` |  |
| +0x1d8 | `__int64` | `m_1d8` | the character of the last<br>request |
| +0x1e0 | `Unk_IntervalTimer` | `m_1e0` | request timer (5 s) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPCInfoDialog` | `0x14132bea0` | `virtual`<br>`~UIPCInfoDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14132c030` | `virtual CString`<br>`GetTypeName()` |
| 16 | own | `vfunc_16` | `0x141337380` | `virtual void`<br>`vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1413373b0` | `virtual bool`<br>`vfunc_17()` |
| 22 | own | `OnLoadComplete` | `0x14132dc20` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 25 | own | `vfunc_25` | `0x141337040` | `virtual void`<br>`vfunc_25(void*`<br>`p1, TPtr<`<br>`Unk_UISwfEntity_25>`<br>`p2, void* p3,`<br>`void* p4)` |
| 26 | own | `vfunc_26` | `0x14132d600` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x14132e890` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 45 | own | `vfunc_45` | `0x14132e850` | `virtual void`<br>`vfunc_45(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`const CString&`<br>`strMethod,`<br>`ASData* pArgs)` |
| 46 | own | `vfunc_46` | `0x14132da70` | `virtual int`<br>`vfunc_46()` |
| 65 | own | `vfunc_65` | `0x14132d500` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x14132d530` | `virtual void`<br>`vfunc_67()` |
| 79 | own | `vfunc_79` | `0x14132d630` | `virtual void`<br>`vfunc_79(void*`<br>`pPacket)` |
| 84 | own | `vfunc_84` | `0x14132fb40` | `virtual void`<br>`vfunc_84()` |
| 85 | own | `vfunc_85` | `0x14132fec0` | `virtual void`<br>`vfunc_85()` |
| 86 | own | `vfunc_86` | `0x14132ff30` | `virtual void`<br>`vfunc_86()` |
| 87 | own | `vfunc_87` | `0x1413322c0` | `virtual void`<br>`vfunc_87()` |
| 88 | own | `vfunc_88` | `0x141332e00` | `virtual void`<br>`vfunc_88(int`<br>`nTab)` |
| 89 | own | `vfunc_89` | `0x141332fc0` | `virtual void`<br>`vfunc_89()` |
| 90 | own | `vfunc_90` | `0x141333000` | `virtual void`<br>`vfunc_90(int`<br>`nTab)` |
| 91 | own | `vfunc_91` | `0x141333060` | `virtual void`<br>`vfunc_91(int`<br>`nStat)` |
| 92 | own | `vfunc_92` | `0x141333070` | `virtual void`<br>`vfunc_92()` |
| 93 | own | `vfunc_93` | `0x141333080` | `virtual int`<br>`vfunc_93()` |
| 94 | own | `vfunc_94` | `0x141333180` | `virtual void`<br>`vfunc_94(const`<br>`unsigned int&`<br>`nJob)` |
| 95 | own | `vfunc_95` | `0x141333340` | `virtual void`<br>`vfunc_95(const`<br>`unsigned short&`<br>`nLevel)` |
| 96 | own | `vfunc_96` | `0x141333420` | `virtual void`<br>`vfunc_96(int`<br>`nTitle, const`<br>`ATL::CAtlArray<`<br>`unsigned int>&`<br>`aTitles)` |
| 97 | own | `vfunc_97` | `0x1413338e0` | `virtual void`<br>`vfunc_97(const`<br>`CStringW&`<br>`strName)` |
| 98 | own | `vfunc_98` | `0x141333980` | `virtual void`<br>`vfunc_98(const`<br>`CStringW&`<br>`strProfile)` |
| 99 | own | `vfunc_99` | `0x141333bb0` | `virtual void`<br>`vfunc_99(const`<br>`CStringW&`<br>`strMemo)` |
| 100 | own | `vfunc_100` | `0x141333cb0` | `virtual void`<br>`vfunc_100(int`<br>`nGender, unsigned`<br>`int nSkin)` |
| 101 | own | `vfunc_101` | `0x141333dd0` | `virtual void`<br>`vfunc_101(const`<br>`CStringW&`<br>`strAddress)` |
| 102 | own | `vfunc_102` | `0x141334000` | `virtual void`<br>`vfunc_102(int`<br>`nPoint, int`<br>`nRank)` |
| 103 | own | `vfunc_103` | `0x141334120` | `virtual void`<br>`vfunc_103(const`<br>`CStringW&`<br>`strGuild, const`<br>`CStringW&`<br>`strRank)` |
| 104 | own | `vfunc_104` | `0x141334320` | `virtual void`<br>`vfunc_104(int`<br>`nTrophy)` |
| 105 | own | `vfunc_105` | `0x141334390` | `virtual void`<br>`vfunc_105(const`<br>`int& nLevel)` |
| 106 | own | `vfunc_106` | `0x141334550` | `virtual void`<br>`vfunc_106()` |
| 0 | IMessageListener | `OnMessage` | `0x14132e4d0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |
| 1 | IUIAvatarEventListener | `vfunc_o178_1` | `0x1413373f0` | `virtual int`<br>`vfunc_o178_1(`<br>`void* pAvatar)` |
| 1 | UGC | `vfunc_ugc_1` | `0x14132d900` | `virtual void`<br>`vfunc_ugc_1(`<br>`void*`<br>`nCharacterId,`<br>`CString strPath)` |

### Vftable `0x142eed528` · subobject +0x0 · 107 slots

COL `0x143292340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141339150` | `UIPCInfoDialog::~UIPCInfoDialog` | yes |
| 1 | `0x14132c030` | `UIPCInfoDialog::GetTypeName` | yes |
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
| 16 | `0x141337380` | `UIPCInfoDialog::vfunc_16` | yes |
| 17 | `0x1413373b0` | `UIPCInfoDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14132dc20` | `UIPCInfoDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x141337040` | `UIPCInfoDialog::vfunc_25` | yes |
| 26 | `0x14132d600` | `UIPCInfoDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14132e890` | `UIPCInfoDialog::vfunc_28` | yes |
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
| 45 | `0x14132e850` | `UIPCInfoDialog::vfunc_45` | yes |
| 46 | `0x14132da70` | `UIPCInfoDialog::vfunc_46` | yes |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141339190` | `UIPCInfoDialog::vfunc_48` | - |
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
| 65 | `0x14132d500` | `UIPCInfoDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x14132d530` | `UIPCInfoDialog::vfunc_67` | yes |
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
| 79 | `0x14132d630` | `UIPCInfoDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x14132fb40` | `UIPCInfoDialog::vfunc_84` | yes |
| 85 | `0x14132fec0` | `UIPCInfoDialog::vfunc_85` | yes |
| 86 | `0x14132ff30` | `UIPCInfoDialog::vfunc_86` | yes |
| 87 | `0x1413322c0` | `UIPCInfoDialog::vfunc_87` | yes |
| 88 | `0x141332e00` | `UIPCInfoDialog::vfunc_88` | yes |
| 89 | `0x141332fc0` | `UIPCInfoDialog::vfunc_89` | yes |
| 90 | `0x141333000` | `UIPCInfoDialog::vfunc_90` | yes |
| 91 | `0x141333060` | `UIPCInfoDialog::vfunc_91` | yes |
| 92 | `0x141333070` | `UIPCInfoDialog::vfunc_92` | yes |
| 93 | `0x141333080` | `UIPCInfoDialog::vfunc_93` | yes |
| 94 | `0x141333180` | `UIPCInfoDialog::vfunc_94` | yes |
| 95 | `0x141333340` | `UIPCInfoDialog::vfunc_95` | yes |
| 96 | `0x141333420` | `UIPCInfoDialog::vfunc_96` | yes |
| 97 | `0x1413338e0` | `UIPCInfoDialog::vfunc_97` | yes |
| 98 | `0x141333980` | `UIPCInfoDialog::vfunc_98` | yes |
| 99 | `0x141333bb0` | `UIPCInfoDialog::vfunc_99` | yes |
| 100 | `0x141333cb0` | `UIPCInfoDialog::vfunc_100` | yes |
| 101 | `0x141333dd0` | `UIPCInfoDialog::vfunc_101` | yes |
| 102 | `0x141334000` | `UIPCInfoDialog::vfunc_102` | yes |
| 103 | `0x141334120` | `UIPCInfoDialog::vfunc_103` | yes |
| 104 | `0x141334320` | `UIPCInfoDialog::vfunc_104` | yes |
| 105 | `0x141334390` | `UIPCInfoDialog::vfunc_105` | yes |
| 106 | `0x141334550` | `UIPCInfoDialog::vfunc_106` | yes |

### Vftable `0x142eed888` · subobject +0x18 · 1 slots

COL `0x1432923f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14132e4d0` | `UIPCInfoDialog::OnMessage` | yes |

### Vftable `0x142eed898` · subobject +0x178 · 8 slots

COL `0x143292418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141339084` | `UIPCInfoDialog::~UIPCInfoDialog` | yes |
| 1 | `0x14132d900` | `UIPCInfoDialog::vfunc_ugc_1` | yes |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

### Vftable `0x142eed8e0` · subobject +0x180 · 4 slots

COL `0x143292440` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb1800` | `IUIAvatarEventListener::vfunc_o178_0` | yes |
| 1 | `0x1413373f0` | `UIPCInfoDialog::vfunc_o178_1` | yes |
| 2 | `0x140cb1810` | `IUIAvatarEventListener::vfunc_o178_2` | yes |
| 3 | `0x140cb1820` | `IUIAvatarEventListener::vfunc_o178_3` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2160`

## UIPerformanceDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142fd2e78` · source `src/ms2/client/ms2/uipartydialog.h:138` · status partial

TD `0x143a9bc08` · 2 RTTI vftables, 85 slots · flags: assumed-names, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `MS2Ptr<ASTextField>` | `m_text` | "m_text" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPerformanceDialog` | `0x141a7c560` | `virtual`<br>`~UIPerformanceDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141a7c5b0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141a7c600` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141a7c6a0` | `virtual void vfunc_26(`<br>`)` |
| 48 | own | `vfunc_48` | `0x141a7cae0` | `virtual int vfunc_48(`<br>`)` |
| 72 | own | `vfunc_72` | `0x141a7c6e0` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142fd2e78` · subobject +0x0 · 84 slots

COL `0x1432c6018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a7caa0` | `UIPerformanceDialog::~UIPerformanceDialog` | yes |
| 1 | `0x141a7c5b0` | `UIPerformanceDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a7c600` | `UIPerformanceDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141a7c6a0` | `UIPerformanceDialog::vfunc_26` | yes |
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
| 48 | `0x141a7cae0` | `UIPerformanceDialog::vfunc_48` | yes |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141a7c6e0` | `UIPerformanceDialog::vfunc_72` | yes |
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

### Vftable `0x142fd3120` · subobject +0x18 · 1 slots

COL `0x1432c60b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2117`

## UIPetExtractionScrollDialog

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142e53da0` · source `src/ms2/client/ms2/uipetextractionscrolldialog.h:21` · status partial

RTTI `UIPetExtractionScrollDialog` · TD `0x143a75790` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uipetextractionscrolldialog.h - UIPetExtractionScrollDialog (RTTI .?AVUIPetExtractionScrollDialog@@, 0x190 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `CString` | `m_strBag` | name of the bag control (the class name) |
| +0x180 | `__int64` | `m_nScrollUid` | uid of the scroll |
| +0x188 | `__int64` | `m_nTargetUid` | uid of the pet |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPetExtractionScrollDialog` | `0x140e72ec0` | `virtual`<br>`~UIPetExtractionScrollDialog(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x140e71240` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e719a0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140e71970` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 67 | own | `vfunc_67` | `0x140e71290` | `virtual void vfunc_67(`<br>`)` |
| 79 | own | `vfunc_79` | `0x140e712e0` | `virtual void vfunc_79(`<br>`void* pPacket)` |

### Vftable `0x142e53da0` · subobject +0x0 · 84 slots

COL `0x143279ca0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e72ff0` | `UIPetExtractionScrollDialog::`<br>`~UIPetExtractionScrollDialog` | yes |
| 1 | `0x140e71240` | `UIPetExtractionScrollDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e719a0` | `UIPetExtractionScrollDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140e71970` | `UIPetExtractionScrollDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e71cd0` | `UIPetExtractionScrollDialog::vfunc_28` | yes |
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
| 48 | `0x140e73050` | `UIPetExtractionScrollDialog::vfunc_48` | - |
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
| 67 | `0x140e71290` | `UIPetExtractionScrollDialog::vfunc_67` | yes |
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
| 79 | `0x140e712e0` | `UIPetExtractionScrollDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e54048` · subobject +0x18 · 1 slots

COL `0x143279d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2266`, `src/ms2/unnamed/unit_140d1ae30_itemfunctiondispatch.cpp:217`

*Nested types:* `Slot`, `SlotBag`

## UIPetSystemDialog

**class** · size 0x1e0 (pin) · bases `UIDialog`, `UIItemEventListener` (source) · vftable `0x142e54470` · source `src/ms2/client/ms2/uipetsystemdialog.h:23` · status partial

RTTI `TabInfo::UIPetSystemDialog` · TD `0x143a6e950` · 3 RTTI vftables, 122 slots · flags: rtti-vftables

> // A tab: its label string id, the swf frame name and the page (RTTI .?AUTabInfo@UIPetSystemDialog@@, 0x38 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIItemEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `int` | `m_180` | the collect group to show<br>(FUN_140e74550) |
| +0x188 | `MS2Ptr<PetSystemTabContents>` | `m_188` | the shown page |
| +0x198 | `ATL::CAtlMap<int, MS2Ptr<`<br>`TabInfo>, ATL::`<br>`CDefaultElementTraits<int>`<br>`>` | `m_198` | tab index -> tab (key by<br>reference) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140e73540` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e73db0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 25 | own | `vfunc_25` | `0x140e74360` | `virtual void`<br>`vfunc_25(void*`<br>`p1, TPtr<`<br>`Unk_UISwfEntity_25>`<br>`p2, void* p3,`<br>`void* p4)` |
| 28 | own | `vfunc_28` | `0x140e74120` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 45 | own | `vfunc_45` | `0x140e74090` | `virtual void`<br>`vfunc_45(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`const CString&`<br>`strMethod,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140e735e0` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140e73c20` | `virtual void`<br>`vfunc_67()` |
| 79 | own | `vfunc_79` | `0x140e74480` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 82 | own | `vfunc_82` | `0x140e74420` | `virtual int`<br>`vfunc_82()` |
| 84 | own | `vfunc_84` | `0x140e74710` | `virtual int`<br>`vfunc_84()` |
| 85 | own | `vfunc_85` | `0x140e74730` | `virtual MS2Ptr<`<br>`CItem> vfunc_85(`<br>`)` |
| 3 | UIItemEventListener | `vfunc_3` | `0x140e744e0` | `virtual void`<br>`vfunc_3(void*`<br>`pItem, bool b)` |

### Vftable `0x142e54470` · subobject +0x0 · 86 slots

COL `0x143279f50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e75470` | `UIPetSystemDialog::~UIPetSystemDialog` | - |
| 1 | `0x140e73540` | `UIPetSystemDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e73db0` | `UIPetSystemDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x140e74360` | `UIPetSystemDialog::vfunc_25` | yes |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e74120` | `UIPetSystemDialog::vfunc_28` | yes |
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
| 45 | `0x140e74090` | `UIPetSystemDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e75800` | `UIPetSystemDialog::vfunc_48` | - |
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
| 65 | `0x140e735e0` | `UIPetSystemDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140e73c20` | `UIPetSystemDialog::vfunc_67` | yes |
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
| 79 | `0x140e74480` | `UIPetSystemDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x140e74420` | `UIPetSystemDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x140e74710` | `UIPetSystemDialog::vfunc_84` | yes |
| 85 | `0x140e74730` | `UIPetSystemDialog::vfunc_85` | yes |

### Vftable `0x142e54728` · subobject +0x18 · 1 slots

COL `0x143279f78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e54738` · subobject +0x178 · 35 slots

COL `0x143279fa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e75420` | `UIPetSystemDialog::~UIPetSystemDialog` | - |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140e744e0` | `UIPetSystemDialog::vfunc_3` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/tabcontentspetremakeoption.cpp:188`, `src/ms2/client/ms2/uiservice.cpp:2252`

*Nested types:* `TabInfo`

## UIPhotoStudioMenuDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e54a90` · source `src/ms2/client/ms2/uiphotostudiomenudialog.h:8` · status partial

TD `0x143a7b3a8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `bool` | `m_bFreeCamera` | (the 7 bytes up to +0x180 are padding) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPhotoStudioMenuDialog` | `0x140e75f40` | `virtual`<br>`~UIPhotoStudioMenuDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e75f80` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e76000` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140e76090` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x140e76330` | `virtual int vfunc_48(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140e75fd0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e54a90` · subobject +0x0 · 84 slots

COL `0x14327a048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e762f0` | `UIPhotoStudioMenuDialog::`<br>`~UIPhotoStudioMenuDialog` | yes |
| 1 | `0x140e75f80` | `UIPhotoStudioMenuDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e76000` | `UIPhotoStudioMenuDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e76090` | `UIPhotoStudioMenuDialog::vfunc_28` | yes |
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
| 48 | `0x140e76330` | `UIPhotoStudioMenuDialog::vfunc_48` | yes |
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
| 67 | `0x140e75fd0` | `UIPhotoStudioMenuDialog::vfunc_67` | yes |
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

### Vftable `0x142e54d38` · subobject +0x18 · 1 slots

COL `0x14327a0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2314`

## UIPlayInstrumentDialog

**class** · size 0x288 (pin) · bases `UIDialog` (source) · vftable `0x142e9cd88` · source `src/ms2/client/ms2/uiplayinstrumentdialog.h:29` · status partial

RTTI `UIPlayInstrumentDialog` · TD `0x143a75638` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiplayinstrumentdialog.h - UIPlayInstrumentDialog (RTTI .?AVUIPlayInstrumentDialog@@, 0x288 bytes: UIDialog + the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nMode` | 1 stop, 2 playing ready,<br>3 playing |
| +0x17c | `int` | `m_nTab` |  |
| +0x180 | `int` | `m_nOctave` |  |
| +0x188 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0x198 | `int` | `m_nInstrument` |  |
| +0x1a0 | `MS2Ptr<CItem>` | `m_spScores[3]` |  |
| +0x1d0 | `int` | `m_nCurrent` |  |
| +0x1d4 | `bool` | `m_bStop` |  |
| +0x1d8 | `int` | `m_nSlotCount` |  |
| +0x1dc | `unsigned` | `m_nIdleTick` |  |
| +0x1e0 | `unsigned` | `m_nStartTick` |  |
| +0x1e4 | `unsigned` | `m_nEndTick` |  |
| +0x1e8 | `int` | `m_nKind` | 0 solo, 1 ensemble |
| +0x1ec | `int` | `m_nAutoPlay` |  |
| +0x1f0 | `MS2Ptr<ASMovieClip>` | `m_spPlayPage` | "m_playDirectPage" |
| +0x200 | `MS2Ptr<ASMovieClip>` | `m_spScorePage` | "m_playScorePage" |
| +0x210 | `MS2Ptr<Unk_140acd6e0>` | `m_spLowerOctave` | "m_lowerOctave" |
| +0x220 | `MS2Ptr<Unk_140acd6e0>` | `m_spUpperOctave` | "m_upperOctave" |
| +0x230 | `MS2Ptr<ASTextField>` | `m_spFold` | "m_foldText" |
| +0x240 | `MS2Ptr<ASButtonBar>` | `m_spTab` | "m_tab" |
| +0x250 | `std::vector<std::`<br>`pair<int, int> >` | `m_octaveKeys` | (key, octave code) |
| +0x268 | `KeyButtonMap` | `m_keyButtons` |  |
| +0x278 | `PressedMap` | `m_pressed` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPlayInstrumentDialog` | `0x14100a280` | `virtual`<br>`~UIPlayInstrumentDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14100a420` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x14100a470` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x14100ac50` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x14100b8d0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 45 | own | `vfunc_45` | `0x14100afc0` | `virtual void`<br>`vfunc_45(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`const CString&`<br>`strMethod,`<br>`ASData* pArgs)` |
| 48 | own | `vfunc_48` | `0x141014b30` | `virtual int`<br>`vfunc_48()` |
| 53 | own | `vfunc_53` | `0x14100af20` | `virtual int`<br>`vfunc_53(void*`<br>`pCfg)` |
| 54 | own | `vfunc_54` | `0x14100aec0` | `virtual int`<br>`vfunc_54(void*`<br>`pCfg)` |
| 67 | own | `vfunc_67` | `0x14100ad90` | `virtual void`<br>`vfunc_67()` |
| 71 | own | `vfunc_71` | `0x14100b0f0` | `virtual int`<br>`vfunc_71()` |
| 72 | own | `vfunc_72` | `0x14100b1e0` | `virtual void`<br>`vfunc_72()` |
| 0 | IMessageListener | `OnMessage` | `0x14100b7c0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e9cd88` · subobject +0x0 · 84 slots

COL `0x1432850d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141014af0` | `UIPlayInstrumentDialog::`<br>`~UIPlayInstrumentDialog` | yes |
| 1 | `0x14100a420` | `UIPlayInstrumentDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14100a470` | `UIPlayInstrumentDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14100ac50` | `UIPlayInstrumentDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14100b8d0` | `UIPlayInstrumentDialog::vfunc_28` | yes |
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
| 45 | `0x14100afc0` | `UIPlayInstrumentDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141014b30` | `UIPlayInstrumentDialog::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x14100af20` | `UIPlayInstrumentDialog::vfunc_53` | yes |
| 54 | `0x14100aec0` | `UIPlayInstrumentDialog::vfunc_54` | yes |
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
| 67 | `0x14100ad90` | `UIPlayInstrumentDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x14100b0f0` | `UIPlayInstrumentDialog::vfunc_71` | yes |
| 72 | `0x14100b1e0` | `UIPlayInstrumentDialog::vfunc_72` | yes |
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

### Vftable `0x142e9d030` · subobject +0x18 · 1 slots

COL `0x143285170` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14100b7c0` | `UIPlayInstrumentDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:3921`, `src/ms2/client/ms2/uiservice.cpp:2191`

## UIPopUpMenu

**class** · size 0x200 (pin) · bases `UIHeadUpDisplay`, `UIEntityEventListener`, `UIUGCEventListener` (source) · vftable `0x142fd46a8` · source `src/ms2/client/ms2/uipartydialog.h:241` · status partial

TD `0x143a71720` · 4 RTTI vftables, 67 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIEntityEventListener` | 112 | -1 | 0 | 0 | 64 | yes |
| 7 | `UIUGCEventListener` | 120 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x80 | `int` | `m_80` | menu kind (1: on a world<br>object, 2/3: at the cursor) |
| - | `int` | `m_84` | AS "type" |
| - | `CString` | `m_88` | request key |
| - | `CStringW` | `m_90` | target name |
| - | `unsigned __int64` | `m_98` | target object id |
| - | `__int64` | `m_a0` | target account id |
| - | `__int64` | `m_a8` | target character id |
| - | `CStringW` | `m_b0` | target name (report) |
| - | `unsigned __int64` | `m_b8` | ugc banner id |
| - | `CString` | `m_c0` | ugc banner text |
| - | `int` | `m_c8` | ugc banner index |
| - | `__int64` | `m_d0` | buddy id |
| - | `__int64` | `m_d8` | home block id |
| +0xe0 | `NiPoint3` | `m_e0` |  |
| - | `MS2Ptr<ASScrollingList>` | `m_f0` | the open menu list |
| - | `int` | `m_100` | closed |
| - | `CStringW` | `m_108` | report text |
| - | `int` | `m_110` | report kind |
| +0x118 | `ATL::CAtlArray<unsigned`<br>`int>` | `m_118` | menu ids of the open menu |
| - | `__int64` | `m_138` | guild id |
| - | `CStringW` | `m_140` | guild name |
| - | `CString` | `m_148` | guild mark |
| - | `void*` | `m_150` |  |
| - | `CString` | `m_158` | profile image |
| +0x1a8 | `Unk_PopupMenuInfo::Unk_PmA` | `m_1a8` |  |
| - | `Unk_PopupMenuInfo::Unk_PmB` | `m_1d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141a7d850` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x141a7d8a0` | `virtual void`<br>`vfunc_2()` |
| 3 | own | `vfunc_3` | `0x141a7d960` | `virtual void`<br>`vfunc_3()` |
| 13 | own | `vfunc_13` | `0x141a7dc90` | `virtual int`<br>`vfunc_13()` |
| 15 | own | `vfunc_15` | `0x141a7daf0` | `virtual void`<br>`vfunc_15()` |
| 28 | own | `vfunc_28` | `0x141a7da20` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 0 | IMessageListener | `OnMessage` | `0x141a7dd30` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |
| 2 | UIEntityEventListener | `vfunc_o70_2` | `0x141a7dc20` | `virtual void`<br>`vfunc_o70_2(const`<br>`void* pId)` |
| 4 | UIEntityEventListener | `vfunc_4` | `0x141a7df60` | `virtual void`<br>`vfunc_4(MS2Ptr<`<br>`CProxyGameObject>`<br>`spProxy)` |
| 1 | UIUGCEventListener | `vfunc_ugc_1` | `0x141a7e1a0` | `virtual void`<br>`vfunc_ugc_1(void*`<br>`pId, CString`<br>`strImage)` |

### Vftable `0x142fd46a8` · subobject +0x0 · 52 slots

COL `0x1432c6130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a888d0` | `UIPopUpMenu::~UIPopUpMenu` | - |
| 1 | `0x141a7d850` | `UIPopUpMenu::GetTypeName` | yes |
| 2 | `0x141a7d8a0` | `UIPopUpMenu::vfunc_2` | yes |
| 3 | `0x141a7d960` | `UIPopUpMenu::vfunc_3` | yes |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141a7dc90` | `UIPopUpMenu::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141a7daf0` | `UIPopUpMenu::vfunc_15` | yes |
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
| 28 | `0x141a7da20` | `UIPopUpMenu::vfunc_28` | yes |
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
| 48 | `0x141a88d40` | `UIPopUpMenu::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fd4850` · subobject +0x18 · 1 slots

COL `0x1432c6208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a7dd30` | `UIPopUpMenu::OnMessage` | yes |

### Vftable `0x142fd4860` · subobject +0x70 · 6 slots

COL `0x1432c6230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a88774` | `UIPopUpMenu::~UIPopUpMenu` | - |
| 1 | `0x141930750` | `UIEntityEventListener::vfunc_1` | yes |
| 2 | `0x141a7dc20` | `UIPopUpMenu::vfunc_o70_2` | yes |
| 3 | `0x141930790` | `UIEntityEventListener::vfunc_3` | yes |
| 4 | `0x141a7df60` | `UIPopUpMenu::vfunc_4` | yes |
| 5 | `0x1419307f0` | `UIEntityEventListener::vfunc_5` | yes |

### Vftable `0x142fd4898` · subobject +0x78 · 8 slots

COL `0x1432c6258` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a88780` | `UIPopUpMenu::~UIPopUpMenu` | - |
| 1 | `0x141a7e1a0` | `UIPopUpMenu::vfunc_ugc_1` | yes |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

*Other unit-local views:* `src/ms2/client/ms2/uibuddyeventlistener.cpp:91`, `src/ms2/client/ms2/uiinvitementoringdialog.cpp:102`, `src/ms2/client/ms2/uiminimapentity.cpp:2580`, `src/ms2/client/ms2/uiservice.cpp:1992`, `src/ms2/placeholder/uipopupmenu.h:44`

## UIPopupNpcTalkDialog

**class** · size 0x1e0 (pin) · bases `UIDialog`, `UIQuestEventListener` (source) · vftable `0x142e55190` · source `src/ms2/client/ms2/uipopupnpctalkdialog.h:20` · status partial

RTTI `UIPopupNpcTalkDialog` · TD `0x143a7b4a0` · 3 RTTI vftables, 98 slots · flags: rtti-vftables

> // uipopupnpctalkdialog.h - UIPopupNpcTalkDialog (RTTI .?AVUIPopupNpcTalkDialog@@, 0x1e0 bytes, UIDialog + UIQuestEventListener

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIQuestEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `int` | `m_180` | current line |
| +0x184 | `int` | `m_184` | quest id |
| +0x188 | `Unk_ScriptPtr<CTalkScript>` | `m_188` | its talk script |
| +0x198 | `ATL::CAtlMap<unsigned, int>` | `m_198` | quests already opened |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPopupNpcTalkDialog` | `0x140e76770` | `virtual`<br>`~UIPopupNpcTalkDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e769d0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x140e76e70` | `virtual int`<br>`vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x140e76ab0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140e76af0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x140e76db0` | `virtual void`<br>`vfunc_43()` |
| 65 | own | `vfunc_65` | `0x140e76a20` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140e76a50` | `virtual void`<br>`vfunc_67()` |
| 1 | UIQuestEventListener | `vfunc_o178_1` | `0x140e76cd0` | `virtual void`<br>`vfunc_o178_1(`<br>`void*)` |
| 3 | UIQuestEventListener | `vfunc_o178_3` | `0x140e76d50` | `virtual void`<br>`vfunc_o178_3(`<br>`void*)` |

### Vftable `0x142e55190` · subobject +0x0 · 84 slots

COL `0x14327a110` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e77fc0` | `UIPopupNpcTalkDialog::~UIPopupNpcTalkDialog` | yes |
| 1 | `0x140e769d0` | `UIPopupNpcTalkDialog::GetTypeName` | yes |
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
| 13 | `0x140e76e70` | `UIPopupNpcTalkDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e76ab0` | `UIPopupNpcTalkDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e76af0` | `UIPopupNpcTalkDialog::vfunc_28` | yes |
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
| 43 | `0x140e76db0` | `UIPopupNpcTalkDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e78010` | `UIPopupNpcTalkDialog::vfunc_48` | - |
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
| 65 | `0x140e76a20` | `UIPopupNpcTalkDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140e76a50` | `UIPopupNpcTalkDialog::vfunc_67` | yes |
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

### Vftable `0x142e55438` · subobject +0x18 · 1 slots

COL `0x14327a1b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e55448` · subobject +0x178 · 13 slots

COL `0x14327a1e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e77f74` | `UIPopupNpcTalkDialog::~UIPopupNpcTalkDialog` | yes |
| 1 | `0x140e76cd0` | `UIPopupNpcTalkDialog::vfunc_o178_1` | yes |
| 2 | `0x140c02f20` | `UIQuestEventListener::vfunc_o178_2` | yes |
| 3 | `0x140e76d50` | `UIPopupNpcTalkDialog::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x140bfc730` | `UIQuestEventListener::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x140bfc740` | `UIQuestEventListener::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/questmanager_2.cpp:281`, `src/ms2/client/ms2/uiservice.cpp:2269`

## UIPopupProfileImage

**class** · size 0xf0 (pin) · bases `UIHudEntity` (source) · vftable `0x142fd5398` · source `src/ms2/client/ms2/uipopupprofileimage.h:8` · status partial

RTTI `UIPopupProfileImage` · TD `0x143a9be08` · 2 RTTI vftables, 53 slots · flags: no-fields, rtti-vftables

> // uipopupprofileimage.h - UIPopupProfileImage (RTTI .?AVUIPopupProfileImage@@, 0xf0 bytes like UIHudEntity: no fields of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHudEntity` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPopupProfileImage` | `0x141a8fa90` | `virtual`<br>`~UIPopupProfileImage(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141a8fad0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141a8fb20` | `virtual void`<br>`OnLoadComplete()` |

### Vftable `0x142fd5398` · subobject +0x0 · 52 slots

COL `0x1432c6478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a90360` | `UIPopupProfileImage::~UIPopupProfileImage` | yes |
| 1 | `0x141a8fad0` | `UIPopupProfileImage::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x140f49930` | `UIHudEntity::vfunc_10` | yes |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x140f49950` | `UIHudEntity::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a8fb20` | `UIPopupProfileImage::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140f49900` | `UIHudEntity::vfunc_26` | yes |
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
| 41 | `0x140f49de0` | `UIHudEntity::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141a903a0` | `UIPopupProfileImage::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fd5540` · subobject +0x18 · 1 slots

COL `0x1432c6518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2006`

*Nested types:* `Entity`

## UIPortalEmoticon

**class** · size 0x88 (pin) · bases `UIObject` (source) · vftable `0x142e89a40` · source `src/ms2/client/ms2/uiportalemoticon.h:15` · status partial

RTTI `UIPortalEmoticon` · TD `0x143a7f928` · 2 RTTI vftables, 54 slots · flags: offsets-incomplete, rtti-vftables

> // UIPortalEmoticon ("PortalEmoticon", UI type 0x4f0d, RTTI .?AVUIPortalEmoticon@@, 0x88 bytes): the emoticon bubble floating

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `Vector3` | `m_ptWorld` | the world point above the portal |
| +0x74 | `int` | `m_bShown` | the emoticon is wanted |
| +0x78 | `int` | `m_bPending` | open the movie once it is loaded (vfunc_52) |
| - | `int` | `m_pad_7c` |  |
| +0x80 | `CStringW` | `m_strName` | the emoticon name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPortalEmoticon` | `0x140f9baa0` | `virtual`<br>`~UIPortalEmoticon()` |
| 1 | own | `GetTypeName` | `0x140f9bb00` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x140f9bce0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140f9bd30` | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | `0x140f9bee0` | `virtual void vfunc_15()` |
| 41 | own | `vfunc_41` | `0x140f9c090` | `virtual void vfunc_41(`<br>`const Scaleform::GFx::`<br>`Value& root)` |
| 52 | own | `vfunc_52` | `0x140f9bd70` | `virtual void vfunc_52()` |

### Vftable `0x142e89a40` · subobject +0x0 · 53 slots

COL `0x1432824c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f9c130` | `UIPortalEmoticon::~UIPortalEmoticon` | yes |
| 1 | `0x140f9bb00` | `UIPortalEmoticon::GetTypeName` | yes |
| 2 | `0x140f9bce0` | `UIPortalEmoticon::vfunc_2` | yes |
| 3 | `0x140f9bd30` | `UIPortalEmoticon::vfunc_3` | yes |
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
| 15 | `0x140f9bee0` | `UIPortalEmoticon::vfunc_15` | yes |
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
| 41 | `0x140f9c090` | `UIPortalEmoticon::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140f9c170` | `UIPortalEmoticon::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x140f9bd70` | `UIPortalEmoticon::vfunc_52` | yes |

### Vftable `0x142e89bf0` · subobject +0x18 · 1 slots

COL `0x143282560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UIPortrait

**class** · size 0x60 (pin) · bases `UIRenderView` (source) · vftable `0x142fd56b0` · source `src/ms2/client/ms2/uiportrait.h:9` · status partial

RTTI `UIPortrait` · TD `0x143a9be70` · 2 RTTI vftables, 27 slots · flags: no-fields, rtti-vftables

> // uiportrait.h - UIPortrait (RTTI .?AVUIPortrait@@, 0x60 bytes): the UIRenderView that draws the local player's head

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIRenderView` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `ecr::`<br>`IRenderServiceDelegate` | 16 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPortrait` | `0x141a90500` | `virtual ~UIPortrait()` |
| 2 | own | `vfunc_2` | `0x141a905f0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x141a907e0` | `virtual void vfunc_3()` |
| 11 | own | `vfunc_11` | `0x141a90800` | `virtual void vfunc_11(ATL::`<br>`CAtlArray<efd::SmartPointer<`<br>`NiActorManager> >& arrActors)` |
| 14 | own | `vfunc_14` | `0x141a90bd0` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x141a90ed0` | `virtual int vfunc_15()` |

### Vftable `0x142fd56b0` · subobject +0x0 · 17 slots

COL `0x1432c65d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a91150` | `UIPortrait::~UIPortrait` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141a905f0` | `UIPortrait::vfunc_2` | yes |
| 3 | `0x141a907e0` | `UIPortrait::vfunc_3` | yes |
| 4 | `0x141ab74c0` | `UIRenderView::vfunc_4` | yes |
| 5 | `0x141ab7510` | `UIRenderView::vfunc_5` | yes |
| 6 | `0x141ab7530` | `UIRenderView::vfunc_6` | yes |
| 7 | `0x141ab7550` | `UIRenderView::vfunc_7` | yes |
| 8 | `0x141ab7570` | `UIRenderView::vfunc_8` | yes |
| 9 | `0x141ab7590` | `UIRenderView::vfunc_9` | yes |
| 10 | `0x141ab75b0` | `UIRenderView::vfunc_10` | yes |
| 11 | `0x141a90800` | `UIPortrait::vfunc_11` | yes |
| 12 | `0x141ab75f0` | `UIRenderView::vfunc_12` | yes |
| 13 | `0x141ab7640` | `UIRenderView::vfunc_13` | yes |
| 14 | `0x141a90bd0` | `UIPortrait::vfunc_14` | yes |
| 15 | `0x141a90ed0` | `UIPortrait::vfunc_15` | yes |
| 16 | `0x141ab7bd0` | `UIRenderView::vfunc_16` | yes |

### Vftable `0x142fd5740` · subobject +0x10 · 10 slots

COL `0x1432c6668` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a9113c` | `UIPortrait::~UIPortrait` | yes |
| 1 | `0x14200e3b0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceAdded` | - |
| 2 | `0x14200e3e0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRecreated` | - |
| 3 | `0x14200e3f0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRemoved` | - |
| 4 | `0x141ab7fd0` | `UIRenderView::OnSurfacePreDraw` | yes |
| 5 | `0x141ab8040` | `UIRenderView::OnSurfacePostDraw` | yes |
| 6 | `0x14200e3a0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceActiveChanged` | - |
| 7 | `0x14200e370` | `ecr::IRenderServiceDelegate::`<br>`OnRenderServiceShutdown` | - |
| 8 | `0x14200e380` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityAdded` | - |
| 9 | `0x14200e390` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityRemoved` | - |

## UIPrizeMoneyDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142e55580` · source `src/ms2/client/ms2/uiprizemoneydialog.h:15` · status partial

RTTI `UIPrizeMoneyDialog` · TD `0x143a78e30` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // text through "setPrizeMoney". RTTI .?AVUIPrizeMoneyDialog@@, 0x188 bytes (UIDialog 0x178 + two 64-bit amounts),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `__int64` | `m_nPrize1` | second argument of "setPrizeMoney" |
| +0x180 | `__int64` | `m_nPrize2` | first argument of "setPrizeMoney" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPrizeMoneyDialog` | `0x140e781e0` | `virtual`<br>`~UIPrizeMoneyDialog()` |
| 1 | own | `GetTypeName` | `0x140e78220` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e78270` | `virtual void`<br>`OnLoadComplete()` |
| 43 | own | `vfunc_43` | `0x140e782a0` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x140e785b0` | `virtual int vfunc_48(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140e78320` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e55580` · subobject +0x0 · 84 slots

COL `0x14327a288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e78570` | `UIPrizeMoneyDialog::~UIPrizeMoneyDialog` | yes |
| 1 | `0x140e78220` | `UIPrizeMoneyDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e78270` | `UIPrizeMoneyDialog::OnLoadComplete` | yes |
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
| 43 | `0x140e782a0` | `UIPrizeMoneyDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e785b0` | `UIPrizeMoneyDialog::vfunc_48` | yes |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140e78320` | `UIPrizeMoneyDialog::vfunc_72` | yes |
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

### Vftable `0x142e55828` · subobject +0x18 · 1 slots

COL `0x14327a328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2262`

## UIPvPGuildTeamDialog

**class** · size 0x288 (pin) · bases `UIDialog` (source) · vftable `0x142eee258` · source `src/ms2/client/ms2/uipvpguildteamdialog.h:80` · status partial

RTTI `UIPvPGuildTeamDialog` · TD `0x143a87c80` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // RTTI .?AVUIPvPGuildTeamDialog@@, 0x288 bytes, vftables at +0 and +0x18 (IMessageListener).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `Unk_PvPGuildTeamInfo` | `m_info` |  |
| +0x1a8 | `Unk_PvPGuildRoundInfo` | `m_round` | the round received<br>before the movie<br>loaded |
| +0x1f0 | `__int64` | `m_1f0` |  |
| +0x1f8 | `unsigned` | `m_nEndTime` | the round's end tick |
| +0x200 | `CStringW` | `m_strObserved` | the observed player's<br>name |
| +0x208 | `MS2Ptr<`<br>`ASUIComponent>` | `m_spComponent` | "m_pvpGuildTeamComponent" |
| +0x218 | `MS2Ptr<`<br>`ASUIComponent>` | `m_spLeftPlayers[3]` | own guild |
| +0x248 | `MS2Ptr<`<br>`ASUIComponent>` | `m_spRightPlayers[3]` |  |
| +0x278 | `std::map<unsigned`<br>`__int64, MS2Ptr<`<br>`ASUIComponent> >` | `m_slots` | the slot of each shown<br>character (unsigned<br>key: less<unsigned<br>__int64> 0x14044a540) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPvPGuildTeamDialog` | `0x141339780` | `virtual`<br>`~UIPvPGuildTeamDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141339880` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x1413399a0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141339c50` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x14133b780` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x1413398d0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141339900` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x141339950` | `virtual void vfunc_72(`<br>`)` |
| 79 | own | `vfunc_79` | `0x141339d00` | `virtual void vfunc_79(`<br>`void* pData)` |

### Vftable `0x142eee258` · subobject +0x0 · 84 slots

COL `0x1432925e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14133f0c0` | `UIPvPGuildTeamDialog::~UIPvPGuildTeamDialog` | yes |
| 1 | `0x141339880` | `UIPvPGuildTeamDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1413399a0` | `UIPvPGuildTeamDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141339c50` | `UIPvPGuildTeamDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14133b3f0` | `UIPvPGuildTeamDialog::vfunc_28` | yes |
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
| 43 | `0x14133b780` | `UIPvPGuildTeamDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14133f180` | `UIPvPGuildTeamDialog::vfunc_48` | - |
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
| 65 | `0x1413398d0` | `UIPvPGuildTeamDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141339900` | `UIPvPGuildTeamDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141339950` | `UIPvPGuildTeamDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x141339d00` | `UIPvPGuildTeamDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142eee500` · subobject +0x18 · 1 slots

COL `0x143292688` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:832`, `src/ms2/client/ms2/scenestategame.cpp:4983`, `src/ms2/client/ms2/uiservice.cpp:2154`

## UIPvPGuildTeamResultDialog

**class** · size 0x210 (pin) · bases `UIDialog` (source) · vftable `0x142eeea90` · source `src/ms2/client/ms2/uipvpguildteamresultdialog.h:32` · status partial

RTTI `UIPvPGuildTeamResultDialog` · TD `0x143a87cb0` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

> // uipvpguildteamresultdialog.h - UIPvPGuildTeamResultDialog (RTTI .?AVUIPvPGuildTeamResultDialog@@, 0x210 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nMode` | 0 = guild battle, 1 = vs-game |
| - | `int` | `m_pad_17c` |  |
| +0x180 | `Unk_PgtrGuild` | `m_guildA` |  |
| +0x1b8 | `Unk_PgtrGuild` | `m_guildB` |  |
| +0x1f0 | `bool` | `m_bOwnA` | the own guild is guild A |
| +0x1f1 | `bool` | `m_bSound` | play the result sounds |
| +0x1f2 | `bool` | `m_bSwap` | guild A is shown on the left |
| +0x1f8 | `CStringW` | `m_strTitle` |  |
| +0x200 | `CStringW` | `m_strReward` |  |
| +0x208 | `int` | `m_nRewardItem` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPvPGuildTeamResultDialog` | `0x141340aa0` | `virtual`<br>`~UIPvPGuildTeamResultDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141340b30` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141340b80` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141340bb0` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141340c20` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x141340cc0` | `virtual void vfunc_43(`<br>`)` |

### Vftable `0x142eeea90` · subobject +0x0 · 84 slots

COL `0x1432926b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141342520` | `UIPvPGuildTeamResultDialog::`<br>`~UIPvPGuildTeamResultDialog` | yes |
| 1 | `0x141340b30` | `UIPvPGuildTeamResultDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141340b80` | `UIPvPGuildTeamResultDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141340bb0` | `UIPvPGuildTeamResultDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141340c20` | `UIPvPGuildTeamResultDialog::vfunc_28` | yes |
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
| 43 | `0x141340cc0` | `UIPvPGuildTeamResultDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141342560` | `UIPvPGuildTeamResultDialog::vfunc_48` | - |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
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

### Vftable `0x142eeed38` · subobject +0x18 · 1 slots

COL `0x143292750` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/guildmanager.cpp:144`, `src/ms2/client/ms2/scenestategame.cpp:4984`, `src/ms2/client/ms2/uiservice.cpp:2155`

## UIPvPKillLogDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142eeeee0` · source `src/ms2/client/ms2/uipvpkilllogdialog.h:12` · status partial

RTTI `UIPvPKillLogDialog` · TD `0x143a87ce8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uipvpkilllogdialog.h - UIPvPKillLogDialog (RTTI .?AVUIPvPKillLogDialog@@, 0x188 bytes, UIDialog, UI id 0x4ea0, swf

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `CStringW` | `m_strAttacker` | kept until the movie is loaded |
| +0x180 | `CStringW` | `m_strTarget` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPvPKillLogDialog` | `0x141342600` | `virtual`<br>`~UIPvPKillLogDialog()` |
| 1 | own | `GetTypeName` | `0x141342670` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141342710` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x141342e10` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x1413426c0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x1413426f0` | `virtual void vfunc_67(`<br>`)` |
| 79 | own | `vfunc_79` | `0x141342820` | `virtual void vfunc_79(`<br>`void* p)` |

### Vftable `0x142eeeee0` · subobject +0x0 · 84 slots

COL `0x143292778` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141342ec0` | `UIPvPKillLogDialog::~UIPvPKillLogDialog` | yes |
| 1 | `0x141342670` | `UIPvPKillLogDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141342710` | `UIPvPKillLogDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141342dc0` | `UIPvPKillLogDialog::vfunc_28` | yes |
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
| 43 | `0x141342e10` | `UIPvPKillLogDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141342f00` | `UIPvPKillLogDialog::vfunc_48` | - |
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
| 65 | `0x1413426c0` | `UIPvPKillLogDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1413426f0` | `UIPvPKillLogDialog::vfunc_67` | yes |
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
| 79 | `0x141342820` | `UIPvPKillLogDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142eef188` · subobject +0x18 · 1 slots

COL `0x143292818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:820`, `src/ms2/client/ms2/uiservice.cpp:2146`

## UIPvPObserverDialog

**class** · size 0x1d8 (pin) · bases `UIDialog` (source) · vftable `0x142fd5a80` · source `src/ms2/client/ms2/uipvpobserverdialog.h:61` · status partial

RTTI `UIPvPObserverDialog` · TD `0x143a8d9e0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // match (rating instead of wins, a center camera). RTTI .?AVUIPvPObserverDialog@@, 0x1d8 bytes, vftables at +0 and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `Unk_PvPObsSide` | `m_178` | left fighter |
| +0x1a0 | `Unk_PvPObsSide` | `m_1a0` | right fighter |
| +0x1c8 | `int` | `m_1c8` | center camera team (0 = none) |
| +0x1cc | `int` | `m_1cc` | the countdown effect was started |
| +0x1d0 | `unsigned` | `m_1d0` | countdown effect id |
| +0x1d4 | `bool` | `m_1d4` | duel match |
| +0x1d5 | `bool` | `m_1d5` | spectating (not one of the fighters) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPvPObserverDialog` | `0x141a91260` | `virtual`<br>`~UIPvPObserverDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141a912a0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141a91640` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x141a91860` | `virtual void`<br>`vfunc_43()` |
| 65 | own | `vfunc_65` | `0x141a912f0` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141a91330` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x141a91400` | `virtual void`<br>`vfunc_72()` |
| 79 | own | `vfunc_79` | `0x141a91670` | `virtual void`<br>`vfunc_79(void*`<br>`pData)` |
| 0 | IMessageListener | `OnMessage` | `0x141a91880` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fd5a80` · subobject +0x0 · 84 slots

COL `0x1432c6690` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a92d60` | `UIPvPObserverDialog::~UIPvPObserverDialog` | yes |
| 1 | `0x141a912a0` | `UIPvPObserverDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a91640` | `UIPvPObserverDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a916d0` | `UIPvPObserverDialog::vfunc_28` | yes |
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
| 43 | `0x141a91860` | `UIPvPObserverDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141a92da0` | `UIPvPObserverDialog::vfunc_48` | - |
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
| 65 | `0x141a912f0` | `UIPvPObserverDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141a91330` | `UIPvPObserverDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141a91400` | `UIPvPObserverDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x141a91670` | `UIPvPObserverDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fd5d28` · subobject +0x18 · 1 slots

COL `0x1432c6730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a91880` | `UIPvPObserverDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:831`, `src/ms2/client/ms2/uiservice.cpp:2136`

## UIPvPRankDuelResultDialog

**class** · size 0x1c0 (pin) · bases `UIDialog` (source) · vftable `0x142e88140` · source `src/ms2/client/ms2/uipvprankduelresultdialog.h:34` · status partial

RTTI `UIPvPRankDuelResultDialog` · TD `0x143a77d70` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uipvprankduelresultdialog.h - UIPvPRankDuelResultDialog (RTTI .?AVUIPvPRankDuelResultDialog@@, 0x1c0 bytes, UIDialog,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `Unk_PrdResult` | `m_result` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPvPRankDuelResultDialog` | `0x140f90820` | `virtual`<br>`~UIPvPRankDuelResultDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f90870` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f90950` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140f909a0` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140f909c0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140f90a60` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x140f908c0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140f908f0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e88140` · subobject +0x0 · 84 slots

COL `0x143282170` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f91c20` | `UIPvPRankDuelResultDialog::`<br>`~UIPvPRankDuelResultDialog` | yes |
| 1 | `0x140f90870` | `UIPvPRankDuelResultDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140f90950` | `UIPvPRankDuelResultDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140f909a0` | `UIPvPRankDuelResultDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f909c0` | `UIPvPRankDuelResultDialog::vfunc_28` | yes |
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
| 43 | `0x140f90a60` | `UIPvPRankDuelResultDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140f91c60` | `UIPvPRankDuelResultDialog::vfunc_48` | - |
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
| 65 | `0x140f908c0` | `UIPvPRankDuelResultDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140f908f0` | `UIPvPRankDuelResultDialog::vfunc_67` | yes |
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

### Vftable `0x142e883e8` · subobject +0x18 · 1 slots

COL `0x143282210` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2207`

## UIPvPRankingDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142eef360` · source `src/ms2/client/ms2/uipvprankingdialog.h:19` · status partial

RTTI `UIPvPRankingDialog` · TD `0x143a80f98` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // charName, score, job). RTTI .?AVUIPvPRankingDialog@@, 0x178 bytes (no members of its own), vftables at +0 and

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
| 0 | own | `~UIPvPRankingDialog` | `0x141342f80` | `virtual`<br>`~UIPvPRankingDialog()` |
| 1 | own | `GetTypeName` | `0x141342fc0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141343060` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x141343620` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x141343840` | `virtual int vfunc_48(`<br>`)` |
| 52 | own | `vfunc_52` | `0x141343850` | `virtual int vfunc_52(`<br>`)` |
| 65 | own | `vfunc_65` | `0x141343010` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141343040` | `virtual void vfunc_67(`<br>`)` |
| 79 | own | `vfunc_79` | `0x141343090` | `virtual void vfunc_79(`<br>`void* pData)` |
| 0 | o18 | `OnMessage` | `0x1413436e0` | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |

### Vftable `0x142eef360` · subobject +0x0 · 84 slots

COL `0x143292840` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413437a0` | `UIPvPRankingDialog::~UIPvPRankingDialog` | yes |
| 1 | `0x141342fc0` | `UIPvPRankingDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141343060` | `UIPvPRankingDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141343530` | `UIPvPRankingDialog::vfunc_28` | yes |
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
| 43 | `0x141343620` | `UIPvPRankingDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141343840` | `UIPvPRankingDialog::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141343850` | `UIPvPRankingDialog::vfunc_52` | yes |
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
| 65 | `0x141343010` | `UIPvPRankingDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141343040` | `UIPvPRankingDialog::vfunc_67` | yes |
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
| 79 | `0x141343090` | `UIPvPRankingDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142eef608` · subobject +0x18 · 1 slots

COL `0x1432928e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413436e0` | `UIPvPRankingDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2140`

## UIPvPResultDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142eef8e8` · source `src/ms2/client/ms2/uipvpresultdialog.h:13` · status partial

RTTI `UIPvPResultDialog` · TD `0x143a80fc8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uipvpresultdialog.h - UIPvPResultDialog (RTTI .?AVUIPvPResultDialog@@, 0x188 bytes, UIDialog, UI id 0x4e9b, swf

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_178` | mode (2 = free-for-all, 5 = one punch) |
| +0x17c | `int` | `m_17c` | reward item id |
| +0x180 | `int` | `m_180` | own rank (-1 = none) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPvPResultDialog` | `0x141343a30` | `virtual`<br>`~UIPvPResultDialog()` |
| 1 | own | `GetTypeName` | `0x141343a70` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141343b70` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x1413448f0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x141344990` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x141343ac0` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141343af0` | `virtual void vfunc_67(`<br>`)` |
| 79 | own | `vfunc_79` | `0x141343bb0` | `virtual void vfunc_79(`<br>`void* pData)` |

### Vftable `0x142eef8e8` · subobject +0x0 · 84 slots

COL `0x143292908` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141344a40` | `UIPvPResultDialog::~UIPvPResultDialog` | yes |
| 1 | `0x141343a70` | `UIPvPResultDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141343b70` | `UIPvPResultDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1413448f0` | `UIPvPResultDialog::vfunc_28` | yes |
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
| 43 | `0x141344990` | `UIPvPResultDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141344aa0` | `UIPvPResultDialog::vfunc_48` | - |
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
| 65 | `0x141343ac0` | `UIPvPResultDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141343af0` | `UIPvPResultDialog::vfunc_67` | yes |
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
| 79 | `0x141343bb0` | `UIPvPResultDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142eefb90` · subobject +0x18 · 1 slots

COL `0x1432929a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2141`

## UIPvPTeamFlagGagueDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142eefc30` · source `src/ms2/client/ms2/uipvpteamflaggaguedialog.h:12` · status partial

TD `0x143a81050` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nPercent` | the gauge value to show (1..101) |
| +0x17c | `int` | `m_nLastPercent` | the value last sent (-1: none) |
| +0x180 | `unsigned` | `m_nShownTick` | clock of the last change |
| +0x184 | `bool` | `m_bShown` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPvPTeamFlagGagueDialog` | `0x141344b50` | `virtual`<br>`~UIPvPTeamFlagGagueDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141344b90` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141344be0` | `virtual void`<br>`OnLoadComplete()` |
| 43 | own | `vfunc_43` | `0x141344c30` | `virtual void vfunc_43(`<br>`)` |
| 72 | own | `vfunc_72` | `0x141344ce0` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142eefc30` · subobject +0x0 · 84 slots

COL `0x1432929d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141344f60` | `UIPvPTeamFlagGagueDialog::`<br>`~UIPvPTeamFlagGagueDialog` | yes |
| 1 | `0x141344b90` | `UIPvPTeamFlagGagueDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141344be0` | `UIPvPTeamFlagGagueDialog::OnLoadComplete` | yes |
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
| 43 | `0x141344c30` | `UIPvPTeamFlagGagueDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141344fa0` | `UIPvPTeamFlagGagueDialog::vfunc_48` | - |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141344ce0` | `UIPvPTeamFlagGagueDialog::vfunc_72` | yes |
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

### Vftable `0x142eefed8` · subobject +0x18 · 1 slots

COL `0x143292a70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2142`

## UIPvPTeamResultDialog

**class** · size 0x198 (pin) · bases `UIDialog` (source) · vftable `0x142ef0260` · source `src/ms2/client/ms2/uipvpteamresultdialog.h:15` · status partial

RTTI `UIPvPTeamResultDialog` · TD `0x143a80ff0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uipvpteamresultdialog.h - UIPvPTeamResultDialog (RTTI .?AVUIPvPTeamResultDialog@@, 0x198 bytes, UIDialog, UI id 0x4ed2,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nCount` | reward amount, -1 = no result<br>yet |
| +0x17c | `int` | `m_nUnk17c` |  |
| +0x180 | `int` | `m_nWinTeam` | 1 = team 0xc9, 2 = team 0xca, 0<br>= none |
| +0x184 | `int` | `m_nMyTeam` | the same codes for the own team |
| +0x188 | `std::set<CString>` | `m_slots` | names of the bound reward slots |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIPvPTeamResultDialog` | `0x141345160` | `virtual`<br>`~UIPvPTeamResultDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1413451b0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141345290` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x1413461d0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x141346270` | `virtual void vfunc_43(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141345200` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142ef0260` · subobject +0x0 · 84 slots

COL `0x143292a98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141346590` | `UIPvPTeamResultDialog::`<br>`~UIPvPTeamResultDialog` | yes |
| 1 | `0x1413451b0` | `UIPvPTeamResultDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141345290` | `UIPvPTeamResultDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1413461d0` | `UIPvPTeamResultDialog::vfunc_28` | yes |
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
| 43 | `0x141346270` | `UIPvPTeamResultDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141346640` | `UIPvPTeamResultDialog::vfunc_48` | - |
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
| 67 | `0x141345200` | `UIPvPTeamResultDialog::vfunc_67` | yes |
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

### Vftable `0x142ef0508` · subobject +0x18 · 1 slots

COL `0x143292b38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2168`

## UIPvPTeamScoreDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142ef05a8` · source `src/ms2/client/ms2/uipvpteamscoredialog.h:17` · status partial

RTTI `UIPvPTeamScoreDialog` · TD `0x143a81020` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // this one. RTTI .?AVUIPvPTeamScoreDialog@@, 0x178 bytes (no members of its own, as UIPvPTeamResultDialog), vftables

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
| 0 | own | `~UIPvPTeamScoreDialog` | `0x141346720` | `virtual`<br>`~UIPvPTeamScoreDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141346760` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x1413467b0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x1413468b0` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x141346a30` | `virtual int vfunc_48(`<br>`)` |

### Vftable `0x142ef05a8` · subobject +0x0 · 84 slots

COL `0x143292b60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413469f0` | `UIPvPTeamScoreDialog::~UIPvPTeamScoreDialog` | yes |
| 1 | `0x141346760` | `UIPvPTeamScoreDialog::GetTypeName` | yes |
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
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1413467b0` | `UIPvPTeamScoreDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1413467e0` | `UIPvPTeamScoreDialog::vfunc_28` | yes |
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
| 43 | `0x1413468b0` | `UIPvPTeamScoreDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141346a30` | `UIPvPTeamScoreDialog::vfunc_48` | yes |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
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

### Vftable `0x142ef0850` · subobject +0x18 · 1 slots

COL `0x143292c00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2169`

## UIQuestDebugDialog

**class** · size 0x1b8 (pin) · bases `UIDialog`, `UIQuestEventListener` (source) · vftable `0x142fd6830` · source `src/ms2/client/ms2/uiquestdebugdialog.h:8` · status partial

TD `0x143a9be98` · 3 RTTI vftables, 98 slots · flags: assumed-names, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIQuestEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `int` | `m_chapter` |  |
| +0x184 | `int` | `m_refresh` |  |
| +0x188 | `ATL::CAtlArray<unsigned int>` | `m_ids` |  |
| +0x1a8 | `MS2Ptr<ASScrollingList>` | `m_quests` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuestDebugDialog` | - | `virtual ~UIQuestDebugDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName(`<br>`)` |
| 2 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete(`<br>`)` |
| 3 | own | `vfunc_o178_1` | - | `virtual void vfunc_o178_1(`<br>`void*)` |
| 4 | own | `vfunc_o178_2` | - | `virtual void vfunc_o178_2(`<br>`void*)` |
| 5 | own | `vfunc_o178_3` | - | `virtual void vfunc_o178_3(`<br>`void*)` |
| 6 | own | `vfunc_o178_7` | - | `virtual void vfunc_o178_7(`<br>`int, int)` |
| 7 | own | `vfunc_o178_8` | - | `virtual void vfunc_o178_8(`<br>`void*)` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char*, const Scaleform::`<br>`GFx::Value*, unsigned int)` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*,`<br>`const CString&, ASData*)` |

### Vftable `0x142fd6830` · subobject +0x0 · 84 slots

COL `0x1432c6758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a99200` | `UIQuestDebugDialog::~UIQuestDebugDialog` | yes |
| 1 | `0x141a930a0` | `UIQuestDebugDialog::GetTypeName` | yes |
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
| 13 | `0x141a94a90` | `UIQuestDebugDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141a94f10` | `UIQuestDebugDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a930f0` | `UIQuestDebugDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141a93300` | `UIQuestDebugDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a93340` | `UIQuestDebugDialog::vfunc_28` | yes |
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
| 45 | `0x141a94b30` | `UIQuestDebugDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141a99240` | `UIQuestDebugDialog::vfunc_48` | - |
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
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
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

### Vftable `0x142fd6ad8` · subobject +0x18 · 1 slots

COL `0x1432c6800` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fd6ae8` · subobject +0x178 · 13 slots

COL `0x1432c6828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a991f4` | `UIQuestDebugDialog::~UIQuestDebugDialog` | yes |
| 1 | `0x141a94f60` | `UIQuestDebugDialog::vfunc_o178_1` | yes |
| 2 | `0x141a94f80` | `UIQuestDebugDialog::vfunc_o178_2` | yes |
| 3 | `0x141a94fa0` | `UIQuestDebugDialog::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x140bfc730` | `UIQuestEventListener::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x141a94fc0` | `UIQuestDebugDialog::vfunc_o178_7` | yes |
| 8 | `0x141a94ff0` | `UIQuestDebugDialog::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2048`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

