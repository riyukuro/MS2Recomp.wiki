# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 39 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## UITradeDialogEx

**class** · size 0x230 (pin) · bases `UIDialog`, `UIDialogEventListener`, `UIStatusEventListener` (source) · vftable `0x142fe9df0` · source `src/ms2/client/ms2/uitradedialogex.h:20` · status partial

RTTI `UITradeDialogEx` · TD `0x143a8a510` · 4 RTTI vftables, 122 slots · flags: rtti-vftables

> // uitradedialogex.h - UITradeDialogEx (RTTI .?AVUITradeDialogEx@@, 0x230 bytes, UIDialog + UIDialogEventListener +

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIDialogEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `UIStatusEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x188 | `CString` | `m_strMyBagId` | "<name>_my" |
| +0x190 | `CString` | `m_strTargetBagId` | "<name>_target" |
| +0x198 | `__int64` | `m_uidTarget` | the partner's<br>character id |
| +0x1a0 | `CStringW` | `m_strTargetName` |  |
| +0x1a8 | `CString` | `m_strTargetChar` | (profile image key) |
| +0x1b0 | `bool` | `m_bDockedOnInventory` | the inventory was open<br>when this opened |
| +0x1b8 | `MS2Ptr<ASTextInput>` | `m_spMyInput` | "m_myInputMeso" |
| +0x1c8 | `MS2Ptr<ASTextField>` | `m_spMyInputText` | the input's text field |
| +0x1d8 | `MS2Ptr<ASTextInput>` | `m_spTargetInput` | "m_targetInputMeso" |
| +0x1e8 | `MS2Ptr<ASTextField>` | `m_spMyFee` | "m_myTradeFee" |
| +0x1f8 | `MS2Ptr<ASTextField>` | `m_spTargetFee` | "m_targetTradeFee" |
| +0x208 | `MS2Ptr<ASTextField>` | `m_spMyMeso` | "m_myMesoNumberString" |
| +0x218 | `MS2Ptr<ASTextField>` | `m_spTargetMeso` | "m_targetMesoNumberString" |
| +0x228 | `__int64` | `m_nMyMeso` | the meso offered<br>(clamped) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UITradeDialogEx` | `0x141b27070` | `virtual`<br>`~UITradeDialogEx(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141b271d0` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x141b27a60` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141b274f0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141b27aa0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x141b27220` | `virtual int`<br>`vfunc_65()` |
| 66 | own | `vfunc_66` | `0x141b273b0` | `virtual void`<br>`vfunc_66()` |
| 67 | own | `vfunc_67` | `0x141b27250` | `virtual void`<br>`vfunc_67()` |
| 79 | own | `vfunc_79` | `0x141b27550` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 0 | IMessageListener | `OnMessage` | `0x141b27ca0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |
| 11 | UIStatusEventListener | `vfunc_oa0_11` | `0x141b28440` | `virtual void`<br>`vfunc_oa0_11(`<br>`void* a1)` |

### Vftable `0x142fe9df0` · subobject +0x0 · 84 slots

COL `0x1432c99e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b29bd0` | `UITradeDialogEx::~UITradeDialogEx` | yes |
| 1 | `0x141b271d0` | `UITradeDialogEx::GetTypeName` | yes |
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
| 20 | `0x141b27a60` | `UITradeDialogEx::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141b274f0` | `UITradeDialogEx::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b27aa0` | `UITradeDialogEx::vfunc_28` | yes |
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
| 48 | `0x141b29cc0` | `UITradeDialogEx::vfunc_48` | - |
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
| 65 | `0x141b27220` | `UITradeDialogEx::vfunc_65` | yes |
| 66 | `0x141b273b0` | `UITradeDialogEx::vfunc_66` | yes |
| 67 | `0x141b27250` | `UITradeDialogEx::vfunc_67` | yes |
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
| 79 | `0x141b27550` | `UITradeDialogEx::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fea098` · subobject +0x18 · 1 slots

COL `0x1432c9aa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b27ca0` | `UITradeDialogEx::OnMessage` | yes |

### Vftable `0x142fea0a8` · subobject +0x178 · 5 slots

COL `0x1432c9ac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b29b70` | `UITradeDialogEx::~UITradeDialogEx` | yes |
| 1 | `0x140e99b00` | `UIDialogEventListener::vfunc_dl_1` | - |
| 2 | `0x140e99af0` | `UIDialogEventListener::vfunc_dl_2` | - |
| 3 | `0x140e99b20` | `UIDialogEventListener::vfunc_dl_3` | - |
| 4 | `0x140e99b10` | `UIDialogEventListener::vfunc_dl_4` | - |

### Vftable `0x142fea0d8` · subobject +0x180 · 32 slots

COL `0x1432c9af0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b29b7c` | `UITradeDialogEx::~UITradeDialogEx` | yes |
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
| 11 | `0x141b28440` | `UITradeDialogEx::vfunc_oa0_11` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2112`

## UITriggerEditorDialog

**class** · size 0x1d8 (pin) · bases `UIDialog` (source) · vftable `0x142feafa8` · source `src/ms2/client/ms2/uitriggereditordialog.h:14` · status partial

RTTI `UITriggerEditorDialog` · TD `0x143a84778` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // ./Data/Xml/Trigger/). RTTI .?AVUITriggerEditorDialog@@ (0x143a84778): vftable 0x142feafa8, IMessageListener +0x18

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
| +0x178 | `CString` | `m_strFileName` | file name (no directory) |
| +0x180 | `MS2Ptr<TriggerCli>` | `m_spTrigger` |  |
| +0x190 | `CString` | `m_strCube` |  |
| +0x198 | `int` | `m_nCubeId` |  |
| +0x19c | `int` | `m_bFolded` |  |
| +0x1a0 | `unsigned int` | `m_nLastSend` | tick of the last send |
| +0x1a8 | `MS2Ptr<ASButton>` | `m_spButton1` |  |
| +0x1b8 | `MS2Ptr<ASButton>` | `m_spButton2` |  |
| +0x1c8 | `MS2Ptr<ASButton>` | `m_spButton3` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x141b2a0a0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141b2b3d0` | `virtual int vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x141b2aa10` | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x141b2a180` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141b2a1e0` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x141b2b3a0` | `virtual void vfunc_43()` |
| 67 | own | `vfunc_67` | `0x141b2a0f0` | `virtual void vfunc_67()` |

### Vftable `0x142feafa8` · subobject +0x0 · 84 slots

COL `0x1432c9b98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b32420` | `UITriggerEditorDialog::`<br>`~UITriggerEditorDialog` | - |
| 1 | `0x141b2a0a0` | `UITriggerEditorDialog::GetTypeName` | yes |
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
| 13 | `0x141b2b3d0` | `UITriggerEditorDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141b2aa10` | `UITriggerEditorDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141b2a180` | `UITriggerEditorDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b2a1e0` | `UITriggerEditorDialog::vfunc_28` | yes |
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
| 43 | `0x141b2b3a0` | `UITriggerEditorDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141b32480` | `UITriggerEditorDialog::vfunc_48` | - |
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
| 67 | `0x141b2a0f0` | `UITriggerEditorDialog::vfunc_67` | yes |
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

### Vftable `0x142feb250` · subobject +0x18 · 1 slots

COL `0x1432c9c38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/functioncubeobject.cpp:307`, `src/ms2/client/ms2/uiservice.cpp:2101`

*Nested types:* `Message`

## UITriggerTimerDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142feb368` · source `src/ms2/client/ms2/uitriggertimerdialog.h:19` · status partial

RTTI `UITriggerTimerDialog` · TD `0x143a7ca48` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uitriggertimerdialog.h - UITriggerTimerDialog (RTTI .?AVUITriggerTimerDialog@@, 0x188 bytes) and its subclass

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
| +0x178 | `int` | `m_nEffectRunning` | the low-time effect has been started |
| +0x17c | `int` | `m_nEffect` | its effect id (0 = none) |
| +0x180 | `int` | `m_nOffsetY` | added to 0x82 as the root's y |
| +0x184 | `int` | `m_nAlign` | 1; first argument of the root's vfunc_2 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UITriggerTimerDialog` | `0x141b33680` | `virtual`<br>`~UITriggerTimerDialog(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x141b33180` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x141b333f0` | `virtual void`<br>`OnLoadInit()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x141b33550` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x141b33730` | `virtual int vfunc_48(`<br>`)` |
| 65 | own | `vfunc_65` | `0x141b331d0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141b33420` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x141b33200` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142feb368` · subobject +0x0 · 84 slots

COL `0x1432c9d60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b336e0` | `UITriggerTimerDialog::~UITriggerTimerDialog` | yes |
| 1 | `0x141b33180` | `UITriggerTimerDialog::GetTypeName` | yes |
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
| 20 | `0x141b333f0` | `UITriggerTimerDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b33480` | `UITriggerTimerDialog::vfunc_28` | yes |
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
| 43 | `0x141b33550` | `UITriggerTimerDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141b33730` | `UITriggerTimerDialog::vfunc_48` | yes |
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
| 65 | `0x141b331d0` | `UITriggerTimerDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141b33420` | `UITriggerTimerDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141b33200` | `UITriggerTimerDialog::vfunc_72` | yes |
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

### Vftable `0x142feb610` · subobject +0x18 · 1 slots

COL `0x1432c9e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2135`

## UITutorialSkipDialog

**class** · size 0x178 (scan) · bases `UIDialog` (source) · vftable `0x142febb48` · source `src/ms2/client/ms2/uitutorialskipdialog.h:11` · status partial

RTTI `UITutorialSkipDialog` · TD `0x143a9dae8` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // uitutorialskipdialog.h - UITutorialSkipDialog (RTTI .?AVUITutorialSkipDialog@@, UIDialog, UI id 0x4ea5, swf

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
| 0 | own | `~UITutorialSkipDialog` | `0x141b337c0` | `virtual`<br>`~UITutorialSkipDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141b33800` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x141b33850` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x141b33ad0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |

### Vftable `0x142febb48` · subobject +0x0 · 84 slots

COL `0x1432c9ef8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b33f70` | `UITutorialSkipDialog::~UITutorialSkipDialog` | yes |
| 1 | `0x141b33800` | `UITutorialSkipDialog::GetTypeName` | yes |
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
| 22 | `0x141b33850` | `UITutorialSkipDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b33ad0` | `UITutorialSkipDialog::vfunc_28` | yes |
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
| 48 | `0x141b33fb0` | `UITutorialSkipDialog::vfunc_48` | - |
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

### Vftable `0x142febdf0` · subobject +0x18 · 1 slots

COL `0x1432c9f98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

## UITypingGameDialog

**class** · size 0x200 (pin) · bases `UIDialog` (source) · vftable `0x142e6a7e8` · source `src/ms2/client/ms2/uitypinggamedialog.h:20` · status partial

RTTI `UITypingGameDialog` · TD `0x143a7ca78` · 2 RTTI vftables, 86 slots · flags: rtti-vftables

> // uitypinggamedialog.h - UITypingGameDialog (RTTI .?AVUITypingGameDialog@@, 0x200 bytes, UI id 0x4f89 "TypingGameDialog"): the key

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
| +0x178 | `int` | `m_nCount` | 4; the sequence length |
| +0x17c | `int` | `m_nLimitMs` | 10000; the time limit |
| +0x180 | `std::vector<std::`<br>`pair<int, int> >` | `m_keys` | digit -> its two keys (10<br>entries) |
| +0x198 | `unsigned` | `m_nKeyCount` | m_keys.size() |
| +0x1a0 | `std::vector<unsigned>` | `m_answer` | the drawn sequence |
| +0x1b8 | `unsigned` | `m_nIndex` | the next key to enter |
| +0x1c0 | `Timer` | `m_timer` | the time limit |
| +0x1f8 | `bool` | `m_bPlaying` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UITypingGameDialog` | `0x140ee56b0` | `virtual`<br>`~UITypingGameDialog()` |
| 1 | own | `GetTypeName` | `0x140ee5730` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x140ee5780` | `virtual int vfunc_13(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140ee58b0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140ee5960` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x140ee57f0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140ee5880` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140ee5900` | `virtual void vfunc_72(`<br>`)` |
| 84 | own | `vfunc_84` | `0x140ee5850` | `virtual void vfunc_84(`<br>`)` |

### Vftable `0x142e6a7e8` · subobject +0x0 · 85 slots

COL `0x14327d768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ee6c70` | `UITypingGameDialog::~UITypingGameDialog` | yes |
| 1 | `0x140ee5730` | `UITypingGameDialog::GetTypeName` | yes |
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
| 13 | `0x140ee5780` | `UITypingGameDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140ee58b0` | `UITypingGameDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140ee5960` | `UITypingGameDialog::vfunc_28` | yes |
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
| 48 | `0x140ee6cb0` | `UITypingGameDialog::vfunc_48` | - |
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
| 65 | `0x140ee57f0` | `UITypingGameDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140ee5880` | `UITypingGameDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140ee5900` | `UITypingGameDialog::vfunc_72` | yes |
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
| 84 | `0x140ee5850` | `UITypingGameDialog::vfunc_84` | yes |

### Vftable `0x142e6aa98` · subobject +0x18 · 1 slots

COL `0x14327d808` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/triggerservice.cpp:138`, `src/ms2/client/ms2/uiservice.cpp:2309`

## UIUGCBannerDialog

**class** · size 0x248 (pin) · bases `UIDialog`, `UIStatusEventListener`, `UIUGCEventListener` (source) · vftable `0x142fec4d8` · source `src/ms2/client/ms2/uiugcbannerdialog.h:39` · status partial

RTTI `UIUGCBannerDialog` · TD `0x143a97dd0` · 4 RTTI vftables, 125 slots · flags: rtti-vftables

> // uiugcbannerdialog.h - UIUGCBannerDialog (RTTI .?AVUIUGCBannerDialog@@, 0x248 bytes, UI id 0x4e70, swf "UGCBannerDialog") and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `UIUGCEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x188 | `int` | `m_188` | the banner id |
| +0x190 | `Unk_DateParts` | `m_190` | now |
| +0x1c0 | `Unk_DateParts` | `m_1c0` | the day shown |
| +0x1f0 | `int` | `m_1f0` | the hour last seen |
| +0x1f4 | `int` | `m_1f4` | the day offset |
| +0x1f8 | `ATL::CRBMap<int, bool>` | `m_1f8` | the picked hours |
| +0x228 | `int` | `m_228` | the tick of the last check |
| +0x22c | `int` | `m_22c` | the thumbnail needs a refresh |
| +0x230 | `int` | `m_230` | the hours before the check time |
| +0x238 | `MS2Ptr<Unk_WcTitle>` | `m_238` | the price text |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCBannerDialog` | `0x141b34270` | `virtual`<br>`~UIUGCBannerDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141b34320` | `virtual CString`<br>`GetTypeName()` |
| 4 | own | `vfunc_ugc_4` | `0x141b35420` | `virtual void`<br>`vfunc_ugc_4(int`<br>`nDialog)` |
| 20 | own | `OnLoadInit` | `0x141b346a0` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141b34850` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x141b348d0` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141b34b60` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 49 | own | `vfunc_49` | `0x141b35070` | `virtual void`<br>`vfunc_49(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x141b34370` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141b34410` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x141b34520` | `virtual void`<br>`vfunc_72()` |
| 0 | IMessageListener | `OnMessage` | `0x141b34910` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fec4d8` · subobject +0x0 · 84 slots

COL `0x1432ca040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b36e40` | `UIUGCBannerDialog::~UIUGCBannerDialog` | yes |
| 1 | `0x141b34320` | `UIUGCBannerDialog::GetTypeName` | yes |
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
| 20 | `0x141b346a0` | `UIUGCBannerDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141b34850` | `UIUGCBannerDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141b348d0` | `UIUGCBannerDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b34b60` | `UIUGCBannerDialog::vfunc_28` | yes |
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
| 48 | `0x141b36f30` | `UIUGCBannerDialog::vfunc_48` | - |
| 49 | `0x141b35070` | `UIUGCBannerDialog::vfunc_49` | yes |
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
| 65 | `0x141b34370` | `UIUGCBannerDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141b34410` | `UIUGCBannerDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141b34520` | `UIUGCBannerDialog::vfunc_72` | yes |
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

### Vftable `0x142fec780` · subobject +0x18 · 1 slots

COL `0x1432ca118` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b34910` | `UIUGCBannerDialog::OnMessage` | yes |

### Vftable `0x142fec790` · subobject +0x178 · 32 slots

COL `0x1432ca140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b36de8` | `UIUGCBannerDialog::~UIUGCBannerDialog` | yes |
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

### Vftable `0x142fec898` · subobject +0x180 · 8 slots

COL `0x1432ca168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b36df4` | `UIUGCBannerDialog::~UIUGCBannerDialog` | yes |
| 1 | `0x140bc0ab0` | `UIUGCEventListener::vfunc_ugc_1` | - |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x141b35420` | `UIUGCBannerDialog::vfunc_ugc_4` | yes |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_4.cpp:170`, `src/ms2/client/ms2/uiservice.cpp:2105`

## UIUGCCameraDialog

**class** · size 0x1a0 (pin) · bases `UIDialog` (source) · vftable `0x142fecaa0` · source `src/ms2/client/ms2/uiugcbannerdialog.h:102` · status partial

RTTI `UIUGCCameraDialog` · TD `0x143a9db18` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

> // UIUGCCameraDialog (RTTI .?AVUIUGCCameraDialog@@, 0x1a0 bytes, UI id 0x4e5b, swf "UGCCameraDialog").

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
| +0x178 | `CStringW` | `m_178` | the snapshot file as an url |
| +0x180 | `CStringW` | `m_180` | the snapshot file as a path |
| +0x188 | `int` | `m_188` | 0 idle, 1 asked, 2 take it<br>now |
| +0x18c | `int` | `m_18c` | the snapshot rectangle |
| - | `int` | `m_190` |  |
| - | `int` | `m_194` |  |
| +0x198 | `int` | `m_198` |  |
| - | `char` | `m_pad_19c[0x1a0 - 0x19c]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCCameraDialog` | `0x141b380c0` | `virtual`<br>`~UIUGCCameraDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141b38130` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x141b38320` | `virtual void`<br>`OnLoadInit()` |
| 28 | own | `vfunc_28` | `0x141b384b0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 65 | own | `vfunc_65` | `0x141b38180` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141b381b0` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x141b381d0` | `virtual void`<br>`vfunc_72()` |
| 79 | own | `vfunc_79` | `0x141b38430` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 0 | IMessageListener | `OnMessage` | `0x141b38460` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fecaa0` · subobject +0x0 · 84 slots

COL `0x1432ca190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b38990` | `UIUGCCameraDialog::~UIUGCCameraDialog` | yes |
| 1 | `0x141b38130` | `UIUGCCameraDialog::GetTypeName` | yes |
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
| 20 | `0x141b38320` | `UIUGCCameraDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b384b0` | `UIUGCCameraDialog::vfunc_28` | yes |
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
| 48 | `0x141b389d0` | `UIUGCCameraDialog::vfunc_48` | - |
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
| 65 | `0x141b38180` | `UIUGCCameraDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141b381b0` | `UIUGCCameraDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141b381d0` | `UIUGCCameraDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x141b38430` | `UIUGCCameraDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fecd48` · subobject +0x18 · 1 slots

COL `0x1432ca230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b38460` | `UIUGCCameraDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2093`

## UIUGCCubeBillDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142e6ae98` · source `src/ms2/client/ms2/uiugccubebilldialog.h:22` · status partial

RTTI `UIUGCCubeBillDialog` · TD `0x143a758f0` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

> // uiugccubebilldialog.h - UIUGCCubeBillDialog (RTTI .?AVUIUGCCubeBillDialog@@, 0x178 bytes: a bare UIDialog, UI type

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
| static | `PendingCost` | `s_pending` | DAT_143ac8f00 |
| static | `Cost` | `s_cost` | DAT_143ac8f20 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCCubeBillDialog` | `0x140ee76a0` | `virtual`<br>`~UIUGCCubeBillDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140ee76e0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140ee7760` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140ee7f40` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x140ee8e20` | `virtual int vfunc_48(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140ee7730` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e6ae98` · subobject +0x0 · 84 slots

COL `0x14327d830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ee8b20` | `UIUGCCubeBillDialog::~UIUGCCubeBillDialog` | yes |
| 1 | `0x140ee76e0` | `UIUGCCubeBillDialog::GetTypeName` | yes |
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
| 22 | `0x140ee7760` | `UIUGCCubeBillDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140ee7f40` | `UIUGCCubeBillDialog::vfunc_28` | yes |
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
| 48 | `0x140ee8e20` | `UIUGCCubeBillDialog::vfunc_48` | yes |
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
| 67 | `0x140ee7730` | `UIUGCCubeBillDialog::vfunc_67` | yes |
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

### Vftable `0x142e6b140` · subobject +0x18 · 1 slots

COL `0x14327d8d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2241`

*Nested types:* `PendingCost`, `Cost`

## UIUGCCubeNoticeDialog

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142e8e610` · source `src/ms2/client/ms2/uiugccubenoticedialog.h:20` · status partial

RTTI `UIUGCCubeNoticeDialog` · TD `0x143a7ff80` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiugccubenoticedialog.h - UIUGCCubeNoticeDialog (RTTI .?AVUIUGCCubeNoticeDialog@@, 0x190 bytes: UIDialog + the cube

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
| +0x178 | `int` | `m_nCubeId` | the cube the notice belongs to |
| +0x180 | `CStringW` | `m_strMessage` | the notice text |
| +0x188 | `int` | `m_nDistance` | the distance the notice shows at |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCCubeNoticeDialog` | `0x140faf8a0` | `virtual`<br>`~UIUGCCubeNoticeDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140faf9f0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fafa40` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140fafb60` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x140fb0060` | `virtual int vfunc_48(`<br>`)` |

### Vftable `0x142e8e610` · subobject +0x0 · 84 slots

COL `0x143283258` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fb0020` | `UIUGCCubeNoticeDialog::`<br>`~UIUGCCubeNoticeDialog` | yes |
| 1 | `0x140faf9f0` | `UIUGCCubeNoticeDialog::GetTypeName` | yes |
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
| 22 | `0x140fafa40` | `UIUGCCubeNoticeDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fafb60` | `UIUGCCubeNoticeDialog::vfunc_28` | yes |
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
| 48 | `0x140fb0060` | `UIUGCCubeNoticeDialog::vfunc_48` | yes |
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

### Vftable `0x142e8e8b8` · subobject +0x18 · 1 slots

COL `0x1432832f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:8172`, `src/ms2/client/ms2/uiservice.cpp:2273`

## UIUGCCubeNoticePopup

**class** · size 0x98 (pin) · bases `UIObject` (source) · vftable `0x142e8f258` · source `src/ms2/client/ms2/uiugccubenoticepopup.h:18` · status partial

RTTI `UIUGCCubeNoticePopup` · TD `0x143a7ffd8` · 2 RTTI vftables, 54 slots · flags: rtti-vftables

> // UIUGCCubeNoticePopup ("UGCCubeNoticePopup", UI type 0x4f52, RTTI .?AVUIUGCCubeNoticePopup@@, 0x98 bytes): the notice

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `Vector3` | `m_ptWorld` | the world point above the cube |
| +0x74 | `int` | `m_bShown` | the popup is wanted |
| +0x78 | `int` | `m_bPending` | hide it once the movie clip is up<br>(vfunc_52) |
| +0x7c | `int` | `m_bVisible` | the last visibility sent to the movie |
| +0x80 | `egf::EntityID` | `m_idEntity` |  |
| +0x88 | `CStringW` | `m_strText` |  |
| +0x90 | `CStringW` | `m_strTitle` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCCubeNoticePopup` | `0x140fb4aa0` | `virtual`<br>`~UIUGCCubeNoticePopup(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fb4b10` | `virtual CString`<br>`GetTypeName()` |
| 15 | own | `vfunc_15` | `0x140fb4dc0` | `virtual void vfunc_15(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140fb4b60` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140fb4e60` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 41 | own | `vfunc_41` | `0x140fb51f0` | `virtual void vfunc_41(`<br>`const Scaleform::`<br>`GFx::Value& root)` |
| 52 | own | `vfunc_52` | `0x140fb4d10` | `virtual void vfunc_52(`<br>`)` |

### Vftable `0x142e8f258` · subobject +0x0 · 53 slots

COL `0x1432833e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fb5260` | `UIUGCCubeNoticePopup::~UIUGCCubeNoticePopup` | yes |
| 1 | `0x140fb4b10` | `UIUGCCubeNoticePopup::GetTypeName` | yes |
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
| 15 | `0x140fb4dc0` | `UIUGCCubeNoticePopup::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140fb4b60` | `UIUGCCubeNoticePopup::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x140fb4e60` | `UIUGCCubeNoticePopup::vfunc_28` | yes |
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
| 41 | `0x140fb51f0` | `UIUGCCubeNoticePopup::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x1422dc950` | `UISwfEntity::vfunc_43` | - |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140fb52a0` | `UIUGCCubeNoticePopup::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x140fb4d10` | `UIUGCCubeNoticePopup::vfunc_52` | yes |

### Vftable `0x142e8f408` · subobject +0x18 · 1 slots

COL `0x143283480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/functioncubeobject.h:177`

## UIUGCCubePaletteDialog

**class** · size 0x238 (pin) · bases `UIDialog`, `UIItemEventListener` (source) · vftable `0x142e6bb78` · source `src/ms2/client/ms2/uiugccubepalettedialog.h:121` · status partial

TD `0x143a7cbd8` · 3 RTTI vftables, 120 slots · flags: rtti-vftables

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
| +0x180 | `Unk_CubeFocus` | `m_focus` |  |
| +0x190 | `Unk_CubeTimer` | `m_timer` |  |
| +0x1d0 | `UGCKeyController` | `m_keys` |  |
| +0x1e8 | `Unk_CubePaletteFilter` | `m_filter` | (+0x1ec cube type, +0x1f8<br>sub category) |
| +0x208 | `ATL::CRBMap<`<br>`Unk_UGCPaletteKey, int>` | `m_map` | UI event id (2..11) -> row<br>(1..10) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCCubePaletteDialog` | `0x140eea200` | `virtual`<br>`~UIUGCCubePaletteDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140eea300` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_il1` | `0x140eea4b0` | `virtual int vfunc_il1(`<br>`)` |
| 13 | own | `vfunc_13` | `0x140eea8a0` | `virtual int vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x140eeb130` | `virtual void vfunc_14(`<br>`void* pItem)` |
| 15 | own | `vfunc_15` | `0x140eea7c0` | `virtual void vfunc_15(`<br>`)` |
| 15 | own | `vfunc_15` | `0x140eeb480` | `virtual void vfunc_15(`<br>`void*)` |
| 16 | own | `vfunc_16` | `0x140eeb4c0` | `virtual void vfunc_16(`<br>`void*)` |
| 22 | own | `OnLoadComplete` | `0x140eea620` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 32 | own | `vfunc_32` | `0x140eeaf40` | `virtual void vfunc_32(`<br>`void* p, float x, float`<br>`y)` |
| 33 | own | `vfunc_33` | `0x140eeafa0` | `virtual void vfunc_33(`<br>`void* p, float x, float`<br>`y)` |
| 35 | own | `vfunc_35` | `0x140eeb000` | `virtual void vfunc_35(`<br>`void* p, float x, float`<br>`y)` |
| 36 | own | `vfunc_36` | `0x140eeb060` | `virtual void vfunc_36(`<br>`void* p, float x, float`<br>`y)` |
| 38 | own | `vfunc_38` | `0x140eeaee0` | `virtual void vfunc_38(`<br>`void* p, float x, float`<br>`y)` |
| 39 | own | `vfunc_39` | `0x140eeb0c0` | `virtual void vfunc_39(`<br>`void* p, float x, float`<br>`y, float f)` |
| 43 | own | `vfunc_43` | `0x140eea720` | `virtual void vfunc_43(`<br>`)` |
| 45 | own | `vfunc_45` | `0x140eeb500` | `virtual void vfunc_45(`<br>`Scaleform::GFx::`<br>`Value* pRetVal, const`<br>`CString& strMethod,`<br>`ASData* pArgs)` |
| 53 | own | `vfunc_53` | `0x140eea350` | `virtual int vfunc_53(`<br>`void* pCfg)` |
| 54 | own | `vfunc_54` | `0x140eea420` | `virtual int vfunc_54(`<br>`void* pCfg)` |
| 67 | own | `vfunc_67` | `0x140eea550` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e6bb78` · subobject +0x0 · 84 slots

COL `0x14327d9f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ef0800` | `UIUGCCubePaletteDialog::`<br>`~UIUGCCubePaletteDialog` | yes |
| 1 | `0x140eea300` | `UIUGCCubePaletteDialog::GetTypeName` | yes |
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
| 13 | `0x140eea8a0` | `UIUGCCubePaletteDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x140eea7c0` | `UIUGCCubePaletteDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140eea620` | `UIUGCCubePaletteDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140eeb860` | `UIUGCCubePaletteDialog::vfunc_28` | yes |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1422dc750` | `UISwfEntity::vfunc_30` | - |
| 31 | `0x1422dc770` | `UISwfEntity::vfunc_31` | - |
| 32 | `0x140eeaf40` | `UIUGCCubePaletteDialog::vfunc_32` | yes |
| 33 | `0x140eeafa0` | `UIUGCCubePaletteDialog::vfunc_33` | yes |
| 34 | `0x1422dc7f0` | `UISwfEntity::vfunc_34` | - |
| 35 | `0x140eeb000` | `UIUGCCubePaletteDialog::vfunc_35` | yes |
| 36 | `0x140eeb060` | `UIUGCCubePaletteDialog::vfunc_36` | yes |
| 37 | `0x1422dc850` | `UISwfEntity::vfunc_37` | - |
| 38 | `0x140eeaee0` | `UIUGCCubePaletteDialog::vfunc_38` | yes |
| 39 | `0x140eeb0c0` | `UIUGCCubePaletteDialog::vfunc_39` | yes |
| 40 | `0x1422dc8b0` | `UISwfEntity::vfunc_40` | - |
| 41 | `0x141925c50` | `UIDialog::vfunc_41` | yes |
| 42 | `0x141925d60` | `UIDialog::vfunc_42` | yes |
| 43 | `0x140eea720` | `UIUGCCubePaletteDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x140eeb500` | `UIUGCCubePaletteDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140ef0be0` | `UIUGCCubePaletteDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x140eea350` | `UIUGCCubePaletteDialog::vfunc_53` | yes |
| 54 | `0x140eea420` | `UIUGCCubePaletteDialog::vfunc_54` | yes |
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
| 67 | `0x140eea550` | `UIUGCCubePaletteDialog::vfunc_67` | yes |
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

### Vftable `0x142e6be20` · subobject +0x18 · 1 slots

COL `0x14327da98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e6be30` · subobject +0x178 · 35 slots

COL `0x14327dac0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ef0770` | `UIUGCCubePaletteDialog::`<br>`~UIUGCCubePaletteDialog` | yes |
| 1 | `0x140eea4b0` | `UIUGCCubePaletteDialog::vfunc_il1` | yes |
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
| 14 | `0x140eeb130` | `UIUGCCubePaletteDialog::vfunc_14` | yes |
| 15 | `0x140eeb480` | `UIUGCCubePaletteDialog::vfunc_15` | yes |
| 16 | `0x140eeb4c0` | `UIUGCCubePaletteDialog::vfunc_16` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2221`

## UIUGCExtraCNDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e8d628` · source `src/ms2/client/ms2/uiugcextracndialog.h:15` · status partial

RTTI `UIUGCExtraCNDialog` · TD `0x143a7ff20` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiugcextracndialog.h - UIUGCExtraCNDialog (RTTI .?AVUIUGCExtraCNDialog@@, 0x180 bytes = UIDialog + the camera mode flag,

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
| +0x178 | `bool` | `m_bCameraMode` | the free camera is on |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCExtraCNDialog` | `0x140facba0` | `virtual`<br>`~UIUGCExtraCNDialog()` |
| 1 | own | `GetTypeName` | `0x140facc10` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140facbe0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140faccb0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 52 | own | `vfunc_52` | `0x140facc60` | `virtual int vfunc_52(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140facc80` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e8d628` · subobject +0x0 · 84 slots

COL `0x143282f48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fad850` | `UIUGCExtraCNDialog::~UIUGCExtraCNDialog` | yes |
| 1 | `0x140facc10` | `UIUGCExtraCNDialog::GetTypeName` | yes |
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
| 22 | `0x140facbe0` | `UIUGCExtraCNDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140faccb0` | `UIUGCExtraCNDialog::vfunc_28` | yes |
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
| 48 | `0x140fad890` | `UIUGCExtraCNDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x140facc60` | `UIUGCExtraCNDialog::vfunc_52` | yes |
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
| 67 | `0x140facc80` | `UIUGCExtraCNDialog::vfunc_67` | yes |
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

### Vftable `0x142e8d8d0` · subobject +0x18 · 1 slots

COL `0x143282fe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

## UIUGCHousingPointDialog

**class** · size 0x180 (pin) · bases `UIHomeResizeDialog`, `UIItemEventListener` (source) · vftable `0x142e8dd78` · source `src/ms2/client/ms2/uiugchousingpointdialog.h:14` · status partial

RTTI `UIUGCHousingPointDialog` · TD `0x143a7cc08` · 3 RTTI vftables, 121 slots · flags: no-fields, rtti-vftables

> // UIUGCHousingPointDialog (UI type 0x4f28, "UGCHousingPointDialog"; RTTI .?AVUIUGCHousingPointDialog@@): the housing

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHomeResizeDialog` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 7 | `UIItemEventListener` | 376 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCHousingPointDialog` | `0x140fadb80` | `virtual`<br>`~UIUGCHousingPointDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fadc30` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fadea0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140fadfd0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 52 | own | `vfunc_52` | `0x140fadd00` | `virtual int vfunc_52(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140fade40` | `virtual void vfunc_67(`<br>`)` |
| 84 | own | `vfunc_84` | `0x140fae9e0` | `virtual void vfunc_84(`<br>`)` |
| 1 | o178 | `vfunc_il1` | `0x140fadc80` | `virtual int vfunc_il1(`<br>`)` |
| 34 | o178 | `vfunc_34` | `0x140fadf60` | `virtual void vfunc_34(`<br>`)` |

### Vftable `0x142e8dd78` · subobject +0x0 · 85 slots

COL `0x143283090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140faf220` | `UIUGCHousingPointDialog::`<br>`~UIUGCHousingPointDialog` | yes |
| 1 | `0x140fadc30` | `UIUGCHousingPointDialog::GetTypeName` | yes |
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
| 22 | `0x140fadea0` | `UIUGCHousingPointDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fadfd0` | `UIUGCHousingPointDialog::vfunc_28` | yes |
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
| 43 | `0x140c2bdb0` | `UIHomeResizeDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140faf260` | `UIUGCHousingPointDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x140fadd00` | `UIUGCHousingPointDialog::vfunc_52` | yes |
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
| 67 | `0x140fade40` | `UIUGCHousingPointDialog::vfunc_67` | yes |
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
| 84 | `0x140fae9e0` | `UIUGCHousingPointDialog::vfunc_84` | yes |

### Vftable `0x142e8e028` · subobject +0x18 · 1 slots

COL `0x143283140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e8e038` · subobject +0x178 · 35 slots

COL `0x143283168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140faf210` | `UIUGCHousingPointDialog::`<br>`~UIUGCHousingPointDialog` | yes |
| 1 | `0x140fadc80` | `UIUGCHousingPointDialog::vfunc_il1` | yes |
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
| 34 | `0x140fadf60` | `UIUGCHousingPointDialog::vfunc_34` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:9839`, `src/ms2/client/ms2/uiservice.cpp:2240`, `src/ms2/client/ms2/uiugccubepalettedialog.cpp:243`

## UIUGCImageUploadDialog

**class** · size 0x190 (pin) · bases `UIDialog`, `UIStatusEventListener`, `UIUGCEventListener` (source) · vftable `0x142fed2e8` · source `src/ms2/client/ms2/uiugcimageuploaddialog.h:27` · status partial

RTTI `UIUGCImageUploadDialog` · TD `0x143a71a20` · 4 RTTI vftables, 125 slots · flags: rtti-vftables

> // uiugcimageuploaddialog.h - UIUGCImageUploadDialog (RTTI .?AVUIUGCImageUploadDialog@@, 0x190 bytes, UI id 0x4e56, swf

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `UIUGCEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x188 | `Unk_UgcOpenType` | `m_188` | the upload kind |
| +0x18c | `int` | `m_18c` | the thumbnail needs a refresh |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCImageUploadDialog` | `0x141b399c0` | `virtual`<br>`~UIUGCImageUploadDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141b39a50` | `virtual CString`<br>`GetTypeName()` |
| 4 | own | `vfunc_ugc_4` | `0x141b3a630` | `virtual void`<br>`vfunc_ugc_4(int`<br>`nDialog)` |
| 20 | own | `OnLoadInit` | `0x141b39c50` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141b39c70` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141b3a020` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 49 | own | `vfunc_49` | `0x141b3a3d0` | `virtual void`<br>`vfunc_49(`<br>`Scaleform::GFx:`<br>`:Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x141b39aa0` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141b39b40` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x141b39c10` | `virtual void`<br>`vfunc_72()` |
| 82 | own | `vfunc_82` | `0x141b3a5e0` | `virtual int`<br>`vfunc_82()` |
| 0 | IMessageListener | `OnMessage` | `0x141b39e30` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142fed2e8` · subobject +0x0 · 84 slots

COL `0x1432ca378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b3b6c0` | `UIUGCImageUploadDialog::`<br>`~UIUGCImageUploadDialog` | yes |
| 1 | `0x141b39a50` | `UIUGCImageUploadDialog::GetTypeName` | yes |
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
| 20 | `0x141b39c50` | `UIUGCImageUploadDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141b39c70` | `UIUGCImageUploadDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b3a020` | `UIUGCImageUploadDialog::vfunc_28` | yes |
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
| 48 | `0x141b3b700` | `UIUGCImageUploadDialog::vfunc_48` | - |
| 49 | `0x141b3a3d0` | `UIUGCImageUploadDialog::vfunc_49` | yes |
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
| 65 | `0x141b39aa0` | `UIUGCImageUploadDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141b39b40` | `UIUGCImageUploadDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141b39c10` | `UIUGCImageUploadDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141b3a5e0` | `UIUGCImageUploadDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fed590` · subobject +0x18 · 1 slots

COL `0x1432ca430` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b39e30` | `UIUGCImageUploadDialog::OnMessage` | yes |

### Vftable `0x142fed5a0` · subobject +0x178 · 32 slots

COL `0x1432ca458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b3b6a4` | `UIUGCImageUploadDialog::`<br>`~UIUGCImageUploadDialog` | yes |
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

### Vftable `0x142fed6a8` · subobject +0x180 · 8 slots

COL `0x1432ca480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b3b6b0` | `UIUGCImageUploadDialog::`<br>`~UIUGCImageUploadDialog` | yes |
| 1 | `0x140bc0ab0` | `UIUGCEventListener::vfunc_ugc_1` | - |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x141b3a630` | `UIUGCImageUploadDialog::vfunc_ugc_4` | yes |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_4.cpp:158`, `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:132`, `src/ms2/client/ms2/uiservice.cpp:2092`

## UIUGCItemEditDialog

**class** · size 0x260 (pin) · bases `UIDialog`, `UIStatusEventListener`, `IUIAvatarEventListener`, `UIUGCEventListener`, `IAvatarObjectEventListener` (source) · vftable `0x142feede0` · source `src/ms2/client/ms2/uiugcitemeditdialog.h:39` · status partial

RTTI `UIUGCItemEditDialog` · TD `0x143a7cb10` · 6 RTTI vftables, 134 slots · flags: rtti-vftables

> // uiugcitemeditdialog.h - UIUGCItemEditDialog (RTTI .?AVUIUGCItemEditDialog@@, 0x260 bytes, UI id 0x4e69, swf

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
| 8 | `UIUGCEventListener` | 392 | -1 | 0 | 0 | 64 | yes |
| 9 | `IAvatarObjectEventListener` | 400 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x198 | `int` | `m_nKind` | the UGC content kind (1<br>equip, 2 cube, 7 ridee) |
| +0x19c | `int` | `m_nRadioMode` | 0 my model, 1 radio<br>select, 2 none |
| +0x1a0 | `CString` | `m_strSlotBindId` | "<name>.0", the bind id<br>of the design slot |
| +0x1a8 | `MS2Ptr<CItem>` | `m_spItem` | the design item |
| +0x1b8 | `MS2Ptr<CItem>` | `m_spMadeItem` | the item the server made |
| +0x1c8 | `int` | `m_nCapture` | 0 none, 1 requested, 2<br>next frame |
| +0x1cc | `NiRect<unsigned int>` | `m_kCapture` | the capture rectangle |
| +0x1dc | `int` | `m_nImage` | the selected image (-1<br>none) |
| +0x1e0 | `int` | `m_nModel` | the model radio index<br>(-1 none) |
| +0x1e4 | `int` | `m_nDirty` | 1 avatar, 2 design data,<br>4 equip |
| +0x1e8 | `bool` | `m_bEventSale` |  |
| +0x1f0 | `MS2Ptr<UIAvatarBase>` | `m_spAvatar` | the shown avatar |
| +0x200 | `efd::SmartPointer<`<br>`UIRenderView>` | `m_spView` |  |
| +0x208 | `ATL::CAtlArray<`<br>`MS2Ptr<UIAvatarBase>`<br>`>` | `m_avatars` | per model index |
| +0x228 | `Unk_ShopTabArray` | `m_tabs` | the design categories |
| +0x248 | `int` | `m_nImagesPerPage` | "imageListCountPerPage" |
| +0x250 | `MS2Ptr<CItem>` | `m_spEditItem` | the item being re-edited |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCItemEditDialog` | `0x141b3bad0` | `virtual`<br>`~UIUGCItemEditDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141b3bc50` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `vfunc_o178_0` | `0x141b3d7e0` | `virtual int`<br>`vfunc_o178_0(void*`<br>`pAvatar)` |
| 3 | own | `vfunc_o178_1` | `0x141b3d890` | `virtual int`<br>`vfunc_o178_1(void*`<br>`pAvatar)` |
| 4 | own | `vfunc_ugc_4` | `0x141b3d770` | `virtual void`<br>`vfunc_ugc_4(int`<br>`nDialog)` |
| 16 | own | `vfunc_16` | `0x141b3cca0` | `virtual void vfunc_16(`<br>`)` |
| 17 | own | `vfunc_17` | `0x141b3ccd0` | `virtual bool vfunc_17(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x141b3bd60` | `virtual void`<br>`OnLoadComplete()` |
| 25 | own | `vfunc_25` | `0x141b3cac0` | `virtual void vfunc_25(`<br>`void* p1, TPtr<`<br>`Unk_UISwfEntity_25>`<br>`p2, void* p3, void* p4)` |
| 26 | own | `vfunc_26` | `0x141b3d180` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141b3c3d0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 49 | own | `vfunc_49` | `0x141b3d370` | `virtual void vfunc_49(`<br>`Scaleform::GFx::`<br>`Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x141b3ce00` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141b3cea0` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x141b3d1b0` | `virtual void vfunc_72(`<br>`)` |
| 73 | own | `vfunc_73` | `0x141b3bca0` | `virtual int vfunc_73(`<br>`)` |

### Vftable `0x142feede0` · subobject +0x0 · 84 slots

COL `0x1432ca4a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b473c0` | `UIUGCItemEditDialog::~UIUGCItemEditDialog` | yes |
| 1 | `0x141b3bc50` | `UIUGCItemEditDialog::GetTypeName` | yes |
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
| 16 | `0x141b3cca0` | `UIUGCItemEditDialog::vfunc_16` | yes |
| 17 | `0x141b3ccd0` | `UIUGCItemEditDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141b3bd60` | `UIUGCItemEditDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x141b3cac0` | `UIUGCItemEditDialog::vfunc_25` | yes |
| 26 | `0x141b3d180` | `UIUGCItemEditDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b3c3d0` | `UIUGCItemEditDialog::vfunc_28` | yes |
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
| 48 | `0x141b47860` | `UIUGCItemEditDialog::vfunc_48` | - |
| 49 | `0x141b3d370` | `UIUGCItemEditDialog::vfunc_49` | yes |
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
| 65 | `0x141b3ce00` | `UIUGCItemEditDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141b3cea0` | `UIUGCItemEditDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141b3d1b0` | `UIUGCItemEditDialog::vfunc_72` | yes |
| 73 | `0x141b3bca0` | `UIUGCItemEditDialog::vfunc_73` | yes |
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

### Vftable `0x142fef088` · subobject +0x18 · 1 slots

COL `0x1432ca598` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fef098` · subobject +0x178 · 32 slots

COL `0x1432ca5c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b47260` | `UIUGCItemEditDialog::~UIUGCItemEditDialog` | yes |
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

### Vftable `0x142fef1a0` · subobject +0x180 · 4 slots

COL `0x1432ca5e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b3d7e0` | `UIUGCItemEditDialog::vfunc_o178_0` | yes |
| 1 | `0x141b3d890` | `UIUGCItemEditDialog::vfunc_o178_1` | yes |
| 2 | `0x140cb1810` | `IUIAvatarEventListener::vfunc_o178_2` | yes |
| 3 | `0x140cb1820` | `IUIAvatarEventListener::vfunc_o178_3` | yes |

### Vftable `0x142fef1c8` · subobject +0x188 · 8 slots

COL `0x1432ca610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b4726c` | `UIUGCItemEditDialog::~UIUGCItemEditDialog` | yes |
| 1 | `0x140bc0ab0` | `UIUGCEventListener::vfunc_ugc_1` | - |
| 2 | `0x140bc0a80` | `UIUGCEventListener::vfunc_ugc_2` | - |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x141b3d770` | `UIUGCItemEditDialog::vfunc_ugc_4` | yes |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

### Vftable `0x142fef210` · subobject +0x190 · 5 slots

COL `0x1432ca638` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f7ee0` | `IAvatarObjectEventListener::vfunc_0` | - |
| 1 | `0x1409f7ef0` | `IAvatarObjectEventListener::vfunc_1` | - |
| 2 | `0x1409f7eb0` | `IAvatarObjectEventListener::vfunc_2` | - |
| 3 | `0x1409f7ed0` | `IAvatarObjectEventListener::vfunc_3` | - |
| 4 | `0x1409f7ec0` | `IAvatarObjectEventListener::vfunc_4` | - |

*Other unit-local views:* `src/ms2/client/ms2/invenslot.cpp:231`, `src/ms2/client/ms2/ugcmanager_4.cpp:163`, `src/ms2/client/ms2/uiservice.cpp:2099`, `src/ms2/client/ms2/uiugccubepalettedialog.cpp:249`

## UIUGCModelHouseDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e8e248` · source `src/ms2/client/ms2/uiugcmodelhousedialog.h:16` · status partial

RTTI `UIUGCModelHouseDialog` · TD `0x143a7ff50` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // (0x37, sub-op 2). RTTI .?AVUIUGCModelHouseDialog@@, 0x180 bytes (UIDialog 0x178 + the plot), vftables at +0 and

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
| +0x178 | `int` | `m_nPlot` | the plot the concept is applied to (0 = none) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCModelHouseDialog` | `0x140faf410` | `virtual`<br>`~UIUGCModelHouseDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140faf450` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140faf4d0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x140faf710` | `virtual int vfunc_48(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140faf4a0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e8e248` · subobject +0x0 · 84 slots

COL `0x143283190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140faf6d0` | `UIUGCModelHouseDialog::`<br>`~UIUGCModelHouseDialog` | yes |
| 1 | `0x140faf450` | `UIUGCModelHouseDialog::GetTypeName` | yes |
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
| 22 | `0x140faf4d0` | `UIUGCModelHouseDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140faf4f0` | `UIUGCModelHouseDialog::vfunc_28` | yes |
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
| 48 | `0x140faf710` | `UIUGCModelHouseDialog::vfunc_48` | yes |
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
| 67 | `0x140faf4a0` | `UIUGCModelHouseDialog::vfunc_67` | yes |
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

### Vftable `0x142e8e4f0` · subobject +0x18 · 1 slots

COL `0x143283230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2256`

## UIUGCPortalDialog

**class** · size 0x1b0 (pin) · bases `UIDialog` (source) · vftable `0x142e8ee78` · source `src/ms2/client/ms2/uiugcportaldialog.h:19` · status partial

RTTI `UIUGCPortalDialog` · TD `0x143a7ffb0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiugcportaldialog.h - UIUGCPortalDialog (RTTI .?AVUIUGCPortalDialog@@, 0x1b0 bytes, UI id 0x4f1f, swf "UGCPortalDialog"): the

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
| +0x178 | `int` | `m_178` | portal id |
| +0x180 | `CStringW` | `m_180` | title |
| +0x188 | `int` | `m_188` | trigger |
| +0x18c | `int` | `m_18c` | target type |
| +0x190 | `CStringW` | `m_190` | current target |
| +0x198 | `std::vector<std::wstring>` | `m_198` | target names (sorted) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCPortalDialog` | `0x140fb0210` | `virtual`<br>`~UIUGCPortalDialog()` |
| 1 | own | `GetTypeName` | `0x140fb05e0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fb0630` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140fb07d0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |

### Vftable `0x142e8ee78` · subobject +0x0 · 84 slots

COL `0x143283320` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fb4360` | `UIUGCPortalDialog::~UIUGCPortalDialog` | yes |
| 1 | `0x140fb05e0` | `UIUGCPortalDialog::GetTypeName` | yes |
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
| 22 | `0x140fb0630` | `UIUGCPortalDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fb07d0` | `UIUGCPortalDialog::vfunc_28` | yes |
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
| 48 | `0x140fb4410` | `UIUGCPortalDialog::vfunc_48` | - |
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

### Vftable `0x142e8f120` · subobject +0x18 · 1 slots

COL `0x1432833c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:8171`, `src/ms2/client/ms2/uiservice.cpp:2233`

## UIUGCPVPControlDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e8f4b0` · source `src/ms2/client/ms2/uiugcpvpcontroldialog.cpp:27` · status partial

RTTI `UIUGCPVPControlDialog` · TD `0x143a80008` · 2 RTTI vftables, 85 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

> // UIUGCPVPControlDialog: RTTI .?AVUIUGCPVPControlDialog@@, vftables (primary) and +0x18 (IMessageListener).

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
| +0x178 | `unsigned char` | `m_b178` | the six option flags |
| - | `unsigned char` | `m_b179` |  |
| - | `unsigned char` | `m_b17a` |  |
| - | `unsigned char` | `m_b17b` |  |
| - | `unsigned char` | `m_b17c` |  |
| - | `unsigned char` | `m_b17d` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUGCPVPControlDialog` | `0x140fb5460` | `virtual`<br>`~UIUGCPVPControlDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fb54a0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fb54f0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |

### Vftable `0x142e8f4b0` · subobject +0x0 · 84 slots

COL `0x1432834a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fb5b30` | `UIUGCPVPControlDialog::`<br>`~UIUGCPVPControlDialog` | yes |
| 1 | `0x140fb54a0` | `UIUGCPVPControlDialog::GetTypeName` | yes |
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
| 22 | `0x140fb54f0` | `UIUGCPVPControlDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fb5790` | `UIUGCPVPControlDialog::vfunc_28` | yes |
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
| 48 | `0x140fb5b70` | `UIUGCPVPControlDialog::vfunc_48` | - |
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

### Vftable `0x142e8f758` · subobject +0x18 · 1 slots

COL `0x143283548` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:8173`, `src/ms2/client/ms2/uiservice.cpp:2286`

## UIUnlimitedEnchantDialog

**class** · size 0x1d8 (pin) · bases `UIDialog` (source) · vftable `0x142e8fc80` · source `src/ms2/client/ms2/uiunlimitedenchantdialog.h:34` · status partial

RTTI `UIUnlimitedEnchantDialog` · TD `0x143a80038` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiunlimitedenchantdialog.h - UIUnlimitedEnchantDialog (RTTI .?AVUIUnlimitedEnchantDialog@@, 0x1d8 bytes, UI type 0x4f97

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
| +0x178 | `ATL::CAtlArray<MS2Ptr<`<br>`CItem> >` | `m_items` | the listed items |
| +0x198 | `ItemSlotBinder` | `m_binder` | binds the shown items to<br>slots |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUnlimitedEnchantDialog` | `0x140fb5d70` | `virtual`<br>`~UIUnlimitedEnchantDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fb5de0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fb5ee0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140fb61e0` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x140fb5e30` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140fb5e50` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140fb5ec0` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e8fc80` · subobject +0x0 · 84 slots

COL `0x143283570` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fb7c50` | `UIUnlimitedEnchantDialog::`<br>`~UIUnlimitedEnchantDialog` | yes |
| 1 | `0x140fb5de0` | `UIUnlimitedEnchantDialog::GetTypeName` | yes |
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
| 22 | `0x140fb5ee0` | `UIUnlimitedEnchantDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fb5f10` | `UIUnlimitedEnchantDialog::vfunc_28` | yes |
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
| 43 | `0x140fb61e0` | `UIUnlimitedEnchantDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140fb7c90` | `UIUnlimitedEnchantDialog::vfunc_48` | - |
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
| 65 | `0x140fb5e30` | `UIUnlimitedEnchantDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fb5e50` | `UIUnlimitedEnchantDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140fb5ec0` | `UIUnlimitedEnchantDialog::vfunc_72` | yes |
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

### Vftable `0x142e8ff28` · subobject +0x18 · 1 slots

COL `0x143283610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:974`, `src/ms2/client/ms2/uiservice.cpp:2322`

## UIUpperHpBar

**class** · size 0x3c0 (pin) · bases `UIHeadUpDisplay`, `UIEntityEventListener` (source) · vftable `0x142fefde0` · source `src/ms2/client/ms2/uiupperhpbar.h:31` · status partial

TD `0x143a68780` · 3 RTTI vftables, 59 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIHeadUpDisplay` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIEntityEventListener` | 112 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `UpperHpBarEntity` | `m_entities[4]` |  |
| +0x3b8 | `UpperHpBarEntity*` | `m_current` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUpperHpBar` | - | `virtual ~UIUpperHpBar()` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName()` |
| 2 | own | `vfunc_o70_2` | - | `virtual void vfunc_o70_2(const`<br>`void* pId)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char*,const Scaleform::GFx::`<br>`Value*,unsigned int)` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41(const`<br>`Scaleform::GFx::Value&)` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |

### Vftable `0x142fefde0` · subobject +0x0 · 52 slots

COL `0x1432ca860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b4df20` | `UIUpperHpBar::~UIUpperHpBar` | yes |
| 1 | `0x141b4bf90` | `UIUpperHpBar::GetTypeName` | yes |
| 2 | `0x141986cc0` | `UIHeadUpDisplay::vfunc_2` | yes |
| 3 | `0x141b4c3c0` | `UIUpperHpBar::vfunc_3` | yes |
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
| 15 | `0x141b4c330` | `UIUpperHpBar::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141b4bfe0` | `UIUpperHpBar::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141b4c130` | `UIUpperHpBar::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x141b4d120` | `UIUpperHpBar::vfunc_28` | yes |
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
| 41 | `0x141b4c1f0` | `UIUpperHpBar::vfunc_41` | yes |
| 42 | `0x14131ee90` | `UIObject::vfunc_42` | yes |
| 43 | `0x141b4c260` | `UIUpperHpBar::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141b4e460` | `UIUpperHpBar::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142feff88` · subobject +0x18 · 1 slots

COL `0x1432ca908` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

### Vftable `0x142feff98` · subobject +0x70 · 6 slots

COL `0x1432ca930` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b4de90` | `UIUpperHpBar::~UIUpperHpBar` | yes |
| 1 | `0x141930750` | `UIEntityEventListener::vfunc_1` | yes |
| 2 | `0x141b4c3e0` | `UIUpperHpBar::vfunc_o70_2` | yes |
| 3 | `0x141930790` | `UIEntityEventListener::vfunc_3` | yes |
| 4 | `0x1419307c0` | `UIEntityEventListener::vfunc_4` | yes |
| 5 | `0x1419307f0` | `UIEntityEventListener::vfunc_5` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:302`

## UIUpperHudDialog

**class** · size 0x1b8 (pin) · bases `UIHeadUpDisplay`, `UIStatusEventListener` (source) · vftable `0x142ef4ba8` · source `src/ms2/client/ms2/uiupperhuddialog.h:36` · status partial

TD `0x143a84ff8` · 3 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x78 | `int` | `m_nHour` | hour shown by the clock |
| +0x7c | `int` | `m_nMinute` |  |
| +0x80 | `int` | `m_nMaidReady` | number of maids that<br>finished |
| +0x88 | `MS2Ptr<Unk_HudButton>` | `m_tokenPocket` | "m_tokenPocketButton" |
| +0x98 | `MS2Ptr<Unk_HudButton>` | `m_maidStatus` | "m_maidStatusButton" |
| +0xa8 | `MS2Ptr<Unk_HudButton>` | `m_pcBang` | "m_pcBangButton" |
| +0xb8 | `MS2Ptr<Unk_HudButton>` | `m_pcBangCn1` | "m_pcBangButtonCn1" |
| +0xc8 | `MS2Ptr<Unk_HudButton>` | `m_pcBangCn2` | "m_pcBangButtonCn2" |
| +0xd8 | `MS2Ptr<Unk_HudButton>` | `m_fishingBook` | "m_fishingBookButton" |
| +0xe8 | `MS2Ptr<Unk_HudButton>` | `m_keyboardGuide` | "m_keyboardGuideButton" |
| +0xf8 | `MS2Ptr<Unk_HudButton>` | `m_keyboardMode` | "m_keyboardMode" |
| +0x108 | `MS2Ptr<Unk_HudButton>` | `m_mouseMode` | "m_mouseMode" |
| +0x118 | `MS2Ptr<Unk_HudButton>` | `m_gamePadOn` | "m_gamePadOn" |
| +0x128 | `MS2Ptr<Unk_HudButton>` | `m_gamePadOff` | "m_gamePadOff" |
| +0x138 | `MS2Ptr<Unk_HudButton>` | `m_search` | "m_searchButton" |
| +0x148 | `MS2Ptr<Unk_HudInput>` | `m_searchInput` | "m_searchInput" |
| +0x158 | `MS2Ptr<ASMovieClip>` | `m_searchDungeon` | "m_searchDungeon" |
| +0x168 | `MS2Ptr<ASMovieClip>` | `m_eventText` | "m_eventText" (notice<br>ticker clip) |
| +0x178 | `MS2Ptr<ASTextField>` | `m_noticeText` | its "textField" |
| +0x188 | `Unk_IntervalTimer` | `m_timer` | clock poll |
| +0x190 | `int` | `m_nHotTime` | last hot time shown |
| +0x198 | `CStringW` | `m_strNotice` | ticker text |
| +0x1a0 | `bool` | `m_bNoticeOnce` | ticker text was set from<br>outside |
| +0x1a4 | `float` | `m_fNoticeSpeed` | ticker pixels per frame<br>unit (default 50) |
| +0x1a8 | `float` | `m_fNoticePos` | ticker scroll position |
| +0x1ac | `int` | `m_nNoticeY` | ticker text y |
| +0x1b0 | `int` | `m_nNoticeWidth` | width of one ticker text |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIUpperHudDialog` | - | `virtual ~UIUpperHudDialog()` |
| 1 | own | `GetTypeName` | - | `virtual CString GetTypeName(`<br>`)` |
| 2 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete(`<br>`)` |
| 11 | own | `vfunc_oa0_11` | - | `virtual void vfunc_oa0_11(`<br>`void* a1)` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13()` |
| 14 | own | `vfunc_oa0_14` | - | `virtual void vfunc_oa0_14(`<br>`void* a1, int a2)` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, const CString&`<br>`strMethod, ASData* pArgs)` |
| 46 | own | `vfunc_46` | - | `virtual int vfunc_46()` |
| 48 | own | `vfunc_48` | - | `virtual int vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |

### Vftable `0x142ef4ba8` · subobject +0x0 · 52 slots

COL `0x143293690` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135a3a0` | `UIUpperHudDialog::~UIUpperHudDialog` | yes |
| 1 | `0x141353e80` | `UIUpperHudDialog::GetTypeName` | yes |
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
| 13 | `0x141356680` | `UIUpperHudDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1413567f0` | `UIUpperHudDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141353ed0` | `UIUpperHudDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1413561c0` | `UIUpperHudDialog::vfunc_26` | yes |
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
| 45 | `0x141356580` | `UIUpperHudDialog::vfunc_45` | yes |
| 46 | `0x141356b80` | `UIUpperHudDialog::vfunc_46` | yes |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14135a570` | `UIUpperHudDialog::vfunc_48` | yes |
| 49 | `0x1413565c0` | `UIUpperHudDialog::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142ef4d50` · subobject +0x18 · 1 slots

COL `0x143293738` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

### Vftable `0x142ef4d60` · subobject +0x70 · 32 slots

COL `0x143293760` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135a290` | `UIUpperHudDialog::~UIUpperHudDialog` | yes |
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
| 11 | `0x141356850` | `UIUpperHudDialog::vfunc_oa0_11` | yes |
| 12 | `0x140aa6ed0` | `UIStatusEventListener::vfunc_oa0_12` | yes |
| 13 | `0x140aa6ee0` | `UIStatusEventListener::vfunc_oa0_13` | yes |
| 14 | `0x141356950` | `UIUpperHudDialog::vfunc_oa0_14` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:1998`

## UIVIPDialog

**class** · size 0x1d8 (pin) · bases `UIDialog` (source) · vftable `0x142e90388` · source `src/ms2/client/ms2/uivipdialog.h:18` · status partial

RTTI `UIVIPDialog` · TD `0x143a80068` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uivipdialog.h - UIVIPDialog (RTTI .?AVUIVIPDialog@@, base UIDialog; 0x1d8 bytes): the VIP membership window ("VIPDialog",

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
| +0x178 | `ATL::CAtlArray<`<br>`CString>` | `m_bindIds` | (only constructed and<br>destroyed here) |
| +0x198 | `ATL::CAtlList<`<br>`unsigned>` | `m_claimedIds` | benefit ids already<br>claimed |
| +0x1c8 | `__int64` | `m_nVipEnd` | the VIP end time of the<br>last listing |
| +0x1d0 | `int` | `m_nVip` | the VIP flag of the last<br>listing |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIVIPDialog` | `0x140fb7e70` | `virtual ~UIVIPDialog()` |
| 1 | own | `GetTypeName` | `0x140fb7ee0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fb8040` | `virtual void OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140fb80f0` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x140fb9990` | `virtual int vfunc_48()` |
| 49 | own | `vfunc_49` | `0x140fb8240` | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140fb7f30` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140fb7f60` | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | `0x140fb7f80` | `virtual void vfunc_72()` |

### Vftable `0x142e90388` · subobject +0x0 · 84 slots

COL `0x143283638` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fb98d0` | `UIVIPDialog::~UIVIPDialog` | yes |
| 1 | `0x140fb7ee0` | `UIVIPDialog::GetTypeName` | yes |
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
| 22 | `0x140fb8040` | `UIVIPDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fb80f0` | `UIVIPDialog::vfunc_28` | yes |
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
| 48 | `0x140fb9990` | `UIVIPDialog::vfunc_48` | yes |
| 49 | `0x140fb8240` | `UIVIPDialog::vfunc_49` | yes |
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
| 65 | `0x140fb7f30` | `UIVIPDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fb7f60` | `UIVIPDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140fb7f80` | `UIVIPDialog::vfunc_72` | yes |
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

### Vftable `0x142e90630` · subobject +0x18 · 1 slots

COL `0x1432836d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1088`, `src/ms2/client/ms2/uiservice.cpp:2226`

## UIVIPGoodsShopDialog

**class** · size 0x1f0 (pin) · bases `UIDialog` (source) · vftable `0x142e910f8` · source `src/ms2/client/ms2/uivipgoodsshopdialog.h:32` · status partial

RTTI `UIVIPGoodsShopDialog` · TD `0x143a80330` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uivipgoodsshopdialog.h - UIVIPGoodsShopDialog (RTTI .?AVUIVIPGoodsShopDialog@@, base UIDialog; 0x1f0 bytes): the VIP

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
| +0x178 | `ATL::CAtlArray<`<br>`CString>` | `m_bindIds` | the bind ids of the listed<br>bonus items |
| +0x198 | `ATL::CAtlMap<`<br>`unsigned, unsigned>` | `m_mapBought` | goods id -> bought count<br>in the limit period |
| +0x1e0 | `Unk_IntervalTimer` | `m_timer` | poll of the bought goods |
| +0x1e8 | `unsigned` | `m_nGoodsCount` | the listed goods |
| +0x1ec | `int` | `m_bReady` | the bought goods arrived |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIVIPGoodsShopDialog` | `0x140fb9bc0` | `virtual`<br>`~UIVIPGoodsShopDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fb9c30` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fb9e10` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140fb9e90` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x140fbfaf0` | `virtual int vfunc_48(`<br>`)` |
| 49 | own | `vfunc_49` | `0x140fb9f70` | `virtual void vfunc_49(`<br>`Scaleform::GFx::`<br>`Value* pRetVal,`<br>`ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140fb9c80` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140fb9cb0` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140fb9d50` | `virtual void vfunc_72(`<br>`)` |
| 79 | own | `vfunc_79` | `0x140fba7a0` | `virtual void vfunc_79(`<br>`void* pPacket)` |

### Vftable `0x142e910f8` · subobject +0x0 · 84 slots

COL `0x143283700` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fbfaa0` | `UIVIPGoodsShopDialog::~UIVIPGoodsShopDialog` | yes |
| 1 | `0x140fb9c30` | `UIVIPGoodsShopDialog::GetTypeName` | yes |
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
| 22 | `0x140fb9e10` | `UIVIPGoodsShopDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fb9e90` | `UIVIPGoodsShopDialog::vfunc_28` | yes |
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
| 48 | `0x140fbfaf0` | `UIVIPGoodsShopDialog::vfunc_48` | yes |
| 49 | `0x140fb9f70` | `UIVIPGoodsShopDialog::vfunc_49` | yes |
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
| 65 | `0x140fb9c80` | `UIVIPGoodsShopDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fb9cb0` | `UIVIPGoodsShopDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140fb9d50` | `UIVIPGoodsShopDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x140fba7a0` | `UIVIPGoodsShopDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e913a0` · subobject +0x18 · 1 slots

COL `0x1432837a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2228`

## UIVisitorsBookDialog

**class** · size 0x198 (pin) · bases `UIWebBrowserBase` (source) · vftable `0x142ef53e0` · source `src/ms2/client/ms2/uiupperhuddialog.h:172` · status partial

TD `0x143a882e0` · 3 RTTI vftables, 97 slots · flags: no-fields, rtti-vftables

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x14135b5c0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x14135b610` | `virtual void OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x14135b8d0` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x14135bc10` | `virtual int vfunc_48()` |
| 87 | own | `vfunc_87` | `0x14135b920` | `virtual void vfunc_87(`<br>`SIZE* pSize)` |
| 90 | own | `vfunc_90` | `0x14135b950` | `virtual bool vfunc_90(`<br>`POINT* pPos)` |

### Vftable `0x142ef53e0` · subobject +0x0 · 91 slots

COL `0x1432939c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135bbd0` | `UIVisitorsBookDialog::~UIVisitorsBookDialog` | - |
| 1 | `0x14135b5c0` | `UIVisitorsBookDialog::GetTypeName` | yes |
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
| 22 | `0x14135b610` | `UIVisitorsBookDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x14135f0b0` | `UIWebBrowserBase::vfunc_25` | yes |
| 26 | `0x14135f040` | `UIWebBrowserBase::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14135b8d0` | `UIVisitorsBookDialog::vfunc_28` | yes |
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
| 48 | `0x14135bc10` | `UIVisitorsBookDialog::vfunc_48` | yes |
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
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x14135f020` | `UIWebBrowserBase::vfunc_73` | yes |
| 74 | `0x14135f480` | `UIWebBrowserBase::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x14135ed30` | `UIWebBrowserBase::vfunc_84` | yes |
| 85 | `0x14135ee20` | `UIWebBrowserBase::vfunc_85` | yes |
| 86 | `0x14135ee80` | `UIWebBrowserBase::vfunc_86` | yes |
| 87 | `0x14135b920` | `UIVisitorsBookDialog::vfunc_87` | yes |
| 88 | `0x14135f010` | `UIWebBrowserBase::vfunc_88` | yes |
| 89 | `0x14135f660` | `UIWebBrowserBase::vfunc_89` | yes |
| 90 | `0x14135b950` | `UIVisitorsBookDialog::vfunc_90` | yes |

### Vftable `0x142ef56c0` · subobject +0x18 · 1 slots

COL `0x143293a80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142ef56d0` · subobject +0x178 · 5 slots

COL `0x143293aa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135bbb8` | `UIVisitorsBookDialog::~UIVisitorsBookDialog` | - |
| 1 | `0x140e99b00` | `UIDialogEventListener::vfunc_dl_1` | - |
| 2 | `0x140e99af0` | `UIDialogEventListener::vfunc_dl_2` | - |
| 3 | `0x140e99b20` | `UIDialogEventListener::vfunc_dl_3` | - |
| 4 | `0x140e99b10` | `UIDialogEventListener::vfunc_dl_4` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2175`

## UIVisualEffectDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142ef5de8` · source `src/ms2/client/ms2/uiupperhuddialog.h:185` · status partial

TD `0x143a88310` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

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
| 0 | own | `~UIVisualEffectDialog` | `0x14135bc70` | `virtual`<br>`~UIVisualEffectDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14135bcb0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x14135bd00` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x14135c5f0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x14135dea0` | `virtual int vfunc_48(`<br>`)` |

### Vftable `0x142ef5de8` · subobject +0x0 · 84 slots

COL `0x143293ad0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135dda0` | `UIVisualEffectDialog::~UIVisualEffectDialog` | yes |
| 1 | `0x14135bcb0` | `UIVisualEffectDialog::GetTypeName` | yes |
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
| 22 | `0x14135bd00` | `UIVisualEffectDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14135c5f0` | `UIVisualEffectDialog::vfunc_28` | yes |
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
| 48 | `0x14135dea0` | `UIVisualEffectDialog::vfunc_48` | yes |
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

### Vftable `0x142ef6090` · subobject +0x18 · 1 slots

COL `0x143293b70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2069`

## UIWatchAGameDialog

**class** · size 0x238 (pin) · bases `UIDialog` (source) · vftable `0x142e91830` · source `src/ms2/client/ms2/uiwatchagamedialog.h:15` · status partial

RTTI `UIWatchAGameDialog` · TD `0x143a80420` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiwatchagamedialog.h - UIWatchAGameDialog (RTTI .?AVUIWatchAGameDialog@@, 0x238 bytes, UIDialog, UI id 0x4f91, swf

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
| +0x178 | `bool` | `m_bFolded` |  |
| +0x17c | `int` | `m_nValue` |  |
| +0x180 | `int` | `m_nCharId` |  |
| +0x184 | `bool` | `m_bFlag` |  |
| +0x188 | `int` | `m_nCamera` | index into m_cameras, -1 =<br>none |
| +0x190 | `std::vector<int>` | `m_cameras` | the camera triggers |
| +0x1a8 | `MS2Ptr<Unk_140acd6e0>` | `m_foldButton` | "m_foldButton" |
| +0x1b8 | `MS2Ptr<Unk_140acd6e0>` | `m_buttons[4]` | "m_button" of each action<br>clip |
| +0x1f8 | `MS2Ptr<ASMovieClip>` | `m_clips[4]` | "m_actionButton1..4" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWatchAGameDialog` | `0x140fc0930` | `virtual`<br>`~UIWatchAGameDialog()` |
| 1 | own | `GetTypeName` | `0x140fc09f0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fc0bf0` | `virtual void`<br>`OnLoadComplete()` |
| 43 | own | `vfunc_43` | `0x140fc1300` | `virtual void vfunc_43(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140fc0a40` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e91830` · subobject +0x0 · 84 slots

COL `0x143283950` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fc1ca0` | `UIWatchAGameDialog::~UIWatchAGameDialog` | yes |
| 1 | `0x140fc09f0` | `UIWatchAGameDialog::GetTypeName` | yes |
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
| 22 | `0x140fc0bf0` | `UIWatchAGameDialog::OnLoadComplete` | yes |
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
| 43 | `0x140fc1300` | `UIWatchAGameDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140fc1ce0` | `UIWatchAGameDialog::vfunc_48` | - |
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
| 67 | `0x140fc0a40` | `UIWatchAGameDialog::vfunc_67` | yes |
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

### Vftable `0x142e91ad8` · subobject +0x18 · 1 slots

COL `0x1432839f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:5207`, `src/ms2/client/ms2/uiservice.cpp:2316`

## UIWeaponDummyDialog

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142ef6308` · source `src/ms2/client/ms2/uiupperhuddialog.h:214` · status partial

TD `0x143a88340` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `NiPoint3` | `m_rotation` |  |
| +0x184 | `NiPoint3` | `m_translation` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeaponDummyDialog` | `0x14135e250` | `virtual`<br>`~UIWeaponDummyDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14135e290` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x14135e2e0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x14135e3f0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x14135eab0` | `virtual int vfunc_48(`<br>`)` |
| 67 | own | `vfunc_67` | `0x14135e540` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142ef6308` · subobject +0x0 · 84 slots

COL `0x143293b98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135ea70` | `UIWeaponDummyDialog::~UIWeaponDummyDialog` | yes |
| 1 | `0x14135e290` | `UIWeaponDummyDialog::GetTypeName` | yes |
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
| 22 | `0x14135e2e0` | `UIWeaponDummyDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14135e3f0` | `UIWeaponDummyDialog::vfunc_28` | yes |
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
| 48 | `0x14135eab0` | `UIWeaponDummyDialog::vfunc_48` | yes |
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
| 67 | `0x14135e540` | `UIWeaponDummyDialog::vfunc_67` | yes |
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

### Vftable `0x142ef65b0` · subobject +0x18 · 1 slots

COL `0x143293c38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2064`

## UIWebBrowser

**class** · size 0x220 (pin) · bases `UIWebBrowserBase` (source) · vftable `0x142ff0410` · source `src/ms2/client/ms2/uiwebbrowser.h:14` · status partial

RTTI `UIWebBrowser` · TD `0x143a71de8` · 3 RTTI vftables, 98 slots · flags: rtti-vftables

> // uiwebbrowser.h - UIWebBrowser (RTTI .?AVUIWebBrowser@@, 0x220 bytes, UIWebBrowserBase, UI id 0x4e6a, swf "WebBrowser"): the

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
| +0x198 | `MS2Ptr<Unk_140acd6e0>` | `m_btnHome` | "m_btnHome" |
| +0x1a8 | `MS2Ptr<Unk_140acd6e0>` | `m_btnPrev` | "m_btnPrev" |
| +0x1b8 | `MS2Ptr<Unk_140acd6e0>` | `m_btnNext` | "m_btnNext" |
| +0x1c8 | `MS2Ptr<Unk_140acd6e0>` | `m_btnRefresh` | "m_btnRefresh" |
| +0x1d8 | `MS2Ptr<Unk_140acd6e0>` | `m_btnMinSize` | "m_btnMinSize" |
| +0x1e8 | `MS2Ptr<Unk_140acd6e0>` | `m_btnMaxSize` | "m_btnMaxSize" |
| +0x1f8 | `CString` | `m_strStored` | the page reported by the<br>browser |
| +0x200 | `int` | `m_nWidth` | current browser size |
| +0x204 | `int` | `m_nHeight` |  |
| +0x208 | `unsigned int` | `m_nSmallSize` | "m_textureSize" |
| +0x20c | `int` | `m_nMinWidth` | the constants: small size |
| +0x210 | `int` | `m_nMinHeight` |  |
| +0x214 | `int` | `m_nMaxWidth` | large size |
| +0x218 | `int` | `m_nMaxHeight` |  |
| +0x21c | `bool` | `m_bResizable` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWebBrowser` | `0x141b4f470` | `virtual ~UIWebBrowser()` |
| 1 | own | `GetTypeName` | `0x141b4f620` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x141b4f690` | `virtual void OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x141b4f820` | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x141b50250` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141b50530` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x141b50380` | `virtual void vfunc_43()` |
| 65 | own | `vfunc_65` | `0x141b4f670` | `virtual int vfunc_65()` |
| 84 | own | `vfunc_84` | `0x141b50610` | `virtual void vfunc_84(bool`<br>`bVisible)` |
| 88 | own | `vfunc_88` | `0x141b503c0` | `virtual int vfunc_88()` |
| 89 | own | `vfunc_89` | `0x141b50680` | `virtual void vfunc_89(`<br>`const CString& strUrl)` |
| 91 | own | `vfunc_91` | `0x141b50990` | `virtual bool vfunc_91()` |

### Vftable `0x142ff0410` · subobject +0x0 · 92 slots

COL `0x1432ca9d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b513a0` | `UIWebBrowser::~UIWebBrowser` | yes |
| 1 | `0x141b4f620` | `UIWebBrowser::GetTypeName` | yes |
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
| 20 | `0x141b4f690` | `UIWebBrowser::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141b4f820` | `UIWebBrowser::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x14135f0b0` | `UIWebBrowserBase::vfunc_25` | yes |
| 26 | `0x141b50250` | `UIWebBrowser::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b50530` | `UIWebBrowser::vfunc_28` | yes |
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
| 43 | `0x141b50380` | `UIWebBrowser::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141b513e0` | `UIWebBrowser::vfunc_48` | - |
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
| 65 | `0x141b4f670` | `UIWebBrowser::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x14135f080` | `UIWebBrowserBase::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x14135f020` | `UIWebBrowserBase::vfunc_73` | yes |
| 74 | `0x14135f480` | `UIWebBrowserBase::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x141b50610` | `UIWebBrowser::vfunc_84` | yes |
| 85 | `0x14135ee20` | `UIWebBrowserBase::vfunc_85` | yes |
| 86 | `0x14135ee80` | `UIWebBrowserBase::vfunc_86` | yes |
| 87 | `0x14135eee0` | `UIWebBrowserBase::vfunc_87` | yes |
| 88 | `0x141b503c0` | `UIWebBrowser::vfunc_88` | yes |
| 89 | `0x141b50680` | `UIWebBrowser::vfunc_89` | yes |
| 90 | `0x14135f840` | `UIWebBrowserBase::vfunc_90` | yes |
| 91 | `0x141b50990` | `UIWebBrowser::vfunc_91` | yes |

### Vftable `0x142ff06f8` · subobject +0x18 · 1 slots

COL `0x1432caa00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142ff0708` · subobject +0x178 · 5 slots

COL `0x1432caa28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b51290` | `UIWebBrowser::~UIWebBrowser` | yes |
| 1 | `0x140e99b00` | `UIDialogEventListener::vfunc_dl_1` | - |
| 2 | `0x140e99af0` | `UIDialogEventListener::vfunc_dl_2` | - |
| 3 | `0x140e99b20` | `UIDialogEventListener::vfunc_dl_3` | - |
| 4 | `0x140e99b10` | `UIDialogEventListener::vfunc_dl_4` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:382`, `src/ms2/client/ms2/uiitemgachaboxdialog.cpp:74`, `src/ms2/client/ms2/uiservice.cpp:2100`

## UIWebBrowserBase

**class** · size 0x198 (pin) · bases `UIDialog`, `UIDialogEventListener` (source) · vftable `0x142ef6770` · source `src/ms2/client/ms2/uiupperhuddialog.h:132` · status partial

TD `0x143a7bf68` · 3 RTTI vftables, 97 slots · flags: rtti-vftables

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
| +0x180 | `int` | `m_nBrowserId` |  |
| +0x184 | `SIZE` | `m_size` | view size |
| +0x18c | `bool` | `m_bVisible` |  |
| +0x18d | `bool` | `m_b18d` |  |
| +0x190 | `CString` | `m_strUrl` | url waiting for the render target |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWebBrowserBase` | `0x14135eb80` | `virtual`<br>`~UIWebBrowserBase()` |
| 15 | own | `vfunc_15` | `0x14135f1b0` | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | `0x14135f3c0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x14135f410` | `virtual bool vfunc_17()` |
| 25 | own | `vfunc_25` | `0x14135f0b0` | `virtual void vfunc_25(`<br>`void* p1, TPtr<`<br>`Unk_UISwfEntity_25> p2,`<br>`void* p3, void* p4)` |
| 26 | own | `vfunc_26` | `0x14135f040` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x14135f1e0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 67 | own | `vfunc_67` | `0x14135f080` | `virtual void vfunc_67()` |
| 73 | own | `vfunc_73` | `0x14135f020` | `virtual int vfunc_73()` |
| 74 | own | `vfunc_74` | `0x14135f480` | `virtual int vfunc_74(`<br>`int a1, void* p2, void*`<br>`p3)` |
| 84 | own | `vfunc_84` | `0x14135ed30` | `virtual void vfunc_84(`<br>`bool bVisible)` |
| 85 | own | `vfunc_85` | `0x14135ee20` | `virtual void vfunc_85()` |
| 86 | own | `vfunc_86` | `0x14135ee80` | `virtual void vfunc_86()` |
| 87 | own | `vfunc_87` | `0x14135eee0` | `virtual void vfunc_87(`<br>`SIZE* pSize)` |
| 88 | own | `vfunc_88` | `0x14135f010` | `virtual int vfunc_88()` |
| 89 | own | `vfunc_89` | `0x14135f660` | `virtual void vfunc_89(`<br>`const CString& strUrl)` |
| 90 | own | `vfunc_90` | `0x14135f840` | `virtual bool vfunc_90(`<br>`POINT* pPos)` |

### Vftable `0x142ef6770` · subobject +0x0 · 91 slots

COL `0x143293c60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135fae0` | `UIWebBrowserBase::~UIWebBrowserBase` | yes |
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
| 15 | `0x14135f1b0` | `UIWebBrowserBase::vfunc_15` | yes |
| 16 | `0x14135f3c0` | `UIWebBrowserBase::vfunc_16` | yes |
| 17 | `0x14135f410` | `UIWebBrowserBase::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x14135f0b0` | `UIWebBrowserBase::vfunc_25` | yes |
| 26 | `0x14135f040` | `UIWebBrowserBase::vfunc_26` | yes |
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
| 67 | `0x14135f080` | `UIWebBrowserBase::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x14135f020` | `UIWebBrowserBase::vfunc_73` | yes |
| 74 | `0x14135f480` | `UIWebBrowserBase::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x14135ed30` | `UIWebBrowserBase::vfunc_84` | yes |
| 85 | `0x14135ee20` | `UIWebBrowserBase::vfunc_85` | yes |
| 86 | `0x14135ee80` | `UIWebBrowserBase::vfunc_86` | yes |
| 87 | `0x14135eee0` | `UIWebBrowserBase::vfunc_87` | yes |
| 88 | `0x14135f010` | `UIWebBrowserBase::vfunc_88` | yes |
| 89 | `0x14135f660` | `UIWebBrowserBase::vfunc_89` | yes |
| 90 | `0x14135f840` | `UIWebBrowserBase::vfunc_90` | yes |

### Vftable `0x142ef6a50` · subobject +0x18 · 1 slots

COL `0x143293c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142ef6a60` · subobject +0x178 · 5 slots

COL `0x143293cb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14135fad0` | `UIWebBrowserBase::~UIWebBrowserBase` | yes |
| 1 | `0x140e99b00` | `UIDialogEventListener::vfunc_dl_1` | - |
| 2 | `0x140e99af0` | `UIDialogEventListener::vfunc_dl_2` | - |
| 3 | `0x140e99b20` | `UIDialogEventListener::vfunc_dl_3` | - |
| 4 | `0x140e99b10` | `UIDialogEventListener::vfunc_dl_4` | - |

## UIWebBrowserPopup

**class** · size 0x220 (pin) · bases `UIWebBrowser` (source) · vftable `0x142e91b58` · source `src/ms2/client/ms2/uiwebbrowserpopup.h:7` · status partial

RTTI `UIWebBrowserPopup` · TD `0x143a70558` · 3 RTTI vftables, 98 slots · flags: no-fields, rtti-vftables

> // uiwebbrowserpopup.h - UIWebBrowserPopup (RTTI .?AVUIWebBrowserPopup@@, 0x220 bytes, UIWebBrowser, UI id 0x4f40): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWebBrowser` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `UIWebBrowserBase` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 8 | `UIDialogEventListener` | 376 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWebBrowserPopup` | `0x140fc1e90` | `virtual`<br>`~UIWebBrowserPopup()` |
| 20 | own | `OnLoadInit` | `0x140fc1ee0` | `virtual void OnLoadInit(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140fc1fd0` | `virtual void`<br>`OnLoadComplete()` |

### Vftable `0x142e91b58` · subobject +0x0 · 92 slots

COL `0x143283a98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fc2040` | `UIWebBrowserPopup::~UIWebBrowserPopup` | yes |
| 1 | `0x141b4f620` | `UIWebBrowser::GetTypeName` | yes |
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
| 20 | `0x140fc1ee0` | `UIWebBrowserPopup::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140fc1fd0` | `UIWebBrowserPopup::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x14135f0b0` | `UIWebBrowserBase::vfunc_25` | yes |
| 26 | `0x141b50250` | `UIWebBrowser::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b50530` | `UIWebBrowser::vfunc_28` | yes |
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
| 43 | `0x141b50380` | `UIWebBrowser::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140fc2080` | `UIWebBrowserPopup::vfunc_48` | - |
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
| 65 | `0x141b4f670` | `UIWebBrowser::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x14135f080` | `UIWebBrowserBase::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x14135f020` | `UIWebBrowserBase::vfunc_73` | yes |
| 74 | `0x14135f480` | `UIWebBrowserBase::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |
| 84 | `0x141b50610` | `UIWebBrowser::vfunc_84` | yes |
| 85 | `0x14135ee20` | `UIWebBrowserBase::vfunc_85` | yes |
| 86 | `0x14135ee80` | `UIWebBrowserBase::vfunc_86` | yes |
| 87 | `0x14135eee0` | `UIWebBrowserBase::vfunc_87` | yes |
| 88 | `0x141b503c0` | `UIWebBrowser::vfunc_88` | yes |
| 89 | `0x141b50680` | `UIWebBrowser::vfunc_89` | yes |
| 90 | `0x14135f840` | `UIWebBrowserBase::vfunc_90` | yes |
| 91 | `0x141b50990` | `UIWebBrowser::vfunc_91` | yes |

### Vftable `0x142e91e40` · subobject +0x18 · 1 slots

COL `0x143283be8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e91e50` · subobject +0x178 · 5 slots

COL `0x143283c10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fc2034` | `UIWebBrowserPopup::~UIWebBrowserPopup` | yes |
| 1 | `0x140e99b00` | `UIDialogEventListener::vfunc_dl_1` | - |
| 2 | `0x140e99af0` | `UIDialogEventListener::vfunc_dl_2` | - |
| 3 | `0x140e99b20` | `UIDialogEventListener::vfunc_dl_3` | - |
| 4 | `0x140e99b10` | `UIDialogEventListener::vfunc_dl_4` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:384`, `src/ms2/client/ms2/uicommunitypopup.cpp:31`, `src/ms2/client/ms2/uiservice.cpp:2257`

## UIWeddingAffinityDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142e91fc8` · source `src/ms2/client/ms2/uiweddingaffinitydialog.h:10` · status partial

RTTI `UIWeddingAffinityDialog` · TD `0x143a80450` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // uiweddingaffinitydialog.h - UIWeddingAffinityDialog (RTTI .?AVUIWeddingAffinityDialog@@, 0x178 bytes, UIDialog, UI id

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
| 0 | own | `~UIWeddingAffinityDialog` | `0x140fc2110` | `virtual`<br>`~UIWeddingAffinityDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fc2150` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fc21e0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140fc2510` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 65 | own | `vfunc_65` | `0x140fc21a0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140fc21c0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e91fc8` · subobject +0x0 · 84 slots

COL `0x143283c38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fc2ae0` | `UIWeddingAffinityDialog::`<br>`~UIWeddingAffinityDialog` | yes |
| 1 | `0x140fc2150` | `UIWeddingAffinityDialog::GetTypeName` | yes |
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
| 22 | `0x140fc21e0` | `UIWeddingAffinityDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fc2510` | `UIWeddingAffinityDialog::vfunc_28` | yes |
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
| 48 | `0x140fc2b20` | `UIWeddingAffinityDialog::vfunc_48` | - |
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
| 65 | `0x140fc21a0` | `UIWeddingAffinityDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fc21c0` | `UIWeddingAffinityDialog::vfunc_67` | yes |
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

### Vftable `0x142e92270` · subobject +0x18 · 1 slots

COL `0x143283cd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2320`

## UIWeddingBillboardDialog

**class** · size 0x198 (pin) · bases `UIDialog` (source) · vftable `0x142e92768` · source `src/ms2/client/ms2/uiweddingbillboarddialog.h:26` · status partial

RTTI `UIWeddingBillboardDialog` · TD `0x143a80510` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // RTTI .?AVUIWeddingBillboardDialog@@, 0x198 bytes = UIDialog + the page and the sorted ticket list.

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
| +0x178 | `int` | `m_nPage` | current page (12 tickets each) |
| +0x180 | `std::vector<Entry>` | `m_tickets` | sorted by wedding time |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingBillboardDialog` | `0x140fc2cf0` | `virtual`<br>`~UIWeddingBillboardDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fc2d40` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fc2e70` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140fc3280` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x140fc2d90` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140fc2dc0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e92768` · subobject +0x0 · 84 slots

COL `0x143283d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fc6400` | `UIWeddingBillboardDialog::`<br>`~UIWeddingBillboardDialog` | yes |
| 1 | `0x140fc2d40` | `UIWeddingBillboardDialog::GetTypeName` | yes |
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
| 22 | `0x140fc2e70` | `UIWeddingBillboardDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fc2f70` | `UIWeddingBillboardDialog::vfunc_28` | yes |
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
| 43 | `0x140fc3280` | `UIWeddingBillboardDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140fc6440` | `UIWeddingBillboardDialog::vfunc_48` | - |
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
| 65 | `0x140fc2d90` | `UIWeddingBillboardDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fc2dc0` | `UIWeddingBillboardDialog::vfunc_67` | yes |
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

### Vftable `0x142e92a10` · subobject +0x18 · 1 slots

COL `0x143283da0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2315`

## UIWeddingDialog

**class** · size 0x1a0 (pin) · bases `UIDialog` (source) · vftable `0x142e931e0` · source `src/ms2/client/ms2/uiweddingdialog.h:19` · status partial

RTTI `UIWeddingDialog` · TD `0x143a80658` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiweddingdialog.h - UIWeddingDialog (RTTI .?AVUIWeddingDialog@@, 0x1a0 bytes, UIDialog, UI id 0x4f8c, swf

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
| +0x178 | `int` | `m_nTab` | the selected tab |
| +0x180 | `PagePtr` | `m_spPage` | the shown page |
| +0x190 | `PageMap` | `m_pages` | page key -> page |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingDialog` | `0x140fc72a0` | `virtual ~UIWeddingDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fc73a0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fc7480` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned int`<br>`nArgs)` |
| 49 | own | `vfunc_49` | `0x140fc7e10` | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 65 | own | `vfunc_65` | `0x140fc73f0` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140fc7460` | `virtual void vfunc_67()` |

### Vftable `0x142e931e0` · subobject +0x0 · 84 slots

COL `0x143283e48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fcb190` | `UIWeddingDialog::~UIWeddingDialog` | yes |
| 1 | `0x140fc73a0` | `UIWeddingDialog::GetTypeName` | yes |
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
| 22 | `0x140fc7480` | `UIWeddingDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fc78e0` | `UIWeddingDialog::vfunc_28` | yes |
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
| 48 | `0x140fcb1d0` | `UIWeddingDialog::vfunc_48` | - |
| 49 | `0x140fc7e10` | `UIWeddingDialog::vfunc_49` | yes |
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
| 65 | `0x140fc73f0` | `UIWeddingDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fc7460` | `UIWeddingDialog::vfunc_67` | yes |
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

### Vftable `0x142e93488` · subobject +0x18 · 1 slots

COL `0x143283ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_2.cpp:194`, `src/ms2/client/ms2/uiservice.cpp:2311`

## UIWeddingGuestDialog

**class** · size 0x1a8 (pin) · bases `UIDialog` (source) · vftable `0x142e93e10` · source `src/ms2/client/ms2/uiweddingguestdialog.h:97` · status partial

RTTI `UIWeddingGuestDialog` · TD `0x143a80718` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiweddingguestdialog.h - UIWeddingGuestDialog (RTTI .?AVUIWeddingGuestDialog@@, 0x1a8 bytes, UIDialog, UI id 0x4f94, swf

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
| +0x178 | `PagePtr` | `m_spPage` | the shown page |
| +0x188 | `std::map<CString, PagePtr>` | `m_pages` | by key |
| +0x198 | `std::map<CStringW,`<br>`GuestPtr>` | `m_guests` | the picked guests by name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingGuestDialog` | `0x140fccab0` | `virtual`<br>`~UIWeddingGuestDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fccb30` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fccc00` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140fccd50` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x140fccb80` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140fccbe0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e93e10` · subobject +0x0 · 84 slots

COL `0x143284010` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fd3a30` | `UIWeddingGuestDialog::~UIWeddingGuestDialog` | yes |
| 1 | `0x140fccb30` | `UIWeddingGuestDialog::GetTypeName` | yes |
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
| 22 | `0x140fccc00` | `UIWeddingGuestDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fcce80` | `UIWeddingGuestDialog::vfunc_28` | yes |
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
| 43 | `0x140fccd50` | `UIWeddingGuestDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140fd3a80` | `UIWeddingGuestDialog::vfunc_48` | - |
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
| 65 | `0x140fccb80` | `UIWeddingGuestDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fccbe0` | `UIWeddingGuestDialog::vfunc_67` | yes |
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

### Vftable `0x142e940b8` · subobject +0x18 · 1 slots

COL `0x1432840b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2319`, `src/ms2/client/ms2/uiweddinginvitationdialog.cpp:60`

## UIWeddingGuestPage

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142e945e0` · source `src/ms2/client/ms2/uiweddingguestdialog.h:26` · status partial

TD `0x143a80680` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<AScript>` | `m_pScript` |  |
| +0x28 | `UIWeddingGuestDialog*` | `m_pDialog` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingGuestPage` | `0x140fd6c30` | `virtual`<br>`~UIWeddingGuestPage()` |
| 1 | own | `vfunc_1` | `0x140fd6c70` | `virtual bool vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140fd6dd0` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140fd6e00` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | - | `virtual bool vfunc_4(`<br>`const char* szMethod,`<br>`const Scaleform::GFx:`<br>`:Value* pArgs, unsigned`<br>`int nArgs)` |
| 5 | own | `vfunc_5` | `0x140fd6e30` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual CString`<br>`vfunc_6() = 0` |
| 7 | own | `vfunc_7` | - | `virtual CStringW`<br>`vfunc_7() = 0` |

### Vftable `0x142e945e0` · subobject +0x0 · 8 slots

COL `0x1432840d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fd8c80` | `UIWeddingGuestPage::~UIWeddingGuestPage` | yes |
| 1 | `0x140fd6c70` | `UIWeddingGuestPage::vfunc_1` | yes |
| 2 | `0x140fd6dd0` | `UIWeddingGuestPage::vfunc_2` | yes |
| 3 | `0x140fd6e00` | `UIWeddingGuestPage::vfunc_3` | yes |
| 4 | `0x140fd6e10` | `UIWeddingGuestPage::vfunc_4` | yes |
| 5 | `0x140fd6e30` | `UIWeddingGuestPage::vfunc_5` | yes |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## UIWeddingGuestPageFriend

**class** · size 0x30 (pin) · bases `UIWeddingGuestPage` (source) · vftable `0x142e94628` · source `src/ms2/client/ms2/uiweddingguestdialog.h:49` · status partial

TD `0x143a80748` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingGuestPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140fd6ef0` | `virtual bool vfunc_1()` |
| 4 | own | `vfunc_4` | - | `virtual bool vfunc_4(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |
| 6 | own | `vfunc_6` | `0x140fd74b0` | `virtual CString vfunc_6()` |
| 7 | own | `vfunc_7` | `0x140fd7500` | `virtual CStringW vfunc_7()` |

### Vftable `0x142e94628` · subobject +0x0 · 8 slots

COL `0x143284158` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fd8cc0` | `UIWeddingGuestPageFriend::`<br>`~UIWeddingGuestPageFriend` | - |
| 1 | `0x140fd6ef0` | `UIWeddingGuestPageFriend::vfunc_1` | yes |
| 2 | `0x140fd6dd0` | `UIWeddingGuestPage::vfunc_2` | yes |
| 3 | `0x140fd6e00` | `UIWeddingGuestPage::vfunc_3` | yes |
| 4 | `0x140fd7570` | `UIWeddingGuestPageFriend::vfunc_4` | yes |
| 5 | `0x140fd6e30` | `UIWeddingGuestPage::vfunc_5` | yes |
| 6 | `0x140fd74b0` | `UIWeddingGuestPageFriend::vfunc_6` | yes |
| 7 | `0x140fd7500` | `UIWeddingGuestPageFriend::vfunc_7` | yes |

## UIWeddingGuestPageGuild

**class** · size 0x30 (pin) · bases `UIWeddingGuestPage` (source) · vftable `0x142e94670` · source `src/ms2/client/ms2/uiweddingguestdialog.h:62` · status partial

TD `0x143a80778` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingGuestPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140fd7800` | `virtual bool vfunc_1()` |
| 4 | own | `vfunc_4` | - | `virtual bool vfunc_4(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |
| 6 | own | `vfunc_6` | `0x140fd7dd0` | `virtual CString vfunc_6()` |
| 7 | own | `vfunc_7` | `0x140fd7e20` | `virtual CStringW vfunc_7()` |

### Vftable `0x142e94670` · subobject +0x0 · 8 slots

COL `0x1432841e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fd8d00` | `UIWeddingGuestPageGuild::`<br>`~UIWeddingGuestPageGuild` | - |
| 1 | `0x140fd7800` | `UIWeddingGuestPageGuild::vfunc_1` | yes |
| 2 | `0x140fd6dd0` | `UIWeddingGuestPage::vfunc_2` | yes |
| 3 | `0x140fd6e00` | `UIWeddingGuestPage::vfunc_3` | yes |
| 4 | `0x140fd7e90` | `UIWeddingGuestPageGuild::vfunc_4` | yes |
| 5 | `0x140fd6e30` | `UIWeddingGuestPage::vfunc_5` | yes |
| 6 | `0x140fd7dd0` | `UIWeddingGuestPageGuild::vfunc_6` | yes |
| 7 | `0x140fd7e20` | `UIWeddingGuestPageGuild::vfunc_7` | yes |

## UIWeddingGuestPageStranger

**class** · size 0x40 (pin) · bases `UIWeddingGuestPage` (source) · vftable `0x142e946b8` · source `src/ms2/client/ms2/uiweddingguestdialog.h:77` · status partial

TD `0x143a806b0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingGuestPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::map<CStringW, GuestPtr>` | `m_strangers` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140fd8290` | `virtual bool vfunc_1()` |
| 3 | own | `vfunc_3` | `0x140fd8640` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual bool vfunc_4(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |
| 6 | own | `vfunc_6` | `0x140fd8580` | `virtual CString vfunc_6()` |
| 7 | own | `vfunc_7` | `0x140fd85d0` | `virtual CStringW vfunc_7()` |

### Vftable `0x142e946b8` · subobject +0x0 · 8 slots

COL `0x143284268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fd8d40` | `UIWeddingGuestPageStranger::`<br>`~UIWeddingGuestPageStranger` | - |
| 1 | `0x140fd8290` | `UIWeddingGuestPageStranger::vfunc_1` | yes |
| 2 | `0x140fd6dd0` | `UIWeddingGuestPage::vfunc_2` | yes |
| 3 | `0x140fd8640` | `UIWeddingGuestPageStranger::vfunc_3` | yes |
| 4 | `0x140fd8670` | `UIWeddingGuestPageStranger::vfunc_4` | yes |
| 5 | `0x140fd6e30` | `UIWeddingGuestPage::vfunc_5` | yes |
| 6 | `0x140fd8580` | `UIWeddingGuestPageStranger::vfunc_6` | yes |
| 7 | `0x140fd85d0` | `UIWeddingGuestPageStranger::vfunc_7` | yes |

## UIWeddingHallListDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e94928` · source `src/ms2/client/ms2/uiweddinghalllistdialog.h:19` · status partial

RTTI `UIWeddingHallListDialog` · TD `0x143a807a8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiweddinghalllistdialog.h - UIWeddingHallListDialog (RTTI .?AVUIWeddingHallListDialog@@, UI id 0x4f96, swf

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
| +0x178 | `unsigned char` | `m_bRefresh` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingHallListDialog` | `0x140fd8e80` | `virtual`<br>`~UIWeddingHallListDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fd8ec0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fd8fa0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 65 | own | `vfunc_65` | `0x140fd8f10` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140fd8f30` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140fd8f50` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e94928` · subobject +0x0 · 84 slots

COL `0x1432842f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fd9c50` | `UIWeddingHallListDialog::`<br>`~UIWeddingHallListDialog` | yes |
| 1 | `0x140fd8ec0` | `UIWeddingHallListDialog::GetTypeName` | yes |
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
| 22 | `0x140fd8fa0` | `UIWeddingHallListDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fd8fd0` | `UIWeddingHallListDialog::vfunc_28` | yes |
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
| 48 | `0x140fd9c90` | `UIWeddingHallListDialog::vfunc_48` | - |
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
| 65 | `0x140fd8f10` | `UIWeddingHallListDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fd8f30` | `UIWeddingHallListDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140fd8f50` | `UIWeddingHallListDialog::vfunc_72` | yes |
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

### Vftable `0x142e94bd0` · subobject +0x18 · 1 slots

COL `0x143284390` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2321`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

