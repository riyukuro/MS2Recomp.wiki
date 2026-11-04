# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 19 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## UIWeddingHallReservationDialog

**class** · size 0x1d0 (pin) · bases `UIDialog` (source) · vftable `0x142e954e8` · source `src/ms2/client/ms2/uiweddinghallreservationdialog.h:19` · status partial

RTTI `UIWeddingHallReservationDialog` · TD `0x143a807d8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiweddinghallreservationdialog.h - UIWeddingHallReservationDialog (RTTI .?AVUIWeddingHallReservationDialog@@, 0x1d0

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
| +0x178 | `int` | `m_nPackage` | the wedding package id |
| +0x17c | `int` | `m_nTab` | the selected tab |
| +0x180 | `std::vector<PagePtr>` | `m_tabs` | the pages of the tabs |
| +0x198 | `PagePtr` | `m_spPage` | the shown page |
| +0x1a8 | `PageMap` | `m_pages` | page name -> page |
| +0x1b8 | `int` | `m_nHall` | the hall id |
| +0x1c0 | `__int64` | `m_nTime` | the reserved time |
| +0x1c8 | `bool` | `m_bNight` |  |
| +0x1cc | `int` | `m_nMode` | 0 reserve, 1 change, 2<br>cancel |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingHallReservationDialog` | `0x140fdb460` | `virtual`<br>`~UIWeddingHallReservationDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fdb4f0` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fdb620` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 43 | own | `vfunc_43` | `0x140fdb860` | `virtual void`<br>`vfunc_43()` |
| 65 | own | `vfunc_65` | `0x140fdb540` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x140fdb5f0` | `virtual void`<br>`vfunc_67()` |
| 0 | IMessageListener | `OnMessage` | `0x140fdbe20` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e954e8` · subobject +0x0 · 84 slots

COL `0x1432843b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe0530` | `UIWeddingHallReservationDialog::`<br>`~UIWeddingHallReservationDialog` | yes |
| 1 | `0x140fdb4f0` | `UIWeddingHallReservationDialog::`<br>`GetTypeName` | yes |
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
| 22 | `0x140fdb620` | `UIWeddingHallReservationDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fdb990` | `UIWeddingHallReservationDialog::vfunc_28` | yes |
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
| 43 | `0x140fdb860` | `UIWeddingHallReservationDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140fe0570` | `UIWeddingHallReservationDialog::vfunc_48` | - |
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
| 65 | `0x140fdb540` | `UIWeddingHallReservationDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fdb5f0` | `UIWeddingHallReservationDialog::vfunc_67` | yes |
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

### Vftable `0x142e95790` · subobject +0x18 · 1 slots

COL `0x143284458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fdbe20` | `UIWeddingHallReservationDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uidialogcenterdialog.cpp:38`, `src/ms2/client/ms2/uiservice.cpp:2312`

## UIWeddingHallReservationPage

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142e95800` · source `src/ms2/client/ms2/uiweddinghallreservationpage.h:27` · status partial

RTTI `UIWeddingHallReservationPage` · TD `0x143a80810` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

> // uiweddinghallreservationpage.h - UIWeddingHallReservationPage (RTTI .?AVUIWeddingHallReservationPage@@): the base of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<AScript>` | `m_pScript` |  |
| +0x28 | `UIDialog*` | `m_pDialog` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingHallReservationPage` | `0x140fe21c0` | `virtual`<br>`~UIWeddingHallReservationPage(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140fe2200` | `virtual bool vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140fe2360` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140fe2390` | `virtual void vfunc_3(`<br>`__int64 a1, __int64`<br>`a2, __int64 a3)` |
| 4 | own | `vfunc_4` | `0x140fe23b0` | `virtual bool vfunc_4(`<br>`__int64 a1, __int64`<br>`a2, int a3)` |
| 5 | own | `vfunc_5` | `0x140fe23d0` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140fe23e0` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140fe23f0` | `virtual void vfunc_7(`<br>`)` |
| 8 | own | `vfunc_8` | - | `virtual CString`<br>`vfunc_8() = 0` |
| 9 | own | `vfunc_9` | - | `virtual CStringW`<br>`vfunc_9() = 0` |
| 10 | own | `vfunc_10` | - | `virtual CStringW`<br>`vfunc_10(bool bStart)`<br>`= 0` |
| 11 | own | `vfunc_11` | `0x140fe2400` | `virtual bool vfunc_11(`<br>`bool a1)` |
| 12 | own | `vfunc_12` | `0x140fe2420` | `virtual bool vfunc_12(`<br>`)` |

### Vftable `0x142e95800` · subobject +0x0 · 13 slots

COL `0x143284480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe2490` | `UIWeddingHallReservationPage::`<br>`~UIWeddingHallReservationPage` | yes |
| 1 | `0x140fe2200` | `UIWeddingHallReservationPage::vfunc_1` | yes |
| 2 | `0x140fe2360` | `UIWeddingHallReservationPage::vfunc_2` | yes |
| 3 | `0x140fe2390` | `UIWeddingHallReservationPage::vfunc_3` | yes |
| 4 | `0x140fe23b0` | `UIWeddingHallReservationPage::vfunc_4` | yes |
| 5 | `0x140fe23d0` | `UIWeddingHallReservationPage::vfunc_5` | yes |
| 6 | `0x140fe23e0` | `UIWeddingHallReservationPage::vfunc_6` | yes |
| 7 | `0x140fe23f0` | `UIWeddingHallReservationPage::vfunc_7` | yes |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x140fe2400` | `UIWeddingHallReservationPage::vfunc_11` | yes |
| 12 | `0x140fe2420` | `UIWeddingHallReservationPage::vfunc_12` | yes |

## UIWeddingHallReservationPageCancel

**class** · size 0x30 (pin) · bases `UIWeddingHallReservationPage` (source) · vftable `0x142e959d8` · source `src/ms2/client/ms2/uiweddinghallreservationpage.cpp:120` · status partial

TD `0x143a80848` · 1 RTTI vftables, 13 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingHallReservationPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingHallReservati`<br>`onPageCancel` | `0x140fe2510` | `virtual`<br>`~UIWeddingHallReservati`<br>`onPageCancel()` |
| 1 | own | `vfunc_1` | `0x140fe2540` | `virtual bool vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140fe2620` | `virtual void vfunc_2(`<br>`)` |
| 5 | own | `vfunc_5` | `0x140fe2640` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140fe2690` | `virtual void vfunc_6(`<br>`)` |
| 8 | own | `vfunc_8` | `0x140fe26d0` | `virtual CString`<br>`vfunc_8()` |
| 9 | own | `vfunc_9` | `0x140fe2720` | `virtual CStringW`<br>`vfunc_9()` |
| 10 | own | `vfunc_10` | `0x140fe2790` | `virtual CStringW`<br>`vfunc_10(bool bStart)` |

### Vftable `0x142e959d8` · subobject +0x0 · 13 slots

COL `0x143284500` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe2840` | `UIWeddingHallReservationPageCancel::`<br>`~UIWeddingHallReservationPageCancel` | yes |
| 1 | `0x140fe2540` | `UIWeddingHallReservationPageCancel::`<br>`vfunc_1` | yes |
| 2 | `0x140fe2620` | `UIWeddingHallReservationPageCancel::`<br>`vfunc_2` | yes |
| 3 | `0x140fe2390` | `UIWeddingHallReservationPage::vfunc_3` | yes |
| 4 | `0x140fe23b0` | `UIWeddingHallReservationPage::vfunc_4` | yes |
| 5 | `0x140fe2640` | `UIWeddingHallReservationPageCancel::`<br>`vfunc_5` | yes |
| 6 | `0x140fe2690` | `UIWeddingHallReservationPageCancel::`<br>`vfunc_6` | yes |
| 7 | `0x140fe23f0` | `UIWeddingHallReservationPage::vfunc_7` | yes |
| 8 | `0x140fe26d0` | `UIWeddingHallReservationPageCancel::`<br>`vfunc_8` | yes |
| 9 | `0x140fe2720` | `UIWeddingHallReservationPageCancel::`<br>`vfunc_9` | yes |
| 10 | `0x140fe2790` | `UIWeddingHallReservationPageCancel::`<br>`vfunc_10` | yes |
| 11 | `0x140fe2400` | `UIWeddingHallReservationPage::vfunc_11` | yes |
| 12 | `0x140fe2420` | `UIWeddingHallReservationPage::vfunc_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiweddinghallreservationdialog.cpp:67`

## UIWeddingHallReservationPageChange

**class** · size 0x30 (pin) · bases `UIWeddingHallReservationPage` (source) · vftable `0x142e95cb0` · source `src/ms2/client/ms2/uiweddinghallreservationpagechange.cpp:53` · status partial

TD `0x143a80888` · 1 RTTI vftables, 13 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingHallReservationPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingHallReservati`<br>`onPageChange` | `0x140fe28c0` | `virtual`<br>`~UIWeddingHallReservati`<br>`onPageChange()` |
| 1 | own | `vfunc_1` | `0x140fe28f0` | `virtual bool vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140fe29d0` | `virtual void vfunc_2(`<br>`)` |
| 5 | own | `vfunc_5` | `0x140fe29f0` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140fe2b30` | `virtual void vfunc_6(`<br>`)` |
| 8 | own | `vfunc_8` | `0x140fe2b70` | `virtual CString`<br>`vfunc_8()` |
| 9 | own | `vfunc_9` | `0x140fe2bc0` | `virtual CStringW`<br>`vfunc_9()` |
| 10 | own | `vfunc_10` | `0x140fe2c30` | `virtual CStringW`<br>`vfunc_10(bool bStart)` |

### Vftable `0x142e95cb0` · subobject +0x0 · 13 slots

COL `0x143284588` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe2ce0` | `UIWeddingHallReservationPageChange::`<br>`~UIWeddingHallReservationPageChange` | yes |
| 1 | `0x140fe28f0` | `UIWeddingHallReservationPageChange::`<br>`vfunc_1` | yes |
| 2 | `0x140fe29d0` | `UIWeddingHallReservationPageChange::`<br>`vfunc_2` | yes |
| 3 | `0x140fe2390` | `UIWeddingHallReservationPage::vfunc_3` | yes |
| 4 | `0x140fe23b0` | `UIWeddingHallReservationPage::vfunc_4` | yes |
| 5 | `0x140fe29f0` | `UIWeddingHallReservationPageChange::`<br>`vfunc_5` | yes |
| 6 | `0x140fe2b30` | `UIWeddingHallReservationPageChange::`<br>`vfunc_6` | yes |
| 7 | `0x140fe23f0` | `UIWeddingHallReservationPage::vfunc_7` | yes |
| 8 | `0x140fe2b70` | `UIWeddingHallReservationPageChange::`<br>`vfunc_8` | yes |
| 9 | `0x140fe2bc0` | `UIWeddingHallReservationPageChange::`<br>`vfunc_9` | yes |
| 10 | `0x140fe2c30` | `UIWeddingHallReservationPageChange::`<br>`vfunc_10` | yes |
| 11 | `0x140fe2400` | `UIWeddingHallReservationPage::vfunc_11` | yes |
| 12 | `0x140fe2420` | `UIWeddingHallReservationPage::vfunc_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiweddinghallreservationdialog.cpp:61`

## UIWeddingHallReservationPageConfirm

**class** · size 0x30 (pin) · bases `UIWeddingHallReservationPage` (source) · vftable `0x142e95fc8` · source `src/ms2/client/ms2/uiweddinghallreservationdialog.cpp:55` · status partial

TD `0x143a808c8` · 1 RTTI vftables, 13 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingHallReservationPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 8 | own | `vfunc_8` | - | `virtual CString vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual CStringW vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual CStringW vfunc_10(bool bStart)` |

### Vftable `0x142e95fc8` · subobject +0x0 · 13 slots

COL `0x143284610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe3360` | `UIWeddingHallReservationPageConfirm::`<br>`~UIWeddingHallReservationPageConfirm` | - |
| 1 | `0x140fe2db0` | `UIWeddingHallReservationPageConfirm::`<br>`vfunc_1` | - |
| 2 | `0x140fe2ff0` | `UIWeddingHallReservationPageConfirm::`<br>`vfunc_2` | - |
| 3 | `0x140fe2390` | `UIWeddingHallReservationPage::vfunc_3` | yes |
| 4 | `0x140fe23b0` | `UIWeddingHallReservationPage::vfunc_4` | yes |
| 5 | `0x140fe3010` | `UIWeddingHallReservationPageConfirm::`<br>`vfunc_5` | - |
| 6 | `0x140fe3040` | `UIWeddingHallReservationPageConfirm::`<br>`vfunc_6` | - |
| 7 | `0x140fe23f0` | `UIWeddingHallReservationPage::vfunc_7` | yes |
| 8 | `0x140fe31a0` | `UIWeddingHallReservationPageConfirm::`<br>`vfunc_8` | yes |
| 9 | `0x140fe31f0` | `UIWeddingHallReservationPageConfirm::`<br>`vfunc_9` | yes |
| 10 | `0x140fe3260` | `UIWeddingHallReservationPageConfirm::`<br>`vfunc_10` | yes |
| 11 | `0x140fe2400` | `UIWeddingHallReservationPage::vfunc_11` | yes |
| 12 | `0x140fe3320` | `UIWeddingHallReservationPageConfirm::`<br>`vfunc_12` | - |

*Other unit-local views:* `src/ms2/client/ms2/uiweddinghallreservationpageconfirm.cpp:60`

## UIWeddingHallReservationPageSchedule

**class** · size 0x50 (pin) · bases `UIWeddingHallReservationPage` (source) · vftable `0x142e963f0` · source `src/ms2/client/ms2/uiweddinghallreservationpageschedule.cpp:98` · status partial

TD `0x143a80908` · 1 RTTI vftables, 13 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingHallReservationPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CMsTime` | `m_date` | the shown day |
| +0x40 | `bool` | `m_bPrivate` |  |
| +0x48 | `__int64` | `m_nTime` | the chosen time (0: none) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingHallReservati`<br>`onPageSchedule` | `0x140fe3410` | `virtual`<br>`~UIWeddingHallReservati`<br>`onPageSchedule()` |
| 1 | own | `vfunc_1` | `0x140fe3440` | `virtual bool vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140fe3670` | `virtual void vfunc_2(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140fe3690` | `virtual bool vfunc_4(`<br>`__int64 a1, __int64`<br>`a2, int a3)` |
| 5 | own | `vfunc_5` | `0x140fe3950` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140fe3980` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140fe3a20` | `virtual void vfunc_7(`<br>`)` |
| 8 | own | `vfunc_8` | `0x140fe3a90` | `virtual CString`<br>`vfunc_8()` |
| 9 | own | `vfunc_9` | `0x140fe3ae0` | `virtual CStringW`<br>`vfunc_9()` |
| 10 | own | `vfunc_10` | `0x140fe3b50` | `virtual CStringW`<br>`vfunc_10(bool bStart)` |
| 12 | own | `vfunc_12` | `0x140fe3c10` | `virtual bool vfunc_12(`<br>`)` |

### Vftable `0x142e963f0` · subobject +0x0 · 13 slots

COL `0x143284698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe4500` | `UIWeddingHallReservationPageSchedule::`<br>`~UIWeddingHallReservationPageSchedule` | yes |
| 1 | `0x140fe3440` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_1` | yes |
| 2 | `0x140fe3670` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_2` | yes |
| 3 | `0x140fe2390` | `UIWeddingHallReservationPage::vfunc_3` | yes |
| 4 | `0x140fe3690` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_4` | yes |
| 5 | `0x140fe3950` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_5` | yes |
| 6 | `0x140fe3980` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_6` | yes |
| 7 | `0x140fe3a20` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_7` | yes |
| 8 | `0x140fe3a90` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_8` | yes |
| 9 | `0x140fe3ae0` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_9` | yes |
| 10 | `0x140fe3b50` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_10` | yes |
| 11 | `0x140fe2400` | `UIWeddingHallReservationPage::vfunc_11` | yes |
| 12 | `0x140fe3c10` | `UIWeddingHallReservationPageSchedule::`<br>`vfunc_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiweddinghallreservationdialog.cpp:48`

## UIWeddingHallReservationPageSelect

**class** · size 0x78 (pin) · bases `UIWeddingHallReservationPage` (source) · vftable `0x142e96710` · source `src/ms2/client/ms2/uiweddinghallreservationpageselect.cpp:49` · status partial

TD `0x143a80948` · 1 RTTI vftables, 13 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingHallReservationPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `ItemSlotBinder` | `m_binder` |  |
| +0x70 | `int` | `m_nSelectedSlot` |  |
| - | `int` | `m_pad_74` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingHallReservati`<br>`onPageSelect` | `0x140fe46e0` | `virtual`<br>`~UIWeddingHallReservati`<br>`onPageSelect()` |
| 1 | own | `vfunc_1` | `0x140fe4720` | `virtual bool vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140fe4b60` | `virtual void vfunc_2(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140fe4b90` | `virtual bool vfunc_4(`<br>`__int64 a1, __int64`<br>`a2, int a3)` |
| 5 | own | `vfunc_5` | `0x140fe4ca0` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140fe4cd0` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140fe4d70` | `virtual void vfunc_7(`<br>`)` |
| 8 | own | `vfunc_8` | `0x140fe4d90` | `virtual CString`<br>`vfunc_8()` |
| 9 | own | `vfunc_9` | `0x140fe4de0` | `virtual CStringW`<br>`vfunc_9()` |
| 10 | own | `vfunc_10` | `0x140fe4e50` | `virtual CStringW`<br>`vfunc_10(bool bStart)` |
| 11 | own | `vfunc_11` | `0x140fe4f10` | `virtual bool vfunc_11(`<br>`bool a1)` |
| 12 | own | `vfunc_12` | `0x140fe4f50` | `virtual bool vfunc_12(`<br>`)` |

### Vftable `0x142e96710` · subobject +0x0 · 13 slots

COL `0x143284720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe5600` | `UIWeddingHallReservationPageSelect::`<br>`~UIWeddingHallReservationPageSelect` | yes |
| 1 | `0x140fe4720` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_1` | yes |
| 2 | `0x140fe4b60` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_2` | yes |
| 3 | `0x140fe2390` | `UIWeddingHallReservationPage::vfunc_3` | yes |
| 4 | `0x140fe4b90` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_4` | yes |
| 5 | `0x140fe4ca0` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_5` | yes |
| 6 | `0x140fe4cd0` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_6` | yes |
| 7 | `0x140fe4d70` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_7` | yes |
| 8 | `0x140fe4d90` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_8` | yes |
| 9 | `0x140fe4de0` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_9` | yes |
| 10 | `0x140fe4e50` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_10` | yes |
| 11 | `0x140fe4f10` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_11` | yes |
| 12 | `0x140fe4f50` | `UIWeddingHallReservationPageSelect::`<br>`vfunc_12` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiweddinghallreservationdialog.cpp:41`

## UIWeddingInvitationDialog

**class** · size 0x190 (pin) · bases `UIDialog` (source) · vftable `0x142e96ae0` · source `src/ms2/client/ms2/uiweddinginvitationdialog.h:15` · status partial

RTTI `UIWeddingInvitationDialog` · TD `0x143a806e8` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiweddinginvitationdialog.h - UIWeddingInvitationDialog (RTTI .?AVUIWeddingInvitationDialog@@, 0x190 bytes, UIDialog,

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
| +0x178 | `std::vector<GuestPtr>` | `m_guests` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingInvitationDialog` | `0x140fe5810` | `virtual`<br>`~UIWeddingInvitationDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fe5860` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fe5a70` | `virtual void`<br>`OnLoadComplete()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x140fe5940` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x140fe58b0` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x140fe58e0` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142e96ae0` · subobject +0x0 · 84 slots

COL `0x1432847a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe6f40` | `UIWeddingInvitationDialog::`<br>`~UIWeddingInvitationDialog` | yes |
| 1 | `0x140fe5860` | `UIWeddingInvitationDialog::GetTypeName` | yes |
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
| 22 | `0x140fe5a70` | `UIWeddingInvitationDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fe5ce0` | `UIWeddingInvitationDialog::vfunc_28` | yes |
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
| 43 | `0x140fe5940` | `UIWeddingInvitationDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x140fe6f80` | `UIWeddingInvitationDialog::vfunc_48` | - |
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
| 65 | `0x140fe58b0` | `UIWeddingInvitationDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x140fe58e0` | `UIWeddingInvitationDialog::vfunc_67` | yes |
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

### Vftable `0x142e96d88` · subobject +0x18 · 1 slots

COL `0x143284848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2313`

## UIWeddingPage

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142e974d0` · source `src/ms2/client/ms2/uiweddingpage.h:18` · status partial

RTTI `UIWeddingPage` · TD `0x143a80ac8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // uiweddingpage.h - UIWeddingPage (RTTI .?AVUIWeddingPage@@, 0x30 bytes, CPtred) and its three pages: the tabs of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<AScript>` | `m_pScript` | the page movie clip<br>("m_currentPage") |
| +0x28 | `UIWeddingDialog*` | `m_28` | the owner |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWeddingPage` | `0x140fe98c0` | `virtual ~UIWeddingPage()` |
| 1 | own | `vfunc_1` | `0x140fe7440` | `virtual bool vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140fe75a0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140fe75d0` | `virtual bool vfunc_3(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 4 | own | `vfunc_4` | `0x140fe75f0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140fe7600` | `virtual void vfunc_5(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6()`<br>`= 0` |
| 7 | own | `vfunc_7` | - | `virtual CStringW vfunc_7(`<br>`) = 0` |

### Vftable `0x142e974d0` · subobject +0x0 · 8 slots

COL `0x1432848f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe98c0` | `UIWeddingPage::~UIWeddingPage` | yes |
| 1 | `0x140fe7440` | `UIWeddingPage::vfunc_1` | yes |
| 2 | `0x140fe75a0` | `UIWeddingPage::vfunc_2` | yes |
| 3 | `0x140fe75d0` | `UIWeddingPage::vfunc_3` | yes |
| 4 | `0x140fe75f0` | `UIWeddingPage::vfunc_4` | yes |
| 5 | `0x140fe7600` | `UIWeddingPage::vfunc_5` | yes |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## UIWeddingPageMessage

**class** · size 0x30 (pin) · bases `UIWeddingPage` (source) · vftable `0x142e97518` · source `src/ms2/client/ms2/uiweddingpage.h:41` · status partial

TD `0x143a80af0` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1()` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual CStringW vfunc_7()` |

### Vftable `0x142e97518` · subobject +0x0 · 8 slots

COL `0x143284970` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe9900` | `UIWeddingPageMessage::~UIWeddingPageMessage` | - |
| 1 | `0x140fe76d0` | `UIWeddingPageMessage::vfunc_1` | yes |
| 2 | `0x140fe75a0` | `UIWeddingPage::vfunc_2` | yes |
| 3 | `0x140fe79c0` | `UIWeddingPageMessage::vfunc_3` | yes |
| 4 | `0x140fe75f0` | `UIWeddingPage::vfunc_4` | yes |
| 5 | `0x140fe7600` | `UIWeddingPage::vfunc_5` | yes |
| 6 | `0x140fe7900` | `UIWeddingPageMessage::vfunc_6` | yes |
| 7 | `0x140fe7950` | `UIWeddingPageMessage::vfunc_7` | yes |

## UIWeddingPageMission

**class** · size 0x78 (pin) · bases `UIWeddingPage`, `UIQuestEventListener` (source) · vftable `0x142e975a8` · source `src/ms2/client/ms2/uiweddingpage.h:70` · status partial

TD `0x143a80b50` · 2 RTTI vftables, 21 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `UIQuestEventListener` | 48 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `ItemSlotBinder` | `m_binder` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3(const`<br>`char* szMethod, const`<br>`Scaleform::GFx::Value*`<br>`pArgs, unsigned int nArgs)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`Scaleform::GFx::Value*`<br>`pRetVal, ASData* pArgs)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual CStringW vfunc_7()` |
| 12 | own | `vfunc_o178_12` | `0x140fe8e20` | `virtual void vfunc_o178_12(`<br>`void* pQuest)` |

### Vftable `0x142e975a8` · subobject +0x0 · 8 slots

COL `0x143284a80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe9940` | `UIWeddingPageMission::~UIWeddingPageMission` | - |
| 1 | `0x140fe89f0` | `UIWeddingPageMission::vfunc_1` | yes |
| 2 | `0x140fe8a60` | `UIWeddingPageMission::vfunc_2` | yes |
| 3 | `0x140fe8b90` | `UIWeddingPageMission::vfunc_3` | yes |
| 4 | `0x140fe75f0` | `UIWeddingPage::vfunc_4` | yes |
| 5 | `0x140fe8c40` | `UIWeddingPageMission::vfunc_5` | yes |
| 6 | `0x140fe8ad0` | `UIWeddingPageMission::vfunc_6` | yes |
| 7 | `0x140fe8b20` | `UIWeddingPageMission::vfunc_7` | yes |

### Vftable `0x142e975f0` · subobject +0x30 · 13 slots

COL `0x143284b10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe9870` | `UIWeddingPageMission::~UIWeddingPageMission` | - |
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
| 12 | `0x140fe8e20` | `UIWeddingPageMission::vfunc_o178_12` | yes |

## UIWeddingPageSkill

**class** · size 0x30 (pin) · bases `UIWeddingPage` (source) · vftable `0x142e97560` · source `src/ms2/client/ms2/uiweddingpage.h:55` · status partial

TD `0x143a80b20` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `UIWeddingPage` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1()` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3(const char*`<br>`szMethod, const Scaleform::GFx::`<br>`Value* pArgs, unsigned int nArgs)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(Scaleform::GFx:`<br>`:Value* pRetVal, ASData* pArgs)` |
| 6 | own | `vfunc_6` | - | `virtual CString vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual CStringW vfunc_7()` |

### Vftable `0x142e97560` · subobject +0x0 · 8 slots

COL `0x1432849f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fe9980` | `UIWeddingPageSkill::~UIWeddingPageSkill` | - |
| 1 | `0x140fe7d70` | `UIWeddingPageSkill::vfunc_1` | yes |
| 2 | `0x140fe75a0` | `UIWeddingPage::vfunc_2` | yes |
| 3 | `0x140fe84b0` | `UIWeddingPageSkill::vfunc_3` | yes |
| 4 | `0x140fe75f0` | `UIWeddingPage::vfunc_4` | yes |
| 5 | `0x140fe8720` | `UIWeddingPageSkill::vfunc_5` | yes |
| 6 | `0x140fe83f0` | `UIWeddingPageSkill::vfunc_6` | yes |
| 7 | `0x140fe8440` | `UIWeddingPageSkill::vfunc_7` | yes |

## UIWhisperNotifyDialog

**class** · size 0x218 (pin) · bases `UIDialog`, `UIUGCEventListener` (source) · vftable `0x142ff0b10` · source `src/ms2/client/ms2/uiwhispernotifydialog.h:22` · status partial

RTTI `UIWhisperNotifyDialog` · TD `0x143a7ba40` · 3 RTTI vftables, 93 slots · flags: rtti-vftables

> // UIWhisperNotifyDialog ("WhisperNotifyDialog", UI type 0x4e5e, RTTI .?AVUIWhisperNotifyDialog@@, 0x218 bytes = UIDialog +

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
| +0x180 | `ATL::CAtlMap<unsigned`<br>`__int64, int>` | `m_whisperTimes` | sender id -> time |
| +0x1c8 | `ATL::CAtlMap<int,`<br>`int>` | `m_systemTimes` | system sender id -> time |
| +0x210 | `unsigned` | `m_nCooldown` | (client constant) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWhisperNotifyDialog` | `0x141b52f30` | `virtual`<br>`~UIWhisperNotifyDialog(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x141b518b0` | `virtual CString`<br>`GetTypeName()` |
| 1 | own | `vfunc_ugc_1` | `0x141b51b80` | `virtual void`<br>`vfunc_ugc_1(void*`<br>`pId, CString strPath)` |
| 2 | own | `vfunc_ugc_2` | `0x141b51cd0` | `virtual void`<br>`vfunc_ugc_2(void*`<br>`pId, CString strName)` |
| 13 | own | `vfunc_13` | `0x141b51b00` | `virtual int vfunc_13(`<br>`)` |
| 20 | own | `OnLoadInit` | `0x141b519d0` | `virtual void`<br>`OnLoadInit()` |
| 28 | own | `vfunc_28` | - | `virtual int vfunc_28(`<br>`const char* szMethod,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned int nArgs)` |
| 43 | own | `vfunc_43` | `0x141b51a90` | `virtual void vfunc_43(`<br>`)` |
| 65 | own | `vfunc_65` | `0x141b51900` | `virtual int vfunc_65(`<br>`)` |
| 67 | own | `vfunc_67` | `0x141b51960` | `virtual void vfunc_67(`<br>`)` |

### Vftable `0x142ff0b10` · subobject +0x0 · 84 slots

COL `0x1432cac48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b52f90` | `UIWhisperNotifyDialog::`<br>`~UIWhisperNotifyDialog` | yes |
| 1 | `0x141b518b0` | `UIWhisperNotifyDialog::GetTypeName` | yes |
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
| 13 | `0x141b51b00` | `UIWhisperNotifyDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x141b519d0` | `UIWhisperNotifyDialog::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141925130` | `UIDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b51b30` | `UIWhisperNotifyDialog::vfunc_28` | yes |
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
| 43 | `0x141b51a90` | `UIWhisperNotifyDialog::vfunc_43` | yes |
| 44 | `0x1422dc960` | `UISwfEntity::vfunc_44` | - |
| 45 | `0x14131e230` | `UIObject::vfunc_45` | yes |
| 46 | `0x1422dca40` | `UISwfEntity::vfunc_46` | - |
| 47 | `0x14131edb0` | `UIObject::vfunc_47` | yes |
| 48 | `0x141b532d0` | `UIWhisperNotifyDialog::vfunc_48` | - |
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
| 65 | `0x141b51900` | `UIWhisperNotifyDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141b51960` | `UIWhisperNotifyDialog::vfunc_67` | yes |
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

### Vftable `0x142ff0db8` · subobject +0x18 · 1 slots

COL `0x1432cacf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

### Vftable `0x142ff0dc8` · subobject +0x178 · 8 slots

COL `0x1432cad18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b52f84` | `UIWhisperNotifyDialog::`<br>`~UIWhisperNotifyDialog` | yes |
| 1 | `0x141b51b80` | `UIWhisperNotifyDialog::vfunc_ugc_1` | yes |
| 2 | `0x141b51cd0` | `UIWhisperNotifyDialog::vfunc_ugc_2` | yes |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:11502`, `src/ms2/client/ms2/uiservice.cpp:2094`

## UIWorldChampionRewardDialog

**class** · size 0x260 (pin) · bases `UIDialog` (source) · vftable `0x142e98608` · source `src/ms2/client/ms2/uiworldchampionrewarddialog.h:12` · status partial

TD `0x143a80d88` · 2 RTTI vftables, 85 slots · flags: offsets-incomplete, rtti-vftables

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
| +0x178 | `unsigned` | `m_season` |  |
| +0x180 | `CMsTime` | `m_start` |  |
| - | `CMsTime` | `m_end` |  |
| - | `unsigned char m_step, m_maxStep,`<br>`m_selected, m_page,` | `m_maxPage` |  |
| +0x1a8 | `int` | `m_field` |  |
| +0x1b0 | `std::vector<unsigned int>` | `m_rewardVector` |  |
| - | `std::vector<MS2Ptr<`<br>`ASMovieClip>>` | `m_stepSlotVecotr` |  |
| - | `std::vector<MS2Ptr<ASButton>`<br>`>` | `m_stepSlotButtonVecotr` |  |
| - | `MS2Ptr<ASButton> m_prev,`<br>`m_next,` | `m_move` |  |
| +0x228 | `MS2Ptr<Unk_WcTitle>` | `m_title` |  |
| - | `MS2Ptr<ASMovieClip>` | `m_area` |  |
| +0x248 | `std::vector<MS2Ptr<`<br>`ASItemSlot>>` | `m_items` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWorldChampionRewardDialog` | - | `virtual`<br>`~UIWorldChampionRewardDialog(`<br>`)` |
| 1 | own | `GetTypeName` | - | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnLoadComplete` | - | `virtual void`<br>`OnLoadComplete()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |

### Vftable `0x142e98608` · subobject +0x0 · 84 slots

COL `0x143284bb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fed4b0` | `UIWorldChampionRewardDialog::`<br>`~UIWorldChampionRewardDialog` | yes |
| 1 | `0x140fea0f0` | `UIWorldChampionRewardDialog::GetTypeName` | yes |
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
| 22 | `0x140fea140` | `UIWorldChampionRewardDialog::`<br>`OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140feb0d0` | `UIWorldChampionRewardDialog::vfunc_26` | yes |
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
| 48 | `0x140fed4f0` | `UIWorldChampionRewardDialog::vfunc_48` | - |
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

### Vftable `0x142e988b0` · subobject +0x18 · 1 slots

COL `0x143284c58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141925a00` | `UIDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2288`

## UIWorldMapDialog

**class** · size 0x280 (pin) · bases `UIDialog` (source) · vftable `0x142ff3368` · source `src/ms2/client/ms2/uiworldmapdialog.h:34` · status partial

RTTI `UIWorldMapDialog` · TD `0x143a68208` · 2 RTTI vftables, 85 slots · flags: assumed-names, rtti-vftables

> // uiworldmapdialog.h - UIWorldMapDialog (RTTI .?AVUIWorldMapDialog@@, 0x280 bytes, UI id 0x4e42, swf "WorldMapDialog"):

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
| +0x178 | `int` | `m_nWorld` | the selected world |
| +0x17c | `int` | `m_nField` | the field the map is<br>centred on |
| +0x180 | `MS2Ptr<UIWorldMap::`<br>`MapTile>` | `m_spTile` | the current tile |
| +0x190 | `int` | `m_190` | the taxi target field<br>("OnTaxi") |
| +0x194 | `int` | `m_194` |  |
| +0x198 | `int` | `m_198` | the portal target field<br>("OnPortal") |
| +0x19c | `int` | `m_nMode` | the radio button mode<br>("setInitalRadioBtn") |
| +0x1a0 | `std::set<unsigned`<br>`int>` | `m_1a0` |  |
| +0x1b0 | `std::list<MS2Ptr<`<br>`UIWorldMap::MapTile>`<br>`>` | `m_tiles` | the tiles queued for<br>the movie |
| +0x1c0 | `int` | `m_1c0` |  |
| +0x1c4 | `int` | `m_1c4` |  |
| +0x1c8 | `int` | `m_1c8` | the pending field to<br>select |
| +0x1d0 | `CStringW` | `m_strSearch` | the pending search text |
| +0x1d8 | `UIWorldMap::`<br>`DisplaySetting` | `m_display` |  |
| +0x208 | `int` | `m_islandIndex[2]` | "getCachedIslandIndex" |
| +0x210 | `int` | `m_210` | the field mission mode |
| +0x214 | `int` | `m_214` | the mission attack mode<br>("missionAttack") |
| +0x218 | `int` | `m_218` | the sky fortress mode |
| +0x220 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_npcIds` | WorldmapSpecialFunctionNpcID |
| +0x240 | `ATL::CAtlArray<`<br>`CString>` | `m_npcFrames` | WorldmapSpecialFunctionNpcFrame |
| +0x260 | `ATL::CAtlArray<`<br>`CString>` | `m_npcTooltips` | WorldmapSpecialFunctionNpcTooltip |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWorldMapDialog` | `0x141b54250` | `virtual`<br>`~UIWorldMapDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141b54350` | `virtual CString`<br>`GetTypeName()` |
| 13 | own | `vfunc_13` | `0x141b54650` | `virtual int`<br>`vfunc_13()` |
| 22 | own | `OnLoadComplete` | `0x141b54920` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141b55300` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 53 | own | `vfunc_53` | `0x141b55120` | `virtual int`<br>`vfunc_53(void*`<br>`pCfg)` |
| 54 | own | `vfunc_54` | `0x141b551c0` | `virtual int`<br>`vfunc_54(void*`<br>`pCfg)` |
| 65 | own | `vfunc_65` | `0x141b543a0` | `virtual int`<br>`vfunc_65()` |
| 67 | own | `vfunc_67` | `0x141b54430` | `virtual void`<br>`vfunc_67()` |
| 72 | own | `vfunc_72` | `0x141b54620` | `virtual void`<br>`vfunc_72()` |
| 79 | own | `vfunc_79` | `0x141b54d50` | `virtual void`<br>`vfunc_79(void*`<br>`p)` |
| 80 | own | `vfunc_80` | `0x141b54f00` | `virtual void`<br>`vfunc_80(void*`<br>`p)` |
| 0 | IMessageListener | `OnMessage` | `0x141b56a20` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142ff3368` · subobject +0x0 · 84 slots

COL `0x1432cad40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b69030` | `UIWorldMapDialog::~UIWorldMapDialog` | yes |
| 1 | `0x141b54350` | `UIWorldMapDialog::GetTypeName` | yes |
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
| 13 | `0x141b54650` | `UIWorldMapDialog::vfunc_13` | yes |
| 14 | `0x1422dc510` | `UISwfEntity::vfunc_14` | - |
| 15 | `0x1422dc520` | `UISwfEntity::vfunc_15` | - |
| 16 | `0x1422dc530` | `UISwfEntity::vfunc_16` | - |
| 17 | `0x1419254f0` | `UIDialog::vfunc_17` | yes |
| 18 | `0x141925330` | `UIDialog::vfunc_18` | yes |
| 19 | `0x1422dc580` | `UISwfEntity::vfunc_19` | - |
| 20 | `0x14131eae0` | `UIObject::OnLoadInit` | yes |
| 21 | `0x1422dc620` | `UISwfEntity::vfunc_21` | - |
| 22 | `0x141b54920` | `UIWorldMapDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x141925250` | `UIDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x141b55300` | `UIWorldMapDialog::vfunc_28` | yes |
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
| 48 | `0x141b69530` | `UIWorldMapDialog::vfunc_48` | - |
| 49 | `0x14131edf0` | `UIObject::vfunc_49` | yes |
| 50 | `0x14131ee10` | `UIObject::vfunc_50` | yes |
| 51 | `0x14131eee0` | `UIObject::vfunc_51` | yes |
| 52 | `0x141923530` | `UIDialog::vfunc_52` | yes |
| 53 | `0x141b55120` | `UIWorldMapDialog::vfunc_53` | yes |
| 54 | `0x141b551c0` | `UIWorldMapDialog::vfunc_54` | yes |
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
| 65 | `0x141b543a0` | `UIWorldMapDialog::vfunc_65` | yes |
| 66 | `0x141924cb0` | `UIDialog::vfunc_66` | yes |
| 67 | `0x141b54430` | `UIWorldMapDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x141925020` | `UIDialog::vfunc_71` | yes |
| 72 | `0x141b54620` | `UIWorldMapDialog::vfunc_72` | yes |
| 73 | `0x141925040` | `UIDialog::vfunc_73` | yes |
| 74 | `0x141925100` | `UIDialog::vfunc_74` | yes |
| 75 | `0x141925120` | `UIDialog::vfunc_75` | yes |
| 76 | `0x141925670` | `UIDialog::vfunc_76` | yes |
| 77 | `0x141925690` | `UIDialog::vfunc_77` | yes |
| 78 | `0x141925720` | `UIDialog::vfunc_78` | yes |
| 79 | `0x141b54d50` | `UIWorldMapDialog::vfunc_79` | yes |
| 80 | `0x141b54f00` | `UIWorldMapDialog::vfunc_80` | yes |
| 81 | `0x141925be0` | `UIDialog::vfunc_81` | yes |
| 82 | `0x141925bf0` | `UIDialog::vfunc_82` | yes |
| 83 | `0x141925dc0` | `UIDialog::vfunc_83` | yes |

### Vftable `0x142ff3610` · subobject +0x18 · 1 slots

COL `0x1432cade0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b56a20` | `UIWorldMapDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:487`, `src/ms2/client/ms2/questmanager_2.cpp:287`, `src/ms2/client/ms2/uiservice.cpp:2084`

## UIWriteMusicDialog

**class** · size 0x270 (pin) · bases `UIDialog` (source) · vftable `0x142e9ad30` · source `src/ms2/client/ms2/uiwritemusicdialog.h:54` · status partial

RTTI `UIWriteMusicDialog` · TD `0x143a75668` · 2 RTTI vftables, 85 slots · flags: rtti-vftables

> // uiwritemusicdialog.h - UIWriteMusicDialog (RTTI .?AVUIWriteMusicDialog@@, 0x270 bytes: UIDialog + the score editor),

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
| +0x178 | `bool` | `m_bPlaying` |  |
| +0x17c | `unsigned` | `m_nEndTick` |  |
| +0x180 | `int` | `m_nStartTick` |  |
| +0x184 | `int` | `m_nRemoveTab` | the tab asked to be<br>removed (-1) |
| +0x188 | `MS2Ptr<CItem>` | `m_spItem` | the score item |
| +0x198 | `MS2Ptr<ASTextField>` | `m_spTimer` | "m_playingMusic.m_timer" |
| +0x1a8 | `MS2Ptr<ASTextField>` | `m_spTotalTimer` | "m_playingMusic.m_totalTimer" |
| +0x1b8 | `MS2Ptr<Unk_WmSlider>` | `m_spPlayBar` | "m_playBar" |
| +0x1c8 | `MS2Ptr<ASButtonBar>` | `m_spTabs` | "m_tabMusic" |
| +0x1d8 | `MS2Ptr<ASMovieClip>` | `m_spPlayLine` | "m_playLine" |
| +0x1e8 | `int` | `m_nMode` | 0 none, 1 write, 2 view |
| +0x1f0 | `CStringW` | `m_strTimerFormat` |  |
| +0x1f8 | `CString` | `m_strPlayMml` | the MML being previewed |
| +0x200 | `CString` | `m_strText` | the viewed score's MML |
| +0x208 | `Unk_WmScore` | `m_score` |  |
| +0x230 | `std::map<unsigned`<br>`__int64, CString>` | `m_texts` | score item uid -> MML |
| +0x240 | `int` | `m_nPage` | the piano roll page |
| +0x248 | `PageNotes` | `m_pages` |  |
| +0x258 | `std::vector<MS2Ptr<`<br>`ASUIComponent> >` | `m_notes` | the note clips of the<br>page |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UIWriteMusicDialog` | `0x140fedbb0` | `virtual`<br>`~UIWriteMusicDialog(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140fedd90` | `virtual CString`<br>`GetTypeName()` |
| 22 | own | `OnLoadComplete` | `0x140fedde0` | `virtual void`<br>`OnLoadComplete(`<br>`)` |
| 26 | own | `vfunc_26` | `0x140fee700` | `virtual void`<br>`vfunc_26()` |
| 28 | own | `vfunc_28` | `0x140fee900` | `virtual int`<br>`vfunc_28(const`<br>`char* szMethod,`<br>`const Scaleform:`<br>`:GFx::Value*`<br>`pArgs, unsigned`<br>`int nArgs)` |
| 67 | own | `vfunc_67` | `0x140fee720` | `virtual void`<br>`vfunc_67()` |
| 71 | own | `vfunc_71` | `0x140fef5d0` | `virtual int`<br>`vfunc_71()` |
| 72 | own | `vfunc_72` | `0x140fef6c0` | `virtual void`<br>`vfunc_72()` |
| 0 | IMessageListener | `OnMessage` | `0x140fef2f0` | `virtual int`<br>`OnMessage(`<br>`UISwfEntity*`<br>`pSender, UIMsg*`<br>`pMsg)` |

### Vftable `0x142e9ad30` · subobject +0x0 · 84 slots

COL `0x143284e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141001a40` | `UIWriteMusicDialog::~UIWriteMusicDialog` | yes |
| 1 | `0x140fedd90` | `UIWriteMusicDialog::GetTypeName` | yes |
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
| 22 | `0x140fedde0` | `UIWriteMusicDialog::OnLoadComplete` | yes |
| 23 | `0x1422dc680` | `UISwfEntity::vfunc_23` | - |
| 24 | `0x1422dc6a0` | `UISwfEntity::vfunc_24` | - |
| 25 | `0x1422dc6c0` | `UISwfEntity::vfunc_25` | - |
| 26 | `0x140fee700` | `UIWriteMusicDialog::vfunc_26` | yes |
| 27 | `0x1419252f0` | `UIDialog::vfunc_27` | yes |
| 28 | `0x140fee900` | `UIWriteMusicDialog::vfunc_28` | yes |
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
| 48 | `0x141001c20` | `UIWriteMusicDialog::vfunc_48` | - |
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
| 67 | `0x140fee720` | `UIWriteMusicDialog::vfunc_67` | yes |
| 68 | `0x141924df0` | `UIDialog::vfunc_68` | yes |
| 69 | `0x141924fa0` | `UIDialog::vfunc_69` | yes |
| 70 | `0x141924fe0` | `UIDialog::vfunc_70` | yes |
| 71 | `0x140fef5d0` | `UIWriteMusicDialog::vfunc_71` | yes |
| 72 | `0x140fef6c0` | `UIWriteMusicDialog::vfunc_72` | yes |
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

### Vftable `0x142e9afd8` · subobject +0x18 · 1 slots

COL `0x143284ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140fef2f0` | `UIWriteMusicDialog::OnMessage` | yes |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:2192`, `src/ms2/placeholder/uiwritemusicdialog.h:13`

## Unk_140166420

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/addresstable.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/commoneffectdummy.cpp:16`, `src/ms2/client/ms2/commonresource.cpp:38`, `src/ms2/client/ms2/effectskipmgr.cpp:61`, `src/ms2/client/ms2/emotiondata.cpp:31`, `src/ms2/client/ms2/fielddatacli.cpp:56`, `src/ms2/client/ms2/magicdata.cpp:127`, `src/ms2/client/ms2/pceffectdummy.cpp:27`, `src/ms2/client/ms2/questtable.cpp:27`, `src/ms2/client/ms2/rewardpreviewitem.cpp:44`, `src/ms2/client/ms2/serverlisttable.cpp:35`, `src/ms2/client/ms2/skilltieroptionmanager.cpp:31`, `src/ms2/client/ms2/smartpushtable.cpp:42`

## Unk_1401b4ec0

**class** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/homeblockmanager.cpp:23` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/aidebugdialog.cpp:27`, `src/ms2/client/ms2/emotiondata.cpp:26`, `src/ms2/client/ms2/inventory.cpp:270`, `src/ms2/client/ms2/jobsystemcli.cpp:22`, `src/ms2/client/ms2/logdialog.cpp:212`, `src/ms2/client/ms2/magicdata.cpp:144`, `src/ms2/client/ms2/meratmarketman.cpp:157`, `src/ms2/client/ms2/mesomarketproductcli.cpp:23`, `src/ms2/client/ms2/messageboxqueue.cpp:21`, `src/ms2/client/ms2/midimessage.cpp:49`, `src/ms2/client/ms2/mypc.cpp:2431`, `src/ms2/client/ms2/npcdatacli.cpp:48`

## Unk_1401cd100

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_3.h:75` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/addresstable.cpp:65`, `src/ms2/client/ms2/decoeditservice_statics.h:7`, `src/ms2/client/ms2/equipmodel.cpp:1473`, `src/ms2/client/ms2/gameoption.cpp:103`, `src/ms2/client/ms2/gameoptionstruct.cpp:84`, `src/ms2/client/ms2/rpgcameramode.cpp:30`, `src/ms2/client/ms2/scenestatemulti.cpp:66`, `src/ms2/client/ms2/soundservice.cpp:178`, `src/ms2/client/ms2/uicameraeditdialog.cpp:104`, `src/ms2/client/ms2/uifittingdolldialog.cpp:43`, `src/ms2/client/ms2/worldservice_1.cpp:286`, `src/ms2/unnamed/unit_140107420_globalheaderstatics.cpp:47`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

