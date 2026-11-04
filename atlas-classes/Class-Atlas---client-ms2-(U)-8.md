# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 46 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## UIQuestDialog

**class** · size 0x310 (pin) · bases `UIDialog`, `UIQuestEventListener` (source) · vftable `0x142fd82d0` · source `src/ms2/client/ms2/uiquestdialog.h:29` · status partial

RTTI `UIQuestDialog` · TD `0x143a87638` · 3 RTTI vftables, 98 slots · flags: rtti-vftables

> // uiquestdialog.h - UIQuestDialog (RTTI .?AVUIQuestDialog@@, 0x310 bytes, UIDialog + UIQuestEventListener at +0x178,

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
| +0x180 | `int` | `m_180` | the tab to restore<br>(vfunc_67) |
| +0x184 | `int` | `m_184` | the sub tab to restore |
| +0x188 | `int` | `m_188` | the quest to focus once<br>the movie is loaded |
| +0x190 | `ATL::CAtlArray<`<br>`CString>` | `m_opened` | the quest movie names<br>opened in the info panel |
| +0x1b0 | `ATL::CAtlArray<int>` | `m_pinned` | quests accepted while the<br>dialog was open |
| +0x1d0 | `ATL::CAtlMap<int, int>` | `m_1d0` | (only the ctor / dtor<br>touch it) |
| +0x218 | `int` | `m_filterA[4]` | "properLevel" check per<br>tab |
| +0x228 | `int` | `m_filterB[4]` | "progressOnly" check per<br>tab |
| +0x238 | `FlagsByChar` | `m_flags[3]` | chapter open flags per sub<br>tab |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuestDialog` | `0x141a99600` | `virtual`<br>`~UIQuestDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141a997b0` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x141a99800` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141a99a40` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141a99aa0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 45 | own | `vfunc_45` | `0x141a9a790` | `virtual void`<br>`vfunc_45(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`const CString&`<br>`strMethod,`<br>`ASData* pArgs)` |
| 53 | own | `vfunc_53` | `0x141a9a7d0` | `virtual int`<br>`vfunc_53(void*`<br>`pCfg)` |
| 54 | own | `vfunc_54` | `0x141a9a930` | `virtual int`<br>`vfunc_54(void*`<br>`pCfg)` |
| 65 | own | `vfunc_65` | `0x141a9a700` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141a9a730` | `virtual void`<br>`vfunc_67()` |
| 1 | UIQuestEventListener | `vfunc_o178_1` | `0x141a9aa90` | `virtual void`<br>`vfunc_o178_1(`<br>`void* pQuest)` |
| 2 | UIQuestEventListener | `vfunc_o178_2` | `0x141a9ab10` | `virtual void`<br>`vfunc_o178_2(`<br>`void* pQuest)` |
| 3 | UIQuestEventListener | `vfunc_o178_3` | `0x141a9aca0` | `virtual void`<br>`vfunc_o178_3(`<br>`void* pQuest)` |
| 5 | UIQuestEventListener | `vfunc_o178_5` | `0x141a9acc0` | `virtual void`<br>`vfunc_o178_5(`<br>`void* pQuest)` |
| 6 | UIQuestEventListener | `vfunc_o178_6` | `0x141a9ada0` | `virtual void`<br>`vfunc_o178_6(`<br>`void* pQuest)` |

### Vftable `0x142fd82d0` · subobject +0x0 · 84 slots

COL `0x1432c6850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aa3fe0` | `UIQuestDialog::~UIQuestDialog` | yes |
| 1 | `0x141a997b0` | `UIQuestDialog::GetTypeName` | yes |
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
| 20 | `0x141a99800` | `UIQuestDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a99a40` | `UIQuestDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a99aa0` | `UIQuestDialog::vfunc_28` | yes |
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
| 45 | `0x141a9a790` | `UIQuestDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141aa4f60` | `UIQuestDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141a9a7d0` | `UIQuestDialog::vfunc_53` | yes |
| 54 | `0x141a9a930` | `UIQuestDialog::vfunc_54` | yes |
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
| 65 | `0x141a9a700` | `UIQuestDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141a9a730` | `UIQuestDialog::vfunc_67` | yes |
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

### Vftable `0x142fd8578` · subobject +0x18 · 1 slots

COL `0x1432c68f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fd8588` · subobject +0x178 · 13 slots

COL `0x1432c6920` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aa3d80` | `UIQuestDialog::~UIQuestDialog` | yes |
| 1 | `0x141a9aa90` | `UIQuestDialog::vfunc_o178_1` | yes |
| 2 | `0x141a9ab10` | `UIQuestDialog::vfunc_o178_2` | yes |
| 3 | `0x141a9aca0` | `UIQuestDialog::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x141a9acc0` | `UIQuestDialog::vfunc_o178_5` | yes |
| 6 | `0x141a9ada0` | `UIQuestDialog::vfunc_o178_6` | yes |
| 7 | `0x140bfc740` | `UIQuestEventListener::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/questmanager_2.cpp:286`, `src/ms2/client/ms2/uiobject.cpp:68`, `src/ms2/client/ms2/uiquesteventlistener.cpp:126`, `src/ms2/client/ms2/uiservice.cpp:2082`

## UIQuestEventDispatcher

**class** · size 0x28 (pin) · bases `TSingleton<UIQuestEventDispatcher>` (source) · vftable `0x142fd8790` · source `src/ms2/client/ms2/uiquesteventlistener.h:32` · status partial

TD `0x143a9c140` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIQuestEventDispatcher>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<UIQuestEventListener*>` | `m_listeners` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuestEventDispatcher` | `0x141aa8770` | `virtual`<br>`~UIQuestEventDispatcher(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141aa88e0` | `virtual void vfunc_1(`<br>`CQuest* pQuest)` |
| 2 | own | `vfunc_2` | `0x141aa8a30` | `virtual void vfunc_2(`<br>`CQuest* pQuest)` |
| 3 | own | `vfunc_3` | `0x141aa8b70` | `virtual void vfunc_3(`<br>`CQuest* pQuest)` |
| 4 | own | `vfunc_4` | `0x141aa8cb0` | `virtual void vfunc_4(`<br>`void* p)` |
| 5 | own | `vfunc_5` | `0x141aa8d40` | `virtual void vfunc_5(`<br>`void* p)` |
| 6 | own | `vfunc_6` | `0x141aa8dd0` | `virtual void vfunc_6(`<br>`void* p)` |
| 7 | own | `vfunc_7` | `0x141aa8e60` | `virtual void vfunc_7(`<br>`int a1, int a2)` |

### Vftable `0x142fd8790` · subobject +0x0 · 8 slots

COL `0x1432c6b70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aa9000` | `UIQuestEventDispatcher::`<br>`~UIQuestEventDispatcher` | yes |
| 1 | `0x141aa88e0` | `UIQuestEventDispatcher::vfunc_1` | yes |
| 2 | `0x141aa8a30` | `UIQuestEventDispatcher::vfunc_2` | yes |
| 3 | `0x141aa8b70` | `UIQuestEventDispatcher::vfunc_3` | yes |
| 4 | `0x141aa8cb0` | `UIQuestEventDispatcher::vfunc_4` | yes |
| 5 | `0x141aa8d40` | `UIQuestEventDispatcher::vfunc_5` | yes |
| 6 | `0x141aa8dd0` | `UIQuestEventDispatcher::vfunc_6` | yes |
| 7 | `0x141aa8e60` | `UIQuestEventDispatcher::vfunc_7` | yes |

## UIQuestEventListener

**class** · size 0x8 (pin) · vftable `0x142fd8710` · source `src/ms2/client/ms2/uigalleryeventdialog.h:21` · status partial

TD `0x143a70928` · 1 RTTI vftables, 13 slots · flags: no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuestEventListener` | - | `virtual`<br>`~UIQuestEventListener()` |
| 1 | own | `vfunc_o178_1` | - | `virtual void vfunc_o178_1(`<br>`void*)` |
| 2 | own | `vfunc_o178_2` | - | `virtual void vfunc_o178_2(`<br>`void*)` |
| 3 | own | `vfunc_o178_3` | - | `virtual void vfunc_o178_3(`<br>`void*)` |
| 4 | own | `vfunc_o178_4` | - | `virtual void vfunc_o178_4(`<br>`void*)` |
| 5 | own | `vfunc_o178_5` | - | `virtual void vfunc_o178_5(`<br>`void*)` |
| 6 | own | `vfunc_o178_6` | - | `virtual void vfunc_o178_6(`<br>`void*)` |
| 7 | own | `vfunc_o178_7` | - | `virtual void vfunc_o178_7(`<br>`int, int)` |
| 8 | own | `vfunc_o178_8` | - | `virtual void vfunc_o178_8(`<br>`void*)` |
| 9 | own | `vfunc_o178_9` | - | `virtual void vfunc_o178_9(`<br>`void*)` |
| 10 | own | `vfunc_o178_10` | - | `virtual void`<br>`vfunc_o178_10(void*)` |
| 11 | own | `vfunc_o178_11` | - | `virtual void`<br>`vfunc_o178_11(void*)` |
| 12 | own | `vfunc_o178_12` | - | `virtual void`<br>`vfunc_o178_12(void*)` |

### Vftable `0x142fd8710` · subobject +0x0 · 13 slots

COL `0x1432c6b48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aa9040` | `UIQuestEventListener::~UIQuestEventListener` | yes |
| 1 | `0x140bfc720` | `UIQuestEventListener::vfunc_o178_1` | yes |
| 2 | `0x140c02f20` | `UIQuestEventListener::vfunc_o178_2` | yes |
| 3 | `0x140bfc750` | `UIQuestEventListener::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x140bfc730` | `UIQuestEventListener::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x140bfc740` | `UIQuestEventListener::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

## UIQuestGuideDialog

**class** · size 0x248 (pin) · bases `UIDialog`, `UIQuestEventListener` (source) · vftable `0x142fd99e0` · source `src/ms2/client/ms2/uiquesteventlistener.h:53` · status partial

RTTI `UIQuestGuideDialog` · TD `0x143a7ba10` · 3 RTTI vftables, 98 slots · flags: rtti-vftables

> // dungeon mission and the recommended next quest. RTTI .?AVUIQuestGuideDialog@@, 0x248 bytes, vftables 0x142fd99e0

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
| +0x180 | `ATL::CAtlArray<`<br>`unsigned>` | `m_removeQueue` | quests to remove on the<br>next tick |
| +0x1a0 | `ATL::CAtlArray<`<br>`unsigned>` | `m_addQueue` | quests to add on the<br>next tick |
| +0x1c0 | `int` | `m_bRebuild` |  |
| +0x1c4 | `int` | `m_bRecommendDirty` |  |
| +0x1c8 | `int` | `m_bMissionToggle` | "onFieldMissionToggle" |
| +0x1d0 | `ATL::CAtlMap<`<br>`__int64, int>` | `m_pageIndex` | "m_pageIndex" per<br>character id |
| +0x218 | `Unk_IntervalTimer` | `m_navigationTick` |  |
| +0x220 | `MS2Ptr<AScript>` | `m_navigation` | AS "updateNavigation" |
| +0x230 | `SnowmanPtr<UICommon:`<br>`:CAlignmentInfo>` | `m_alignment` |  |
| +0x240 | `int` | `m_nRecommendQuest` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuestGuideDialog` | `0x141aa99c0` | `virtual`<br>`~UIQuestGuideDialog()` |
| 1 | own | `GetTypeName` | `0x141aa9a90` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_o178_1` | `0x141aab3b0` | `virtual void`<br>`vfunc_o178_1(void*`<br>`pQuest)` |
| 3 | own | `vfunc_o178_2` | `0x141aab420` | `virtual void`<br>`vfunc_o178_2(void*`<br>`pQuest)` |
| 4 | own | `vfunc_o178_3` | `0x141aab480` | `virtual void`<br>`vfunc_o178_3(void*`<br>`pQuest)` |
| 5 | own | `vfunc_o178_7` | `0x141aab4d0` | `virtual void`<br>`vfunc_o178_7(int`<br>`nQuestId, int a2)` |
| 6 | own | `vfunc_o178_5` | `0x141aab510` | `virtual void`<br>`vfunc_o178_5(void*`<br>`pQuest)` |
| 7 | own | `vfunc_o178_6` | `0x141aab570` | `virtual void`<br>`vfunc_o178_6(void*`<br>`pQuest)` |
| 8 | own | `vfunc_o178_9` | `0x141aab610` | `virtual void`<br>`vfunc_o178_9(void* p)` |
| 15 | own | `vfunc_15` | `0x141aaa450` | `virtual void vfunc_15(`<br>`)` |
| 18 | own | `vfunc_18` | `0x141aab350` | `virtual void vfunc_18(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x141aa9f60` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141aaa380` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x141aa9f10` | `virtual void vfunc_43(`<br>`)` |
| 52 | own | `vfunc_52` | `0x141aaafa0` | `virtual int vfunc_52(`<br>`)` |
| 53 | own | `vfunc_53` | `0x141aaafc0` | `virtual int vfunc_53(`<br>`void* pCfg)` |
| 54 | own | `vfunc_54` | `0x141aab180` | `virtual int vfunc_54(`<br>`void* pCfg)` |
| 65 | own | `vfunc_65` | `0x141aa9ae0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141aa9cb0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142fd99e0` · subobject +0x0 · 84 slots

COL `0x1432c6c68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab19e0` | `UIQuestGuideDialog::~UIQuestGuideDialog` | yes |
| 1 | `0x141aa9a90` | `UIQuestGuideDialog::GetTypeName` | yes |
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
| 15 | `0x141aaa450` | `UIQuestGuideDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141aab350` | `UIQuestGuideDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141aa9f60` | `UIQuestGuideDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141aaa380` | `UIQuestGuideDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141aaa670` | `UIQuestGuideDialog::vfunc_28` | yes |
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
| 43 | `0x141aa9f10` | `UIQuestGuideDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141ab1a20` | `UIQuestGuideDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141aaafa0` | `UIQuestGuideDialog::vfunc_52` | yes |
| 53 | `0x141aaafc0` | `UIQuestGuideDialog::vfunc_53` | yes |
| 54 | `0x141aab180` | `UIQuestGuideDialog::vfunc_54` | yes |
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
| 65 | `0x141aa9ae0` | `UIQuestGuideDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141aa9cb0` | `UIQuestGuideDialog::vfunc_67` | yes |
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

### Vftable `0x142fd9c88` · subobject +0x18 · 1 slots

COL `0x1432c6d10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fd9c98` · subobject +0x178 · 13 slots

COL `0x1432c6d38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab1910` | `UIQuestGuideDialog::~UIQuestGuideDialog` | yes |
| 1 | `0x141aab3b0` | `UIQuestGuideDialog::vfunc_o178_1` | yes |
| 2 | `0x141aab420` | `UIQuestGuideDialog::vfunc_o178_2` | yes |
| 3 | `0x141aab480` | `UIQuestGuideDialog::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x141aab510` | `UIQuestGuideDialog::vfunc_o178_5` | yes |
| 6 | `0x141aab570` | `UIQuestGuideDialog::vfunc_o178_6` | yes |
| 7 | `0x141aab4d0` | `UIQuestGuideDialog::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x141aab610` | `UIQuestGuideDialog::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2091`

## UIQuestNavigation

**class** · size 0xb0 (pin) · bases `UIObject` (source) · vftable `0x142e562e0` · source `src/ms2/client/ms2/uiquestnavigation.h:146` · status partial

RTTI `UIQuestNavigation` · TD `0x143a7b6d8` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

> // uiquestnavigation.h - UIQuestNavigation (RTTI .?AVUIQuestNavigation@@, 0xb0 bytes, UIObject, ui id 0x4f3c) and the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `QuestNavigationMap` | `m_entities` | name -> entity |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuestNavigation` | `0x140e7a530` | `virtual`<br>`~UIQuestNavigation()` |
| 1 | own | `GetTypeName` | `0x140e7aa40` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x140e7aa90` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140e7aac0` | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | `0x140e7ac40` | `virtual void vfunc_15(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140e7ab40` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140e7af40` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |

### Vftable `0x142e562e0` · subobject +0x0 · 52 slots

COL `0x14327a678` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7c470` | `UIQuestNavigation::~UIQuestNavigation` | yes |
| 1 | `0x140e7aa40` | `UIQuestNavigation::GetTypeName` | yes |
| 2 | `0x140e7aa90` | `UIQuestNavigation::vfunc_2` | yes |
| 3 | `0x140e7aac0` | `UIQuestNavigation::vfunc_3` | yes |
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
| 15 | `0x140e7ac40` | `UIQuestNavigation::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e7ab40` | `UIQuestNavigation::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140e7af40` | `UIQuestNavigation::vfunc_28` | yes |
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
| 48 | `0x140e7cb60` | `UIQuestNavigation::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142e56488` · subobject +0x18 · 1 slots

COL `0x14327a710` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2014`

## UIQuestPostBoxDialog

**class** · size 0x180 (pin) · bases `UIDialog`, `UIQuestEventListener` (source) · vftable `0x142e574b0` · source `src/ms2/client/ms2/uiquestpostboxdialog.h:9` · status partial

RTTI `vftables` · TD `0x143a7b730` · 3 RTTI vftables, 98 slots · flags: no-fields, rtti-vftables

> // Recovered UIQuestPostBoxDialog (UI type 0x4f56 "QuestPostBoxDialog"): the quest post box list. RTTI vftables: dialog

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIQuestEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuestPostBoxDialog` | `0x140e7f390` | `virtual`<br>`~UIQuestPostBoxDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e7f400` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_o178_1` | - | `virtual void`<br>`vfunc_o178_1(void*`<br>`pQuest)` |
| 22 | own | `OnLoadComplete` | `0x140e7f4e0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140e7f540` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 65 | own | `vfunc_65` | `0x140e7f450` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140e7f480` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e574b0` · subobject +0x0 · 84 slots

COL `0x14327aad8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7fd00` | `UIQuestPostBoxDialog::~UIQuestPostBoxDialog` | yes |
| 1 | `0x140e7f400` | `UIQuestPostBoxDialog::GetTypeName` | yes |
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
| 22 | `0x140e7f4e0` | `UIQuestPostBoxDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e7f540` | `UIQuestPostBoxDialog::vfunc_28` | yes |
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
| 48 | `0x140e7fd40` | `UIQuestPostBoxDialog::vfunc_48` | - |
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
| 65 | `0x140e7f450` | `UIQuestPostBoxDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140e7f480` | `UIQuestPostBoxDialog::vfunc_67` | yes |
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

### Vftable `0x142e57758` · subobject +0x18 · 1 slots

COL `0x14327ab80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e57768` · subobject +0x178 · 13 slots

COL `0x14327aba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7fcf4` | `UIQuestPostBoxDialog::~UIQuestPostBoxDialog` | yes |
| 1 | `0x140e7fa40` | `UIQuestPostBoxDialog::vfunc_o178_1` | yes |
| 2 | `0x140c02f20` | `UIQuestEventListener::vfunc_o178_2` | yes |
| 3 | `0x140bfc750` | `UIQuestEventListener::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x140bfc730` | `UIQuestEventListener::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x140bfc740` | `UIQuestEventListener::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2277`

## UIQuizDialog

**class** · size 0x1d8 (pin) · bases `UIDialog` (source) · vftable `0x142ed4578` · source `src/ms2/client/ms2/uiquizdialog.h:30` · status partial

RTTI `UIQuizDialog` · TD `0x143a859b0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiquizdialog.h - UIQuizDialog (RTTI .?AVUIQuizDialog@@, 0x1d8 bytes, UIDialog, UI id 0x4ee1, swf "QuizDialog"): the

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
| +0x178 | `int` | `m_nMode` | 0 = question page, 1 =<br>answer page |
| +0x180 | `CStringW` | `m_strQuestion` |  |
| +0x188 | `CStringW` | `m_strCategory` |  |
| +0x190 | `CStringW` | `m_strAnswer` |  |
| +0x198 | `int` | `m_nSeconds` |  |
| +0x19c | `unsigned` | `m_nDeadline` | clock value (ms) the page<br>is hidden at; 0 = none |
| +0x1a0 | `bool` | `m_bCorrect` |  |
| +0x1a8 | `MS2Ptr<ASMovieClip>` | `m_question` |  |
| +0x1b8 | `MS2Ptr<ASMovieClip>` | `m_answer` |  |
| +0x1c8 | `MS2Ptr<`<br>`ASCountDownTimer>` | `m_countDown` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuizDialog` | `0x14129a4d0` | `virtual ~UIQuizDialog()` |
| 1 | own | `GetTypeName` | `0x14129a590` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x14129a5e0` | `virtual void OnLoadComplete(`<br>`)` |
| 43 | own | `vfunc_43` | `0x14129a730` | `virtual void vfunc_43()` |
| 72 | own | `vfunc_72` | `0x14129a7b0` | `virtual void vfunc_72()` |

### Vftable `0x142ed4578` · subobject +0x0 · 84 slots

COL `0x14328f310` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14129b7e0` | `UIQuizDialog::~UIQuizDialog` | yes |
| 1 | `0x14129a590` | `UIQuizDialog::GetTypeName` | yes |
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
| 22 | `0x14129a5e0` | `UIQuizDialog::OnLoadComplete` | yes |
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
| 43 | `0x14129a730` | `UIQuizDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14129b820` | `UIQuizDialog::vfunc_48` | - |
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
| 72 | `0x14129a7b0` | `UIQuizDialog::vfunc_72` | yes |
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

### Vftable `0x142ed4820` · subobject +0x18 · 1 slots

COL `0x14328f3b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:913`, `src/ms2/client/ms2/uiservice.cpp:2181`

## UIQuizHostDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e56648` · source `src/ms2/client/ms2/uiquizhostdialog.h:16` · status partial

RTTI `UIQuizHostDialog` · TD `0x143a78e60` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // asks for confirmation; ending before round 2 is refused). RTTI .?AVUIQuizHostDialog@@, 0x180 bytes (UIDialog 0x178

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
| +0x178 | `int` | `m_nRound` | current round (starts at 1) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuizHostDialog` | `0x140e7dc90` | `virtual`<br>`~UIQuizHostDialog()` |
| 1 | own | `GetTypeName` | `0x140e7dcd0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e7dd20` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x140e7dd60` | `virtual void vfunc_43()` |
| 48 | own | `vfunc_48` | `0x140e7e2e0` | `virtual int vfunc_48()` |
| 72 | own | `vfunc_72` | `0x140e7dde0` | `virtual void vfunc_72()` |

### Vftable `0x142e56648` · subobject +0x0 · 84 slots

COL `0x14327a7b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7e2a0` | `UIQuizHostDialog::~UIQuizHostDialog` | yes |
| 1 | `0x140e7dcd0` | `UIQuizHostDialog::GetTypeName` | yes |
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
| 22 | `0x140e7dd20` | `UIQuizHostDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e7ddf0` | `UIQuizHostDialog::vfunc_28` | yes |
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
| 43 | `0x140e7dd60` | `UIQuizHostDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e7e2e0` | `UIQuizHostDialog::vfunc_48` | yes |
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
| 72 | `0x140e7dde0` | `UIQuizHostDialog::vfunc_72` | yes |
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

### Vftable `0x142e568f0` · subobject +0x18 · 1 slots

COL `0x14327a858` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2260`

## UIQuizOXCreateDialog

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142e569c0` · source `src/ms2/client/ms2/uiquizoxcreatedialog.h:19` · status partial

RTTI `UIQuizOXCreateDialog` · TD `0x143a78e00` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // create request (packet 0x90, sub-op 0) and "OnCancel" closes the dialog. RTTI .?AVUIQuizOXCreateDialog@@,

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
| +0x178 | `std::vector<int>` | `m_fees` | allowed entry fees |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuizOXCreateDialog` | `0x140e7e350` | `virtual`<br>`~UIQuizOXCreateDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e7e460` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e7e4b0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140e7e760` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x140e7e9a0` | `virtual int vfunc_48(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140e7e7e0` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e569c0` · subobject +0x0 · 84 slots

COL `0x14327a880` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7e960` | `UIQuizOXCreateDialog::~UIQuizOXCreateDialog` | yes |
| 1 | `0x140e7e460` | `UIQuizOXCreateDialog::GetTypeName` | yes |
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
| 22 | `0x140e7e4b0` | `UIQuizOXCreateDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e7e7f0` | `UIQuizOXCreateDialog::vfunc_28` | yes |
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
| 43 | `0x140e7e760` | `UIQuizOXCreateDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e7e9a0` | `UIQuizOXCreateDialog::vfunc_48` | yes |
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
| 72 | `0x140e7e7e0` | `UIQuizOXCreateDialog::vfunc_72` | yes |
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

### Vftable `0x142e56c68` · subobject +0x18 · 1 slots

COL `0x14327a920` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2263`

## UIQuizOXSelectDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142e56d18` · source `src/ms2/client/ms2/uiquizoxselectdialog.h:11` · status partial

RTTI `UIQuizOXSelectDialog` · TD `0x143a7b700` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // uiquizoxselectdialog.h - UIQuizOXSelectDialog (RTTI .?AVUIQuizOXSelectDialog@@, 0x178 bytes, UI type 0x4f45): the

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
| 0 | own | `~UIQuizOXSelectDialog` | `0x140e7eb40` | `virtual`<br>`~UIQuizOXSelectDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e7eb80` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e7ebd0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140e7ebf0` | `virtual void vfunc_43(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140e7ec70` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e56d18` · subobject +0x0 · 84 slots

COL `0x14327a948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7edd0` | `UIQuizOXSelectDialog::~UIQuizOXSelectDialog` | yes |
| 1 | `0x140e7eb80` | `UIQuizOXSelectDialog::GetTypeName` | yes |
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
| 22 | `0x140e7ebd0` | `UIQuizOXSelectDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e7ec80` | `UIQuizOXSelectDialog::vfunc_28` | yes |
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
| 43 | `0x140e7ebf0` | `UIQuizOXSelectDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e7ee10` | `UIQuizOXSelectDialog::vfunc_48` | - |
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
| 72 | `0x140e7ec70` | `UIQuizOXSelectDialog::vfunc_72` | yes |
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

### Vftable `0x142e56fc0` · subobject +0x18 · 1 slots

COL `0x14327a9e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2261`

## UIQuizOXWelcomeDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e57050` · source `src/ms2/client/ms2/uiquizoxwelcomedialog.h:16` · status partial

RTTI `UIQuizOXWelcomeDialog` · TD `0x143a78eb0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // "OnClickStart" sends the start request (packet 0x90). RTTI .?AVUIQuizOXWelcomeDialog@@, 0x180 bytes (UIDialog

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
| +0x178 | `bool` | `m_bHost` | 1 while this client hosts the quiz |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIQuizOXWelcomeDialog` | `0x140e7efb0` | `virtual`<br>`~UIQuizOXWelcomeDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e7eff0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e7f040` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140e7f080` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x140e7f2d0` | `virtual int vfunc_48(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140e7f100` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e57050` · subobject +0x0 · 84 slots

COL `0x14327aa10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7f290` | `UIQuizOXWelcomeDialog::`<br>`~UIQuizOXWelcomeDialog` | yes |
| 1 | `0x140e7eff0` | `UIQuizOXWelcomeDialog::GetTypeName` | yes |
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
| 22 | `0x140e7f040` | `UIQuizOXWelcomeDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e7f1c0` | `UIQuizOXWelcomeDialog::vfunc_28` | yes |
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
| 43 | `0x140e7f080` | `UIQuizOXWelcomeDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e7f2d0` | `UIQuizOXWelcomeDialog::vfunc_48` | yes |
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
| 72 | `0x140e7f100` | `UIQuizOXWelcomeDialog::vfunc_72` | yes |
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

### Vftable `0x142e572f8` · subobject +0x18 · 1 slots

COL `0x14327aab0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2264`

## UIRandomCoupon

**class** · size 0xa0 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142df94c0` · source `src/ms2/client/ms2/uirandomcoupon.h:18` · status partial

RTTI `UIRandomCoupon` · TD `0x143a70958` · 2 RTTI vftables, 53 slots · flags: offsets-incomplete, rtti-vftables

> // UIRandomCoupon ("RandomCoupon", UI type 0x4f99, RTTI .?AVUIRandomCoupon@@, 0xa0 bytes): the random coupon draw

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `int` | `m_nMode` | 1: payback pick, else<br>sale pick |
| +0x74 | `int` | `m_nA` |  |
| +0x78 | `int` | `m_nCoupon` | coupon kind 1..3 |
| +0x80 | `CStringW` | `m_strName` |  |
| +0x88 | `MS2Ptr<`<br>`CMeratMarketProduct>` | `m_spProduct` |  |
| +0x98 | `bool` | `m_bButtonShown` |  |
| - | `char` | `m_pad_99[7]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIRandomCoupon` | `0x140bfe590` | `virtual ~UIRandomCoupon(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140bfe600` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x140bfea40` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140bfea90` | `virtual void vfunc_3()` |
| 13 | own | `vfunc_13` | `0x140bfe930` | `virtual int vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x140bfe650` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140bfe7c0` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x140bfe7e0` | `virtual int vfunc_28(`<br>`const char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140bfe9e0` | `virtual void vfunc_43()` |

### Vftable `0x142df94c0` · subobject +0x0 · 52 slots

COL `0x143265f28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bfeef0` | `UIRandomCoupon::~UIRandomCoupon` | yes |
| 1 | `0x140bfe600` | `UIRandomCoupon::GetTypeName` | yes |
| 2 | `0x140bfea40` | `UIRandomCoupon::vfunc_2` | yes |
| 3 | `0x140bfea90` | `UIRandomCoupon::vfunc_3` | yes |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x140bfe930` | `UIRandomCoupon::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140bfe650` | `UIRandomCoupon::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140bfe7c0` | `UIRandomCoupon::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140bfe7e0` | `UIRandomCoupon::vfunc_28` | yes |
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
| 43 | `0x140bfe9e0` | `UIRandomCoupon::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140bfef30` | `UIRandomCoupon::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142df9668` · subobject +0x18 · 1 slots

COL `0x143265fc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2026`

## UIRangePreviewDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142ef09f8` · source `src/ms2/client/ms2/uirangepreviewdialog.h:18` · status partial

RTTI `UIRangePreviewDialog` · TD `0x143a87d18` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // extent" re-applies every npc's extent from its data record. RTTI .?AVUIRangePreviewDialog@@, 0x178 bytes (no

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
| 0 | own | `~UIRangePreviewDialog` | `0x141346a90` | `virtual`<br>`~UIRangePreviewDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141346ad0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141346b20` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x1413470d0` | `virtual int vfunc_48(`<br>`)` |

### Vftable `0x142ef09f8` · subobject +0x0 · 84 slots

COL `0x143292c28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141347050` | `UIRangePreviewDialog::~UIRangePreviewDialog` | yes |
| 1 | `0x141346ad0` | `UIRangePreviewDialog::GetTypeName` | yes |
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
| 22 | `0x141346b20` | `UIRangePreviewDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141346c40` | `UIRangePreviewDialog::vfunc_28` | yes |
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
| 48 | `0x1413470d0` | `UIRangePreviewDialog::vfunc_48` | yes |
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

### Vftable `0x142ef0ca0` · subobject +0x18 · 1 slots

COL `0x143292cc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2065`

## UIRankPvPDialog

**class** · size 0x280 (pin) · bases `UIDialog` (source) · vftable `0x142e88e28` · source `src/ms2/client/ms2/uirankpvpdialog.h:16` · status partial

RTTI `UIRankPvPDialog` · TD `0x143a77d48` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uirankpvpdialog.h - UIRankPvPDialog (RTTI .?AVUIRankPvPDialog@@, 0x280 bytes, UIDialog (IMessageListener at +0x18),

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
| +0x178 | `MS2Ptr<ASButton>` | `m_registMenu` |  |
| +0x188 | `MS2Ptr<ASButton>` | `m_statisticsMenu` |  |
| +0x198 | `MS2Ptr<ASButton>` | `m_shopButton` |  |
| +0x1a8 | `MS2Ptr<ASMovieClip>` | `m_registerPage` |  |
| +0x1b8 | `MS2Ptr<ASMovieClip>` | `m_statisticsPage` |  |
| +0x1c8 | `MS2Ptr<ASButton>` | `m_register` |  |
| +0x1d8 | `MS2Ptr<ASButton>` | `m_unregister` |  |
| +0x1e8 | `MS2Ptr<ASButton>` | `m_showGrade` |  |
| +0x1f8 | `MS2Ptr<ASCheckBox>` | `m_observeCheck` |  |
| +0x208 | `MS2Ptr<ASMovieClip>` | `m_gauge` |  |
| +0x218 | `MS2Ptr<ASTextField>` | `m_rewardText` |  |
| +0x228 | `MS2Ptr<ASTextField>` | `m_seasonWinCount` |  |
| +0x238 | `MS2Ptr<ASTextField>` | `m_seasonBestRating` |  |
| +0x248 | `MS2Ptr<ASTextField>` | `m_rating` |  |
| +0x258 | `MS2Ptr<ASMovieClip>` | `m_rankMark` |  |
| +0x268 | `std::map<int,`<br>`MS2Ptr<ASMovieClip>`<br>`>` | `m_history` | job group -><br>"m_historyN" row |
| +0x278 | `int` | `m_gaugeWidth` | the full width of<br>m_gauge |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIRankPvPDialog` | `0x140f91f40` | `virtual`<br>`~UIRankPvPDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f920b0` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x140f92100` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x140f92120` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x140f93d50` | `virtual void`<br>`vfunc_26()` |
| 45 | own | `vfunc_45` | `0x140f94120` | `virtual void`<br>`vfunc_45(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`const CString&`<br>`strMethod,`<br>`ASData* pArgs)` |
| 0 | IMessageListener | `OnMessage` | `0x140f93ec0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e88e28` · subobject +0x0 · 84 slots

COL `0x143282238` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f97eb0` | `UIRankPvPDialog::~UIRankPvPDialog` | yes |
| 1 | `0x140f920b0` | `UIRankPvPDialog::GetTypeName` | yes |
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
| 20 | `0x140f92100` | `UIRankPvPDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140f92120` | `UIRankPvPDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140f93d50` | `UIRankPvPDialog::vfunc_26` | yes |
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
| 45 | `0x140f94120` | `UIRankPvPDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140f97f20` | `UIRankPvPDialog::vfunc_48` | - |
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

### Vftable `0x142e890d0` · subobject +0x18 · 1 slots

COL `0x1432822d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f93ec0` | `UIRankPvPDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/pvprankduelcomponent.cpp:74`, `src/ms2/client/ms2/uiservice.cpp:2206`

## UIRealEstateDialog

**class** · size 0x198 (pin) · bases `UIDialog`, `UIUGCEventListener` (source) · vftable `0x142fda400` · source `src/ms2/client/ms2/uirealestatedialog.h:19` · status partial

RTTI `UIRealEstateDialog` · TD `0x143a681a8` · 3 RTTI vftables, 93 slots · flags: rtti-vftables

> // the owner. RTTI .?AVUIRealEstateDialog@@, UIDialog + UIUGCEventListener at +0x178 + the plot (0x198 bytes), vftables at

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIUGCEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `int` | `m_nGroup` | the plot group |
| +0x184 | `int` | `m_nMapId` | the plot map |
| +0x188 | `CStringW` | `m_strOwnerName` | the owner of the sold house (the report<br>target) |
| +0x190 | `__int64` | `m_nOwnerId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIRealEstateDialog` | `0x141ab21a0` | `virtual`<br>`~UIRealEstateDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141ab2220` | `virtual CString`<br>`GetTypeName()` |
| 5 | own | `vfunc_ugc_5` | `0x141ab31f0` | `virtual void`<br>`vfunc_ugc_5()` |
| 7 | own | `vfunc_ugc_7` | `0x141ab3400` | `virtual void`<br>`vfunc_ugc_7(int`<br>`bRefresh)` |
| 20 | own | `OnLoadInit` | `0x141ab23d0` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141ab2310` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141ab2410` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x141ab2270` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141ab22a0` | `virtual void`<br>`vfunc_67()` |
| 79 | own | `vfunc_79` | `0x141ab2370` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 0 | IMessageListener | `OnMessage` | `0x141ab39f0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fda400` · subobject +0x0 · 84 slots

COL `0x1432c6ee0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab5be0` | `UIRealEstateDialog::~UIRealEstateDialog` | yes |
| 1 | `0x141ab2220` | `UIRealEstateDialog::GetTypeName` | yes |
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
| 20 | `0x141ab23d0` | `UIRealEstateDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141ab2310` | `UIRealEstateDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141ab2410` | `UIRealEstateDialog::vfunc_28` | yes |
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
| 48 | `0x141ab5c20` | `UIRealEstateDialog::vfunc_48` | - |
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
| 65 | `0x141ab2270` | `UIRealEstateDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141ab22a0` | `UIRealEstateDialog::vfunc_67` | yes |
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
| 79 | `0x141ab2370` | `UIRealEstateDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fda6a8` · subobject +0x18 · 1 slots

COL `0x1432c6f88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab39f0` | `UIRealEstateDialog::OnMessage` | yes |

### Vftable `0x142fda6b8` · subobject +0x178 · 8 slots

COL `0x1432c6fb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab5bc8` | `UIRealEstateDialog::~UIRealEstateDialog` | yes |
| 1 | `0x140bc0ab0` | `UIUGCEventListener::vfunc_ugc_1` | - |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x141ab31f0` | `UIRealEstateDialog::vfunc_ugc_5` | yes |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x141ab3400` | `UIRealEstateDialog::vfunc_ugc_7` | yes |

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:482`, `src/ms2/client/ms2/uiservice.cpp:2109`

## UIRealEstateSell

**class** · size 0x180 (scan) · bases `UIDialog` (source) · vftable `0x142fda938` · source `src/ms2/client/ms2/uirealestatesell.h:18` · status full

RTTI `UIRealEstateSell` · TD `0x143a9c390` · 2 RTTI vftables, 85 slots · 84 recovered slots · flags: rtti-vftables

> // (packet 0x37 / 6). RTTI .?AVUIRealEstateSell@@, UIDialog + one int (0x180 bytes), vftables 0x142... (84 slots) and the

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
| +0x178 | `int` | `m_178` | the sell request was sent |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIRealEstateSell` | `0x141ab5db0` | `virtual`<br>`~UIRealEstateSell(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141ab5df0` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x141ab5f70` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141ab5ee0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141ab5fb0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x141ab5e40` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141ab5e80` | `virtual void`<br>`vfunc_67()` |
| 79 | own | `vfunc_79` | `0x141ab5f10` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 0 | IMessageListener | `OnMessage` | `0x141ab6c50` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fda938` · subobject +0x0 · 84 slots

COL `0x1432c6fd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab6e30` | `UIRealEstateSell::~UIRealEstateSell` | yes |
| 1 | `0x141ab5df0` | `UIRealEstateSell::GetTypeName` | yes |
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
| 20 | `0x141ab5f70` | `UIRealEstateSell::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141ab5ee0` | `UIRealEstateSell::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141ab5fb0` | `UIRealEstateSell::vfunc_28` | yes |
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
| 48 | `0x141ab6e70` | `UIRealEstateSell::vfunc_48` | - |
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
| 65 | `0x141ab5e40` | `UIRealEstateSell::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141ab5e80` | `UIRealEstateSell::vfunc_67` | yes |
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
| 79 | `0x141ab5f10` | `UIRealEstateSell::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fdabe0` · subobject +0x18 · 1 slots

COL `0x1432c7078` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab6c50` | `UIRealEstateSell::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2118`

## UIReconnectTopLayerNotify

**class** · size 0x78 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142e57838` · source `src/ms2/client/ms2/uireconnecttoplayernotify.h:5` · status partial

TD `0x143a6be10` · 2 RTTI vftables, 54 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `int` | `m_70` | retry counter (1) |
| +0x74 | `int` | `m_74` | retry limit (5) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIReconnectTopLayerNotify` | `0x140e7fdc0` | `virtual`<br>`~UIReconnectTopLayerNotify(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e7fe00` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x140e7fe50` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140e7fe70` | `virtual void vfunc_3(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140e7fe90` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140e7ffa0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140e7fec0` | `virtual void vfunc_43(`<br>`)` |
| 52 | own | `vfunc_52` | `0x140e7ff60` | `virtual void vfunc_52(`<br>`int nRetry, int nMax)` |

### Vftable `0x142e57838` · subobject +0x0 · 53 slots

COL `0x14327abd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e800a0` | `UIReconnectTopLayerNotify::`<br>`~UIReconnectTopLayerNotify` | yes |
| 1 | `0x140e7fe00` | `UIReconnectTopLayerNotify::GetTypeName` | yes |
| 2 | `0x140e7fe50` | `UIReconnectTopLayerNotify::vfunc_2` | yes |
| 3 | `0x140e7fe70` | `UIReconnectTopLayerNotify::vfunc_3` | yes |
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
| 22 | `0x140e7fe90` | `UIReconnectTopLayerNotify::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140e7ffa0` | `UIReconnectTopLayerNotify::vfunc_28` | yes |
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
| 43 | `0x140e7fec0` | `UIReconnectTopLayerNotify::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e800f0` | `UIReconnectTopLayerNotify::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x140e7ff60` | `UIReconnectTopLayerNotify::vfunc_52` | yes |

### Vftable `0x142e579e8` · subobject +0x18 · 1 slots

COL `0x14327ac70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/reconnectionmanagercli.cpp:34`, `src/ms2/client/ms2/uiservice.cpp:2024`

## UIRegionListDialog

**class** · size 0x1a8 (pin) · bases `UIDialog` (source) · vftable `0x142e57e00` · source `src/ms2/client/ms2/uiregionlistdialog.h:28` · status partial

RTTI `UIRegionListDialog` · TD `0x143a7b7b0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiregionlistdialog.h - UIRegionListDialog (RTTI .?AVUIRegionListDialog@@, 0x1a8 bytes, UIDialog, UI id 0x4eef, swf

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
| +0x178 | `ATL::CAtlArray<`<br>`Unk_RlPtr>` | `m_regions` |  |
| +0x198 | `int` | `m_nUnused198` | 0 |
| +0x19c | `int` | `m_nSelected` | 0 (second argument of<br>"buildRegionList") |
| +0x1a0 | `CStringW` | `m_strSaved` | the region id read from<br>the settings |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIRegionListDialog` | `0x140e80330` | `virtual`<br>`~UIRegionListDialog()` |
| 1 | own | `GetTypeName` | `0x140e803a0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x140e80430` | `virtual int vfunc_13(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140e803f0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140e804b0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |

### Vftable `0x142e57e00` · subobject +0x0 · 84 slots

COL `0x14327ac98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e81730` | `UIRegionListDialog::~UIRegionListDialog` | yes |
| 1 | `0x140e803a0` | `UIRegionListDialog::GetTypeName` | yes |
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
| 13 | `0x140e80430` | `UIRegionListDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e803f0` | `UIRegionListDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e804b0` | `UIRegionListDialog::vfunc_28` | yes |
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
| 48 | `0x140e81bb0` | `UIRegionListDialog::vfunc_48` | - |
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

### Vftable `0x142e580a8` · subobject +0x18 · 1 slots

COL `0x14327ad38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiscenelogin.cpp:63`, `src/ms2/client/ms2/uiservice.cpp:2029`

## UIRenderView

**class** · size 0x60 (pin) · bases `NiRefObject`, `ecr::IRenderServiceDelegate` (source) · vftable `0x142fdae80` · source `src/ms2/client/ms2/uirenderview.h:35` · status partial

RTTI `UIRenderView` · TD `0x143a7afe0` · 2 RTTI vftables, 27 slots · flags: rtti-vftables

> // uirenderview.h - UIRenderView (RTTI .?AVUIRenderView@@): the offscreen 3D view that the UI draws into a swf image

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 3 | `ecr::`<br>`IRenderServiceDelegate` | 16 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<`<br>`NiCamera>` | `m_spCamera` |  |
| +0x20 | `unsigned int` | `m_uiWidth` |  |
| +0x24 | `unsigned int` | `m_uiHeight` |  |
| +0x28 | `float` | `m_fLightDimmer` |  |
| +0x2c | `int` | `m_nObjectId` | id of the GameObject<br>shown (0 = none) |
| +0x30 | `efd::SmartPointer<`<br>`NiAmbientLight>` | `m_spAmbientLight` |  |
| +0x38 | `efd::SmartPointer<`<br>`NiDirectionalLight>` | `m_spDirLight` |  |
| +0x40 | `efd::SmartPointer<`<br>`RenderedTextureRenderClick>` | `m_spClick` |  |
| +0x48 | `int` | `m_nDirty` |  |
| +0x50 | `NiNodePtr` | `m_spEffectRoot` | "UI Effect Root" |
| +0x58 | `unsigned int` | `m_uiSceneHandle` | ecr::SceneGraphService<br>handle of the effect<br>root |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIRenderView` | `0x141ab6f50` | `virtual ~UIRenderView(`<br>`)` |
| 1 | own | `OnSurfacePreDraw` | `0x141ab7fd0` | `virtual void`<br>`OnSurfacePreDraw(ecr::`<br>`RenderService* pService,`<br>`ecr::RenderSurface*`<br>`pSurface)` |
| 2 | own | `vfunc_2` | `0x141ab7490` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x141ab74a0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141ab74c0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141ab7510` | `virtual void vfunc_5(`<br>`float fStep)` |
| 6 | own | `vfunc_6` | `0x141ab7530` | `virtual void vfunc_6(`<br>`float fStep)` |
| 7 | own | `vfunc_7` | `0x141ab7550` | `virtual void vfunc_7(`<br>`float fX, float fY, float`<br>`fZ)` |
| 8 | own | `vfunc_8` | `0x141ab7570` | `virtual void vfunc_8(`<br>`float fDist)` |
| 9 | own | `vfunc_9` | `0x141ab7590` | `virtual void vfunc_9(`<br>`float fDist)` |
| 10 | own | `vfunc_10` | `0x141ab75b0` | `virtual void vfunc_10(`<br>`int nObjectId)` |
| 11 | own | `vfunc_11` | `0x141ab7620` | `virtual void vfunc_11(`<br>`ATL::CAtlArray<efd::`<br>`SmartPointer<`<br>`NiActorManager> >&`<br>`arrActors)` |
| 12 | own | `vfunc_12` | `0x141ab75f0` | `virtual void vfunc_12(`<br>`const ATL::CAtlArray<`<br>`NiNode*>& arrNodes,`<br>`NiNodePtr spRoot)` |
| 13 | own | `vfunc_13` | `0x141ab7640` | `virtual int vfunc_13(`<br>`const Unk_ModelViewCamera&`<br>`kCamera)` |
| 14 | own | `vfunc_14` | `0x141ab7bb0` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x141ab7bc0` | `virtual int vfunc_15()` |
| 16 | own | `vfunc_16` | `0x141ab7bd0` | `virtual int vfunc_16()` |
| 17 | own | `OnSurfacePostDraw` | `0x141ab8040` | `virtual void`<br>`OnSurfacePostDraw(ecr:`<br>`:RenderService*`<br>`pService, ecr::`<br>`RenderSurface* pSurface)` |

### Vftable `0x142fdae80` · subobject +0x0 · 17 slots

COL `0x1432c70c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab84f0` | `UIRenderView::~UIRenderView` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141ab7490` | `UIRenderView::vfunc_2` | yes |
| 3 | `0x141ab74a0` | `UIRenderView::vfunc_3` | yes |
| 4 | `0x141ab74c0` | `UIRenderView::vfunc_4` | yes |
| 5 | `0x141ab7510` | `UIRenderView::vfunc_5` | yes |
| 6 | `0x141ab7530` | `UIRenderView::vfunc_6` | yes |
| 7 | `0x141ab7550` | `UIRenderView::vfunc_7` | yes |
| 8 | `0x141ab7570` | `UIRenderView::vfunc_8` | yes |
| 9 | `0x141ab7590` | `UIRenderView::vfunc_9` | yes |
| 10 | `0x141ab75b0` | `UIRenderView::vfunc_10` | yes |
| 11 | `0x141ab7620` | `UIRenderView::vfunc_11` | yes |
| 12 | `0x141ab75f0` | `UIRenderView::vfunc_12` | yes |
| 13 | `0x141ab7640` | `UIRenderView::vfunc_13` | yes |
| 14 | `0x141ab7bb0` | `UIRenderView::vfunc_14` | yes |
| 15 | `0x141ab7bc0` | `UIRenderView::vfunc_15` | yes |
| 16 | `0x141ab7bd0` | `UIRenderView::vfunc_16` | yes |

### Vftable `0x142fdaf10` · subobject +0x10 · 10 slots

COL `0x1432c70f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab8444` | `UIRenderView::~UIRenderView` | yes |
| 1 | `0x14200e3b0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceAdded` | - |
| 2 | `0x14200e3e0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRecreated` | - |
| 3 | `0x14200e3f0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRemoved` | - |
| 4 | `0x141ab7fd0` | `UIRenderView::OnSurfacePreDraw` | yes |
| 5 | `0x141ab8040` | `UIRenderView::OnSurfacePostDraw` | yes |
| 6 | `0x14200e3a0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceActiveChanged` | - |
| 7 | `0x14200e370` | `ecr::IRenderServiceDelegate::`<br>`OnRenderServiceShutdown` | - |
| 8 | `0x14200e380` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityAdded` | - |
| 9 | `0x14200e390` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityRemoved` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiavatarbase.cpp:62`

## UIReportDialog

**class** · size 0x210 (pin) · bases `UIDialog` (source) · vftable `0x142fdb520` · source `src/ms2/client/ms2/uireportdialog.h:19` · status partial

RTTI `UIReportDialog` · TD `0x143a72f18` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uireportdialog.h - UIReportDialog (RTTI .?AVUIReportDialog@@, 0x210 bytes, UI type 0x4e86 "ReportDialog"): the swf form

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
| +0x178 | `__int64` | `m_178` | server time when the swf<br>was initialised |
| +0x180 | `__int64` | `m_nPosterId` | wall poster id |
| +0x188 | `CString` | `m_strPosterUrl` |  |
| +0x190 | `int` | `m_nBannerId` |  |
| +0x198 | `Unk_MeratProductKey` | `m_key` | design item key |
| +0x1a8 | `__int64` | `m_nItemId` | design item id |
| +0x1b0 | `CStringW` | `m_strItem` | design item name |
| +0x1b8 | `int` | `m_nItemFlag` |  |
| +0x1c0 | `CStringW` | `m_strChat` | reported chat line |
| +0x1c8 | `__int64` | `m_nPageId` | real estate page id |
| +0x1d0 | `int` | `m_nPageArg1` |  |
| +0x1d4 | `int` | `m_nPageArg2` |  |
| +0x1d8 | `CStringW` | `m_strPet` | reported pet |
| +0x1e0 | `CStringW` | `m_strTarget` | name of the reported player |
| +0x1e8 | `__int64` | `m_nCharacterId` |  |
| +0x1f0 | `int` | `m_nKind` | 1 character, 2 chat, 3<br>poster, 4 design item, 5<br>real estate, 6 pet |
| +0x1f8 | `CString` | `m_strMethod` | swf callback that picked<br>the target<br>("OnSelectCharacter"...) |
| +0x200 | `CStringW` | `m_strText` | report text |
| +0x208 | `unsigned int` | `m_nFlags` | category bits |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIReportDialog` | `0x141ab8a70` | `virtual`<br>`~UIReportDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141ab8b40` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141ab8e90` | `virtual int`<br>`vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x141ab8b90` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141ab8e50` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 67 | own | `vfunc_67` | `0x141ab8e70` | `virtual void`<br>`vfunc_67()` |
| 0 | IMessageListener | `OnMessage` | `0x141ab8ec0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fdb520` · subobject +0x0 · 84 slots

COL `0x1432c71d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aba530` | `UIReportDialog::~UIReportDialog` | yes |
| 1 | `0x141ab8b40` | `UIReportDialog::GetTypeName` | yes |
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
| 13 | `0x141ab8e90` | `UIReportDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141ab8b90` | `UIReportDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141ab8e50` | `UIReportDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141ab9350` | `UIReportDialog::vfunc_28` | yes |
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
| 48 | `0x141aba570` | `UIReportDialog::vfunc_48` | - |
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
| 67 | `0x141ab8e70` | `UIReportDialog::vfunc_67` | yes |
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

### Vftable `0x142fdb7c8` · subobject +0x18 · 1 slots

COL `0x1432c7270` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab8ec0` | `UIReportDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/ms2clientplatformbase.cpp:51`, `src/ms2/client/ms2/uiservice.cpp:2120`

## UIRevivalDialog

**class** · size 0x1b8 (pin) · bases `UIDialog` (source) · vftable `0x142fdc0e0` · source `src/ms2/client/ms2/uirevivaldialog.h:23` · status partial

RTTI `UIRevivalDialog` · TD `0x143a9c480` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uirevivaldialog.h - UIRevivalDialog (RTTI .?AVUIRevivalDialog@@, 0x1b8 bytes, UI id 0x4e38 "RevivalDialog"): the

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
| +0x178 | `int` | `m_178` | 1 |
| +0x180 | `MS2Ptr<CMsgBoxData>` | `m_180` | the open message box |
| +0x190 | `__int64` | `m_190` | 1; the cost shown on the merat button |
| +0x198 | `__int64` | `m_198` | the cost shown on the meso button |
| +0x1a0 | `int` | `m_1a0` |  |
| +0x1a4 | `int` | `m_1a4` |  |
| +0x1a8 | `Unk_IntervalTimer` | `m_1a8` | the refresh throttle |
| +0x1b0 | `int` | `m_1b0` | 1: the first button leaves the field |
| +0x1b4 | `int` | `m_1b4` | payment kind: 0 none, 1 merat, 2 meso |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIRevivalDialog` | `0x141aba7b0` | `virtual`<br>`~UIRevivalDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141aba800` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141ababd0` | `virtual int`<br>`vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x141aba850` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141abac00` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x141abab30` | `virtual void`<br>`vfunc_43()` |
| 67 | own | `vfunc_67` | `0x141aba8c0` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x141abace0` | `virtual void`<br>`vfunc_72()` |
| 0 | IMessageListener | `OnMessage` | `0x141aba920` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fdc0e0` · subobject +0x0 · 84 slots

COL `0x1432c7298` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141abdf20` | `UIRevivalDialog::~UIRevivalDialog` | yes |
| 1 | `0x141aba800` | `UIRevivalDialog::GetTypeName` | yes |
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
| 13 | `0x141ababd0` | `UIRevivalDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141aba850` | `UIRevivalDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141abac00` | `UIRevivalDialog::vfunc_28` | yes |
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
| 43 | `0x141abab30` | `UIRevivalDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141abdf60` | `UIRevivalDialog::vfunc_48` | - |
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
| 67 | `0x141aba8c0` | `UIRevivalDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141abace0` | `UIRevivalDialog::vfunc_72` | yes |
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

### Vftable `0x142fdc388` · subobject +0x18 · 1 slots

COL `0x1432c7338` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aba920` | `UIRevivalDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2037`

## UIRewardNotify

**class** · size 0x98 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142fdd288` · source `src/ms2/client/ms2/uirewardnotify.h:15` · status partial

TD `0x143a67cb8` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `ATL::CAtlArray<MS2Ptr<`<br>`AScript> >` | `m_queue` | rewards waiting for the<br>movie |
| +0x90 | `int` | `m_block` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141abe240` | `virtual CString GetTypeName()` |
| 2 | own | `vfunc_2` | `0x141abe290` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x141abe2d0` | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | `0x141abe740` | `virtual void vfunc_15()` |
| 20 | own | `OnLoadInit` | `0x141abe300` | `virtual void OnLoadInit()` |
| 26 | own | `vfunc_26` | `0x141abe4c0` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141abe8b0` | `virtual int vfunc_28(const`<br>`char* szMethod, const Scaleform:`<br>`:GFx::Value* pArgs, unsigned`<br>`int nArgs)` |
| 41 | own | `vfunc_41` | `0x141ac2120` | `virtual void vfunc_41(const`<br>`Scaleform::GFx::Value& root)` |
| 43 | own | `vfunc_43` | `0x141abe680` | `virtual void vfunc_43()` |
| 45 | own | `vfunc_45` | `0x141ac1fa0` | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, const CString&`<br>`strMethod, ASData* pArgs)` |
| 48 | own | `vfunc_48` | `0x141ac3fb0` | `virtual int vfunc_48()` |

### Vftable `0x142fdd288` · subobject +0x0 · 52 slots

COL `0x1432c73e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ac3aa0` | `UIRewardNotify::~UIRewardNotify` | - |
| 1 | `0x141abe240` | `UIRewardNotify::GetTypeName` | yes |
| 2 | `0x141abe290` | `UIRewardNotify::vfunc_2` | yes |
| 3 | `0x141abe2d0` | `UIRewardNotify::vfunc_3` | yes |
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
| 15 | `0x141abe740` | `UIRewardNotify::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141abe300` | `UIRewardNotify::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14131ec00` | `UIObject::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141abe4c0` | `UIRewardNotify::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x141abe8b0` | `UIRewardNotify::vfunc_28` | yes |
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
| 41 | `0x141ac2120` | `UIRewardNotify::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x141abe680` | `UIRewardNotify::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x141ac1fa0` | `UIRewardNotify::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141ac3fb0` | `UIRewardNotify::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fdd430` · subobject +0x18 · 1 slots

COL `0x1432c7480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:1993`

## UIRimLightDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142f5bd38` · source `src/ms2/client/ms2/uirimlightdialog.h:16` · status partial

RTTI `UIRimLightDialog` · TD `0x143a94a48` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // light angle, the shadow parameters and the subsurface-scattering colour. RTTI .?AVUIRimLightDialog@@, 0x178 bytes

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
| 0 | own | `~UIRimLightDialog` | `0x141709370` | `virtual`<br>`~UIRimLightDialog()` |
| 1 | own | `GetTypeName` | `0x1417093b0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141709400` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |

### Vftable `0x142f5bd38` · subobject +0x0 · 84 slots

COL `0x1432b2a80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417098e0` | `UIRimLightDialog::~UIRimLightDialog` | yes |
| 1 | `0x1417093b0` | `UIRimLightDialog::GetTypeName` | yes |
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
| 22 | `0x141709400` | `UIRimLightDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1417095d0` | `UIRimLightDialog::vfunc_28` | yes |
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
| 48 | `0x141709960` | `UIRimLightDialog::vfunc_48` | - |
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

### Vftable `0x142f5bfe0` · subobject +0x18 · 1 slots

COL `0x1432b2b20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2063`

## UIRouletteDialog

**class** · size 0x230 (pin) · bases `UIDialog` (source) · vftable `0x142fdd960` · source `src/ms2/client/ms2/uirewardnotify.h:103` · status partial

TD `0x143a94908` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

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
| - | `int` | `m_178` |  |
| +0x180 | `ATL::CAtlArray<`<br>`unsigned>` | `m_itemIds` | (ctor 0x140181d30) |
| +0x1a0 | `ATL::CAtlArray<`<br>`Unk_VipItemRank>` | `m_rarities` | (ctor 0x1408f75e0, the VIP<br>rank array instance) |
| +0x1c0 | `ATL::CAtlArray<int>` | `m_counts` |  |
| +0x1e0 | `unsigned` | `m_1e0` |  |
| +0x1e8 | `ATL::CAtlArray<`<br>`CString>` | `m_binds` | bind ids of the slot icons |
| +0x208 | `ATL::CAtlArray<`<br>`Unk_RouletteSpin>` | `m_spins` |  |
| +0x228 | `int` | `m_spinIndex` |  |
| +0x22c | `int` | `m_hSound` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIRouletteDialog` | `0x141ac4a90` | `virtual`<br>`~UIRouletteDialog()` |
| 1 | own | `GetTypeName` | `0x141ac4bd0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141ac4eb0` | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | `0x141ac4e90` | `virtual void vfunc_15()` |
| 20 | own | `OnLoadInit` | `0x141ac4d40` | `virtual void OnLoadInit(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141ac4ec0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x141ac4d70` | `virtual void vfunc_43()` |
| 48 | own | `vfunc_48` | `0x141ac6ad0` | `virtual int vfunc_48()` |
| 49 | own | `vfunc_49` | `0x141ac5540` | `virtual void vfunc_49(`<br>`Scaleform::GFx::`<br>`Value* pRetVal, ASData*`<br>`pArgs)` |
| 65 | own | `vfunc_65` | `0x141ac4c20` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141ac4c50` | `virtual void vfunc_67()` |

### Vftable `0x142fdd960` · subobject +0x0 · 84 slots

COL `0x1432c7670` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ac6920` | `UIRouletteDialog::~UIRouletteDialog` | yes |
| 1 | `0x141ac4bd0` | `UIRouletteDialog::GetTypeName` | yes |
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
| 13 | `0x141ac4eb0` | `UIRouletteDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141ac4e90` | `UIRouletteDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141ac4d40` | `UIRouletteDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141ac4ec0` | `UIRouletteDialog::vfunc_28` | yes |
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
| 43 | `0x141ac4d70` | `UIRouletteDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141ac6ad0` | `UIRouletteDialog::vfunc_48` | yes |
| 49 | `0x141ac5540` | `UIRouletteDialog::vfunc_49` | yes |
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
| 65 | `0x141ac4c20` | `UIRouletteDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141ac4c50` | `UIRouletteDialog::vfunc_67` | yes |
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

### Vftable `0x142fddc08` · subobject +0x18 · 1 slots

COL `0x1432c7710` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2102`

## UIRpsEventDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e58e90` · source `src/ms2/client/ms2/uirpseventdialog.h:9` · status partial

TD `0x143a74618` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `bool` | `m_178` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIRpsEventDialog` | - | `virtual ~UIRpsEventDialog()` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName(`<br>`)` |
| 2 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete(`<br>`)` |
| 3 | own | `OnMessage` | - | `virtual int OnMessage(`<br>`UISwfEntity*, UIMsg*)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char*, const Scaleform::GFx:`<br>`:Value*, unsigned int)` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*,`<br>`const CString&, ASData*)` |
| 48 | own | `vfunc_48` | - | `virtual int vfunc_48()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 71 | own | `vfunc_71` | - | `virtual int vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |

### Vftable `0x142e58e90` · subobject +0x0 · 84 slots

COL `0x14327ad60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e84a20` | `UIRpsEventDialog::~UIRpsEventDialog` | yes |
| 1 | `0x140e82520` | `UIRpsEventDialog::GetTypeName` | yes |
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
| 22 | `0x140e82740` | `UIRpsEventDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e82a30` | `UIRpsEventDialog::vfunc_28` | yes |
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
| 45 | `0x140e82920` | `UIRpsEventDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e84a60` | `UIRpsEventDialog::vfunc_48` | yes |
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
| 67 | `0x140e825a0` | `UIRpsEventDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x140e82e40` | `UIRpsEventDialog::vfunc_71` | yes |
| 72 | `0x140e82570` | `UIRpsEventDialog::vfunc_72` | yes |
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

### Vftable `0x142e59138` · subobject +0x18 · 1 slots

COL `0x14327ae00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e83010` | `UIRpsEventDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2283`

## UISceneEntity

**class** · size 0xa8 (pin) · bases `UISwfEntity` (source) · vftable `0x143116158` · source `src/ms2/client/ms2/uiscenegame.h:26` · status partial

TD `0x143a7b760` · 2 RTTI vftables, 66 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad68[4]` |  |
| +0x6c | `int` | `m_6c` | the scene entity id |
| - | `char` | `m_pad70[8]` |  |
| +0x78 | `Unk_GsSceneList` | `m_78` | the child scenes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneEntity` | `0x1422e7850` | `virtual ~UISceneEntity()` |
| 20 | own | `OnLoadInit` | - | `virtual void OnLoadInit()` |
| 28 | own | `vfunc_28` | `0x1422e8470` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41(`<br>`const Scaleform::GFx::`<br>`Value& root)` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 47 | own | `vfunc_47` | - | `virtual bool vfunc_47()` |
| 48 | own | `vfunc_48` | `0x1422e7b20` | `virtual void vfunc_48(int`<br>`n)` |
| 49 | own | `vfunc_49` | `0x1422e7bd0` | `virtual void vfunc_49(int`<br>`n)` |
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
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60(`<br>`MS2Ptr<AScript>`<br>`spBackground)` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual int vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual int vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |

### Vftable `0x143116158` · subobject +0x0 · 65 slots

COL `0x1432d0aa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e87a0` | `UISceneEntity::~UISceneEntity` | yes |
| 1 | `0x1422e78d0` | `UISceneEntity::GetTypeName` | - |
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
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422e8470` | `UISceneEntity::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x1422e7b20` | `UISceneEntity::vfunc_48` | yes |
| 49 | `0x1422e7bd0` | `UISceneEntity::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |

### Vftable `0x143116368` · subobject +0x18 · 1 slots

COL `0x1432d0ac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/ms2.cpp:434`, `src/ms2/client/ms2/mypc.cpp:3346`, `src/ms2/client/ms2/scenestategame.cpp:745`, `src/ms2/client/ms2/uimessagebox.cpp:223`, `src/ms2/client/ms2/uiscenegamecinematicplay.h:18`, `src/ms2/client/ms2/uiscenelobbyselect.h:18`, `src/ms2/client/ms2/uiscenelogin.h:20`, `src/ms2/client/ms2/uiscenemodeselect.h:15`

## UISceneGame

**class** · size 0xa8 (pin) · bases `UISceneEntity` (source) · vftable `0x142fddd80` · source `src/ms2/client/ms2/uiscenegame.h:67` · status partial

TD `0x143a9c658` · 2 RTTI vftables, 66 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneGame` | `0x141ac7310` | `virtual ~UISceneGame()` |
| 1 | own | `GetTypeName` | `0x141ac7350` | `virtual CString GetTypeName(`<br>`)` |
| 13 | own | `vfunc_13` | `0x141ac7650` | `virtual int vfunc_13()` |
| 14 | own | `vfunc_14` | `0x141ac7830` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x141ac7620` | `virtual void vfunc_15()` |
| 48 | own | `vfunc_48` | `0x141ac73a0` | `virtual void vfunc_48(int n)` |
| 49 | own | `vfunc_49` | `0x141ac74f0` | `virtual void vfunc_49(int n)` |
| 55 | own | `vfunc_55` | `0x141ac78a0` | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | `0x141ac78f0` | `virtual void vfunc_56()` |

### Vftable `0x142fddd80` · subobject +0x0 · 65 slots

COL `0x1432c77b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ac7a30` | `UISceneGame::~UISceneGame` | yes |
| 1 | `0x141ac7350` | `UISceneGame::GetTypeName` | yes |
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
| 13 | `0x141ac7650` | `UISceneGame::vfunc_13` | yes |
| 14 | `0x141ac7830` | `UISceneGame::vfunc_14` | yes |
| 15 | `0x141ac7620` | `UISceneGame::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422e8470` | `UISceneEntity::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141ac73a0` | `UISceneGame::vfunc_48` | yes |
| 49 | `0x141ac74f0` | `UISceneGame::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x141ac78a0` | `UISceneGame::vfunc_55` | yes |
| 56 | `0x141ac78f0` | `UISceneGame::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |

### Vftable `0x142fddf90` · subobject +0x18 · 1 slots

COL `0x1432c7850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/ms2.cpp:439`

## UISceneGameBeautyShop

**class** · size 0xc0 (pin) · bases `UISceneEntity` (source) · vftable `0x142fde148` · source `src/ms2/client/ms2/uiscenegame.h:83` · status partial

TD `0x143a7d008` · 2 RTTI vftables, 66 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xa8 | `int` | `m_a8` |  |
| +0xac | `int` | `m_ac` | the open dialog (UI id) |
| +0xb0 | `int` | `m_b0` | npc object id |
| +0xb4 | `unsigned int` | `m_b4` | npc object id |
| +0xb8 | `CString` | `m_b8` | cube id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneGameBeautyShop` | `0x141ac7f60` | `virtual`<br>`~UISceneGameBeautyShop(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141ac7fc0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141ac8340` | `virtual int`<br>`vfunc_13()` |
| 28 | own | `vfunc_28` | `0x141ac8370` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 48 | own | `vfunc_48` | `0x141ac8010` | `virtual void`<br>`vfunc_48(int n)` |
| 49 | own | `vfunc_49` | `0x141ac8130` | `virtual void`<br>`vfunc_49(int n)` |
| 50 | own | `vfunc_50` | `0x141ac8290` | `virtual void`<br>`vfunc_50()` |
| 52 | own | `vfunc_52` | `0x141ac8310` | `virtual void`<br>`vfunc_52()` |
| 0 | IMessageListener | `OnMessage` | `0x141ac84a0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fde148` · subobject +0x0 · 65 slots

COL `0x1432c7878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ac92d0` | `UISceneGameBeautyShop::`<br>`~UISceneGameBeautyShop` | yes |
| 1 | `0x141ac7fc0` | `UISceneGameBeautyShop::GetTypeName` | yes |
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
| 13 | `0x141ac8340` | `UISceneGameBeautyShop::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x141ac8370` | `UISceneGameBeautyShop::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141ac8010` | `UISceneGameBeautyShop::vfunc_48` | yes |
| 49 | `0x141ac8130` | `UISceneGameBeautyShop::vfunc_49` | yes |
| 50 | `0x141ac8290` | `UISceneGameBeautyShop::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x141ac8310` | `UISceneGameBeautyShop::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |

### Vftable `0x142fde358` · subobject +0x18 · 1 slots

COL `0x1432c7910` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ac84a0` | `UISceneGameBeautyShop::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:3347`, `src/ms2/client/ms2/scenestategame.cpp:746`, `src/ms2/client/ms2/uibeautyshopdevdialog.cpp:73`, `src/ms2/client/ms2/uibeautyshopdialog.cpp:155`, `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:116`, `src/ms2/client/ms2/uiitemcoloringdialog.cpp:84`, `src/ms2/client/ms2/uiitemeditdialog.cpp:59`

## UISceneGameCinematicCutScene

**class** · size 0xa8 (pin) · bases `UISceneEntity` (source) · vftable `0x142fde410` · source `src/ms2/client/ms2/uiscenegame.h:117` · status partial

TD `0x143a9c680` · 2 RTTI vftables, 67 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneGameCinematicCutScene` | `0x141ac9480` | `virtual`<br>`~UISceneGameCinematicCutScene(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141ac94c0` | `virtual CString`<br>`GetTypeName()` |
| 28 | own | `vfunc_28` | `0x141ac9720` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 47 | own | `vfunc_47` | `0x141ac9510` | `virtual bool vfunc_47(`<br>`)` |
| 48 | own | `vfunc_48` | `0x141ac9520` | `virtual void vfunc_48(`<br>`int n)` |
| 49 | own | `vfunc_49` | `0x141ac9620` | `virtual void vfunc_49(`<br>`int n)` |
| 52 | own | `vfunc_52` | `0x141ac9700` | `virtual void vfunc_52(`<br>`)` |
| 54 | own | `vfunc_54` | `0x141ac96d0` | `virtual void vfunc_54(`<br>`)` |
| 65 | own | `vfunc_65` | `0x141ac97b0` | `virtual int vfunc_65(`<br>`)` |

### Vftable `0x142fde410` · subobject +0x0 · 66 slots

COL `0x1432c7938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ac9770` | `UISceneGameCinematicCutScene::`<br>`~UISceneGameCinematicCutScene` | yes |
| 1 | `0x141ac94c0` | `UISceneGameCinematicCutScene::GetTypeName` | yes |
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
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x141ac9720` | `UISceneGameCinematicCutScene::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x141ac9510` | `UISceneGameCinematicCutScene::vfunc_47` | yes |
| 48 | `0x141ac9520` | `UISceneGameCinematicCutScene::vfunc_48` | yes |
| 49 | `0x141ac9620` | `UISceneGameCinematicCutScene::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x141ac9700` | `UISceneGameCinematicCutScene::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x141ac96d0` | `UISceneGameCinematicCutScene::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |
| 65 | `0x141ac97b0` | `UISceneGameCinematicCutScene::vfunc_65` | yes |

### Vftable `0x142fde628` · subobject +0x18 · 1 slots

COL `0x1432c79d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UISceneGameCinematicPlay

**class** · size 0xa8 (pin) · bases `UISceneEntity` (source) · vftable `0x142e59230` · source `src/ms2/client/ms2/uiscenegamecinematicplay.h:55` · status partial

RTTI `UISceneGameCinematicPlay` · TD `0x143a7b908` · 2 RTTI vftables, 67 slots · flags: no-fields, rtti-vftables

> // UISceneGameCinematicPlay ("SceneGameCinematicPlay", UI type 0x4e59, RTTI .?AVUISceneGameCinematicPlay@@, 0xa8 bytes):

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneGameCinematicPlay` | `0x140e84d20` | `virtual`<br>`~UISceneGameCinematicPlay(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e84d60` | `virtual CString`<br>`GetTypeName()` |
| 28 | own | `vfunc_28` | `0x140e84ef0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 47 | own | `vfunc_47` | `0x140e84db0` | `virtual bool vfunc_47(`<br>`)` |
| 48 | own | `vfunc_48` | `0x140e84dc0` | `virtual void vfunc_48(`<br>`int n)` |
| 49 | own | `vfunc_49` | `0x140e84e30` | `virtual void vfunc_49(`<br>`int n)` |
| 52 | own | `vfunc_52` | `0x140e84ed0` | `virtual void vfunc_52(`<br>`)` |
| 54 | own | `vfunc_54` | `0x140e84ea0` | `virtual void vfunc_54(`<br>`)` |

### Vftable `0x142e59230` · subobject +0x0 · 66 slots

COL `0x14327af28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e84f40` | `UISceneGameCinematicPlay::`<br>`~UISceneGameCinematicPlay` | yes |
| 1 | `0x140e84d60` | `UISceneGameCinematicPlay::GetTypeName` | yes |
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
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140e84ef0` | `UISceneGameCinematicPlay::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x140e84db0` | `UISceneGameCinematicPlay::vfunc_47` | yes |
| 48 | `0x140e84dc0` | `UISceneGameCinematicPlay::vfunc_48` | yes |
| 49 | `0x140e84e30` | `UISceneGameCinematicPlay::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x140e84ed0` | `UISceneGameCinematicPlay::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x140e84ea0` | `UISceneGameCinematicPlay::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |
| 65 | `0x140e84f80` | `UISceneGameCinematicPlay::vfunc_65` | - |

### Vftable `0x142e59448` · subobject +0x18 · 1 slots

COL `0x14327b028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiscenegame.h:204`

## UISceneGameCinematicTalk

**class** · size 0xb8 (pin) · bases `UISceneEntity` (source) · vftable `0x142fde660` · source `src/ms2/client/ms2/uiscenegame.h:133` · status partial

TD `0x143a9c6b8` · 2 RTTI vftables, 67 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xa8 | `int` | `m_a8` |  |
| +0xac | `int` | `m_ac` |  |
| +0xb0 | `float` | `m_b0` |  |
| +0xb4 | `int` | `m_b4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneGameCinematicTalk` | `0x141ac9810` | `virtual`<br>`~UISceneGameCinematicTalk(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141ac9850` | `virtual CString`<br>`GetTypeName()` |
| 28 | own | `vfunc_28` | `0x141ac9ab0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x141ac98a0` | `virtual void vfunc_48(`<br>`int n)` |
| 49 | own | `vfunc_49` | `0x141ac99b0` | `virtual void vfunc_49(`<br>`int n)` |
| 52 | own | `vfunc_52` | `0x141ac9a90` | `virtual void vfunc_52(`<br>`)` |
| 65 | own | `vfunc_65` | `0x141ac9c00` | `virtual int vfunc_65(`<br>`)` |

### Vftable `0x142fde660` · subobject +0x0 · 66 slots

COL `0x1432c79f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ac9bc0` | `UISceneGameCinematicTalk::`<br>`~UISceneGameCinematicTalk` | yes |
| 1 | `0x141ac9850` | `UISceneGameCinematicTalk::GetTypeName` | yes |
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
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x141ac9ab0` | `UISceneGameCinematicTalk::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141ac98a0` | `UISceneGameCinematicTalk::vfunc_48` | yes |
| 49 | `0x141ac99b0` | `UISceneGameCinematicTalk::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x141ac9a90` | `UISceneGameCinematicTalk::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |
| 65 | `0x141ac9c00` | `UISceneGameCinematicTalk::vfunc_65` | yes |

### Vftable `0x142fde878` · subobject +0x18 · 1 slots

COL `0x1432c7a90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UISceneGamePlay

**class** · size 0xd0 (pin) · bases `UISceneEntity` (source) · vftable `0x142fdec80` · source `src/ms2/client/ms2/uiscenegame.h:156` · status partial

TD `0x143a9c780` · 2 RTTI vftables, 66 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xa8 | `ATL::CAtlArray<Unk_GsUiId>` | `m_a8` | (0x20) |
| +0xc8 | `int` | `m_c8` |  |
| +0xcc | `int` | `m_cc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneGamePlay` | `0x141ac9e80` | `virtual ~UISceneGamePlay(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141ac9ed0` | `virtual CString`<br>`GetTypeName()` |
| 11 | own | `vfunc_11` | `0x141aca1a0` | `virtual void vfunc_11()` |
| 13 | own | `vfunc_13` | `0x141aca270` | `virtual int vfunc_13()` |
| 14 | own | `vfunc_14` | `0x141aca2b0` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x141aca3b0` | `virtual void vfunc_15()` |
| 34 | own | `vfunc_34` | `0x141aca480` | `virtual void vfunc_34(`<br>`void* p, float x, float y)` |
| 48 | own | `vfunc_48` | `0x141ac9f20` | `virtual void vfunc_48(`<br>`int n)` |
| 49 | own | `vfunc_49` | `0x141aca0d0` | `virtual void vfunc_49(`<br>`int n)` |
| 55 | own | `vfunc_55` | `0x141aca4e0` | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | `0x141aca500` | `virtual void vfunc_56()` |
| 58 | own | `vfunc_58` | `0x141aca570` | `virtual void vfunc_58()` |

### Vftable `0x142fdec80` · subobject +0x0 · 65 slots

COL `0x1432c7ab8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141accb10` | `UISceneGamePlay::~UISceneGamePlay` | yes |
| 1 | `0x141ac9ed0` | `UISceneGamePlay::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x141aca1a0` | `UISceneGamePlay::vfunc_11` | yes |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141aca270` | `UISceneGamePlay::vfunc_13` | yes |
| 14 | `0x141aca2b0` | `UISceneGamePlay::vfunc_14` | yes |
| 15 | `0x141aca3b0` | `UISceneGamePlay::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422e8470` | `UISceneEntity::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x1422dc7b0` | `UISwfEntity::vfunc_32` | - |
| 33 | `0x1422dc7d0` | `UISwfEntity::vfunc_33` | - |
| 34 | `0x141aca480` | `UISceneGamePlay::vfunc_34` | yes |
| 35 | `0x1422dc810` | `UISwfEntity::vfunc_35` | - |
| 36 | `0x1422dc830` | `UISwfEntity::vfunc_36` | - |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x1422dc870` | `UISwfEntity::vfunc_38` | - |
| 39 | `0x1422dc890` | `UISwfEntity::vfunc_39` | - |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141ac9f20` | `UISceneGamePlay::vfunc_48` | yes |
| 49 | `0x141aca0d0` | `UISceneGamePlay::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x141aca4e0` | `UISceneGamePlay::vfunc_55` | yes |
| 56 | `0x141aca500` | `UISceneGamePlay::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x141aca570` | `UISceneGamePlay::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |

### Vftable `0x142fdee90` · subobject +0x18 · 1 slots

COL `0x1432c7b50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UISceneGameScreenShot

**class** · size 0xd8 (pin) · bases `UISceneEntity` (source) · vftable `0x142fdef88` · source `src/ms2/client/ms2/uiscenegame.h:185` · status partial

TD `0x143a9c7d8` · 2 RTTI vftables, 66 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xa8 | `ATL::CAtlList<egf::EntityID>` | `m_a8` | the hidden entities (0x30) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141acd230` | `virtual CString GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141acd750` | `virtual int vfunc_13()` |
| 28 | own | `vfunc_28` | `0x141acd7d0` | `virtual int vfunc_28(const`<br>`char* szMethod, const Scaleform:`<br>`:GFx::Value* pArgs, unsigned`<br>`int nArgs)` |
| 47 | own | `vfunc_47` | `0x141acd280` | `virtual bool vfunc_47()` |
| 48 | own | `vfunc_48` | `0x141acd290` | `virtual void vfunc_48(int n)` |
| 49 | own | `vfunc_49` | `0x141acd5e0` | `virtual void vfunc_49(int n)` |
| 57 | own | `vfunc_57` | `0x141acd730` | `virtual void vfunc_57()` |

### Vftable `0x142fdef88` · subobject +0x0 · 65 slots

COL `0x1432c7c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141acd850` | `UISceneGameScreenShot::`<br>`~UISceneGameScreenShot` | - |
| 1 | `0x141acd230` | `UISceneGameScreenShot::GetTypeName` | yes |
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
| 13 | `0x141acd750` | `UISceneGameScreenShot::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x141acd7d0` | `UISceneGameScreenShot::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x141acd280` | `UISceneGameScreenShot::vfunc_47` | yes |
| 48 | `0x141acd290` | `UISceneGameScreenShot::vfunc_48` | yes |
| 49 | `0x141acd5e0` | `UISceneGameScreenShot::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x141acd730` | `UISceneGameScreenShot::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |

### Vftable `0x142fdf198` · subobject +0x18 · 1 slots

COL `0x1432c7d20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UISceneLobby

**class** · size 0xa8 (pin) · bases `UISceneEntity` (source) · vftable `0x142fdf278` · source `src/ms2/client/ms2/uiscenelobbyselect.h:58` · status partial

TD `0x143a9c808` · 2 RTTI vftables, 66 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneLobby` | `0x141acda60` | `virtual ~UISceneLobby()` |
| 1 | own | `GetTypeName` | `0x141acdaa0` | `virtual CString GetTypeName(`<br>`)` |
| 13 | own | `vfunc_13` | `0x141acdc70` | `virtual int vfunc_13()` |
| 14 | own | `vfunc_14` | `0x141acde00` | `virtual int vfunc_14()` |
| 28 | own | `vfunc_28` | `0x141acde60` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x141acdaf0` | `virtual void vfunc_48(int n)` |
| 49 | own | `vfunc_49` | `0x141acdc20` | `virtual void vfunc_49(int n)` |

### Vftable `0x142fdf278` · subobject +0x0 · 65 slots

COL `0x1432c7d48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141acdf10` | `UISceneLobby::~UISceneLobby` | yes |
| 1 | `0x141acdaa0` | `UISceneLobby::GetTypeName` | yes |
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
| 13 | `0x141acdc70` | `UISceneLobby::vfunc_13` | yes |
| 14 | `0x141acde00` | `UISceneLobby::vfunc_14` | yes |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x141acde60` | `UISceneLobby::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141acdaf0` | `UISceneLobby::vfunc_48` | yes |
| 49 | `0x141acdc20` | `UISceneLobby::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |

### Vftable `0x142fdf488` · subobject +0x18 · 1 slots

COL `0x1432c7de0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/ms2.cpp:438`

## UISceneLobbyCreate

**class** · size 0xa8 (pin) · bases `UISceneEntity` (source) · vftable `0x142fdf4c0` · source `src/ms2/client/ms2/uiscenelobbyselect.h:72` · status partial

TD `0x143a9c830` · 2 RTTI vftables, 66 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneLobbyCreate` | `0x141acdfa0` | `virtual`<br>`~UISceneLobbyCreate()` |
| 1 | own | `GetTypeName` | `0x141acdfe0` | `virtual CString`<br>`GetTypeName()` |
| 12 | own | `vfunc_12` | `0x141ace1b0` | `virtual void vfunc_12(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x141ace030` | `virtual void`<br>`OnLoadComplete()` |
| 48 | own | `vfunc_48` | `0x141ace0b0` | `virtual void vfunc_48(`<br>`int n)` |
| 49 | own | `vfunc_49` | `0x141ace0e0` | `virtual void vfunc_49(`<br>`int n)` |

### Vftable `0x142fdf4c0` · subobject +0x0 · 65 slots

COL `0x1432c7e08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ace210` | `UISceneLobbyCreate::~UISceneLobbyCreate` | yes |
| 1 | `0x141acdfe0` | `UISceneLobbyCreate::GetTypeName` | yes |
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
| 12 | `0x141ace1b0` | `UISceneLobbyCreate::vfunc_12` | yes |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141ace030` | `UISceneLobbyCreate::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422e8470` | `UISceneEntity::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141ace0b0` | `UISceneLobbyCreate::vfunc_48` | yes |
| 49 | `0x141ace0e0` | `UISceneLobbyCreate::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |

### Vftable `0x142fdf6d0` · subobject +0x18 · 1 slots

COL `0x1432c7ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UISceneLobbySelect

**class** · size 0xb0 (pin) · bases `UISceneEntity` (source) · vftable `0x142fdf868` · source `src/ms2/client/ms2/uiscenelobbyselect.h:86` · status partial

TD `0x143a9c860` · 2 RTTI vftables, 66 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xa8 | `Unk_LsCharSelect*` | `m_a8` | the character select dialog |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneLobbySelect` | `0x141ace2b0` | `virtual`<br>`~UISceneLobbySelect()` |
| 1 | own | `GetTypeName` | `0x141ace2f0` | `virtual CString`<br>`GetTypeName()` |
| 12 | own | `vfunc_12` | `0x141ace4d0` | `virtual void vfunc_12(`<br>`)` |
| 20 | own | `OnLoadInit` | `0x141ace520` | `virtual void`<br>`OnLoadInit()` |
| 48 | own | `vfunc_48` | `0x141ace340` | `virtual void vfunc_48(`<br>`int n)` |
| 49 | own | `vfunc_49` | `0x141ace370` | `virtual void vfunc_49(`<br>`int n)` |
| 57 | own | `vfunc_57` | `0x141ace600` | `virtual void vfunc_57(`<br>`)` |
| 58 | own | `vfunc_58` | `0x141ace470` | `virtual void vfunc_58(`<br>`)` |
| 62 | own | `vfunc_62` | `0x141ace620` | `virtual int vfunc_62(`<br>`)` |
| 63 | own | `vfunc_63` | `0x141ace670` | `virtual int vfunc_63(`<br>`)` |
| 64 | own | `vfunc_64` | `0x141ace6c0` | `virtual void vfunc_64(`<br>`)` |

### Vftable `0x142fdf868` · subobject +0x0 · 65 slots

COL `0x1432c7ec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ace6f0` | `UISceneLobbySelect::~UISceneLobbySelect` | yes |
| 1 | `0x141ace2f0` | `UISceneLobbySelect::GetTypeName` | yes |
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
| 12 | `0x141ace4d0` | `UISceneLobbySelect::vfunc_12` | yes |
| 13 | `0x1422dc500` | `UISwfEntity::vfunc_13` | - |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141ace520` | `UISceneLobbySelect::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422e8470` | `UISceneEntity::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141ace340` | `UISceneLobbySelect::vfunc_48` | yes |
| 49 | `0x141ace370` | `UISceneLobbySelect::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x141ace600` | `UISceneLobbySelect::vfunc_57` | yes |
| 58 | `0x141ace470` | `UISceneLobbySelect::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x141ace620` | `UISceneLobbySelect::vfunc_62` | yes |
| 63 | `0x141ace670` | `UISceneLobbySelect::vfunc_63` | yes |
| 64 | `0x141ace6c0` | `UISceneLobbySelect::vfunc_64` | yes |

### Vftable `0x142fdfa78` · subobject +0x18 · 1 slots

COL `0x1432c7f60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UISceneLobbyServer

**class** · size 0xa8 (pin) · bases `UISceneEntity` (source) · vftable `0x142fdfb28` · source `src/ms2/client/ms2/uiscenelobbyselect.h:108` · status partial

TD `0x143a99f20` · 2 RTTI vftables, 66 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneLobbyServer` | `0x141ace780` | `virtual`<br>`~UISceneLobbyServer()` |
| 1 | own | `GetTypeName` | `0x141ace7c0` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x141ace8b0` | `virtual void`<br>`OnLoadInit()` |
| 48 | own | `vfunc_48` | `0x141ace810` | `virtual void vfunc_48(`<br>`int n)` |
| 49 | own | `vfunc_49` | `0x141ace840` | `virtual void vfunc_49(`<br>`int n)` |
| 55 | own | `vfunc_55` | `0x141ace970` | `virtual void vfunc_55(`<br>`)` |
| 60 | own | `vfunc_60` | `0x141ace900` | `virtual void vfunc_60(`<br>`MS2Ptr<AScript>`<br>`spBackground)` |
| 64 | own | `vfunc_64` | `0x141ace9a0` | `virtual void vfunc_64(`<br>`)` |

### Vftable `0x142fdfb28` · subobject +0x0 · 65 slots

COL `0x1432c7f88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141acea70` | `UISceneLobbyServer::~UISceneLobbyServer` | yes |
| 1 | `0x141ace7c0` | `UISceneLobbyServer::GetTypeName` | yes |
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
| 20 | `0x141ace8b0` | `UISceneLobbyServer::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1422dc630` | `UISwfEntity::OnLoadComplete` | - |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422e8470` | `UISceneEntity::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141ace810` | `UISceneLobbyServer::vfunc_48` | yes |
| 49 | `0x141ace840` | `UISceneLobbyServer::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x141ace970` | `UISceneLobbyServer::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x141ace900` | `UISceneLobbyServer::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x141ace9a0` | `UISceneLobbyServer::vfunc_64` | yes |

### Vftable `0x142fdfd38` · subobject +0x18 · 1 slots

COL `0x1432c8020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

## UISceneLogin

**class** · size 0xf8 (pin) · bases `UISceneEntity` (source) · vftable `0x142fe0180` · source `src/ms2/client/ms2/uiscenelogin.h:57` · status partial

RTTI `UISceneLogin` · TD `0x143a7b788` · 2 RTTI vftables, 66 slots · flags: offsets-incomplete, rtti-vftables

> // UISceneLogin ("SceneLogin", RTTI .?AVUISceneLogin@@, 0xf8 bytes, scene id 0x6200009): the login screen scene. It

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xa8 | `int` | `m_nTitleDone` |  |
| +0xac | `int` | `m_nShown` |  |
| +0xb0 | `int` | `m_nExitFlag` |  |
| +0xb4 | `int` | `m_nProgressDirty` |  |
| +0xb8 | `unsigned int` | `m_nProgress` | preload bits \| 0x4000<br>title done \| 0x8000 |
| +0xbc | `int` | `m_nPad` |  |
| +0xc0 | `CLockCriticalSection` | `m_lock` |  |
| +0xf0 | `unsigned char` | `m_bPending` |  |
| - | `char` | `m_padF1[7]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneLogin` | `0x141acec20` | `virtual ~UISceneLogin()` |
| 1 | own | `GetTypeName` | `0x141acec90` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141acf000` | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | `0x141aceef0` | `virtual void vfunc_15()` |
| 22 | own | `OnLoadComplete` | `0x141acf1f0` | `virtual void OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141acf2f0` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x141acece0` | `virtual void vfunc_48(int`<br>`n)` |
| 49 | own | `vfunc_49` | `0x141acee00` | `virtual void vfunc_49(int`<br>`n)` |
| 55 | own | `vfunc_55` | `0x141aceec0` | `virtual void vfunc_55()` |
| 60 | own | `vfunc_60` | `0x141acf190` | `virtual void vfunc_60(`<br>`MS2Ptr<AScript>`<br>`spBackground)` |
| 61 | own | `vfunc_61` | `0x141acf0a0` | `virtual void vfunc_61(`<br>`MS2Ptr<AScript>`<br>`spBackground, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 64 | own | `vfunc_64` | `0x141acf400` | `virtual void vfunc_64()` |

### Vftable `0x142fe0180` · subobject +0x0 · 65 slots

COL `0x1432c8048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ad02e0` | `UISceneLogin::~UISceneLogin` | yes |
| 1 | `0x141acec90` | `UISceneLogin::GetTypeName` | yes |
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
| 13 | `0x141acf000` | `UISceneLogin::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141aceef0` | `UISceneLogin::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141acf1f0` | `UISceneLogin::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x141acf2f0` | `UISceneLogin::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141acece0` | `UISceneLogin::vfunc_48` | yes |
| 49 | `0x141acee00` | `UISceneLogin::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x141aceec0` | `UISceneLogin::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x141acf190` | `UISceneLogin::vfunc_60` | yes |
| 61 | `0x141acf0a0` | `UISceneLogin::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x141acf400` | `UISceneLogin::vfunc_64` | yes |

### Vftable `0x142fe0390` · subobject +0x18 · 1 slots

COL `0x1432c80e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/ms2.cpp:437`, `src/ms2/client/ms2/uimessagebox.cpp:224`

## UISceneLogo

**class** · size 0xa8 (pin) · bases `UISceneEntity` (source) · vftable `0x142fe0430` · source `src/ms2/client/ms2/uiscenelogo.h:12` · status partial

RTTI `UISceneLogo` · TD `0x143a9c958` · 2 RTTI vftables, 66 slots · flags: no-fields, rtti-vftables

> // UISceneLogo ("SceneLogo", RTTI .?AVUISceneLogo@@, 0xa8 bytes): the first scene (id 0x620000b): the logo / intro movie

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneLogo` | `0x141ad0440` | `virtual ~UISceneLogo()` |
| 1 | own | `GetTypeName` | `0x141ad0480` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141ad0510` | `virtual void OnLoadComplete(`<br>`)` |
| 48 | own | `vfunc_48` | `0x141ad04d0` | `virtual void vfunc_48(int`<br>`n)` |

### Vftable `0x142fe0430` · subobject +0x0 · 65 slots

COL `0x1432c8210` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ad0610` | `UISceneLogo::~UISceneLogo` | yes |
| 1 | `0x141ad0480` | `UISceneLogo::GetTypeName` | yes |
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
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141ad0510` | `UISceneLogo::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422e8470` | `UISceneEntity::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x141ad04d0` | `UISceneLogo::vfunc_48` | yes |
| 49 | `0x1422e7bd0` | `UISceneEntity::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x1422e8010` | `UISceneEntity::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |

### Vftable `0x142fe0640` · subobject +0x18 · 1 slots

COL `0x1432c82a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/ms2.cpp:435`

## UISceneModeSelect

**class** · size 0xa8 (pin) · bases `UISceneEntity` (source) · vftable `0x142e59518` · source `src/ms2/client/ms2/uiscenemodeselect.h:52` · status partial

RTTI `UISceneModeSelect` · TD `0x143a7b960` · 2 RTTI vftables, 66 slots · flags: no-fields, rtti-vftables

> // UISceneModeSelect ("SceneModeSelect", RTTI .?AVUISceneModeSelect@@, 0xa8 bytes): the scene entity (id 0x6200085) shown

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UISceneEntity` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISceneModeSelect` | `0x140e84ff0` | `virtual`<br>`~UISceneModeSelect(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e85030` | `virtual CString`<br>`GetTypeName()` |
| 7 | own | `vfunc_7` | `0x140e85080` | `virtual CString`<br>`vfunc_7()` |
| 13 | own | `vfunc_13` | `0x140e851e0` | `virtual int`<br>`vfunc_13()` |
| 15 | own | `vfunc_15` | `0x140e851c0` | `virtual void`<br>`vfunc_15()` |
| 22 | own | `OnLoadComplete` | `0x140e85240` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140e85350` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 48 | own | `vfunc_48` | `0x140e850d0` | `virtual void`<br>`vfunc_48(int n)` |
| 49 | own | `vfunc_49` | `0x140e85150` | `virtual void`<br>`vfunc_49(int n)` |
| 55 | own | `vfunc_55` | `0x140e85190` | `virtual void`<br>`vfunc_55()` |
| 0 | IMessageListener | `OnMessage` | `0x140e85300` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e59518` · subobject +0x0 · 65 slots

COL `0x14327b050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e854c0` | `UISceneModeSelect::~UISceneModeSelect` | yes |
| 1 | `0x140e85030` | `UISceneModeSelect::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x140e85080` | `UISceneModeSelect::vfunc_7` | yes |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x140e851e0` | `UISceneModeSelect::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x140e851c0` | `UISceneModeSelect::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1422e7d90` | `UISceneEntity::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e85240` | `UISceneModeSelect::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1422dc6f0` | `UISwfEntity::vfunc_26` | - |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140e85350` | `UISceneModeSelect::vfunc_28` | yes |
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
| 41 | `0x1422e85b0` | `UISceneEntity::vfunc_41` | yes |
| 42 | `0x1422dc930` | `UISwfEntity::vfunc_42` | - |
| 43 | `0x1422e84c0` | `UISceneEntity::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1422dca20` | `UISwfEntity::vfunc_45` | - |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1422e7920` | `UISceneEntity::vfunc_47` | yes |
| 48 | `0x140e850d0` | `UISceneModeSelect::vfunc_48` | yes |
| 49 | `0x140e85150` | `UISceneModeSelect::vfunc_49` | yes |
| 50 | `0x1422e7cd0` | `UISceneEntity::vfunc_50` | yes |
| 51 | `0x1422e7d30` | `UISceneEntity::vfunc_51` | yes |
| 52 | `0x1422e7dd0` | `UISceneEntity::vfunc_52` | yes |
| 53 | `0x1422e7e90` | `UISceneEntity::vfunc_53` | yes |
| 54 | `0x1422e7f50` | `UISceneEntity::vfunc_54` | yes |
| 55 | `0x140e85190` | `UISceneModeSelect::vfunc_55` | yes |
| 56 | `0x1422e8110` | `UISceneEntity::vfunc_56` | yes |
| 57 | `0x1422e8210` | `UISceneEntity::vfunc_57` | yes |
| 58 | `0x1422e82d0` | `UISceneEntity::vfunc_58` | yes |
| 59 | `0x1422e8390` | `UISceneEntity::vfunc_59` | yes |
| 60 | `0x1422e8530` | `UISceneEntity::vfunc_60` | yes |
| 61 | `0x1422e8560` | `UISceneEntity::vfunc_61` | yes |
| 62 | `0x1422e8590` | `UISceneEntity::vfunc_62` | yes |
| 63 | `0x1422e85a0` | `UISceneEntity::vfunc_63` | yes |
| 64 | `0x140e84f90` | `UISceneEntity::vfunc_64` | yes |

### Vftable `0x142e59728` · subobject +0x18 · 1 slots

COL `0x14327b0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e85300` | `UISceneModeSelect::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/ms2.cpp:436`

## UIScoreDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142e76250` · source `src/ms2/client/ms2/uidarkstreamscoredialog.h:17` · status partial

RTTI `UIScoreDialog` · TD `0x143a7df18` · 2 RTTI vftables, 87 slots · flags: no-fields, rtti-vftables

> // uidarkstreamscoredialog.h - UIScoreDialog (RTTI .?AVUIScoreDialog@@, 0x178 bytes: an empty UIDialog subclass with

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
| 0 | own | `~UIScoreDialog` | `0x140f357e0` | `virtual ~UIScoreDialog()`<br>`= default` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84(int`<br>`nScore) = 0` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85() =`<br>`0` |

### Vftable `0x142e76250` · subobject +0x0 · 86 slots

COL `0x14327f748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f35840` | `UIScoreDialog::~UIScoreDialog` | yes |
| 1 | `0x1419234e0` | `UIDialog::GetTypeName` | yes |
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
| 84 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 85 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x142e76508` · subobject +0x18 · 1 slots

COL `0x14327f7e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

## UIScreenMask

**class** · size 0x70 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142fe0780` · source `src/ms2/client/ms2/uiscreenmask.h:15` · status partial

RTTI `UIScreenMask` · TD `0x143a9c980` · 2 RTTI vftables, 53 slots · flags: no-fields, rtti-vftables

> // UIScreenMask ("ScreenMask", UI type 0x4e55, RTTI .?AVUIScreenMask@@, 0x70 bytes): the full-screen mask the game

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIScreenMask` | `0x141ad06b0` | `virtual ~UIScreenMask()` |
| 1 | own | `GetTypeName` | `0x141ad06f0` | `virtual CString GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141ad0740` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x141ad0770` | `virtual void vfunc_3()` |
| 20 | own | `OnLoadInit` | `0x141ad0790` | `virtual void OnLoadInit()` |
| 41 | own | `vfunc_41` | `0x141ad0aa0` | `virtual void vfunc_41(const`<br>`Scaleform::GFx::Value&`<br>`root)` |
| 43 | own | `vfunc_43` | `0x141ad08c0` | `virtual void vfunc_43()` |

### Vftable `0x142fe0780` · subobject +0x0 · 52 slots

COL `0x1432c82d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ad0b10` | `UIScreenMask::~UIScreenMask` | yes |
| 1 | `0x141ad06f0` | `UIScreenMask::GetTypeName` | yes |
| 2 | `0x141ad0740` | `UIScreenMask::vfunc_2` | yes |
| 3 | `0x141ad0770` | `UIScreenMask::vfunc_3` | yes |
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
| 20 | `0x141ad0790` | `UIScreenMask::OnLoadInit` | yes |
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
| 41 | `0x141ad0aa0` | `UIScreenMask::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x141ad08c0` | `UIScreenMask::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141ad0b50` | `UIScreenMask::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fe0928` · subobject +0x18 · 1 slots

COL `0x1432c8370` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:1989`

## UISelectItemBoxDialog

**class** · size 0x278 (pin) · bases `UIDialog` (source) · vftable `0x142e89600` · source `src/ms2/client/ms2/uiselectitemboxdialog.h:64` · status partial

RTTI `UISelectItemBoxDialog` · TD `0x143a75890` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // UISelectItemBoxDialog ("SelectItemBoxDialog", UI type 0x4eff, RTTI .?AVUISelectItemBoxDialog@@, 0x278 bytes): the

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
| +0x178 | `unsigned __int64` | `m_uItemUid` |  |
| +0x180 | `MS2Ptr<Unk_SibButton>` | `m_okButton` |  |
| +0x190 | `MS2Ptr<Unk_SibList>` | `m_selectItemList` |  |
| +0x1a0 | `std::vector<MS2Ptr<`<br>`Unk_SibSlot> >` | `m_selectedSlots` | six "m_selectedSlot<n>" |
| +0x1b8 | `MS2Ptr<Unk_SibText>` | `m_selectedCount` |  |
| +0x1c8 | `MS2Ptr<Unk_SibText>` | `m_selectNotice` |  |
| +0x1d8 | `std::vector<`<br>`ItemDropResult>` | `m_rewards` | the box's reward<br>entries |
| +0x1f0 | `unsigned` | `m_nSelectCount` | how many the player may<br>take |
| +0x1f8 | `ItemSlotBinder` | `m_binder` | "SelectItemBoxDialog" |
| +0x238 | `ItemSlotBinder` | `m_binderSel` | "SelectItemBoxDialog_Sel" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISelectItemBoxDialog` | `0x140f99420` | `virtual`<br>`~UISelectItemBoxDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f99500` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f99550` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140f9a140` | `virtual void vfunc_26(`<br>`)` |

### Vftable `0x142e89600` · subobject +0x0 · 84 slots

COL `0x143282380` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f9b740` | `UISelectItemBoxDialog::`<br>`~UISelectItemBoxDialog` | yes |
| 1 | `0x140f99500` | `UISelectItemBoxDialog::GetTypeName` | yes |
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
| 22 | `0x140f99550` | `UISelectItemBoxDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140f9a140` | `UISelectItemBoxDialog::vfunc_26` | yes |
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
| 48 | `0x140f9b780` | `UISelectItemBoxDialog::vfunc_48` | - |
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

### Vftable `0x142e898a8` · subobject +0x18 · 1 slots

COL `0x143282420` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2203`

## UISelectSuperWorldChatDialog

**class** · size 0x230 (pin) · bases `UIDialog` (source) · vftable `0x142e5a7b0` · source `src/ms2/client/ms2/uisidepopuptalk.h:200` · status partial

TD `0x143a7bc28` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `MS2Ptr<ASButton>` | `m_okButton` |  |
| +0x188 | `MS2Ptr<ASButton>` | `m_closeButton` |  |
| +0x198 | `MS2Ptr<`<br>`ASMultiSelectTileCacheList>` | `m_list` | "m_selectItemList" |
| +0x1a8 | `ItemSlotBinder` | `m_binder` |  |
| +0x1e8 | `ATL::CAtlMap<unsigned,`<br>`unsigned>` | `m_slotItems` | list entry -> item id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UISelectSuperWorldChatDialog` | `0x140e8bde0` | `virtual`<br>`~UISelectSuperWorldChatDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e8be80` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e8bf40` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140e8bed0` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |

### Vftable `0x142e5a7b0` · subobject +0x0 · 84 slots

COL `0x14327b518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e8d3c0` | `UISelectSuperWorldChatDialog::`<br>`~UISelectSuperWorldChatDialog` | yes |
| 1 | `0x140e8be80` | `UISelectSuperWorldChatDialog::GetTypeName` | yes |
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
| 22 | `0x140e8bf40` | `UISelectSuperWorldChatDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140e8bed0` | `UISelectSuperWorldChatDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e8c720` | `UISelectSuperWorldChatDialog::vfunc_28` | yes |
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
| 48 | `0x140e8d400` | `UISelectSuperWorldChatDialog::vfunc_48` | - |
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

### Vftable `0x142e5aa58` · subobject +0x18 · 1 slots

COL `0x14327b5b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2278`

## UIServerEventDispatcher

**class** · size 0x28 (pin) · bases `TSingleton<UIServerEventDispatcher>` (source) · vftable `0x142ef0cc0` · source `src/ms2/client/ms2/uiservereventdispatcher.h:21` · status partial

RTTI `UIServerEventDispatcher` · TD `0x143a87d48` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // uiservereventdispatcher.h - UIServerEventDispatcher (RTTI .?AVUIServerEventDispatcher@@, 0x28 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIServerEventDispatcher>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<`<br>`UIServerEventListener*>` | `m_listeners` | the registered listeners |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIServerEventDispatcher` | `0x1413472b0` | `virtual`<br>`~UIServerEventDispatcher(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141347410` | `virtual void vfunc_1(`<br>`)` |

### Vftable `0x142ef0cc0` · subobject +0x0 · 2 slots

COL `0x143292cf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413475a0` | `UIServerEventDispatcher::`<br>`~UIServerEventDispatcher` | yes |
| 1 | `0x141347410` | `UIServerEventDispatcher::vfunc_1` | yes |

*Other unit-local views:* `src/ms2/placeholder/uiservereventdispatcher.h:10`

## UIServerEventListener

**class** · size 0x8 (scan) · vftable `0x142fca840` · source `src/ms2/client/ms2/uiservereventdispatcher.h:14` · status stub

TD `0x143a9b510` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

### Vftable `0x142fca840` · subobject +0x0 · 2 slots

COL `0x1432c4710` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a49330` | `UIServerEventListener::`<br>`~UIServerEventListener` | - |
| 1 | `0x141a4d920` | `UIServerEventListener::Notify` | - |

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

