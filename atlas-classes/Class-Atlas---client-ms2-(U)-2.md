# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 45 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## UICommunityQueryDialog

**class** · size 0x1a8 (pin) · bases `UIModalDialog` (source) · vftable `0x142f969b0` · source `src/ms2/client/ms2/uicommunitydialog.h:95` · status partial

RTTI `UICommunityDialog` · TD `0x143a6c6b0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uicommunitydialog.h - UICommunityDialog and UICommunityQueryDialog (RTTI .?AVUICommunityDialog@@ / .?AVUICommunityQueryDialog@@,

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
| +0x180 | `int` | `m_180` | mode (1 add buddy, 2 add ban, 3 ..., 4<br>edit memo, 5 home block name) |
| +0x188 | `CStringW` | `m_188` | the entered name |
| +0x190 | `unsigned __int64` | `m_190` | the buddy id |
| +0x198 | `__int64` | `m_198` |  |
| +0x1a0 | `CStringW` | `m_1a0` | the entered memo |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UICommunityQueryDialog` | `0x1418da5e0` | `virtual`<br>`~UICommunityQueryDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1418da870` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x1418db5b0` | `virtual int`<br>`vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x1418da6b0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x1418da8c0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x1418da650` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x1418da680` | `virtual void`<br>`vfunc_67()` |
| 79 | own | `vfunc_79` | `0x1418da6e0` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 0 | IMessageListener | `OnMessage` | `0x1418daa70` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142f969b0` · subobject +0x0 · 84 slots

COL `0x1432bdcf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418dcb30` | `UICommunityQueryDialog::`<br>`~UICommunityQueryDialog` | yes |
| 1 | `0x1418da870` | `UICommunityQueryDialog::GetTypeName` | yes |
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
| 13 | `0x1418db5b0` | `UICommunityQueryDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1418da6b0` | `UICommunityQueryDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1418da8c0` | `UICommunityQueryDialog::vfunc_28` | yes |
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
| 48 | `0x1418dcb90` | `UICommunityQueryDialog::vfunc_48` | - |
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
| 65 | `0x1418da650` | `UICommunityQueryDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1418da680` | `UICommunityQueryDialog::vfunc_67` | yes |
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
| 79 | `0x1418da6e0` | `UICommunityQueryDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142f96c58` · subobject +0x18 · 1 slots

COL `0x1432bdda0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418daa70` | `UICommunityQueryDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/buddymanager.cpp:89`, `src/ms2/client/ms2/uiinvitementoringdialog.cpp:56`, `src/ms2/client/ms2/uiservice.cpp:2089`

## UIConstructHelpDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142f9cbd8` · source `src/ms2/client/ms2/uiconstructhelpdialog.h:17` · status partial

RTTI `UIConstructHelpDialog` · TD `0x143a98a78` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // edge (below the minimap when the visitor list is empty). RTTI .?AVUIConstructHelpDialog@@, 0x178 bytes (no members),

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
| 0 | own | `~UIConstructHelpDialog` | `0x141905f20` | `virtual`<br>`~UIConstructHelpDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141905f60` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141906000` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x1419061b0` | `virtual void`<br>`vfunc_43()` |
| 65 | own | `vfunc_65` | `0x141905fb0` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141905fe0` | `virtual void`<br>`vfunc_67()` |
| 79 | own | `vfunc_79` | `0x1419060e0` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 0 | IMessageListener | `OnMessage` | `0x141906380` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142f9cbd8` · subobject +0x0 · 84 slots

COL `0x1432be9b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141906440` | `UIConstructHelpDialog::`<br>`~UIConstructHelpDialog` | yes |
| 1 | `0x141905f60` | `UIConstructHelpDialog::GetTypeName` | yes |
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
| 22 | `0x141906000` | `UIConstructHelpDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141906140` | `UIConstructHelpDialog::vfunc_28` | yes |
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
| 43 | `0x1419061b0` | `UIConstructHelpDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141906480` | `UIConstructHelpDialog::vfunc_48` | - |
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
| 65 | `0x141905fb0` | `UIConstructHelpDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141905fe0` | `UIConstructHelpDialog::vfunc_67` | yes |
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
| 79 | `0x1419060e0` | `UIConstructHelpDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142f9ce80` · subobject +0x18 · 1 slots

COL `0x1432bea50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141906380` | `UIConstructHelpDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2119`

## UICoupleActionDialog

**class** · size 0x1b0 (pin) · bases `UIDialog` (source) · vftable `0x142df71b0` · source `src/ms2/client/ms2/uicoupleactiondialog.h:37` · status partial

RTTI `UICoupleActionDialog` · TD `0x143a70830` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uicoupleactiondialog.h - UICoupleActionDialog (RTTI .?AVUICoupleActionDialog@@, 0x1b0 bytes, UI id 0x4f4e, swf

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
| +0x178 | `unsigned __int64` | `m_178` | the selected character<br>(account of the partner) |
| +0x180 | `std::map<unsigned int,`<br>`MS2Ptr<Unk_Emotion> >` | `m_180` | the learned emotions by id |
| +0x190 | `MS2Ptr<ASTextInput>` | `m_190` | "m_inputSearch" |
| +0x1a0 | `bool` | `m_1a0` | reverse order |
| +0x1a1 | `bool` | `m_1a1` | favorites only |
| +0x1a8 | `CStringW` | `m_1a8` | the search text |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140bec070` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x140bec570` | `virtual int`<br>`vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x140bec200` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x140bec2f0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140bec470` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x140bec930` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 49 | own | `vfunc_49` | `0x140bec760` | `virtual void`<br>`vfunc_49(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140bec0c0` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140bec140` | `virtual void`<br>`vfunc_67()` |
| 0 | IMessageListener | `OnMessage` | `0x140bec1a0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142df71b0` · subobject +0x0 · 84 slots

COL `0x143265aa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bf2160` | `UICoupleActionDialog::~UICoupleActionDialog` | - |
| 1 | `0x140bec070` | `UICoupleActionDialog::GetTypeName` | yes |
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
| 13 | `0x140bec570` | `UICoupleActionDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x140bec200` | `UICoupleActionDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140bec2f0` | `UICoupleActionDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140bec470` | `UICoupleActionDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140bec930` | `UICoupleActionDialog::vfunc_28` | yes |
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
| 48 | `0x140bf2250` | `UICoupleActionDialog::vfunc_48` | - |
| 49 | `0x140bec760` | `UICoupleActionDialog::vfunc_49` | yes |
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
| 65 | `0x140bec0c0` | `UICoupleActionDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140bec140` | `UICoupleActionDialog::vfunc_67` | yes |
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

### Vftable `0x142df7458` · subobject +0x18 · 1 slots

COL `0x143265b48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bec1a0` | `UICoupleActionDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2270`

## UICoupleDanceEventDialog

**class** · size 0x1c8 (pin) · bases `UIDialog` (source) · vftable `0x142df8f08` · source `src/ms2/client/ms2/uicoupledanceeventdialog.h:17` · status partial

RTTI `UICoupleDanceEventDialog` · TD `0x143a6e3d8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // banner is opened and asks before it is closed. RTTI .?AVUICoupleDanceEventDialog@@, 0x1c8 bytes, vftables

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
| +0x178 | `bool` | `m_178` | banner is open ("isOpenBanner") |
| +0x180 | `ItemSlotBinder` | `m_180` | binds the reward items to slots (named<br>after GetTypeName()) |
| +0x1c0 | `int` | `m_1c0` | number of completed reward steps |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UICoupleDanceEventDialog` | `0x140bfcbb0` | `virtual`<br>`~UICoupleDanceEventDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140bfcc00` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140bfccf0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 67 | own | `vfunc_67` | `0x140bfcc80` | `virtual void`<br>`vfunc_67()` |
| 71 | own | `vfunc_71` | `0x140bfd300` | `virtual int`<br>`vfunc_71()` |
| 72 | own | `vfunc_72` | `0x140bfcc50` | `virtual void`<br>`vfunc_72()` |
| 0 | IMessageListener | `OnMessage` | `0x140bfd4d0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142df8f08` · subobject +0x0 · 84 slots

COL `0x143265e60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bfe460` | `UICoupleDanceEventDialog::`<br>`~UICoupleDanceEventDialog` | yes |
| 1 | `0x140bfcc00` | `UICoupleDanceEventDialog::GetTypeName` | yes |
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
| 22 | `0x140bfccf0` | `UICoupleDanceEventDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140bfcd30` | `UICoupleDanceEventDialog::vfunc_28` | yes |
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
| 48 | `0x140bfe4a0` | `UICoupleDanceEventDialog::vfunc_48` | - |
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
| 67 | `0x140bfcc80` | `UICoupleDanceEventDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x140bfd300` | `UICoupleDanceEventDialog::vfunc_71` | yes |
| 72 | `0x140bfcc50` | `UICoupleDanceEventDialog::vfunc_72` | yes |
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

### Vftable `0x142df91b0` · subobject +0x18 · 1 slots

COL `0x143265f00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bfd4d0` | `UICoupleDanceEventDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2294`

## UICubeUGCHead

**class** · size 0x90 (pin) · bases `UIObject` (source) · vftable `0x142f9d000` · source `src/ms2/client/ms2/uicubeugchead.h:10` · status partial

TD `0x143a98aa8` · 2 RTTI vftables, 54 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `Unk_UgcCell` | `m_68` | the cell |
| - | `int` | `m_pad_74` |  |
| +0x78 | `CStringW` | `m_78` | the cube's name |
| +0x80 | `int` | `m_80` | shown |
| +0x84 | `int` | `m_84` | texts dirty |
| +0x88 | `int` | `m_88` | cube id |
| +0x8c | `int` | `m_8c` | cube kind |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1419065a0` | `virtual CString GetTypeName()` |
| 2 | own | `vfunc_2` | `0x141906730` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x141906790` | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | `0x141906a80` | `virtual void vfunc_15()` |
| 28 | own | `vfunc_28` | `0x141906b10` | `virtual int vfunc_28(const`<br>`char* szMethod, const Scaleform:`<br>`:GFx::Value* pArgs, unsigned`<br>`int nArgs)` |
| 41 | own | `vfunc_41` | `0x141906d20` | `virtual void vfunc_41(const`<br>`Scaleform::GFx::Value& root)` |
| 52 | own | `vfunc_52` | `0x1419067d0` | `virtual void vfunc_52()` |

### Vftable `0x142f9d000` · subobject +0x0 · 53 slots

COL `0x1432bea78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141906dc0` | `UICubeUGCHead::~UICubeUGCHead` | - |
| 1 | `0x1419065a0` | `UICubeUGCHead::GetTypeName` | yes |
| 2 | `0x141906730` | `UICubeUGCHead::vfunc_2` | yes |
| 3 | `0x141906790` | `UICubeUGCHead::vfunc_3` | yes |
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
| 15 | `0x141906a80` | `UICubeUGCHead::vfunc_15` | yes |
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
| 28 | `0x141906b10` | `UICubeUGCHead::vfunc_28` | yes |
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
| 41 | `0x141906d20` | `UICubeUGCHead::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141906e00` | `UICubeUGCHead::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x1419067d0` | `UICubeUGCHead::vfunc_52` | yes |

### Vftable `0x142f9d1b0` · subobject +0x18 · 1 slots

COL `0x1432beb10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_tail.h:73`

## UICutSceneCinematic

**class** · size 0x148 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142f9dd90` · source `src/ms2/client/ms2/uicutscenecinematic.h:25` · status full

RTTI `UICutSceneCinematic` · TD `0x143a88478` · 2 RTTI vftables, 53 slots · 52 recovered slots · flags: rtti-vftables

> // UICutSceneCinematic ("CutSceneCinematic", UI type id 0x4e52, RTTI .?AVUICutSceneCinematic@@, 0x148 bytes): the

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
| +0x70 | `int` | `m_nMode` | 1 cinematic, 2 opening,<br>3 intro |
| +0x74 | `int` | `m_nCinematicId` |  |
| +0x78 | `CStringW` | `m_strText` |  |
| +0x80 | `bool` | `m_bOpening` |  |
| +0x88 | `CStringW` | `m_strSkipKey` | the key name shown on<br>the skip button |
| +0x90 | `CStringW` | `m_strSkipLabel` |  |
| +0x98 | `MS2Ptr<CinematicTalk>` | `m_spTalk` | the line on screen |
| +0xa8 | `MS2Ptr<ASMovieClip>` | `m_spSkip` | m_skip |
| +0xb8 | `unsigned` | `m_nTalkEnd` | tick the line goes away |
| +0xbc | `int` | `m_nVoice` | voice handle of the line |
| +0xc0 | `ATL::CAtlList<MS2Ptr<`<br>`CinematicTalk> >` | `m_talks` |  |
| +0xf0 | `ATL::CAtlMap<int,`<br>`MS2Ptr<BalloonGroup> >` | `m_groups` | by actor id |
| +0x138 | `int` | `m_nSkipState` | 0 none, 1 scene, 2 state |
| +0x13c | `bool` | `m_bSkipped` |  |
| +0x140 | `CString` | `m_strSkipMsg` | the confirm message<br>suffix |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UICutSceneCinematic` | `0x1419072a0` | `virtual`<br>`~UICutSceneCinematic(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141907520` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x1419075c0` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141907630` | `virtual void vfunc_3(`<br>`)` |
| 13 | own | `vfunc_13` | `0x141907c80` | `virtual int vfunc_13(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x141907720` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141907b20` | `virtual void vfunc_26(`<br>`)` |
| 41 | own | `vfunc_41` | `0x14190b060` | `virtual void vfunc_41(`<br>`const Scaleform::`<br>`GFx::Value& root)` |
| 43 | own | `vfunc_43` | `0x141907b60` | `virtual void vfunc_43(`<br>`)` |

### Vftable `0x142f9dd90` · subobject +0x0 · 52 slots

COL `0x1432beb38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14190c5d0` | `UICutSceneCinematic::~UICutSceneCinematic` | yes |
| 1 | `0x141907520` | `UICutSceneCinematic::GetTypeName` | yes |
| 2 | `0x1419075c0` | `UICutSceneCinematic::vfunc_2` | yes |
| 3 | `0x141907630` | `UICutSceneCinematic::vfunc_3` | yes |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x1422dc4e0` | `UISwfEntity::vfunc_11` | - |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x141907c80` | `UICutSceneCinematic::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141907720` | `UICutSceneCinematic::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141907b20` | `UICutSceneCinematic::vfunc_26` | yes |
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
| 41 | `0x14190b060` | `UICutSceneCinematic::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x141907b60` | `UICutSceneCinematic::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14190ce80` | `UICutSceneCinematic::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142f9df38` · subobject +0x18 · 1 slots

COL `0x1432bebd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:304`, `src/ms2/client/ms2/usercommandcli.cpp:617`

*Nested types:* `BalloonTalk`, `CinematicTalk`, `BalloonGroup`

## UICutSceneMovie

**class** · size 0xa8 (pin) · bases `UIVideoContents` (source) · vftable `0x142f9e518` · source `src/ms2/client/ms2/uicutscenemovie.h:17` · status full

RTTI `UICutSceneMovie` · TD `0x143a88cd0` · 2 RTTI vftables, 56 slots · 55 recovered slots · flags: rtti-vftables

> // with a skip button ("m_exit"). RTTI .?AVUICutSceneMovie@@, 0xa8 bytes, vftables 0x142f9e518 (55 slots) and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIVideoContents` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `bool` | `m_bIntroStory` | path is<br>Common/MS2IntroStory.usm |
| +0x7c | `int` | `m_bPlayPending` | play requested before the<br>movie was loaded |
| +0x80 | `bool` | `m_bSoundFaded` |  |
| +0x84 | `int` | `m_nCutSceneId` | sent to the server when the<br>user skips |
| +0x88 | `MS2Ptr<ASButton>` | `m_pExit` | "m_exit" |
| +0x98 | `int` | `m_nSceneId` |  |
| +0xa0 | `CString` | `m_strScenePath` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UICutSceneMovie` | - | `virtual`<br>`~UICutSceneMovie()` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(`<br>`)` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`)` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(`<br>`)` |
| 17 | own | `vfunc_17` | - | `virtual bool vfunc_17(`<br>`)` |
| 20 | own | `OnLoadInit` | - | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30(`<br>`const CString& a1,`<br>`const CString& a2,`<br>`const CString& a3)` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31(`<br>`const CString& a1,`<br>`float a2, const void*`<br>`a3)` |
| 52 | own | `vfunc_52` | - | `virtual int vfunc_52(`<br>`const CString&`<br>`strPath, float`<br>`fVolume)` |
| 53 | own | `vfunc_53` | - | `virtual int vfunc_53(`<br>`)` |
| 0 | IMessageListener | `OnMessage` | - | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |

### Vftable `0x142f9e518` · subobject +0x0 · 55 slots

COL `0x1432bef90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141910430` | `UICutSceneMovie::~UICutSceneMovie` | yes |
| 1 | `0x14190f3b0` | `UICutSceneMovie::GetTypeName` | yes |
| 2 | `0x1422db6c0` | `UISwfEntity::vfunc_2` | - |
| 3 | `0x1422db6d0` | `UISwfEntity::vfunc_3` | - |
| 4 | `0x1422dbac0` | `UISwfEntity::vfunc_4` | - |
| 5 | `0x1422dbad0` | `UISwfEntity::vfunc_5` | - |
| 6 | `0x1422dbae0` | `UISwfEntity::vfunc_6` | - |
| 7 | `0x1422dbaf0` | `UISwfEntity::vfunc_7` | - |
| 8 | `0x1422dbc20` | `UISwfEntity::vfunc_8` | - |
| 9 | `0x1422dbcc0` | `UISwfEntity::vfunc_9` | - |
| 10 | `0x1422dc4d0` | `UISwfEntity::vfunc_10` | - |
| 11 | `0x14190fb40` | `UICutSceneMovie::vfunc_11` | yes |
| 12 | `0x1422dc4f0` | `UISwfEntity::vfunc_12` | - |
| 13 | `0x14190f510` | `UICutSceneMovie::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x14190f600` | `UICutSceneMovie::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x14190fbe0` | `UICutSceneMovie::vfunc_17` | yes |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14190f400` | `UICutSceneMovie::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14190ee90` | `UICutSceneMovie::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14190f070` | `UICutSceneMovie::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x14190f840` | `UICutSceneMovie::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x14190f760` | `UICutSceneMovie::vfunc_30` | yes |
| 31 | `0x14190f7d0` | `UICutSceneMovie::vfunc_31` | yes |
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
| 48 | `0x141910470` | `UICutSceneMovie::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x14190ec00` | `UICutSceneMovie::vfunc_52` | yes |
| 53 | `0x14190ed50` | `UICutSceneMovie::vfunc_53` | yes |
| 54 | `0x14135adc0` | `UIVideoContents::vfunc_54` | yes |

### Vftable `0x142f9e6d8` · subobject +0x18 · 1 slots

COL `0x1432bf030` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14190f980` | `UICutSceneMovie::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:306`

## UIDailyMissionDialog

**class** · size 0x1b8 (pin) · bases `UIDialog`, `UIQuestEventListener`, `UIStatusEventListener` (source) · vftable `0x142df9e00` · source `src/ms2/client/ms2/uidailymissiondialog.h:26` · status partial

RTTI `UIDailyMissionDialog` · TD `0x143a70aa0` · 4 RTTI vftables, 130 slots · flags: offsets-incomplete, rtti-vftables

> // uidailymissiondialog.h - UIDailyMissionDialog (RTTI .?AVUIDailyMissionDialog@@, 0x1b8 bytes, UIDialog +

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIQuestEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `UIStatusEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x188 | `ATL::CAtlArray<CString>` | `m_188` | the slot names of the bound<br>reward items |
| +0x1a8 | `int` | `m_1a8` | the auto open has been done |
| - | `int` | `m_1ac` |  |
| +0x1b0 | `int` | `m_1b0` | the selected group |
| - | `int` | `m_1b4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDailyMissionDialog` | `0x140bff390` | `virtual`<br>`~UIDailyMissionDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140bff660` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140bff950` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140bff990` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 48 | own | `vfunc_48` | `0x140c02f10` | `virtual int`<br>`vfunc_48()` |
| 49 | own | `vfunc_49` | `0x140bffb20` | `virtual void`<br>`vfunc_49(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140bff6b0` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140bff7d0` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x140bff8c0` | `virtual void`<br>`vfunc_72()` |
| 8 | UIQuestEventListener | `vfunc_o178_8` | `0x140bffd70` | `virtual void`<br>`vfunc_o178_8(`<br>`void* pQuest)` |

### Vftable `0x142df9e00` · subobject +0x0 · 84 slots

COL `0x143265ff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c02e60` | `UIDailyMissionDialog::~UIDailyMissionDialog` | yes |
| 1 | `0x140bff660` | `UIDailyMissionDialog::GetTypeName` | yes |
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
| 22 | `0x140bff950` | `UIDailyMissionDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140bff990` | `UIDailyMissionDialog::vfunc_28` | yes |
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
| 48 | `0x140c02f10` | `UIDailyMissionDialog::vfunc_48` | yes |
| 49 | `0x140bffb20` | `UIDailyMissionDialog::vfunc_49` | yes |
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
| 65 | `0x140bff6b0` | `UIDailyMissionDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140bff7d0` | `UIDailyMissionDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140bff8c0` | `UIDailyMissionDialog::vfunc_72` | yes |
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

### Vftable `0x142dfa0a8` · subobject +0x18 · 1 slots

COL `0x1432660c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142dfa0b8` · subobject +0x178 · 13 slots

COL `0x1432660f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c02d80` | `UIDailyMissionDialog::~UIDailyMissionDialog` | yes |
| 1 | `0x140bfc720` | `UIQuestEventListener::vfunc_o178_1` | yes |
| 2 | `0x140c02f20` | `UIQuestEventListener::vfunc_o178_2` | yes |
| 3 | `0x140bfc750` | `UIQuestEventListener::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x140bfc730` | `UIQuestEventListener::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x140bfc740` | `UIQuestEventListener::vfunc_o178_7` | yes |
| 8 | `0x140bffd70` | `UIDailyMissionDialog::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

### Vftable `0x142dfa128` · subobject +0x180 · 32 slots

COL `0x143266118` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c02d8c` | `UIDailyMissionDialog::~UIDailyMissionDialog` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2274`

## UIDamageEffect

**class** · size 0x88 (pin) · bases `UIHeadUpDisplay`, `UIStatusEventListener` (source) · vftable `0x142f9e808` · source `src/ms2/client/ms2/uidamageeffect.h:17` · status partial

RTTI `UIDamageEffect` · TD `0x143a6c118` · 3 RTTI vftables, 85 slots · flags: rtti-vftables

> // UIDamageEffect ("DamageEffect", UI type 0x4e3c, RTTI .?AVUIDamageEffect@@, 0x88 bytes): the red low-HP screen effect.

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
| +0x78 | `int` | `m_nLowHp` | the low-HP flag last sent to the movie |
| +0x7c | `float` | `m_fLowHpPercent` | percentage at or below which it is low<br>(30.0) |
| +0x80 | `float` | `m_fOption80` | option value (10.0), read with the<br>threshold |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDamageEffect` | `0x141910550` | `virtual ~UIDamageEffect(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1419105b0` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_oa0_3` | - | `virtual void vfunc_oa0_3(`<br>`int a1, int a2)` |
| 3 | own | `vfunc_3` | `0x141910600` | `virtual void vfunc_3()` |
| 22 | own | `OnLoadComplete` | `0x141910980` | `virtual void`<br>`OnLoadComplete()` |
| 43 | own | `vfunc_43` | `0x1419108e0` | `virtual void vfunc_43()` |

### Vftable `0x142f9e808` · subobject +0x0 · 52 slots

COL `0x1432bf058` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141910ba0` | `UIDamageEffect::~UIDamageEffect` | yes |
| 1 | `0x1419105b0` | `UIDamageEffect::GetTypeName` | yes |
| 2 | `0x141986cc0` | `UIHeadUpDisplay::vfunc_2` | yes |
| 3 | `0x141910600` | `UIDamageEffect::vfunc_3` | yes |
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
| 22 | `0x141910980` | `UIDamageEffect::OnLoadComplete` | yes |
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
| 43 | `0x1419108e0` | `UIDamageEffect::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141910be0` | `UIDamageEffect::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142f9e9b0` · subobject +0x18 · 1 slots

COL `0x1432bf100` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

### Vftable `0x142f9e9c0` · subobject +0x70 · 32 slots

COL `0x1432bf128` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141910b90` | `UIDamageEffect::~UIDamageEffect` | yes |
| 1 | `0x141b0cc40` | `UIStatusEventListener::vfunc_oa0_1` | yes |
| 2 | `0x140aa6d70` | `UIStatusEventListener::vfunc_oa0_2` | yes |
| 3 | `0x1419107d0` | `UIDamageEffect::vfunc_oa0_3` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/stateobserver.cpp:111`, `src/ms2/client/ms2/uiservice.cpp:1986`

## UIDamageText

**class** · size 0x2c8 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142f9f488` · source `src/ms2/client/ms2/uidamagetext.h:26` · status partial

RTTI `UIDamageText` · TD `0x143a6dec0` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

> // uidamagetext.h - UIDamageText (RTTI .?AVUIDamageText@@, 0x2c8 bytes): the floating damage / heal / exp / meso / item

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
| +0x70 | `CString` | `m_strDamageNode` | "Eff_Damage" |
| +0x78 | `CString` | `m_strBodyNode` | "Eff_Body" |
| +0x80 | `CounterMap` | `m_counter` |  |
| +0xc8 | `CounterMap` | `m_ownerFollowerCounter` |  |
| +0x110 | `DamageList` | `m_ownerFollowers` | the recover numbers |
| +0x140 | `DamageList` | `m_normals` |  |
| +0x170 | `POSITION` | `m_posOwnerFollowers` | last inserted |
| +0x178 | `POSITION` | `m_posNormals` |  |
| +0x180 | `Scaleform::GFx::`<br>`Value` | `m_onNextAni` |  |
| +0x1a0 | `Scaleform::GFx::`<br>`Value` | `m_onJumpAni` |  |
| +0x1c0 | `Scaleform::GFx::`<br>`Value` | `m_onForceRemove` |  |
| +0x1e0 | `MS2Ptr<AScript>` | `m_spDamageEnable` |  |
| +0x1f0 | `MS2Ptr<AScript>` | `m_spDamageGarbage` |  |
| +0x200 | `Scaleform::GFx::`<br>`Value` | `m_loadFont` |  |
| +0x220 | `Scaleform::GFx::`<br>`Value` | `m_unloadFont` |  |
| +0x240 | `MS2Ptr<AScript>` | `m_spDamageText` |  |
| +0x250 | `int` | `m_nLineHeight` |  |
| +0x254 | `int` | `m_nJumpCount` |  |
| +0x258 | `int` | `m_nMaxShown` |  |
| +0x25c | `int` | `m_nMaxList` | m_nMaxShown + 10 |
| +0x260 | `int` | `m_nMaxIndex` | 1000 |
| +0x268 | `Unk_BattleState*` | `m_pBattleOption` |  |
| +0x270 | `Unk_InterfaceState*` | `m_pInterfaceOption` |  |
| +0x278 | `unsigned int` | `m_nLastQueueTime` |  |
| +0x280 | `ATL::CAtlList<`<br>`MS2Ptr<`<br>`DamageQueueParam> >` | `m_queue` |  |
| +0x2b0 | `bool` | `m_bObserver` |  |
| +0x2b8 | `__int64` | `m_nObservedId` |  |
| +0x2c0 | `bool` | `m_bClearing` |  |
| +0x2c4 | `int` | `m_nRepeat` | 1 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDamageText` | `0x141911370` | `virtual ~UIDamageText()` |
| 1 | own | `GetTypeName` | `0x1419114d0` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x141911520` | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | `0x141911a70` | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | `0x141917a90` | `virtual void vfunc_16()` |
| 22 | own | `OnLoadComplete` | `0x141911550` | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x141911d10` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141911c20` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 41 | own | `vfunc_41` | `0x141917a20` | `virtual void vfunc_41(`<br>`const Scaleform::GFx::`<br>`Value& root)` |
| 43 | own | `vfunc_43` | `0x141911c70` | `virtual void vfunc_43()` |

### Vftable `0x142f9f488` · subobject +0x0 · 52 slots

COL `0x1432bf150` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141918760` | `UIDamageText::~UIDamageText` | yes |
| 1 | `0x1419114d0` | `UIDamageText::GetTypeName` | yes |
| 2 | `0x141986cc0` | `UIHeadUpDisplay::vfunc_2` | yes |
| 3 | `0x141911520` | `UIDamageText::vfunc_3` | yes |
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
| 15 | `0x141911a70` | `UIDamageText::vfunc_15` | yes |
| 16 | `0x141917a90` | `UIDamageText::vfunc_16` | yes |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141911550` | `UIDamageText::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141911d10` | `UIDamageText::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x141911c20` | `UIDamageText::vfunc_28` | yes |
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
| 41 | `0x141917a20` | `UIDamageText::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x141911c70` | `UIDamageText::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141919060` | `UIDamageText::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142f9f630` · subobject +0x18 · 1 slots

COL `0x1432bf1f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:1985`

*Nested types:* `DamageInfo`, `CounterInfo`, `DamageQueueParam`

## UIDarkStreamResultDialog

**class** · size 0x1b8 (pin) · bases `UIDialog` (source) · vftable `0x142e75ef8` · source `src/ms2/client/ms2/uidarkstreamresultdialog.h:20` · status partial

RTTI `UIDarkStreamResultDialog` · TD `0x143a7dee8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidarkstreamresultdialog.h - UIDarkStreamResultDialog (RTTI .?AVUIDarkStreamResultDialog@@, 0x1b8 bytes: UIDialog +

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
| +0x178 | `int` | `m_nValue0` | the five result numbers<br>read from the packet |
| +0x17c | `int` | `m_nValue1` |  |
| +0x180 | `int` | `m_nValue2` |  |
| +0x184 | `int` | `m_nValue3` |  |
| +0x188 | `int` | `m_nValue4` |  |
| +0x18c | `bool` | `m_bPending` | the result arrived<br>before the movie loaded |
| +0x18d | `bool` | `m_bMode` |  |
| +0x190 | `std::vector<`<br>`ItemEntity>` | `m_items` | the reward items |
| +0x1a8 | `CString` | `m_strBagId` | name of the item bag<br>shown by the swf |
| +0x1b0 | `CString` | `m_strRankingUrl` | "maview:/rank/darkstream" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDarkStreamResultDialog` | `0x140f346e0` | `virtual`<br>`~UIDarkStreamResultDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f34760` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f347b0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140f34810` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x140f35330` | `virtual int vfunc_48(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140f348c0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e75ef8` · subobject +0x0 · 84 slots

COL `0x14327f680` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f352f0` | `UIDarkStreamResultDialog::`<br>`~UIDarkStreamResultDialog` | yes |
| 1 | `0x140f34760` | `UIDarkStreamResultDialog::GetTypeName` | yes |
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
| 22 | `0x140f347b0` | `UIDarkStreamResultDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f34930` | `UIDarkStreamResultDialog::vfunc_28` | yes |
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
| 43 | `0x140f34810` | `UIDarkStreamResultDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140f35330` | `UIDarkStreamResultDialog::vfunc_48` | yes |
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
| 67 | `0x140f348c0` | `UIDarkStreamResultDialog::vfunc_67` | yes |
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

### Vftable `0x142e761a0` · subobject +0x18 · 1 slots

COL `0x14327f720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1061`, `src/ms2/client/ms2/uiservice.cpp:2186`

## UIDarkStreamScoreDialog

**class** · size 0x188 (pin) · bases `UIScoreDialog` (source) · vftable `0x142e76518` · source `src/ms2/client/ms2/uidarkstreamscoredialog.h:27` · status partial

RTTI `UIDarkStreamScoreDialog` · TD `0x143a7df40` · 2 RTTI vftables, 87 slots · flags: rtti-vftables

> // two new virtual slots, 84 and 85) and UIDarkStreamScoreDialog (RTTI .?AVUIDarkStreamScoreDialog@@, 0x188 bytes), the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIScoreDialog` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nScore` |  |
| +0x17c | `int` | `m_nOffsetY` | added to 0x82 as the root's y |
| +0x180 | `int` | `m_nAlign` | 1; first argument of the root's vfunc_2 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDarkStreamScoreDialog` | `0x140f353f0` | `virtual`<br>`~UIDarkStreamScoreDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f35430` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f35550` | `virtual void`<br>`OnLoadComplete()` |
| 43 | own | `vfunc_43` | `0x140f35480` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x140f35880` | `virtual int vfunc_48(`<br>`)` |
| 84 | own | `vfunc_84` | `0x140f35590` | `virtual void vfunc_84(`<br>`int nScore)` |
| 85 | own | `vfunc_85` | `0x140f355d0` | `virtual void vfunc_85(`<br>`)` |

### Vftable `0x142e76518` · subobject +0x0 · 86 slots

COL `0x14327f810` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f35800` | `UIDarkStreamScoreDialog::`<br>`~UIDarkStreamScoreDialog` | yes |
| 1 | `0x140f35430` | `UIDarkStreamScoreDialog::GetTypeName` | yes |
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
| 22 | `0x140f35550` | `UIDarkStreamScoreDialog::OnLoadComplete` | yes |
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
| 43 | `0x140f35480` | `UIDarkStreamScoreDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140f35880` | `UIDarkStreamScoreDialog::vfunc_48` | yes |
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
| 84 | `0x140f35590` | `UIDarkStreamScoreDialog::vfunc_84` | yes |
| 85 | `0x140f355d0` | `UIDarkStreamScoreDialog::vfunc_85` | yes |

### Vftable `0x142e767d0` · subobject +0x18 · 1 slots

COL `0x14327f8b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1053`, `src/ms2/client/ms2/uiservice.cpp:2185`

## UIDebuggingDialog

**class** · size 0x1d0 (pin) · bases `UIDialog` (source) · vftable `0x142ed0920` · source `src/ms2/client/ms2/uidebuggingdialog.h:17` · status partial

RTTI `UIDebuggingDialog` · TD `0x143a85518` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidebuggingdialog.h - UIDebuggingDialog (RTTI .?AVUIDebuggingDialog@@, 0x1d0 bytes, UI type 0x4eb0, swf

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
| +0x178 | `int` | `m_bPicking` | waiting for a click on an npc |
| +0x180 | `Timer` | `m_timer` |  |
| +0x1b8 | `int` | `m_nTargetId` | object id of the picked npc |
| +0x1bc | `int` | `m_nMarkerId` | id of its marker effect |
| +0x1c0 | `Unk_UVPickerPtr` | `m_spPicker` | the UV picker (created on load) |
| +0x1c8 | `int` | `m_bClear` | the text fields are empty |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDebuggingDialog` | `0x141284ea0` | `virtual`<br>`~UIDebuggingDialog()` |
| 1 | own | `GetTypeName` | `0x141284f30` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141284f80` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x1412850c0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 33 | own | `vfunc_33` | `0x141285130` | `virtual void vfunc_33(`<br>`void* p, float fX, float`<br>`fY)` |
| 67 | own | `vfunc_67` | `0x141285690` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x1412856d0` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142ed0920` · subobject +0x0 · 84 slots

COL `0x14328ea88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412862a0` | `UIDebuggingDialog::~UIDebuggingDialog` | yes |
| 1 | `0x141284f30` | `UIDebuggingDialog::GetTypeName` | yes |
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
| 22 | `0x141284f80` | `UIDebuggingDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1412850c0` | `UIDebuggingDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x141925c10` | `UIDialog::vfunc_32` | yes |
| 33 | `0x141285130` | `UIDebuggingDialog::vfunc_33` | yes |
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
| 48 | `0x1412862e0` | `UIDebuggingDialog::vfunc_48` | - |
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
| 67 | `0x141285690` | `UIDebuggingDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x1412856d0` | `UIDebuggingDialog::vfunc_72` | yes |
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

### Vftable `0x142ed0bc8` · subobject +0x18 · 1 slots

COL `0x14328eb28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2067`

## UIDebugGuideDialog

**class** · size 0x200 (pin) · bases `UIDialog` (source) · vftable `0x142ed1ae0` · source `src/ms2/client/ms2/uidebugguidedialog.h:70` · status partial

TD `0x143a85688` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `MS2Ptr<`<br>`ASScrollingList>` | `m_leftList` | "m_leftList" |
| +0x188 | `MS2Ptr<`<br>`ASScrollingList>` | `m_rightList` | "m_rightList" |
| +0x198 | `MS2Ptr<ASMovieClip>` | `m_movie` | (double click) |
| +0x1a8 | `MS2Ptr<ASButton>` | `m_unused` |  |
| +0x1b8 | `MS2Ptr<ASButton>` | `m_executeButton` | "m_executeButton" |
| +0x1c8 | `MS2Ptr<ASButton>` | `m_multiExecuteButton` | "m_multiExecuteButton" |
| +0x1d8 | `MS2Ptr<ASTextInput>` | `m_input` | "m_input" |
| +0x1e8 | `std::vector<`<br>`Unk_DebugGuideGroup>` | `m_groups` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDebugGuideDialog` | `0x141286a10` | `virtual`<br>`~UIDebugGuideDialog()` |
| 1 | own | `GetTypeName` | `0x141286ba0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141287bf0` | `virtual int vfunc_13(`<br>`)` |
| 20 | own | `OnLoadInit` | `0x141286bf0` | `virtual void`<br>`OnLoadInit()` |
| 26 | own | `vfunc_26` | `0x141287b50` | `virtual void vfunc_26(`<br>`)` |

### Vftable `0x142ed1ae0` · subobject +0x0 · 84 slots

COL `0x14328eb50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14128c9b0` | `UIDebugGuideDialog::~UIDebugGuideDialog` | yes |
| 1 | `0x141286ba0` | `UIDebugGuideDialog::GetTypeName` | yes |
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
| 13 | `0x141287bf0` | `UIDebugGuideDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141286bf0` | `UIDebugGuideDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141287b50` | `UIDebugGuideDialog::vfunc_26` | yes |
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
| 48 | `0x14128c9f0` | `UIDebugGuideDialog::vfunc_48` | - |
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

### Vftable `0x142ed1d88` · subobject +0x18 · 1 slots

COL `0x14328ebf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2054`

## UIDebugPacketDialog

**class** · size 0x380 (pin) · bases `UIDialog` (source) · vftable `0x142ed25c0` · source `src/ms2/client/ms2/uidebugpacketdialog.h:34` · status partial

RTTI `UIDebugPacketDialog` · TD `0x143a857d0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidebugpacketdialog.h - UIDebugPacketDialog (RTTI .?AVUIDebugPacketDialog@@, 0x380 bytes, UI type 0x4ecc, swf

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
| +0x178 | `MS2Ptr<ASButton>` | `m_178` | (never bound) |
| +0x188 | `MS2Ptr<ASButton>` | `m_execute` | "m_execute" |
| +0x198 | `MS2Ptr<ASTextInput>` | `m_id` | "m_id" |
| +0x1a8 | `MS2Ptr<ASTextInput>` | `m_loopCount` | "m_loopCount" |
| +0x1b8 | `MS2Ptr<ASTextInput>` | `m_loopDelay` | "m_loopDelay" |
| +0x1c8 | `MS2Ptr<ASTextInput>` | `m_value[5]` | "m_param<n>.m_value" |
| +0x218 | `MS2Ptr<`<br>`ASDropdownMenu>` | `m_type[5]` | "m_param<n>.m_type" |
| +0x268 | `MS2Ptr<ASMovieClip>` | `m_movie` | (double click) |
| +0x278 | `COutPacket` | `m_packet` | the fixed packet |
| +0x2b0 | `int` | `m_nRemain` | sends left |
| +0x2b4 | `int` | `m_nDelay` |  |
| +0x2b8 | `unsigned int` | `m_nNext` | time of the next send |
| +0x2bc | `int` | `m_nId` | packet id |
| +0x2c0 | `MS2Ptr<ASButton>` | `m_executeRandom` | "m_executeRandom" |
| +0x2d0 | `MS2Ptr<ASTextInput>` | `m_randomStart` | "m_randomStart" |
| +0x2e0 | `MS2Ptr<ASTextInput>` | `m_randomEnd` | "m_randomEnd" |
| +0x2f0 | `MS2Ptr<ASTextInput>` | `m_randomLoopCount` | "m_randomLoopCount" |
| +0x300 | `MS2Ptr<ASTextInput>` | `m_randomLoopDelay` | "m_randomLoopDelay" |
| +0x310 | `MS2Ptr<ASTextInput>` | `m_randomLoopLength` | "m_randomLoopLength" |
| +0x320 | `MS2Ptr<ASTextField>` | `m_randomRemain` | "m_randomRemain" |
| +0x330 | `MS2Ptr<Unk_DpCheck>` | `m_ignoreAdminPacket` | "m_ignoreAdminPacket" |
| +0x340 | `MS2Ptr<ASButton>` | `m_usePacketCount` | "m_usePacketCount" |
| +0x350 | `MS2Ptr<ASButton>` | `m_usePostClose` | "m_usePostClose" |
| +0x360 | `Unk_DpRange` | `m_range` | random packet ids |
| +0x368 | `int` | `m_nRandomRemain` |  |
| +0x36c | `int` | `m_nRandomLength` |  |
| +0x370 | `int` | `m_nRandomDelay` |  |
| +0x374 | `unsigned int` | `m_nRandomNext` |  |
| +0x378 | `bool` | `m_bPacketCounter` |  |
| +0x379 | `bool` | `m_bCloseFromPacket` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x14128fb80` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x14128fbd0` | `virtual void OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141290d80` | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x141290c90` | `virtual void vfunc_26()` |
| 72 | own | `vfunc_72` | `0x141290e20` | `virtual void vfunc_72()` |

### Vftable `0x142ed25c0` · subobject +0x0 · 84 slots

COL `0x14328ee70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141291ee0` | `UIDebugPacketDialog::~UIDebugPacketDialog` | - |
| 1 | `0x14128fb80` | `UIDebugPacketDialog::GetTypeName` | yes |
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
| 20 | `0x14128fbd0` | `UIDebugPacketDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141290d80` | `UIDebugPacketDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141290c90` | `UIDebugPacketDialog::vfunc_26` | yes |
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
| 48 | `0x141291f70` | `UIDebugPacketDialog::vfunc_48` | - |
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
| 72 | `0x141290e20` | `UIDebugPacketDialog::vfunc_72` | yes |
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

### Vftable `0x142ed2868` · subobject +0x18 · 1 slots

COL `0x14328ef10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2055`

## UIDebugTooltip

**class** · size 0xa0 (pin) · bases `UIObject` (source) · vftable `0x142f9f868` · source `src/ms2/client/ms2/uidebugtooltip.h:9` · status full

RTTI `UIDebugTooltip` · TD `0x143a98e38` · 2 RTTI vftables, 54 slots · 53 recovered slots · flags: offsets-incomplete, rtti-vftables

> // uidebugtooltip.h - UIDebugTooltip (RTTI .?AVUIDebugTooltip@@, 0xa0 bytes, UIObject): the small world-anchored debug

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `int` | `m_68` | 1: follows the world anchor (portal.cpp writes<br>it directly) |
| +0x6c | `Vector3` | `m_6c` | world anchor (starts as the zero point<br>DAT_143b01a60) |
| +0x78 | `int` | `m_78` | shown |
| +0x7c | `int` | `m_7c` | texts dirty |
| +0x80 | `int` | `m_80` | additional text visible |
| - | `int` | `m_pad_84` |  |
| +0x88 | `CStringW` | `m_88` | main text |
| +0x90 | `CStringW` | `m_90` | additional text |
| +0x98 | `CString` | `m_98` | name given to the ctor |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDebugTooltip` | `0x14191a920` | `virtual ~UIDebugTooltip(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14191a9a0` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_2` | `0x14191ad10` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x14191ad60` | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | `0x14191b060` | `virtual void vfunc_15()` |
| 28 | own | `vfunc_28` | `0x14191b0f0` | `virtual int vfunc_28(`<br>`const char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 41 | own | `vfunc_41` | `0x14191b2c0` | `virtual void vfunc_41(`<br>`const Scaleform::GFx::`<br>`Value& root)` |
| 52 | own | `vfunc_52` | `0x14191ada0` | `virtual void vfunc_52()` |

### Vftable `0x142f9f868` · subobject +0x0 · 53 slots

COL `0x1432bf398` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14191b330` | `UIDebugTooltip::~UIDebugTooltip` | yes |
| 1 | `0x14191a9a0` | `UIDebugTooltip::GetTypeName` | yes |
| 2 | `0x14191ad10` | `UIDebugTooltip::vfunc_2` | yes |
| 3 | `0x14191ad60` | `UIDebugTooltip::vfunc_3` | yes |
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
| 15 | `0x14191b060` | `UIDebugTooltip::vfunc_15` | yes |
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
| 28 | `0x14191b0f0` | `UIDebugTooltip::vfunc_28` | yes |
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
| 41 | `0x14191b2c0` | `UIDebugTooltip::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14191b370` | `UIDebugTooltip::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x14191ada0` | `UIDebugTooltip::vfunc_52` | yes |

### Vftable `0x142f9fa18` · subobject +0x18 · 1 slots

COL `0x1432bf430` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_4.cpp:211`

## UIDecoEditDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142f9fd48` · source `src/ms2/client/ms2/uidecoeditdialog.h:16` · status partial

RTTI `UIDecoEditDialog` · TD `0x143a98e60` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // uidecoeditdialog.h - UIDecoEditDialog (RTTI .?AVUIDecoEditDialog@@, 0x178 bytes, UIDialog, UI id 0x4e2c,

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
| 0 | own | `~UIDecoEditDialog` | `0x14191c4f0` | `virtual`<br>`~UIDecoEditDialog() =`<br>`default` |
| 1 | own | `GetTypeName` | `0x14191b3d0` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x14191b490` | `virtual void OnLoadInit(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x14191b420` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x14191b460` | `virtual void vfunc_67()` |

### Vftable `0x142f9fd48` · subobject +0x0 · 84 slots

COL `0x1432bf458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14191c5f0` | `UIDecoEditDialog::~UIDecoEditDialog` | yes |
| 1 | `0x14191b3d0` | `UIDecoEditDialog::GetTypeName` | yes |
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
| 20 | `0x14191b490` | `UIDecoEditDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14191b860` | `UIDecoEditDialog::vfunc_28` | yes |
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
| 48 | `0x14191c6a0` | `UIDecoEditDialog::vfunc_48` | - |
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
| 65 | `0x14191b420` | `UIDecoEditDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x14191b460` | `UIDecoEditDialog::vfunc_67` | yes |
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

### Vftable `0x142f9fff0` · subobject +0x18 · 1 slots

COL `0x1432bf4f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2045`

## UIDevelopDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142ed2e28` · source `src/ms2/client/ms2/uidevelopdialog.h:17` · status partial

RTTI `UIDevelopDialog` · TD `0x143a85800` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // height / period inputs. RTTI .?AVUIDevelopDialog@@, 0x188 bytes (vftables 0x142f5c1f8 and the IMessageListener one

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
| +0x178 | `bool` | `m_bShowInstancing` |  |
| +0x179 | `bool` | `m_bOneInstancing` |  |
| +0x17a | `bool` | `m_bPropertyVisualizer` |  |
| +0x17c | `float` | `m_fDropItemHeight` |  |
| +0x180 | `float` | `m_fDropItemPeriod` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDevelopDialog` | `0x141292150` | `virtual ~UIDevelopDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141292190` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x1412921e0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned int`<br>`nArgs)` |

### Vftable `0x142ed2e28` · subobject +0x0 · 84 slots

COL `0x14328efb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141293b50` | `UIDevelopDialog::~UIDevelopDialog` | yes |
| 1 | `0x141292190` | `UIDevelopDialog::GetTypeName` | yes |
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
| 22 | `0x1412921e0` | `UIDevelopDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1412924f0` | `UIDevelopDialog::vfunc_28` | yes |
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
| 48 | `0x141293c90` | `UIDevelopDialog::vfunc_48` | - |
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

### Vftable `0x142ed30d0` · subobject +0x18 · 1 slots

COL `0x14328f058` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2068`

## UIDialog

**class** · size 0x178 (pin) · bases `UIObject` (source) · vftable `0x142fa1638` · source `src/ms2/client/ms2/uidialog.h:30` · status partial

RTTI `UIDialog` · TD `0x143a6ed10` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidialog.h - UIDialog (RTTI .?AVUIDialog@@, 0x178 bytes), the base of ~320 dialogs. Recovered with ?\uidialog.cpp

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `int` | `m_68` | 1; 1 = closed (vfunc_67 sets,<br>vfunc_65 clears) |
| +0x6c | `int` | `m_6c` | vfunc_63/vfunc_64 |
| +0x70 | `int` | `m_70` | vfunc_76/vfunc_77 |
| +0x74 | `int` | `m_74` | "editAlign"; vfunc_6 |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` | 1; 0 = also save width/height |
| +0x80 | `int` | `m_80` | 1; save/load the "transform" |
| +0x84 | `int` | `m_84` | vfunc_57 |
| +0x88 | `int` | `m_88` | vfunc_58 |
| +0x8c | `int` | `m_8c` | 1; vfunc_61 |
| +0x90 | `MS2Ptr<ASDialog>` | `m_90` | the movie root as an ASDialog<br>(vfunc_41; "m_openTween" lives<br>here) |
| +0xa0 | `std::bitset<4>` | `m_a0` | flags (FUN_1419244c0 /<br>FUN_141925e70) |
| +0xa8 | `std::vector<MS2Ptr<`<br>`ASUIComponent> >` | `m_a8` | bound buttons (FUN_1419264e0 /<br>FUN_141926180), cleaned in<br>vfunc_26 |
| +0xc0 | `int` | `m_c0` | 2; open state (0 open, 2<br>closed) |
| +0xc4 | `int` | `m_c4` | open/close tweens enabled<br>(FUN_141924170) |
| +0xc8 | `CString` | `m_c8` |  |
| +0xd0 | `CString` | `m_d0` |  |
| +0xd8 | `NiPoint2` | `m_d8` | remembered position (vfunc_66;<br>reset to efd::Point2<br>0x143b02320) |
| +0xe0 | `int` | `m_e0` | 4; manager layer<br>(FUN_1422d4780/FUN_1422d48f0) |
| +0xe8 | `TiXmlDocument` | `m_e8` | "<name>.xml" (vfunc_4 /<br>vfunc_5) |
| +0x158 | `int` | `m_158` | vfunc_59 |
| +0x15c | `int` | `m_15c` |  |
| +0x160 | `int` | `m_160` |  |
| +0x164 | `int` | `m_164` | nonzero: register in the<br>global dialog list<br>(0x143af2258) |
| +0x168 | `bool` | `m_168` | 1; FUN_141926960/FUN_141926980 |
| +0x170 | `CString` | `m_170` | FUN_1419265e0 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDialog` | `0x141923420` | `virtual ~UIDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1419234e0` | `virtual CString`<br>`GetTypeName()` |
| 4 | own | `vfunc_4` | `0x1419237c0` | `virtual int`<br>`vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141923a70` | `virtual int`<br>`vfunc_5()` |
| 6 | own | `vfunc_6` | `0x1419237a0` | `virtual int`<br>`vfunc_6()` |
| 8 | own | `vfunc_8` | `0x141924780` | `virtual void`<br>`vfunc_8(int`<br>`nVisible)` |
| 9 | own | `vfunc_9` | `0x1419247b0` | `virtual int`<br>`vfunc_9()` |
| 13 | own | `vfunc_13` | `0x141925900` | `virtual int`<br>`vfunc_13()` |
| 17 | own | `vfunc_17` | `0x1419254f0` | `virtual bool`<br>`vfunc_17()` |
| 18 | own | `vfunc_18` | `0x141925330` | `virtual void`<br>`vfunc_18()` |
| 22 | own | `OnLoadComplete` | `0x141925130` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141925250` | `virtual void`<br>`vfunc_26()` |
| 27 | own | `vfunc_27` | `0x1419252f0` | `virtual void`<br>`vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 32 | own | `vfunc_32` | `0x141925c10` | `virtual void`<br>`vfunc_32(void* p,`<br>`float x, float y)` |
| 41 | own | `vfunc_41` | `0x141925c50` | `virtual void`<br>`vfunc_41(const`<br>`Scaleform::GFx:`<br>`:Value& root)` |
| 42 | own | `vfunc_42` | `0x141925d60` | `virtual void`<br>`vfunc_42(`<br>`GfxException*`<br>`pException)` |
| 43 | own | `vfunc_43` | `0x1419257b0` | `virtual void`<br>`vfunc_43()` |
| 52 | own | `vfunc_52` | `0x141923530` | `virtual int`<br>`vfunc_52()` |
| 53 | own | `vfunc_53` | `0x141923c90` | `virtual int`<br>`vfunc_53(void*`<br>`pCfg)` |
| 54 | own | `vfunc_54` | `0x141923ed0` | `virtual int`<br>`vfunc_54(void*`<br>`pCfg)` |
| 55 | own | `vfunc_55` | `0x1419247d0` | `virtual int`<br>`vfunc_55()` |
| 56 | own | `vfunc_56` | `0x141924810` | `virtual int`<br>`vfunc_56()` |
| 57 | own | `vfunc_57` | `0x141924830` | `virtual int`<br>`vfunc_57()` |
| 58 | own | `vfunc_58` | `0x141924850` | `virtual int`<br>`vfunc_58()` |
| 59 | own | `vfunc_59` | `0x141924870` | `virtual int`<br>`vfunc_59()` |
| 60 | own | `vfunc_60` | `0x141924890` | `virtual int`<br>`vfunc_60()` |
| 61 | own | `vfunc_61` | `0x1419248e0` | `virtual void`<br>`vfunc_61(int n)` |
| 62 | own | `vfunc_62` | `0x141924900` | `virtual void`<br>`vfunc_62(int`<br>`nWidth, int`<br>`nHeight)` |
| 63 | own | `vfunc_63` | `0x1419249d0` | `virtual void`<br>`vfunc_63(int n)` |
| 64 | own | `vfunc_64` | `0x1419249f0` | `virtual int`<br>`vfunc_64()` |
| 65 | own | `vfunc_65` | `0x141924a10` | `virtual int`<br>`vfunc_65()` |
| 66 | own | `vfunc_66` | `0x141924cb0` | `virtual void`<br>`vfunc_66()` |
| 67 | own | `vfunc_67` | `0x141924d70` | `virtual void`<br>`vfunc_67()` |
| 68 | own | `vfunc_68` | `0x141924df0` | `virtual void`<br>`vfunc_68()` |
| 69 | own | `vfunc_69` | `0x141924fa0` | `virtual void`<br>`vfunc_69()` |
| 70 | own | `vfunc_70` | `0x141924fe0` | `virtual void`<br>`vfunc_70()` |
| 71 | own | `vfunc_71` | `0x141925020` | `virtual int`<br>`vfunc_71()` |
| 72 | own | `vfunc_72` | `0x141925030` | `virtual void`<br>`vfunc_72()` |
| 73 | own | `vfunc_73` | `0x141925040` | `virtual int`<br>`vfunc_73()` |
| 74 | own | `vfunc_74` | `0x141925100` | `virtual int`<br>`vfunc_74(int a1,`<br>`void* p2, void* p3)` |
| 75 | own | `vfunc_75` | `0x141925120` | `virtual bool`<br>`vfunc_75()` |
| 76 | own | `vfunc_76` | `0x141925670` | `virtual void`<br>`vfunc_76()` |
| 77 | own | `vfunc_77` | `0x141925690` | `virtual void`<br>`vfunc_77()` |
| 78 | own | `vfunc_78` | `0x141925720` | `virtual void`<br>`vfunc_78()` |
| 79 | own | `vfunc_79` | `0x1419259c0` | `virtual void`<br>`vfunc_79(void* p)` |
| 80 | own | `vfunc_80` | `0x1419259e0` | `virtual void`<br>`vfunc_80(void* p)` |
| 81 | own | `vfunc_81` | `0x141925be0` | `virtual void`<br>`vfunc_81()` |
| 82 | own | `vfunc_82` | `0x141925bf0` | `virtual int`<br>`vfunc_82()` |
| 83 | own | `vfunc_83` | `0x141925dc0` | `virtual void`<br>`vfunc_83()` |
| 0 | IMessageListener | `OnMessage` | `0x141925a00` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fa1638` · subobject +0x0 · 84 slots

COL `0x1432bf748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141927340` | `UIDialog::~UIDialog` | yes |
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

### Vftable `0x142fa18e0` · subobject +0x18 · 1 slots

COL `0x1432bf770` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

## UIDialogCenterDialog

**class** · size 0x240 (pin) · bases `UIDialog` (source) · vftable `0x142ed3b00` · source `src/ms2/client/ms2/uidialogcenterdialog.h:22` · status partial

TD `0x143a6eb38` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `ATL::CAtlArray<MS2Ptr<`<br>`Unk_140acd6e0> >` | `m_buttons` |  |
| +0x198 | `ATL::CAtlMap<CString,`<br>`unsigned __int64>` | `m_map` |  |
| +0x1e0 | `CLockCriticalSection` | `m_lock` |  |
| +0x210 | `ATL::CRBMap<CString,`<br>`MS2Ptr<`<br>`TriggerDebugDialog>,`<br>`ATL::`<br>`CStringElementTraitsI<`<br>`CString> >` | `m_triggers` | lower-cased xml path -><br>window |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDialogCenterDialog` | `0x141294200` | `virtual`<br>`~UIDialogCenterDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141294290` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x1412942e0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x141295730` | `virtual void vfunc_26(`<br>`)` |
| 79 | own | `vfunc_79` | `0x141295770` | `virtual void vfunc_79(`<br>`void* p)` |

### Vftable `0x142ed3b00` · subobject +0x0 · 84 slots

COL `0x14328f080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412972d0` | `UIDialogCenterDialog::~UIDialogCenterDialog` | yes |
| 1 | `0x141294290` | `UIDialogCenterDialog::GetTypeName` | yes |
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
| 22 | `0x1412942e0` | `UIDialogCenterDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141295730` | `UIDialogCenterDialog::vfunc_26` | yes |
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
| 48 | `0x1412976f0` | `UIDialogCenterDialog::vfunc_48` | - |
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
| 79 | `0x141295770` | `UIDialogCenterDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142ed3da8` · subobject +0x18 · 1 slots

COL `0x14328f120` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2057`

## UIDPSDialog

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142fa1c98` · source `src/ms2/client/ms2/uidpsdialog.h:11` · status partial

RTTI `UIDPSDialog` · TD `0x143a92848` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidpsdialog.h - UIDPSDialog (RTTI .?AVUIDPSDialog@@, 0x190 bytes, UIDialog, UI id 0x4e44, swf "DPSDialog"): the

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
| +0x178 | `int` | `m_178` | the measurement has started |
| +0x17c | `int` | `m_17c` | the measurement is armed |
| +0x180 | `unsigned` | `m_180` | start tick |
| +0x184 | `unsigned` | `m_184` | end tick (0 = open) |
| +0x188 | `__int64` | `m_188` | damage sum |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141928d50` | `virtual CString GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141929640` | `virtual int vfunc_13()` |
| 28 | own | `vfunc_28` | `0x141929490` | `virtual int vfunc_28(const`<br>`char* szMethod, const Scaleform:`<br>`:GFx::Value* pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x141928da0` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141928e80` | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | `0x141928f20` | `virtual void vfunc_72()` |

### Vftable `0x142fa1c98` · subobject +0x0 · 84 slots

COL `0x1432bf890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14192a1a0` | `UIDPSDialog::~UIDPSDialog` | - |
| 1 | `0x141928d50` | `UIDPSDialog::GetTypeName` | yes |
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
| 13 | `0x141929640` | `UIDPSDialog::vfunc_13` | yes |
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
| 28 | `0x141929490` | `UIDPSDialog::vfunc_28` | yes |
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
| 48 | `0x14192a2d0` | `UIDPSDialog::vfunc_48` | - |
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
| 65 | `0x141928da0` | `UIDPSDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141928e80` | `UIDPSDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141928f20` | `UIDPSDialog::vfunc_72` | yes |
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

### Vftable `0x142fa1f40` · subobject +0x18 · 1 slots

COL `0x1432bf930` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:649`, `src/ms2/client/ms2/uiservice.cpp:2038`

## UIDTAttendPopup

**class** · size 0x1c8 (pin) · bases `UIDialog` (source) · vftable `0x142dfab90` · source `src/ms2/client/ms2/uidtattendpopup.h:23` · status partial

TD `0x143a70d78` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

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
| +0x178 | `MS2Ptr<ASMovieClip>` | `m_item` |  |
| - | `MS2Ptr<ASTextField>` | `m_time` |  |
| - | `MS2Ptr<ASItemSlot>` | `m_icon` |  |
| +0x1a8 | `std::map<unsigned long,Unk_DTPtr<`<br>`Unk_DTEntry>>` | `m_entries` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDTAttendPopup` | - | `virtual ~UIDTAttendPopup()` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 65 | own | `vfunc_65` | - | `virtual int vfunc_65()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |

### Vftable `0x142dfab90` · subobject +0x0 · 84 slots

COL `0x143266240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c07020` | `UIDTAttendPopup::~UIDTAttendPopup` | yes |
| 1 | `0x140c03850` | `UIDTAttendPopup::GetTypeName` | yes |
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
| 22 | `0x140c038d0` | `UIDTAttendPopup::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140c03f70` | `UIDTAttendPopup::vfunc_26` | yes |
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
| 48 | `0x140c07060` | `UIDTAttendPopup::vfunc_48` | - |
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
| 65 | `0x140c038a0` | `UIDTAttendPopup::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141924d70` | `UIDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140c03fd0` | `UIDTAttendPopup::vfunc_72` | yes |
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

### Vftable `0x142dfae38` · subobject +0x18 · 1 slots

COL `0x1432662e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/gameeventcli.cpp:175`, `src/ms2/client/ms2/uiservice.cpp:2152`

## UIDTEventDialog

**class** · size 0x288 (pin) · bases `UIDialog` (source) · vftable `0x142e76e68` · source `src/ms2/client/ms2/uidteventdialog.h:52` · status partial

RTTI `UIDTEventDialog` · TD `0x143a745c0` · 2 RTTI vftables, 89 slots · flags: rtti-vftables

> // updated in and removed from the AS list ("addItem" / "updateItem" / "removeItem"). RTTI .?AVUIDTEventDialog@@,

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
| +0x178 | `Unk_IntervalTimer` | `m_timer` |  |
| +0x180 | `ATL::CAtlMap<unsigned int, Unk_DTPtr<`<br>`RewardItem> >` | `m_active` |  |
| +0x1c8 | `ATL::CAtlMap<unsigned int, Unk_DTPtr<`<br>`RewardItem> >` | `m_pending` |  |
| +0x210 | `ATL::CAtlMap<int, MS2Ptr<CommonUserEvent:`<br>`:DTRewardEventContext> >` | `m_ctx` |  |
| +0x258 | `ATL::CAtlList<CString>` | `m_binds` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDTEventDialog` | `0x140f35b20` | `virtual ~UIDTEventDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f35bb0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f35cc0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned int`<br>`nArgs)` |
| 43 | own | `vfunc_43` | `0x140f35e30` | `virtual void vfunc_43()` |
| 49 | own | `vfunc_49` | `0x140f38160` | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140f35c90` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140f35c00` | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | `0x140f36110` | `virtual void vfunc_72()` |
| 84 | own | `vfunc_84` | `0x140f36620` | `virtual int vfunc_84(`<br>`Unk_DTPtr<RewardItem>`<br>`pReward)` |
| 85 | own | `vfunc_85` | `0x140f36fb0` | `virtual int vfunc_85(`<br>`Unk_DTPtr<RewardItem>`<br>`pReward)` |
| 86 | own | `vfunc_86` | `0x140f37700` | `virtual int vfunc_86(`<br>`Unk_DTPtr<RewardItem>`<br>`pReward)` |
| 87 | own | `vfunc_87` | `0x140f37870` | `virtual int vfunc_87(`<br>`Unk_DTPtr<RewardItem>`<br>`pReward, unsigned int`<br>`nStep)` |

### Vftable `0x142e76e68` · subobject +0x0 · 88 slots

COL `0x14327f8e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f39330` | `UIDTEventDialog::~UIDTEventDialog` | yes |
| 1 | `0x140f35bb0` | `UIDTEventDialog::GetTypeName` | yes |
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
| 22 | `0x140f35cc0` | `UIDTEventDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f35de0` | `UIDTEventDialog::vfunc_28` | yes |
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
| 43 | `0x140f35e30` | `UIDTEventDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140f39970` | `UIDTEventDialog::vfunc_48` | - |
| 49 | `0x140f38160` | `UIDTEventDialog::vfunc_49` | yes |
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
| 65 | `0x140f35c90` | `UIDTEventDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140f35c00` | `UIDTEventDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140f36110` | `UIDTEventDialog::vfunc_72` | yes |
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
| 84 | `0x140f36620` | `UIDTEventDialog::vfunc_84` | yes |
| 85 | `0x140f36fb0` | `UIDTEventDialog::vfunc_85` | yes |
| 86 | `0x140f37700` | `UIDTEventDialog::vfunc_86` | yes |
| 87 | `0x140f37870` | `UIDTEventDialog::vfunc_87` | yes |

### Vftable `0x142e77130` · subobject +0x18 · 1 slots

COL `0x14327f980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2127`

*Nested types:* `RewardItem`

## UIDungeonCategory

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142dfb1b0` · source `src/ms2/client/ms2/uidungeoncategory.h:29` · status partial

TD `0x143a70dd0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_DcLevelRange` | `m_range` | attribute "level" |
| +0x20 | `ATL::CAtlArray<`<br>`Unk_DcGroupType>` | `m_groupTypes` | <dungeonCategory<br>groupType=...> |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonCategory` | `0x140c089f0` | `virtual`<br>`~UIDungeonCategory()` |

### Vftable `0x142dfb1b0` · subobject +0x0 · 1 slots

COL `0x143266508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c096f0` | `UIDungeonCategory::~UIDungeonCategory` | yes |

## UIDungeonCategoryTable

**class** · size 0x70 (pin) · bases `TSingleton<UIDungeonCategoryTable>`, `CValidData<UIDungeonCategoryTable>` (source) · vftable `0x142dfb1e0` · source `src/ms2/client/ms2/uidungeoncategory.h:43` · status partial

TD `0x143a70da0` · 2 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIDungeonCategoryTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`UIDungeonCategoryTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `Map` | `m_maps[2]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonCategoryTable` | `0x140c08ad0` | `virtual`<br>`~UIDungeonCategoryTable(`<br>`)` |

### Vftable `0x142dfb1e0` · subobject +0x0 · 1 slots

COL `0x143266588` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c09730` | `UIDungeonCategoryTable::`<br>`~UIDungeonCategoryTable` | yes |

### Vftable `0x142dfb1f0` · subobject +0x8 · 1 slots

COL `0x1432666d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c09600` | `UIDungeonCategoryTable::`<br>`~UIDungeonCategoryTable` | yes |

## UIDungeonClosingPhotoDialog

**class** · size 0x1c0 (pin) · bases `UIDialog`, `IUIAvatarEventListener` (source) · vftable `0x142e42360` · source `src/ms2/client/ms2/uidungeonclosingphotodialog.h:29` · status partial

TD `0x143a6d2b0` · 3 RTTI vftables, 89 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `IUIAvatarEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x180 | `std::vector<`<br>`Unk_ClosingEntry>` | `m_entries` |  |
| +0x198 | `std::vector<int>` | `m_pending` | slots whose clip was not<br>loaded yet |
| +0x1b0 | `unsigned` | `m_1b0` | tick at which the dialog<br>closes itself |
| +0x1b4 | `unsigned` | `m_1b4` | tick at which the timeout<br>runs |
| +0x1b8 | `bool` | `m_1b8` |  |
| +0x1bc | `int` | `m_1bc` | map id the dungeon ended in |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonClosingPhotoDialog` | - | `virtual`<br>`~UIDungeonClosingPhotoDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 3 | own | `vfunc_o178_1` | - | `virtual int vfunc_o178_1(`<br>`void*)` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual bool vfunc_17()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(`<br>`void*, TPtr<`<br>`Unk_UISwfEntity_25>,`<br>`void*, void*)` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char*, const`<br>`Scaleform::GFx::`<br>`Value*, unsigned int)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79(`<br>`void*)` |

### Vftable `0x142e42360` · subobject +0x0 · 84 slots

COL `0x1432768e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e11ca0` | `UIDungeonClosingPhotoDialog::`<br>`~UIDungeonClosingPhotoDialog` | yes |
| 1 | `0x140e0dfa0` | `UIDungeonClosingPhotoDialog::GetTypeName` | yes |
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
| 16 | `0x140e0e810` | `UIDungeonClosingPhotoDialog::vfunc_16` | yes |
| 17 | `0x140e0e840` | `UIDungeonClosingPhotoDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e0e150` | `UIDungeonClosingPhotoDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x140e0e510` | `UIDungeonClosingPhotoDialog::vfunc_25` | yes |
| 26 | `0x140e0dff0` | `UIDungeonClosingPhotoDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e0e960` | `UIDungeonClosingPhotoDialog::vfunc_28` | yes |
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
| 48 | `0x140e11cf0` | `UIDungeonClosingPhotoDialog::vfunc_48` | - |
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
| 67 | `0x140e0e020` | `UIDungeonClosingPhotoDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140e0e090` | `UIDungeonClosingPhotoDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x140e0e880` | `UIDungeonClosingPhotoDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e42608` · subobject +0x18 · 1 slots

COL `0x1432769b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e42618` · subobject +0x178 · 4 slots

COL `0x1432769d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb1800` | `IUIAvatarEventListener::vfunc_o178_0` | yes |
| 1 | `0x140e0ea80` | `UIDungeonClosingPhotoDialog::vfunc_o178_1` | yes |
| 2 | `0x140cb1810` | `IUIAvatarEventListener::vfunc_o178_2` | yes |
| 3 | `0x140cb1820` | `IUIAvatarEventListener::vfunc_o178_3` | yes |

*Other unit-local views:* `src/ms2/client/ms2/dungeonrecordcli.cpp:41`, `src/ms2/client/ms2/uiservice.cpp:2224`

## UIDungeonControlCenter

**class** · size 0x1d0 (pin) · bases `UIDialog` (source) · vftable `0x142dfbc40` · source `src/ms2/client/ms2/uidungeoncategory.h:69` · status partial

TD `0x143a70f40` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `ItemSlotBinder` | `m_binder` |  |
| +0x1b8 | `int` | `m_nSubTab` |  |
| +0x1c0 | `std::set<unsigned int>` | `m_bookmarks` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonControlCenter` | `0x140c0af60` | `virtual`<br>`~UIDungeonControlCenter(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 53 | own | `vfunc_53` | - | `virtual int vfunc_53(`<br>`void* pCfg)` |
| 54 | own | `vfunc_54` | - | `virtual int vfunc_54(`<br>`void* pCfg)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142dfbc40` · subobject +0x0 · 84 slots

COL `0x143266750` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c0e690` | `UIDungeonControlCenter::`<br>`~UIDungeonControlCenter` | yes |
| 1 | `0x140c0afd0` | `UIDungeonControlCenter::GetTypeName` | yes |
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
| 22 | `0x140c0b180` | `UIDungeonControlCenter::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140c0b390` | `UIDungeonControlCenter::vfunc_28` | yes |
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
| 48 | `0x140c0e760` | `UIDungeonControlCenter::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x140c0b800` | `UIDungeonControlCenter::vfunc_53` | yes |
| 54 | `0x140c0b920` | `UIDungeonControlCenter::vfunc_54` | yes |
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
| 67 | `0x140c0b020` | `UIDungeonControlCenter::vfunc_67` | yes |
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

### Vftable `0x142dfbee8` · subobject +0x18 · 1 slots

COL `0x1432667f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2305`

## UIDungeonExpenseRewardDialog

**class** · size 0x1a0 (pin) · bases `UIDialog` (source) · vftable `0x142e77360` · source `src/ms2/client/ms2/uidungeonexpenserewarddialog.h:13` · status partial

RTTI `IDungeonExpenseRewardDialog` · TD `0x143a7e078` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidungeonexpenserewarddialog.h - UIDungeonExpenseRewardDialog (RTTI .?AUIDungeonExpenseRewardDialog@@, 0x1a0 bytes,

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
| +0x178 | `CStringW` | `m_178` | the message |
| +0x180 | `MS2Ptr<Unk_DxButton>` | `m_acceptButton` | "m_acceptButton" |
| +0x190 | `MS2Ptr<Unk_DxButton>` | `m_cancelButton` | "m_cancelButton" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonExpenseRewardDialog` | `0x140f3a8c0` | `virtual`<br>`~UIDungeonExpenseRewardDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f3a940` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f3a990` | `virtual void`<br>`OnLoadComplete()` |
| 43 | own | `vfunc_43` | `0x140f3ac60` | `virtual void vfunc_43(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140f3ad00` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e77360` · subobject +0x0 · 84 slots

COL `0x14327fa28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f3b1f0` | `UIDungeonExpenseRewardDialog::`<br>`~UIDungeonExpenseRewardDialog` | yes |
| 1 | `0x140f3a940` | `UIDungeonExpenseRewardDialog::GetTypeName` | yes |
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
| 22 | `0x140f3a990` | `UIDungeonExpenseRewardDialog::`<br>`OnLoadComplete` | yes |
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
| 43 | `0x140f3ac60` | `UIDungeonExpenseRewardDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140f3b230` | `UIDungeonExpenseRewardDialog::vfunc_48` | - |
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
| 67 | `0x140f3ad00` | `UIDungeonExpenseRewardDialog::vfunc_67` | yes |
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

### Vftable `0x142e77608` · subobject +0x18 · 1 slots

COL `0x14327fac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2195`

## UIDungeonLobby

**class** · size 0x1a0 (pin) · bases `UIDialog` (source) · vftable `0x142e43b58` · source `src/ms2/client/ms2/uidungeonlobby.h:21` · status full

RTTI `UIDungeonLobby` · TD `0x143a79548` · 2 RTTI vftables, 85 slots · 84 recovered slots · flags: rtti-vftables

> // RTTI .?AVUIDungeonLobby@@, 0x1a0 bytes, vftables 0x142e43b58 (84 slots) and the IMessageListener one at +0x18.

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
| +0x178 | `int` | `m_nRoomId` | read from the packet |
| +0x17c | `int` | `m_n17c` | read from the packet |
| +0x180 | `MS2Ptr<ASButton>` | `m_pWebGuideButton` | "m_webGuideButton" |
| +0x190 | `MS2Ptr<ASTextField>` | `m_pTitle` | "m_title" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonLobby` | - | `virtual ~UIDungeonLobby()` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName()` |
| 22 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |

### Vftable `0x142e43b58` · subobject +0x0 · 84 slots

COL `0x143276c48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e18440` | `UIDungeonLobby::~UIDungeonLobby` | yes |
| 1 | `0x140e178e0` | `UIDungeonLobby::GetTypeName` | yes |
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
| 22 | `0x140e17990` | `UIDungeonLobby::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140e18140` | `UIDungeonLobby::vfunc_26` | yes |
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
| 48 | `0x140e18480` | `UIDungeonLobby::vfunc_48` | - |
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

### Vftable `0x142e43e00` · subobject +0x18 · 1 slots

COL `0x143276ce8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2235`

## UIDungeonPopupRewardDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142dfc198` · source `src/ms2/client/ms2/uidungeonpopuprewarddialog.h:40` · status partial

TD `0x143a71000` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `DungeonRewardPtr<UIDungeonSearchUnitedReward>` | `m_reward` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonPopupRewardDialog` | - | `virtual`<br>`~UIDungeonPopupRewardDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |

### Vftable `0x142dfc198` · subobject +0x0 · 84 slots

COL `0x143266898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c0fb30` | `UIDungeonPopupRewardDialog::`<br>`~UIDungeonPopupRewardDialog` | yes |
| 1 | `0x140c0ed60` | `UIDungeonPopupRewardDialog::GetTypeName` | yes |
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
| 22 | `0x140c0edb0` | `UIDungeonPopupRewardDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140c0f140` | `UIDungeonPopupRewardDialog::vfunc_26` | yes |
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
| 48 | `0x140c0fb70` | `UIDungeonPopupRewardDialog::vfunc_48` | - |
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

### Vftable `0x142dfc440` · subobject +0x18 · 1 slots

COL `0x143266938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2306`

## UIDungeonRewardDialog

**class** · size 0x348 (pin) · bases `UIDialog`, `IUIAvatarEventListener` (source) · vftable `0x142e463b8` · source `src/ms2/client/ms2/uidungeonrewarddialog.h:54` · status partial

TD `0x143a79ad0` · 3 RTTI vftables, 89 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `IUIAvatarEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_type` |  |
| - | `bool` | `m_win` |  |
| - | `CString` | `m_268` |  |
| +0x280 | `MS2Ptr<DungeonRoom>` | `m_room` |  |
| - | `bool` | `m_party` |  |
| - | `Unk_RewardBits` | `m_bits` |  |
| +0x2a0 | `MS2Ptr<UIAvatarPC>` | `m_avatar` |  |
| +0x2b0 | `CStringW` | `m_tip` |  |
| +0x328 | `bool` | `m_restore` |  |
| +0x330 | `std::vector<MS2Ptr<ASMovieClip> >` | `m_labels` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonRewardDialog` | - | `virtual`<br>`~UIDungeonRewardDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 3 | own | `vfunc_o178_1` | - | `virtual int vfunc_o178_1(`<br>`void*)` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual bool vfunc_17()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(`<br>`void*,TPtr<`<br>`Unk_UISwfEntity_25>,`<br>`void*,void*)` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::`<br>`Value*,const CString&,`<br>`ASData*)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |

### Vftable `0x142e463b8` · subobject +0x0 · 84 slots

COL `0x143277158` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e267c0` | `UIDungeonRewardDialog::`<br>`~UIDungeonRewardDialog` | yes |
| 1 | `0x140e21000` | `UIDungeonRewardDialog::GetTypeName` | yes |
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
| 16 | `0x140e220c0` | `UIDungeonRewardDialog::vfunc_16` | yes |
| 17 | `0x140e220f0` | `UIDungeonRewardDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140e21090` | `UIDungeonRewardDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x140e21dc0` | `UIDungeonRewardDialog::vfunc_25` | yes |
| 26 | `0x140e21050` | `UIDungeonRewardDialog::vfunc_26` | yes |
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
| 45 | `0x140e21cd0` | `UIDungeonRewardDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140e26850` | `UIDungeonRewardDialog::vfunc_48` | - |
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
| 67 | `0x140e21b30` | `UIDungeonRewardDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140e21bd0` | `UIDungeonRewardDialog::vfunc_72` | yes |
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

### Vftable `0x142e46660` · subobject +0x18 · 1 slots

COL `0x143277200` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e46670` · subobject +0x178 · 4 slots

COL `0x143277228` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb1800` | `IUIAvatarEventListener::vfunc_o178_0` | yes |
| 1 | `0x140e227e0` | `UIDungeonRewardDialog::vfunc_o178_1` | yes |
| 2 | `0x140cb1810` | `IUIAvatarEventListener::vfunc_o178_2` | yes |
| 3 | `0x140cb1820` | `IUIAvatarEventListener::vfunc_o178_3` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2196`

## UIDungeonRoomDialog

**class** · size 0x258 (pin) · bases `UIDialog` (source) · vftable `0x142edc1a8` · source `src/ms2/client/ms2/uidungeonroomdialog.h:191` · status partial

RTTI `UIDungeonRoomDialog` · TD `0x143a68178` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidungeonroomdialog.h - UIDungeonRoomDialog (RTTI .?AVUIDungeonRoomDialog@@, 0x258 bytes, UI id 0x4ebd, swf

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
| +0x17c | `int` | `m_17c` |  |
| +0x180 | `int` | `m_180` |  |
| +0x184 | `unsigned` | `m_184` |  |
| +0x188 | `CStringW` | `m_188` |  |
| +0x190 | `MS2Ptr<DungeonRoom>` | `m_spRoom` |  |
| +0x1a0 | `std::vector<`<br>`MS2Ptr<DungeonRoom>`<br>`>` | `m_rooms` |  |
| +0x1b8 | `std::vector<int>` | `m_dungeonIds` |  |
| +0x1d0 | `MS2Ptr<`<br>`UIDungeonRoomInfo>` | `m_spInfo` |  |
| +0x1e0 | `MS2Ptr<ASTileList>` | `m_dungeonList` |  |
| +0x1f0 | `MS2Ptr<`<br>`ASUIComponent>` | `m_1f0` |  |
| +0x200 | `MS2Ptr<`<br>`ASUIComponent>` | `m_200` |  |
| +0x210 | `MS2Ptr<`<br>`ASDropdownMenu>` | `m_dungeonGroupCombo` |  |
| +0x220 | `MS2Ptr<`<br>`ASGaugeControl>` | `m_220` |  |
| +0x230 | `MS2Ptr<`<br>`ASGaugeControl>` | `m_230` |  |
| +0x240 | `std::vector<`<br>`MS2Ptr<`<br>`ASItemRendererBase>`<br>`>` | `m_240` | "m_dungeonListItem"<br>x21 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonRoomDialog` | `0x1412b6f60` | `virtual`<br>`~UIDungeonRoomDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1412b71d0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x1412b7220` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x1412b82f0` | `virtual void vfunc_26(`<br>`)` |
| 43 | own | `vfunc_43` | `0x1412b8cc0` | `virtual void vfunc_43(`<br>`)` |
| 49 | own | `vfunc_49` | `0x1412b87c0` | `virtual void vfunc_49(`<br>`Scaleform::GFx::`<br>`Value* pRetVal,`<br>`ASData* pArgs)` |

### Vftable `0x142edc1a8` · subobject +0x0 · 84 slots

COL `0x14328fbe0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412c0550` | `UIDungeonRoomDialog::~UIDungeonRoomDialog` | yes |
| 1 | `0x1412b71d0` | `UIDungeonRoomDialog::GetTypeName` | yes |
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
| 22 | `0x1412b7220` | `UIDungeonRoomDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1412b82f0` | `UIDungeonRoomDialog::vfunc_26` | yes |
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
| 43 | `0x1412b8cc0` | `UIDungeonRoomDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1412c0690` | `UIDungeonRoomDialog::vfunc_48` | - |
| 49 | `0x1412b87c0` | `UIDungeonRoomDialog::vfunc_49` | yes |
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

### Vftable `0x142edc450` · subobject +0x18 · 1 slots

COL `0x14328fc80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:274`, `src/ms2/client/ms2/uiminimapentity.cpp:221`, `src/ms2/client/ms2/uiservice.cpp:2153`

## UIDungeonRoomInfo

**class** · size 0x278 (pin) · bases `CPtred` (source) · vftable `0x142edc198` · source `src/ms2/client/ms2/uidungeonroomdialog.h:95` · status partial

RTTI `UIDungeonRoomInfo` · TD `0x143a861d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVUIDungeonRoomInfo@@, 0x278 bytes, vftable 0x142edc198 (??_G 0x1412c0590).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `UIDungeonRoomDialog*` | `m_pOwner` |  |
| +0x20 | `MS2Ptr<ASMovieClip>` | `m_spPanel` |  |
| +0x30 | `MS2Ptr<ASButton>` | `m_enterSoloButton` |  |
| +0x40 | `MS2Ptr<ASButton>` | `m_enterPartyButton` |  |
| +0x50 | `MS2Ptr<ASButton>` | `m_partySearchButton` |  |
| +0x60 | `MS2Ptr<ASButton>` | `m_resetButton` |  |
| +0x70 | `MS2Ptr<ASButton>` | `m_addExtraRewardCount` |  |
| +0x80 | `MS2Ptr<ASMovieClip>` | `m_dungeonBanner` |  |
| +0x90 | `MS2Ptr<ASScrollPanel>` | `m_dungeonScrollInfo` |  |
| +0xa0 | `MS2Ptr<ASTextField>` | `m_enterStatusText` |  |
| +0xb0 | `MS2Ptr<ASButton>` | `m_findHelperButton` |  |
| +0xc0 | `MS2Ptr<ASButton>` | `m_findMemberButton` |  |
| +0xd0 | `MS2Ptr<ASButton>` | `m_changeExpertButton` |  |
| +0xe0 | `MS2Ptr<ASMovieClip>` | `m_clearCount` |  |
| +0xf0 | `MS2Ptr<ASMovieClip>` | `m_helpCoinInfo` |  |
| +0x100 | `MS2Ptr<ASMovieClip>` | `m_dungeonHelpEvent` |  |
| +0x110 | `MS2Ptr<ASMovieClip>` | `m_dungeonSearching` |  |
| +0x120 | `MS2Ptr<ASButton>` | `m_favoriteMark` |  |
| +0x130 | `std::vector<MS2Ptr<`<br>`ASMovieClip> >` | `m_partyMembers` | "m_partyMember" x10 |
| +0x148 | `std::vector<MS2Ptr<`<br>`ASMovieClip> >` | `m_subPanels` | "m_subPanel" x5 |
| +0x160 | `std::vector<MS2Ptr<`<br>`ASButton> >` | `m_subTabButtons` | "m_subTabButton" x5 |
| +0x178 | `MS2Ptr<ASUIComponent>` | `m_rewardIcon1` |  |
| +0x188 | `MS2Ptr<ASUIComponent>` | `m_rewardIcon2` |  |
| +0x198 | `MS2Ptr<ASTextField>` | `m_dungeonDesc` |  |
| +0x1a8 | `MS2Ptr<ASTextField>` | `m_limitText` |  |
| +0x1b8 | `MS2Ptr<ASMovieClip>` | `m_requireCondition` |  |
| +0x1c8 | `std::vector<MS2Ptr<`<br>`ASMovieClip> >` | `m_rewardItems` | "m_rewardItem" x28 |
| +0x1e0 | `ItemSlotBinder` | `m_slotBinder` | "DungeonRoomDialog" |
| +0x220 | `MS2Ptr<`<br>`UIDungeonRoomRankPanel>` | `m_spRankPanel` |  |
| +0x230 | `MS2Ptr<`<br>`UIDungeonRoomSeasonRankReward>` | `m_spSeasonRankReward` |  |
| +0x240 | `MS2Ptr<`<br>`UIDungeonRoomLimitTextGroup>` | `m_spLimitTextGroup` |  |
| +0x250 | `MS2Ptr<ASLoader>` | `m_spBannerLoader` |  |
| +0x260 | `MS2Ptr<DungeonRoom>` | `m_spRoom` |  |
| +0x270 | `CStringW` | `m_strBanner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonRoomInfo` | `0x1412ad760` | `virtual`<br>`~UIDungeonRoomInfo()` |

### Vftable `0x142edc198` · subobject +0x0 · 1 slots

COL `0x14328fca8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412c0590` | `UIDungeonRoomInfo::~UIDungeonRoomInfo` | yes |

## UIDungeonRoomLimitTextGroup

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142edc188` · source `src/ms2/client/ms2/uidungeonroomdialog.h:76` · status partial

RTTI `UIDungeonRoomLimitTextGroup` · TD `0x143a86198` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVUIDungeonRoomLimitTextGroup@@, 0x48 bytes, vftable 0x142edc188 (??_G 0x1412c05d0).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASMovieClip>` | `m_spPanel` |  |
| +0x28 | `std::vector<MS2Ptr<ASLabel> >` | `m_labels` |  |
| +0x40 | `int` | `m_x` |  |
| +0x44 | `int` | `m_y` | the next line's y |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonRoomLimitTextGroup` | `0x1412a9570` | `virtual`<br>`~UIDungeonRoomLimitTextGroup(`<br>`)` |

### Vftable `0x142edc188` · subobject +0x0 · 1 slots

COL `0x14328fb60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412c05d0` | `UIDungeonRoomLimitTextGroup::`<br>`~UIDungeonRoomLimitTextGroup` | yes |

## UIDungeonRoomRankPanel

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142edc168` · source `src/ms2/client/ms2/uidungeonroomdialog.h:42` · status full

RTTI `UIDungeonRoomRankPanel` · TD `0x143a86130` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVUIDungeonRoomRankPanel@@, 0x60 bytes, vftable 0x142edc168 (??_G 0x1412c0610), implicit dtor 0x1412bfe20.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASMovieClip>` | `m_spPanel` |  |
| +0x28 | `MS2Ptr<ASMovieClip>` | `m_missionRankIcon` |  |
| +0x38 | `MS2Ptr<ASMovieClip>` | `m_summaryScore` |  |
| +0x48 | `std::vector<MS2Ptr<`<br>`ASMovieClip> >` | `m_missions` | "UIDungeonRoom_MissionLabel"<br>clips |

### Vftable `0x142edc168` · subobject +0x0 · 1 slots

COL `0x14328fa60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412c0610` | `UIDungeonRoomRankPanel::`<br>`~UIDungeonRoomRankPanel` | - |

## UIDungeonRoomSeasonRankReward

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142edc178` · source `src/ms2/client/ms2/uidungeonroomdialog.h:60` · status partial

RTTI `UIDungeonRoomSeasonRankReward` · TD `0x143a86160` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVUIDungeonRoomSeasonRankReward@@, 0x70 bytes, vftable 0x142edc178 (??_G 0x1412c0650).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASMovieClip>` | `m_spPanel` |  |
| +0x28 | `std::vector<MS2Ptr<`<br>`ASMovieClip> >` | `m_seasonRankReward` | x5 |
| +0x40 | `std::vector<MS2Ptr<`<br>`ASItemSlot> >` | `m_slots` | the "m_slot" of each<br>reward |
| +0x58 | `std::vector<MS2Ptr<`<br>`ASMovieClip> >` | `m_seasonRank` | x5 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonRoomSeasonRankReward` | `0x1412a8d30` | `virtual`<br>`~UIDungeonRoomSeasonRankReward(`<br>`)` |

### Vftable `0x142edc178` · subobject +0x0 · 1 slots

COL `0x14328fae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412c0650` | `UIDungeonRoomSeasonRankReward::`<br>`~UIDungeonRoomSeasonRankReward` | yes |

## UIDungeonSearchDialog

**class** · size 0x1e8 (pin) · bases `UIDialog` (source) · vftable `0x142e44fb0` · source `src/ms2/client/ms2/uidungeonsearchdialog.h:64` · status partial

RTTI `UIDungeonSearchDialog` · TD `0x143a79940` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // The dungeon search window (RTTI .?AVUIDungeonSearchDialog@@, UI type 0x4f1c, 0x1e8 bytes). It shows two search pages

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
| +0x178 | `MS2Ptr<`<br>`UIDungeonSearchPage>` | `m_pageCustom` | page 1 |
| +0x188 | `MS2Ptr<`<br>`UIDungeonSearchPage>` | `m_pageRandom` | page 2 |
| +0x198 | `MS2Ptr<`<br>`UIDungeonSearchUnitedReward>` | `m_unitedReward` | "m_unitedReward" |
| +0x1a8 | `std::vector<MS2Ptr<`<br>`Unk_DsButton> >` | `m_subButtons` | "m_subButton0".."m_subButton11" |
| +0x1c0 | `std::vector<MS2Ptr<`<br>`Unk_DsLabel> >` | `m_subLabels` | "m_subLabel0".."m_subLabel11" |
| +0x1d8 | `MS2Ptr<ASMovieClip>` | `m_subPanel` | "m_subPanel" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonSearchDialog` | `0x140e19dd0` | `virtual`<br>`~UIDungeonSearchDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26(`<br>`)` |

### Vftable `0x142e44fb0` · subobject +0x0 · 84 slots

COL `0x143276e10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e1f090` | `UIDungeonSearchDialog::`<br>`~UIDungeonSearchDialog` | yes |
| 1 | `0x140e19f60` | `UIDungeonSearchDialog::GetTypeName` | yes |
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
| 22 | `0x140e19fb0` | `UIDungeonSearchDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140e1b460` | `UIDungeonSearchDialog::vfunc_26` | yes |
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
| 48 | `0x140e1f110` | `UIDungeonSearchDialog::vfunc_48` | - |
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

### Vftable `0x142e45258` · subobject +0x18 · 1 slots

COL `0x143276eb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2227`

## UIDungeonSearchPage

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142e44fa0` · source `src/ms2/client/ms2/uidungeonsearchdialog.h:30` · status full

TD `0x143a79910` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPage` | 1 = custom, 2 = random |
| +0x20 | `MS2Ptr<ASMovieClip>` | `m_movie` |  |
| +0x30 | `MS2Ptr<ASButton>` | `m_findButton` | "m_findButton" |
| +0x40 | `MS2Ptr<ASButton>` | `m_cancelButton` | "m_cancelButton" |
| +0x50 | `MS2Ptr<ASButton>` | `m_settingButton` | "m_settingButton" |
| +0x60 | `std::set<unsigned>` | `m_rooms` | selected dungeon room ids |

### Vftable `0x142e44fa0` · subobject +0x0 · 1 slots

COL `0x143276d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e1f0d0` | `UIDungeonSearchPage::~UIDungeonSearchPage` | - |

## UIDungeonSearchSelectDialog

**class** · size 0x250 (pin) · bases `UIModalDialog` (source) · vftable `0x142e47168` · source `src/ms2/client/ms2/uidungeonsearchselectdialog.h:23` · status partial

RTTI `UIDungeonSearchSelectDialog` · TD `0x143a79570` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidungeonsearchselectdialog.h - UIDungeonSearchSelectDialog (RTTI .?AVUIDungeonSearchSelectDialog@@, 0x250 bytes,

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
| +0x180 | `MS2Ptr<Unk_SdRadio>` | `m_radio` | "m_radioRecommend" |
| +0x190 | `MS2Ptr<ASMovieClip>` | `m_page` | "m_customPage" |
| +0x1a0 | `MS2Ptr<ASButton>` | `m_okButton` | "m_okButton" |
| +0x1b0 | `MS2Ptr<ASScrollingList>` | `m_list` | "m_customList" |
| +0x1c0 | `std::vector<MS2Ptr<`<br>`ASItemRendererBase> >` | `m_rows` | "m_listItem1".."m_listItem11" |
| +0x1d8 | `std::vector<MS2Ptr<`<br>`ASCheckBox> >` | `m_checks` | the rows' "m_checkBox" |
| +0x1f0 | `std::vector<unsigned>` | `m_roomOfRow` | row -> index into m_rooms |
| +0x208 | `int` | `m_nPage` | 1 = custom dungeon page |
| +0x210 | `std::vector<`<br>`DungeonRoomPtr>` | `m_rooms` | the group's dungeon rooms |
| +0x228 | `bool` | `m_bAll` | nothing ticked yet: select<br>all |
| +0x230 | `std::set<unsigned>` | `m_allRooms` | the dungeon ids offered |
| +0x240 | `std::set<unsigned>` | `m_selected` | the ticked dungeon ids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonSearchSelectDialog` | `0x140e26d60` | `virtual`<br>`~UIDungeonSearchSelectDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e26e60` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e26eb0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140e27df0` | `virtual void vfunc_26(`<br>`)` |

### Vftable `0x142e47168` · subobject +0x0 · 84 slots

COL `0x143277350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e29060` | `UIDungeonSearchSelectDialog::`<br>`~UIDungeonSearchSelectDialog` | yes |
| 1 | `0x140e26e60` | `UIDungeonSearchSelectDialog::GetTypeName` | yes |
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
| 22 | `0x140e26eb0` | `UIDungeonSearchSelectDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140e27df0` | `UIDungeonSearchSelectDialog::vfunc_26` | yes |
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
| 48 | `0x140e290a0` | `UIDungeonSearchSelectDialog::vfunc_48` | - |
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

### Vftable `0x142e47410` · subobject +0x18 · 1 slots

COL `0x1432773f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uidungeonsearchdialog.cpp:264`, `src/ms2/client/ms2/uiservice.cpp:2236`

## UIDungeonSearchSettingDialog

**class** · size 0x238 (pin) · bases `UIModalDialog` (source) · vftable `0x142dfd0f0` · source `src/ms2/client/ms2/uidungeonsearchsettingdialog.h:18` · status partial

RTTI `UIDungeonSearchSettingDialog` · TD `0x143a70e78` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidungeonsearchsettingdialog.h - UIDungeonSearchSettingDialog (RTTI .?AVUIDungeonSearchSettingDialog@@, 0x238 bytes,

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
| +0x180 | `MS2Ptr<ASDropdownMenu>` | `m_group` | "m_groupDropdown" |
| +0x190 | `MS2Ptr<ASMovieClip>` | `m_page` | "m_customPage" |
| +0x1a0 | `MS2Ptr<ASButton>` | `m_okButton` | "m_okButton" |
| +0x1b0 | `MS2Ptr<ASScrollingList>` | `m_list` | "m_customList" |
| +0x1c0 | `std::vector<MS2Ptr<`<br>`ASItemRendererBase> >` | `m_rows` | "m_listItem1".."m_listItem11" |
| +0x1d8 | `std::vector<MS2Ptr<`<br>`ASCheckBox> >` | `m_checks` | the rows' "m_checkBox" |
| +0x1f0 | `std::vector<unsigned>` | `m_roomOfRow` | row -> index into m_rooms |
| +0x208 | `int` | `m_nGroup` | 0 = both groups, 1 / 2 =<br>one group |
| +0x210 | `std::vector<`<br>`DungeonRoomPtr>` | `m_rooms` | the group's dungeon rooms |
| +0x228 | `std::set<unsigned>` | `m_selected` | the ticked dungeon ids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIDungeonSearchSettingDialog` | `0x140c0fee0` | `virtual`<br>`~UIDungeonSearchSettingDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140c0ffd0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140c10020` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140c110b0` | `virtual void vfunc_26(`<br>`)` |

### Vftable `0x142dfd0f0` · subobject +0x0 · 84 slots

COL `0x1432669e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c14230` | `UIDungeonSearchSettingDialog::`<br>`~UIDungeonSearchSettingDialog` | yes |
| 1 | `0x140c0ffd0` | `UIDungeonSearchSettingDialog::GetTypeName` | yes |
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
| 22 | `0x140c10020` | `UIDungeonSearchSettingDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140c110b0` | `UIDungeonSearchSettingDialog::vfunc_26` | yes |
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
| 48 | `0x140c14270` | `UIDungeonSearchSettingDialog::vfunc_48` | - |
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

### Vftable `0x142dfd398` · subobject +0x18 · 1 slots

COL `0x143266b00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uidungeoncategory.cpp:124`, `src/ms2/client/ms2/uiservice.cpp:2307`

## UIDungeonSearchUnitedReward

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable `0x142e43738` · source `src/ms2/client/ms2/uidungeonhelper.h:28` · status full

TD `0x143a79488` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASMovieClip>` | `m_root` |  |
| +0x28 | `std::vector<MS2Ptr<ASMovieClip> >` | `m_points` |  |
| +0x40 | `std::vector<MS2Ptr<`<br>`ASWeeklyRewardItemSlot> >` | `m_slots` |  |
| +0x58 | `MS2Ptr<ASMovieClip>` | `m_gauge` |  |
| +0x68 | `MS2Ptr<ASTextField>` | `m_daily` |  |
| +0x78 | `MS2Ptr<ASTextField>` | `m_weekly` |  |
| +0x88 | `MS2Ptr<ASButton>` | `m_resetButton` |  |

### Vftable `0x142e43738` · subobject +0x0 · 1 slots

COL `0x143276ac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e16bc0` | `UIDungeonSearchUnitedReward::`<br>`~UIDungeonSearchUnitedReward` | - |

*Other unit-local views:* `src/ms2/client/ms2/uidungeonpopuprewarddialog.cpp:31`

## UIDynamicActionDialog

**class** · size 0x1c0 (pin) · bases `UIDialog` (source) · vftable `0x142fa2a50` · source `src/ms2/client/ms2/uidynamicactiondialog.h:33` · status partial

RTTI `UIDynamicActionDialog` · TD `0x143a99258` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uidynamicactiondialog.h - UIDynamicActionDialog (RTTI .?AVUIDynamicActionDialog@@, 0x1c0 bytes, UI id 0x4e7a, swf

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
| +0x178 | `Unk_DaSlot` | `m_178` | the action being bound (m_4)<br>and its key (m_8) |
| +0x184 | `Unk_DaSlot` | `m_184` | the same for a focused action<br>with a key already used |
| +0x190 | `std::map<unsigned int,`<br>`MS2Ptr<Unk_Emotion> >` | `m_190` | the learned actions by id |
| +0x1a0 | `MS2Ptr<ASTextInput>` | `m_1a0` | "m_inputSearch" |
| +0x1b0 | `bool` | `m_1b0` | reverse order |
| +0x1b1 | `bool` | `m_1b1` | favorites only |
| +0x1b8 | `CStringW` | `m_1b8` | the search text |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x14192ad20` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x14192b520` | `virtual int`<br>`vfunc_13()` |
| 20 | own | `OnLoadInit` | `0x14192aff0` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x14192b1c0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x14192b340` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x14192bed0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 49 | own | `vfunc_49` | `0x14192bb30` | `virtual void`<br>`vfunc_49(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x14192ad70` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x14192ade0` | `virtual void`<br>`vfunc_67()` |
| 0 | IMessageListener | `OnMessage` | `0x14192ae40` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fa2a50` · subobject +0x0 · 84 slots

COL `0x1432bfa20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14192e5e0` | `UIDynamicActionDialog::`<br>`~UIDynamicActionDialog` | - |
| 1 | `0x14192ad20` | `UIDynamicActionDialog::GetTypeName` | yes |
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
| 13 | `0x14192b520` | `UIDynamicActionDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14192aff0` | `UIDynamicActionDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14192b1c0` | `UIDynamicActionDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14192b340` | `UIDynamicActionDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14192bed0` | `UIDynamicActionDialog::vfunc_28` | yes |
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
| 48 | `0x14192e650` | `UIDynamicActionDialog::vfunc_48` | - |
| 49 | `0x14192bb30` | `UIDynamicActionDialog::vfunc_49` | yes |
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
| 65 | `0x14192ad70` | `UIDynamicActionDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x14192ade0` | `UIDynamicActionDialog::vfunc_67` | yes |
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

### Vftable `0x142fa2cf8` · subobject +0x18 · 1 slots

COL `0x1432bfac0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14192ae40` | `UIDynamicActionDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2113`

## UIEmoticon

**class** · size 0xf0 (pin) · bases `UIHudEntity` (source) · vftable `0x142fa3440` · source `src/ms2/client/ms2/uiemoticon.h:12` · status partial

RTTI `UIEmoticon` · TD `0x143a99288` · 2 RTTI vftables, 53 slots · flags: no-fields, rtti-vftables

> // uiemoticon.h - UIEmoticon (RTTI .?AVUIEmoticon@@, 0xf0 bytes like UIHudEntity: no fields of its own, the swf "Emoticon"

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
| 0 | own | `~UIEmoticon` | `0x14192fc80` | `virtual ~UIEmoticon()` |
| 1 | own | `GetTypeName` | `0x14192fcc0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x14192fd10` | `virtual void OnLoadComplete(`<br>`)` |

### Vftable `0x142fa3440` · subobject +0x0 · 52 slots

COL `0x1432bfbe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141930570` | `UIEmoticon::~UIEmoticon` | yes |
| 1 | `0x14192fcc0` | `UIEmoticon::GetTypeName` | yes |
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
| 22 | `0x14192fd10` | `UIEmoticon::OnLoadComplete` | yes |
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
| 48 | `0x1419305b0` | `UIEmoticon::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fa35e8` · subobject +0x18 · 1 slots

COL `0x1432bfc88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2003`

*Nested types:* `Entity`

## UIEnchantScrollDialog

**class** · size 0x1e8 (pin) · bases `UIDialog` (source) · vftable `0x142e77ce0` · source `src/ms2/client/ms2/uienchantscrolldialog.h:17` · status partial

RTTI `UIEnchantScrollDialog` · TD `0x143a74308` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uienchantscrolldialog.h - UIEnchantScrollDialog (RTTI .?AVUIEnchantScrollDialog@@, base UIDialog; 0x1e8 bytes): the item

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
| +0x178 | `int` | `m_nType` | 1 = enchant, 2 =<br>restore, 3 = random, 5 =<br>repair |
| +0x17c | `int` | `m_nTargetLevel` |  |
| +0x180 | `unsigned` | `m_nFailRate` | (percent) |
| +0x188 | `unsigned __int64` | `m_nScrollUid` |  |
| +0x190 | `unsigned __int64` | `m_nItemUid` |  |
| +0x198 | `bool` | `m_bDisableBreak` |  |
| +0x19a | `unsigned short` | `m_nLevelMin` |  |
| +0x19c | `unsigned short` | `m_nLevelMax` |  |
| +0x1a0 | `ATL::CAtlArray<`<br>`unsigned, ATL::`<br>`CDefaultElementTraits<`<br>`unsigned> >` | `m_equipTypes` |  |
| +0x1c0 | `ATL::CAtlArray<`<br>`Unk_EsRank>` | `m_ranks` |  |
| +0x1e0 | `unsigned` | `m_nRandomMin` |  |
| +0x1e4 | `unsigned` | `m_nRandomMax` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIEnchantScrollDialog` | `0x140f3f140` | `virtual`<br>`~UIEnchantScrollDialog(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x140f3b530` | `virtual CString`<br>`GetTypeName()` |
| 15 | own | `vfunc_15` | `0x140f3b810` | `virtual void`<br>`vfunc_15()` |
| 22 | own | `OnLoadComplete` | `0x140f3b650` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140f3b680` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 48 | own | `vfunc_48` | `0x140f3f4a0` | `virtual int`<br>`vfunc_48()` |
| 65 | own | `vfunc_65` | `0x140f3b580` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140f3b5b0` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x140f3b620` | `virtual void`<br>`vfunc_72()` |
| 0 | IMessageListener | `OnMessage` | `0x140f3b820` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e77ce0` · subobject +0x0 · 84 slots

COL `0x14327fb70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f3f280` | `UIEnchantScrollDialog::`<br>`~UIEnchantScrollDialog` | yes |
| 1 | `0x140f3b530` | `UIEnchantScrollDialog::GetTypeName` | yes |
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
| 15 | `0x140f3b810` | `UIEnchantScrollDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140f3b650` | `UIEnchantScrollDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f3b680` | `UIEnchantScrollDialog::vfunc_28` | yes |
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
| 48 | `0x140f3f4a0` | `UIEnchantScrollDialog::vfunc_48` | yes |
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
| 65 | `0x140f3b580` | `UIEnchantScrollDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140f3b5b0` | `UIEnchantScrollDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140f3b620` | `UIEnchantScrollDialog::vfunc_72` | yes |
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

### Vftable `0x142e77f88` · subobject +0x18 · 1 slots

COL `0x14327fc10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f3b820` | `UIEnchantScrollDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/enchantscrollslot.cpp:35`, `src/ms2/client/ms2/scenestategame.cpp:1043`, `src/ms2/client/ms2/uiservice.cpp:2180`

## UIEnchantSelectDialog

**class** · size 0x198 (pin) · bases `UIDialog` (source) · vftable `0x142e47708` · source `src/ms2/client/ms2/uienchantselectdialog.h:14` · status partial

RTTI `UIEnchantSelectDialog` · TD `0x143a79c98` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uienchantselectdialog.h - UIEnchantSelectDialog (RTTI .?AVUIEnchantSelectDialog@@, 0x198 bytes, UIDialog, UI id 0x4e91,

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
| +0x178 | `MS2Ptr<Unk_EsButton>` | `m_type1Button` | "m_type1Button" |
| +0x188 | `MS2Ptr<Unk_EsButton>` | `m_type2Button` | "m_type2Button" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIEnchantSelectDialog` | `0x140e29270` | `virtual`<br>`~UIEnchantSelectDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e29310` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e29410` | `virtual void`<br>`OnLoadComplete()` |
| 67 | own | `vfunc_67` | `0x140e29360` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e47708` · subobject +0x0 · 84 slots

COL `0x1432774a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e29de0` | `UIEnchantSelectDialog::`<br>`~UIEnchantSelectDialog` | yes |
| 1 | `0x140e29310` | `UIEnchantSelectDialog::GetTypeName` | yes |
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
| 22 | `0x140e29410` | `UIEnchantSelectDialog::OnLoadComplete` | yes |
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
| 48 | `0x140e29e20` | `UIEnchantSelectDialog::vfunc_48` | - |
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
| 67 | `0x140e29360` | `UIEnchantSelectDialog::vfunc_67` | yes |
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

### Vftable `0x142e479b0` · subobject +0x18 · 1 slots

COL `0x143277540` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2132`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

