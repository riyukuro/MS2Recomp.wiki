# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 48 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## UIMainPlayerInfo

**class** · size 0x240 (pin) · bases `UIBuiltInDialog`, `UIStatusEventListener`, `UIItemEventListener` (source) · vftable `0x142fc0400` · source `src/ms2/client/ms2/uimainplayerinfo.h:59` · status partial

RTTI `UIMainPlayerInfo` · TD `0x143a67c40` · 4 RTTI vftables, 152 slots · flags: rtti-vftables

> // UIMainPlayerInfo is the HUD panel of the local player (UI type 0x4e5f, RTTI .?AVUIMainPlayerInfo@@, 0x240 bytes): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIBuiltInDialog` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 7 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 8 | `UIItemEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x188 | `MS2Ptr<ASUIComponent>` | `m_playerInfo` | "m_playerInfo" |
| +0x198 | `MS2Ptr<`<br>`ASEffectManager>` | `m_effectManager` | "m_effectManager" |
| +0x1a8 | `ATL::CAtlMap<int,`<br>`MS2Ptr<Unk_AsBuff> >` | `m_pending` | buff id -> buff, kept<br>until the strip is<br>bound |
| +0x1f0 | `int` | `m_nHP[2]` | [0] current, [1] max |
| +0x1f8 | `int` | `m_nSP[2]` |  |
| +0x200 | `int` | `m_nEP[2]` |  |
| +0x208 | `CString` | `m_strSlotName` | "SlotInfo.skill" |
| +0x210 | `int` | `m_nLastTick` | last cooldown refresh<br>(ms) |
| +0x214 | `int` | `m_bInfinity` |  |
| +0x218 | `int` | `m_bSkillMinimize` | "skillMinimize" |
| +0x21c | `int` | `m_bCommonMinimize` | "commonMinimize" |
| +0x220 | `int` | `m_nSlotMode` | 1 = riding / hide and<br>seek slot mode |
| +0x224 | `unsigned int` | `m_nHideMask` | reasons to hide the<br>panel (0 = shown) |
| +0x228 | `Unk_MpRideePtr` | `m_ridee` |  |
| +0x238 | `efd::SmartPointer<`<br>`UIRenderView>` | `m_camera` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMainPlayerInfo` | `0x1419ee5d0` | `virtual`<br>`~UIMainPlayerInfo()` |
| 1 | own | `GetTypeName` | `0x1419eea30` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x1419ef930` | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | `0x1419ef820` | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | `0x1419efcb0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1419efce0` | `virtual bool vfunc_17()` |
| 20 | own | `OnLoadInit` | `0x1419eed40` | `virtual void OnLoadInit(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x1419ef110` | `virtual void`<br>`OnLoadComplete()` |
| 25 | own | `vfunc_25` | `0x1419efa60` | `virtual void vfunc_25(`<br>`void* p1, TPtr<`<br>`Unk_UISwfEntity_25> p2,`<br>`void* p3, void* p4)` |
| 26 | own | `vfunc_26` | `0x1419ef330` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x1419ef5f0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x1419ef370` | `virtual void vfunc_43()` |
| 53 | own | `vfunc_53` | `0x1419eeb20` | `virtual int vfunc_53(`<br>`void* pCfg)` |
| 54 | own | `vfunc_54` | `0x1419eeb80` | `virtual int vfunc_54(`<br>`void* pCfg)` |
| 65 | own | `vfunc_65` | `0x1419eebe0` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x1419eec10` | `virtual void vfunc_67()` |
| 1 | o178 | `vfunc_oa0_1` | `0x1419eead0` | `virtual int vfunc_oa0_1(`<br>`)` |
| 3 | o178 | `vfunc_oa0_3` | `0x1419efec0` | `virtual void vfunc_oa0_3(`<br>`int nCur, int nMax)` |
| 4 | o178 | `vfunc_oa0_4` | `0x1419effe0` | `virtual void vfunc_oa0_4(`<br>`int nCur, int nMax)` |
| 5 | o178 | `vfunc_oa0_5` | `0x1419f00d0` | `virtual void vfunc_oa0_5(`<br>`int nCur, int nMax)` |
| 7 | o178 | `vfunc_oa0_7` | `0x1419efd30` | `virtual void vfunc_oa0_7(`<br>`int nJob, CStringW s)` |
| 8 | o178 | `vfunc_oa0_8` | `0x1419efe00` | `virtual void vfunc_oa0_8(`<br>`CStringW s)` |
| 9 | o178 | `vfunc_oa0_9` | `0x1419efe50` | `virtual void vfunc_oa0_9(`<br>`unsigned short nLevel)` |
| 20 | o178 | `vfunc_oa0_20` | `0x1419f0460` | `virtual void`<br>`vfunc_oa0_20(int`<br>`bRiding)` |
| 24 | o178 | `vfunc_oa0_24` | `0x1419f01f0` | `virtual void`<br>`vfunc_oa0_24(int n)` |
| 25 | o178 | `vfunc_oa0_25` | `0x1419f0280` | `virtual void`<br>`vfunc_oa0_25(void* p)` |
| 26 | o178 | `vfunc_oa0_26` | `0x1419f0320` | `virtual void`<br>`vfunc_oa0_26(void* p)` |
| 27 | o178 | `vfunc_oa0_27` | `0x1419f03c0` | `virtual void`<br>`vfunc_oa0_27(int a1, int`<br>`a2)` |
| 0 | o18 | `OnMessage` | `0x1419ef400` | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 1 | o180 | `vfunc_il1` | `0x1419eea80` | `virtual int vfunc_il1()` |
| 2 | o180 | `vfunc_2` | `0x1419f09e0` | `virtual void vfunc_2(`<br>`void* pItem)` |
| 3 | o180 | `vfunc_3` | `0x1419f0a80` | `virtual void vfunc_3(`<br>`void* pItem, bool b)` |
| 4 | o180 | `vfunc_4` | `0x1419f0b10` | `virtual void vfunc_4(`<br>`void* pItem, int n)` |
| 21 | o180 | `vfunc_21` | `0x1419f0960` | `virtual void vfunc_21(`<br>`void* pItem)` |
| 22 | o180 | `vfunc_22` | `0x1419f09a0` | `virtual void vfunc_22(`<br>`void* pItem)` |
| 33 | o180 | `vfunc_33` | `0x1419f0b70` | `virtual void vfunc_33(`<br>`int nClassId, int)` |

### Vftable `0x142fc0400` · subobject +0x0 · 84 slots

COL `0x1432c3e58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419f4300` | `UIMainPlayerInfo::~UIMainPlayerInfo` | yes |
| 1 | `0x1419eea30` | `UIMainPlayerInfo::GetTypeName` | yes |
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
| 13 | `0x1419ef930` | `UIMainPlayerInfo::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1419ef820` | `UIMainPlayerInfo::vfunc_15` | yes |
| 16 | `0x1419efcb0` | `UIMainPlayerInfo::vfunc_16` | yes |
| 17 | `0x1419efce0` | `UIMainPlayerInfo::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1419eed40` | `UIMainPlayerInfo::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419ef110` | `UIMainPlayerInfo::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1419efa60` | `UIMainPlayerInfo::vfunc_25` | yes |
| 26 | `0x1419ef330` | `UIMainPlayerInfo::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1419ef5f0` | `UIMainPlayerInfo::vfunc_28` | yes |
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
| 43 | `0x1419ef370` | `UIMainPlayerInfo::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1419f4800` | `UIMainPlayerInfo::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x1419eeb20` | `UIMainPlayerInfo::vfunc_53` | yes |
| 54 | `0x1419eeb80` | `UIMainPlayerInfo::vfunc_54` | yes |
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
| 65 | `0x1419eebe0` | `UIMainPlayerInfo::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1419eec10` | `UIMainPlayerInfo::vfunc_67` | yes |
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

### Vftable `0x142fc06a8` · subobject +0x18 · 1 slots

COL `0x1432c3f18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ef400` | `UIMainPlayerInfo::OnMessage` | yes |

### Vftable `0x142fc06b8` · subobject +0x178 · 32 slots

COL `0x1432c3f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419f4264` | `UIMainPlayerInfo::~UIMainPlayerInfo` | yes |
| 1 | `0x1419eead0` | `UIMainPlayerInfo::vfunc_oa0_1` | yes |
| 2 | `0x140aa6d70` | `UIStatusEventListener::vfunc_oa0_2` | yes |
| 3 | `0x1419efec0` | `UIMainPlayerInfo::vfunc_oa0_3` | yes |
| 4 | `0x1419effe0` | `UIMainPlayerInfo::vfunc_oa0_4` | yes |
| 5 | `0x1419f00d0` | `UIMainPlayerInfo::vfunc_oa0_5` | yes |
| 6 | `0x140aa6d90` | `UIStatusEventListener::vfunc_oa0_6` | yes |
| 7 | `0x1419efd30` | `UIMainPlayerInfo::vfunc_oa0_7` | yes |
| 8 | `0x1419efe00` | `UIMainPlayerInfo::vfunc_oa0_8` | yes |
| 9 | `0x1419efe50` | `UIMainPlayerInfo::vfunc_oa0_9` | yes |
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
| 20 | `0x1419f0460` | `UIMainPlayerInfo::vfunc_oa0_20` | yes |
| 21 | `0x140aa6eb0` | `UIStatusEventListener::vfunc_oa0_21` | yes |
| 22 | `0x140aa6f20` | `UIStatusEventListener::vfunc_oa0_22` | yes |
| 23 | `0x140aa6f10` | `UIStatusEventListener::vfunc_oa0_23` | yes |
| 24 | `0x1419f01f0` | `UIMainPlayerInfo::vfunc_oa0_24` | yes |
| 25 | `0x1419f0280` | `UIMainPlayerInfo::vfunc_oa0_25` | yes |
| 26 | `0x1419f0320` | `UIMainPlayerInfo::vfunc_oa0_26` | yes |
| 27 | `0x1419f03c0` | `UIMainPlayerInfo::vfunc_oa0_27` | yes |
| 28 | `0x140aa6ea0` | `UIStatusEventListener::vfunc_oa0_28` | yes |
| 29 | `0x140aa6ec0` | `UIStatusEventListener::vfunc_oa0_29` | yes |
| 30 | `0x140aa6d50` | `UIStatusEventListener::vfunc_oa0_30` | yes |
| 31 | `0x140aa6d60` | `UIStatusEventListener::vfunc_oa0_31` | yes |

### Vftable `0x142fc07c0` · subobject +0x180 · 35 slots

COL `0x1432c3f68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419f4270` | `UIMainPlayerInfo::~UIMainPlayerInfo` | yes |
| 1 | `0x1419eea80` | `UIMainPlayerInfo::vfunc_il1` | yes |
| 2 | `0x1419f09e0` | `UIMainPlayerInfo::vfunc_2` | yes |
| 3 | `0x1419f0a80` | `UIMainPlayerInfo::vfunc_3` | yes |
| 4 | `0x1419f0b10` | `UIMainPlayerInfo::vfunc_4` | yes |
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
| 21 | `0x1419f0960` | `UIMainPlayerInfo::vfunc_21` | yes |
| 22 | `0x1419f09a0` | `UIMainPlayerInfo::vfunc_22` | yes |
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
| 33 | `0x1419f0b70` | `UIMainPlayerInfo::vfunc_33` | yes |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1072`, `src/ms2/client/ms2/uiservice.cpp:2095`, `src/ms2/client/ms2/uiugccubepalettedialog.cpp:231`

## UIManufactureDialog

**class** · size 0x220 (pin) · bases `UIDialog`, `UIDialogEventListener` (source) · vftable `0x142ee2fa8` · source `src/ms2/client/ms2/uimanufacturedialog.h:22` · status partial

RTTI `UIManufactureDialog` · TD `0x143a75fd8` · 3 RTTI vftables, 90 slots · flags: rtti-vftables

> // uimanufacturedialog.h - UIManufactureDialog (RTTI .?AVUIManufactureDialog@@, 0x220 bytes: UIDialog + the UIDialogEventListener

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIDialogEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `int` | `m_nNpcId` | the maid npc's object<br>id |
| +0x188 | `unsigned __int64` | `m_nManufactureId` | the manufacture<br>record's key |
| +0x190 | `int` | `m_nSelected` | the selected row |
| +0x194 | `int` | `m_194` | (cleared when the movie<br>is loaded) |
| +0x198 | `ATL::CAtlArray<`<br>`CString>` | `m_aRowKeys` | the item bag keys of<br>the list rows |
| +0x1b8 | `CString` | `m_strProductKey` | the item bag key of the<br>product |
| +0x1c0 | `ATL::CAtlArray<`<br>`CString>` | `m_aIngredientKeys` | the item bag keys of<br>the ingredients |
| +0x1e0 | `CString` | `m_strProgressKey` | the item bag key of the<br>running craft |
| +0x1e8 | `int` | `m_nState` | 0 idle, 1 crafting, 2<br>ready |
| +0x1ec | `unsigned` | `m_nLastTick` | the time of the last<br>gauge update |
| +0x1f0 | `ATL::CRBMap<int,`<br>`int>` | `m_mapRecipes` | row -> recipe id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIManufactureDialog` | `0x1412e2660` | `virtual`<br>`~UIManufactureDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1412e2730` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x1412e2cf0` | `virtual int`<br>`vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x1412e28f0` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x1412e2fc0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x1412e2930` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x1412e2d30` | `virtual void`<br>`vfunc_43()` |
| 67 | own | `vfunc_67` | `0x1412e2780` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x1412e3010` | `virtual void`<br>`vfunc_72()` |
| 0 | IMessageListener | `OnMessage` | `0x1412e2e70` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142ee2fa8` · subobject +0x0 · 84 slots

COL `0x143290f70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412e8340` | `UIManufactureDialog::~UIManufactureDialog` | yes |
| 1 | `0x1412e2730` | `UIManufactureDialog::GetTypeName` | yes |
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
| 13 | `0x1412e2cf0` | `UIManufactureDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1412e28f0` | `UIManufactureDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1412e2fc0` | `UIManufactureDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1412e2930` | `UIManufactureDialog::vfunc_28` | yes |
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
| 43 | `0x1412e2d30` | `UIManufactureDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1412e8380` | `UIManufactureDialog::vfunc_48` | - |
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
| 67 | `0x1412e2780` | `UIManufactureDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x1412e3010` | `UIManufactureDialog::vfunc_72` | yes |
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

### Vftable `0x142ee3250` · subobject +0x18 · 1 slots

COL `0x143291018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412e2e70` | `UIManufactureDialog::OnMessage` | yes |

### Vftable `0x142ee3260` · subobject +0x178 · 5 slots

COL `0x143291040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412e832c` | `UIManufactureDialog::~UIManufactureDialog` | yes |
| 1 | `0x140e99b00` | `UIDialogEventListener::vfunc_dl_1` | - |
| 2 | `0x140e99af0` | `UIDialogEventListener::vfunc_dl_2` | - |
| 3 | `0x140e99b20` | `UIDialogEventListener::vfunc_dl_3` | - |
| 4 | `0x140e99b10` | `UIDialogEventListener::vfunc_dl_4` | - |

*Other unit-local views:* `src/ms2/client/ms2/manufacturemanager.cpp:156`, `src/ms2/client/ms2/uiservice.cpp:2156`

## UIManufactureStatus

**class** · size 0x1a0 (pin) · bases `UIDialog` (source) · vftable `0x142ee14d8` · source `src/ms2/client/ms2/uimaidrecipelistdialog.h:51` · status partial

RTTI `UIMaidRecipeListDialog` · TD `0x143a76008` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uimaidrecipelistdialog.h - the maid windows of the home manufacturing (RTTI UIMaidRecipeListDialog, UIManufactureStatus,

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
| +0x178 | `ATL::CAtlArray<CString>` | `m_178` | the item bag keys of the rows |
| +0x198 | `unsigned` | `m_198` | the time of the last progress<br>update |
| +0x19c | `int` | `m_19c` | a maid is still working (keep<br>updating) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIManufactureStatus` | `0x1412dbb10` | `virtual`<br>`~UIManufactureStatus(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 3 | own | `OnMessage` | - | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | - | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72(`<br>`)` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79(`<br>`void* p)` |

### Vftable `0x142ee14d8` · subobject +0x0 · 84 slots

COL `0x143290d58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412dd6c0` | `UIManufactureStatus::~UIManufactureStatus` | yes |
| 1 | `0x1412dbb60` | `UIManufactureStatus::GetTypeName` | yes |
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
| 22 | `0x1412dbc70` | `UIManufactureStatus::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1412dc170` | `UIManufactureStatus::vfunc_28` | yes |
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
| 43 | `0x1412dc340` | `UIManufactureStatus::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1412dd770` | `UIManufactureStatus::vfunc_48` | - |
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
| 65 | `0x1412dbbb0` | `UIManufactureStatus::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1412dbbe0` | `UIManufactureStatus::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x1412dbd00` | `UIManufactureStatus::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1412dbca0` | `UIManufactureStatus::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142ee1780` · subobject +0x18 · 1 slots

COL `0x143290df8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412dd450` | `UIManufactureStatus::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/manufacturemanager.cpp:165`, `src/ms2/client/ms2/uiservice.cpp:2161`

## UIMarketBillDialog

**class** · size 0x280 (pin) · bases `UIModalDialog` (source) · vftable `0x142e60f60` · source `src/ms2/client/ms2/uimarketbilldialog.h:19` · status partial

RTTI `UIMarketBillDialog` · TD `0x143a6cb80` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uimarketbilldialog.h - UIMarketBillDialog (RTTI .?AVUIMarketBillDialog@@, base UIModalDialog; 0x280 bytes): the purchase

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
| +0x180 | `int` | `m_nMode` | 1 buy as a gift, 3 buy,<br>4 basket |
| +0x188 | `PaymentMap` | `m_mapPrice` | the price per pay type |
| +0x1d0 | `PaymentMap` | `m_mapPayback` | the payback per pay<br>type |
| +0x218 | `PaymentMap` | `m_mapRandomPayback` | the random payback per<br>pay type |
| +0x260 | `__int64` | `m_nTotal` | the sum of the prices |
| +0x268 | `MS2Ptr<`<br>`TMarketBillDataParam>` | `m_spParam` | what the dialog was<br>opened with |
| +0x278 | `bool` | `m_bDirty` | the fee texts need a<br>refresh |
| +0x279 | `bool` | `m_bBlueprint` | a row is an item with<br>the gift-block flag |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMarketBillDialog` | `0x140ea7050` | `virtual`<br>`~UIMarketBillDialog()` |
| 1 | own | `GetTypeName` | `0x140ea7100` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x140ea7270` | `virtual int vfunc_13(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140ea7310` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140ea7210` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140ea7390` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 45 | own | `vfunc_45` | `0x140ea7230` | `virtual void vfunc_45(`<br>`Scaleform::GFx::`<br>`Value* pRetVal, const`<br>`CString& strMethod,`<br>`ASData* pArgs)` |
| 48 | own | `vfunc_48` | `0x140eacd00` | `virtual int vfunc_48(`<br>`)` |
| 49 | own | `vfunc_49` | `0x140ea7630` | `virtual void vfunc_49(`<br>`Scaleform::GFx::`<br>`Value* pRetVal, ASData*`<br>`pArgs)` |
| 65 | own | `vfunc_65` | `0x140ea71f0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140ea7150` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140ea7730` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e60f60` · subobject +0x0 · 84 slots

COL `0x14327c740` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140eac700` | `UIMarketBillDialog::~UIMarketBillDialog` | yes |
| 1 | `0x140ea7100` | `UIMarketBillDialog::GetTypeName` | yes |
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
| 13 | `0x140ea7270` | `UIMarketBillDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140ea7310` | `UIMarketBillDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140ea7210` | `UIMarketBillDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140ea7390` | `UIMarketBillDialog::vfunc_28` | yes |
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
| 45 | `0x140ea7230` | `UIMarketBillDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x141a556d0` | `UIModalDialog::vfunc_47` | yes |
| 48 | `0x140eacd00` | `UIMarketBillDialog::vfunc_48` | yes |
| 49 | `0x140ea7630` | `UIMarketBillDialog::vfunc_49` | yes |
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
| 65 | `0x140ea71f0` | `UIMarketBillDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140ea7150` | `UIMarketBillDialog::vfunc_67` | yes |
| 68 | `0x141a555e0` | `UIModalDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140ea7730` | `UIMarketBillDialog::vfunc_72` | yes |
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

### Vftable `0x142e61208` · subobject +0x18 · 1 slots

COL `0x14327c7e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/cashinventorybag.cpp:98`, `src/ms2/client/ms2/uiservice.cpp:2223`

## UIMassiveEvent

**class** · size 0xb0 (pin) · bases `UIHeadUpDisplay`, `UIStatusEventListener` (source) · vftable `0x142fc0da8` · source `src/ms2/client/ms2/uimassiveevent.h:20` · status partial

RTTI `UIMassiveEvent` · TD `0x143a78e88` · 3 RTTI vftables, 85 slots · flags: rtti-vftables

> // UIMassiveEvent (RTTI .?AVUIMassiveEvent@@, 0xb0 bytes) is the HUD popup of the "massive event" (UI type 0x4e4c): a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 112 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `unsigned int` | `m_nRemain` | seconds left (0 = not<br>counting) |
| +0x7c | `int` | `m_nType` | message type (1, 2) |
| +0x80 | `int` | `m_80` |  |
| +0x84 | `unsigned int` | `m_nDeadline` | clock value (ms) at which the<br>count ends |
| +0x88 | `MS2Ptr<ASMovieClip>` | `m_spCounter` | "m_counter" |
| +0x98 | `MS2Ptr<ASMovieClip>` | `m_spTime` | "m_counter.time" |
| +0xa8 | `unsigned char` | `m_bStage` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMassiveEvent` | `0x1419f56b0` | `virtual ~UIMassiveEvent(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1419f5740` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x1419f5790` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1419f57d0` | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | `0x1419f5a30` | `virtual void vfunc_15()` |
| 22 | own | `OnLoadComplete` | `0x1419f5800` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x1419f5a60` | `virtual void vfunc_26()` |
| 43 | own | `vfunc_43` | `0x1419f5920` | `virtual void vfunc_43()` |

### Vftable `0x142fc0da8` · subobject +0x0 · 52 slots

COL `0x1432c4010` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419f6f20` | `UIMassiveEvent::~UIMassiveEvent` | yes |
| 1 | `0x1419f5740` | `UIMassiveEvent::GetTypeName` | yes |
| 2 | `0x1419f5790` | `UIMassiveEvent::vfunc_2` | yes |
| 3 | `0x1419f57d0` | `UIMassiveEvent::vfunc_3` | yes |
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
| 15 | `0x1419f5a30` | `UIMassiveEvent::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419f5800` | `UIMassiveEvent::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1419f5a60` | `UIMassiveEvent::vfunc_26` | yes |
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
| 43 | `0x1419f5920` | `UIMassiveEvent::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1419f6f60` | `UIMassiveEvent::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fc0f50` · subobject +0x18 · 1 slots

COL `0x1432c40b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

### Vftable `0x142fc0f60` · subobject +0x70 · 32 slots

COL `0x1432c40e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419f6f0c` | `UIMassiveEvent::~UIMassiveEvent` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:1987`

## UIMasteryDialog

**class** · size 0x340 (pin) · bases `UIDialog`, `ICastingEventListener`, `UIItemEventListener` (source) · vftable `0x142e62ec0` · source `src/ms2/client/ms2/uimasterydialog.h:49` · status partial

TD `0x143a7c4c0` · 4 RTTI vftables, 122 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `ICastingEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `UIItemEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x188 | `ItemSlotBinder` | `m_mastery` | "MasteryDialog_Mastery" |
| +0x1c8 | `ItemSlotBinder` | `m_reward` | "MasteryDialog_Reward" |
| +0x208 | `ItemSlotBinder` | `m_require` | "MasteryDialog_Require" |
| +0x248 | `MS2Ptr<ASButton>` | `m_magicScroll` | (16 bytes, pointer at<br>+0x250) |
| +0x258 | `int` | `m_lastSelected[4]` | "m_lastSelectedIndex" per<br>main tab |
| +0x268 | `int` | `m_268[14]` |  |
| +0x2a0 | `int` | `m_scroll[14]` | scroll position per<br>category |
| +0x2d8 | `int` | `m_nMainTab` | "m_mainTab" selectedIndex |
| - | `int` | `m_2dc` |  |
| +0x2e0 | `int` | `m_nSelected` |  |
| +0x2e4 | `Unk_MasteryCraft` | `m_craft` |  |
| +0x2f8 | `int` | `m_2f8` | 6, or 10 with feature 0xd1 |
| +0x2fc | `int` | `m_nPendingSub` |  |
| +0x300 | `int` | `m_nPendingList` |  |
| +0x304 | `int` | `m_304` |  |
| +0x308 | `int` | `m_308` |  |
| +0x30c | `int` | `m_30c` |  |
| +0x310 | `int` | `m_310[12]` | per-slot values |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMasteryDialog` | `0x140eae2d0` | `virtual`<br>`~UIMasteryDialog()` |
| 1 | own | `GetTypeName` | `0x140eae470` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140eae8a0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 49 | own | `vfunc_49` | `0x140eaed30` | `virtual void vfunc_49(`<br>`Scaleform::GFx::`<br>`Value* pRetVal, ASData*`<br>`pArgs)` |
| 65 | own | `vfunc_65` | `0x140eae4c0` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140eae520` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72(`<br>`)` |
| 0 | o178 | `OnCastingFinished` | `0x140eaf840` | `virtual void`<br>`OnCastingFinished()` |
| 1 | o178 | `OnCastingCancelled` | `0x140eafa10` | `virtual void`<br>`OnCastingCancelled()` |
| 2 | o180 | `vfunc_2` | `0x140eb4f60` | `virtual void vfunc_2(`<br>`void* pArg)` |
| 4 | o180 | `vfunc_4` | `0x140eb4fd0` | `virtual void vfunc_4(`<br>`void* pArg, int)` |

### Vftable `0x142e62ec0` · subobject +0x0 · 84 slots

COL `0x14327c890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ebad10` | `UIMasteryDialog::~UIMasteryDialog` | yes |
| 1 | `0x140eae470` | `UIMasteryDialog::GetTypeName` | yes |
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
| 22 | `0x140eae8a0` | `UIMasteryDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140eaf090` | `UIMasteryDialog::vfunc_28` | yes |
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
| 48 | `0x140ebb0f0` | `UIMasteryDialog::vfunc_48` | - |
| 49 | `0x140eaed30` | `UIMasteryDialog::vfunc_49` | yes |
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
| 65 | `0x140eae4c0` | `UIMasteryDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140eae520` | `UIMasteryDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140eafa50` | `UIMasteryDialog::vfunc_72` | yes |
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

### Vftable `0x142e63168` · subobject +0x18 · 1 slots

COL `0x14327c968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e63178` · subobject +0x178 · 2 slots

COL `0x14327c990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140eaf840` | `UIMasteryDialog::OnCastingFinished` | yes |
| 1 | `0x140eafa10` | `UIMasteryDialog::OnCastingCancelled` | yes |

### Vftable `0x142e63190` · subobject +0x180 · 35 slots

COL `0x14327c9b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ebabc0` | `UIMasteryDialog::~UIMasteryDialog` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140eb4f60` | `UIMasteryDialog::vfunc_2` | yes |
| 3 | `0x140c255d0` | `UIItemEventListener::vfunc_3` | - |
| 4 | `0x140eb4fd0` | `UIMasteryDialog::vfunc_4` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2232`

## UIMasteryObjectMark

**class** · size 0xf8 (pin) · bases `UIObject` (source) · vftable `0x142e4f1b0` · source `src/ms2/client/ms2/uimasteryobjectmark.h:29` · status partial

RTTI `EntityContext::UIMasteryObjectMark` · TD `0x143a7ad90` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

> // One mark: the clip (+0x40) and what was last sent to it. RTTI .?AVEntityContext@UIMasteryObjectMark@@, 0x50 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `MarkMap` | `m_nodes` | gathering node name -> mark |
| +0xb0 | `MarkMap` | `m_cubes` | cube id -> mark |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMasteryObjectMark` | `0x140e59af0` | `virtual`<br>`~UIMasteryObjectMark(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e59b60` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x140e5a190` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140e5a1c0` | `virtual void vfunc_3(`<br>`)` |
| 15 | own | `vfunc_15` | `0x140e5a560` | `virtual void vfunc_15(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140e5a210` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140e5a5b0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |

### Vftable `0x142e4f1b0` · subobject +0x0 · 52 slots

COL `0x143278db0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e5c700` | `UIMasteryObjectMark::~UIMasteryObjectMark` | yes |
| 1 | `0x140e59b60` | `UIMasteryObjectMark::GetTypeName` | yes |
| 2 | `0x140e5a190` | `UIMasteryObjectMark::vfunc_2` | yes |
| 3 | `0x140e5a1c0` | `UIMasteryObjectMark::vfunc_3` | yes |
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
| 15 | `0x140e5a560` | `UIMasteryObjectMark::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e5a210` | `UIMasteryObjectMark::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140e5a5b0` | `UIMasteryObjectMark::vfunc_28` | yes |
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
| 48 | `0x140e5cca0` | `UIMasteryObjectMark::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142e4f358` · subobject +0x18 · 1 slots

COL `0x143278e48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/functioncubeobject.cpp:1172`, `src/ms2/client/ms2/uiservice.cpp:2012`

*Nested types:* `EntityContext`

## UIMDEditDialog

**class** · size 0x190 (pin) · bases `UIModalDialog` (source) · vftable `0x142ee25a8` · source `src/ms2/client/ms2/uimaidrecipelistdialog.h:95` · status partial

TD `0x143a868a0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x180 | `int` | `m_180` | mode (1 merat shop, 2 cash shop) |
| +0x184 | `int` | `m_184` | the cash shop list was filled |
| +0x188 | `int` | `m_188` | the merat shop list was filled |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMDEditDialog` | `0x1412dd9b0` | `virtual ~UIMDEditDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 3 | own | `OnMessage` | - | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, const CString&`<br>`strMethod, ASData* pArgs)` |
| 65 | own | `vfunc_65` | - | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79(`<br>`void* p)` |

### Vftable `0x142ee25a8` · subobject +0x0 · 84 slots

COL `0x143290e20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412e1920` | `UIMDEditDialog::~UIMDEditDialog` | yes |
| 1 | `0x1412dd9f0` | `UIMDEditDialog::GetTypeName` | yes |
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
| 13 | `0x1412ddcd0` | `UIMDEditDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1412ddb10` | `UIMDEditDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1412ddec0` | `UIMDEditDialog::vfunc_28` | yes |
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
| 45 | `0x1412ddaf0` | `UIMDEditDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x141a556d0` | `UIModalDialog::vfunc_47` | yes |
| 48 | `0x1412e1aa0` | `UIMDEditDialog::vfunc_48` | - |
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
| 65 | `0x1412dda40` | `UIMDEditDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1412dda70` | `UIMDEditDialog::vfunc_67` | yes |
| 68 | `0x141a555e0` | `UIModalDialog::vfunc_68` | yes |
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
| 79 | `0x1412ddac0` | `UIMDEditDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142ee2850` · subobject +0x18 · 1 slots

COL `0x143290ec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412ddd00` | `UIMDEditDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2071`

## UIMDEditDialogCommon::CShop

**class** · size 0x80 (pin) · bases `CPtred` (source) · namespace `UIMDEditDialogCommon` · vftable `0x142ee2888` · source `src/ms2/client/ms2/uimaidrecipelistdialog.h:83` · status full

RTTI `CShop` · TD `0x143a868c8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<MS2Ptr<`<br>`CMeratMarketPremiumProduct> >` | `m_products` |  |
| +0x38 | `ATL::CAtlMap<int, MS2Ptr<`<br>`CMeratMarketPremiumProduct> >` | `m_productMap` | by product id |

### Vftable `0x142ee2888` · subobject +0x0 · 1 slots

COL `0x143290ef0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412e18e0` | `CShop::UIMDEditDialogCommon::`<br>`~UIMDEditDialogCommon` | - |

Vftable symbol(s): `??_7CShop@UIMDEditDialogCommon@@6B@`

## UIMentoringBuffPage

**class** · size 0x30 (pin) · bases `UIMentoringPage` (source) · vftable `0x142e0e1e0` · source `src/ms2/client/ms2/uimentoringrewardpage.h:42` · status partial

TD `0x143a72c10` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMentoringPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMentoringBuffPage` | - | `virtual`<br>`~UIMentoringBuffPage()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(const`<br>`char*,const Scaleform::`<br>`GFx::Value*,unsigned)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual CStringW vfunc_7(`<br>`)` |

### Vftable `0x142e0e1e0` · subobject +0x0 · 10 slots

COL `0x143269818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c6e750` | `UIMentoringBuffPage::~UIMentoringBuffPage` | yes |
| 1 | `0x140c6e410` | `UIMentoringBuffPage::vfunc_1` | yes |
| 2 | `0x140c6e630` | `UIMentoringBuffPage::vfunc_2` | yes |
| 3 | `0x140c74ca0` | `UIMentoringPage::vfunc_3` | yes |
| 4 | `0x140c74cc0` | `UIMentoringPage::vfunc_4` | yes |
| 5 | `0x140c6e650` | `UIMentoringBuffPage::vfunc_5` | yes |
| 6 | `0x140c6e690` | `UIMentoringBuffPage::vfunc_6` | yes |
| 7 | `0x140c6e6e0` | `UIMentoringBuffPage::vfunc_7` | yes |
| 8 | `0x140c74d50` | `UIMentoringPage::vfunc_8` | yes |
| 9 | `0x140c74d60` | `UIMentoringPage::vfunc_9` | yes |

## UIMentoringDialog

**class** · size 0x1e8 (pin) · bases `UIDialog` (source) · vftable `0x142e4f938` · source `src/ms2/client/ms2/uimentoringrewardpage.h:73` · status partial

TD `0x143a6e288` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `Unk_MentorPtr<UIMentoringPage>` | `m_page` |  |
| +0x188 | `ATL::CAtlMap<CString,Unk_MentorPtr<`<br>`UIMentoringPage>,ATL::CStringElementTraits<`<br>`CString>>` | `m_pages` |  |
| +0x1d0 | `std::vector<Unk_MentorPtr<UIMentoringPage>`<br>`>` | `m_tabs` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMentoringDialog` | - | `virtual ~UIMentoringDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName(`<br>`)` |
| 2 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char*,const Scaleform::GFx:`<br>`:Value*,unsigned)` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*,`<br>`const CString&,ASData*)` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*,`<br>`ASData*)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79(void*)` |

### Vftable `0x142e4f938` · subobject +0x0 · 84 slots

COL `0x143278ef0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e60700` | `UIMentoringDialog::~UIMentoringDialog` | yes |
| 1 | `0x140e5e330` | `UIMentoringDialog::GetTypeName` | yes |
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
| 22 | `0x140e5e3b0` | `UIMentoringDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e5e520` | `UIMentoringDialog::vfunc_28` | yes |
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
| 45 | `0x140e5e3e0` | `UIMentoringDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e60a70` | `UIMentoringDialog::vfunc_48` | - |
| 49 | `0x140e5e470` | `UIMentoringDialog::vfunc_49` | yes |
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
| 67 | `0x140e5e380` | `UIMentoringDialog::vfunc_67` | yes |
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
| 79 | `0x140e5e4f0` | `UIMentoringDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e4fbe0` · subobject +0x18 · 1 slots

COL `0x143278f90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/mentoringmanager.cpp:57`, `src/ms2/client/ms2/uiservice.cpp:2267`

## UIMentoringMenteePage

**class** · size 0x40 (pin) · bases `UIMentoringPage` (source) · vftable `0x142e0e758` · source `src/ms2/client/ms2/uimentoringrewardpage.h:45` · status partial

TD `0x143a72c98` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMentoringPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_MentorPtr<ASMentoringMenteePage>` | `m_mentee` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMentoringMenteePage` | - | `virtual`<br>`~UIMentoringMenteePage(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(`<br>`const char*,const`<br>`Scaleform::GFx::`<br>`Value*,unsigned)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | - | `virtual CStringW`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |

### Vftable `0x142e0e758` · subobject +0x0 · 10 slots

COL `0x143269978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c70200` | `UIMentoringMenteePage::`<br>`~UIMentoringMenteePage` | yes |
| 1 | `0x140c6ec00` | `UIMentoringMenteePage::vfunc_1` | yes |
| 2 | `0x140c6ecb0` | `UIMentoringMenteePage::vfunc_2` | yes |
| 3 | `0x140c74ca0` | `UIMentoringPage::vfunc_3` | yes |
| 4 | `0x140c74cc0` | `UIMentoringPage::vfunc_4` | yes |
| 5 | `0x140c6ecf0` | `UIMentoringMenteePage::vfunc_5` | yes |
| 6 | `0x140c6f050` | `UIMentoringMenteePage::vfunc_6` | yes |
| 7 | `0x140c6f0a0` | `UIMentoringMenteePage::vfunc_7` | yes |
| 8 | `0x140c6f160` | `UIMentoringMenteePage::vfunc_8` | yes |
| 9 | `0x140c6f110` | `UIMentoringMenteePage::vfunc_9` | yes |

## UIMentoringMenteeRegisterPage

**class** · size 0x30 (pin) · bases `UIMentoringPage` (source) · vftable `0x142e0e9d8` · source `src/ms2/client/ms2/uimentoringrewardpage.h:57` · status partial

TD `0x143a72d70` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMentoringPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMentoringMenteeRegisterPage` | - | `virtual`<br>`~UIMentoringMenteeRegisterPage(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(`<br>`const char*,const`<br>`Scaleform::GFx::`<br>`Value*,unsigned)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | - | `virtual CStringW`<br>`vfunc_7()` |

### Vftable `0x142e0e9d8` · subobject +0x0 · 10 slots

COL `0x143269a00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c711a0` | `UIMentoringMenteeRegisterPage::`<br>`~UIMentoringMenteeRegisterPage` | yes |
| 1 | `0x140c704f0` | `UIMentoringMenteeRegisterPage::vfunc_1` | yes |
| 2 | `0x140c70520` | `UIMentoringMenteeRegisterPage::vfunc_2` | yes |
| 3 | `0x140c74ca0` | `UIMentoringPage::vfunc_3` | yes |
| 4 | `0x140c74cc0` | `UIMentoringPage::vfunc_4` | yes |
| 5 | `0x140c70540` | `UIMentoringMenteeRegisterPage::vfunc_5` | yes |
| 6 | `0x140c70910` | `UIMentoringMenteeRegisterPage::vfunc_6` | yes |
| 7 | `0x140c70960` | `UIMentoringMenteeRegisterPage::vfunc_7` | yes |
| 8 | `0x140c74d50` | `UIMentoringPage::vfunc_8` | yes |
| 9 | `0x140c74d60` | `UIMentoringPage::vfunc_9` | yes |

## UIMentoringMentorPage

**class** · size 0x40 (pin) · bases `UIMentoringPage` (source) · vftable `0x142e0ef58` · source `src/ms2/client/ms2/uimentoringrewardpage.h:51` · status partial

TD `0x143a72dd8` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMentoringPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_MentorPtr<ASMentoringMentorPage>` | `m_mentor` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMentoringMentorPage` | - | `virtual`<br>`~UIMentoringMentorPage(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(`<br>`const char*,const`<br>`Scaleform::GFx::`<br>`Value*,unsigned)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | - | `virtual CStringW`<br>`vfunc_7()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |

### Vftable `0x142e0ef58` · subobject +0x0 · 10 slots

COL `0x143269b88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c72750` | `UIMentoringMentorPage::`<br>`~UIMentoringMentorPage` | yes |
| 1 | `0x140c71780` | `UIMentoringMentorPage::vfunc_1` | yes |
| 2 | `0x140c71830` | `UIMentoringMentorPage::vfunc_2` | yes |
| 3 | `0x140c74ca0` | `UIMentoringPage::vfunc_3` | yes |
| 4 | `0x140c74cc0` | `UIMentoringPage::vfunc_4` | yes |
| 5 | `0x140c71870` | `UIMentoringMentorPage::vfunc_5` | yes |
| 6 | `0x140c71bd0` | `UIMentoringMentorPage::vfunc_6` | yes |
| 7 | `0x140c71c20` | `UIMentoringMentorPage::vfunc_7` | yes |
| 8 | `0x140c74d50` | `UIMentoringPage::vfunc_8` | yes |
| 9 | `0x140c71c90` | `UIMentoringMentorPage::vfunc_9` | yes |

## UIMentoringMentorRegisterPage

**class** · size 0x30 (pin) · bases `UIMentoringPage` (source) · vftable `0x142e0f1b0` · source `src/ms2/client/ms2/uimentoringrewardpage.h:62` · status partial

TD `0x143a72eb0` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMentoringPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMentoringMentorRegisterPage` | - | `virtual`<br>`~UIMentoringMentorRegisterPage(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(`<br>`const char*,const`<br>`Scaleform::GFx::`<br>`Value*,unsigned)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | - | `virtual CStringW`<br>`vfunc_7()` |

### Vftable `0x142e0f1b0` · subobject +0x0 · 10 slots

COL `0x143269c10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c73240` | `UIMentoringMentorRegisterPage::`<br>`~UIMentoringMentorRegisterPage` | yes |
| 1 | `0x140c72a30` | `UIMentoringMentorRegisterPage::vfunc_1` | yes |
| 2 | `0x140c72a60` | `UIMentoringMentorRegisterPage::vfunc_2` | yes |
| 3 | `0x140c74ca0` | `UIMentoringPage::vfunc_3` | yes |
| 4 | `0x140c74cc0` | `UIMentoringPage::vfunc_4` | yes |
| 5 | `0x140c72a80` | `UIMentoringMentorRegisterPage::vfunc_5` | yes |
| 6 | `0x140c72e50` | `UIMentoringMentorRegisterPage::vfunc_6` | yes |
| 7 | `0x140c72ea0` | `UIMentoringMentorRegisterPage::vfunc_7` | yes |
| 8 | `0x140c74d50` | `UIMentoringPage::vfunc_8` | yes |
| 9 | `0x140c74d60` | `UIMentoringPage::vfunc_9` | yes |

## UIMentoringMissionPage

**class** · size 0x38 (pin) · bases `UIMentoringPage`, `UIQuestEventListener` (source) · vftable `0x142e0f618` · source `src/ms2/client/ms2/uimentoringrewardpage.h:68` · status partial

TD `0x143a72ee8` · 2 RTTI vftables, 24 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMentoringPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `UIQuestEventListener` | 48 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMentoringMissionPage` | - | `virtual`<br>`~UIMentoringMissionPage(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`Scaleform::GFx::`<br>`Value*,const CString&,`<br>`ASData*)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`Scaleform::GFx::`<br>`Value*,ASData*)` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(`<br>`const char*,const`<br>`Scaleform::GFx::`<br>`Value*,unsigned)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | - | `virtual CStringW`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8()` |
| 9 | own | `vfunc_o178_11` | - | `virtual void`<br>`vfunc_o178_11(void*)` |
| 10 | own | `vfunc_10` | - | `virtual int vfunc_10(`<br>`int)` |

### Vftable `0x142e0f618` · subobject +0x0 · 11 slots

COL `0x143269d18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c74a10` | `UIMentoringMissionPage::`<br>`~UIMentoringMissionPage` | yes |
| 1 | `0x140c73590` | `UIMentoringMissionPage::vfunc_1` | yes |
| 2 | `0x140c73730` | `UIMentoringMissionPage::vfunc_2` | yes |
| 3 | `0x140c73790` | `UIMentoringMissionPage::vfunc_3` | yes |
| 4 | `0x140c739c0` | `UIMentoringMissionPage::vfunc_4` | yes |
| 5 | `0x140c73ca0` | `UIMentoringMissionPage::vfunc_5` | yes |
| 6 | `0x140c73e30` | `UIMentoringMissionPage::vfunc_6` | yes |
| 7 | `0x140c73e80` | `UIMentoringMissionPage::vfunc_7` | yes |
| 8 | `0x140c73fe0` | `UIMentoringMissionPage::vfunc_8` | yes |
| 9 | `0x140c74d60` | `UIMentoringPage::vfunc_9` | yes |
| 10 | `0x140c740a0` | `UIMentoringMissionPage::vfunc_10` | yes |

### Vftable `0x142e0f678` · subobject +0x30 · 13 slots

COL `0x143269dd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c749fc` | `UIMentoringMissionPage::`<br>`~UIMentoringMissionPage` | yes |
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
| 11 | `0x140c73ef0` | `UIMentoringMissionPage::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

## UIMentoringPage

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142e0f750` · source `src/ms2/client/ms2/uimentoringrewardpage.h:31` · status partial

TD `0x143a72c40` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<AScript>` | `m_script` |  |
| - | `UIMentoringDialog*` | `m_owner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMentoringPage` | - | `virtual ~UIMentoringPage()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`Scaleform::GFx::Value*,`<br>`const CString&,ASData*)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`Scaleform::GFx::Value*,`<br>`ASData*)` |
| 5 | own | `vfunc_5` | - | `virtual int vfunc_5(const`<br>`char*,const Scaleform::GFx::`<br>`Value*,unsigned)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6()=0` |
| 7 | own | `vfunc_7` | - | `virtual CStringW vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |

### Vftable `0x142e0f750` · subobject +0x0 · 10 slots

COL `0x143269df8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c74e30` | `UIMentoringPage::~UIMentoringPage` | yes |
| 1 | `0x140c74b00` | `UIMentoringPage::vfunc_1` | yes |
| 2 | `0x140c74c70` | `UIMentoringPage::vfunc_2` | yes |
| 3 | `0x140c74ca0` | `UIMentoringPage::vfunc_3` | yes |
| 4 | `0x140c74cc0` | `UIMentoringPage::vfunc_4` | yes |
| 5 | `0x140c74ce0` | `UIMentoringPage::vfunc_5` | yes |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x140c74d00` | `UIMentoringPage::vfunc_7` | yes |
| 8 | `0x140c74d50` | `UIMentoringPage::vfunc_8` | yes |
| 9 | `0x140c74d60` | `UIMentoringPage::vfunc_9` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1413a9df0_2.cpp:98`

## UIMentoringRewardPage

**class** · size 0x40 (pin) · bases `UIMentoringPage` (source) · vftable `0x142e50360` · source `src/ms2/client/ms2/uimentoringrewardpage.h:103` · status partial

TD `0x143a7af58` · 1 RTTI vftables, 10 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMentoringPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_MentorPtr<ASMentoringRewardPage>` | `m_reward` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMentoringRewardPage` | - | `virtual`<br>`~UIMentoringRewardPage(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | - | `virtual CStringW`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |

### Vftable `0x142e50360` · subobject +0x0 · 10 slots

COL `0x143279038` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e63ad0` | `UIMentoringRewardPage::`<br>`~UIMentoringRewardPage` | yes |
| 1 | `0x140e63100` | `UIMentoringRewardPage::vfunc_1` | yes |
| 2 | `0x140e631b0` | `UIMentoringRewardPage::vfunc_2` | yes |
| 3 | `0x140c74ca0` | `UIMentoringPage::vfunc_3` | yes |
| 4 | `0x140c74cc0` | `UIMentoringPage::vfunc_4` | yes |
| 5 | `0x140c74ce0` | `UIMentoringPage::vfunc_5` | yes |
| 6 | `0x140e631f0` | `UIMentoringRewardPage::vfunc_6` | yes |
| 7 | `0x140e63240` | `UIMentoringRewardPage::vfunc_7` | yes |
| 8 | `0x140e632b0` | `UIMentoringRewardPage::vfunc_8` | yes |
| 9 | `0x140e632f0` | `UIMentoringRewardPage::vfunc_9` | yes |

## UIMeratMarketDialog

**class** · size 0x660 (pin) · bases `UIDialog`, `UIStatusEventListener`, `IUIAvatarEventListener`, `IAvatarObjectEventListener`, `UIUGCEventListener` (source) · vftable `0x142ee8060` · source `src/ms2/client/ms2/uimeratmarketdialog.h:86` · status partial

RTTI `TDirtySearch::UIMeratMarketDialog` · TD `0x143a6ffb8` · 6 RTTI vftables, 134 slots · flags: rtti-vftables

> // The pending search state of the dirty set (RTTI .?AVTDirtySearch@UIMeratMarketDialog@@, 0x20).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `IUIAvatarEventListener` | 384 | -1 | 0 | 0 | 64 | yes |
| 8 | `IAvatarObjectEventListener` | 392 | -1 | 0 | 0 | 64 | yes |
| 9 | `UIUGCEventListener` | 400 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x198 | `CLockCriticalSection` | `m_lock` |  |
| +0x1c8 | `efd::SmartPointer<`<br>`UIRenderView>` | `m_spModelView` | (was UIModelView: the<br>avatar hands out its<br>UIRenderView) |
| +0x1d0 | `MS2Ptr<UIAvatarPC>` | `m_spAvatarPC` |  |
| +0x1e0 | `MS2Ptr<UIAvatarPC>` | `m_spMyAvatarPC` |  |
| +0x1f0 | `MS2Ptr<UIAvatarBase>` | `m_spAvatars[5]` |  |
| +0x240 | `MS2Ptr<UIAvatarBase>` | `m_spAvatar` |  |
| +0x250 | `int` | `m_250` |  |
| +0x254 | `int` | `m_254` | 1 |
| +0x258 | `MS2Ptr<`<br>`CMeratMarketProduct>` | `m_spProduct` |  |
| +0x268 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0x278 | `MS2Ptr<CItemData>` | `m_spItemData` |  |
| +0x288 | `MS2Ptr<CItemData>` | `m_spItemData2` |  |
| +0x298 | `int` | `m_298` | 5 |
| +0x29c | `int` | `m_29c` | 7 |
| +0x2a0 | `__int64` | `m_2a0` |  |
| +0x2a8 | `MS2Ptr<`<br>`CMeratMarketSchCond>` | `m_spSearch` |  |
| +0x2b8 | `DirtyState` | `m_dirty` |  |
| +0x2f0 | `bool` | `m_2f0` |  |
| +0x2f1 | `bool` | `m_2f1` |  |
| +0x2f2 | `bool` | `m_2f2` |  |
| +0x2f3 | `bool` | `m_2f3` |  |
| +0x2f4 | `int` | `m_tabCounts[9]` |  |
| +0x318 | `CStringW` | `m_318[4]` |  |
| +0x338 | `ModelRef` | `m_model` |  |
| +0x358 | `Unk_ShopTabArray` | `m_tabs100000` | the merat shop tabs<br>(shop 100000) |
| +0x378 | `Unk_ShopTabArray` | `m_tabs100001` | shop 100001 |
| +0x398 | `Unk_ShopTabArray` | `m_tabs110000` | the UGC market tabs<br>(shop 110000) |
| +0x3b8 | `Unk_ModelViewCamera` | `m_camChar` | the model view presets:<br>character |
| +0x3e8 | `Unk_ModelViewCamera` | `m_camCube` | cube |
| +0x418 | `Unk_ModelViewCamera` | `m_camPet` | pet / ridee |
| +0x448 | `MS2Ptr<`<br>`UIMeratMarketCommon:`<br>`:WeaponType>` | `m_spWeaponType` |  |
| +0x458 | `CStringA` | `m_458` |  |
| +0x460 | `ShopBanner` | `m_banner` |  |
| +0x4a8 | `SearchQuery` | `m_query` |  |
| +0x4f8 | `int` | `m_4f8` |  |
| +0x500 | `CStringA` | `m_500` |  |
| +0x508 | `bool` | `m_bPreviewColoring` |  |
| +0x510 | `MS2Ptr<`<br>`ASButtonGroup>` | `m_spTabButtonGroup` |  |
| +0x520 | `MS2Ptr<`<br>`UIEquipIconContainer>` | `m_spEquipIcons[7]` |  |
| +0x590 | `MS2Ptr<ASMovieClip>` | `m_spLayerPage` |  |
| +0x5a0 | `MS2Ptr<ASTextField>` | `m_5a0` |  |
| +0x5b0 | `MS2Ptr<ASButton>` | `m_5b0` |  |
| +0x5c0 | `MS2Ptr<ASButton>` | `m_5c0` |  |
| +0x5d0 | `MS2Ptr<ASTextField>` | `m_5d0` |  |
| +0x5e0 | `MS2Ptr<ASSlider>` | `m_spSlider` |  |
| +0x5f0 | `MS2Ptr<ASMovieClip>` | `m_5f0` |  |
| +0x600 | `MS2Ptr<ASButton>` | `m_600` |  |
| +0x610 | `MS2Ptr<ASButton>` | `m_spModelHouse` |  |
| +0x620 | `bool` | `m_620` |  |
| +0x624 | `int` | `m_624` |  |
| +0x628 | `int` | `m_628` |  |
| +0x62c | `int` | `m_62c` |  |
| +0x630 | `CStringA` | `m_630` |  |
| +0x638 | `bool` | `m_638` |  |
| +0x640 | `__int64` | `m_640` |  |
| +0x648 | `CMsTime` | `m_openTime` |  |
| +0x658 | `bool` | `m_658` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMeratMarketDialog` | `0x1412e8be0` | `virtual`<br>`~UIMeratMarketDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1412e9150` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x1412e9f10` | `virtual int`<br>`vfunc_13()` |
| 15 | own | `vfunc_15` | `0x1412eb2c0` | `virtual void`<br>`vfunc_15()` |
| 16 | own | `vfunc_16` | `0x1412eba20` | `virtual void`<br>`vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1412eba50` | `virtual bool`<br>`vfunc_17()` |
| 20 | own | `OnLoadInit` | `0x1412e91a0` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x1412e9210` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 25 | own | `vfunc_25` | `0x1412eb7c0` | `virtual void`<br>`vfunc_25(void*`<br>`p1, TPtr<`<br>`Unk_UISwfEntity_25>`<br>`p2, void* p3,`<br>`void* p4)` |
| 26 | own | `vfunc_26` | `0x1412eba90` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x1412ea0e0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 46 | own | `vfunc_46` | `0x1412ebb90` | `virtual int`<br>`vfunc_46()` |
| 49 | own | `vfunc_49` | `0x1412ec1e0` | `virtual void`<br>`vfunc_49(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x1412ec7d0` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x1412ec8d0` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x1412eb730` | `virtual void`<br>`vfunc_72()` |
| 73 | own | `vfunc_73` | `0x1412ece80` | `virtual int`<br>`vfunc_73()` |
| 79 | own | `vfunc_79` | `0x1412ecee0` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 0 | IUIAvatarEventListener | `vfunc_o178_0` | `0x1412ed070` | `virtual int`<br>`vfunc_o178_0(`<br>`void* pAvatar)` |
| 1 | IUIAvatarEventListener | `vfunc_o178_1` | `0x1412ed2b0` | `virtual int`<br>`vfunc_o178_1(`<br>`void* pAvatar)` |
| 2 | IUIAvatarEventListener | `vfunc_o178_2` | `0x1412ed200` | `virtual int`<br>`vfunc_o178_2(`<br>`void* pAvatar)` |
| 3 | IUIAvatarEventListener | `vfunc_o178_3` | `0x1412ed340` | `virtual int`<br>`vfunc_o178_3(`<br>`void* pAvatar)` |
| 14 | UIStatusEventListener | `vfunc_oa0_14` | `0x1412ecf10` | `virtual void`<br>`vfunc_oa0_14(`<br>`void* a1, int a2)` |
| 15 | UIStatusEventListener | `vfunc_oa0_15` | `0x1412ecfc0` | `virtual void`<br>`vfunc_oa0_15(`<br>`void* a1, int a2)` |
| 1 | UIUGCEventListener | `vfunc_ugc_1` | `0x1412ed430` | `virtual void`<br>`vfunc_ugc_1(`<br>`void* pId, CString`<br>`strPath)` |
| 3 | UIUGCEventListener | `vfunc_ugc_3` | `0x1412ed650` | `virtual void`<br>`vfunc_ugc_3(`<br>`void* pCallBack,`<br>`void* pstrPath)` |

### Vftable `0x142ee8060` · subobject +0x0 · 84 slots

COL `0x1432910e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141315370` | `UIMeratMarketDialog::~UIMeratMarketDialog` | yes |
| 1 | `0x1412e9150` | `UIMeratMarketDialog::GetTypeName` | yes |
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
| 13 | `0x1412e9f10` | `UIMeratMarketDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1412eb2c0` | `UIMeratMarketDialog::vfunc_15` | yes |
| 16 | `0x1412eba20` | `UIMeratMarketDialog::vfunc_16` | yes |
| 17 | `0x1412eba50` | `UIMeratMarketDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1412e91a0` | `UIMeratMarketDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1412e9210` | `UIMeratMarketDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1412eb7c0` | `UIMeratMarketDialog::vfunc_25` | yes |
| 26 | `0x1412eba90` | `UIMeratMarketDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1412ea0e0` | `UIMeratMarketDialog::vfunc_28` | yes |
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
| 46 | `0x1412ebb90` | `UIMeratMarketDialog::vfunc_46` | yes |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141315a60` | `UIMeratMarketDialog::vfunc_48` | - |
| 49 | `0x1412ec1e0` | `UIMeratMarketDialog::vfunc_49` | yes |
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
| 65 | `0x1412ec7d0` | `UIMeratMarketDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1412ec8d0` | `UIMeratMarketDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x1412eb730` | `UIMeratMarketDialog::vfunc_72` | yes |
| 73 | `0x1412ece80` | `UIMeratMarketDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1412ecee0` | `UIMeratMarketDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142ee8308` · subobject +0x18 · 1 slots

COL `0x143291228` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142ee8318` · subobject +0x178 · 32 slots

COL `0x143291250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141314f10` | `UIMeratMarketDialog::~UIMeratMarketDialog` | yes |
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
| 14 | `0x1412ecf10` | `UIMeratMarketDialog::vfunc_oa0_14` | yes |
| 15 | `0x1412ecfc0` | `UIMeratMarketDialog::vfunc_oa0_15` | yes |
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

### Vftable `0x142ee8420` · subobject +0x180 · 4 slots

COL `0x143291278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412ed070` | `UIMeratMarketDialog::vfunc_o178_0` | yes |
| 1 | `0x1412ed2b0` | `UIMeratMarketDialog::vfunc_o178_1` | yes |
| 2 | `0x1412ed200` | `UIMeratMarketDialog::vfunc_o178_2` | yes |
| 3 | `0x1412ed340` | `UIMeratMarketDialog::vfunc_o178_3` | yes |

### Vftable `0x142ee8448` · subobject +0x188 · 5 slots

COL `0x1432912a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f7ee0` | `IAvatarObjectEventListener::vfunc_0` | - |
| 1 | `0x1409f7ef0` | `IAvatarObjectEventListener::vfunc_1` | - |
| 2 | `0x1409f7eb0` | `IAvatarObjectEventListener::vfunc_2` | - |
| 3 | `0x1409f7ed0` | `IAvatarObjectEventListener::vfunc_3` | - |
| 4 | `0x1409f7ec0` | `IAvatarObjectEventListener::vfunc_4` | - |

### Vftable `0x142ee8478` · subobject +0x190 · 8 slots

COL `0x1432912c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141314f1c` | `UIMeratMarketDialog::~UIMeratMarketDialog` | yes |
| 1 | `0x1412ed430` | `UIMeratMarketDialog::vfunc_ugc_1` | yes |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1412ed650` | `UIMeratMarketDialog::vfunc_ugc_3` | yes |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

*Other unit-local views:* `src/ms2/client/ms2/uichatemoticondialog.cpp:81`, `src/ms2/client/ms2/uirandomcoupon.cpp:44`, `src/ms2/client/ms2/uiservice.cpp:253`

*Nested types:* `TDirtySearch`, `DirtyState`, `ModelRef`, `SearchQuery`

## UIMeratMarketDialogUtil::ASClickOutData

**class** · size 0xa0 (pin) · bases `ASOutData` (source) · namespace `UIMeratMarketDialogUtil` · vftable `0x142e64758` · source `src/ms2/client/ms2/asclickoutdata.h:31` · status partial

RTTI `ASClickOutData` · TD `0x143a7c558` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMeratMarketDialogUtil:`<br>`:ASOutData` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `AScript` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `AScript` | `m_buyBtnData` | the "buyBtnData" child (price type etc.) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASClickOutData` | `0x140ec2a50` | `virtual ~ASClickOutData(`<br>`)` |

### Vftable `0x142e64758` · subobject +0x0 · 1 slots

COL `0x14327cbe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ec36b0` | `ASClickOutData::UIMeratMarketDialogUtil::`<br>`~UIMeratMarketDialogUtil` | - |

Vftable symbol(s): `??_7ASClickOutData@UIMeratMarketDialogUtil@@6B@`

## UIMeratMarketDialogUtil::ASOutData

**class** · size 0x60 (pin) · bases `AScript` (source) · namespace `UIMeratMarketDialogUtil` · vftable `0x142e64748` · source `src/ms2/client/ms2/asclickoutdata.h:18` · status partial

RTTI `ASOutData::UIMeratMarketDialogUtil` · TD `0x143a7c520` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // asclickoutdata.h - UIMeratMarketDialogUtil::ASOutData (RTTI .?AVASOutData@UIMeratMarketDialogUtil@@, base AScript; 0x60

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `AScript` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<`<br>`ASMeratMarketProductBase>` | `m_spProduct` | the clicked product row |
| +0x50 | `MS2Ptr<AScript>` | `m_spRenderer` | the "renderer" child |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ASOutData` | `0x140ec36f0` | `virtual ~ASOutData()` |

### Vftable `0x142e64748` · subobject +0x0 · 1 slots

COL `0x14327cb60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ec36f0` | `ASOutData::UIMeratMarketDialogUtil::`<br>`~UIMeratMarketDialogUtil` | yes |

Vftable symbol(s): `??_7ASOutData@UIMeratMarketDialogUtil@@6B@`

## UIMeratMarketRegisterDialog

**class** · size 0x240 (pin) · bases `UIModalDialog` (source) · vftable `0x142ee9330` · source `src/ms2/client/ms2/uimeratmarketregisterdialog.h:20` · status partial

RTTI `UIMeratMarketRegisterDialog` · TD `0x143a76180` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uimeratmarketregisterdialog.h - UIMeratMarketRegisterDialog (RTTI .?AVUIMeratMarketRegisterDialog@@, 0x240 bytes,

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
| +0x180 | `CString` | `m_strKey` | the movie's own name |
| +0x188 | `int` | `m_nMode` | 0 = list a new product,<br>else list a sold one<br>again |
| +0x18c | `int` | `m_nAlreadyIndex` | items before this one<br>were listed already |
| +0x190 | `Unk_MeratProductKey` | `m_keyResale` | the sold product (resale<br>mode) |
| +0x1a0 | `bool` | `m_bOnlyEnabled` | "onlyShowEnableDesigns" |
| +0x1a8 | `ItemArray` | `m_items` | the items the grid shows |
| +0x1c8 | `ATL::CAtlMap<`<br>`__int64, MS2Ptr<`<br>`CItem> >` | `m_mapUgc` | UGC uid -> item that is<br>already offered |
| +0x210 | `MS2Ptr<`<br>`CMeratMarketPacket::`<br>`UgcAddProductBase>` | `m_spRequest` | the request being filled |
| +0x220 | `int` | `m_nFlags` | bit 0: the fee is stale,<br>bit 1: the movie shows<br>it |
| +0x228 | `__int64` | `m_nFee` | the cached register fee |
| +0x230 | `MS2Ptr<CItem>` | `m_spSelected` | the item selected in the<br>grid |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMeratMarketRegisterDialog` | `0x1413177f0` | `virtual`<br>`~UIMeratMarketRegisterDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1413178e0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x1413187d0` | `virtual int vfunc_13(`<br>`)` |
| 15 | own | `vfunc_15` | `0x141318970` | `virtual void vfunc_15(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x141317d60` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x141318480` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 49 | own | `vfunc_49` | `0x141317a50` | `virtual void vfunc_49(`<br>`Scaleform::GFx::`<br>`Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x141317a10` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141317930` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142ee9330` · subobject +0x0 · 84 slots

COL `0x143291b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14131d2f0` | `UIMeratMarketRegisterDialog::`<br>`~UIMeratMarketRegisterDialog` | yes |
| 1 | `0x1413178e0` | `UIMeratMarketRegisterDialog::GetTypeName` | yes |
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
| 13 | `0x1413187d0` | `UIMeratMarketRegisterDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141318970` | `UIMeratMarketRegisterDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141317d60` | `UIMeratMarketRegisterDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141318480` | `UIMeratMarketRegisterDialog::vfunc_28` | yes |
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
| 48 | `0x14131d490` | `UIMeratMarketRegisterDialog::vfunc_48` | - |
| 49 | `0x141317a50` | `UIMeratMarketRegisterDialog::vfunc_49` | yes |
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
| 65 | `0x141317a10` | `UIMeratMarketRegisterDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141317930` | `UIMeratMarketRegisterDialog::vfunc_67` | yes |
| 68 | `0x141a555e0` | `UIModalDialog::vfunc_68` | yes |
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

### Vftable `0x142ee95d8` · subobject +0x18 · 1 slots

COL `0x143291c10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2159`

## UIMessageBox

**class** · size 0x90 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142fc27b0` · source `src/ms2/client/ms2/uimessagebox.h:17` · status partial

RTTI `UIMessageBox` · TD `0x143a706b8` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

> // UIMessageBox (RTTI .?AVUIMessageBox@@, 0x90 bytes, vftables 0x142fc27b0 / 0x142fc2958, ctor 0x1419f71e0, dtor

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
| +0x70 | `int` | `m_count` | a box is shown |
| +0x74 | `int` | `m_layer` |  |
| +0x78 | `int` | `m_closing` |  |
| +0x80 | `MS2Ptr<CMsgBoxData>` | `m_data` | the current box |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMessageBox` | `0x1419f72a0` | `virtual ~UIMessageBox()` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete(`<br>`)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(int`<br>`bVisible)` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47(int`<br>`bBlock)` |

### Vftable `0x142fc27b0` · subobject +0x0 · 52 slots

COL `0x1432c4108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a008e0` | `UIMessageBox::~UIMessageBox` | yes |
| 1 | `0x1419f7380` | `UIMessageBox::GetTypeName` | yes |
| 2 | `0x1419f7320` | `UIMessageBox::vfunc_2` | yes |
| 3 | `0x1419f7340` | `UIMessageBox::vfunc_3` | yes |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1419f73d0` | `UIMessageBox::vfunc_8` | yes |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x1419f7560` | `UIMessageBox::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419f7540` | `UIMessageBox::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1419f7980` | `UIMessageBox::vfunc_28` | yes |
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
| 43 | `0x1419f74a0` | `UIMessageBox::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x1419f7f00` | `UIMessageBox::vfunc_47` | yes |
| 48 | `0x141a00920` | `UIMessageBox::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fc2958` · subobject +0x18 · 1 slots

COL `0x1432c41a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiitemcoloringdialog.cpp:89`, `src/ms2/client/ms2/uiservice.cpp:1995`

## UIMessenger

**class** · size 0x308 (pin) · bases `UIDialog` (source) · vftable `0x142fc6180` · source `src/ms2/client/ms2/uimessenger.h:65` · status full

RTTI `UIMessenger` · TD `0x143a9b010` · 2 RTTI vftables, 100 slots · 99 recovered slots · flags: rtti-vftables

> // UIMessenger ("MessengerDialog", RTTI .?AVUIMessenger@@, 0x308 bytes, vftable 0x142fc6180, 99 slots): one chat window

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
| +0x178 | `int` | `m_178` |  |
| +0x17c | `int` | `m_bFirst` | the first window:<br>default tab/target |
| +0x180 | `int` | `m_bScrollEnd` | scroll the lines to<br>the end (vfunc_15) |
| +0x184 | `float` | `m_fOffsetX` |  |
| +0x188 | `float` | `m_fOffsetY` |  |
| +0x18c | `int` | `m_nAlignType` |  |
| +0x190 | `MS2Ptr<ASTextInput>` | `m_textInput` | "m_textInput" |
| +0x1a0 | `MS2Ptr<ASTextArea>` | `m_textOutput` | "m_textOutput" |
| +0x1b0 | `MS2Ptr<ASButtonBar>` | `m_buttonBar` | "m_buttonBar" |
| +0x1c0 | `MS2Ptr<`<br>`ASDropdownMenu>` | `m_subject` | "m_subject" |
| +0x1d0 | `MS2Ptr<ASMovieClip>` | `m_chatEmoticonPreview` | "m_chatEmoticonPreview" |
| +0x1e0 | `int` | `m_nTabSelectedIndex` | "tabSelectedIndex" |
| +0x1e4 | `int` | `m_nTargetSelectedIndex` | "targetSelectedIndex" |
| +0x1e8 | `int` | `m_nHistoryIndex` | (-1) |
| +0x1f0 | `CStringW` | `m_strName` | the window name<br>(settings file) |
| +0x1f8 | `ATL::CAtlArray<`<br>`CStringW>` | `m_inputHistory` |  |
| +0x218 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`MessengerData::`<br>`TalkTab> >` | `m_tabs` |  |
| +0x238 | `int` | `m_238` |  |
| +0x240 | `TiXmlDocument` | `m_doc` | the settings handed by<br>the browser |
| +0x2b0 | `UIMessengerBrowser*` | `m_pBrowser` |  |
| +0x2b8 | `std::vector<int>` | `m_subjects` | the subject list's<br>chat types |
| +0x2d0 | `std::map<int, int>` | `m_subjectIndex` | chat type -> subject<br>index |
| +0x2e0 | `MS2Ptr<`<br>`ASUIComponent>` | `m_2e0` |  |
| +0x2f0 | `MS2Ptr<`<br>`ASUIComponent>` | `m_2f0` |  |
| +0x300 | `CStringW` | `m_strLastWhisper` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMessenger` | `0x141a08d60` | `virtual ~UIMessenger()` |
| 1 | own | `GetTypeName` | `0x141a08eb0` | `virtual CString`<br>`GetTypeName()` |
| 4 | own | `vfunc_4` | `0x141a09320` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141a095d0` | `virtual int vfunc_5()` |
| 13 | own | `vfunc_13` | `0x141a0a4a0` | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | `0x141a0a810` | `virtual void vfunc_15()` |
| 22 | own | `OnLoadComplete` | `0x141a09e90` | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x141a0a3a0` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x141a0a3f0` | `virtual void vfunc_43()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, const CString&`<br>`strMethod, ASData* pArgs)` |
| 46 | own | `vfunc_46` | `0x141a0c9f0` | `virtual int vfunc_46()` |
| 48 | own | `vfunc_48` | `0x141a1caf0` | `virtual int vfunc_48()` |
| 53 | own | `vfunc_53` | `0x141a098b0` | `virtual int vfunc_53(void*`<br>`pCfg)` |
| 54 | own | `vfunc_54` | `0x141a09af0` | `virtual int vfunc_54(void*`<br>`pCfg)` |
| 65 | own | `vfunc_65` | `0x141a08f00` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141a090d0` | `virtual void vfunc_67()` |
| 74 | own | `vfunc_74` | `0x141a0cab0` | `virtual int vfunc_74(int`<br>`a1, void* p2, void* p3)` |
| 84 | own | `vfunc_84` | `0x141a09db0` | `virtual int vfunc_84()` |
| 85 | own | `vfunc_85` | `0x141a0efa0` | `virtual void vfunc_85(int`<br>`bActive)` |
| 86 | own | `vfunc_86` | `0x141a0f040` | `virtual int vfunc_86(`<br>`MessengerData::TalkTab*`<br>`pExcept, const CStringW&`<br>`strName)` |
| 87 | own | `vfunc_87` | `0x141a15ae0` | `virtual void vfunc_87(`<br>`const CStringW& strMsg,`<br>`const CString& strWindow)` |
| 88 | own | `vfunc_88` | `0x141a15dc0` | `virtual int vfunc_88(const`<br>`CStringW& strText, int`<br>`nType)` |
| 89 | own | `vfunc_89` | `0x141a15d70` | `virtual void vfunc_89(`<br>`const CStringW& strText,`<br>`int nChannel)` |
| 90 | own | `vfunc_90` | `0x141a15e80` | `virtual void vfunc_90()` |
| 91 | own | `vfunc_91` | `0x141a15ef0` | `virtual void vfunc_91()` |
| 92 | own | `vfunc_92` | `0x141a15f60` | `virtual void vfunc_92()` |
| 93 | own | `vfunc_93` | `0x141a16030` | `virtual void vfunc_93()` |
| 94 | own | `vfunc_94` | `0x141a162a0` | `virtual void vfunc_94(`<br>`const CStringW& strText)` |
| 95 | own | `vfunc_95` | `0x141a162e0` | `virtual void vfunc_95(`<br>`const CStringW& strTarget)` |
| 96 | own | `vfunc_96` | `0x141a16310` | `virtual void vfunc_96(int`<br>`nMenu)` |
| 97 | own | `vfunc_97` | `0x141a16400` | `virtual void vfunc_97(`<br>`const CStringW& strName)` |
| 98 | own | `vfunc_98` | `0x141a165c0` | `virtual void vfunc_98(`<br>`const CStringW& strName,`<br>`const CString& strWindow)` |

### Vftable `0x142fc6180` · subobject +0x0 · 99 slots

COL `0x1432c4350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a1c6d0` | `UIMessenger::~UIMessenger` | yes |
| 1 | `0x141a08eb0` | `UIMessenger::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x141a09320` | `UIMessenger::vfunc_4` | yes |
| 5 | `0x141a095d0` | `UIMessenger::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141924780` | `UIDialog::vfunc_8` | yes |
| 9 | `0x1419247b0` | `UIDialog::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141a0a4a0` | `UIMessenger::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141a0a810` | `UIMessenger::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a09e90` | `UIMessenger::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141a0a3a0` | `UIMessenger::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a0bfd0` | `UIMessenger::vfunc_28` | yes |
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
| 43 | `0x141a0a3f0` | `UIMessenger::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x141a0a900` | `UIMessenger::vfunc_45` | yes |
| 46 | `0x141a0c9f0` | `UIMessenger::vfunc_46` | yes |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141a1caf0` | `UIMessenger::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141a098b0` | `UIMessenger::vfunc_53` | yes |
| 54 | `0x141a09af0` | `UIMessenger::vfunc_54` | yes |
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
| 65 | `0x141a08f00` | `UIMessenger::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141a090d0` | `UIMessenger::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141a0cab0` | `UIMessenger::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x141a09db0` | `UIMessenger::vfunc_84` | yes |
| 85 | `0x141a0efa0` | `UIMessenger::vfunc_85` | yes |
| 86 | `0x141a0f040` | `UIMessenger::vfunc_86` | yes |
| 87 | `0x141a15ae0` | `UIMessenger::vfunc_87` | yes |
| 88 | `0x141a15dc0` | `UIMessenger::vfunc_88` | yes |
| 89 | `0x141a15d70` | `UIMessenger::vfunc_89` | yes |
| 90 | `0x141a15e80` | `UIMessenger::vfunc_90` | yes |
| 91 | `0x141a15ef0` | `UIMessenger::vfunc_91` | yes |
| 92 | `0x141a15f60` | `UIMessenger::vfunc_92` | yes |
| 93 | `0x141a16030` | `UIMessenger::vfunc_93` | yes |
| 94 | `0x141a162a0` | `UIMessenger::vfunc_94` | yes |
| 95 | `0x141a162e0` | `UIMessenger::vfunc_95` | yes |
| 96 | `0x141a16310` | `UIMessenger::vfunc_96` | yes |
| 97 | `0x141a16400` | `UIMessenger::vfunc_97` | yes |
| 98 | `0x141a165c0` | `UIMessenger::vfunc_98` | yes |

### Vftable `0x142fc64a0` · subobject +0x18 · 1 slots

COL `0x1432c43f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

## UIMessengerBrowser

**class** · size 0x310 (pin) · bases `UIDialog`, `UIItemEventListener` (source) · vftable `0x142fc78d8` · source `src/ms2/client/ms2/uimessenger.h:229` · status partial

TD `0x143a6aa40` · 3 RTTI vftables, 122 slots · flags: rtti-vftables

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
| +0x180 | `int` | `m_180` | (1) the windows take<br>key input |
| +0x184 | `int` | `m_184` | (1) |
| +0x188 | `int` | `m_188` | (1) |
| +0x18c | `int` | `m_18c` | (500) |
| +0x190 | `int` | `m_190` | (600) |
| +0x194 | `int` | `m_194` | (0) |
| +0x198 | `int` | `m_198` | (10) |
| +0x1a0 | `CStringW` | `m_strWhisperTarget` | the last whisper<br>target |
| +0x1a8 | `CStringW` | `m_1a8` |  |
| +0x1b0 | `int` | `m_1b0` |  |
| +0x1b8 | `ATL::CAtlArray<`<br>`UIMessenger*>` | `m_windows` | every messenger window |
| +0x1d8 | `ATL::CAtlList<`<br>`MessengerData::`<br>`TalkLog>` | `m_logs` | the chat lines (at<br>most m_18c) |
| +0x208 | `ATL::CAtlList<`<br>`MessengerData::`<br>`TalkLog>` | `m_pendingLogs` | lines not shown yet |
| +0x238 | `ATL::CAtlList<`<br>`MessengerData::`<br>`ReportLog>` | `m_reports` |  |
| +0x268 | `ATL::CAtlMap<`<br>`unsigned __int64,`<br>`MS2Ptr<CItem>>` | `m_linkedItems` | the items linked in<br>chat, by uid |
| +0x2b0 | `std::deque<`<br>`Unk_MsgHistory>` | `m_history` | the input history (at<br>most 10) |
| +0x2d8 | `std::deque<`<br>`Unk_MsgHistory>::`<br>`iterator` | `m_itHistory` | the history browse<br>position |
| +0x2f0 | `std::multimap<`<br>`__int64, CStringW>` | `m_timedLogs` | the report lines by<br>time (at most 51) |
| +0x300 | `std::set<int>` | `m_hiddenTypes` | the chat types hidden |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMessengerBrowser` | `0x141a215a0` | `virtual`<br>`~UIMessengerBrowser()` |
| 1 | own | `GetTypeName` | `0x141a21a60` | `virtual CString`<br>`GetTypeName()` |
| 8 | own | `vfunc_8` | `0x141a21ce0` | `virtual void vfunc_8(`<br>`int nVisible)` |
| 9 | own | `vfunc_9` | `0x141a21c50` | `virtual int vfunc_9()` |
| 15 | own | `vfunc_15` | `0x141a23b30` | `virtual void vfunc_15(`<br>`)` |
| 20 | own | `OnLoadInit` | `0x141a23af0` | `virtual void`<br>`OnLoadInit()` |
| 43 | own | `vfunc_43` | `0x141a21e90` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x141a2cf30` | `virtual int vfunc_48(`<br>`)` |
| 65 | own | `vfunc_65` | `0x141a21ab0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141a21b10` | `virtual void vfunc_67(`<br>`)` |
| 74 | own | `vfunc_74` | `0x141a21d60` | `virtual int vfunc_74(`<br>`int a1, void* p2, void*`<br>`p3)` |
| 84 | own | `vfunc_84` | `0x141a22140` | `virtual void vfunc_84(`<br>`CInPacket& packet)` |
| 85 | own | `vfunc_85` | `0x141a22cd0` | `virtual void vfunc_85(`<br>`CInPacket& packet)` |

### Vftable `0x142fc78d8` · subobject +0x0 · 86 slots

COL `0x1432c4598` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a2c970` | `UIMessengerBrowser::~UIMessengerBrowser` | yes |
| 1 | `0x141a21a60` | `UIMessengerBrowser::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1419237c0` | `UIDialog::vfunc_4` | yes |
| 5 | `0x141923a70` | `UIDialog::vfunc_5` | yes |
| 6 | `0x1419237a0` | `UIDialog::vfunc_6` | yes |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x141a21ce0` | `UIMessengerBrowser::vfunc_8` | yes |
| 9 | `0x141a21c50` | `UIMessengerBrowser::vfunc_9` | yes |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x141a23c10` | `FUN_141a23c10` | - |
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141a23b30` | `UIMessengerBrowser::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141a23af0` | `UIMessengerBrowser::OnLoadInit` | yes |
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
| 43 | `0x141a21e90` | `UIMessengerBrowser::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141a2cf30` | `UIMessengerBrowser::vfunc_48` | yes |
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
| 65 | `0x141a21ab0` | `UIMessengerBrowser::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141a21b10` | `UIMessengerBrowser::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141a21d60` | `UIMessengerBrowser::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x141a22140` | `UIMessengerBrowser::vfunc_84` | yes |
| 85 | `0x141a22cd0` | `UIMessengerBrowser::vfunc_85` | yes |

### Vftable `0x142fc7b90` · subobject +0x18 · 1 slots

COL `0x1432c4640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fc7ba0` · subobject +0x178 · 35 slots

COL `0x1432c4668` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a2c864` | `UIMessengerBrowser::~UIMessengerBrowser` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x141a25d40` | `UIMessengerBrowser::vfunc_2` | - |
| 3 | `0x141a25d80` | `UIMessengerBrowser::vfunc_3` | - |
| 4 | `0x141a25dc0` | `UIMessengerBrowser::vfunc_4` | - |
| 5 | `0x141a25e10` | `UIMessengerBrowser::vfunc_5` | - |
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
| 17 | `0x141a25e60` | `UIMessengerBrowser::vfunc_17` | - |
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

*Other unit-local views:* `src/ms2/client/ms2/chatemoticoncli.cpp:69`, `src/ms2/client/ms2/uiservice.cpp:2096`

## UIMicroGameCoupleDance

**class** · size 0x98 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142e507f0` · source `src/ms2/client/ms2/uimicrogamecoupledance.h:5` · status partial

TD `0x143a6e6b8` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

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
| +0x70 | `int` | `m_selected` |  |
| +0x78 | `std::vector<int>` | `m_dances` |  |
| +0x90 | `int` | `m_mode` |  |
| +0x94 | `int` | `m_previous` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CString GetTypeName()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const char*,`<br>`const Scaleform::GFx::Value*,`<br>`unsigned int)` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41(const`<br>`Scaleform::GFx::Value&)` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |

### Vftable `0x142e507f0` · subobject +0x0 · 52 slots

COL `0x1432791c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e65810` | `UIMicroGameCoupleDance::`<br>`~UIMicroGameCoupleDance` | - |
| 1 | `0x140e63f20` | `UIMicroGameCoupleDance::GetTypeName` | yes |
| 2 | `0x140e63fc0` | `UIMicroGameCoupleDance::vfunc_2` | yes |
| 3 | `0x140e63fe0` | `UIMicroGameCoupleDance::vfunc_3` | yes |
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
| 15 | `0x140e63f70` | `UIMicroGameCoupleDance::vfunc_15` | yes |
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
| 28 | `0x140e64010` | `UIMicroGameCoupleDance::vfunc_28` | yes |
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
| 41 | `0x140e64860` | `UIMicroGameCoupleDance::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x140e63fb0` | `UIMicroGameCoupleDance::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e65860` | `UIMicroGameCoupleDance::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142e50998` · subobject +0x18 · 1 slots

COL `0x143279260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1079`, `src/ms2/client/ms2/uiservice.cpp:2019`

## UIMicroGameCoupleDanceMessage

**class** · size 0x70 (scan) · bases `UIHeadUpDisplay` (source) · vftable `0x142e50b20` · source `src/ms2/client/ms2/uimicrogamecoupledancemessage.h:7` · status partial

TD `0x143a6e680` · 2 RTTI vftables, 53 slots · flags: no-fields, rtti-vftables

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
| 0 | own | `~UIMicroGameCoupleDanceMessage` | `0x140e659f0` | `virtual`<br>`~UIMicroGameCoupleDanceMessage(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e65a30` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x140e65a80` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140e65ac0` | `virtual void vfunc_3(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140e65bb0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140e65b00` | `virtual void vfunc_43(`<br>`)` |

### Vftable `0x142e50b20` · subobject +0x0 · 52 slots

COL `0x143279288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e65ed0` | `UIMicroGameCoupleDanceMessage::`<br>`~UIMicroGameCoupleDanceMessage` | yes |
| 1 | `0x140e65a30` | `UIMicroGameCoupleDanceMessage::GetTypeName` | yes |
| 2 | `0x140e65a80` | `UIMicroGameCoupleDanceMessage::vfunc_2` | yes |
| 3 | `0x140e65ac0` | `UIMicroGameCoupleDanceMessage::vfunc_3` | yes |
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
| 28 | `0x140e65bb0` | `UIMicroGameCoupleDanceMessage::vfunc_28` | yes |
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
| 43 | `0x140e65b00` | `UIMicroGameCoupleDanceMessage::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e65f10` | `UIMicroGameCoupleDanceMessage::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142e50cc8` · subobject +0x18 · 1 slots

COL `0x143279328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2022`

## UIMicroGameRps

**class** · size 0x78 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142e50ef8` · source `src/ms2/client/ms2/uimicrogamerps.h:14` · status partial

RTTI `UIMicroGameRps` · TD `0x143a6e658` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

> // UIMicroGameRps is the HUD of the rock-paper-scissors micro game. RTTI .?AVUIMicroGameRps@@, 0x78 bytes, vftables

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
| +0x70 | `int` | `m_nCard` | selected card (-1 = none yet) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41(const`<br>`Scaleform::GFx::Value& root)` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |

### Vftable `0x142e50ef8` · subobject +0x0 · 52 slots

COL `0x143279350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e66780` | `UIMicroGameRps::~UIMicroGameRps` | - |
| 1 | `0x140e660c0` | `UIMicroGameRps::GetTypeName` | yes |
| 2 | `0x140e66160` | `UIMicroGameRps::vfunc_2` | yes |
| 3 | `0x140e66180` | `UIMicroGameRps::vfunc_3` | yes |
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
| 15 | `0x140e66110` | `UIMicroGameRps::vfunc_15` | yes |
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
| 28 | `0x140e661b0` | `UIMicroGameRps::vfunc_28` | yes |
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
| 41 | `0x140e66430` | `UIMicroGameRps::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x140e66150` | `UIMicroGameRps::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e667c0` | `UIMicroGameRps::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142e510a0` · subobject +0x18 · 1 slots

COL `0x1432793f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2018`

## UIMinimapDialog

**class** · size 0x490 (pin) · bases `UIDialog`, `UIEntityEventListener`, `UIStatusEventListener`, `UIQuestEventListener`, `UIUGCEventListener`, `UIBuddyEventListener`, `UIServerEventListener` (source) · vftable `0x142fca9f8` · source `src/ms2/client/ms2/uiminimapentity.h:205` · status full

TD `0x143a73740` · 8 RTTI vftables, 161 slots · 84 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIEntityEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `UIStatusEventListener` | 384 | -1 | 0 | 0 | 64 | yes |
| 8 | `UIQuestEventListener` | 392 | -1 | 0 | 0 | 64 | yes |
| 9 | `UIUGCEventListener` | 400 | -1 | 0 | 0 | 64 | yes |
| 10 | `UIBuddyEventListener` | 408 | -1 | 0 | 0 | 64 | yes |
| 11 | `UIServerEventListener` | 416 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1a8 | `ShowAttrMap` | `m_showAttrs` |  |
| +0x1f0 | `efd::SmartPointer<MinimapViewport>` | `m_viewport` |  |
| +0x1f8 | `bool` | `m_forceMinimize` |  |
| +0x1f9 | `bool` | `m_fullmap` |  |
| +0x1fa | `bool` | `m_1fa` |  |
| +0x1fb | `bool` | `m_1fb` |  |
| +0x1fc | `bool` | `m_1fc` |  |
| +0x200 | `float` | `m_scale` |  |
| +0x204 | `int` | `m_channel` |  |
| +0x208 | `NiPoint2` | `m_208` |  |
| +0x210 | `bool` | `m_210` |  |
| +0x211 | `bool` | `m_211` |  |
| +0x212 | `bool` | `m_212` |  |
| +0x218 | `MS2Ptr<AScript>` | `m_data` |  |
| +0x228 | `MS2Ptr<ASMovieClip>` | `m_clip228` |  |
| +0x238 | `MS2Ptr<ASMovieClip>` | `m_clip238` |  |
| +0x248 | `MS2Ptr<ASGameEntity>` | `m_maxPanel` |  |
| +0x258 | `EntityPtr` | `m_taxi` |  |
| +0x268 | `EntityPtr` | `m_return` |  |
| +0x278 | `EntityPtr` | `m_telescope` |  |
| +0x288 | `EntityPtr` | `m_player` |  |
| +0x298 | `PingMap` | `m_pings` |  |
| +0x2c8 | `ProxyMap` | `m_proxies` |  |
| +0x2f8 | `BuddyMap` | `m_buddies` |  |
| +0x340 | `NamedMap` | `m_named` |  |
| +0x388 | `EntityMap` | `m_triggers` |  |
| +0x3d0 | `EntityMap` | `m_objects` |  |
| +0x418 | `HomeMap` | `m_homes` |  |
| +0x460 | `unsigned __int64` | `m_460` |  |
| +0x468 | `int` | `m_468` |  |
| +0x46c | `Unk_IntervalTimer` | `m_timer46c` |  |
| +0x474 | `Unk_IntervalTimer` | `m_timer474` |  |
| +0x47c | `int` | `m_47c` |  |
| +0x480 | `SnowmanPtr<UICommon::CAlignmentInfo>` | `m_alignment` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMinimapDialog` | `0x141a358a0` | `virtual ~UIMinimapDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141a35ba0` | `virtual CString`<br>`GetTypeName()` |
| 1 | own | `vfunc_oa0_1` | `0x141a38b10` | `virtual int vfunc_oa0_1(`<br>`)` |
| 1 | own | `vfunc_o178_1` | `0x141a38cb0` | `virtual void vfunc_o178_1(`<br>`void* p)` |
| 1 | own | `vfunc_ugc_1` | `0x141a383b0` | `virtual void vfunc_ugc_1(`<br>`void* p, CString str)` |
| 1 | own | `Notify` | `0x141a38b60` | `virtual void Notify()` |
| 2 | own | `vfunc_o178_2` | `0x141a38de0` | `virtual void vfunc_o178_2(`<br>`void* p)` |
| 3 | own | `vfunc_3` | `0x141a38b90` | `virtual void vfunc_3(`<br>`ProxyPtr spActor)` |
| 3 | own | `vfunc_o178_3` | `0x141a38f10` | `virtual void vfunc_o178_3(`<br>`void* p)` |
| 3 | own | `vfunc_buddy_3` | `0x141a389d0` | `virtual void`<br>`vfunc_buddy_3(__int64`<br>`nId)` |
| 4 | own | `vfunc_4` | `0x141a38c20` | `virtual void vfunc_4(`<br>`ProxyPtr spActor)` |
| 4 | own | `vfunc_o178_4` | `0x141a39040` | `virtual void vfunc_o178_4(`<br>`void* p)` |
| 4 | own | `vfunc_buddy_4` | `0x141a38920` | `virtual void`<br>`vfunc_buddy_4(__int64`<br>`nId, int n)` |
| 5 | own | `vfunc_o178_5` | `0x141a390c0` | `virtual void vfunc_o178_5(`<br>`void* p)` |
| 5 | own | `vfunc_ugc_5` | `0x141a38500` | `virtual void vfunc_ugc_5(`<br>`)` |
| 5 | own | `vfunc_buddy_5` | `0x141a38880` | `virtual void`<br>`vfunc_buddy_5(__int64`<br>`nId)` |
| 6 | own | `vfunc_ugc_6` | `0x141a38570` | `virtual void vfunc_ugc_6(`<br>`)` |
| 7 | own | `vfunc_oa0_7` | `0x141a38a70` | `virtual void vfunc_oa0_7(`<br>`int a1, CStringW s)` |
| 7 | own | `vfunc_o178_7` | `0x141a39060` | `virtual void vfunc_o178_7(`<br>`int a1, int a2)` |
| 9 | own | `vfunc_oa0_9` | `0x141a38a10` | `virtual void vfunc_oa0_9(`<br>`unsigned short a1)` |
| 10 | own | `vfunc_buddy_10` | `0x141a385e0` | `virtual void`<br>`vfunc_buddy_10(__int64`<br>`nId, int n)` |
| 13 | own | `vfunc_13` | `0x141a36f10` | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | `0x141a362b0` | `virtual void vfunc_15()` |
| 17 | own | `vfunc_17` | `0x141a36e50` | `virtual bool vfunc_17()` |
| 18 | own | `vfunc_18` | `0x141a37010` | `virtual void vfunc_18()` |
| 20 | own | `vfunc_oa0_20` | `0x141a38ae0` | `virtual void vfunc_oa0_20(`<br>`int a1)` |
| 22 | own | `OnLoadComplete` | `0x141a35bf0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141a35fe0` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141a366d0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned int`<br>`nArgs)` |
| 43 | own | `vfunc_43` | `0x141a36e90` | `virtual void vfunc_43()` |
| 49 | own | `vfunc_49` | `0x141a37150` | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 52 | own | `vfunc_52` | `0x141a38390` | `virtual int vfunc_52()` |
| 53 | own | `vfunc_53` | `0x141a37480` | `virtual int vfunc_53(`<br>`void* pCfg)` |
| 54 | own | `vfunc_54` | `0x141a37db0` | `virtual int vfunc_54(`<br>`void* pCfg)` |
| 65 | own | `vfunc_65` | `0x141a373f0` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141a37450` | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | `0x141a36650` | `virtual void vfunc_72()` |
| 79 | own | `vfunc_79` | `0x141a37080` | `virtual void vfunc_79(`<br>`void* p)` |

### Vftable `0x142fca9f8` · subobject +0x0 · 84 slots

COL `0x1432c4bc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a490f0` | `UIMinimapDialog::~UIMinimapDialog` | yes |
| 1 | `0x141a35ba0` | `UIMinimapDialog::GetTypeName` | yes |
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
| 13 | `0x141a36f10` | `UIMinimapDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141a362b0` | `UIMinimapDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x141a36e50` | `UIMinimapDialog::vfunc_17` | yes |
| 18 | `0x141a37010` | `UIMinimapDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a35bf0` | `UIMinimapDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141a35fe0` | `UIMinimapDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a366d0` | `UIMinimapDialog::vfunc_28` | yes |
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
| 43 | `0x141a36e90` | `UIMinimapDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141a4b210` | `UIMinimapDialog::vfunc_48` | - |
| 49 | `0x141a37150` | `UIMinimapDialog::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141a38390` | `UIMinimapDialog::vfunc_52` | yes |
| 53 | `0x141a37480` | `UIMinimapDialog::vfunc_53` | yes |
| 54 | `0x141a37db0` | `UIMinimapDialog::vfunc_54` | yes |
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
| 65 | `0x141a373f0` | `UIMinimapDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141a37450` | `UIMinimapDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141a36650` | `UIMinimapDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x141a37080` | `UIMinimapDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fcaca0` · subobject +0x18 · 1 slots

COL `0x1432c4d18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fcacb0` · subobject +0x178 · 6 slots

COL `0x1432c4d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a48da0` | `UIMinimapDialog::~UIMinimapDialog` | yes |
| 1 | `0x141930750` | `UIEntityEventListener::vfunc_1` | yes |
| 2 | `0x141930770` | `UIEntityEventListener::vfunc_o70_2` | yes |
| 3 | `0x141a38b90` | `UIMinimapDialog::vfunc_3` | yes |
| 4 | `0x141a38c20` | `UIMinimapDialog::vfunc_4` | yes |
| 5 | `0x1419307f0` | `UIEntityEventListener::vfunc_5` | yes |

### Vftable `0x142fcace8` · subobject +0x180 · 32 slots

COL `0x1432c4d68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a48dac` | `UIMinimapDialog::~UIMinimapDialog` | yes |
| 1 | `0x141a38b10` | `UIMinimapDialog::vfunc_oa0_1` | yes |
| 2 | `0x140aa6d70` | `UIStatusEventListener::vfunc_oa0_2` | yes |
| 3 | `0x140ba4fc0` | `UIStatusEventListener::vfunc_oa0_3` | - |
| 4 | `0x140ba4fe0` | `UIStatusEventListener::vfunc_oa0_4` | - |
| 5 | `0x140aa6d80` | `UIStatusEventListener::vfunc_oa0_5` | yes |
| 6 | `0x140aa6d90` | `UIStatusEventListener::vfunc_oa0_6` | yes |
| 7 | `0x141a38a70` | `UIMinimapDialog::vfunc_oa0_7` | yes |
| 8 | `0x140aa6e60` | `UIStatusEventListener::vfunc_oa0_8` | yes |
| 9 | `0x141a38a10` | `UIMinimapDialog::vfunc_oa0_9` | yes |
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
| 20 | `0x141a38ae0` | `UIMinimapDialog::vfunc_oa0_20` | yes |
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

### Vftable `0x142fcadf0` · subobject +0x188 · 13 slots

COL `0x1432c4d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a48db8` | `UIMinimapDialog::~UIMinimapDialog` | yes |
| 1 | `0x141a38cb0` | `UIMinimapDialog::vfunc_o178_1` | yes |
| 2 | `0x141a38de0` | `UIMinimapDialog::vfunc_o178_2` | yes |
| 3 | `0x141a38f10` | `UIMinimapDialog::vfunc_o178_3` | yes |
| 4 | `0x141a39040` | `UIMinimapDialog::vfunc_o178_4` | yes |
| 5 | `0x141a390c0` | `UIMinimapDialog::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x141a39060` | `UIMinimapDialog::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

### Vftable `0x142fcae60` · subobject +0x190 · 8 slots

COL `0x1432c4db8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a48dc4` | `UIMinimapDialog::~UIMinimapDialog` | yes |
| 1 | `0x141a383b0` | `UIMinimapDialog::vfunc_ugc_1` | yes |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x141a38500` | `UIMinimapDialog::vfunc_ugc_5` | yes |
| 6 | `0x141a38570` | `UIMinimapDialog::vfunc_ugc_6` | yes |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

### Vftable `0x142fcaea8` · subobject +0x198 · 15 slots

COL `0x1432c4de0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a48dd0` | `UIMinimapDialog::~UIMinimapDialog` | yes |
| 1 | `0x140d13cd0` | `UIBuddyEventListener::vfunc_buddy_1` | - |
| 2 | `0x140d13cf0` | `UIBuddyEventListener::vfunc_buddy_2` | - |
| 3 | `0x141a389d0` | `UIMinimapDialog::vfunc_buddy_3` | yes |
| 4 | `0x141a38920` | `UIMinimapDialog::vfunc_buddy_4` | yes |
| 5 | `0x141a38880` | `UIMinimapDialog::vfunc_buddy_5` | yes |
| 6 | `0x140d13d00` | `UIBuddyEventListener::vfunc_buddy_6` | - |
| 7 | `0x1418d8ff0` | `UIBuddyEventListener::vfunc_buddy_7` | - |
| 8 | `0x140d13ce0` | `UIBuddyEventListener::vfunc_buddy_8` | - |
| 9 | `0x140d13d40` | `UIBuddyEventListener::vfunc_buddy_9` | - |
| 10 | `0x141a385e0` | `UIMinimapDialog::vfunc_buddy_10` | yes |
| 11 | `0x140d13d30` | `UIBuddyEventListener::vfunc_buddy_11` | - |
| 12 | `0x140d13d60` | `UIBuddyEventListener::vfunc_buddy_12` | - |
| 13 | `0x140d13d70` | `UIBuddyEventListener::vfunc_buddy_13` | - |
| 14 | `0x140d13d20` | `UIBuddyEventListener::vfunc_buddy_14` | - |

### Vftable `0x142fcaf28` · subobject +0x1a0 · 2 slots

COL `0x1432c4e08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a48ddc` | `UIMinimapDialog::~UIMinimapDialog` | yes |
| 1 | `0x141a38b60` | `UIMinimapDialog::Notify` | yes |

*Other unit-local views:* `src/ms2/client/ms2/guideaction.cpp:93`, `src/ms2/client/ms2/questnavigator.cpp:46`, `src/ms2/client/ms2/uiservice.cpp:2076`, `src/ms2/unnamed/unit_141a51d30.cpp:16`

*Nested types:* `TShowAttr`

## UIMinimapEditDialog

**class** · size 0x1f8 (pin) · bases `UIDialog` (source) · vftable `0x142fcb510` · source `src/ms2/client/ms2/uiminimapeditdialog.h:22` · status partial

RTTI `UIMinimapEditDialog` · TD `0x143a9b630` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiminimapeditdialog.h - UIMinimapEditDialog (RTTI .?AVUIMinimapEditDialog@@ 0x143a9b630, 0x1f8 bytes, UI type 0x4e2b, swf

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
| +0x178 | `CString` | `m_strImageIcon` | <image icon> |
| +0x180 | `CString` | `m_strImageName` | <image name> |
| +0x188 | `MS2Ptr<CMinimap>` | `m_spMinimap` | the edited record |
| +0x198 | `ATL::CAtlList<egf::`<br>`EntityID>` | `m_hidden` | entities of the objects<br>hidden by FUN_141a540f0 |
| +0x1c8 | `ATL::CAtlList<egf::`<br>`Entity*>` | `m_instanced` | hardware-instanced<br>entities hidden from the<br>instancing service |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141a52020` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141a522a0` | `virtual void OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141a52d60` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 65 | own | `vfunc_65` | `0x141a52070` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141a52190` | `virtual void vfunc_67()` |

### Vftable `0x142fcb510` · subobject +0x0 · 84 slots

COL `0x1432c4fb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a54ce0` | `UIMinimapEditDialog::~UIMinimapEditDialog` | - |
| 1 | `0x141a52020` | `UIMinimapEditDialog::GetTypeName` | yes |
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
| 22 | `0x141a522a0` | `UIMinimapEditDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a52d60` | `UIMinimapEditDialog::vfunc_28` | yes |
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
| 48 | `0x141a54ff0` | `UIMinimapEditDialog::vfunc_48` | - |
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
| 65 | `0x141a52070` | `UIMinimapEditDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141a52190` | `UIMinimapEditDialog::vfunc_67` | yes |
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

### Vftable `0x142fcb7b8` · subobject +0x18 · 1 slots

COL `0x1432c5050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2046`

## UIMinimapEntity

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142fca858` · source `src/ms2/client/ms2/uiminimapentity.h:57` · status partial

TD `0x143a9b2c8` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASMovieClip>` | `m_clip` |  |
| +0x28 | `CString` | `m_icon` | mcname |
| +0x30 | `CString` | `m_state` | frame |
| +0x38 | `CString` | `m_layer` | layer |
| +0x40 | `CStringW` | `m_text` | name |
| +0x48 | `CStringW` | `m_guideName` | guideName |
| +0x50 | `efd::Point3` | `m_position` |  |
| +0x5c | `bool` | `m_showText` |  |
| +0x5d | `bool` | `m_showGuide` |  |
| +0x5e | `bool` | `m_visible` |  |
| +0x5f | `bool` | `m_inFieldNpc` |  |
| +0x60 | `int` | `m_type` | groupType |
| +0x64 | `bool` | `m_64` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMinimapEntity` | `0x141a31040` | `virtual ~UIMinimapEntity(`<br>`)` |
| 1 | own | `GetText` | `0x141a32500` | `virtual void GetText(`<br>`CStringW& strText, ASObj&`<br>`data)` |
| 2 | own | `vfunc_2` | `0x141a32620` | `virtual void vfunc_2(`<br>`ASObj* pData)` |

### Vftable `0x142fca858` · subobject +0x0 · 5 slots

COL `0x1432c4788` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a49130` | `UIMinimapEntity::~UIMinimapEntity` | yes |
| 1 | `0x141a32500` | `UIMinimapEntity::GetText` | yes |
| 2 | `0x141a32620` | `UIMinimapEntity::vfunc_2` | yes |
| 3 | `0x141a4df80` | `UIMinimapEntity::vfunc_3` | - |
| 4 | `0x141a4b200` | `UIMinimapEntity::vfunc_4` | - |

*Other unit-local views:* `src/ms2/unnamed/unit_141a51d30.cpp:21`

## UIMinimapEntityBuddyHome

**class** · size 0x78 (pin) · bases `UIMinimapEntity` (source) · vftable `0x142fca8f8` · source `src/ms2/client/ms2/uiminimapentity.h:140` · status partial

TD `0x143a9b570` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMinimapEntity` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `Unk_BuddyPtr<CBuddy>` | `m_buddy` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetText` | `0x141a345c0` | `virtual void GetText(CStringW&`<br>`strText, ASObj& data)` |

### Vftable `0x142fca8f8` · subobject +0x0 · 5 slots

COL `0x1432c4920` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a49170` | `UIMinimapEntityBuddyHome::`<br>`~UIMinimapEntityBuddyHome` | - |
| 1 | `0x141a345c0` | `UIMinimapEntityBuddyHome::GetText` | yes |
| 2 | `0x141a32620` | `UIMinimapEntity::vfunc_2` | yes |
| 3 | `0x141a4df80` | `UIMinimapEntity::vfunc_3` | - |
| 4 | `0x141a4b200` | `UIMinimapEntity::vfunc_4` | - |

## UIMinimapEntityMapObject

**class** · size 0x78 (pin) · bases `UIMinimapEntity` (source) · vftable `0x142fca928` · source `src/ms2/client/ms2/uiminimapentity.h:151` · status partial

TD `0x143a9b5a0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMinimapEntity` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `int` | `m_id` |  |
| +0x70 | `efd::SmartPointer<egf::Entity>` | `m_entity` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetText` | `0x141a34700` | `virtual void GetText(CStringW&`<br>`strText, ASObj& data)` |

### Vftable `0x142fca928` · subobject +0x0 · 5 slots

COL `0x1432c49a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a491b0` | `UIMinimapEntityMapObject::`<br>`~UIMinimapEntityMapObject` | - |
| 1 | `0x141a34700` | `UIMinimapEntityMapObject::GetText` | yes |
| 2 | `0x141a32620` | `UIMinimapEntity::vfunc_2` | yes |
| 3 | `0x141a4df80` | `UIMinimapEntity::vfunc_3` | - |
| 4 | `0x141a4b200` | `UIMinimapEntity::vfunc_4` | - |

## UIMinimapEntityPing

**class** · size 0x68 (pin) · bases `UIMinimapEntity` (source) · vftable `0x142fca9b8` · source `src/ms2/client/ms2/uiminimapentity.h:190` · status partial

TD `0x143a9b2f0` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMinimapEntity` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetText` | `0x141a351e0` | `virtual void GetText(CStringW&`<br>`strText, ASObj& data)` |

### Vftable `0x142fca9b8` · subobject +0x0 · 5 slots

COL `0x1432c4b40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a491f0` | `UIMinimapEntityPing::~UIMinimapEntityPing` | - |
| 1 | `0x141a351e0` | `UIMinimapEntityPing::GetText` | yes |
| 2 | `0x141a32620` | `UIMinimapEntity::vfunc_2` | yes |
| 3 | `0x141a4df80` | `UIMinimapEntity::vfunc_3` | - |
| 4 | `0x141a4b200` | `UIMinimapEntity::vfunc_4` | - |

## UIMinimapEntityProxy

**class** · size 0x70 (pin) · bases `UIMinimapEntity` (source) · vftable `0x142fca888` · source `src/ms2/client/ms2/uiminimapentity.h:102` · status partial

TD `0x143a9b540` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMinimapEntity` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `int` | `m_kind` |  |
| +0x6c | `int` | `m_id` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetText` | `0x141a32e20` | `virtual void GetText(CStringW&`<br>`strText, ASObj& data)` |
| 3 | own | `vfunc_3` | `0x141a32ed0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141a33060` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141a33080` | `virtual void vfunc_5(MS2Ptr<`<br>`CProxyGameObject> spProxy,`<br>`CStringW& strText, ASObj& data)` |

### Vftable `0x142fca888` · subobject +0x0 · 6 slots

COL `0x1432c4808` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a49230` | `UIMinimapEntityProxy::~UIMinimapEntityProxy` | - |
| 1 | `0x141a32e20` | `UIMinimapEntityProxy::GetText` | yes |
| 2 | `0x141a32620` | `UIMinimapEntity::vfunc_2` | yes |
| 3 | `0x141a32ed0` | `UIMinimapEntityProxy::vfunc_3` | yes |
| 4 | `0x141a33060` | `UIMinimapEntityProxy::vfunc_4` | yes |
| 5 | `0x141a33080` | `UIMinimapEntityProxy::vfunc_5` | yes |

## UIMinimapEntityProxyPortal

**class** · size 0x80 (pin) · bases `UIMinimapEntityProxy` (source) · vftable `0x142fca8c0` · source `src/ms2/client/ms2/uiminimapentity.h:119` · status partial

TD `0x143a9b320` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMinimapEntityProxy` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `UIMinimapEntity` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `int` | `m_state` | (1 field, 2 housing) |
| +0x74 | `int` | `m_field` |  |
| +0x78 | `bool` | `m_flag` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 5 | own | `vfunc_5` | `0x141a33680` | `virtual void vfunc_5(MS2Ptr<`<br>`CProxyGameObject> spProxy,`<br>`CStringW& strText, ASObj& data)` |

### Vftable `0x142fca8c0` · subobject +0x0 · 6 slots

COL `0x1432c4890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a49270` | `UIMinimapEntityProxyPortal::`<br>`~UIMinimapEntityProxyPortal` | - |
| 1 | `0x141a32e20` | `UIMinimapEntityProxy::GetText` | yes |
| 2 | `0x141a32620` | `UIMinimapEntity::vfunc_2` | yes |
| 3 | `0x141a32ed0` | `UIMinimapEntityProxy::vfunc_3` | yes |
| 4 | `0x141a33060` | `UIMinimapEntityProxy::vfunc_4` | yes |
| 5 | `0x141a33680` | `UIMinimapEntityProxyPortal::vfunc_5` | yes |

## UIMinimapEntityStorm

**class** · size 0x70 (pin) · bases `UIMinimapEntity` (source) · vftable `0x142fca988` · source `src/ms2/client/ms2/uiminimapentity.h:177` · status partial

TD `0x143a9b5d0` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMinimapEntity` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `int` | `m_id` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetText` | `0x141a34eb0` | `virtual void GetText(CStringW&`<br>`strText, ASObj& data)` |

### Vftable `0x142fca988` · subobject +0x0 · 5 slots

COL `0x1432c4ab8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a492b0` | `UIMinimapEntityStorm::~UIMinimapEntityStorm` | - |
| 1 | `0x141a34eb0` | `UIMinimapEntityStorm::GetText` | yes |
| 2 | `0x141a32620` | `UIMinimapEntity::vfunc_2` | yes |
| 3 | `0x141a4df80` | `UIMinimapEntity::vfunc_3` | - |
| 4 | `0x141a4b200` | `UIMinimapEntity::vfunc_4` | - |

## UIMinimapEntityTaxi

**class** · size 0x70 (pin) · bases `UIMinimapEntity` (source) · vftable `0x142fca958` · source `src/ms2/client/ms2/uiminimapentity.h:163` · status partial

TD `0x143a9b358` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIMinimapEntity` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `bool` | `m_best` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetText` | `0x141a34c30` | `virtual void GetText(CStringW&`<br>`strText, ASObj& data)` |

### Vftable `0x142fca958` · subobject +0x0 · 5 slots

COL `0x1432c4a30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a492f0` | `UIMinimapEntityTaxi::~UIMinimapEntityTaxi` | - |
| 1 | `0x141a34c30` | `UIMinimapEntityTaxi::GetText` | yes |
| 2 | `0x141a32620` | `UIMinimapEntity::vfunc_2` | yes |
| 3 | `0x141a4df80` | `UIMinimapEntity::vfunc_3` | - |
| 4 | `0x141a4b200` | `UIMinimapEntity::vfunc_4` | - |

## UIModalDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142fcb830` · source `src/ms2/client/ms2/uimodaldialog.h:6` · status partial

TD `0x143a71108` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `bool` | `m_178` | loaded (OnLoadComplete sets, Close clears) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIModalDialog` | `0x141a552e0` | `virtual ~UIModalDialog()` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete(`<br>`)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(int`<br>`nVisible)` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47(int`<br>`n)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |

### Vftable `0x142fcb830` · subobject +0x0 · 84 slots

COL `0x1432c5078` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a55700` | `UIModalDialog::~UIModalDialog` | yes |
| 1 | `0x141a55330` | `UIModalDialog::GetTypeName` | yes |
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
| 13 | `0x141925900` | `UIDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a556a0` | `UIModalDialog::OnLoadComplete` | yes |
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
| 47 | `0x141a556d0` | `UIModalDialog::vfunc_47` | yes |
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
| 67 | `0x141a55580` | `UIModalDialog::vfunc_67` | yes |
| 68 | `0x141a555e0` | `UIModalDialog::vfunc_68` | yes |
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

### Vftable `0x142fcbad8` · subobject +0x18 · 1 slots

COL `0x1432c50a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

## UIModelView

**class** · size 0xe8 (pin) · bases `UIRenderView` (source) · vftable `0x142e51298` · source `src/ms2/client/ms2/uimodelview.h:30` · status partial

RTTI `UIModelView` · TD `0x143a7afb8` · 2 RTTI vftables, 28 slots · flags: rtti-vftables

> // uimodelview.h - UIModelView (RTTI .?AVUIModelView@@, 0xe8 bytes): the UIRenderView that shows one avatar object (character,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIRenderView` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `ecr::`<br>`IRenderServiceDelegate` | 16 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `NiPoint3` | `m_kFarPosition` | camera position at the<br>far limit |
| +0x6c | `NiPoint3` | `m_kNearPosition` | camera position at the<br>near limit |
| +0x78 | `Unk_ModelViewCamera` | `m_kCamera` |  |
| +0xa8 | `int` | `m_nZoomState` | 0 idle, 1 zooming in, 2<br>zooming out |
| +0xac | `NiPoint3` | `m_kZoomStart` | camera position when<br>the animation started |
| +0xb8 | `NiPoint3` | `m_kBackupTranslate` |  |
| +0xc4 | `NiPoint3` | `m_kRotation` | accumulated rotation<br>(degrees) |
| +0xd0 | `NiPoint3` | `m_kBackupCenter` |  |
| +0xdc | `NiPoint3` | `m_kBackupUp` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIModelView` | `0x140e66920` | `virtual ~UIModelView()` |
| 2 | own | `vfunc_2` | `0x140e66a30` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140e66aa0` | `virtual void vfunc_3()` |
| 5 | own | `vfunc_5` | `0x140e66b20` | `virtual void vfunc_5(float`<br>`fStep)` |
| 6 | own | `vfunc_6` | `0x140e66bb0` | `virtual void vfunc_6(float`<br>`fStep)` |
| 7 | own | `vfunc_7` | `0x140e66c40` | `virtual void vfunc_7(float`<br>`fX, float fY, float fZ)` |
| 8 | own | `vfunc_8` | `0x140e66fa0` | `virtual void vfunc_8(float`<br>`fDist)` |
| 9 | own | `vfunc_9` | `0x140e67140` | `virtual void vfunc_9(float`<br>`fDist)` |
| 10 | own | `vfunc_10` | `0x140e672e0` | `virtual void vfunc_10(int`<br>`nObjectId)` |
| 12 | own | `vfunc_12` | `0x140e67350` | `virtual void vfunc_12(const`<br>`ATL::CAtlArray<NiNode*>&`<br>`arrNodes, NiNodePtr spRoot)` |
| 13 | own | `vfunc_13` | `0x140e67710` | `virtual int vfunc_13(const`<br>`Unk_ModelViewCamera& kCamera)` |
| 14 | own | `vfunc_14` | `0x140e67f80` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x140e68420` | `virtual int vfunc_15()` |
| 17 | own | `vfunc_17` | `0x140e67c20` | `virtual void vfunc_17(const`<br>`NiPoint3& kPivot)` |

### Vftable `0x142e51298` · subobject +0x0 · 18 slots

COL `0x143279418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e69000` | `UIModelView::~UIModelView` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140e66a30` | `UIModelView::vfunc_2` | yes |
| 3 | `0x140e66aa0` | `UIModelView::vfunc_3` | yes |
| 4 | `0x141ab74c0` | `UIRenderView::vfunc_4` | yes |
| 5 | `0x140e66b20` | `UIModelView::vfunc_5` | yes |
| 6 | `0x140e66bb0` | `UIModelView::vfunc_6` | yes |
| 7 | `0x140e66c40` | `UIModelView::vfunc_7` | yes |
| 8 | `0x140e66fa0` | `UIModelView::vfunc_8` | yes |
| 9 | `0x140e67140` | `UIModelView::vfunc_9` | yes |
| 10 | `0x140e672e0` | `UIModelView::vfunc_10` | yes |
| 11 | `0x141ab7620` | `UIRenderView::vfunc_11` | yes |
| 12 | `0x140e67350` | `UIModelView::vfunc_12` | yes |
| 13 | `0x140e67710` | `UIModelView::vfunc_13` | yes |
| 14 | `0x140e67f80` | `UIModelView::vfunc_14` | yes |
| 15 | `0x140e68420` | `UIModelView::vfunc_15` | yes |
| 16 | `0x141ab7bd0` | `UIRenderView::vfunc_16` | yes |
| 17 | `0x140e67c20` | `UIModelView::vfunc_17` | yes |

### Vftable `0x142e51330` · subobject +0x10 · 10 slots

COL `0x143279590` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e68ff0` | `UIModelView::~UIModelView` | yes |
| 1 | `0x14200e3b0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceAdded` | - |
| 2 | `0x14200e3e0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRecreated` | - |
| 3 | `0x14200e3f0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRemoved` | - |
| 4 | `0x141ab7fd0` | `UIRenderView::OnSurfacePreDraw` | yes |
| 5 | `0x141ab8040` | `UIRenderView::OnSurfacePostDraw` | yes |
| 6 | `0x14200e3a0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceActiveChanged` | - |
| 7 | `0x14200e370` | `ecr::IRenderServiceDelegate::`<br>`OnRenderServiceShutdown` | - |
| 8 | `0x14200e380` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityAdded` | - |
| 9 | `0x14200e390` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityRemoved` | - |

*Other unit-local views:* `src/ms2/client/ms2/avatarpc.cpp:140`, `src/ms2/client/ms2/clonepc.cpp:59`, `src/ms2/client/ms2/portraitpc.cpp:33`, `src/ms2/client/ms2/uiavatarbase.cpp:75`

## UIMoveFieldDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142fcbe80` · source `src/ms2/client/ms2/uimovefielddialog.h:19` · status partial

RTTI `UIMoveFieldDialog` · TD `0x143a9b660` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // UIMoveFieldDialog ("MoveFieldDialog", UI type 0x4e2a, RTTI .?AVUIMoveFieldDialog@@, 0x178 bytes = UIDialog): the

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
| 0 | own | `~UIMoveFieldDialog` | `0x141a57940` | `virtual`<br>`~UIMoveFieldDialog() =`<br>`default` |
| 1 | own | `GetTypeName` | `0x141a557b0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141a55830` | `virtual int vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x141a55800` | `virtual void OnLoadInit(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |

### Vftable `0x142fcbe80` · subobject +0x0 · 84 slots

COL `0x1432c50c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a579e0` | `UIMoveFieldDialog::~UIMoveFieldDialog` | yes |
| 1 | `0x141a557b0` | `UIMoveFieldDialog::GetTypeName` | yes |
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
| 13 | `0x141a55830` | `UIMoveFieldDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141a55800` | `UIMoveFieldDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a55900` | `UIMoveFieldDialog::vfunc_28` | yes |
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
| 48 | `0x141a57a20` | `UIMoveFieldDialog::vfunc_48` | - |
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

### Vftable `0x142fcc128` · subobject +0x18 · 1 slots

COL `0x1432c5168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2040`

## UIMusicConcertDialog

**class** · size 0x260 (pin) · bases `UIDialog` (source) · vftable `0x142e51c60` · source `src/ms2/client/ms2/uimusicconcertdialog.h:16` · status partial

RTTI `UIMusicConcertDialog` · TD `0x143a7b1a0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uimusicconcertdialog.h - UIMusicConcertDialog (RTTI .?AVUIMusicConcertDialog@@, 0x260 bytes, UIDialog, UI id 0x4f36, swf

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
| +0x178 | `MS2Ptr<ASMovieClip>` | `m_clips[6]` | "m_actionButton1..6" |
| +0x1d8 | `MS2Ptr<ASButton>` | `m_buttons[6]` | "m_button" of each clip |
| +0x238 | `MS2Ptr<ASButton>` | `m_foldButton` | "m_foldButton" |
| +0x248 | `MS2Ptr<ASTextField>` | `m_topText` | "m_topText" |
| +0x258 | `bool` | `m_bFolded` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIMusicConcertDialog` | `0x140e695a0` | `virtual`<br>`~UIMusicConcertDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e6a000` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e69760` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140e69660` | `virtual void vfunc_26(`<br>`)` |
| 43 | own | `vfunc_43` | `0x140e6a050` | `virtual void vfunc_43(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140e69680` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140e69730` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e51c60` · subobject +0x0 · 84 slots

COL `0x1432795b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e6b4f0` | `UIMusicConcertDialog::~UIMusicConcertDialog` | yes |
| 1 | `0x140e6a000` | `UIMusicConcertDialog::GetTypeName` | yes |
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
| 22 | `0x140e69760` | `UIMusicConcertDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140e69660` | `UIMusicConcertDialog::vfunc_26` | yes |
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
| 43 | `0x140e6a050` | `UIMusicConcertDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e6b530` | `UIMusicConcertDialog::vfunc_48` | - |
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
| 67 | `0x140e69680` | `UIMusicConcertDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140e69730` | `UIMusicConcertDialog::vfunc_72` | yes |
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

### Vftable `0x142e51f08` · subobject +0x18 · 1 slots

COL `0x143279658` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2251`

## UIMyHouseAuthDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142fcc1e8` · source `src/ms2/client/ms2/uimyhouseauthdialog.h:15` · status partial

RTTI `UIMyHouseAuthDialog` · TD `0x143a9b688` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // UIMyHouseAuthDialog ("MyHouseAuthDialog", UI type 0x4e8b, RTTI .?AVUIMyHouseAuthDialog@@, 0x178 bytes = UIDialog):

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
| 0 | own | `~UIMyHouseAuthDialog` | `0x141a57b60` | `virtual`<br>`~UIMyHouseAuthDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141a57ba0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141a57c40` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141a57cc0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x141a57bf0` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141a57c20` | `virtual void`<br>`vfunc_67()` |
| 79 | own | `vfunc_79` | `0x141a57c60` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 0 | IMessageListener | `OnMessage` | `0x141a57e10` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fcc1e8` · subobject +0x0 · 84 slots

COL `0x1432c5190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a57ed0` | `UIMyHouseAuthDialog::~UIMyHouseAuthDialog` | yes |
| 1 | `0x141a57ba0` | `UIMyHouseAuthDialog::GetTypeName` | yes |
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
| 22 | `0x141a57c40` | `UIMyHouseAuthDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a57cc0` | `UIMyHouseAuthDialog::vfunc_28` | yes |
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
| 48 | `0x141a57f10` | `UIMyHouseAuthDialog::vfunc_48` | - |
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
| 65 | `0x141a57bf0` | `UIMyHouseAuthDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141a57c20` | `UIMyHouseAuthDialog::vfunc_67` | yes |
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
| 79 | `0x141a57c60` | `UIMyHouseAuthDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fcc490` · subobject +0x18 · 1 slots

COL `0x1432c5230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a57e10` | `UIMyHouseAuthDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2124`

## UIMyInfoDialog

**class** · size 0x308 (pin) · bases `UIPCInfoDialog`, `UIItemEventListener`, `UIStatusEventListener`, `UIDialogEventListener`, `UIEntityEventListener` (source) · vftable `0x142fcd200` · source `src/ms2/client/ms2/uimyinfodialog.h:32` · status partial

TD `0x143a67c90` · 8 RTTI vftables, 198 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIPCInfoDialog` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 7 | `UIUGCEventListener` | 376 | -1 | 0 | 0 | 64 | - |
| 8 | `IUIAvatarEventListener` | 384 | -1 | 0 | 0 | 64 | - |
| 9 | `UIItemEventListener` | 488 | -1 | 0 | 0 | 64 | yes |
| 10 | `UIStatusEventListener` | 496 | -1 | 0 | 0 | 64 | yes |
| 11 | `UIDialogEventListener` | 504 | -1 | 0 | 0 | 64 | yes |
| 12 | `UIEntityEventListener` | 512 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x208 | `int` | `m_208` | refresh pending |
| +0x20c | `int` | `m_20c` | the second refresh flag |
| +0x210 | `bool` | `m_210` | a buff changed |
| +0x218 | `Timer` | `m_218` | the refresh delay |
| +0x250 | `int` | `m_250` | stat points added but not sent |
| +0x254 | `bool` | `m_254` | the points were sent |
| +0x258 | `MS2Ptr<ASTextField>` | `m_258` | the codi tab period text |
| +0x268 | `Unk_IntervalTimer` | `m_268` | the period tick holder |
| +0x270 | `bool` | `m_270` | a period is shown |
| +0x274 | `int` | `m_274` | its refresh interval (ms) |
| +0x278 | `bool` | `m_278` | the active codi tab flag |
| +0x280 | `MS2Ptr<ASButton>` | `m_280` | "m_closet" |
| +0x290 | `CImageHttpClient` | `m_290` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_o178_1` | `0x141a5d450` | `virtual int vfunc_o178_1(`<br>`void* pAvatar)` |
| 1 | own | `vfunc_il1` | `0x141a58270` | `virtual int vfunc_il1()` |
| 1 | own | `vfunc_oa0_1` | `0x141a582c0` | `virtual int vfunc_oa0_1()` |
| 2 | own | `vfunc_oa0_2` | `0x141a599a0` | `virtual void vfunc_oa0_2()` |
| 3 | own | `vfunc_oa0_3` | `0x141a599d0` | `virtual void vfunc_oa0_3(`<br>`int a1, int a2)` |
| 3 | own | `vfunc_dl_3` | `0x141a5a320` | `virtual void vfunc_dl_3(`<br>`void* p)` |
| 4 | own | `vfunc_oa0_4` | `0x141a59a00` | `virtual void vfunc_oa0_4(`<br>`int a1, int a2)` |
| 4 | own | `vfunc_dl_4` | `0x141a5a4e0` | `virtual void vfunc_dl_4(`<br>`void* p)` |
| 5 | own | `vfunc_oa0_5` | `0x141a59a30` | `virtual void vfunc_oa0_5(`<br>`int a1, int a2)` |
| 5 | own | `vfunc_el5` | `0x141a5a1e0` | `virtual void vfunc_el5(`<br>`MS2Ptr<CProxyGameObject>`<br>`spActor, int n)` |
| 6 | own | `vfunc_oa0_6` | `0x141a59a60` | `virtual void vfunc_oa0_6(`<br>`void* a1, void* a2)` |
| 7 | own | `vfunc_oa0_7` | `0x141a59b20` | `virtual void vfunc_oa0_7(`<br>`int a1, CStringW s)` |
| 9 | own | `vfunc_oa0_9` | `0x141a59aa0` | `virtual void vfunc_oa0_9(`<br>`unsigned short a1)` |
| 10 | own | `vfunc_oa0_10` | `0x141a59ad0` | `virtual void vfunc_oa0_10(`<br>`CStringW s)` |
| 13 | own | `vfunc_13` | `0x141a593c0` | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | `0x141a593e0` | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | `0x141a5d3e0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x141a5d410` | `virtual bool vfunc_17()` |
| 20 | own | `OnLoadInit` | `0x141a58c80` | `virtual void OnLoadInit()` |
| 21 | own | `vfunc_21` | `0x141a59bd0` | `virtual void vfunc_21(`<br>`void* p)` |
| 22 | own | `OnLoadComplete` | `0x141a58ca0` | `virtual void OnLoadComplete(`<br>`)` |
| 22 | own | `vfunc_22` | `0x141a59cf0` | `virtual void vfunc_22(`<br>`void* p)` |
| 23 | own | `vfunc_il23` | `0x141a59d80` | `virtual void vfunc_il23(`<br>`void* p)` |
| 25 | own | `vfunc_25` | `0x141a5d0c0` | `virtual void vfunc_25(`<br>`void* p1, TPtr<`<br>`Unk_UISwfEntity_25> p2,`<br>`void* p3, void* p4)` |
| 26 | own | `vfunc_26` | `0x141a58b90` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141a595a0` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 29 | own | `vfunc_oa0_29` | `0x141a59b70` | `virtual void vfunc_oa0_29(`<br>`)` |
| 30 | own | `vfunc_30` | `0x141a59fa0` | `virtual void vfunc_30(`<br>`void* p)` |
| 30 | own | `vfunc_oa0_30` | `0x141a59ba0` | `virtual void vfunc_oa0_30(`<br>`int a1)` |
| 31 | own | `vfunc_31` | `0x141a5a090` | `virtual void vfunc_31(`<br>`void* p)` |
| 32 | own | `vfunc_32` | `0x141a5a190` | `virtual void vfunc_32(`<br>`void* p, int a, int b)` |
| 33 | own | `vfunc_33` | `0x141a5a260` | `virtual void vfunc_33(int`<br>`nClass, int n)` |
| 43 | own | `vfunc_43` | `0x141a58be0` | `virtual void vfunc_43()` |
| 46 | own | `vfunc_46` | `0x141a5a610` | `virtual int vfunc_46()` |
| 65 | own | `vfunc_65` | `0x141a58310` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141a58630` | `virtual void vfunc_67()` |
| 84 | own | `vfunc_84` | `0x141a5ae40` | `virtual void vfunc_84()` |
| 87 | own | `vfunc_87` | `0x141a5d060` | `virtual void vfunc_87()` |
| 90 | own | `vfunc_90` | `0x141a5b3b0` | `virtual void vfunc_90(int`<br>`nTab)` |
| 91 | own | `vfunc_91` | `0x141a5af10` | `virtual void vfunc_91(int`<br>`n)` |
| 92 | own | `vfunc_92` | `0x141a5b2c0` | `virtual void vfunc_92()` |
| 93 | own | `vfunc_93` | `0x141a5b470` | `virtual int vfunc_93()` |
| 99 | own | `vfunc_99` | `0x141a5b690` | `virtual void vfunc_99(`<br>`const CStringW& strMemo)` |
| 104 | own | `vfunc_104` | `0x141a5ae90` | `virtual void vfunc_104(int`<br>`n)` |

### Vftable `0x142fcd200` · subobject +0x0 · 107 slots

COL `0x1432c5258` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a5dfd0` | `UIMyInfoDialog::~UIMyInfoDialog` | - |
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
| 13 | `0x141a593c0` | `UIMyInfoDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141a593e0` | `UIMyInfoDialog::vfunc_15` | yes |
| 16 | `0x141a5d3e0` | `UIMyInfoDialog::vfunc_16` | yes |
| 17 | `0x141a5d410` | `UIMyInfoDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141a58c80` | `UIMyInfoDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a58ca0` | `UIMyInfoDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x141a5d0c0` | `UIMyInfoDialog::vfunc_25` | yes |
| 26 | `0x141a58b90` | `UIMyInfoDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a595a0` | `UIMyInfoDialog::vfunc_28` | yes |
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
| 43 | `0x141a58be0` | `UIMyInfoDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14132e850` | `UIPCInfoDialog::vfunc_45` | yes |
| 46 | `0x141a5a610` | `UIMyInfoDialog::vfunc_46` | yes |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141a5e010` | `UIMyInfoDialog::vfunc_48` | - |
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
| 65 | `0x141a58310` | `UIMyInfoDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141a58630` | `UIMyInfoDialog::vfunc_67` | yes |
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
| 84 | `0x141a5ae40` | `UIMyInfoDialog::vfunc_84` | yes |
| 85 | `0x14132fec0` | `UIPCInfoDialog::vfunc_85` | yes |
| 86 | `0x14132ff30` | `UIPCInfoDialog::vfunc_86` | yes |
| 87 | `0x141a5d060` | `UIMyInfoDialog::vfunc_87` | yes |
| 88 | `0x141332e00` | `UIPCInfoDialog::vfunc_88` | yes |
| 89 | `0x141332fc0` | `UIPCInfoDialog::vfunc_89` | yes |
| 90 | `0x141a5b3b0` | `UIMyInfoDialog::vfunc_90` | yes |
| 91 | `0x141a5af10` | `UIMyInfoDialog::vfunc_91` | yes |
| 92 | `0x141a5b2c0` | `UIMyInfoDialog::vfunc_92` | yes |
| 93 | `0x141a5b470` | `UIMyInfoDialog::vfunc_93` | yes |
| 94 | `0x141333180` | `UIPCInfoDialog::vfunc_94` | yes |
| 95 | `0x141333340` | `UIPCInfoDialog::vfunc_95` | yes |
| 96 | `0x141333420` | `UIPCInfoDialog::vfunc_96` | yes |
| 97 | `0x1413338e0` | `UIPCInfoDialog::vfunc_97` | yes |
| 98 | `0x141333980` | `UIPCInfoDialog::vfunc_98` | yes |
| 99 | `0x141a5b690` | `UIMyInfoDialog::vfunc_99` | yes |
| 100 | `0x141333cb0` | `UIPCInfoDialog::vfunc_100` | yes |
| 101 | `0x141333dd0` | `UIPCInfoDialog::vfunc_101` | yes |
| 102 | `0x141334000` | `UIPCInfoDialog::vfunc_102` | yes |
| 103 | `0x141334120` | `UIPCInfoDialog::vfunc_103` | yes |
| 104 | `0x141a5ae90` | `UIMyInfoDialog::vfunc_104` | yes |
| 105 | `0x141334390` | `UIPCInfoDialog::vfunc_105` | yes |
| 106 | `0x141334550` | `UIPCInfoDialog::vfunc_106` | yes |

### Vftable `0x142fcd560` · subobject +0x18 · 1 slots

COL `0x1432c53d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14132e4d0` | `UIPCInfoDialog::OnMessage` | yes |

### Vftable `0x142fcd570` · subobject +0x178 · 8 slots

COL `0x1432c5400` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a5ded0` | `UIMyInfoDialog::~UIMyInfoDialog` | - |
| 1 | `0x14132d900` | `UIPCInfoDialog::vfunc_ugc_1` | yes |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

### Vftable `0x142fcd5b8` · subobject +0x180 · 4 slots

COL `0x1432c5428` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb1800` | `IUIAvatarEventListener::vfunc_o178_0` | yes |
| 1 | `0x141a5d450` | `UIMyInfoDialog::vfunc_o178_1` | yes |
| 2 | `0x140cb1810` | `IUIAvatarEventListener::vfunc_o178_2` | yes |
| 3 | `0x140cb1820` | `IUIAvatarEventListener::vfunc_o178_3` | yes |

### Vftable `0x142fcd5e0` · subobject +0x1e8 · 35 slots

COL `0x1432c5450` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a5dedc` | `UIMyInfoDialog::~UIMyInfoDialog` | - |
| 1 | `0x141a58270` | `UIMyInfoDialog::vfunc_il1` | yes |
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
| 21 | `0x141a59bd0` | `UIMyInfoDialog::vfunc_21` | yes |
| 22 | `0x141a59cf0` | `UIMyInfoDialog::vfunc_22` | yes |
| 23 | `0x141a59d80` | `UIMyInfoDialog::vfunc_il23` | yes |
| 24 | `0x140be5410` | `UIItemEventListener::vfunc_24` | - |
| 25 | `0x140be5430` | `UIItemEventListener::vfunc_25` | - |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x141a59fa0` | `UIMyInfoDialog::vfunc_30` | yes |
| 31 | `0x141a5a090` | `UIMyInfoDialog::vfunc_31` | yes |
| 32 | `0x141a5a190` | `UIMyInfoDialog::vfunc_32` | yes |
| 33 | `0x141a5a260` | `UIMyInfoDialog::vfunc_33` | yes |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

### Vftable `0x142fcd700` · subobject +0x1f0 · 32 slots

COL `0x1432c5478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a5dee8` | `UIMyInfoDialog::~UIMyInfoDialog` | - |
| 1 | `0x141a582c0` | `UIMyInfoDialog::vfunc_oa0_1` | yes |
| 2 | `0x141a599a0` | `UIMyInfoDialog::vfunc_oa0_2` | yes |
| 3 | `0x141a599d0` | `UIMyInfoDialog::vfunc_oa0_3` | yes |
| 4 | `0x141a59a00` | `UIMyInfoDialog::vfunc_oa0_4` | yes |
| 5 | `0x141a59a30` | `UIMyInfoDialog::vfunc_oa0_5` | yes |
| 6 | `0x141a59a60` | `UIMyInfoDialog::vfunc_oa0_6` | yes |
| 7 | `0x141a59b20` | `UIMyInfoDialog::vfunc_oa0_7` | yes |
| 8 | `0x140aa6e60` | `UIStatusEventListener::vfunc_oa0_8` | yes |
| 9 | `0x141a59aa0` | `UIMyInfoDialog::vfunc_oa0_9` | yes |
| 10 | `0x141a59ad0` | `UIMyInfoDialog::vfunc_oa0_10` | yes |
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
| 29 | `0x141a59b70` | `UIMyInfoDialog::vfunc_oa0_29` | yes |
| 30 | `0x141a59ba0` | `UIMyInfoDialog::vfunc_oa0_30` | yes |
| 31 | `0x140aa6d60` | `UIStatusEventListener::vfunc_oa0_31` | yes |

### Vftable `0x142fcd808` · subobject +0x1f8 · 5 slots

COL `0x1432c54a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a5def4` | `UIMyInfoDialog::~UIMyInfoDialog` | - |
| 1 | `0x140e99b00` | `UIDialogEventListener::vfunc_dl_1` | - |
| 2 | `0x140e99af0` | `UIDialogEventListener::vfunc_dl_2` | - |
| 3 | `0x141a5a320` | `UIMyInfoDialog::vfunc_dl_3` | yes |
| 4 | `0x141a5a4e0` | `UIMyInfoDialog::vfunc_dl_4` | yes |

### Vftable `0x142fcd838` · subobject +0x200 · 6 slots

COL `0x1432c54c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a5df00` | `UIMyInfoDialog::~UIMyInfoDialog` | - |
| 1 | `0x141930750` | `UIEntityEventListener::vfunc_1` | yes |
| 2 | `0x141930770` | `UIEntityEventListener::vfunc_o70_2` | yes |
| 3 | `0x141930790` | `UIEntityEventListener::vfunc_3` | yes |
| 4 | `0x1419307c0` | `UIEntityEventListener::vfunc_4` | yes |
| 5 | `0x141a5a1e0` | `UIMyInfoDialog::vfunc_el5` | yes |

*Other unit-local views:* `src/ms2/client/ms2/achievemanager.cpp:87`, `src/ms2/client/ms2/uiservice.cpp:2075`

## UINameTag

**class** · size 0xf0 (pin) · bases `UIHudEntity` (source) · vftable `0x142fce3e0` · source `src/ms2/client/ms2/uinametag.h:10` · status partial

RTTI `UINameTag` · TD `0x143a9b8a0` · 2 RTTI vftables, 53 slots · flags: no-fields, rtti-vftables

> // uinametag.h - UINameTag (RTTI .?AVUINameTag@@, 0xf0 bytes like UIHudEntity: no fields of its own, the swf "NameTag"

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
| 0 | own | `~UINameTag` | `0x141a60c70` | `virtual ~UINameTag()` |
| 1 | own | `GetTypeName` | `0x141a60cb0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141a60d00` | `virtual void OnLoadComplete(`<br>`)` |

### Vftable `0x142fce3e0` · subobject +0x0 · 52 slots

COL `0x1432c5670` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a62270` | `UINameTag::~UINameTag` | yes |
| 1 | `0x141a60cb0` | `UINameTag::GetTypeName` | yes |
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
| 22 | `0x141a60d00` | `UINameTag::OnLoadComplete` | yes |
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
| 48 | `0x141a622b0` | `UINameTag::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fce588` · subobject +0x18 · 1 slots

COL `0x1432c5710` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2002`

*Nested types:* `Entity`

## UINameTagSymbolSettingDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142ee9788` · source `src/ms2/client/ms2/uinametagsymbolsettingdialog.h:21` · status partial

RTTI `UINameTagSymbolSettingDialog` · TD `0x143a87600` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // "onCancel" and "onOk" both close the dialog. RTTI .?AVUINameTagSymbolSettingDialog@@, 0x178 bytes (no members of its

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
| 0 | own | `~UINameTagSymbolSettingDialog` | `0x14131d980` | `virtual`<br>`~UINameTagSymbolSettingDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14131d9c0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x14131da30` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 48 | own | `vfunc_48` | `0x14131e140` | `virtual int`<br>`vfunc_48()` |
| 67 | own | `vfunc_67` | `0x14131da10` | `virtual void`<br>`vfunc_67()` |
| 0 | IMessageListener | `OnMessage` | `0x14131def0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142ee9788` · subobject +0x0 · 84 slots

COL `0x143291cb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14131e0e0` | `UINameTagSymbolSettingDialog::`<br>`~UINameTagSymbolSettingDialog` | yes |
| 1 | `0x14131d9c0` | `UINameTagSymbolSettingDialog::GetTypeName` | yes |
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
| 22 | `0x14131da30` | `UINameTagSymbolSettingDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14131df40` | `UINameTagSymbolSettingDialog::vfunc_28` | yes |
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
| 48 | `0x14131e140` | `UINameTagSymbolSettingDialog::vfunc_48` | yes |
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
| 67 | `0x14131da10` | `UINameTagSymbolSettingDialog::vfunc_67` | yes |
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

### Vftable `0x142ee9a30` · subobject +0x18 · 1 slots

COL `0x143291d58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14131def0` | `UINameTagSymbolSettingDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2170`

## UINoticeDialog

**class** · size 0x200 (pin) · bases `UIWebBrowserBase` (source) · vftable `0x142e9b598` · source `src/ms2/client/ms2/uinoticedialog.h:20` · status partial

RTTI `UINoticeDialog` · TD `0x143a80f70` · 3 RTTI vftables, 97 slots · flags: rtti-vftables

> // uinoticedialog.h - UINoticeDialog (RTTI .?AVUINoticeDialog@@ 0x143a80f70, 0x200 bytes, UI type 0x4ee9, swf "NoticeDialog"):

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWebBrowserBase` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 7 | `UIDialogEventListener` | 376 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x198 | `MS2Ptr<ASMovieClip>` | `m_mainWindow` | "m_mainWindow" |
| +0x1a8 | `MS2Ptr<Unk_140acd6e0>` | `m_showButton` | "m_showButton" |
| +0x1b8 | `MS2Ptr<Unk_140acd6e0>` | `m_maviewButton` | "m_maviewButton" |
| +0x1c8 | `MS2Ptr<ASUIComponent>` | `m_hitArea` | "m_hitArea" |
| +0x1d8 | `MS2Ptr<ASUIComponent>` | `m_renderTarget` | "m_renderTarget" |
| +0x1e8 | `Unk_AasImagePtr` | `m_spImage` | the page image |
| +0x1f8 | `unsigned int` | `m_nHideAt` | tick (ms) after which the<br>notice hides; 0 = none |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UINoticeDialog` | `0x1410085c0` | `virtual ~UINoticeDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141008690` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141008700` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141008e10` | `virtual void vfunc_26()` |
| 43 | own | `vfunc_43` | `0x141008ec0` | `virtual void vfunc_43()` |
| 72 | own | `vfunc_72` | `0x141008f30` | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | `0x1410086e0` | `virtual int vfunc_73()` |
| 77 | own | `vfunc_77` | `0x1410093a0` | `virtual void vfunc_77()` |
| 85 | own | `vfunc_85` | `0x141008fa0` | `virtual void vfunc_85()` |
| 86 | own | `vfunc_86` | `0x1410092a0` | `virtual void vfunc_86()` |
| 87 | own | `vfunc_87` | `0x1410093f0` | `virtual void vfunc_87(`<br>`SIZE* pSize)` |
| 90 | own | `vfunc_90` | `0x141009470` | `virtual bool vfunc_90(`<br>`POINT* pPos)` |

### Vftable `0x142e9b598` · subobject +0x0 · 91 slots

COL `0x143284f48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141009eb0` | `UINoticeDialog::~UINoticeDialog` | yes |
| 1 | `0x141008690` | `UINoticeDialog::GetTypeName` | yes |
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
| 15 | `0x14135f1b0` | `UIWebBrowserBase::vfunc_15` | yes |
| 16 | `0x14135f3c0` | `UIWebBrowserBase::vfunc_16` | yes |
| 17 | `0x14135f410` | `UIWebBrowserBase::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141008700` | `UINoticeDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x14135f0b0` | `UIWebBrowserBase::vfunc_25` | yes |
| 26 | `0x141008e10` | `UINoticeDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14135f1e0` | `UIWebBrowserBase::vfunc_28` | yes |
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
| 43 | `0x141008ec0` | `UINoticeDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141009ef0` | `UINoticeDialog::vfunc_48` | - |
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
| 67 | `0x14135f080` | `UIWebBrowserBase::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141008f30` | `UINoticeDialog::vfunc_72` | yes |
| 73 | `0x1410086e0` | `UINoticeDialog::vfunc_73` | yes |
| 74 | `0x14135f480` | `UIWebBrowserBase::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x1410093a0` | `UINoticeDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x14135ed30` | `UIWebBrowserBase::vfunc_84` | yes |
| 85 | `0x141008fa0` | `UINoticeDialog::vfunc_85` | yes |
| 86 | `0x1410092a0` | `UINoticeDialog::vfunc_86` | yes |
| 87 | `0x1410093f0` | `UINoticeDialog::vfunc_87` | yes |
| 88 | `0x14135f010` | `UIWebBrowserBase::vfunc_88` | yes |
| 89 | `0x14135f660` | `UIWebBrowserBase::vfunc_89` | yes |
| 90 | `0x141009470` | `UINoticeDialog::vfunc_90` | yes |

### Vftable `0x142e9b878` · subobject +0x18 · 1 slots

COL `0x143285000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e9b888` · subobject +0x178 · 5 slots

COL `0x143285028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141009e58` | `UINoticeDialog::~UINoticeDialog` | yes |
| 1 | `0x140e99b00` | `UIDialogEventListener::vfunc_dl_1` | - |
| 2 | `0x140e99af0` | `UIDialogEventListener::vfunc_dl_2` | - |
| 3 | `0x140e99b20` | `UIDialogEventListener::vfunc_dl_3` | - |
| 4 | `0x140e99b10` | `UIDialogEventListener::vfunc_dl_4` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:387`, `src/ms2/client/ms2/uiservice.cpp:2189`

## UINpcControlDialog

**class** · size 0x1b0 (pin) · bases `UIDialog` (source) · vftable `0x142fcf180` · source `src/ms2/client/ms2/uinpccontroldialog.h:35` · status partial

RTTI `UINpcControlDialog` · TD `0x143a6c810` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // UINpcControlDialog ("NpcControlDialog", UI type 0x4e81, RTTI .?AVUINpcControlDialog@@, 0x1b0 bytes): the debug "control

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
| +0x178 | `std::map<int,`<br>`Unk_CtlSkill>` | `m_skills` | key (1000 + n) -> (skill<br>id, level) |
| +0x188 | `int` | `m_nNpcId` | the controlled npc (object<br>id); 0 = none |
| +0x190 | `CString` | `m_strCurrent` | the current AI node |
| +0x198 | `CString` | `m_strPrev` | the previous AI node |
| +0x1a0 | `MS2Ptr<AiDebugDialog>` | `m_spAi` | the AI debug tool window |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141a624b0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141a63390` | `virtual int vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x141a63280` | `virtual void OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141a632b0` | `virtual void OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 79 | own | `vfunc_79` | `0x141a62500` | `virtual void vfunc_79(`<br>`void* p)` |

### Vftable `0x142fcf180` · subobject +0x0 · 84 slots

COL `0x1432c57c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a68800` | `UINpcControlDialog::~UINpcControlDialog` | - |
| 1 | `0x141a624b0` | `UINpcControlDialog::GetTypeName` | yes |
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
| 13 | `0x141a63390` | `UINpcControlDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141a63280` | `UINpcControlDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a632b0` | `UINpcControlDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141a634d0` | `UINpcControlDialog::vfunc_28` | yes |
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
| 48 | `0x141a68840` | `UINpcControlDialog::vfunc_48` | - |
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
| 79 | `0x141a62500` | `UINpcControlDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fcf428` · subobject +0x18 · 1 slots

COL `0x1432c5860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/camera.cpp:157`, `src/ms2/client/ms2/uiservice.cpp:2050`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

