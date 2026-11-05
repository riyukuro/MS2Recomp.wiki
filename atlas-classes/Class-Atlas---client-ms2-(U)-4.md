# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 36 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## UIHomeMenuDialog

**class** · size 0x1f8 (pin) · bases `UIDialog` (source) · vftable `0x142e02150` · source `src/ms2/client/ms2/uihomemenudialog.h:16` · status partial

RTTI `UIHomeMenuDialog` · TD `0x143a71630` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // Recovered UIHomeMenuDialog (the menu bar of the home / cube designer, UI type 0x4f7c, RTTI .?AVUIHomeMenuDialog@@,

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
| +0x178 | `bool` | `m_bFreeCamera` | (the 8 bytes up to +0x180 are<br>padding) |
| +0x180 | `CImageHttpClient` | `m_screenshot` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHomeMenuDialog` | `0x140c29230` | `virtual`<br>`~UIHomeMenuDialog()` |
| 1 | own | `GetTypeName` | `0x140c29280` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140c29300` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140c29340` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 48 | own | `vfunc_48` | `0x140c2b8e0` | `virtual int vfunc_48()` |
| 67 | own | `vfunc_67` | `0x140c292d0` | `virtual void vfunc_67()` |

### Vftable `0x142e02150` · subobject +0x0 · 84 slots

COL `0x143267518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c2b850` | `UIHomeMenuDialog::~UIHomeMenuDialog` | yes |
| 1 | `0x140c29280` | `UIHomeMenuDialog::GetTypeName` | yes |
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
| 22 | `0x140c29300` | `UIHomeMenuDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140c29340` | `UIHomeMenuDialog::vfunc_28` | yes |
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
| 48 | `0x140c2b8e0` | `UIHomeMenuDialog::vfunc_48` | yes |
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
| 67 | `0x140c292d0` | `UIHomeMenuDialog::vfunc_67` | yes |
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

### Vftable `0x142e023f8` · subobject +0x18 · 1 slots

COL `0x1432675b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:301`, `src/ms2/client/ms2/uiugccubepalettedialog.cpp:238`

## UIHomeOptionDialog

**class** · size 0x178 (scan) · bases `UIDialog` (source) · vftable `0x142e8c7a8` · source `src/ms2/client/ms2/uihomeoptiondialog.h:11` · status partial

RTTI `UIHomeOptionDialog` · TD `0x143a7fdb8` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // uihomeoptiondialog.h - UIHomeOptionDialog (RTTI .?AVUIHomeOptionDialog@@, UIDialog, UI id from vfunc_48, swf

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
| 0 | own | `~UIHomeOptionDialog` | `0x140fa8d20` | `virtual`<br>`~UIHomeOptionDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fa8d60` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fa8db0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140fa8de0` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 0 | IMessageListener | `OnMessage` | `0x140fa9570` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e8c7a8` · subobject +0x0 · 84 slots

COL `0x143282d38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fa9d40` | `UIHomeOptionDialog::~UIHomeOptionDialog` | yes |
| 1 | `0x140fa8d60` | `UIHomeOptionDialog::GetTypeName` | yes |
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
| 22 | `0x140fa8db0` | `UIHomeOptionDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fa8de0` | `UIHomeOptionDialog::vfunc_28` | yes |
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
| 48 | `0x140fa9d80` | `UIHomeOptionDialog::vfunc_48` | - |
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

### Vftable `0x142e8ca50` · subobject +0x18 · 1 slots

COL `0x143282dd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fa9570` | `UIHomeOptionDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2229`

## UIHomePasswordDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142ede0f8` · source `src/ms2/client/ms2/uihomepassworddialog.h:9` · status partial

RTTI `UIHomePasswordDialog` · TD `0x143a847d8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uihomepassworddialog.h - UIHomePasswordDialog (RTTI .?AVUIHomePasswordDialog@@, 0x180 bytes, UIDialog, UI id 0x4ed6,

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
| +0x178 | `CString` | `m_178` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHomePasswordDialog` | `0x1412c8c50` | `virtual`<br>`~UIHomePasswordDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1412c8cb0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x1412c8db0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x1412c9090` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x1412c94d0` | `virtual void`<br>`vfunc_43()` |
| 65 | own | `vfunc_65` | `0x1412c8d00` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x1412c8d30` | `virtual void`<br>`vfunc_67()` |
| 79 | own | `vfunc_79` | `0x1412c9030` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 0 | IMessageListener | `OnMessage` | `0x1412c9580` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142ede0f8` · subobject +0x0 · 84 slots

COL `0x1432903d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412c9810` | `UIHomePasswordDialog::~UIHomePasswordDialog` | yes |
| 1 | `0x1412c8cb0` | `UIHomePasswordDialog::GetTypeName` | yes |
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
| 22 | `0x1412c8db0` | `UIHomePasswordDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1412c9090` | `UIHomePasswordDialog::vfunc_28` | yes |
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
| 43 | `0x1412c94d0` | `UIHomePasswordDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1412c9850` | `UIHomePasswordDialog::vfunc_48` | - |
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
| 65 | `0x1412c8d00` | `UIHomePasswordDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x1412c8d30` | `UIHomePasswordDialog::vfunc_67` | yes |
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
| 79 | `0x1412c9030` | `UIHomePasswordDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142ede3a0` · subobject +0x18 · 1 slots

COL `0x143290470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412c9580` | `UIHomePasswordDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/functioncubeobject.cpp:313`, `src/ms2/client/ms2/uiservice.cpp:2171`

## UIHomeResizeDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142e02990` · source `src/ms2/client/ms2/uihomeresizedialog.h:15` · status partial

TD `0x143a716f0` · 2 RTTI vftables, 86 slots · flags: no-fields, rtti-vftables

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
| 0 | own | `~UIHomeResizeDialog` | `0x140c2bce0` | `virtual`<br>`~UIHomeResizeDialog()` |
| 1 | own | `GetTypeName` | `0x140c2bd20` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140c2bd70` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140c2be50` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x140c2bdb0` | `virtual void vfunc_43(`<br>`)` |
| 84 | own | `vfunc_84` | `0x140c2cf50` | `virtual void vfunc_84(`<br>`)` |

### Vftable `0x142e02990` · subobject +0x0 · 85 slots

COL `0x143267660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c2dbf0` | `UIHomeResizeDialog::~UIHomeResizeDialog` | yes |
| 1 | `0x140c2bd20` | `UIHomeResizeDialog::GetTypeName` | yes |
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
| 22 | `0x140c2bd70` | `UIHomeResizeDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140c2be50` | `UIHomeResizeDialog::vfunc_28` | yes |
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
| 48 | `0x140c2dc30` | `UIHomeResizeDialog::vfunc_48` | - |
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
| 84 | `0x140c2cf50` | `UIHomeResizeDialog::vfunc_84` | yes |

### Vftable `0x142e02c40` · subobject +0x18 · 1 slots

COL `0x143267700` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:9827`, `src/ms2/client/ms2/uiservice.cpp:2239`

## UIHouseMark

**class** · size 0xb0 (pin) · bases `UIHeadUpDisplay` (source) · vftable `0x142fb0fb0` · source `src/ms2/client/ms2/uihousemark.h:95` · status partial

TD `0x143a828f8` · 2 RTTI vftables, 53 slots · flags: rtti-vftables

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
| +0x70 | `void*` | `m_70` | not touched by this unit |
| +0x78 | `std::map<int, MS2Ptr<`<br>`UIHouseMarkEntity> >` | `m_entities` | by group id |
| +0x88 | `std::deque<MS2Ptr<`<br>`UIHouseMarkEntity> >` | `m_pending` | added before the movie<br>loaded |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHouseMark` | `0x14198c7f0` | `virtual ~UIHouseMark()` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 22 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete(`<br>`)` |

### Vftable `0x142fb0fb0` · subobject +0x0 · 52 slots

COL `0x1432c15e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14198f1d0` | `UIHouseMark::~UIHouseMark` | yes |
| 1 | `0x14198c860` | `UIHouseMark::GetTypeName` | yes |
| 2 | `0x141986cc0` | `UIHeadUpDisplay::vfunc_2` | yes |
| 3 | `0x14198c8b0` | `UIHouseMark::vfunc_3` | yes |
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
| 15 | `0x14198c900` | `UIHouseMark::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1422dc540` | `UISwfEntity::vfunc_17` | - |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x14198cac0` | `UIHouseMark::OnLoadComplete` | yes |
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
| 48 | `0x14198f260` | `UIHouseMark::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fb1158` · subobject +0x18 · 1 slots

COL `0x1432c1680` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2025`

## UIHouseMarkEntity

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142fb0fa0` · source `src/ms2/client/ms2/uihousemark.h:40` · status partial

TD `0x143a99df0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | the salable house group |
| +0x1c | `NiPoint3` | `m_pos` |  |
| +0x28 | `bool` | `m_b28` |  |
| +0x29 | `bool` | `m_bPopup` |  |
| +0x2c | `int` | `m_nPopupTick` | the tick the popup<br>opened at |
| +0x30 | `bool` | `m_bReset` | show again on the next<br>update |
| +0x31 | `bool` | `m_bVisible` |  |
| +0x34 | `int` | `m_nWaitingProgress` |  |
| +0x38 | `Unk_HouseMarkTimer` | `m_timer` |  |
| +0x40 | `int` | `m_nIconType` | 0 sale, 1 waiting, 2 my<br>house, 3 open, 4 closed |
| +0x44 | `int` | `m_n44` |  |
| +0x48 | `MS2Ptr<ASMovieClip>` | `m_clip` |  |
| +0x58 | `MS2Ptr<`<br>`Unk_140acd6e0>` | `m_btn` |  |
| +0x68 | `MS2Ptr<ASTextField>` | `m_debugText` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHouseMarkEntity` | `0x14198adc0` | `virtual`<br>`~UIHouseMarkEntity()` |

### Vftable `0x142fb0fa0` · subobject +0x0 · 1 slots

COL `0x1432c1560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14198f210` | `UIHouseMarkEntity::~UIHouseMarkEntity` | yes |

## UIHpBar

**class** · size 0xf0 (pin) · bases `UIHudEntity` (source) · vftable `0x142fb16c8` · source `src/ms2/client/ms2/uihpbar.h:12` · status partial

RTTI `UIHpBar` · TD `0x143a94bc0` · 2 RTTI vftables, 53 slots · flags: no-fields, rtti-vftables

> // uihpbar.h - UIHpBar (RTTI .?AVUIHpBar@@, 0xf0 bytes like UIHudEntity: no fields of its own, the swf "HpBar" ui id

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
| 0 | own | `~UIHpBar` | `0x141992860` | `virtual ~UIHpBar()` |
| 1 | own | `GetTypeName` | `0x1419928a0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x1419928f0` | `virtual void OnLoadComplete(`<br>`)` |

### Vftable `0x142fb16c8` · subobject +0x0 · 52 slots

COL `0x1432c17a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141994e80` | `UIHpBar::~UIHpBar` | yes |
| 1 | `0x1419928a0` | `UIHpBar::GetTypeName` | yes |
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
| 22 | `0x1419928f0` | `UIHpBar::OnLoadComplete` | yes |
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
| 48 | `0x141994f40` | `UIHpBar::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142fb1870` · subobject +0x18 · 1 slots

COL `0x1432c1848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1066`, `src/ms2/client/ms2/uiservice.cpp:1999`

*Nested types:* `Entity`

## UIHSLDialog

**class** · size 0x188 (pin) · bases `UIDialog` (source) · vftable `0x142ede448` · source `src/ms2/client/ms2/uihsldialog.h:8` · status partial

RTTI `UIHSLDialog` · TD `0x143a863e0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uihsldialog.h - UIHSLDialog (RTTI .?AVUIHSLDialog@@, 0x188 bytes): the debug HSL colour picker. Three sliders set the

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
| +0x178 | `int` | `m_nHue` | slider value 0..255 |
| +0x17c | `int` | `m_nSaturation` |  |
| +0x180 | `int` | `m_nLightness` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHSLDialog` | `0x1412c98e0` | `virtual ~UIHSLDialog()` |
| 1 | own | `GetTypeName` | `0x1412c9920` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x1412c9970` | `virtual void OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |

### Vftable `0x142ede448` · subobject +0x0 · 84 slots

COL `0x143290498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412c9d00` | `UIHSLDialog::~UIHSLDialog` | yes |
| 1 | `0x1412c9920` | `UIHSLDialog::GetTypeName` | yes |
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
| 22 | `0x1412c9970` | `UIHSLDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1412c9a40` | `UIHSLDialog::vfunc_28` | yes |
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
| 48 | `0x1412c9d40` | `UIHSLDialog::vfunc_48` | - |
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

### Vftable `0x142ede6f0` · subobject +0x18 · 1 slots

COL `0x143290538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2059`

## UIHudEntity

**class** · size 0xf0 (pin) · bases `UIObject` (source) · vftable `0x142e7a5d8` · source `src/ms2/client/ms2/uihudentity.h:33` · status full

RTTI `UIHudEntity` · TD `0x143a6ee18` · 2 RTTI vftables, 53 slots · 52 recovered slots · flags: rtti-vftables

> // uihudentity.h - UIHudEntity (RTTI .?AVUIHudEntity@@, 0xf0 bytes) and its nested UIHudEntity::Entity (0x60) /

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `int` | `m_68` | cache size (OnLoadComplete:<br>createCache count) |
| +0x70 | `CStringA` | `m_70` | cache clip name<br>("entity_TamingBar", ...) |
| +0x78 | `CAtlList<MS2Ptr<Entity>>` | `m_78` | free entities |
| +0xa8 | `CAtlMap<int, MS2Ptr<`<br>`Entity>>` | `m_a8` | actor id -> entity |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIHudEntity` | `0x140f49670` | `virtual ~UIHudEntity()` |
| 1 | own | `GetTypeName` | `0x140f496f0` | `virtual CString GetTypeName(`<br>`)` |
| 10 | own | `vfunc_10` | `0x140f49930` | `virtual void vfunc_10()` |
| 15 | own | `vfunc_15` | `0x140f49950` | `virtual void vfunc_15()` |
| 26 | own | `vfunc_26` | `0x140f49900` | `virtual void vfunc_26()` |
| 41 | own | `vfunc_41` | `0x140f49de0` | `virtual void vfunc_41(const`<br>`Scaleform::GFx::Value& root)` |
| 48 | own | `vfunc_48` | `0x140f4a710` | `virtual int vfunc_48()` |

### Vftable `0x142e7a5d8` · subobject +0x0 · 52 slots

COL `0x143280120` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f4a1b0` | `UIHudEntity::~UIHudEntity` | yes |
| 1 | `0x140f496f0` | `UIHudEntity::GetTypeName` | yes |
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
| 22 | `0x14131ec00` | `UIObject::OnLoadComplete` | yes |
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
| 48 | `0x140f4a710` | `UIHudEntity::vfunc_48` | yes |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |

### Vftable `0x142e7a780` · subobject +0x18 · 1 slots

COL `0x143280148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Nested types:* `Entity`, `TimerEntity`

## UIIndividualDPSDialog

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142e7a928` · source `src/ms2/client/ms2/uiindividualdpsdialog.h:8` · status partial

TD `0x143a7e218` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `int` | `m_unk_178` | (untouched by the ctor) |
| +0x17c | `Unk_IntervalTimer` | `m_tick` |  |
| +0x184 | `int` | `m_nGroup` | battle record group |
| +0x188 | `int` | `m_nMode` | value kind shown (0..8) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIIndividualDPSDialog` | `0x140f4ac30` | `virtual`<br>`~UIIndividualDPSDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f4ac70` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f4afc0` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 67 | own | `vfunc_67` | `0x140f4afa0` | `virtual void vfunc_67(`<br>`)` |
| 72 | own | `vfunc_72` | `0x140f4b1b0` | `virtual void vfunc_72(`<br>`)` |

### Vftable `0x142e7a928` · subobject +0x0 · 84 slots

COL `0x1432801c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f4b260` | `UIIndividualDPSDialog::`<br>`~UIIndividualDPSDialog` | yes |
| 1 | `0x140f4ac70` | `UIIndividualDPSDialog::GetTypeName` | yes |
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
| 22 | `0x140f4afc0` | `UIIndividualDPSDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f4b070` | `UIIndividualDPSDialog::vfunc_28` | yes |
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
| 48 | `0x140f4b2a0` | `UIIndividualDPSDialog::vfunc_48` | - |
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
| 67 | `0x140f4afa0` | `UIIndividualDPSDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140f4b1b0` | `UIIndividualDPSDialog::vfunc_72` | yes |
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

### Vftable `0x142e7abd0` · subobject +0x18 · 1 slots

COL `0x143280260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2128`

## UIIndividualPvPDialog

**class** · size 0x1f8 (pin) · bases `UIDialog` (source) · vftable `0x142eded90` · source `src/ms2/client/ms2/uiindividualpvpdialog.h:17` · status partial

RTTI `UIIndividualPvPDialog` · TD `0x143a864d8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiindividualpvpdialog.h - UIIndividualPvPDialog (RTTI .?AVUIIndividualPvPDialog@@, 0x1f8 bytes, UIDialog, UI id 0x4ed1,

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
| +0x178 | `MS2Ptr<Unk_140acd6e0>` | `m_spJoin` | "m_joinPVP" |
| +0x188 | `MS2Ptr<Unk_140acd6e0>` | `m_spRegister` | "m_registPVP" |
| +0x198 | `MS2Ptr<Unk_140acd6e0>` | `m_spUnregister` | "m_unregistPVP" |
| +0x1a8 | `MS2Ptr<ASTextField>` | `m_spName` | "m_arenaName" |
| +0x1b8 | `MS2Ptr<ASTextField>` | `m_spDetail` | "m_arenaDetail" |
| +0x1c8 | `std::map<int, MS2Ptr<`<br>`Unk_140acd6e0> >` | `m_arenas` | arena id -><br>"m_arena<id>" |
| +0x1d8 | `int` | `m_nLastPage` | 1; the remembered arena |
| +0x1dc | `int` | `m_nSelected` | the selected arena |
| +0x1e0 | `CStringW` | `m_strBannerDir` | the banner folder |
| +0x1e8 | `std::set<CString>` | `m_icons` | the bound reward icon<br>keys |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIIndividualPvPDialog` | `0x1412c9fa0` | `virtual`<br>`~UIIndividualPvPDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1412ca080` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x1412ca0d0` | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x1412ca0f0` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x1412cab00` | `virtual void vfunc_26(`<br>`)` |
| 53 | own | `vfunc_53` | `0x1412cac50` | `virtual int vfunc_53(`<br>`void* pCfg)` |
| 54 | own | `vfunc_54` | `0x1412cabf0` | `virtual int vfunc_54(`<br>`void* pCfg)` |

### Vftable `0x142eded90` · subobject +0x0 · 84 slots

COL `0x143290560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412cec20` | `UIIndividualPvPDialog::`<br>`~UIIndividualPvPDialog` | yes |
| 1 | `0x1412ca080` | `UIIndividualPvPDialog::GetTypeName` | yes |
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
| 20 | `0x1412ca0d0` | `UIIndividualPvPDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1412ca0f0` | `UIIndividualPvPDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1412cab00` | `UIIndividualPvPDialog::vfunc_26` | yes |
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
| 48 | `0x1412cf410` | `UIIndividualPvPDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x1412cac50` | `UIIndividualPvPDialog::vfunc_53` | yes |
| 54 | `0x1412cabf0` | `UIIndividualPvPDialog::vfunc_54` | yes |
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

### Vftable `0x142edf038` · subobject +0x18 · 1 slots

COL `0x143290600` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:910`, `src/ms2/client/ms2/uiservice.cpp:2167`

## UIInteriorBuildDialog

**class** · size 0x180 (pin) · bases `UIDialog` (source) · vftable `0x142e7ae58` · source `src/ms2/client/ms2/uiinteriorbuilddialog.h:11` · status partial

RTTI `UIInteriorBuildDialog` · TD `0x143a758c0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiinteriorbuilddialog.h - UIInteriorBuildDialog (RTTI .?AVUIInteriorBuildDialog@@, 0x180 bytes, UIDialog, UI id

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
| +0x178 | `__int64` | `m_178` | the used item uid |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIInteriorBuildDialog` | `0x140f4b430` | `virtual`<br>`~UIInteriorBuildDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f4b470` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f4b550` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140f4b580` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 67 | own | `vfunc_67` | `0x140f4b520` | `virtual void`<br>`vfunc_67()` |
| 0 | IMessageListener | `OnMessage` | `0x140f4b5f0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e7ae58` · subobject +0x0 · 84 slots

COL `0x143280288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f4cae0` | `UIInteriorBuildDialog::`<br>`~UIInteriorBuildDialog` | yes |
| 1 | `0x140f4b470` | `UIInteriorBuildDialog::GetTypeName` | yes |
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
| 22 | `0x140f4b550` | `UIInteriorBuildDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f4b580` | `UIInteriorBuildDialog::vfunc_28` | yes |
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
| 48 | `0x140f4cb20` | `UIInteriorBuildDialog::vfunc_48` | - |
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
| 67 | `0x140f4b520` | `UIInteriorBuildDialog::vfunc_67` | yes |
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

### Vftable `0x142e7b100` · subobject +0x18 · 1 slots

COL `0x143280328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f4b5f0` | `UIInteriorBuildDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2183`

## UIInteriorPreviewDialog

**class** · size 0x1a8 (pin) · bases `UIDialog` (source) · vftable `0x142e7b2a8` · source `src/ms2/client/ms2/uiinteriorpreviewdialog.h:14` · status partial

RTTI `UIInteriorPreviewDialog` · TD `0x143a7e248` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiinteriorpreviewdialog.h - UIInteriorPreviewDialog (RTTI .?AVUIInteriorPreviewDialog@@, 0x1a8 bytes, UIDialog, UI id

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
| +0x178 | `int` | `m_178` | the package item id |
| +0x17c | `int` | `m_17c` | a position is pending |
| +0x180 | `float` | `m_180` | the pending x |
| +0x184 | `float` | `m_184` | the pending y |
| +0x188 | `ATL::CAtlArray<CString>` | `m_188` | the names the items are bound<br>under |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIInteriorPreviewDialog` | `0x140f4ccf0` | `virtual`<br>`~UIInteriorPreviewDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f4cd40` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140f4cf60` | `virtual void`<br>`OnLoadComplete()` |
| 45 | own | `vfunc_45` | `0x140f4d010` | `virtual void vfunc_45(`<br>`Scaleform::GFx::`<br>`Value* pRetVal, const`<br>`CString& strMethod,`<br>`ASData* pArgs)` |
| 67 | own | `vfunc_67` | `0x140f4cef0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e7b2a8` · subobject +0x0 · 84 slots

COL `0x143280350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f4de60` | `UIInteriorPreviewDialog::`<br>`~UIInteriorPreviewDialog` | yes |
| 1 | `0x140f4cd40` | `UIInteriorPreviewDialog::GetTypeName` | yes |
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
| 22 | `0x140f4cf60` | `UIInteriorPreviewDialog::OnLoadComplete` | yes |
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
| 45 | `0x140f4d010` | `UIInteriorPreviewDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140f4dea0` | `UIInteriorPreviewDialog::vfunc_48` | - |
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
| 67 | `0x140f4cef0` | `UIInteriorPreviewDialog::vfunc_67` | yes |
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

### Vftable `0x142e7b550` · subobject +0x18 · 1 slots

COL `0x1432803f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uimeratmarketdialog.cpp:372`, `src/ms2/client/ms2/uiservice.cpp:2184`

## UIIntroMovie

**class** · size 0xa8 (pin) · bases `UIVideoContents` (source) · vftable `0x142fb1fe0` · source `src/ms2/client/ms2/uiintromovie.h:12` · status partial

RTTI `UIIntroMovie` · TD `0x143a7b938` · 2 RTTI vftables, 56 slots · flags: rtti-vftables

> // One playlist entry (RTTI UIIntroMovie::MovieInfo, 0x58 bytes, ctor 0x141996070).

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
| +0x78 | `ATL::CAtlList<MS2Ptr<MovieInfo> >` | `m_78` | the playlist |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIIntroMovie` | `0x141995140` | `virtual ~UIIntroMovie()` |
| 1 | own | `GetTypeName` | `0x141995250` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141995450` | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | `0x1419954b0` | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | `0x1419957a0` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1419957b0` | `virtual bool vfunc_17()` |
| 20 | own | `OnLoadInit` | `0x1419952a0` | `virtual void OnLoadInit()` |
| 22 | own | `OnLoadComplete` | `0x1419953e0` | `virtual void OnLoadComplete(`<br>`)` |
| 23 | own | `vfunc_23` | `0x141995410` | `virtual void vfunc_23(`<br>`void* p)` |
| 30 | own | `vfunc_30` | `0x1419956b0` | `virtual void vfunc_30(`<br>`const CString& a1, const`<br>`CString& a2, const CString&`<br>`a3)` |
| 31 | own | `vfunc_31` | `0x141995760` | `virtual void vfunc_31(`<br>`const CString& a1, float a2,`<br>`const void* a3)` |
| 52 | own | `vfunc_52` | `0x141995190` | `virtual int vfunc_52(const`<br>`CString& strPath, float`<br>`fVolume)` |
| 53 | own | `vfunc_53` | `0x141995200` | `virtual int vfunc_53()` |

### Vftable `0x142fb1fe0` · subobject +0x0 · 55 slots

COL `0x1432c1bd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419962f0` | `UIIntroMovie::~UIIntroMovie` | yes |
| 1 | `0x141995250` | `UIIntroMovie::GetTypeName` | yes |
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
| 13 | `0x141995450` | `UIIntroMovie::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1419954b0` | `UIIntroMovie::vfunc_15` | yes |
| 16 | `0x1419957a0` | `UIIntroMovie::vfunc_16` | yes |
| 17 | `0x1419957b0` | `UIIntroMovie::vfunc_17` | yes |
| 18 | `0x1422dc550` | `UISwfEntity::vfunc_18` | - |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1419952a0` | `UIIntroMovie::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419953e0` | `UIIntroMovie::OnLoadComplete` | yes |
| 23 | `0x141995410` | `UIIntroMovie::vfunc_23` | yes |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x14131ed10` | `UIObject::vfunc_26` | yes |
| 27 | `0x1422dc700` | `UISwfEntity::vfunc_27` | - |
| 28 | `0x1422dc710` | `UISwfEntity::vfunc_28` | - |
| 29 | `0x1422dc730` | `UISwfEntity::vfunc_29` | - |
| 30 | `0x1419956b0` | `UIIntroMovie::vfunc_30` | yes |
| 31 | `0x141995760` | `UIIntroMovie::vfunc_31` | yes |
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
| 48 | `0x1419967b0` | `UIIntroMovie::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141995190` | `UIIntroMovie::vfunc_52` | yes |
| 53 | `0x141995200` | `UIIntroMovie::vfunc_53` | yes |
| 54 | `0x14135adc0` | `UIVideoContents::vfunc_54` | yes |

### Vftable `0x142fb21a0` · subobject +0x18 · 1 slots

COL `0x1432c1c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422dc790` | `UISwfEntity::OnMessage` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiscenelogin.cpp:40`, `src/ms2/client/ms2/uiscenelogo.cpp:21`, `src/ms2/client/ms2/uiscenemodeselect.cpp:21`, `src/ms2/client/ms2/uiservice.cpp:1996`

*Nested types:* `MovieInfo`

## UIInventoryDialog

**class** · size 0x228 (pin) · bases `UIDialog`, `UIStatusEventListener`, `UIItemEventListener` (source) · vftable `0x142fb3310` · source `src/ms2/client/ms2/uiinventorydialog.h:22` · status partial

RTTI `UIInventoryDialog` · TD `0x143a5cde0` · 4 RTTI vftables, 152 slots · flags: offsets-incomplete, rtti-vftables

> // uiinventorydialog.h - UIInventoryDialog (RTTI .?AVUIInventoryDialog@@, 0x228 bytes, UIDialog + UIStatusEventListener +

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `UIItemEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `int` | `s_nAlignMode` |  |
| +0x188 | `CString` | `m_188` | the bag name<br>(GetTypeName()) |
| +0x190 | `int` | `m_190` | the dialog placed next to<br>("openWindowPos") |
| +0x194 | `int` | `m_194` | the tab |
| +0x198 | `int` | `m_198` |  |
| +0x19c | `int` | `m_19c` | pending refreshes: 1 new<br>marks, 2 expand text, 4<br>bag |
| +0x1a0 | `int` | `m_1a0` | the previous tab |
| +0x1a4 | `int` | `m_1a4` | the open item dialog (1<br>break, 2 donation, 3 lock,<br>4/5) |
| +0x1a8 | `ATL::CAtlArray<int>` | `m_1a8` | tab -> button index |
| +0x1c8 | `MS2Ptr<ASButtonBar>` | `m_1c8` | "m_tab" |
| +0x1d8 | `CStringW` | `m_1d8` | the search text |
| +0x1e0 | `MS2Ptr<ASTextInput>` | `m_1e0` | "m_inputSearch" |
| +0x1f0 | `ATL::CAtlArray<std::`<br>`pair<CString, int> >` | `m_1f0` | the tabs (name, tab) |
| +0x210 | `MS2Ptr<ASTileList>` | `m_210` | "m_itemBagEx" |
| +0x220 | `void*` | `m_220` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIInventoryDialog` | `0x141997080` | `virtual`<br>`~UIInventoryDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141997190` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141999a80` | `virtual int`<br>`vfunc_13()` |
| 15 | own | `vfunc_15` | `0x141997580` | `virtual void`<br>`vfunc_15()` |
| 18 | own | `vfunc_18` | `0x141999c70` | `virtual void`<br>`vfunc_18()` |
| 22 | own | `OnLoadComplete` | `0x141997dd0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x141998250` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x141998680` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x1419974e0` | `virtual void`<br>`vfunc_43()` |
| 46 | own | `vfunc_46` | `0x1419994e0` | `virtual int`<br>`vfunc_46()` |
| 62 | own | `vfunc_62` | `0x141997620` | `virtual void`<br>`vfunc_62(int`<br>`nWidth, int`<br>`nHeight)` |
| 65 | own | `vfunc_65` | `0x141997280` | `virtual int`<br>`vfunc_65()` |
| 66 | own | `vfunc_66` | `0x14199c020` | `virtual void`<br>`vfunc_66()` |
| 67 | own | `vfunc_67` | `0x141997330` | `virtual void`<br>`vfunc_67()` |
| 80 | own | `vfunc_80` | `0x141997ba0` | `virtual void`<br>`vfunc_80(void*`<br>`pRequest)` |
| 0 | IMessageListener | `OnMessage` | `0x1419982b0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |
| 1 | o178 | `vfunc_oa0_1` | `0x141997230` | `virtual int`<br>`vfunc_oa0_1()` |
| 7 | o178 | `vfunc_oa0_7` | `0x141997880` | `virtual void`<br>`vfunc_oa0_7(int`<br>`a1, CStringW s)` |
| 9 | o178 | `vfunc_oa0_9` | `0x141997800` | `virtual void`<br>`vfunc_oa0_9(`<br>`unsigned short`<br>`a1)` |
| 11 | o178 | `vfunc_oa0_11` | `0x1419976e0` | `virtual void`<br>`vfunc_oa0_11(`<br>`void* a1)` |
| 25 | o178 | `vfunc_oa0_25` | `0x141997920` | `virtual void`<br>`vfunc_oa0_25(`<br>`void* a1)` |
| 26 | o178 | `vfunc_oa0_26` | `0x141997980` | `virtual void`<br>`vfunc_oa0_26(`<br>`void* a1)` |
| 1 | o180 | `vfunc_il1` | `0x1419971e0` | `virtual int`<br>`vfunc_il1()` |
| 26 | o180 | `vfunc_26` | `0x1419979e0` | `virtual void`<br>`vfunc_26(int`<br>`nItemId)` |

### Vftable `0x142fb3310` · subobject +0x0 · 84 slots

COL `0x1432c1d18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14199f390` | `UIInventoryDialog::~UIInventoryDialog` | yes |
| 1 | `0x141997190` | `UIInventoryDialog::GetTypeName` | yes |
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
| 13 | `0x141999a80` | `UIInventoryDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x141997580` | `UIInventoryDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141999c70` | `UIInventoryDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141997dd0` | `UIInventoryDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141998250` | `UIInventoryDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141998680` | `UIInventoryDialog::vfunc_28` | yes |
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
| 43 | `0x1419974e0` | `UIInventoryDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1419994e0` | `UIInventoryDialog::vfunc_46` | yes |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x14199f450` | `UIInventoryDialog::vfunc_48` | - |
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
| 62 | `0x141997620` | `UIInventoryDialog::vfunc_62` | yes |
| 63 | `0x1419249d0` | `UIDialog::vfunc_63` | yes |
| 64 | `0x1419249f0` | `UIDialog::vfunc_64` | yes |
| 65 | `0x141997280` | `UIInventoryDialog::vfunc_65` | yes |
| 66 | `0x14199c020` | `UIInventoryDialog::vfunc_66` | yes |
| 67 | `0x141997330` | `UIInventoryDialog::vfunc_67` | yes |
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
| 80 | `0x141997ba0` | `UIInventoryDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fb35b8` · subobject +0x18 · 1 slots

COL `0x1432c1dd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419982b0` | `UIInventoryDialog::OnMessage` | yes |

### Vftable `0x142fb35c8` · subobject +0x178 · 32 slots

COL `0x1432c1df8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14199f32c` | `UIInventoryDialog::~UIInventoryDialog` | yes |
| 1 | `0x141997230` | `UIInventoryDialog::vfunc_oa0_1` | yes |
| 2 | `0x140aa6d70` | `UIStatusEventListener::vfunc_oa0_2` | yes |
| 3 | `0x140ba4fc0` | `UIStatusEventListener::vfunc_oa0_3` | - |
| 4 | `0x140ba4fe0` | `UIStatusEventListener::vfunc_oa0_4` | - |
| 5 | `0x140aa6d80` | `UIStatusEventListener::vfunc_oa0_5` | yes |
| 6 | `0x140aa6d90` | `UIStatusEventListener::vfunc_oa0_6` | yes |
| 7 | `0x141997880` | `UIInventoryDialog::vfunc_oa0_7` | yes |
| 8 | `0x140aa6e60` | `UIStatusEventListener::vfunc_oa0_8` | yes |
| 9 | `0x141997800` | `UIInventoryDialog::vfunc_oa0_9` | yes |
| 10 | `0x140aa6da0` | `UIStatusEventListener::vfunc_oa0_10` | yes |
| 11 | `0x1419976e0` | `UIInventoryDialog::vfunc_oa0_11` | yes |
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
| 25 | `0x141997920` | `UIInventoryDialog::vfunc_oa0_25` | yes |
| 26 | `0x141997980` | `UIInventoryDialog::vfunc_oa0_26` | yes |
| 27 | `0x140aa6e90` | `UIStatusEventListener::vfunc_oa0_27` | yes |
| 28 | `0x140aa6ea0` | `UIStatusEventListener::vfunc_oa0_28` | yes |
| 29 | `0x140aa6ec0` | `UIStatusEventListener::vfunc_oa0_29` | yes |
| 30 | `0x140aa6d50` | `UIStatusEventListener::vfunc_oa0_30` | yes |
| 31 | `0x140aa6d60` | `UIStatusEventListener::vfunc_oa0_31` | yes |

### Vftable `0x142fb36d0` · subobject +0x180 · 35 slots

COL `0x1432c1e20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14199f338` | `UIInventoryDialog::~UIInventoryDialog` | yes |
| 1 | `0x1419971e0` | `UIInventoryDialog::vfunc_il1` | yes |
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
| 26 | `0x1419979e0` | `UIInventoryDialog::vfunc_26` | yes |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

*Other unit-local views:* `src/ms2/client/ms2/invenslot.cpp:130`, `src/ms2/client/ms2/scenestategame.cpp:1030`, `src/ms2/client/ms2/uiitemextractionscrolldialog.cpp:61`, `src/ms2/client/ms2/uiitemlockdialog.cpp:35`, `src/ms2/client/ms2/uiobjectstoredialog.cpp:32`, `src/ms2/client/ms2/uipetextractionscrolldialog.cpp:54`, `src/ms2/client/ms2/uiservice.cpp:2078`, `src/ms2/client/ms2/uishopdialog.cpp:172`, `src/ms2/client/ms2/uistatuseventlistener.cpp:103`, `src/ms2/client/ms2/uitradedialogex.cpp:41`, `src/ms2/commonfiles/itembreakmanager.cpp:126`, `src/ms2/unnamed/unit_1406125d0.h:68`

## UIInviteGroupDialog

**class** · size 0x188 (pin) · bases `UIModalDialog` (source) · vftable `0x142fb3ba0` · source `src/ms2/client/ms2/uiinvitegroupdialog.h:14` · status partial

RTTI `UIInviteGroupDialog` · TD `0x143a99738` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiinvitegroupdialog.h - UIInviteGroupDialog (RTTI .?AVUIInviteGroupDialog@@, 0x188 bytes, UIModalDialog, UI id 0x4e90,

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
| +0x180 | `unsigned` | `m_180` | the group chat id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIInviteGroupDialog` | `0x14199f7e0` | `virtual`<br>`~UIInviteGroupDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14199f820` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x14199f9a0` | `virtual int vfunc_13(`<br>`)` |
| 20 | own | `OnLoadInit` | `0x14199f8a0` | `virtual void`<br>`OnLoadInit()` |
| 28 | own | `vfunc_28` | `0x14199fae0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 67 | own | `vfunc_67` | `0x14199f870` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142fb3ba0` · subobject +0x0 · 84 slots

COL `0x1432c1ec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a0dc0` | `UIInviteGroupDialog::~UIInviteGroupDialog` | yes |
| 1 | `0x14199f820` | `UIInviteGroupDialog::GetTypeName` | yes |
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
| 13 | `0x14199f9a0` | `UIInviteGroupDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14199f8a0` | `UIInviteGroupDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141a556a0` | `UIModalDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14199fae0` | `UIInviteGroupDialog::vfunc_28` | yes |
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
| 48 | `0x1419a10d0` | `UIInviteGroupDialog::vfunc_48` | - |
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
| 67 | `0x14199f870` | `UIInviteGroupDialog::vfunc_67` | yes |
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

### Vftable `0x142fb3e48` · subobject +0x18 · 1 slots

COL `0x1432c1f70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uigroupmessenger.cpp:207`, `src/ms2/client/ms2/uiservice.cpp:2131`

## UIInviteMentoringDialog

**class** · size 0x1b0 (pin) · bases `UIDialog` (source) · vftable `0x142e03170` · source `src/ms2/client/ms2/uiinvitementoringdialog.h:18` · status partial

RTTI `UIInviteMentoringDialog` · TD `0x143a6e120` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiinvitementoringdialog.h - UIInviteMentoringDialog (RTTI .?AVUIInviteMentoringDialog@@, base UIDialog; 0x1b0 bytes):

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
| +0x178 | `bool` | `m_bMentorPage` | 1 = mentor page (search<br>list), 0 = mentee page |
| +0x180 | `MS2Ptr<ASMovieClip>` | `m_spPage` | "menteePage" /<br>"mentorPage" |
| +0x190 | `ATL::CAtlArray<`<br>`Unk_MentorPtr<CMentor>`<br>`>` | `m_mentors` | the kept search list |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIInviteMentoringDialog` | `0x140c2df20` | `virtual`<br>`~UIInviteMentoringDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140c2df90` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140c2e020` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140c2e340` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x140c30610` | `virtual int vfunc_48(`<br>`)` |
| 66 | own | `vfunc_66` | `0x140c2e2c0` | `virtual void vfunc_66(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140c2dfe0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e03170` · subobject +0x0 · 84 slots

COL `0x1432677a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c305d0` | `UIInviteMentoringDialog::`<br>`~UIInviteMentoringDialog` | yes |
| 1 | `0x140c2df90` | `UIInviteMentoringDialog::GetTypeName` | yes |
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
| 22 | `0x140c2e020` | `UIInviteMentoringDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140c2e340` | `UIInviteMentoringDialog::vfunc_28` | yes |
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
| 48 | `0x140c30610` | `UIInviteMentoringDialog::vfunc_48` | yes |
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
| 66 | `0x140c2e2c0` | `UIInviteMentoringDialog::vfunc_66` | yes |
| 67 | `0x140c2dfe0` | `UIInviteMentoringDialog::vfunc_67` | yes |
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

### Vftable `0x142e03418` · subobject +0x18 · 1 slots

COL `0x143267848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2268`

## UIItemAutoUseOptionDialog

**class** · size 0x1a8 (pin) · bases `UIDialog`, `UIStatusEventListener` (source) · vftable `0x142e7bb40` · source `src/ms2/client/ms2/uiitemautouseoptiondialog.h:19` · status partial

RTTI `UIItemAutoUseOptionDialog` · TD `0x143a73cc8` · 3 RTTI vftables, 117 slots · flags: rtti-vftables

> // uiitemautouseoptiondialog.h - UIItemAutoUseOptionDialog (RTTI .?AVUIItemAutoUseOptionDialog@@, 0x1a8 bytes, UIDialog +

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
| +0x180 | `CString` | `m_strBag` | name of the bag control<br>(the class name) |
| +0x188 | `ATL::CAtlArray<unsigned`<br>`int>` | `m_thresholds` | hp thresholds of the<br>drop-down (0, 10, 20, ...) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemAutoUseOptionDialog` | `0x140f4f560` | `virtual`<br>`~UIItemAutoUseOptionDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140f4f5f0` | `virtual CString`<br>`GetTypeName()` |
| 11 | own | `vfunc_oa0_25` | `0x140f4fa30` | `virtual void`<br>`vfunc_oa0_25(void* p)`<br>`override` |
| 12 | own | `vfunc_oa0_26` | `0x140f4fa90` | `virtual void`<br>`vfunc_oa0_26(void* p)`<br>`override` |
| 15 | own | `vfunc_15` | `0x140f4f990` | `virtual void vfunc_15(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140f4f710` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x140f4f9c0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 65 | own | `vfunc_65` | `0x140f4f640` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140f4f6a0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e7bb40` · subobject +0x0 · 84 slots

COL `0x143280418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f50960` | `UIItemAutoUseOptionDialog::`<br>`~UIItemAutoUseOptionDialog` | yes |
| 1 | `0x140f4f5f0` | `UIItemAutoUseOptionDialog::GetTypeName` | yes |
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
| 15 | `0x140f4f990` | `UIItemAutoUseOptionDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140f4f710` | `UIItemAutoUseOptionDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f4f9c0` | `UIItemAutoUseOptionDialog::vfunc_28` | yes |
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
| 48 | `0x140f509c0` | `UIItemAutoUseOptionDialog::vfunc_48` | - |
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
| 65 | `0x140f4f640` | `UIItemAutoUseOptionDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140f4f6a0` | `UIItemAutoUseOptionDialog::vfunc_67` | yes |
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

### Vftable `0x142e7bde8` · subobject +0x18 · 1 slots

COL `0x1432804c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e7bdf8` · subobject +0x178 · 32 slots

COL `0x1432804e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f50894` | `UIItemAutoUseOptionDialog::`<br>`~UIItemAutoUseOptionDialog` | yes |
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
| 25 | `0x140f4fa30` | `UIItemAutoUseOptionDialog::vfunc_oa0_25` | yes |
| 26 | `0x140f4fa90` | `UIItemAutoUseOptionDialog::vfunc_oa0_26` | yes |
| 27 | `0x140aa6e90` | `UIStatusEventListener::vfunc_oa0_27` | yes |
| 28 | `0x140aa6ea0` | `UIStatusEventListener::vfunc_oa0_28` | yes |
| 29 | `0x140aa6ec0` | `UIStatusEventListener::vfunc_oa0_29` | yes |
| 30 | `0x140aa6d50` | `UIStatusEventListener::vfunc_oa0_30` | yes |
| 31 | `0x140aa6d60` | `UIStatusEventListener::vfunc_oa0_31` | yes |

*Other unit-local views:* `src/ms2/client/ms2/tabcontentspetinfo.cpp:144`, `src/ms2/client/ms2/uiservice.cpp:2193`

*Nested types:* `Slot`, `SlotBag`

## UIItemBillBoardDialog

**class** · size 0x260 (pin) · bases `UIDialog` (source) · vftable `0x142e04180` · source `src/ms2/client/ms2/uiitembillboarddialog.h:30` · status partial

RTTI `UIItemBillBoardDialog` · TD `0x143a719f0` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // with a billboard item and that other players can look at, UI type 0x4f4f, RTTI .?AVUIItemBillBoardDialog@@, 0x260 bytes,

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
| +0x178 | `BillBoardInfo` | `m_info` | the shown billboard |
| +0x200 | `bool` | `m_bInstall` | 1: the install form, 0:<br>a shown billboard |
| +0x208 | `__int64` | `m_nItemUid` | the billboard item<br>being installed |
| +0x210 | `MS2Ptr<ASMovieClip>` | `m_customerMovie` | "customerMovie" |
| +0x220 | `MS2Ptr<ASMovieClip>` | `m_advertiserMovie` | "advertiserMovie" |
| +0x230 | `MS2Ptr<ASButton>` | `m_homeButton` | "m_homeButton" |
| +0x240 | `MS2Ptr<ASButton>` | `m_removeButton` | "m_removeButton" |
| +0x250 | `MS2Ptr<ASButton>` | `m_installButton` | "m_installButton" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemBillBoardDialog` | `0x140c30a70` | `virtual`<br>`~UIItemBillBoardDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140c30bd0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140c30c20` | `virtual void`<br>`OnLoadComplete()` |
| 65 | own | `vfunc_65` | `0x140c31fa0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140c31fd0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e04180` · subobject +0x0 · 84 slots

COL `0x1432678f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c354a0` | `UIItemBillBoardDialog::`<br>`~UIItemBillBoardDialog` | yes |
| 1 | `0x140c30bd0` | `UIItemBillBoardDialog::GetTypeName` | yes |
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
| 22 | `0x140c30c20` | `UIItemBillBoardDialog::OnLoadComplete` | yes |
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
| 48 | `0x140c354e0` | `UIItemBillBoardDialog::vfunc_48` | - |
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
| 65 | `0x140c31fa0` | `UIItemBillBoardDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140c31fd0` | `UIItemBillBoardDialog::vfunc_67` | yes |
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

### Vftable `0x142e04428` · subobject +0x18 · 1 slots

COL `0x143267990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2271`

## UIItemBlueprintCreateDialog

**class** · size 0x220 (pin) · bases `UIDialog` (source) · vftable `0x142e04ed0` · source `src/ms2/client/ms2/uiitemblueprintcreatedialog.h:47` · status partial

TD `0x143a71bb8` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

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
| - | `MS2Ptr<ASButton> m_addIcon, m_addImage,` | `m_create` |  |
| - | `MS2Ptr<ASTextInput>` | `m_input` |  |
| +0x1b8 | `int` | `m_type` |  |
| +0x1c0 | `Unk_BpPtr<CUgcUploadCtrl>` | `m_upload` |  |
| +0x1d0 | `MS2Ptr<CItem>` | `m_item` |  |
| - | `Unk_BpPtr<Unk_BpImage> m_icon,` | `m_image` |  |
| +0x200 | `std::pair<Unk_BpCurrency, __int64>` | `m_fee` |  |
| +0x210 | `__int64` | `m_itemId` |  |
| - | `int m_ready,` | `m_dirty` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemBlueprintCreateDialog` | - | `virtual`<br>`~UIItemBlueprintCreateDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |

### Vftable `0x142e04ed0` · subobject +0x0 · 84 slots

COL `0x143267b38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c397e0` | `UIItemBlueprintCreateDialog::`<br>`~UIItemBlueprintCreateDialog` | yes |
| 1 | `0x140c35ae0` | `UIItemBlueprintCreateDialog::GetTypeName` | yes |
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
| 22 | `0x140c35b30` | `UIItemBlueprintCreateDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140c369b0` | `UIItemBlueprintCreateDialog::vfunc_26` | yes |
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
| 48 | `0x140c39840` | `UIItemBlueprintCreateDialog::vfunc_48` | - |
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
| 72 | `0x140c37020` | `UIItemBlueprintCreateDialog::vfunc_72` | yes |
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

### Vftable `0x142e05178` · subobject +0x18 · 1 slots

COL `0x143267bd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_4.cpp:351`, `src/ms2/client/ms2/uiservice.cpp:2299`

## UIItemBreakBase

**class** · size 0x1c0 (pin) · bases `UIDialog`, `UIStatusEventListener`, `UIItemEventListener` (source) · vftable `0x142fb4eb0` · source `src/ms2/client/ms2/uiitembreakdialog.h:21` · status partial

RTTI `UIItemBreakBase` · TD `0x143a9a140` · 4 RTTI vftables, 157 slots · flags: rtti-vftables

> // client\ms2\uiinventorydialog.cpp). UIItemBreakBase (RTTI .?AVUIItemBreakBase@@, 0x1c0 bytes, UIDialog +

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `UIItemEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x188 | `int` | `m_188` | breaking (startBreak .. endBreak) |
| +0x190 | `ATL::CAtlList<CString>` | `m_190` | the reward item bindings |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemBreakBase` | `0x1419a1360` | `virtual ~UIItemBreakBase(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1419a1a40` | `virtual void vfunc_15()` |
| 20 | own | `OnLoadInit` | `0x1419a1740` | `virtual void OnLoadInit(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x1419a1770` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x1419a1830` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x1419a19f0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned int`<br>`nArgs)` |
| 43 | own | `vfunc_43` | `0x1419a1bb0` | `virtual void vfunc_43()` |
| 45 | own | `vfunc_45` | `0x1419a19d0` | `virtual void vfunc_45(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, const CString&`<br>`strMethod, ASData* pArgs)` |
| 46 | own | `vfunc_46` | `0x1419a1400` | `virtual int vfunc_46()` |
| 66 | own | `vfunc_66` | `0x1419a1a80` | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | `0x1419a18c0` | `virtual void vfunc_67()` |
| 73 | own | `vfunc_73` | `0x1419a1970` | `virtual int vfunc_73()` |
| 88 | own | `vfunc_88` | - | `virtual int vfunc_88() =`<br>`0` |

### Vftable `0x142fb4eb0` · subobject +0x0 · 89 slots

COL `0x1432c1f98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a9400` | `UIItemBreakBase::~UIItemBreakBase` | yes |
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
| 15 | `0x1419a1a40` | `UIItemBreakBase::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1419a1740` | `UIItemBreakBase::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419a1770` | `UIItemBreakBase::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1419a1830` | `UIItemBreakBase::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1419a19f0` | `UIItemBreakBase::vfunc_28` | yes |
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
| 43 | `0x1419a1bb0` | `UIItemBreakBase::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1419a19d0` | `UIItemBreakBase::vfunc_45` | yes |
| 46 | `0x1419a1400` | `UIItemBreakBase::vfunc_46` | yes |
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
| 66 | `0x1419a1a80` | `UIItemBreakBase::vfunc_66` | yes |
| 67 | `0x1419a18c0` | `UIItemBreakBase::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x1419a1970` | `UIItemBreakBase::vfunc_73` | yes |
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
| 84 | `0x1419a94c0` | `UIItemBreakBase::vfunc_84` | - |
| 85 | `0x1419a9520` | `UIItemBreakBase::vfunc_85` | - |
| 86 | `0x1419a94d0` | `UIItemBreakBase::vfunc_86` | - |
| 87 | `0x1419a9500` | `UIItemBreakBase::vfunc_87` | - |
| 88 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x142fb5180` · subobject +0x18 · 1 slots

COL `0x1432c2050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fb5190` · subobject +0x178 · 32 slots

COL `0x1432c2078` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a92f4` | `UIItemBreakBase::~UIItemBreakBase` | yes |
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

### Vftable `0x142fb5298` · subobject +0x180 · 35 slots

COL `0x1432c20a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a9300` | `UIItemBreakBase::~UIItemBreakBase` | yes |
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

*Other unit-local views:* `src/ms2/commonfiles/itembreakmanager.cpp:127`

## UIItemBreakDialog

**class** · size 0x210 (pin) · bases `UIItemBreakBase` (source) · vftable `0x142fb53b8` · source `src/ms2/client/ms2/uiitembreakdialog.h:61` · status partial

TD `0x143a5ce08` · 4 RTTI vftables, 157 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIItemBreakBase` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 7 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | - |
| 8 | `UIItemEventListener` | 384 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1c0 | `int` | `m_1c0` | the manager mode (1) |
| +0x1c8 | `ATL::CAtlList<CString>` | `m_1c8` | the preview item bindings |
| +0x1f8 | `int` | `m_1f8` | the bundle type (an inventory<br>tab) |
| +0x1fc | `int` | `m_1fc` | the bundle rank (and below) |
| +0x200 | `std::map<int, int>` | `m_200` | bundle type -> dropdown index |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemBreakDialog` | `0x1419a22a0` | `virtual`<br>`~UIItemBreakDialog()` |
| 1 | own | `GetTypeName` | `0x1419a2330` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x1419a2380` | `virtual void OnLoadInit(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x1419a2400` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | `0x1419a3a80` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 46 | own | `vfunc_46` | `0x1419a3110` | `virtual int vfunc_46()` |
| 67 | own | `vfunc_67` | `0x1419a2ce0` | `virtual void vfunc_67(`<br>`)` |
| 73 | own | `vfunc_73` | `0x1419a2d70` | `virtual int vfunc_73()` |
| 84 | own | `vfunc_84` | `0x1419a36b0` | `virtual void vfunc_84(`<br>`CInPacket* pPacket)` |
| 85 | own | `vfunc_85` | `0x1419a2e30` | `virtual void vfunc_85(`<br>`bool bReset, int nIndex)` |
| 86 | own | `vfunc_86` | `0x1419a2dd0` | `virtual int vfunc_86()` |
| 87 | own | `vfunc_87` | `0x1419a4420` | `virtual bool vfunc_87(`<br>`int nResult, const`<br>`CMsgBoxData& box)` |
| 88 | own | `vfunc_88` | `0x1419a2e10` | `virtual int vfunc_88()` |

### Vftable `0x142fb53b8` · subobject +0x0 · 89 slots

COL `0x1432c20c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a9440` | `UIItemBreakDialog::~UIItemBreakDialog` | yes |
| 1 | `0x1419a2330` | `UIItemBreakDialog::GetTypeName` | yes |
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
| 15 | `0x1419a1a40` | `UIItemBreakBase::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1419a2380` | `UIItemBreakDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419a2400` | `UIItemBreakDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1419a1830` | `UIItemBreakBase::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1419a3a80` | `UIItemBreakDialog::vfunc_28` | yes |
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
| 43 | `0x1419a1bb0` | `UIItemBreakBase::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1419a19d0` | `UIItemBreakBase::vfunc_45` | yes |
| 46 | `0x1419a3110` | `UIItemBreakDialog::vfunc_46` | yes |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1419a94e0` | `UIItemBreakDialog::vfunc_48` | - |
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
| 66 | `0x1419a1a80` | `UIItemBreakBase::vfunc_66` | yes |
| 67 | `0x1419a2ce0` | `UIItemBreakDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x1419a2d70` | `UIItemBreakDialog::vfunc_73` | yes |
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
| 84 | `0x1419a36b0` | `UIItemBreakDialog::vfunc_84` | yes |
| 85 | `0x1419a2e30` | `UIItemBreakDialog::vfunc_85` | yes |
| 86 | `0x1419a2dd0` | `UIItemBreakDialog::vfunc_86` | yes |
| 87 | `0x1419a4420` | `UIItemBreakDialog::vfunc_87` | yes |
| 88 | `0x1419a2e10` | `UIItemBreakDialog::vfunc_88` | yes |

### Vftable `0x142fb5688` · subobject +0x18 · 1 slots

COL `0x1432c2188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fb5698` · subobject +0x178 · 32 slots

COL `0x1432c21b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a930c` | `UIItemBreakDialog::~UIItemBreakDialog` | yes |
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

### Vftable `0x142fb57a0` · subobject +0x180 · 35 slots

COL `0x1432c21d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a9318` | `UIItemBreakDialog::~UIItemBreakDialog` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2129`, `src/ms2/commonfiles/itembreakmanager.cpp:128`

## UIItemBreakDonationDialog

**class** · size 0x1c8 (pin) · bases `UIItemBreakBase` (source) · vftable `0x142fb58c0` · source `src/ms2/client/ms2/uiitembreakdialog.h:100` · status partial

TD `0x143a5ce30` · 4 RTTI vftables, 157 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIItemBreakBase` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 7 | `UIStatusEventListener` | 376 | -1 | 0 | 0 | 64 | - |
| 8 | `UIItemEventListener` | 384 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1c0 | `int` | `m_1c0` | the manager mode (2) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemBreakDonationDialog` | `0x1419a4db0` | `virtual`<br>`~UIItemBreakDonationDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1419a4e20` | `virtual CString`<br>`GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x1419a4e70` | `virtual void`<br>`OnLoadInit()` |
| 28 | own | `vfunc_28` | `0x1419a51b0` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 46 | own | `vfunc_46` | `0x1419a5050` | `virtual int vfunc_46(`<br>`)` |
| 67 | own | `vfunc_67` | `0x1419a4ef0` | `virtual void vfunc_67(`<br>`)` |
| 73 | own | `vfunc_73` | `0x1419a4f70` | `virtual int vfunc_73(`<br>`)` |
| 84 | own | `vfunc_84` | `0x1419a5160` | `virtual void vfunc_84(`<br>`CInPacket* pPacket)` |
| 85 | own | `vfunc_85` | `0x1419a5030` | `virtual void vfunc_85(`<br>`bool bReset, int`<br>`nIndex)` |
| 86 | own | `vfunc_86` | `0x1419a4fd0` | `virtual int vfunc_86(`<br>`)` |
| 87 | own | `vfunc_87` | `0x1419a5980` | `virtual bool vfunc_87(`<br>`int nResult, const`<br>`CMsgBoxData& box)` |
| 88 | own | `vfunc_88` | `0x1419a5010` | `virtual int vfunc_88(`<br>`)` |

### Vftable `0x142fb58c0` · subobject +0x0 · 89 slots

COL `0x1432c2200` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a9480` | `UIItemBreakDonationDialog::`<br>`~UIItemBreakDonationDialog` | yes |
| 1 | `0x1419a4e20` | `UIItemBreakDonationDialog::GetTypeName` | yes |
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
| 15 | `0x1419a1a40` | `UIItemBreakBase::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1419a4e70` | `UIItemBreakDonationDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419a1770` | `UIItemBreakBase::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1419a1830` | `UIItemBreakBase::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1419a51b0` | `UIItemBreakDonationDialog::vfunc_28` | yes |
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
| 43 | `0x1419a1bb0` | `UIItemBreakBase::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x1419a19d0` | `UIItemBreakBase::vfunc_45` | yes |
| 46 | `0x1419a5050` | `UIItemBreakDonationDialog::vfunc_46` | yes |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1419a94f0` | `UIItemBreakDonationDialog::vfunc_48` | - |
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
| 66 | `0x1419a1a80` | `UIItemBreakBase::vfunc_66` | yes |
| 67 | `0x1419a4ef0` | `UIItemBreakDonationDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x1419a4f70` | `UIItemBreakDonationDialog::vfunc_73` | yes |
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
| 84 | `0x1419a5160` | `UIItemBreakDonationDialog::vfunc_84` | yes |
| 85 | `0x1419a5030` | `UIItemBreakDonationDialog::vfunc_85` | yes |
| 86 | `0x1419a4fd0` | `UIItemBreakDonationDialog::vfunc_86` | yes |
| 87 | `0x1419a5980` | `UIItemBreakDonationDialog::vfunc_87` | yes |
| 88 | `0x1419a5010` | `UIItemBreakDonationDialog::vfunc_88` | yes |

### Vftable `0x142fb5b90` · subobject +0x18 · 1 slots

COL `0x1432c22b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142fb5ba0` · subobject +0x178 · 32 slots

COL `0x1432c22e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a9324` | `UIItemBreakDonationDialog::`<br>`~UIItemBreakDonationDialog` | yes |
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

### Vftable `0x142fb5ca8` · subobject +0x180 · 35 slots

COL `0x1432c2308` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419a9330` | `UIItemBreakDonationDialog::`<br>`~UIItemBreakDonationDialog` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2130`, `src/ms2/commonfiles/itembreakmanager.cpp:136`

## UIItemColoringDialog

**class** · size 0x2e0 (pin) · bases `UIDialog`, `UIItemEventListener`, `IItemCustomizeEventListener` (source) · vftable `0x142fb6c58` · source `src/ms2/client/ms2/uiitemcoloringdialog.h:25` · status partial

RTTI `UIItemColoringDialog` · TD `0x143a983e8` · 4 RTTI vftables, 126 slots · flags: offsets-incomplete, rtti-vftables

> // uiitemcoloringdialog.h - the item dye page of the beauty shop (RTTI UIItemColoringDialog, UI id 0x4e23, swf

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIItemEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `IItemCustomizeEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x198 | `unsigned` | `m_198` | the last "SaleBeautyShop" pose<br>tick |
| +0x19c | `unsigned` | `m_19c` | the pose interval (5..10 s) |
| +0x1a0 | `int` | `m_1a0` | the shop packet mode |
| - | `int` | `m_1a4` |  |
| +0x1a8 | `CBeautyShopDataCli` | `m_1a8` | the shop |
| +0x250 | `int` | `m_250` | the selected item index (-1:<br>none) |
| +0x254 | `std::pair<unsigned,`<br>`unsigned>` | `m_254` | the palette and the colour |
| +0x25c | `int` | `m_25c` | the page is up |
| +0x260 | `bool` | `m_260` | dye requests pending |
| +0x264 | `int` | `m_264` | their count |
| +0x268 | `MS2Ptr<Customize>` | `m_268` | the customize controller |
| +0x278 | `ATL::CAtlList<MS2Ptr<`<br>`CItem> >` | `m_278` | the dyeable items |
| +0x2a8 | `ATL::CAtlList<MS2Ptr<`<br>`CItem> >` | `m_2a8` | the basket |
| +0x2d8 | `class UICameraEditDialog*` | `m_2d8` | the camera (UI 0x4ef2's<br>object) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemColoringDialog` | `0x1419ac060` | `virtual`<br>`~UIItemColoringDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | - | `virtual int`<br>`vfunc_13()` |
| 15 | own | `vfunc_15` | - | `virtual void`<br>`vfunc_15()` |
| 20 | own | `OnLoadInit` | - | `virtual void`<br>`OnLoadInit()` |
| 22 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 45 | own | `vfunc_45` | - | `virtual void`<br>`vfunc_45(`<br>`Scaleform::GFx::`<br>`Value* pRetVal,`<br>`const CString&`<br>`strMethod,`<br>`ASData* pArgs)` |
| 67 | own | `vfunc_67` | - | `virtual void`<br>`vfunc_67()` |
| 74 | own | `vfunc_74` | - | `virtual int`<br>`vfunc_74(int a1,`<br>`void* p2, void*`<br>`p3)` |
| 0 | IMessageListener | `OnMessage` | - | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |
| 24 | UIItemEventListener | `vfunc_24` | - | `virtual void`<br>`vfunc_24(void*`<br>`pItem)` |

### Vftable `0x142fb6c58` · subobject +0x0 · 84 slots

COL `0x1432c24b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419b34a0` | `UIItemColoringDialog::~UIItemColoringDialog` | yes |
| 1 | `0x1419ac1d0` | `UIItemColoringDialog::GetTypeName` | yes |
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
| 13 | `0x1419ac8f0` | `UIItemColoringDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1419ac940` | `UIItemColoringDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1419ac580` | `UIItemColoringDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419ac680` | `UIItemColoringDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1419acfb0` | `UIItemColoringDialog::vfunc_28` | yes |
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
| 45 | `0x1419ada20` | `UIItemColoringDialog::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1419b34e0` | `UIItemColoringDialog::vfunc_48` | - |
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
| 67 | `0x1419ac220` | `UIItemColoringDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141925030` | `UIDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x1419ac540` | `UIItemColoringDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x1419259c0` | `UIDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fb6f00` · subobject +0x18 · 1 slots

COL `0x1432c2560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419aca80` | `UIItemColoringDialog::OnMessage` | yes |

### Vftable `0x142fb6f10` · subobject +0x178 · 35 slots

COL `0x1432c2588` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419b3350` | `UIItemColoringDialog::~UIItemColoringDialog` | yes |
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
| 24 | `0x1419adf80` | `UIItemColoringDialog::vfunc_24` | yes |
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

### Vftable `0x142fb7030` · subobject +0x180 · 6 slots

COL `0x1432c25b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f0b6e0` | `IItemCustomizeEventListener::vfunc_0` | - |
| 1 | `0x140f0b700` | `IItemCustomizeEventListener::vfunc_1` | - |
| 2 | `0x140f0b6a0` | `IItemCustomizeEventListener::vfunc_2` | - |
| 3 | `0x140f0b660` | `IItemCustomizeEventListener::vfunc_3` | - |
| 4 | `0x140f0b680` | `IItemCustomizeEventListener::vfunc_4` | - |
| 5 | `0x140f0b6c0` | `IItemCustomizeEventListener::vfunc_5` | - |

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopdialog.cpp:2219`, `src/ms2/client/ms2/uiservice.cpp:2080`

## UIItemCreateDialog

**class** · size 0x1c8 (pin) · bases `UIDialog` (source) · vftable `0x142fb7d38` · source `src/ms2/client/ms2/uiitemcreatedialog.h:32` · status partial

RTTI `UIItemCreateDialog` · TD `0x143a9a510` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiitemcreatedialog.h - UIItemCreateDialog (RTTI .?AVUIItemCreateDialog@@, UI type 0x4e25, 0x1c8 bytes), ItemOptionDebug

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
| +0x178 | `ATL::CAtlArray<`<br>`MS2Ptr<CItemData> >` | `m_items` | the item rows of the<br>list |
| +0x198 | `MS2Ptr<ASButton>` | `m_spClearInven` |  |
| +0x1a8 | `MS2Ptr<`<br>`ASScrollingList>` | `m_spContextMenu` |  |
| +0x1b8 | `std::set<CStringW>` | `m_functions` | the item function names |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x1419b3d10` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x1419b3f60` | `virtual int vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x1419b3d60` | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x1419b3f10` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 49 | own | `vfunc_49` | `0x1419b4a00` | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |

### Vftable `0x142fb7d38` · subobject +0x0 · 84 slots

COL `0x1432c2858` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ba2c0` | `UIItemCreateDialog::~UIItemCreateDialog` | - |
| 1 | `0x1419b3d10` | `UIItemCreateDialog::GetTypeName` | yes |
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
| 13 | `0x1419b3f60` | `UIItemCreateDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419b3d60` | `UIItemCreateDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x1419b3f10` | `UIItemCreateDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1419b4130` | `UIItemCreateDialog::vfunc_28` | yes |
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
| 48 | `0x1419baa80` | `UIItemCreateDialog::vfunc_48` | - |
| 49 | `0x1419b4a00` | `UIItemCreateDialog::vfunc_49` | yes |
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

### Vftable `0x142fb7fe0` · subobject +0x18 · 1 slots

COL `0x1432c28f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2042`

## UIItemDropInfoDialog

**class** · size 0x208 (pin) · bases `UIDialog` (source) · vftable `0x142e059c8` · source `src/ms2/client/ms2/uiitemdropinfodialog.h:35` · status partial

TD `0x143a71cb0` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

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
| +0x178 | `CString` | `m_slot` |  |
| +0x180 | `MS2Ptr<CItem>` | `m_item` |  |
| +0x190 | `ATL::CAtlArray<MS2Ptr<CItem>>` | `m_items` |  |
| +0x1b0 | `int` | `m_box` |  |
| +0x1b8 | `MS2Ptr<ASTileList>` | `m_list` |  |
| - | `MS2Ptr<ASTextField>` | `m_name` |  |
| - | `MS2Ptr<ASButton>` | `m_test` |  |
| - | `MS2Ptr<ASButton>` | `m_drop` |  |
| +0x1f8 | `MS2Ptr<ASTextInput>` | `m_count` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CString GetTypeName()` |
| 1 | own | `OnLoadComplete` | - | `virtual void OnLoadComplete()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49(`<br>`Scaleform::GFx::Value*,`<br>`ASData*)` |

### Vftable `0x142e059c8` · subobject +0x0 · 84 slots

COL `0x143267d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c3c6e0` | `UIItemDropInfoDialog::~UIItemDropInfoDialog` | - |
| 1 | `0x140c3a0f0` | `UIItemDropInfoDialog::GetTypeName` | yes |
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
| 22 | `0x140c3a140` | `UIItemDropInfoDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140c3aae0` | `UIItemDropInfoDialog::vfunc_26` | yes |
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
| 48 | `0x140c3c760` | `UIItemDropInfoDialog::vfunc_48` | - |
| 49 | `0x140c3abb0` | `UIItemDropInfoDialog::vfunc_49` | yes |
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

### Vftable `0x142e05c70` · subobject +0x18 · 1 slots

COL `0x143267da0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2074`

## UIItemDropSimulatorDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142fa2068` · source `src/ms2/client/ms2/uiitemdropsimulatordialog.h:19` · status partial

RTTI `UIItemDropSimulatorDialog` · TD `0x143a990b8` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // "m_simulateResult" text field. RTTI .?AVUIItemDropSimulatorDialog@@, 0x178 bytes (a plain UIDialog: no members),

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
| 1 | own | `GetTypeName` | `0x14192a330` | `virtual CString GetTypeName()` |
| 20 | own | `OnLoadInit` | `0x14192a380` | `virtual void OnLoadInit()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x14192ab00` | `virtual int vfunc_48()` |

### Vftable `0x142fa2068` · subobject +0x0 · 84 slots

COL `0x1432bf958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14192aac0` | `UIItemDropSimulatorDialog::`<br>`~UIItemDropSimulatorDialog` | - |
| 1 | `0x14192a330` | `UIItemDropSimulatorDialog::GetTypeName` | yes |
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
| 20 | `0x14192a380` | `UIItemDropSimulatorDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x14192a3b0` | `UIItemDropSimulatorDialog::vfunc_28` | yes |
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
| 48 | `0x14192ab00` | `UIItemDropSimulatorDialog::vfunc_48` | yes |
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

### Vftable `0x142fa2310` · subobject +0x18 · 1 slots

COL `0x1432bf9f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2044`

## UIItemEditDialog

**class** · size 0x1b8 (pin) · bases `UIDialog`, `UIItemEventListener`, `IItemCustomizeEventListener` (source) · vftable `0x142fb8480` · source `src/ms2/client/ms2/uiitemeditdialog.h:15` · status partial

RTTI `UIItemEditDialog` · TD `0x143a9a690` · 4 RTTI vftables, 126 slots · flags: rtti-vftables

> // uiitemeditdialog.h - the "edit item" page (RTTI UIItemEditDialog, UI id 0x4e24; "m_save" / "m_reset" buttons): edits the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `UIItemEventListener` | 376 | -1 | 0 | 0 | 64 | yes |
| 7 | `IItemCustomizeEventListener` | 384 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x198 | `MS2Ptr<Customize>` | `m_198` | the customize controller |
| +0x1a8 | `Unk_BSCamera*` | `m_1a8` | the camera (UI 0x4ef2's object) |
| +0x1b0 | `char` | `m_1b0` | a save is pending |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemEditDialog` | `0x1419be250` | `virtual`<br>`~UIItemEditDialog() =`<br>`default` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(`<br>`void* p)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(`<br>`void* p, float fValue,`<br>`int nIndex)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`void* p, float fValue)` |
| 4 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 5 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 6 | own | `OnMessage` | - | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`void* p)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`int nArgs)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79(`<br>`void* p)` |

### Vftable `0x142fb8480` · subobject +0x0 · 84 slots

COL `0x1432c2a20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419be320` | `UIItemEditDialog::~UIItemEditDialog` | yes |
| 1 | `0x1419bc850` | `UIItemEditDialog::GetTypeName` | yes |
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
| 13 | `0x1419bcd40` | `UIItemEditDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1419bcd90` | `UIItemEditDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419bca20` | `UIItemEditDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1419bd150` | `UIItemEditDialog::vfunc_28` | yes |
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
| 48 | `0x1419be360` | `UIItemEditDialog::vfunc_48` | - |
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
| 67 | `0x1419bc8a0` | `UIItemEditDialog::vfunc_67` | yes |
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
| 79 | `0x1419bcfd0` | `UIItemEditDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142fb8728` · subobject +0x18 · 1 slots

COL `0x1432c2ad0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419bce50` | `UIItemEditDialog::OnMessage` | yes |

### Vftable `0x142fb8738` · subobject +0x178 · 35 slots

COL `0x1432c2af8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419be290` | `UIItemEditDialog::~UIItemEditDialog` | yes |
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
| 24 | `0x1419bd210` | `UIItemEditDialog::vfunc_24` | yes |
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

### Vftable `0x142fb8858` · subobject +0x180 · 6 slots

COL `0x1432c2b20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f0b6e0` | `IItemCustomizeEventListener::vfunc_0` | - |
| 1 | `0x1419bd330` | `UIItemEditDialog::vfunc_1` | yes |
| 2 | `0x1419bd460` | `UIItemEditDialog::vfunc_2` | yes |
| 3 | `0x1419bd3c0` | `UIItemEditDialog::vfunc_3` | yes |
| 4 | `0x140f0b680` | `IItemCustomizeEventListener::vfunc_4` | - |
| 5 | `0x140f0b6c0` | `IItemCustomizeEventListener::vfunc_5` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2116`

## UIItemEnchantDialog

**class** · size 0x328 (pin) · bases `UIItemModifyDialogBase`, `UIStatusEventListener`, `UIItemEventListener` (source) · vftable `0x142fba090` · source `src/ms2/client/ms2/uiitemenchantdialog.h:51` · status partial

TD `0x143a88e78` · 4 RTTI vftables, 155 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIItemModifyDialogBase` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `UIDialog` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `UIObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `UISwfEntity` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `IMessageListener` | 24 | -1 | 0 | 0 | 64 | - |
| 7 | `UIStatusEventListener` | 400 | -1 | 0 | 0 | 64 | yes |
| 8 | `UIItemEventListener` | 408 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1a0 | `unsigned __int64` | `m_selectedUid` |  |
| +0x1a8 | `int` | `m_expMode` | 1 = ophelia, 2 =<br>peachy |
| +0x1b0 | `ATL::CAtlArray<`<br>`CString>` | `m_bag0` |  |
| +0x1d0 | `ATL::CAtlArray<`<br>`CString>` | `m_bag1` |  |
| +0x1f0 | `int` | `m_state` |  |
| +0x1f8 | `MS2Ptr<CItem>` | `m_item` |  |
| +0x208 | `int` | `m_208` |  |
| +0x210 | `unsigned __int64` | `m_210` |  |
| +0x218 | `int` | `m_218` |  |
| +0x220 | `unsigned __int64` | `m_220` |  |
| +0x228 | `float m_228, m_22c,`<br>`m_230, m_234, m_238,` | `m_23c` |  |
| +0x240 | `CIngredientContainer` | `m_ingredients` |  |
| +0x270 | `MS2Ptr<ASButton>` | `m_debugBtnFillIngredientUnit` |  |
| +0x280 | `MS2Ptr<ASButton>` | `m_debugBtnFillIngredient` |  |
| +0x290 | `MS2Ptr<ASButton>` | `m_debugBtnFillFailStack` |  |
| +0x2a0 | `MS2Ptr<ASButton>` | `m_debugBtnUseAllFailStack` |  |
| +0x2b0 | `unsigned` | `m_2b0` |  |
| +0x2b4 | `float` | `m_2b4` |  |
| +0x2b8 | `unsigned` | `m_2b8` |  |
| +0x2bc | `int` | `m_2bc` |  |
| +0x2c0 | `int` | `m_failStack` |  |
| +0x2c8 | `ATL::CAtlArray<`<br>`unsigned __int64>` | `m_failStackUids` |  |
| +0x2e8 | `ItemEntity` | `m_result` |  |
| +0x318 | `MS2Ptr<`<br>`CEnchantOption>` | `m_option` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemEnchantDialog` | `0x1419bf160` | `virtual`<br>`~UIItemEnchantDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1419bf2c0` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadInit` | `0x1419bf310` | `virtual void`<br>`OnLoadInit()` |
| 3 | own | `OnLoadComplete` | `0x1419bf410` | `virtual void`<br>`OnLoadComplete()` |
| 4 | own | `OnMessage` | `0x1419bfc50` | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 13 | own | `vfunc_13` | `0x1419bfc40` | `virtual int vfunc_13(`<br>`)` |
| 28 | own | `vfunc_28` | `0x1419bf910` | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x1419bfc20` | `virtual void vfunc_43(`<br>`)` |
| 48 | own | `vfunc_48` | `0x1419ca850` | `virtual int vfunc_48(`<br>`)` |
| 67 | own | `vfunc_67` | `0x1419bf590` | `virtual void vfunc_67(`<br>`)` |
| 85 | own | `vfunc_85` | `0x1419bfca0` | `virtual void vfunc_85(`<br>`int nType)` |

### Vftable `0x142fba090` · subobject +0x0 · 87 slots

COL `0x1432c2c48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ca810` | `UIItemEnchantDialog::~UIItemEnchantDialog` | yes |
| 1 | `0x1419bf2c0` | `UIItemEnchantDialog::GetTypeName` | yes |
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
| 13 | `0x1419bfc40` | `UIItemEnchantDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x1419bf310` | `UIItemEnchantDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x1419bf410` | `UIItemEnchantDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x1419bf910` | `UIItemEnchantDialog::vfunc_28` | yes |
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
| 43 | `0x1419bfc20` | `UIItemEnchantDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x1419ca850` | `UIItemEnchantDialog::vfunc_48` | yes |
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
| 67 | `0x1419bf590` | `UIItemEnchantDialog::vfunc_67` | yes |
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
| 84 | `0x1419bee10` | `UIItemModifyDialogBase::vfunc_84` | yes |
| 85 | `0x1419bfca0` | `UIItemEnchantDialog::vfunc_85` | yes |
| 86 | `0x1412a4070` | `UIItemModifyDialogBase::vfunc_86` | yes |

### Vftable `0x142fba350` · subobject +0x18 · 1 slots

COL `0x1432c2d30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419bfc50` | `UIItemEnchantDialog::OnMessage` | yes |

### Vftable `0x142fba360` · subobject +0x190 · 32 slots

COL `0x1432c2d58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ca730` | `UIItemEnchantDialog::~UIItemEnchantDialog` | yes |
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

### Vftable `0x142fba468` · subobject +0x198 · 35 slots

COL `0x1432c2d80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ca73c` | `UIItemEnchantDialog::~UIItemEnchantDialog` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:6075`, `src/ms2/client/ms2/uiservice.cpp:2134`

## UIItemEnchantSimulateDialog

**class** · size 0x178 (pin) · bases `UIDialog` (source) · vftable `0x142edf248` · source `src/ms2/client/ms2/uiitemenchantsimulatedialog.h:19` · status partial

RTTI `UIItemEnchantSimulateDialog` · TD `0x143a86508` · 2 RTTI vftables, 85 slots · flags: no-fields, rtti-vftables

> // RTTI .?AVUIItemEnchantSimulateDialog@@, 0x178 bytes (a plain UIDialog: no members), vftables at +0 and +0x18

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
| 1 | own | `GetTypeName` | `0x1412d1450` | `virtual CString GetTypeName()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 48 | own | `vfunc_48` | `0x1412d2530` | `virtual int vfunc_48()` |
| 79 | own | `vfunc_79` | `0x1412d19a0` | `virtual void vfunc_79(void* p)` |

### Vftable `0x142edf248` · subobject +0x0 · 84 slots

COL `0x1432906a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412d24f0` | `UIItemEnchantSimulateDialog::`<br>`~UIItemEnchantSimulateDialog` | - |
| 1 | `0x1412d1450` | `UIItemEnchantSimulateDialog::GetTypeName` | yes |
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
| 28 | `0x1412d14a0` | `UIItemEnchantSimulateDialog::vfunc_28` | yes |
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
| 48 | `0x1412d2530` | `UIItemEnchantSimulateDialog::vfunc_48` | yes |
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
| 79 | `0x1412d19a0` | `UIItemEnchantSimulateDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142edf4f0` · subobject +0x18 · 1 slots

COL `0x143290748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2053`

## UIItemEnchantTransformDialog

**class** · size 0x208 (pin) · bases `UIDialog` (source) · vftable `0x142e061a8` · source `src/ms2/client/ms2/uiitemenchanttransformdialog.h:21` · status partial

RTTI `UIItemEnchantTransformDialog` · TD `0x143a71d80` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // UIItemEnchantTransformDialog ("ItemEnchantTransformDialog", UI type 0x4e6e, RTTI .?AVUIItemEnchantTransformDialog@@,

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
| +0x178 | `int` | `m_state` |  |
| +0x180 | `CString` | `m_strTargetBag` | "<UI>.Target" |
| +0x188 | `CString` | `m_strSelectBag` | "<UI>.Select" |
| +0x190 | `CString` | `m_strOutputBag` | "<UI>.Output" |
| +0x198 | `ATL::CAtlArray<`<br>`CString>` | `m_outputNames` | the bound output slot<br>names |
| +0x1b8 | `MS2Ptr<CItem>` | `m_selected` | the picked target |
| +0x1c8 | `ATL::CAtlArray<MS2Ptr<`<br>`CItem> >` | `m_targets` |  |
| +0x1e8 | `ATL::CAtlArray<MS2Ptr<`<br>`CItem> >` | `m_outputs` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemEnchantTransformDialog` | `0x140c3ced0` | `virtual`<br>`~UIItemEnchantTransformDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140c3cfa0` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x140c3d280` | `virtual int vfunc_13(`<br>`)` |
| 22 | own | `OnLoadComplete` | `0x140c3d150` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140c3d020` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x140c3cff0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140c3d190` | `virtual void vfunc_67(`<br>`)` |
| 79 | own | `vfunc_79` | `0x140c3d3d0` | `virtual void vfunc_79(`<br>`void* pPacket)` |

### Vftable `0x142e061a8` · subobject +0x0 · 84 slots

COL `0x143267e48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c3f0a0` | `UIItemEnchantTransformDialog::`<br>`~UIItemEnchantTransformDialog` | yes |
| 1 | `0x140c3cfa0` | `UIItemEnchantTransformDialog::GetTypeName` | yes |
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
| 13 | `0x140c3d280` | `UIItemEnchantTransformDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140c3d150` | `UIItemEnchantTransformDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140c3d290` | `UIItemEnchantTransformDialog::vfunc_28` | yes |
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
| 43 | `0x140c3d020` | `UIItemEnchantTransformDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140c3f0e0` | `UIItemEnchantTransformDialog::vfunc_48` | - |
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
| 65 | `0x140c3cff0` | `UIItemEnchantTransformDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140c3d190` | `UIItemEnchantTransformDialog::vfunc_67` | yes |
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
| 79 | `0x140c3d3d0` | `UIItemEnchantTransformDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e06450` · subobject +0x18 · 1 slots

COL `0x143267ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2103`

## UIItemEventDispatcher

**class** · size 0x28 (scan) · bases `TSingleton<UIItemEventDispatcher>` (source) · vftable `0x142fba760` · source `src/ms2/client/ms2/uiitemenchantdialog.h:181` · status partial

TD `0x143a9a8b0` · 1 RTTI vftables, 34 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`UIItemEventDispatcher>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<UIItemEventListener*>` | `m_listeners` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemEventDispatcher` | `0x1419cadd0` | `virtual`<br>`~UIItemEventDispatcher(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1419caf40` | `virtual void vfunc_1(`<br>`void*)` |
| 2 | own | `vfunc_2` | `0x1419cafe0` | `virtual void vfunc_2(`<br>`void*, bool)` |
| 3 | own | `vfunc_3` | `0x1419cb090` | `virtual void vfunc_3(`<br>`void*, int)` |
| 4 | own | `vfunc_4` | `0x1419cb140` | `virtual void vfunc_4(`<br>`void*, int)` |
| 5 | own | `vfunc_5` | `0x1419cb1f0` | `virtual void vfunc_5(`<br>`void*)` |
| 6 | own | `vfunc_6` | `0x1419cb290` | `virtual void vfunc_6(`<br>`void*)` |
| 7 | own | `vfunc_7` | `0x1419cb330` | `virtual void vfunc_7(`<br>`void*)` |
| 8 | own | `vfunc_8` | `0x1419cb3d0` | `virtual void vfunc_8(`<br>`void*)` |
| 9 | own | `vfunc_9` | `0x1419cb470` | `virtual void vfunc_9(`<br>`void*)` |
| 10 | own | `vfunc_10` | `0x1419cb510` | `virtual void vfunc_10(`<br>`void*)` |
| 11 | own | `vfunc_11` | `0x1419cb5b0` | `virtual void vfunc_11(`<br>`)` |
| 12 | own | `vfunc_12` | `0x1419cb640` | `virtual void vfunc_12(`<br>`)` |
| 13 | own | `vfunc_13` | `0x1419cb6d0` | `virtual void vfunc_13(`<br>`void*)` |
| 14 | own | `vfunc_14` | `0x1419cb770` | `virtual void vfunc_14(`<br>`void*)` |
| 15 | own | `vfunc_15` | `0x1419cb810` | `virtual void vfunc_15(`<br>`void*)` |
| 16 | own | `vfunc_16` | `0x1419cb8b0` | `virtual void vfunc_16(`<br>`void*, int)` |
| 17 | own | `vfunc_17` | `0x1419cb960` | `virtual void vfunc_17(`<br>`void*)` |
| 18 | own | `vfunc_18` | `0x1419cba00` | `virtual void vfunc_18(`<br>`void*)` |
| 19 | own | `vfunc_19` | `0x1419cbaa0` | `virtual void vfunc_19(`<br>`void*)` |
| 20 | own | `vfunc_20` | `0x1419cbb40` | `virtual void vfunc_20(`<br>`void*)` |
| 21 | own | `vfunc_21` | `0x1419cbbe0` | `virtual void vfunc_21(`<br>`void*)` |
| 22 | own | `vfunc_22` | `0x1419cbc80` | `virtual void vfunc_22(`<br>`void*)` |
| 23 | own | `vfunc_23` | `0x1419cbd20` | `virtual void vfunc_23(`<br>`void*)` |
| 24 | own | `vfunc_24` | `0x1419cbdc0` | `virtual void vfunc_24(`<br>`void*)` |
| 25 | own | `vfunc_25` | `0x1419cbe60` | `virtual void vfunc_25(`<br>`int)` |
| 26 | own | `vfunc_26` | `0x1419cbf00` | `virtual void vfunc_26(`<br>`int)` |
| 27 | own | `vfunc_27` | `0x1419cbfa0` | `virtual void vfunc_27(`<br>`void*)` |
| 28 | own | `vfunc_28` | `0x1419cc040` | `virtual void vfunc_28(`<br>`void*)` |
| 29 | own | `vfunc_29` | `0x1419cc0e0` | `virtual void vfunc_29(`<br>`void*)` |
| 30 | own | `vfunc_30` | `0x1419cc180` | `virtual void vfunc_30(`<br>`void*)` |
| 31 | own | `vfunc_31` | `0x1419cc220` | `virtual void vfunc_31(`<br>`void*, int, int)` |
| 32 | own | `vfunc_32` | `0x1419cc2e0` | `virtual void vfunc_32(`<br>`int, int)` |
| 33 | own | `vfunc_33` | `0x1419cc390` | `virtual void vfunc_33(`<br>`)` |

### Vftable `0x142fba760` · subobject +0x0 · 34 slots

COL `0x1432c2f50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419cc530` | `UIItemEventDispatcher::`<br>`~UIItemEventDispatcher` | yes |
| 1 | `0x1419caf40` | `UIItemEventDispatcher::vfunc_1` | yes |
| 2 | `0x1419cafe0` | `UIItemEventDispatcher::vfunc_2` | yes |
| 3 | `0x1419cb090` | `UIItemEventDispatcher::vfunc_3` | yes |
| 4 | `0x1419cb140` | `UIItemEventDispatcher::vfunc_4` | yes |
| 5 | `0x1419cb1f0` | `UIItemEventDispatcher::vfunc_5` | yes |
| 6 | `0x1419cb290` | `UIItemEventDispatcher::vfunc_6` | yes |
| 7 | `0x1419cb330` | `UIItemEventDispatcher::vfunc_7` | yes |
| 8 | `0x1419cb3d0` | `UIItemEventDispatcher::vfunc_8` | yes |
| 9 | `0x1419cb470` | `UIItemEventDispatcher::vfunc_9` | yes |
| 10 | `0x1419cb510` | `UIItemEventDispatcher::vfunc_10` | yes |
| 11 | `0x1419cb5b0` | `UIItemEventDispatcher::vfunc_11` | yes |
| 12 | `0x1419cb640` | `UIItemEventDispatcher::vfunc_12` | yes |
| 13 | `0x1419cb6d0` | `UIItemEventDispatcher::vfunc_13` | yes |
| 14 | `0x1419cb770` | `UIItemEventDispatcher::vfunc_14` | yes |
| 15 | `0x1419cb810` | `UIItemEventDispatcher::vfunc_15` | yes |
| 16 | `0x1419cb8b0` | `UIItemEventDispatcher::vfunc_16` | yes |
| 17 | `0x1419cb960` | `UIItemEventDispatcher::vfunc_17` | yes |
| 18 | `0x1419cba00` | `UIItemEventDispatcher::vfunc_18` | yes |
| 19 | `0x1419cbaa0` | `UIItemEventDispatcher::vfunc_19` | yes |
| 20 | `0x1419cbb40` | `UIItemEventDispatcher::vfunc_20` | yes |
| 21 | `0x1419cbbe0` | `UIItemEventDispatcher::vfunc_21` | yes |
| 22 | `0x1419cbc80` | `UIItemEventDispatcher::vfunc_22` | yes |
| 23 | `0x1419cbd20` | `UIItemEventDispatcher::vfunc_23` | yes |
| 24 | `0x1419cbdc0` | `UIItemEventDispatcher::vfunc_24` | yes |
| 25 | `0x1419cbe60` | `UIItemEventDispatcher::vfunc_25` | yes |
| 26 | `0x1419cbf00` | `UIItemEventDispatcher::vfunc_26` | yes |
| 27 | `0x1419cbfa0` | `UIItemEventDispatcher::vfunc_27` | yes |
| 28 | `0x1419cc040` | `UIItemEventDispatcher::vfunc_28` | yes |
| 29 | `0x1419cc0e0` | `UIItemEventDispatcher::vfunc_29` | yes |
| 30 | `0x1419cc180` | `UIItemEventDispatcher::vfunc_30` | yes |
| 31 | `0x1419cc220` | `UIItemEventDispatcher::vfunc_31` | yes |
| 32 | `0x1419cc2e0` | `UIItemEventDispatcher::vfunc_32` | yes |
| 33 | `0x1419cc390` | `UIItemEventDispatcher::vfunc_33` | yes |

## UIItemEventOpenBoxDialog

**class** · size 0x1f0 (pin) · bases `UIDialog` (source) · vftable `0x142e4b6c0` · source `src/ms2/client/ms2/uiitemeventopenboxdialog.h:20` · status partial

RTTI `UIItemEventOpenBoxDialog` · TD `0x143a59c48` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiitemeventopenboxdialog.h - UIItemEventOpenBoxDialog (RTTI .?AVUIItemEventOpenBoxDialog@@, 0x1f0 bytes, UIDialog, UI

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
| +0x178 | `int` | `m_178` | the box item id of the event<br>(ItemBoxEventContext::m_boxItemID) |
| +0x180 | `CStringW` | `m_180` | event title |
| +0x188 | `CStringW` | `m_188` | event description |
| +0x190 | `CString` | `m_190` | banner path ("LoadImage") |
| +0x198 | `MS2Ptr<ASTextField>` | `m_198` | "m_title" |
| +0x1a8 | `MS2Ptr<ASTextField>` | `m_1a8` | "m_eventName" |
| +0x1b8 | `MS2Ptr<ASTextField>` | `m_1b8` | "m_eventDesc" |
| +0x1c8 | `MS2Ptr<Unk_140acd6e0>` | `m_1c8` | "m_requestButton" |
| +0x1d8 | `MS2Ptr<ASUIComponent>` | `m_1d8` | "m_slot" (the box item slot) |
| +0x1e8 | `CString` | `m_1e8` | the name the box item is bound<br>under |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemEventOpenBoxDialog` | `0x140e477f0` | `virtual`<br>`~UIItemEventOpenBoxDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140e47a50` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e47b40` | `virtual void`<br>`OnLoadComplete()` |
| 67 | own | `vfunc_67` | `0x140e47aa0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e4b6c0` · subobject +0x0 · 84 slots

COL `0x143277f78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e492d0` | `UIItemEventOpenBoxDialog::`<br>`~UIItemEventOpenBoxDialog` | yes |
| 1 | `0x140e47a50` | `UIItemEventOpenBoxDialog::GetTypeName` | yes |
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
| 22 | `0x140e47b40` | `UIItemEventOpenBoxDialog::OnLoadComplete` | yes |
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
| 48 | `0x140e49310` | `UIItemEventOpenBoxDialog::vfunc_48` | - |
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
| 67 | `0x140e47aa0` | `UIItemEventOpenBoxDialog::vfunc_67` | yes |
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

### Vftable `0x142e4b968` · subobject +0x18 · 1 slots

COL `0x143278018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2258`, `src/ms2/commonfiles/gameevent.cpp:4218`

## UIItemExchangeScrollDialog

**class** · size 0x230 (pin) · bases `UIDialog`, `UIStatusEventListener` (source) · vftable `0x142e7ce70` · source `src/ms2/client/ms2/uiitemexchangescrolldialog.h:27` · status partial

RTTI `UIItemExchangeScrollDialog` · TD `0x143a6e060` · 3 RTTI vftables, 117 slots · flags: rtti-vftables

> // uiitemexchangescrolldialog.h - UIItemExchangeScrollDialog (RTTI .?AVUIItemExchangeScrollDialog@@, 0x230 bytes, UIDialog +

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
| +0x180 | `__int64` | `m_uidScroll` | uid of the scroll item |
| +0x188 | `__int64` | `m_uidTarget` | uid of the upgrade<br>target item |
| +0x190 | `ATL::CAtlArray<`<br>`CString>` | `m_infoKeys` | "<name>_info_<n>" slot<br>binds |
| +0x1b0 | `ATL::CAtlArray<`<br>`CString>` | `m_dragKeys` | "<name>_drag_<n>" slot<br>binds |
| +0x1d0 | `MS2Ptr<ASMovieClip>` | `m_spScroll` | "m_scroll" |
| +0x1e0 | `MS2Ptr<Unk_140acd6e0>` | `m_spOk` | "m_ok" |
| +0x1f0 | `MS2Ptr<`<br>`CExchangeItemInfo>` | `m_spExchange` | the table row |
| +0x200 | `MS2SvrPtr<`<br>`CIngredientContainer>` | `m_spIngredients` | the ingredients the<br>server sent (upgrade) |
| +0x210 | `MS2Ptr<Unk_140acd6e0>` | `m_spDebugAddMax` | "m_debugAddMax" |
| +0x220 | `MS2Ptr<Unk_140acd6e0>` | `m_spDebugAdd10` | "m_debugAdd10" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_oa0_11` | `0x140f51460` | `virtual void vfunc_oa0_11(`<br>`void* p) override` |
| 1 | own | `GetTypeName` | `0x140f50eb0` | `virtual CString`<br>`GetTypeName()` |
| 15 | own | `vfunc_15` | `0x140f51350` | `virtual void vfunc_15()` |
| 22 | own | `OnLoadComplete` | `0x140f51150` | `virtual void OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x140f50f80` | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | `0x140f51280` | `virtual int vfunc_28(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 65 | own | `vfunc_65` | `0x140f50f00` | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140f50f30` | `virtual void vfunc_67()` |
| 72 | own | `vfunc_72` | `0x140f50f50` | `virtual void vfunc_72()` |
| 79 | own | `vfunc_79` | `0x140f51360` | `virtual void vfunc_79(`<br>`void* p)` |

### Vftable `0x142e7ce70` · subobject +0x0 · 84 slots

COL `0x143280778` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f56920` | `UIItemExchangeScrollDialog::`<br>`~UIItemExchangeScrollDialog` | - |
| 1 | `0x140f50eb0` | `UIItemExchangeScrollDialog::GetTypeName` | yes |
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
| 15 | `0x140f51350` | `UIItemExchangeScrollDialog::vfunc_15` | yes |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x140f51150` | `UIItemExchangeScrollDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140f50f80` | `UIItemExchangeScrollDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140f51280` | `UIItemExchangeScrollDialog::vfunc_28` | yes |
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
| 48 | `0x140f56970` | `UIItemExchangeScrollDialog::vfunc_48` | - |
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
| 65 | `0x140f50f00` | `UIItemExchangeScrollDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140f50f30` | `UIItemExchangeScrollDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x140f50f50` | `UIItemExchangeScrollDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x140f51360` | `UIItemExchangeScrollDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e7d118` · subobject +0x18 · 1 slots

COL `0x143280820` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142e7d128` · subobject +0x178 · 32 slots

COL `0x143280848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f56850` | `UIItemExchangeScrollDialog::`<br>`~UIItemExchangeScrollDialog` | - |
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
| 11 | `0x140f51460` | `UIItemExchangeScrollDialog::vfunc_oa0_11` | yes |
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

*Other unit-local views:* `src/ms2/client/ms2/itemexchangeslot.cpp:38`, `src/ms2/client/ms2/uiservice.cpp:2219`

## UIItemExtractionScrollDialog

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142e4c070` · source `src/ms2/client/ms2/uiitemextractionscrolldialog.h:20` · status partial

RTTI `UIItemExtractionScrollDialog` · TD `0x143a757c8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiitemextractionscrolldialog.h - UIItemExtractionScrollDialog (RTTI .?AVUIItemExtractionScrollDialog@@, 0x190 bytes,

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
| +0x188 | `__int64` | `m_nTargetUid` | uid of the item to extract |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemExtractionScrollDialog` | `0x140e4b9c0` | `virtual`<br>`~UIItemExtractionScrollDialog(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x140e49f70` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140e4a580` | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | `0x140e4a550` | `virtual void vfunc_26(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 67 | own | `vfunc_67` | `0x140e49fc0` | `virtual void vfunc_67(`<br>`)` |
| 79 | own | `vfunc_79` | `0x140e4a010` | `virtual void vfunc_79(`<br>`void* pPacket)` |

### Vftable `0x142e4c070` · subobject +0x0 · 84 slots

COL `0x1432781c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e4bb30` | `UIItemExtractionScrollDialog::`<br>`~UIItemExtractionScrollDialog` | yes |
| 1 | `0x140e49f70` | `UIItemExtractionScrollDialog::GetTypeName` | yes |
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
| 22 | `0x140e4a580` | `UIItemExtractionScrollDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140e4a550` | `UIItemExtractionScrollDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140e4a8b0` | `UIItemExtractionScrollDialog::vfunc_28` | yes |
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
| 48 | `0x140e4bb90` | `UIItemExtractionScrollDialog::vfunc_48` | - |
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
| 67 | `0x140e49fc0` | `UIItemExtractionScrollDialog::vfunc_67` | yes |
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
| 79 | `0x140e4a010` | `UIItemExtractionScrollDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e4c318` · subobject +0x18 · 1 slots

COL `0x143278260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2265`

*Nested types:* `Slot`, `SlotBag`

## UIItemGachaBoxDialog

**class** · size 0x200 (pin) · bases `UIDialog` (source) · vftable `0x142e07648` · source `src/ms2/client/ms2/uiitemgachaboxdialog.h:15` · status partial

TD `0x143a71ea8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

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
| +0x178 | `int` | `m_boxItemId` | item id of the box that is<br>being opened |
| +0x17c | `int` | `m_machineId` | item id of the capsule<br>machine (the key shop) |
| +0x180 | `CStringW` | `m_title` | name of the box item |
| +0x188 | `int` | `m_uiType` | GachaBoxData::m_nUi |
| +0x18c | `int` | `m_season` | GachaBoxData::GetSeason() |
| +0x190 | `bool` | `m_multi` | ten at a time |
| +0x191 | `bool` | `m_sent` | the open request was sent |
| +0x194 | `int` | `m_sndRolling` | handle of the looping<br>rolling effect |
| +0x198 | `std::vector<CString>` | `m_bagIds` | (C3: was Unk_StrVec) names<br>of the three prize preview<br>bags |
| +0x1b0 | `std::vector<ItemEntity>` | `m_result` | (C3: was Unk_ItemVec) the<br>obtained items<br>(std::vector<ItemEntity>) |
| +0x1c8 | `std::vector<CString>` | `m_slotBinds` | (C3: was Unk_StrVec) the<br>"binding" strings handed<br>to the AS result slots |
| +0x1e0 | `std::set<ItemEntity,`<br>`Unk_GachaLess>` | `m_special` | rare items of the last<br>result |
| +0x1f0 | `MS2Ptr<ASMovieClip>` | `m_resultItem` | "m_resultItem" of the<br>machine |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIItemGachaBoxDialog` | - | `virtual`<br>`~UIItemGachaBoxDialog()` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char*, const`<br>`Scaleform::GFx::Value*,`<br>`unsigned int)` |
| 65 | own | `vfunc_65` | - | `virtual int vfunc_65()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79(`<br>`void*)` |

### Vftable `0x142e07648` · subobject +0x0 · 84 slots

COL `0x143268060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c46490` | `UIItemGachaBoxDialog::~UIItemGachaBoxDialog` | yes |
| 1 | `0x140c40150` | `UIItemGachaBoxDialog::GetTypeName` | yes |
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
| 22 | `0x140c40240` | `UIItemGachaBoxDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140c403a0` | `UIItemGachaBoxDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140c40860` | `UIItemGachaBoxDialog::vfunc_28` | yes |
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
| 48 | `0x140c464d0` | `UIItemGachaBoxDialog::vfunc_48` | - |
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
| 65 | `0x140c401a0` | `UIItemGachaBoxDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140c401d0` | `UIItemGachaBoxDialog::vfunc_67` | yes |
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
| 79 | `0x140c403e0` | `UIItemGachaBoxDialog::vfunc_79` | yes |
| 80 | `0x1419259e0` | `UIDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142e078f0` · subobject +0x18 · 1 slots

COL `0x143268100` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2310`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

