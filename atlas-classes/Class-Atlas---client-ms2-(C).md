# Client gameplay (src/ms2/client/ms2) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 98 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CClientPlatformBase

**class** · size 0x10 (pin) · bases `IClientPlatform` (source) · vftable `0x142e10280` · source `src/ms2/client/ms2/ms2clientplatformbase.h:206` · status partial

RTTI `CClientPlatformBase` · TD `0x143a72f90` · 1 RTTI vftables, 79 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IClientPlatform` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `bool` | `m_bAnalyticsOn` | InitializeNexonAnalytics succeeded |
| +0x09 | `bool` | `m_bAnalyticsLoaded` | the analytics module initialised |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | - | `virtual const char*`<br>`vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(`<br>`)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(`<br>`)` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10(`<br>`)` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(`<br>`)` |
| 12 | own | `vfunc_12` | - | `virtual int vfunc_12(`<br>`)` |
| 13 | own | `vfunc_13` | - | `virtual CStringA`<br>`vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(`<br>`)` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16(`<br>`)` |
| 17 | own | `vfunc_17` | - | `virtual int vfunc_17(`<br>`)` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18(`<br>`void* a1)` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(`<br>`int a1, void* a2, void*`<br>`a3)` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20(`<br>`int a1, int a2)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(`<br>`void* a1)` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(`<br>`int nCode, const char*`<br>`pszFormat, ...)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(`<br>`int nCode, const char*`<br>`pszFormat, ...)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(`<br>`void* a1)` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26(`<br>`void* a1)` |
| 27 | own | `vfunc_27` | - | `virtual int vfunc_27(`<br>`)` |
| 28 | own | `vfunc_28` | - | `virtual void*`<br>`vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29(`<br>`)` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30(`<br>`)` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31(`<br>`CStringA a1, int a2,`<br>`int a3)` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(`<br>`void* a1)` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33(`<br>`__int64 a1)` |
| 34 | own | `vfunc_34` | - | `virtual int vfunc_34(`<br>`void* a1)` |
| 35 | own | `vfunc_35` | - | `virtual int vfunc_35(`<br>`void* a1)` |
| 36 | own | `vfunc_36` | - | `virtual int vfunc_36(`<br>`)` |
| 37 | own | `vfunc_37` | - | `virtual int vfunc_37(`<br>`void* a1)` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38(`<br>`void* a1)` |
| 39 | own | `vfunc_39` | - | `virtual bool vfunc_39(`<br>`__int64 a1, int a2)` |
| 40 | own | `vfunc_40` | - | `virtual bool vfunc_40(`<br>`__int64 a1)` |
| 41 | own | `vfunc_41` | - | `virtual bool vfunc_41(`<br>`__int64 a1)` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42(`<br>`void* a1)` |
| 43 | own | `vfunc_43` | - | `virtual bool vfunc_43(`<br>`int a1, bool a2, int`<br>`a3)` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44(`<br>`)` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`)` |
| 46 | own | `vfunc_46` | - | `virtual int vfunc_46(`<br>`)` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47(`<br>`CStringA a1, CStringA`<br>`a2)` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48(`<br>`MS2Ptr<`<br>`CUserReportData>`<br>`spReport)` |
| 49 | own | `vfunc_49` | - | `virtual int vfunc_49(`<br>`)` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50(`<br>`)` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51(`<br>`)` |
| 52 | own | `vfunc_52` | - | `virtual int vfunc_52(`<br>`void* a1, int a2)` |
| 53 | own | `vfunc_53` | - | `virtual int vfunc_53(`<br>`void* a1, int a2)` |
| 54 | own | `vfunc_54` | - | `virtual int vfunc_54(`<br>`CStringW a1, CStringW`<br>`a2, int a3, CStringW`<br>`a4)` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55(`<br>`float a1)` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56(`<br>`int a1)` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57(`<br>`void* a1)` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58(`<br>`int a1, int a2)` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(`<br>`int a1)` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60(`<br>`int a1)` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61(`<br>`)` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62(`<br>`)` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63(`<br>`bool a1, int a2, int`<br>`a3)` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64(`<br>`int a1)` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65(`<br>`int a1)` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66(`<br>`)` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67(`<br>`)` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68(`<br>`)` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69(`<br>`)` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70(`<br>`)` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71(`<br>`void* a1)` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72(`<br>`)` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73(`<br>`int a1)` |
| 74 | own | `vfunc_74` | - | `virtual int vfunc_74(`<br>`)` |
| 75 | own | `vfunc_75` | - | `virtual CStringA`<br>`vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual CStringA`<br>`vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual CStringA`<br>`vfunc_77()` |
| 78 | own | `~CClientPlatformBase` | `0x140c755c0` | `virtual`<br>`~CClientPlatformBase(`<br>`)` |

### Vftable `0x142e10280` · subobject +0x0 · 79 slots

COL `0x143269f18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c75600` | `CClientPlatformBase::vfunc_0` | yes |
| 1 | `0x140c75610` | `CClientPlatformBase::vfunc_1` | yes |
| 2 | `0x140c75630` | `CClientPlatformBase::vfunc_2` | yes |
| 3 | `0x140c75640` | `CClientPlatformBase::vfunc_3` | yes |
| 4 | `0x140c75680` | `CClientPlatformBase::vfunc_4` | yes |
| 5 | `0x140c756a0` | `CClientPlatformBase::vfunc_5` | yes |
| 6 | `0x140c756b0` | `CClientPlatformBase::vfunc_6` | yes |
| 7 | `0x140c756c0` | `CClientPlatformBase::vfunc_7` | yes |
| 8 | `0x140c756d0` | `CClientPlatformBase::vfunc_8` | yes |
| 9 | `0x140c756e0` | `CClientPlatformBase::vfunc_9` | yes |
| 10 | `0x140c756f0` | `CClientPlatformBase::vfunc_10` | yes |
| 11 | `0x140c75700` | `CClientPlatformBase::vfunc_11` | yes |
| 12 | `0x140c75710` | `CClientPlatformBase::vfunc_12` | yes |
| 13 | `0x140c75730` | `CClientPlatformBase::vfunc_13` | yes |
| 14 | `0x140c75780` | `CClientPlatformBase::vfunc_14` | yes |
| 15 | `0x140c75790` | `CClientPlatformBase::vfunc_15` | yes |
| 16 | `0x140c757a0` | `CClientPlatformBase::vfunc_16` | yes |
| 17 | `0x140c757d0` | `CClientPlatformBase::vfunc_17` | yes |
| 18 | `0x140c757f0` | `CClientPlatformBase::vfunc_18` | yes |
| 19 | `0x140c75810` | `CClientPlatformBase::vfunc_19` | yes |
| 20 | `0x140c75830` | `CClientPlatformBase::vfunc_20` | yes |
| 21 | `0x140c75850` | `CClientPlatformBase::vfunc_21` | yes |
| 22 | `0x140c75870` | `CClientPlatformBase::vfunc_22` | yes |
| 23 | `0x140c75940` | `CClientPlatformBase::vfunc_23` | yes |
| 24 | `0x140c75a10` | `CClientPlatformBase::vfunc_24` | yes |
| 25 | `0x140c75a20` | `CClientPlatformBase::vfunc_25` | yes |
| 26 | `0x140c757b0` | `CClientPlatformBase::vfunc_26` | yes |
| 27 | `0x140c75a40` | `CClientPlatformBase::vfunc_27` | yes |
| 28 | `0x140c75a60` | `CClientPlatformBase::vfunc_28` | yes |
| 29 | `0x140c75a80` | `CClientPlatformBase::vfunc_29` | yes |
| 30 | `0x140c75aa0` | `CClientPlatformBase::vfunc_30` | yes |
| 31 | `0x140c75ab0` | `CClientPlatformBase::vfunc_31` | yes |
| 32 | `0x140c75b20` | `CClientPlatformBase::vfunc_32` | yes |
| 33 | `0x140c75b40` | `CClientPlatformBase::vfunc_33` | yes |
| 34 | `0x140c75b60` | `CClientPlatformBase::vfunc_34` | yes |
| 35 | `0x140c75b80` | `CClientPlatformBase::vfunc_35` | yes |
| 36 | `0x140c75ba0` | `CClientPlatformBase::vfunc_36` | yes |
| 37 | `0x140c75bb0` | `CClientPlatformBase::vfunc_37` | yes |
| 38 | `0x140c75bd0` | `CClientPlatformBase::vfunc_38` | yes |
| 39 | `0x140c75c30` | `CClientPlatformBase::vfunc_39` | yes |
| 40 | `0x140c75bf0` | `CClientPlatformBase::vfunc_40` | yes |
| 41 | `0x140c75c80` | `CClientPlatformBase::vfunc_41` | yes |
| 42 | `0x140c75cf0` | `CClientPlatformBase::vfunc_42` | yes |
| 43 | `0x140c75d10` | `CClientPlatformBase::vfunc_43` | yes |
| 44 | `0x140c75d30` | `CClientPlatformBase::vfunc_44` | yes |
| 45 | `0x140c75d60` | `CClientPlatformBase::vfunc_45` | yes |
| 46 | `0x140c75d90` | `CClientPlatformBase::vfunc_46` | yes |
| 47 | `0x140c75db0` | `CClientPlatformBase::vfunc_47` | yes |
| 48 | `0x140c75e70` | `CClientPlatformBase::vfunc_48` | yes |
| 49 | `0x140c76440` | `CClientPlatformBase::vfunc_49` | yes |
| 50 | `0x140c76450` | `CClientPlatformBase::vfunc_50` | yes |
| 51 | `0x140c76460` | `CClientPlatformBase::vfunc_51` | yes |
| 52 | `0x140c76470` | `CClientPlatformBase::vfunc_52` | yes |
| 53 | `0x140c76490` | `CClientPlatformBase::vfunc_53` | yes |
| 54 | `0x140c764b0` | `CClientPlatformBase::vfunc_54` | yes |
| 55 | `0x140c76500` | `CClientPlatformBase::vfunc_55` | yes |
| 56 | `0x140c76520` | `CClientPlatformBase::vfunc_56` | yes |
| 57 | `0x140c76530` | `CClientPlatformBase::vfunc_57` | yes |
| 58 | `0x140c76560` | `CClientPlatformBase::vfunc_58` | yes |
| 59 | `0x140c76550` | `CClientPlatformBase::vfunc_59` | yes |
| 60 | `0x140c76580` | `CClientPlatformBase::vfunc_60` | yes |
| 61 | `0x140c76590` | `CClientPlatformBase::vfunc_61` | yes |
| 62 | `0x140c765a0` | `CClientPlatformBase::vfunc_62` | yes |
| 63 | `0x140c765b0` | `CClientPlatformBase::vfunc_63` | yes |
| 64 | `0x140c765d0` | `CClientPlatformBase::vfunc_64` | yes |
| 65 | `0x140c76640` | `CClientPlatformBase::vfunc_65` | yes |
| 66 | `0x140c77720` | `CClientPlatformBase::vfunc_66` | yes |
| 67 | `0x140c76650` | `CClientPlatformBase::vfunc_67` | yes |
| 68 | `0x140c76710` | `CClientPlatformBase::vfunc_68` | yes |
| 69 | `0x140c76a60` | `CClientPlatformBase::vfunc_69` | yes |
| 70 | `0x140c76ac0` | `CClientPlatformBase::vfunc_70` | yes |
| 71 | `0x140c76b30` | `CClientPlatformBase::vfunc_71` | yes |
| 72 | `0x140c76b50` | `CClientPlatformBase::vfunc_72` | yes |
| 73 | `0x140c77730` | `CClientPlatformBase::vfunc_73` | yes |
| 74 | `0x140c76b80` | `CClientPlatformBase::vfunc_74` | yes |
| 75 | `0x140c76b90` | `CClientPlatformBase::vfunc_75` | yes |
| 76 | `0x140c76be0` | `CClientPlatformBase::vfunc_76` | yes |
| 77 | `0x140c76c30` | `CClientPlatformBase::vfunc_77` | yes |
| 78 | `0x140c77380` | `CClientPlatformBase::~CClientPlatformBase` | yes |

Vftable symbol(s): `??_7CClientPlatformBase@@6B@`

## CClientPlatformNexonKorea

**class** · size 0x38 (pin) · bases `CClientPlatformBase`, `TSingleton<CClientPlatformNexonKorea>` (source) · vftable `0x142e10aa0` (base subobject) · source `src/ms2/client/ms2/ms2clientplatformnexonkorea.h:14` · status full

RTTI `CClientPlatformNexonKorea` · TD `0x143a72fc0` · 2 RTTI vftables, 80 slots · 79 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CClientPlatformBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `IClientPlatform` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `TSingleton<class`<br>`CClientPlatformNexonKorea>` | 16 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::vector<CStringA>` | `m_strings` | service ids by vfunc_74<br>index |
| +0x30 | `int` | `m_30` | set by vfunc_18 |
| +0x34 | `int` | `m_34` | tick of the last countdown<br>check |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CClientPlatformNexonKorea` | `0x140c77bf0` | `virtual`<br>`~CClientPlatformNexonKorea(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(`<br>`) override` |
| 3 | own | `vfunc_3` | - | `virtual const char*`<br>`vfunc_3() override` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(`<br>`) override` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`) override` |
| 12 | own | `vfunc_12` | - | `virtual int vfunc_12(`<br>`) override` |
| 13 | own | `vfunc_13` | - | `virtual CStringA`<br>`vfunc_13() override` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14(`<br>`) override` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(`<br>`) override` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16(`<br>`) override` |
| 17 | own | `vfunc_17` | - | `virtual int vfunc_17(`<br>`) override` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18(`<br>`void* a1) override` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(`<br>`int a1, void* a2, void*`<br>`a3) override` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20(`<br>`int a1, int a2)`<br>`override` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26(`<br>`void* a1) override` |
| 28 | own | `vfunc_28` | - | `virtual void*`<br>`vfunc_28() override` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29(`<br>`) override` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30(`<br>`) override` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(`<br>`void* a1) override` |
| 74 | own | `vfunc_74` | - | `virtual int vfunc_74(`<br>`) override` |
| 75 | own | `vfunc_75` | - | `virtual CStringA`<br>`vfunc_75() override` |
| 76 | own | `vfunc_76` | - | `virtual CStringA`<br>`vfunc_76() override` |
| 77 | own | `vfunc_77` | - | `virtual CStringA`<br>`vfunc_77() override` |

### Vftable `0x142e10aa0` · subobject +0x0 · 79 slots

COL `0x143269f98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c75600` | `CClientPlatformBase::vfunc_0` | yes |
| 1 | `0x140c78cb0` | `CClientPlatformNexonKorea::vfunc_1` | yes |
| 2 | `0x140c75630` | `CClientPlatformBase::vfunc_2` | yes |
| 3 | `0x140c77c50` | `CClientPlatformNexonKorea::vfunc_3` | yes |
| 4 | `0x140c77c70` | `CClientPlatformNexonKorea::vfunc_4` | yes |
| 5 | `0x140c756a0` | `CClientPlatformBase::vfunc_5` | yes |
| 6 | `0x140c77e80` | `CClientPlatformNexonKorea::vfunc_6` | yes |
| 7 | `0x140c756c0` | `CClientPlatformBase::vfunc_7` | yes |
| 8 | `0x140c756d0` | `CClientPlatformBase::vfunc_8` | yes |
| 9 | `0x140c756e0` | `CClientPlatformBase::vfunc_9` | yes |
| 10 | `0x140c756f0` | `CClientPlatformBase::vfunc_10` | yes |
| 11 | `0x140c75700` | `CClientPlatformBase::vfunc_11` | yes |
| 12 | `0x140c780e0` | `CClientPlatformNexonKorea::vfunc_12` | yes |
| 13 | `0x140c78100` | `CClientPlatformNexonKorea::vfunc_13` | yes |
| 14 | `0x140c78150` | `CClientPlatformNexonKorea::vfunc_14` | yes |
| 15 | `0x140c78180` | `CClientPlatformNexonKorea::vfunc_15` | yes |
| 16 | `0x140c781b0` | `CClientPlatformNexonKorea::vfunc_16` | yes |
| 17 | `0x140c78780` | `CClientPlatformNexonKorea::vfunc_17` | yes |
| 18 | `0x140c78940` | `CClientPlatformNexonKorea::vfunc_18` | yes |
| 19 | `0x140c78a00` | `CClientPlatformNexonKorea::vfunc_19` | yes |
| 20 | `0x140c78a50` | `CClientPlatformNexonKorea::vfunc_20` | yes |
| 21 | `0x140c75850` | `CClientPlatformBase::vfunc_21` | yes |
| 22 | `0x140c75870` | `CClientPlatformBase::vfunc_22` | yes |
| 23 | `0x140c75940` | `CClientPlatformBase::vfunc_23` | yes |
| 24 | `0x140c75a10` | `CClientPlatformBase::vfunc_24` | yes |
| 25 | `0x140c75a20` | `CClientPlatformBase::vfunc_25` | yes |
| 26 | `0x140c78260` | `CClientPlatformNexonKorea::vfunc_26` | yes |
| 27 | `0x140c75a40` | `CClientPlatformBase::vfunc_27` | yes |
| 28 | `0x140c78c30` | `CClientPlatformNexonKorea::vfunc_28` | yes |
| 29 | `0x140c78c50` | `CClientPlatformNexonKorea::vfunc_29` | yes |
| 30 | `0x140c78c70` | `CClientPlatformNexonKorea::vfunc_30` | yes |
| 31 | `0x140c75ab0` | `CClientPlatformBase::vfunc_31` | yes |
| 32 | `0x140c78c80` | `CClientPlatformNexonKorea::vfunc_32` | yes |
| 33 | `0x140c75b40` | `CClientPlatformBase::vfunc_33` | yes |
| 34 | `0x140c75b60` | `CClientPlatformBase::vfunc_34` | yes |
| 35 | `0x140c75b80` | `CClientPlatformBase::vfunc_35` | yes |
| 36 | `0x140c75ba0` | `CClientPlatformBase::vfunc_36` | yes |
| 37 | `0x140c75bb0` | `CClientPlatformBase::vfunc_37` | yes |
| 38 | `0x140c75bd0` | `CClientPlatformBase::vfunc_38` | yes |
| 39 | `0x140c75c30` | `CClientPlatformBase::vfunc_39` | yes |
| 40 | `0x140c75bf0` | `CClientPlatformBase::vfunc_40` | yes |
| 41 | `0x140c75c80` | `CClientPlatformBase::vfunc_41` | yes |
| 42 | `0x140c75cf0` | `CClientPlatformBase::vfunc_42` | yes |
| 43 | `0x140c75d10` | `CClientPlatformBase::vfunc_43` | yes |
| 44 | `0x140c75d30` | `CClientPlatformBase::vfunc_44` | yes |
| 45 | `0x140c75d60` | `CClientPlatformBase::vfunc_45` | yes |
| 46 | `0x140c75d90` | `CClientPlatformBase::vfunc_46` | yes |
| 47 | `0x140c75db0` | `CClientPlatformBase::vfunc_47` | yes |
| 48 | `0x140c75e70` | `CClientPlatformBase::vfunc_48` | yes |
| 49 | `0x140c76440` | `CClientPlatformBase::vfunc_49` | yes |
| 50 | `0x140c76450` | `CClientPlatformBase::vfunc_50` | yes |
| 51 | `0x140c76460` | `CClientPlatformBase::vfunc_51` | yes |
| 52 | `0x140c76470` | `CClientPlatformBase::vfunc_52` | yes |
| 53 | `0x140c76490` | `CClientPlatformBase::vfunc_53` | yes |
| 54 | `0x140c764b0` | `CClientPlatformBase::vfunc_54` | yes |
| 55 | `0x140c76500` | `CClientPlatformBase::vfunc_55` | yes |
| 56 | `0x140c76520` | `CClientPlatformBase::vfunc_56` | yes |
| 57 | `0x140c76530` | `CClientPlatformBase::vfunc_57` | yes |
| 58 | `0x140c76560` | `CClientPlatformBase::vfunc_58` | yes |
| 59 | `0x140c76550` | `CClientPlatformBase::vfunc_59` | yes |
| 60 | `0x140c76580` | `CClientPlatformBase::vfunc_60` | yes |
| 61 | `0x140c76590` | `CClientPlatformBase::vfunc_61` | yes |
| 62 | `0x140c765a0` | `CClientPlatformBase::vfunc_62` | yes |
| 63 | `0x140c765b0` | `CClientPlatformBase::vfunc_63` | yes |
| 64 | `0x140c765d0` | `CClientPlatformBase::vfunc_64` | yes |
| 65 | `0x140c76640` | `CClientPlatformBase::vfunc_65` | yes |
| 66 | `0x140c77720` | `CClientPlatformBase::vfunc_66` | yes |
| 67 | `0x140c76650` | `CClientPlatformBase::vfunc_67` | yes |
| 68 | `0x140c76710` | `CClientPlatformBase::vfunc_68` | yes |
| 69 | `0x140c76a60` | `CClientPlatformBase::vfunc_69` | yes |
| 70 | `0x140c76ac0` | `CClientPlatformBase::vfunc_70` | yes |
| 71 | `0x140c76b30` | `CClientPlatformBase::vfunc_71` | yes |
| 72 | `0x140c76b50` | `CClientPlatformBase::vfunc_72` | yes |
| 73 | `0x140c77730` | `CClientPlatformBase::vfunc_73` | yes |
| 74 | `0x140c78cf0` | `CClientPlatformNexonKorea::vfunc_74` | yes |
| 75 | `0x140c78d30` | `CClientPlatformNexonKorea::vfunc_75` | yes |
| 76 | `0x140c78e50` | `CClientPlatformNexonKorea::vfunc_76` | yes |
| 77 | `0x140c78ea0` | `CClientPlatformNexonKorea::vfunc_77` | yes |
| 78 | `0x140c79d20` | `CClientPlatformNexonKorea::`<br>`~CClientPlatformNexonKorea` | yes |

### Vftable `0x142e10d20` · subobject +0x10 · 1 slots

COL `0x14326a0a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c79cc8` | `CClientPlatformNexonKorea::`<br>`~CClientPlatformNexonKorea` | yes |

Vftable symbol(s): `??_7CClientPlatformNexonKorea@@6BCClientPlatformBase@@@`, `??_7CClientPlatformNexonKorea@@6B?$TSingleton@VCClientPlatformNexonKorea@@@@@`

*Other unit-local views:* `src/ms2/client/ms2/ms2clientplatform.cpp:13`

## CClientPlatformTencent

**class** · size 0x38 (scan) · bases `CClientPlatformBase`, `TSingleton<CClientPlatformTencent>` (source) · vftable `0x142e11e80` (base subobject) · source `src/ms2/client/ms2/ms2clientplatformtencent.h:13` · status partial

RTTI `CClientPlatformTencent` · TD `0x143a73078` · 2 RTTI vftables, 80 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CClientPlatformBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `IClientPlatform` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `TSingleton<class`<br>`CClientPlatformTencent>` | 16 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<void*>` | `m_arr` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CClientPlatformTencent` | `0x140c7cde0` | `virtual`<br>`~CClientPlatformTencent(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1(`<br>`) override` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2(`<br>`) override` |
| 3 | own | `vfunc_3` | - | `virtual const char*`<br>`vfunc_3() override` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`) override` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(`<br>`) override` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`) override` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(`<br>`) override` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10(`<br>`) override` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(`<br>`) override` |
| 17 | own | `vfunc_17` | - | `virtual int vfunc_17(`<br>`) override` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20(`<br>`int a1, int a2)`<br>`override` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`) override` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(`<br>`void* a1) override` |
| 28 | own | `vfunc_28` | - | `virtual void*`<br>`vfunc_28() override` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29(`<br>`) override` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31(`<br>`CStringA a1, int a2,`<br>`int a3) override` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33(`<br>`__int64 a1) override` |
| 34 | own | `vfunc_34` | - | `virtual int vfunc_34(`<br>`void* a1) override` |
| 35 | own | `vfunc_35` | - | `virtual int vfunc_35(`<br>`void* a1) override` |
| 36 | own | `vfunc_36` | - | `virtual int vfunc_36(`<br>`) override` |
| 37 | own | `vfunc_37` | - | `virtual int vfunc_37(`<br>`void* a1) override` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38(`<br>`void* a1) override` |
| 39 | own | `vfunc_39` | - | `virtual bool vfunc_39(`<br>`__int64 a1, int a2)`<br>`override` |
| 40 | own | `vfunc_40` | - | `virtual bool vfunc_40(`<br>`__int64 a1) override` |
| 41 | own | `vfunc_41` | - | `virtual bool vfunc_41(`<br>`__int64 a1) override` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42(`<br>`void* a1) override` |
| 43 | own | `vfunc_43` | - | `virtual bool vfunc_43(`<br>`int a1, bool a2, int`<br>`a3) override` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44(`<br>`) override` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(`<br>`) override` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48(`<br>`MS2Ptr<`<br>`CUserReportData>`<br>`spReport) override` |
| 49 | own | `vfunc_49` | - | `virtual int vfunc_49(`<br>`) override` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50(`<br>`) override` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51(`<br>`) override` |
| 52 | own | `vfunc_52` | - | `virtual int vfunc_52(`<br>`void* a1, int a2)`<br>`override` |
| 53 | own | `vfunc_53` | - | `virtual int vfunc_53(`<br>`void* a1, int a2)`<br>`override` |
| 54 | own | `vfunc_54` | - | `virtual int vfunc_54(`<br>`CStringW a1, CStringW`<br>`a2, int a3, CStringW`<br>`a4) override` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55(`<br>`float a1) override` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56(`<br>`int a1) override` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58(`<br>`int a1, int a2)`<br>`override` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(`<br>`int a1) override` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60(`<br>`int a1) override` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61(`<br>`) override` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62(`<br>`) override` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63(`<br>`bool a1, int a2, int`<br>`a3) override` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65(`<br>`int a1) override` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66(`<br>`) override` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73(`<br>`int a1) override` |

### Vftable `0x142e11e80` · subobject +0x0 · 79 slots

COL `0x14326a0f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c75600` | `CClientPlatformBase::vfunc_0` | yes |
| 1 | `0x140c7ce40` | `CClientPlatformTencent::vfunc_1` | yes |
| 2 | `0x140c7ce50` | `CClientPlatformTencent::vfunc_2` | yes |
| 3 | `0x140c7ce60` | `CClientPlatformTencent::vfunc_3` | yes |
| 4 | `0x140c75680` | `CClientPlatformBase::vfunc_4` | yes |
| 5 | `0x140c7ce80` | `CClientPlatformTencent::vfunc_5` | yes |
| 6 | `0x140c756b0` | `CClientPlatformBase::vfunc_6` | yes |
| 7 | `0x140c7ce90` | `CClientPlatformTencent::vfunc_7` | yes |
| 8 | `0x140c7cea0` | `CClientPlatformTencent::vfunc_8` | yes |
| 9 | `0x140c7ceb0` | `CClientPlatformTencent::vfunc_9` | yes |
| 10 | `0x140c7cec0` | `CClientPlatformTencent::vfunc_10` | yes |
| 11 | `0x140c7ced0` | `CClientPlatformTencent::vfunc_11` | yes |
| 12 | `0x140c75710` | `CClientPlatformBase::vfunc_12` | yes |
| 13 | `0x140c75730` | `CClientPlatformBase::vfunc_13` | yes |
| 14 | `0x140c75780` | `CClientPlatformBase::vfunc_14` | yes |
| 15 | `0x140c75790` | `CClientPlatformBase::vfunc_15` | yes |
| 16 | `0x140c757a0` | `CClientPlatformBase::vfunc_16` | yes |
| 17 | `0x140c7cee0` | `CClientPlatformTencent::vfunc_17` | yes |
| 18 | `0x140c757f0` | `CClientPlatformBase::vfunc_18` | yes |
| 19 | `0x140c75810` | `CClientPlatformBase::vfunc_19` | yes |
| 20 | `0x140c7cf00` | `CClientPlatformTencent::vfunc_20` | yes |
| 21 | `0x140c75850` | `CClientPlatformBase::vfunc_21` | yes |
| 22 | `0x140c75870` | `CClientPlatformBase::vfunc_22` | yes |
| 23 | `0x140c75940` | `CClientPlatformBase::vfunc_23` | yes |
| 24 | `0x140c7cf20` | `CClientPlatformTencent::vfunc_24` | yes |
| 25 | `0x140c7d0b0` | `CClientPlatformTencent::vfunc_25` | yes |
| 26 | `0x140c757b0` | `CClientPlatformBase::vfunc_26` | yes |
| 27 | `0x140c75a40` | `CClientPlatformBase::vfunc_27` | yes |
| 28 | `0x140c7cf50` | `CClientPlatformTencent::vfunc_28` | yes |
| 29 | `0x140c7cf70` | `CClientPlatformTencent::vfunc_29` | yes |
| 30 | `0x140c75aa0` | `CClientPlatformBase::vfunc_30` | yes |
| 31 | `0x140c7cf90` | `CClientPlatformTencent::vfunc_31` | yes |
| 32 | `0x140c75b20` | `CClientPlatformBase::vfunc_32` | yes |
| 33 | `0x140c7cf30` | `CClientPlatformTencent::vfunc_33` | yes |
| 34 | `0x140c7d000` | `CClientPlatformTencent::vfunc_34` | yes |
| 35 | `0x140c7d020` | `CClientPlatformTencent::vfunc_35` | yes |
| 36 | `0x140c7d040` | `CClientPlatformTencent::vfunc_36` | yes |
| 37 | `0x140c7d090` | `CClientPlatformTencent::vfunc_37` | yes |
| 38 | `0x140c7d0d0` | `CClientPlatformTencent::vfunc_38` | yes |
| 39 | `0x140c7db80` | `CClientPlatformTencent::vfunc_39` | yes |
| 40 | `0x140c7dbc0` | `CClientPlatformTencent::vfunc_40` | yes |
| 41 | `0x140c7dbf0` | `CClientPlatformTencent::vfunc_41` | yes |
| 42 | `0x140c7d0f0` | `CClientPlatformTencent::vfunc_42` | yes |
| 43 | `0x140c7d9b0` | `CClientPlatformTencent::vfunc_43` | yes |
| 44 | `0x140c7e220` | `CClientPlatformTencent::vfunc_44` | yes |
| 45 | `0x140c7e210` | `CClientPlatformTencent::vfunc_45` | yes |
| 46 | `0x140c75d90` | `CClientPlatformBase::vfunc_46` | yes |
| 47 | `0x140c75db0` | `CClientPlatformBase::vfunc_47` | yes |
| 48 | `0x140c7dc20` | `CClientPlatformTencent::vfunc_48` | yes |
| 49 | `0x140c7e230` | `CClientPlatformTencent::vfunc_49` | yes |
| 50 | `0x140c7e240` | `CClientPlatformTencent::vfunc_50` | yes |
| 51 | `0x140c7e250` | `CClientPlatformTencent::vfunc_51` | yes |
| 52 | `0x140c7e260` | `CClientPlatformTencent::vfunc_52` | yes |
| 53 | `0x140c7e280` | `CClientPlatformTencent::vfunc_53` | yes |
| 54 | `0x140c7e2a0` | `CClientPlatformTencent::vfunc_54` | yes |
| 55 | `0x140c7e2f0` | `CClientPlatformTencent::vfunc_55` | yes |
| 56 | `0x140c7e310` | `CClientPlatformTencent::vfunc_56` | yes |
| 57 | `0x140c76530` | `CClientPlatformBase::vfunc_57` | yes |
| 58 | `0x140c7e330` | `CClientPlatformTencent::vfunc_58` | yes |
| 59 | `0x140c7e320` | `CClientPlatformTencent::vfunc_59` | yes |
| 60 | `0x140c7e350` | `CClientPlatformTencent::vfunc_60` | yes |
| 61 | `0x140c7e360` | `CClientPlatformTencent::vfunc_61` | yes |
| 62 | `0x140c7e370` | `CClientPlatformTencent::vfunc_62` | yes |
| 63 | `0x140c7e380` | `CClientPlatformTencent::vfunc_63` | yes |
| 64 | `0x140c765d0` | `CClientPlatformBase::vfunc_64` | yes |
| 65 | `0x140c7e3a0` | `CClientPlatformTencent::vfunc_65` | yes |
| 66 | `0x140c7e3b0` | `CClientPlatformTencent::vfunc_66` | yes |
| 67 | `0x140c76650` | `CClientPlatformBase::vfunc_67` | yes |
| 68 | `0x140c76710` | `CClientPlatformBase::vfunc_68` | yes |
| 69 | `0x140c76a60` | `CClientPlatformBase::vfunc_69` | yes |
| 70 | `0x140c76ac0` | `CClientPlatformBase::vfunc_70` | yes |
| 71 | `0x140c76b30` | `CClientPlatformBase::vfunc_71` | yes |
| 72 | `0x140c76b50` | `CClientPlatformBase::vfunc_72` | yes |
| 73 | `0x140c7e3c0` | `CClientPlatformTencent::vfunc_73` | yes |
| 74 | `0x140c76b80` | `CClientPlatformBase::vfunc_74` | yes |
| 75 | `0x140c76b90` | `CClientPlatformBase::vfunc_75` | yes |
| 76 | `0x140c76be0` | `CClientPlatformBase::vfunc_76` | yes |
| 77 | `0x140c76c30` | `CClientPlatformBase::vfunc_77` | yes |
| 78 | `0x140c7eaa0` | `CClientPlatformTencent::`<br>`~CClientPlatformTencent` | yes |

### Vftable `0x142e12100` · subobject +0x10 · 1 slots

COL `0x14326a1f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c7e9a0` | `CClientPlatformTencent::`<br>`~CClientPlatformTencent` | yes |

Vftable symbol(s): `??_7CClientPlatformTencent@@6BCClientPlatformBase@@@`, `??_7CClientPlatformTencent@@6B?$TSingleton@VCClientPlatformTencent@@@@@`

*Other unit-local views:* `src/ms2/client/ms2/ms2clientplatform.cpp:14`

## CCloseCinematicComponent

**class** · size 0x40 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6ac8` · source `src/ms2/client/ms2/cinematiccomponent.h:87` · status partial

RTTI `CCloseCinematicComponent` · TD `0x143a81f80` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `int` | `m_nReward` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCloseCinematicComponent` | `0x14107e390` | `virtual`<br>`~CCloseCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x14107e3c0` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082d90` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x14107e480` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6ac8` · subobject +0x0 · 6 slots

COL `0x143286ad8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082740` | `CCloseCinematicComponent::`<br>`~CCloseCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x14107e3c0` | `CCloseCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082d90` | `CCloseCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107e480` | `CCloseCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CCloseCinematicComponent@@6B@`

## CClubClientManager

**class** · size 0x98 (pin) · bases `TSingleton<CClubClientManager>` (source) · vftable `0x142ddad28` · source `src/ms2/client/ms2/clubcli.h:55` · status partial

RTTI `CClubClientManager` · TD `0x143a6ce40` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CClubClientManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `Unk_ClubInviteMap` | `m_invites` |  |
| +0x68 | `Unk_ClubCliMap` | `m_clubs` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CClubClientManager` | `0x140b14bf0` | `virtual`<br>`~CClubClientManager()` |

### Vftable `0x142ddad28` · subobject +0x0 · 1 slots

COL `0x14325eb58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b19fd0` | `CClubClientManager::~CClubClientManager` | yes |

Vftable symbol(s): `??_7CClubClientManager@@6B@`

## CColorBoostData

**class** · size 0x20 (pin) · vftable `0x142ea8fb0` · source `src/ms2/client/ms2/colorboostmanager.h:15` · status partial

RTTI `CColorBoostData` · TD `0x143a82460` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_b08` |  |
| - | `float` | `m_f0c` | start time |
| - | `float` | `m_f10` | colour scale |
| - | `float` | `m_f14` | duration |
| - | `float` | `m_f18` | accumulation ratio |
| - | `float` | `m_f1c` | the extra scale, fixed on the first update |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CColorBoostData` | `0x14109b750` | `virtual ~CColorBoostData(`<br>`)` |

### Vftable `0x142ea8fb0` · subobject +0x0 · 1 slots

COL `0x143287920` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14109b8c0` | `CColorBoostData::~CColorBoostData` | yes |

Vftable symbol(s): `??_7CColorBoostData@@6B@`

## CColorBoostManager

**class** · size 0x48 (pin) · bases `NiRefObject` (source) · vftable `0x142ea93a8` · source `src/ms2/client/ms2/colorboostmanager.h:35` · status partial

RTTI `CColorBoostManager` · TD `0x143a824b8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // CColorBoostManager: the list of the active boosts of a PCBase (RTTI .?AVCColorBoostManager@@, 0x48 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `ATL::CAtlList<CColorBoostData>` | `m_boosts` |  |
| +0x40 | `float` | `m_fScale` | the scale last applied |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CColorBoostManager` | `0x14109bdc0` | `virtual`<br>`~CColorBoostManager()` |

### Vftable `0x142ea93a8` · subobject +0x0 · 2 slots

COL `0x143287a60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14109c0b0` | `CColorBoostManager::~CColorBoostManager` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CColorBoostManager@@6B@`

## CColorListCtrl

**class** · size 0x148 (pin) · bases `CListCtrl` (source) · vftable `0x142ea94f0` · source `src/ms2/client/ms2/colorlistctrl.h:21` · status partial

RTTI `CColorListCtrl` · TD `0x143a824e8` · 1 RTTI vftables, 92 slots · flags: rtti-vftables

> // colorlistctrl.h - CColorListCtrl (RTTI .?AVCColorListCtrl@@, 0x148 bytes, CListCtrl, MFC dynamic-create): a list control of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CListCtrl` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xe8 | `std::vector<Unk_ClItem>` | `m_rows` | row colours |
| +0x100 | `std::vector<Unk_ClItem>` | `m_columns` | column colours |
| +0x118 | `std::vector<Unk_ClItem>` | `m_cells` | cell colours |
| +0x130 | `COLORREF` | `m_clrStripeA` |  |
| +0x134 | `COLORREF` | `m_clrStripeB` |  |
| +0x138 | `COLORREF` | `m_clrOdd` |  |
| +0x13c | `COLORREF` | `m_clrEven` |  |
| +0x140 | `bool` | `m_bStripes` |  |
| +0x141 | `bool` | `m_bRowShade` |  |
| +0x142 | `bool` | `m_bContrastText` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CColorListCtrl` | `0x14109c770` | `virtual ~CColorListCtrl(`<br>`)` |

### Vftable `0x142ea94f0` · subobject +0x0 · 92 slots

COL `0x143287ae8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14109c6f0` | `CColorListCtrl::GetRuntimeClass` | - |
| 1 | `0x14109e0f0` | `CColorListCtrl::~CColorListCtrl` | yes |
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
| 12 | `0x14109cc50` | `CColorListCtrl::GetMessageMap` | - |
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
| 75 | `0x142748b98` | `FUN_142748b98` | - |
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
| 91 | `0x142748b86` | `FUN_142748b86` | - |

Vftable symbol(s): `??_7CColorListCtrl@@6B@`

## CConsoleCameraMode

**class** · size 0x130 (pin) · bases `CTargetCameraMode` (source) · vftable `0x142ea99f8` · source `src/ms2/client/ms2/consolecameramode.h:10` · status full

RTTI `CConsoleCameraMode` · TD `0x143a82510` · 1 RTTI vftables, 40 slots · 40 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CTargetCameraMode` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x108 | `int` | `m_108` | yaw interpolation running |
| +0x10c | `float` | `m_10c` | wanted yaw (radians) |
| +0x110 | `float` | `m_110` | yaw interpolation speed (ctor 100) |
| +0x114 | `float` | `m_114` | mouse rotation speed (ctor 50) |
| +0x118 | `Vector3` | `m_118` | target offset (ctor 0, 0, 100) |
| +0x124 | `float` | `m_124` | min distance (ctor 400) |
| +0x128 | `float` | `m_128` | max distance (ctor 1100) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CConsoleCameraMode` | `0x14109ec00` | `virtual`<br>`~CConsoleCameraMode()` |
| 6 | own | `vfunc_6` | `0x14109fc60` | `virtual void vfunc_6(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x14109ee10` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x14109ec30` | `virtual void vfunc_9(`<br>`)` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30(`<br>`)` |
| 31 | own | `vfunc_31` | - | `virtual BOOL vfunc_31(`<br>`)` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(`<br>`float f)` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39(`<br>`double fTime)` |

### Vftable `0x142ea99f8` · subobject +0x0 · 40 slots

COL `0x143287b80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410a0ba0` | `CConsoleCameraMode::~CConsoleCameraMode` | yes |
| 1 | `0x1410a0be0` | `CConsoleCameraMode::vfunc_1` | - |
| 2 | `0x1410a0bf0` | `CConsoleCameraMode::vfunc_2` | - |
| 3 | `0x14183bcd0` | `CTargetCameraMode::vfunc_3` | yes |
| 4 | `0x14183bd60` | `CTargetCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x14109fc60` | `CConsoleCameraMode::vfunc_6` | yes |
| 7 | `0x14183a510` | `CTargetCameraMode::vfunc_7` | yes |
| 8 | `0x14109ee10` | `CConsoleCameraMode::vfunc_8` | yes |
| 9 | `0x14109ec30` | `CConsoleCameraMode::vfunc_9` | yes |
| 10 | `0x14183b570` | `CTargetCameraMode::vfunc_10` | yes |
| 11 | `0x14183ba70` | `CTargetCameraMode::vfunc_11` | yes |
| 12 | `0x14183bae0` | `CTargetCameraMode::vfunc_12` | yes |
| 13 | `0x140afd830` | `CCameraMode::vfunc_13` | yes |
| 14 | `0x140afd870` | `CCameraMode::vfunc_14` | yes |
| 15 | `0x140afd8a0` | `CCameraMode::vfunc_15` | yes |
| 16 | `0x14183bb70` | `CTargetCameraMode::vfunc_16` | yes |
| 17 | `0x140afd8f0` | `CCameraMode::vfunc_17` | yes |
| 18 | `0x140afd910` | `CCameraMode::vfunc_18` | yes |
| 19 | `0x140afd950` | `CCameraMode::vfunc_19` | yes |
| 20 | `0x140afd970` | `CCameraMode::vfunc_20` | yes |
| 21 | `0x14183bdf0` | `CTargetCameraMode::vfunc_21` | yes |
| 22 | `0x14183b5c0` | `CTargetCameraMode::vfunc_22` | yes |
| 23 | `0x14183b5e0` | `CTargetCameraMode::vfunc_23` | yes |
| 24 | `0x1410a0c00` | `CConsoleCameraMode::vfunc_24` | - |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x14183bc30` | `CTargetCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x1410a0180` | `CConsoleCameraMode::vfunc_30` | yes |
| 31 | `0x1410a02d0` | `CConsoleCameraMode::vfunc_31` | yes |
| 32 | `0x1410a0430` | `CConsoleCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x14183cd00` | `CTargetCameraMode::vfunc_37` | yes |
| 38 | `0x14183cec0` | `CTargetCameraMode::vfunc_38` | yes |
| 39 | `0x1410a0480` | `CConsoleCameraMode::vfunc_39` | yes |

Vftable symbol(s): `??_7CConsoleCameraMode@@6B@`

## CConstructionGuideObject

**class** · size 0xe00 (pin) · bases `CGuideObject` (source) · vftable `0x142eaa618` (base subobject) · source `src/ms2/client/ms2/cubecraft_1.h:100` · status partial

RTTI `CConstructionGuideObject` · TD `0x143a82600` · 2 RTTI vftables, 136 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideObject` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `PCBase` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xda8 | `MS2Ptr<CCubeGuideWrapper>` | `m_spGuide` |  |
| +0xdb8 | `MS2Ptr<CubeItemInfo>` | `m_spItem` |  |
| +0xdc8 | `int` | `m_nDc8` |  |
| +0xdcc | `int` | `m_nDcc` |  |
| +0xdd0 | `NiPointer<NiNode>` | `m_spModel` |  |
| +0xdd8 | `NiPointer<NiNode>` | `m_spLiftNode` |  |
| +0xde0 | `MS2Ptr<CGodModeInfo>` | `m_spGod` |  |
| +0xdf0 | `MS2Ptr<UIBirdHead>` | `m_spBirdHead` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CConstructionGuideObject` | `0x1410a1d60` | `virtual`<br>`~CConstructionGuideObject(`<br>`)` |
| 1 | own | `EndOfSequence` | `0x1410a3a40` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager,`<br>`NiActorManager::`<br>`SequenceID`<br>`eSequenceID,`<br>`NiControllerSequence*`<br>`pkSequence, float`<br>`fCurrentTime) override` |
| 9 | own | `vfunc_9` | `0x1410a3a10` | `virtual void vfunc_9(`<br>`void* p) override` |
| 10 | own | `vfunc_10` | `0x1410a3640` | `virtual int vfunc_10(`<br>`) override` |
| 11 | own | `vfunc_11` | `0x1410a36c0` | `virtual int vfunc_11(`<br>`) override` |
| 12 | own | `vfunc_12` | `0x1410a39f0` | `virtual void vfunc_12(`<br>`) override` |
| 14 | own | `vfunc_14` | `0x1410a2a30` | `virtual void vfunc_14(`<br>`) override` |
| 23 | own | `vfunc_23` | `0x1410a3d70` | `virtual void vfunc_23(`<br>`int n) override` |
| 53 | own | `vfunc_53` | `0x1410a3e70` | `virtual void vfunc_53(`<br>`float f) override` |
| 67 | own | `vfunc_67` | `0x1410a3a60` | `virtual void vfunc_67(`<br>`efd::Point3* pDir,`<br>`efd::Point3* pSide)`<br>`override` |
| 68 | own | `vfunc_68` | `0x1410a3b20` | `virtual bool vfunc_68(`<br>`void* a, double t, int`<br>`b, unsigned c, int d)`<br>`override` |
| 125 | own | `vfunc_125` | `0x1410a23c0` | `virtual void`<br>`vfunc_125(double`<br>`fTime) override` |
| 127 | own | `vfunc_127` | `0x1410a34f0` | `virtual void`<br>`vfunc_127() override` |
| 128 | own | `vfunc_128` | `0x1410a3560` | `virtual void`<br>`vfunc_128() override` |

### Vftable `0x142eaa618` · subobject +0x0 · 130 slots

COL `0x143287e78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1410a7a20` | `CConstructionGuideObject::TypeCast` | - |
| 5 | `0x1410a79d0` | `CConstructionGuideObject::TypeCast` | - |
| 6 | `0x1410a75c0` | `CConstructionGuideObject::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1410a7240` | `CConstructionGuideObject::`<br>`~CConstructionGuideObject` | yes |
| 9 | `0x1410a3a10` | `CConstructionGuideObject::vfunc_9` | yes |
| 10 | `0x1410a3640` | `CConstructionGuideObject::vfunc_10` | yes |
| 11 | `0x1410a36c0` | `CConstructionGuideObject::vfunc_11` | yes |
| 12 | `0x1410a39f0` | `CConstructionGuideObject::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x1410a2a30` | `CConstructionGuideObject::vfunc_14` | yes |
| 15 | `0x14166b990` | `PCBase::vfunc_15` | yes |
| 16 | `0x14166b9e0` | `PCBase::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x1410a3d70` | `CConstructionGuideObject::vfunc_23` | yes |
| 24 | `0x1409f3020` | `GameObject::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14166bd70` | `PCBase::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14166c640` | `PCBase::vfunc_52` | yes |
| 53 | `0x1410a3e70` | `CConstructionGuideObject::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x14166c7d0` | `PCBase::vfunc_57` | yes |
| 58 | `0x14166c7e0` | `PCBase::vfunc_58` | yes |
| 59 | `0x14166c800` | `PCBase::vfunc_59` | yes |
| 60 | `0x14166c9b0` | `PCBase::vfunc_60` | yes |
| 61 | `0x14166ca00` | `PCBase::vfunc_61` | yes |
| 62 | `0x14166ca10` | `PCBase::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x14166cec0` | `PCBase::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x14166cef0` | `PCBase::vfunc_66` | yes |
| 67 | `0x1410a3a60` | `CConstructionGuideObject::vfunc_67` | yes |
| 68 | `0x1410a3b20` | `CConstructionGuideObject::vfunc_68` | yes |
| 69 | `0x14166f9f0` | `PCBase::vfunc_69` | yes |
| 70 | `0x14166fa00` | `PCBase::vfunc_70` | yes |
| 71 | `0x14166fa30` | `PCBase::vfunc_71` | yes |
| 72 | `0x14166fa60` | `PCBase::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x14166fbf0` | `PCBase::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x14166fd50` | `PCBase::vfunc_77` | yes |
| 78 | `0x14166fda0` | `PCBase::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x14166fde0` | `PCBase::vfunc_80` | yes |
| 81 | `0x14166fe20` | `PCBase::vfunc_81` | yes |
| 82 | `0x14166fe60` | `PCBase::vfunc_82` | yes |
| 83 | `0x14166fea0` | `PCBase::vfunc_83` | yes |
| 84 | `0x14166fee0` | `PCBase::vfunc_84` | yes |
| 85 | `0x14166ff20` | `PCBase::vfunc_85` | yes |
| 86 | `0x14166ff60` | `PCBase::vfunc_86` | yes |
| 87 | `0x14166ffa0` | `PCBase::vfunc_87` | yes |
| 88 | `0x14166ffe0` | `PCBase::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141670a90` | `PCBase::vfunc_90` | yes |
| 91 | `0x141670cd0` | `PCBase::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x141671620` | `PCBase::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141671b70` | `PCBase::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141673890` | `PCBase::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1416739c0` | `PCBase::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x141674020` | `PCBase::vfunc_107` | yes |
| 108 | `0x141674bf0` | `PCBase::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141674c50` | `PCBase::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x141674ec0` | `PCBase::vfunc_113` | yes |
| 114 | `0x1410a1720` | `CGuideObject::vfunc_114` | yes |
| 115 | `0x1410a1240` | `CGuideObject::vfunc_115` | yes |
| 116 | `0x1410a1190` | `CGuideObject::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x1416752f0` | `PCBase::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x141676b90` | `PCBase::vfunc_120` | yes |
| 121 | `0x1416773f0` | `PCBase::vfunc_121` | yes |
| 122 | `0x1416781c0` | `PCBase::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x1410a0ff0` | `CGuideObject::vfunc_124` | yes |
| 125 | `0x1410a23c0` | `CConstructionGuideObject::vfunc_125` | yes |
| 126 | `0x1410a1340` | `CGuideObject::vfunc_126` | yes |
| 127 | `0x1410a34f0` | `CConstructionGuideObject::vfunc_127` | yes |
| 128 | `0x1410a3560` | `CConstructionGuideObject::vfunc_128` | yes |
| 129 | `0x1410a1830` | `CGuideObject::vfunc_129` | yes |

### Vftable `0x142eaaa30` · subobject +0x8 · 6 slots

COL `0x143287f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410a7210` | `CConstructionGuideObject::`<br>`~CConstructionGuideObject` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x1410a3a40` | `CConstructionGuideObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CConstructionGuideObject@@6BIBase@efd@@@`, `??_7CConstructionGuideObject@@6BCallbackObject@NiActorManager@@@`

## CCooltimeManager

**class** · size unknown · bases `CooltimeManager` (source) · vftable unknown · source `src/ms2/client/ms2/soundeventmgr.cpp:203` · status partial

flags: unit-local-view, size-unknown, no-fields

## CCubeGuideWrapper

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142eabc50` · source `src/ms2/client/ms2/cubeguide.h:20` · status partial

RTTI `CCubeGuideWrapper` · TD `0x143a82660` · 1 RTTI vftables, 16 slots · flags: no-fields, rtti-vftables

> // cubeguide.h - cube placement guide wrappers (RTTI CCubeGuideWrapper, CNifCubeGuide, CKfmCubeGuide,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCubeGuideWrapper` | - | `virtual ~CCubeGuideWrapper(`<br>`)` |
| 13 | own | `vfunc_13` | - | `virtual NiTransform vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14(const`<br>`NiTransform&)` |

### Vftable `0x142eabc50` · subobject +0x0 · 16 slots

COL `0x143288018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410b2260` | `CCubeGuideWrapper::~CCubeGuideWrapper` | yes |
| 1 | `0x1410b2400` | `CCubeGuideWrapper::vfunc_1` | - |
| 2 | `0x1410b2480` | `CCubeGuideWrapper::vfunc_2` | - |
| 3 | `0x1410b23d0` | `CCubeGuideWrapper::vfunc_3` | - |
| 4 | `0x1410b2430` | `CCubeGuideWrapper::vfunc_4` | - |
| 5 | `0x1410b2390` | `CCubeGuideWrapper::vfunc_5` | - |
| 6 | `0x1410b2420` | `CCubeGuideWrapper::vfunc_6` | - |
| 7 | `0x1410b2380` | `CCubeGuideWrapper::vfunc_7` | - |
| 8 | `0x1410b2410` | `CCubeGuideWrapper::vfunc_8` | - |
| 9 | `0x1410b2440` | `CCubeGuideWrapper::vfunc_9` | - |
| 10 | `0x1410b2360` | `CCubeGuideWrapper::vfunc_10` | - |
| 11 | `0x1410b2370` | `CCubeGuideWrapper::vfunc_11` | - |
| 12 | `0x1410b24a0` | `CCubeGuideWrapper::vfunc_12` | - |
| 13 | `0x1410af9a0` | `CCubeGuideWrapper::vfunc_13` | yes |
| 14 | `0x1410afa10` | `CCubeGuideWrapper::vfunc_14` | yes |
| 15 | `0x1410b2490` | `CCubeGuideWrapper::vfunc_15` | - |

Vftable symbol(s): `??_7CCubeGuideWrapper@@6B@`

## CCubeMotionManager

**class** · size 0xc8 (pin) · bases `TSingleton<CCubeMotionManager>` (source) · vftable `0x142eb40b0` · source `src/ms2/client/ms2/cubemotionmanager.h:71` · status partial

RTTI `CCubeMotionManager` · TD `0x143a82cc0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // cubemotionmanager.h - CCubeMotionManager (RTTI): per-entity timed motions of cube objects (scale, rotation, bounce,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CCubeMotionManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CRBMap<egf::EntityID, Unk_CmScale>` | `m_scale` |  |
| +0x38 | `ATL::CRBMap<egf::EntityID, Unk_CmRotate>` | `m_rotate` |  |
| +0x68 | `ATL::CRBMap<egf::EntityID, Unk_CmBounce>` | `m_bounce` |  |
| +0x98 | `ATL::CRBMap<egf::EntityID, Unk_CmFade>` | `m_fade` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCubeMotionManager` | `0x14115b120` | `virtual`<br>`~CCubeMotionManager()` |

### Vftable `0x142eb40b0` · subobject +0x0 · 1 slots

COL `0x143288d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14115eca0` | `CCubeMotionManager::~CCubeMotionManager` | yes |

Vftable symbol(s): `??_7CCubeMotionManager@@6B@`

## CCustomizedTexInfo

**class** · size 0x60 (pin) · bases `NiRefObject` (source) · vftable `0x142eb41f8` · source `src/ms2/client/ms2/charactermeshmerger.cpp:768` · status full

RTTI `CCustomizedTexInfo` · TD `0x143a82d30` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `efd::SmartPointer<NiTexture>` | `m_spBase` |  |
| +0x18 | `efd::SmartPointer<NiTexture>` | `m_spDecal` |  |
| +0x20 | `NiColorA` | `m_akColor[3]` |  |
| +0x50 | `float` | `m_fParam0` |  |
| +0x54 | `float` | `m_fParam1` |  |
| +0x58 | `float` | `m_fParam2` |  |
| +0x5c | `float` | `m_fParam3` |  |

### Vftable `0x142eb41f8` · subobject +0x0 · 2 slots

COL `0x143288e80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141166ff0` | `CCustomizedTexInfo::~CCustomizedTexInfo` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CCustomizedTexInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/customizedtexinfo.cpp:56`, `src/ms2/unnamed/unit_14116e3f0_customizedmeshdecaltextures.cpp:27`

## CCustomizedTextureManager

**class** · size 0x8 (pin) · bases `TSingleton<CCustomizedTextureManager>` (source) · vftable `0x142ea5e10` · source `src/ms2/client/ms2/charactermeshmerger.cpp:784` · status full

RTTI `CCustomizedTextureManager` · TD `0x143a81dc0` · 1 RTTI vftables, 1 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CCustomizedTextureManager>` | 0 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x142ea5e10` · subobject +0x0 · 1 slots

COL `0x143286830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14106a880` | `CCustomizedTextureManager::`<br>`~CCustomizedTextureManager` | - |

Vftable symbol(s): `??_7CCustomizedTextureManager@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/customizedtexinfo.cpp:69`, `src/ms2/unnamed/unit_14116e3f0_customizedmeshdecaltextures.cpp:42`

## CCustomSelectableDistractorCinematicComponent

**class** · size 0x38 (scan) · bases `CSelectableDistractorCinematicComponent` (source) · vftable `0x142ea6c28` · source `src/ms2/client/ms2/cinematiccomponent.h:149` · status partial

RTTI `CCustomSelectableDistractorCinematicComponent` · TD `0x143a820d0` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSelectableDistractorC`<br>`inematicComponent` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CDistractorCinematicComponent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CCustomSelectableDistr`<br>`actorCinematicComponent` | `0x14107fb00` | `virtual`<br>`~CCustomSelectableDistr`<br>`actorCinematicComponent`<br>`()` |
| 1 | own | `vfunc_1` | `0x14107fb30` | `virtual void vfunc_1(`<br>`int nSelect)` |
| 3 | own | `vfunc_3` | `0x141082da0` | `virtual int vfunc_3(`<br>`)` |

### Vftable `0x142ea6c28` · subobject +0x0 · 7 slots

COL `0x143286e18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082780` | `CCustomSelectableDistractorCinematicComponent::`<br>`~CCustomSelectableDistractorCinematicComponent` | yes |
| 1 | `0x14107fb30` | `CCustomSelectableDistractorCinematicComponent::`<br>`vfunc_1` | yes |
| 2 | `0x14107e570` | `CDistractorCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082da0` | `CCustomSelectableDistractorCinematicComponent::`<br>`vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107f850` | `CSelectableDistractorCinematicComponent::`<br>`vfunc_5` | yes |
| 6 | `0x14107e600` | `CDistractorCinematicComponent::vfunc_6` | yes |

Vftable symbol(s): `??_7CCustomSelectableDistractorCinematicComponent@@6B@`

## CDamageMeterData

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142eb83c8` · source `src/ms2/client/ms2/dpsmetersystem.h:25` · status full

RTTI `CDamageMeterData` · TD `0x143a82fc8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `SYSTEMTIME` | `m_time` |  |
| +0x28 | `__int64` | `m_nTagId` | the hit's tag (CDamageRecord::m_nTagId) |
| +0x30 | `unsigned` | `m_nSkillId` | skill or additional effect id |
| +0x34 | `short` | `m_nLevel` |  |
| +0x38 | `int` | `m_nCasterId` |  |
| +0x3c | `int` | `m_nTargetId` |  |
| +0x40 | `CStringW` | `m_strCaster` |  |
| +0x48 | `CStringW` | `m_strTarget` |  |
| +0x50 | `int` | `m_nKind` | 0 skill hit, 1 damage over time |
| +0x54 | `int` | `m_nAttribute` | 0..7 (FUN_1411821c0 names them) |
| +0x58 | `int` | `m_nGrade` | 0 normal, 1 critical, 2 miss, 3 block<br>... |
| +0x60 | `__int64` | `m_nDamage` |  |
| +0x68 | `double` | `m_dRate` | the DamageRate share of the hit |
| +0x70 | `int` | `m_bKilled` | the target died |

### Vftable `0x142eb83c8` · subobject +0x0 · 1 slots

COL `0x143289768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141186700` | `CDamageMeterData::~CDamageMeterData` | - |

Vftable symbol(s): `??_7CDamageMeterData@@6B@`

## CDamageRecord

**class** · size 0xd8 (pin) · bases `CPtred` (source) · vftable `0x142f61700` · source `src/ms2/client/ms2/skillrecord.h:172` · status partial

RTTI `CDamageRecord` · TD `0x143a952f0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned long long` | `m_nTagId` |  |
| +0x20 | `unsigned long long` | `m_nTagSub` |  |
| +0x28 | `int` | `m_nCasterId` |  |
| +0x2c | `int` | `m_nOwnerId` |  |
| +0x30 | `int` | `m_nSkillId` |  |
| +0x34 | `short` | `m_nLevel` |  |
| +0x38 | `MS2Ptr<SkillData>` | `m_spSkill` |  |
| +0x48 | `MS2Ptr<SkillLevelData>` | `m_spLevel` |  |
| +0x58 | `int` | `m_nMotion` |  |
| +0x5c | `int` | `m_nAttack` |  |
| +0x60 | `Vector3` | `m_ptPos` |  |
| +0x6c | `Vector3` | `m_ptDir` |  |
| +0x78 | `Vector3` | `m_pt78` |  |
| +0x84 | `Vector3` | `m_ptHit` |  |
| +0x90 | `ATL::CAtlArray<int>` | `m_types` |  |
| +0xb0 | `ATL::CAtlArray<__int64>` | `m_damages` |  |
| +0xd0 | `int` | `m_nD0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x14175af50` | `virtual int vfunc_1()` |

### Vftable `0x142f61700` · subobject +0x0 · 2 slots

COL `0x1432b4110` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14175b680` | `CDamageRecord::~CDamageRecord` | - |
| 1 | `0x14175af50` | `CDamageRecord::vfunc_1` | yes |

Vftable symbol(s): `??_7CDamageRecord@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:395`, `src/ms2/client/ms2/scenestategame.cpp:610`

## CDebugConsole

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/debugconsole.h:14` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `CDebugConsole*` | `ms_pInstance` |  |
| static | `char` | `ms_szLine[0x400]` | the formatted line |
| +0x00 | `HANDLE` | `m_hConsole` | INVALID_HANDLE_VALUE<br>while closed |
| +0x08 | `LARGE_INTEGER` | `m_kFrequency` |  |
| +0x10 | `std::map<std::`<br>`string, LARGE_INTEGER>` | `m_kTimers` | timer start counts |
| +0x20 | `int` | `m_bFileLog` |  |
| +0x28 | `FILE*` | `m_pFile` |  |

## CDepthOfFieldManager

**class** · size 0x58 (pin) · bases `NiRefObject` (source) · vftable `0x142eb5670` · source `src/ms2/client/ms2/depthoffieldmanager.h:7` · status partial

RTTI `CDepthOfFieldManager` · TD `0x143a82ee8` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_10` | render step (slot 4) |
| - | `Timer` | `m_18` |  |
| - | `unsigned char` | `m_50` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDepthOfFieldManager` | `0x141177f50` | `virtual`<br>`~CDepthOfFieldManager(`<br>`)` |

### Vftable `0x142eb5670` · subobject +0x0 · 2 slots

COL `0x143289480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141178250` | `CDepthOfFieldManager::~CDepthOfFieldManager` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CDepthOfFieldManager@@6B@`

## CDistractorCinematicComponent

**class** · size 0x38 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6b00` · source `src/ms2/client/ms2/cinematiccomponent.h:98` · status partial

RTTI `CDistractorCinematicComponent` · TD `0x143a81fb0` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDistractorCinematicComponent` | `0x14107e540` | `virtual`<br>`~CDistractorCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x14107e570` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082db0` | `virtual int vfunc_3(`<br>`)` |
| 6 | own | `vfunc_6` | `0x14107e600` | `virtual void vfunc_6(`<br>`const Unk_CinIconArray&`<br>`icons, ASObj& obj)` |

### Vftable `0x142ea6b00` · subobject +0x0 · 7 slots

COL `0x143286b60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410827c0` | `CDistractorCinematicComponent::`<br>`~CDistractorCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x14107e570` | `CDistractorCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082db0` | `CDistractorCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107cf90` | `CCinematicComponent::vfunc_5` | yes |
| 6 | `0x14107e600` | `CDistractorCinematicComponent::vfunc_6` | yes |

Vftable symbol(s): `??_7CDistractorCinematicComponent@@6B@`

## CDotDamageRecord

**class** · size 0xe0 (pin) · bases `CDamageRecord` (source) · vftable `0x142f61718` · source `src/ms2/client/ms2/skillrecord.h:220` · status partial

RTTI `CDotDamageRecord` · TD `0x143a95318` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDamageRecord` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd8 | `int` | `m_nEffectLevel` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x14175b070` | `virtual int vfunc_1()` |

### Vftable `0x142f61718` · subobject +0x0 · 2 slots

COL `0x1432b4190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14175b6c0` | `CDotDamageRecord::~CDotDamageRecord` | - |
| 1 | `0x14175b070` | `CDotDamageRecord::vfunc_1` | yes |

Vftable symbol(s): `??_7CDotDamageRecord@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:416`, `src/ms2/client/ms2/scenestategame.cpp:588`

## CDPSDialog

**class** · size 0x350 (pin) · bases `CToolBaseDialog`, `TSingleton<CDPSDialog>` (source) · vftable `0x142eb5750` (base subobject) · source `src/ms2/client/ms2/dpsmetersystem.h:237` · status partial

RTTI `CDPSDialog` · TD `0x143a82f18` · 2 RTTI vftables, 102 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CToolBaseDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CDialog` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `TSingleton<class`<br>`CDPSDialog>` | 312 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `CRichEditCtrl` | `m_editText` | DDX 0x4d0 |
| +0x228 | `CButton` | `m_btnSave` | DDX 0x406 |
| +0x310 | `CLockCriticalSection` | `m_lock` |  |
| +0x340 | `RECT` | `m_rcWindow` | (no ctor in the exe) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDPSDialog` | `0x141178440` | `virtual ~CDPSDialog()` |
| 1 | own | `DoDataExchange` | `0x141178600` | `virtual void DoDataExchange(`<br>`CDataExchange* pDX)` |
| 2 | own | `OnInitDialog` | `0x1411784d0` | `virtual BOOL OnInitDialog(`<br>`)` |

### Vftable `0x142eb5750` · subobject +0x0 · 101 slots

COL `0x143289508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141178370` | `CDPSDialog::GetRuntimeClass` | - |
| 1 | `0x141178b70` | `CDPSDialog::~CDPSDialog` | yes |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x142748b50` | `FUN_142748b50` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x141178680` | `CDPSDialog::GetMessageMap` | - |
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
| 66 | `0x141178600` | `CDPSDialog::DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x141852ab0` | `CToolBaseDialog::PreTranslateMessage` | yes |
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
| 85 | `0x142748b56` | `FUN_142748b56` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748b5c` | `FUN_142748b5c` | - |
| 90 | `0x142748b62` | `FUN_142748b62` | - |
| 91 | `0x141852a60` | `CToolBaseDialog::Create` | yes |
| 92 | `0x142748b0e` | `FUN_142748b0e` | - |
| 93 | `0x142748b1a` | `FUN_142748b1a` | - |
| 94 | `0x142748b14` | `FUN_142748b14` | - |
| 95 | `0x142748b26` | `FUN_142748b26` | - |
| 96 | `0x1411784d0` | `CDPSDialog::OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

### Vftable `0x142eb5a80` · subobject +0x138 · 1 slots

COL `0x143289698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141178b20` | `CDPSDialog::~CDPSDialog` | yes |

Vftable symbol(s): `??_7CDPSDialog@@6BCToolBaseDialog@@@`, `??_7CDPSDialog@@6B?$TSingleton@VCDPSDialog@@@@@`

## CDPSMeterSystem

**class** · size 0x2a8 (pin) · bases `TSingleton<CDPSMeterSystem>` (source) · vftable `0x142eb8418` · source `src/ms2/client/ms2/dpsmetersystem.h:181` · status partial

RTTI `CDPSMeterSystem` · TD `0x143a83078` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CDPSMeterSystem>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_bRunning` | the writer thread runs |
| +0x10 | `HANDLE` | `m_hThread` |  |
| +0x18 | `HANDLE` | `m_hEvent` |  |
| +0x20 | `unsigned` | `m_nCombatStart` |  |
| +0x24 | `int` | `m_bCombat` |  |
| +0x28 | `int` | `m_bFlush` | a record waits for the<br>writer |
| +0x2c | `int` | `m_bRecording` |  |
| +0x30 | `ATL::CAtlList<`<br>`MS2Ptr<`<br>`CMeterRecordData> >` | `m_records` | finished records |
| +0x60 | `wchar_t` | `m_szDir[MAX_PATH]` | <exe dir>\log\DPS |
| +0x268 | `CLockCriticalSection` | `m_lock` |  |
| +0x298 | `MS2Ptr<`<br>`CMeterRecordData>` | `m_spRecord` | the running record |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDPSMeterSystem` | `0x14117adb0` | `virtual ~CDPSMeterSystem(`<br>`)` |

### Vftable `0x142eb8418` · subobject +0x0 · 1 slots

COL `0x143289968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411866c0` | `CDPSMeterSystem::~CDPSMeterSystem` | yes |

Vftable symbol(s): `??_7CDPSMeterSystem@@6B@`

*Other unit-local views:* `src/ms2/placeholder/cdpsmetersystem.h:10`

## CDropItem

**class** · size 0x2a0 (pin) · bases `GameObject` (source) · vftable `0x142eb89c8` (base subobject) · source `src/ms2/client/ms2/dropitem.h:20` · status partial

RTTI `CDropItem` · TD `0x143a83130` · 2 RTTI vftables, 63 slots · flags: vtable-base-only, rtti-vftables

> // dropitem.h - CDropItem (efd RTTI "CDropItem", class id 0x06200011, 0x2a0 bytes, vftable 0x142eb89c8): the world object of an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `int` | `m_nAmount` |  |
| +0x144 | `float` | `m_fElapsed` | time in the state |
| +0x148 | `float` | `m_fSpawnTime` |  |
| +0x150 | `__int64` | `m_n64Meso` | the meso amount of a meso<br>drop |
| +0x158 | `ATL::CAtlList<`<br>`__int64>` | `m_owners` | the owner uids (ctor<br>0x1407b5060(p, 10), dtor<br>0x1407b5a30) |
| +0x188 | `int` | `m_n188` |  |
| +0x18c | `int` | `m_nOwnerObjId` |  |
| +0x190 | `int` | `m_nNpcType` |  |
| +0x194 | `int` | `m_nEffectIdA` | the effect (sound) played<br>while falling |
| +0x198 | `int` | `m_nEffectIdB` |  |
| +0x19c | `int` | `m_nState` | 6 = just created |
| +0x1a0 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0x1b0 | `NiPoint3` | `m_posGround` |  |
| +0x1bc | `Unk_ArcFlight` | `m_arc` |  |
| +0x1f8 | `efd::utf8string` | `m_strAnim` |  |
| +0x218 | `float` | `m_f218` | settings 0x5a18 |
| +0x21c | `float` | `m_f21c` | pickup range |
| +0x220 | `float` | `m_f220` |  |
| +0x224 | `float` | `m_f224` |  |
| +0x228 | `float` | `m_f228` |  |
| +0x22c | `float` | `m_f22c` |  |
| +0x230 | `float` | `m_f230` |  |
| +0x234 | `float` | `m_fGrow` |  |
| +0x238 | `Vector3` | `m_posGrow` |  |
| +0x244 | `int` | `m_nOwnerType` | 0 / 1 = owners only, 2 =<br>anyone |
| +0x248 | `int` | `m_nDropKind` |  |
| +0x24c | `int` | `m_n24c` |  |
| +0x250 | `MS2Ptr<ItemDropEffect>` | `m_spEffect` |  |
| +0x260 | `unsigned int` | `m_nTick` |  |
| +0x264 | `int` | `m_n264` |  |
| +0x278 | `int` | `m_n278` |  |
| +0x27c | `float` | `m_f27c` |  |
| +0x280 | `Vector3` | `m_posOrigin` |  |
| +0x28c | `int` | `m_n28c` |  |
| +0x290 | `unsigned int` | `m_nFadeTime` |  |
| +0x294 | `int` | `m_n294` |  |
| +0x298 | `int` | `m_n298` |  |
| +0x29c | `int` | `m_n29c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDropItem` | `0x14118cac0` | `virtual ~CDropItem()` |
| 1 | own | `EndOfSequence` | `0x14118d700` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::SequenceID`<br>`eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 9 | own | `vfunc_9` | `0x14118d430` | `virtual void vfunc_9(void*`<br>`p)` |
| 10 | own | `vfunc_10` | `0x14118d2a0` | `virtual int vfunc_10()` |
| 11 | own | `vfunc_11` | `0x14118d3e0` | `virtual int vfunc_11()` |
| 12 | own | `vfunc_12` | `0x14118d410` | `virtual void vfunc_12()` |
| 32 | own | `vfunc_32` | `0x14118d4e0` | `virtual void vfunc_32(bool`<br>`b)` |
| 47 | own | `vfunc_47` | `0x1411911d0` | `virtual void vfunc_47(bool`<br>`b)` |
| 49 | own | `vfunc_49` | `0x141191350` | `virtual void vfunc_49()` |
| 53 | own | `vfunc_53` | `0x1411914d0` | `virtual void vfunc_53(float`<br>`fTime)` |

### Vftable `0x142eb89c8` · subobject +0x0 · 57 slots

COL `0x143289b50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x141192910` | `CDropItem::TypeCast` | - |
| 5 | `0x1411928c0` | `CDropItem::TypeCast` | - |
| 6 | `0x141192770` | `CDropItem::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141192710` | `CDropItem::~CDropItem` | yes |
| 9 | `0x14118d430` | `CDropItem::vfunc_9` | yes |
| 10 | `0x14118d2a0` | `CDropItem::vfunc_10` | yes |
| 11 | `0x14118d3e0` | `CDropItem::vfunc_11` | yes |
| 12 | `0x14118d410` | `CDropItem::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14123ba60` | `GameObject::vfunc_14` | yes |
| 15 | `0x14123bb10` | `GameObject::vfunc_15` | yes |
| 16 | `0x14123bb20` | `GameObject::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14123c120` | `GameObject::vfunc_18` | yes |
| 19 | `0x14123c150` | `GameObject::vfunc_19` | yes |
| 20 | `0x14123c1c0` | `GameObject::vfunc_20` | yes |
| 21 | `0x14123c1f0` | `GameObject::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14123c5c0` | `GameObject::vfunc_23` | yes |
| 24 | `0x1409f3020` | `GameObject::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14123c740` | `GameObject::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14118d4e0` | `CDropItem::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14123d220` | `GameObject::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x1411911d0` | `CDropItem::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x141191350` | `CDropItem::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x1411914d0` | `CDropItem::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |

### Vftable `0x142eb8b98` · subobject +0x8 · 6 slots

COL `0x143289be8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141192700` | `CDropItem::~CDropItem` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14118d700` | `CDropItem::EndOfSequence` | yes |

Vftable symbol(s): `??_7CDropItem@@6BIBase@efd@@@`, `??_7CDropItem@@6BCallbackObject@NiActorManager@@@`

## CDropItemData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142eb8d70` · source `src/ms2/client/ms2/dropitemdata.h:20` · status partial

RTTI `CDropItemData` · TD `0x143a83150` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // dropitemdata.h - CDropItemData (RTTI .?AVCDropItemData@@, 0x28 bytes, base CPtred, only the deleting destructor virtual): one

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "id" |
| +0x1c | `Unk_DropShadow` | `m_shadow` | "shadowscale" (100.0 by default), +0x20<br>"shadowbias" (5.0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CDropItemData` | `0x1411929b0` | `virtual ~CDropItemData()` |

### Vftable `0x142eb8d70` · subobject +0x0 · 1 slots

COL `0x143289c10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411931a0` | `CDropItemData::~CDropItemData` | yes |

Vftable symbol(s): `??_7CDropItemData@@6B@`

## CEffect

**class** · size 0x30 (pin) · bases `NiRefObject` (source) · vftable `0x142eb9a50` · source `src/ms2/client/ms2/effectparam.h:85` · status full

RTTI `CEffect` · TD `0x143a68bb8` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

> // slot 2: GetRTTI 0x14119f4a0. Root NiRTTI "CEffect" at 0x143ad1568 (built by the effectservice static init;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `CString` | `m_str10` |  |
| +0x18 | `int` | `m_unk_18` | pTarget->m_nKind |
| +0x20 | `double` | `m_dStartTime` |  |
| +0x28 | `float` | `m_fDuration` | param m_fDuration |
| +0x2c | `bool` | `m_b2c` | param m_b30 (loop?) |
| +0x2d | `bool` | `m_b2d` |  |
| +0x2e | `bool` | `m_b2e` |  |
| +0x2f | `bool` | `m_b2f` | = 1 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEffect` | `0x14119eaa0` | `virtual ~CEffect() = 0` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 4 | own | `vfunc_4` | `0x14119f190` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x14119f1b0` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x14119f1d0` | `virtual void vfunc_6(float f)` |
| 7 | own | `vfunc_7` | `0x14119f200` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x14119f220` | `virtual int vfunc_8(void* p)` |
| 9 | own | `vfunc_9` | `0x14119f240` | `virtual bool vfunc_9()` |
| 10 | own | `vfunc_10` | `0x14119f2f0` | `virtual void vfunc_10(bool b)` |
| 11 | own | `vfunc_11` | `0x14119f300` | `virtual int vfunc_11()` |
| 12 | own | `vfunc_12` | `0x140dbdc80` | `virtual int vfunc_12() = 0` |

### Vftable `0x142eb9a50` · subobject +0x0 · 13 slots

COL `0x14328a060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14119f4a0` | `CEffect::GetRTTI` | - |
| 3 | `0x14119f0b0` | `CEffect::vfunc_3` | yes |
| 4 | `0x14119f190` | `CEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x14119f200` | `CEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x14119f240` | `CEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CEffect@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1400c6730_cameraheaderstatics.cpp:17`, `src/ms2/unnamed/unit_1400e9740_fogeffectheaderstatics.cpp:25`, `src/ms2/unnamed/unit_1400fedb0_randomeffectheaderstatics.cpp:22`, `src/ms2/unnamed/unit_14011f750_mixedheaderstatics.cpp:28`

## CEffectData

**class** · size 0x58 (pin) · bases `CCacheData` (source) · vftable `0x142eba0e8` · source `src/ms2/client/ms2/effectservice.h:56` · status full

RTTI `CEffectData` · TD `0x143a83288` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ATL::CAtlList<CEffectParamPtr>` | `m_params` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEffectData` | `0x14119f500` | `virtual ~CEffectData()` |

### Vftable `0x142eba0e8` · subobject +0x0 · 1 slots

COL `0x14328a0b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411a1d70` | `CEffectData::~CEffectData` | yes |

Vftable symbol(s): `??_7CEffectData@@6B@`

## CEffectDummy

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142dc8490` · source `src/ms2/client/ms2/effectdummy.h:16` · status partial

RTTI `names` · TD `0x143a6acf0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // effectdummy.h - CEffectDummy / EffectDummyGroup (RTTI names): one <dummy> row and the <group> that owns them,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `float` | `m_fScale` | <transform scale> |
| +0x1c | `NiPoint3` | `m_vRotation` | <transform rotation> |
| +0x28 | `bool` | `m_bApplyWorldTransform` | <attachInfo<br>applyWorldTransform> |
| +0x29 | `bool` | `m_bApplyLocalScale` | <attachInfo applyLocalScale> |
| +0x30 | `CString` | `m_strName` | <dummy name> |
| +0x38 | `CString` | `m_strParentNode` | <attachInfo parentNode> |
| +0x40 | `NiPoint3` | `m_vTranslate` | <transform translate> |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEffectDummy` | `0x140a50ea0` | `virtual ~CEffectDummy()` |

### Vftable `0x142dc8490` · subobject +0x0 · 1 slots

COL `0x143259d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a52600` | `CEffectDummy::~CEffectDummy` | yes |

Vftable symbol(s): `??_7CEffectDummy@@6B@`

## CEffectObject

**class** · size 0x148 (pin) · bases `GameObject` (source) · vftable `0x142dc86f0` (base subobject) · source `src/ms2/client/ms2/effectobject.h:14` · status partial

RTTI `CEffectObject` · TD `0x143a6ad40` · 2 RTTI vftables, 63 slots · flags: vtable-base-only, rtti-vftables

> // effectobject.h - CEffectObject (efd RTTI "CEffectObject", class id 0x06200082): a GameObject that plays a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `int` | `m_nOwnerId` | id of the owning actor in the WorldService |
| +0x144 | `int` | `m_pad_144` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEffectObject` | `0x140a537a0` | `virtual ~CEffectObject()` |
| 12 | own | `vfunc_12` | `0x140a53cf0` | `virtual void vfunc_12()` |
| 21 | own | `vfunc_21` | `0x140a53b70` | `virtual void vfunc_21(efd:`<br>`:Point3 kDir)` |
| 53 | own | `vfunc_53` | `0x140a53d30` | `virtual void vfunc_53(`<br>`float f)` |

### Vftable `0x142dc86f0` · subobject +0x0 · 57 slots

COL `0x143259e90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x140a54060` | `CEffectObject::TypeCast` | - |
| 5 | `0x140a54010` | `CEffectObject::TypeCast` | - |
| 6 | `0x140a53f70` | `CEffectObject::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140a53f10` | `CEffectObject::~CEffectObject` | yes |
| 9 | `0x14123b8d0` | `GameObject::vfunc_9` | yes |
| 10 | `0x14123b970` | `GameObject::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x140a53cf0` | `CEffectObject::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14123ba60` | `GameObject::vfunc_14` | yes |
| 15 | `0x14123bb10` | `GameObject::vfunc_15` | yes |
| 16 | `0x14123bb20` | `GameObject::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14123c120` | `GameObject::vfunc_18` | yes |
| 19 | `0x14123c150` | `GameObject::vfunc_19` | yes |
| 20 | `0x14123c1c0` | `GameObject::vfunc_20` | yes |
| 21 | `0x140a53b70` | `CEffectObject::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14123c5c0` | `GameObject::vfunc_23` | yes |
| 24 | `0x1409f3020` | `GameObject::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14123c740` | `GameObject::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14123cb90` | `GameObject::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14123d220` | `GameObject::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x140a53d30` | `CEffectObject::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |

### Vftable `0x142dc88c0` · subobject +0x8 · 6 slots

COL `0x143259f28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a53f00` | `CEffectObject::~CEffectObject` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14123d620` | `GameObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CEffectObject@@6BIBase@efd@@@`, `??_7CEffectObject@@6BCallbackObject@NiActorManager@@@`

## CEffectParam

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142eba118` · source `src/ms2/client/ms2/effectparam.h:135` · status partial

RTTI `CEffectParam` · TD `0x143a68c78` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | ctor arg |
| +0x20 | `CString` | `m_str20` | (used in the vfunc_2 warning) |
| +0x28 | `float` | `m_fStartDelay` | "startDelay" |
| +0x2c | `float` | `m_fDuration` | "duration" |
| +0x30 | `bool` | `m_b30` | attribute name at 0x142eb9ee0 |
| +0x31 | `bool` | `m_bOffSkip` | "offSkip" |
| +0x32 | `bool` | `m_bOnlyCasterMyPC` | "onlyCasterMyPC" |
| +0x33 | `bool` | `m_bOnlyTargetMyPC` | "onlyTargetMyPC" |
| +0x34 | `int` | `m_nLodSkipLevel` | "lodSkipLevel" |
| +0x38 | `int` | `m_nGender` | "gender" (= 2: any) |
| +0x3c | `int` | `m_nJobCode` | "jobCode" |
| +0x40 | `bool` | `m_bIgnoreOptimize` | "ignoreOptimize" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEffectParam` | `0x140987960` | `virtual ~CEffectParam() =`<br>`default` |
| 1 | own | `vfunc_1` | `0x1411a0290` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 2 | own | `vfunc_2` | `0x1411a03d0` | `virtual bool vfunc_2()` |
| 3 | own | `vfunc_3` | `0x14119e920` | `virtual bool vfunc_3()` |
| 4 | own | `vfunc_4` | `0x14119e930` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x1411a0480` | `virtual bool vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x1411a04a0` | `virtual CEffectPtr vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x14119e940` | `virtual bool vfunc_7(`<br>`Unk_EffectTarget* p)` |

### Vftable `0x142eba118` · subobject +0x0 · 8 slots

COL `0x14328a088` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411a1db0` | `CEffectParam::~CEffectParam` | yes |
| 1 | `0x1411a0290` | `CEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x1411a04a0` | `CEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CEffectParam@@6B@`

## CEffectService

**class** · size 0x1d0 (pin) · bases `efd::ISystemService`, `IWorldServiceCallback`, `TSingleton<CEffectService>` (source) · vftable `0x142ebb8b8` (base subobject) · source `src/ms2/client/ms2/effectservice.h:232` · status partial

RTTI `CEffectService` · TD `0x143a83518` · 3 RTTI vftables, 25 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 24 | -1 | 0 | 0 | 64 | yes |
| 5 | `TSingleton<class`<br>`CEffectService>` | 32 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `unsigned` | `s_nLastId` |  |
| +0x30 | `NiNode**` | `m_ppRoots` | the roots of the split<br>mode (DAT_143ae2b30) |
| +0x38 | `NiNodePtr` | `m_spRoot` | "World Effect Root" |
| +0x40 | `bool` | `m_bEnabled` |  |
| +0x48 | `Unk_EsGroupMap` | `m_mapGroups` | id -> live effects |
| +0x58 | `std::list<MS2Ptr<`<br>`PendingEffect> >` | `m_listPending` |  |
| +0x68 | `ATL::CAtlList<`<br>`Unk_EsTrackedPtr>` | `m_listTracked` |  |
| +0x98 | `std::map<egf::`<br>`EntityID, NiLightPtr>` | `m_mapLights` | the light entities on<br>the roots |
| +0xa8 | `ATL::CAtlList<`<br>`CEffect*>` | `m_listLooping` | refreshed by OnTick |
| +0xd8 | `ATL::CAtlArray<`<br>`NiAVObjectPtr>` | `m_aPreloaded` |  |
| +0xf8 | `NiAVObjectPtr` | `m_spF8` |  |
| +0x100 | `efd::SmartPointer<`<br>`RainDropSystem>` | `m_spRain` |  |
| +0x108 | `unsigned` | `m_nAreaEffect` | the area effect id<br>(not initialised) |
| +0x110 | `CString` | `m_strAreaEffect` | queued area effect |
| +0x118 | `CString` | `m_strAreaEffectCur` |  |
| +0x120 | `CString` | `m_strAreaEffectNext` |  |
| +0x128 | `int` | `m_unk_128` | = 1 |
| +0x12c | `bool` | `m_bAreaEffect` |  |
| +0x130 | `int` | `m_unk_130` |  |
| +0x134 | `unsigned` | `m_nRoots` |  |
| +0x138 | `unsigned` | `m_nTick` |  |
| +0x140 | `ATL::CAtlList<`<br>`unsigned int>` | `m_list140` |  |
| +0x170 | `int` | `m_unk_170` |  |
| +0x178 | `std::map<CString,`<br>`CEffectPtr>` | `m_map178` | (not used by the own<br>code: only built and<br>destroyed; |
| +0x188 | `int` | `m_unk_188` | = 3 |
| +0x190 | `ATL::CAtlArray<`<br>`CString>` | `m_a190` |  |
| +0x1b0 | `ATL::CAtlArray<`<br>`CString>` | `m_a1b0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEffectService` | `0x1411a4650` | `virtual ~CEffectService(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1411a8070` | `virtual void vfunc_1(int`<br>`nMap)` |
| 2 | own | `GetDisplayName` | `0x1411a47e0` | `virtual const char*`<br>`GetDisplayName() const` |
| 3 | own | `vfunc_3` | `0x1411a8210` | `virtual void vfunc_3(int`<br>`nMap)` |
| 4 | own | `OnPreInit` | `0x1411a9260` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 5 | own | `OnInit` | `0x1411a92f0` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 6 | own | `OnTick` | `0x1411a9e90` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 7 | own | `OnShutdown` | `0x1411aa690` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142ebb8b8` · subobject +0x0 · 16 slots

COL `0x14328a598` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411b1820` | `CEffectService::DeleteThis` | - |
| 1 | `0x1411b2700` | `CEffectService::IncRefCount` | - |
| 2 | `0x1411b17e0` | `CEffectService::DecRefCount` | - |
| 3 | `0x1411b1f10` | `CEffectService::GetRefCount` | - |
| 4 | `0x1411b3150` | `CEffectService::TypeCast` | - |
| 5 | `0x1411b3100` | `CEffectService::TypeCast` | - |
| 6 | `0x1411b1b70` | `CEffectService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1411b1370` | `CEffectService::~CEffectService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1411a9260` | `CEffectService::OnPreInit` | yes |
| 12 | `0x1411a92f0` | `CEffectService::OnInit` | yes |
| 13 | `0x1411a9e90` | `CEffectService::OnTick` | yes |
| 14 | `0x1411aa690` | `CEffectService::OnShutdown` | yes |
| 15 | `0x1411a47e0` | `CEffectService::GetDisplayName` | yes |

### Vftable `0x142ebb940` · subobject +0x18 · 8 slots

COL `0x14328a6b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x1411a8070` | `CEffectService::vfunc_1` | yes |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x1411a8210` | `CEffectService::vfunc_3` | yes |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

### Vftable `0x142ebb988` · subobject +0x20 · 1 slots

COL `0x14328a6d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411b0eb8` | `CEffectService::~CEffectService` | yes |

Vftable symbol(s): `??_7CEffectService@@6BISystemService@efd@@@`, `??_7CEffectService@@6BIWorldServiceCallback@@@`, `??_7CEffectService@@6B?$TSingleton@VCEffectService@@@@@`

## CEmotionData

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142ebce30` · source `src/ms2/client/ms2/emotiondata.h:34` · status partial

RTTI `CEmotionData` · TD `0x143a83a48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <emotion name faceName equiphide isTool> element. RTTI CEmotionData, 0x90 bytes (operator new 0x1411bd5c0),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strFaceName` | "faceName" |
| +0x20 | `CString` | `m_strName` | "name" (the key in the<br>group) |
| +0x28 | `bool` | `m_bEquipHide` | "equiphide" |
| +0x30 | `MS2Ptr<`<br>`CTextureAnimationData>` | `m_spTextureAni` | <textureani> |
| +0x40 | `ATL::CAtlArray<`<br>`CString>` | `m_effects` | <effect file> |
| +0x60 | `bool` | `m_bTool` | "isTool" |
| +0x68 | `CString` | `m_anims[5]` | <anim name>, <idleAnim<br>name>, <boreAnim name><br>(up to 3, ',') |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEmotionData` | `0x1411bcc20` | `virtual ~CEmotionData()` |

### Vftable `0x142ebce30` · subobject +0x0 · 1 slots

COL `0x14328acb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c02d0` | `CEmotionData::~CEmotionData` | yes |

Vftable symbol(s): `??_7CEmotionData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:247`

## CEmotionGroup

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142ebce40` · source `src/ms2/client/ms2/emotiondata.h:63` · status full

RTTI `CEmotionGroup` · TD `0x143a83a70` · 1 RTTI vftables, 4 slots · 4 recovered slots · flags: rtti-vftables

> // The emotions of one model. RTTI CEmotionGroup, 0x60 bytes, vftable 0x142ebce40 (4 slots). The dtor is implicit

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CEmotionDataMap` | `m_emotions` | name -> emotion |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetItemCode` | `0x1411bd8d0` | `virtual CString GetItemCode()` |
| 2 | own | `Find` | `0x1411bd920` | `virtual MS2Ptr<CEmotionData>`<br>`Find(const CString& strName)` |
| 3 | own | `GetNames` | `0x1411bd9e0` | `virtual void GetNames(std::`<br>`vector<CString>& names)` |

### Vftable `0x142ebce40` · subobject +0x0 · 4 slots

COL `0x14328ad38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c0310` | `CEmotionGroup::~CEmotionGroup` | - |
| 1 | `0x1411bd8d0` | `CEmotionGroup::GetItemCode` | yes |
| 2 | `0x1411bd920` | `CEmotionGroup::Find` | yes |
| 3 | `0x1411bd9e0` | `CEmotionGroup::GetNames` | yes |

Vftable symbol(s): `??_7CEmotionGroup@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:248`, `src/ms2/client/ms2/uibeautyshopdevdialog.cpp:108`

## CEmotionGroupImport

**class** · size 0x78 (pin) · bases `CEmotionGroup` (source) · vftable `0x142ebce68` · source `src/ms2/client/ms2/emotiondata.h:81` · status partial

RTTI `CEmotionGroupImport` · TD `0x143a83a98` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

> // <import name itemCode>: the group of a common file plus an item code. RTTI CEmotionGroupImport, 0x78 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEmotionGroup` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `MS2Ptr<CEmotionGroup>` | `m_spGroup` | the imported common group |
| +0x70 | `CString` | `m_strItemCode` | "itemCode" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetItemCode` | `0x1411bdb30` | `virtual CString GetItemCode()` |
| 2 | own | `Find` | `0x1411bdb80` | `virtual MS2Ptr<CEmotionData>`<br>`Find(const CString& strName)` |
| 3 | own | `GetNames` | `0x1411bdbf0` | `virtual void GetNames(std::`<br>`vector<CString>& names)` |

### Vftable `0x142ebce68` · subobject +0x0 · 4 slots

COL `0x14328adb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c0350` | `CEmotionGroupImport::~CEmotionGroupImport` | - |
| 1 | `0x1411bdb30` | `CEmotionGroupImport::GetItemCode` | yes |
| 2 | `0x1411bdb80` | `CEmotionGroupImport::Find` | yes |
| 3 | `0x1411bdbf0` | `CEmotionGroupImport::GetNames` | yes |

Vftable symbol(s): `??_7CEmotionGroupImport@@6B@`

## CEmotionManager

**class** · size 0x2c0 (pin) · bases `TSingleton<CEmotionManager>`, `CValidData<CEmotionManager>` (source) · vftable `0x142ebceb0` (base subobject) · source `src/ms2/client/ms2/emotiondata.h:136` · status partial

RTTI `CEmotionManager` · TD `0x143a83a20` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // RTTI CEmotionManager, 0x2c0 bytes. Bases: TSingleton<CEmotionManager> at +0x0 (s_instance DAT_143ab6dc8, vftable

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CEmotionManager>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CEmotionManager>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ad1ae9 |
| +0x10 | `CEmotionTable` | `m_itemTable` | "Item" |
| +0x168 | `CEmotionTable` | `m_npcTable` | "Npc" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEmotionManager` | `0x1411bf100` | `virtual ~CEmotionManager(`<br>`)` |

### Vftable `0x142ebceb0` · subobject +0x0 · 1 slots

COL `0x14328ae40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c0390` | `CEmotionManager::~CEmotionManager` | yes |

### Vftable `0x142ebcec0` · subobject +0x8 · 1 slots

COL `0x14328af90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c0240` | `CEmotionManager::~CEmotionManager` | yes |

Vftable symbol(s): `??_7CEmotionManager@@6B?$TSingleton@VCEmotionManager@@@@@`, `??_7CEmotionManager@@6B?$CValidData@VCEmotionManager@@@@@`

*Other unit-local views:* `src/ms2/client/ms2/mainsystem.cpp:48`

## CEmotionTable

**class** · size 0x158 (pin) · vftable unknown · source `src/ms2/client/ms2/emotiondata.h:101` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CEmotionGroupNameMap` | `m_commonGroups` | common file name -> group |
| +0x48 | `CLockCriticalSection` | `m_lock` |  |
| +0x78 | `CEmotionGroupIdMap` | `m_groups` | model id -> group |
| +0xc0 | `CString` | `m_strType` | "Item" / "Npc" |
| +0xc8 | `CEmotionIdCacheMap` | `m_idCache` |  |
| +0x110 | `CEmotionNameCacheMap` | `m_nameCache` |  |

## CEmptyCinematicComponent

**class** · size 0x38 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6ec0` · source `src/ms2/client/ms2/cinematiccomponent.h:261` · status partial

RTTI `CEmptyCinematicComponent` · TD `0x143a82348` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEmptyCinematicComponent` | `0x141081850` | `virtual`<br>`~CEmptyCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141081880` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082dc0` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x1410818a0` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6ec0` · subobject +0x0 · 6 slots

COL `0x143287480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082800` | `CEmptyCinematicComponent::`<br>`~CEmptyCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x141081880` | `CEmptyCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082dc0` | `CEmptyCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x1410818a0` | `CEmptyCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CEmptyCinematicComponent@@6B@`

## CEntityHider

**class** · size 0x38 (pin) · bases `CEntityShower` (source) · vftable `0x142db42d8` · source `src/ms2/client/ms2/alphaanimation.h:175` · status partial

RTTI `CEntityHider` · TD `0x143a68ff8` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEntityShower` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEntityHider` | - | `virtual ~CEntityHider() = default` |
| 2 | own | `vfunc_2` | - | `virtual bool vfunc_2()` |

### Vftable `0x142db42d8` · subobject +0x0 · 3 slots

COL `0x1432554f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098d3c0` | `CEntityHider::~CEntityHider` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14098bf90` | `CEntityHider::vfunc_2` | yes |

Vftable symbol(s): `??_7CEntityHider@@6B@`

## CEntityShower

**class** · size 0x38 (pin) · bases `NiRefObject` (source) · vftable `0x142db42b8` · source `src/ms2/client/ms2/alphaanimation.h:154` · status partial

RTTI `CEntityShower` · TD `0x143a68f78` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `bool` | `m_bWasShown` |  |
| +0x14 | `float` | `m_fAlpha` |  |
| +0x18 | `TLinearInterpolator<float>*` | `m_pInterpolator` |  |
| +0x20 | `float` | `m_fEndTime` |  |
| +0x28 | `NiAVObjectPtr` | `m_spNode` |  |
| +0x30 | `egf::EntityID` | `m_idEntity` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEntityShower` | - | `virtual ~CEntityShower()` |
| 2 | own | `vfunc_2` | - | `virtual bool vfunc_2()` |

### Vftable `0x142db42b8` · subobject +0x0 · 3 slots

COL `0x143255398` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098d420` | `CEntityShower::~CEntityShower` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14098bc60` | `CEntityShower::vfunc_2` | yes |

Vftable symbol(s): `??_7CEntityShower@@6B@`

## CEntityVibrator

**class** · size 0xd8 (pin) · bases `CPtred` (source) · vftable `0x142ebd628` · source `src/ms2/client/ms2/entityvibrator.h:18` · status partial

RTTI `CEntityVibrator` · TD `0x143a83c10` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // entityvibrator.h - CEntityVibrator (RTTI .?AVCEntityVibrator@@, 0xd8 bytes, CPtred): shakes a world entity (a prop that

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<egf::`<br>`Entity>` | `m_entity` |  |
| - | `float` | `m_20` | frequency |
| - | `float` | `m_24` | amplitude |
| - | `float` | `m_28` | amplitude floor (0..1) |
| - | `unsigned` | `m_2c` | start time |
| - | `unsigned` | `m_30` | spawn time |
| - | `unsigned` | `m_34` | end time |
| - | `unsigned` | `m_38` | fade start time |
| +0x3c | `Vector3` | `m_3c` | shake direction |
| - | `Vector3` | `m_48` | rest position |
| - | `Vector3` | `m_54` | rest rotation |
| - | `int` | `m_60` | sign of the last sample |
| - | `float` | `m_64` | phase |
| +0x68 | `NxActor*` | `m_68` | physics actor |
| +0x70 | `Vector3` | `m_70` | impact point |
| - | `int` | `m_7c` | physics mode |
| - | `int` | `m_80` |  |
| - | `int` | `m_84` |  |
| - | `int` | `m_88` |  |
| - | `unsigned` | `m_8c` |  |
| - | `unsigned` | `m_90` |  |
| - | `unsigned` | `m_94` |  |
| +0x98 | `Vector3` | `m_98` | box size |
| +0xa4 | `float` | `m_a4` | scale |
| - | `bool` | `m_a8` |  |
| - | `bool` | `m_a9` |  |
| - | `bool` | `m_aa` |  |
| - | `bool` | `m_ab` |  |
| +0xac | `Vector3` | `m_ac` | last position written |
| - | `Vector3` | `m_b8` | last rotation written |
| - | `int` | `m_c4` |  |
| +0xc8 | `CString` | `m_c8` | model name |
| +0xd0 | `unsigned char` | `m_d0` | mode |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEntityVibrator` | `0x1411cb9f0` | `virtual ~CEntityVibrator(`<br>`)` |

### Vftable `0x142ebd628` · subobject +0x0 · 1 slots

COL `0x14328b208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411ce030` | `CEntityVibrator::~CEntityVibrator` | yes |

Vftable symbol(s): `??_7CEntityVibrator@@6B@`

## CEquipItem

**class** · size 0xb0 (pin) · bases `CPtred` (source) · vftable `0x142ebe698` · source `src/ms2/client/ms2/equipitem.h:25` · status partial

RTTI `CEquipItem` · TD `0x143a83f88` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // equipitem.h - CEquipItem (RTTI .?AVCEquipItem@@, CPtred-derived, 0xb0 bytes, vftable 0x142ebe698 with the dtor only,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PC*` | `m_pPC` |  |
| +0x20 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0x30 | `ATL::CAtlList<MS2Ptr<`<br>`CEquipModel> >` | `m_models` | (ctor 0x1411de210) |
| +0x60 | `ATL::CAtlList<MS2Ptr<`<br>`CEquipItem> >` | `m_linkedItems` | worn along with this one<br>(ctor 0x140884ed0) |
| +0x90 | `int` | `m_bUgcPending` |  |
| +0x94 | `int` | `m_bTagsDirty` |  |
| +0x98 | `CString` | `m_strUgcFile` |  |
| +0xa0 | `MS2Ptr<`<br>`CItemUgcMeshContainer>` | `m_spUgcMeshes` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEquipItem` | `0x1411dbe30` | `virtual ~CEquipItem()` |

### Vftable `0x142ebe698` · subobject +0x0 · 1 slots

COL `0x14328b808` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411de450` | `CEquipItem::~CEquipItem` | yes |

Vftable symbol(s): `??_7CEquipItem@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/caprotationcontroller.cpp:86`, `src/ms2/client/ms2/clonepc.cpp:121`, `src/ms2/client/ms2/itemcustomizecontroller_1.cpp:64`, `src/ms2/client/ms2/itemcustomizecontroller_1b.cpp:39`, `src/ms2/client/ms2/itemcustomizecontroller_3.cpp:42`, `src/ms2/client/ms2/itemugcmesh.cpp:78`, `src/ms2/client/ms2/makeupcontroller.cpp:48`, `src/ms2/client/ms2/nifmodel.cpp:24`, `src/ms2/client/ms2/petslot.cpp:50`, `src/ms2/client/ms2/uimyinfodialog.cpp:121`, `src/ms2/client/ms2/uitalkcinematic.cpp:854`, `src/ms2/unnamed/unit_14129cfa0_itemremakeoptiondialog.cpp:90`

## CEquipment

**class** · size 0x198 (pin) · bases `Unk_CuttingTarget` (source) · vftable unknown · source `src/ms2/client/ms2/equipment.h:85` · status full

RTTI `names` · flags: placeholder-name, offsets-incomplete

> // equipment.h - CEquipment (no vtable, 0x198 bytes, held by value at PC+0xde0; RTTI names it through

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_00` |  |
| +0x04 | `int` | `m_04` |  |
| +0x08 | `PC*` | `m_pPC` |  |
| +0x10 | `ATL::CRBMap<`<br>`Unk_EquipSlotId, MS2Ptr<`<br>`CEquipmentSlot> >` | `m_slots` | 20 slots keyed by index |
| +0x40 | `efd::SmartPointer<`<br>`IEquipmentCutting>` | `m_spCutting` | a CPriortyCutting |
| - | `int` | `m_48` |  |
| - | `int` | `m_4c` |  |
| - | `int` | `m_50` |  |
| - | `int` | `m_54` |  |
| - | `int` | `m_58` |  |
| +0x5c | `bool` | `m_5c` |  |
| +0x5d | `bool` | `m_bOptimize` |  |
| - | `bool` | `m_5e` |  |
| - | `bool` | `m_5f` |  |
| +0x60 | `bool` | `m_bSetDirty` | (no ctor store) |
| +0x64 | `int` | `m_64` |  |
| +0x68 | `ATL::CAtlArray<efd::`<br>`SmartPointer<NiMesh> >` | `m_meshes68` |  |
| +0x88 | `ATL::CAtlArray<efd::`<br>`SmartPointer<NiMesh> >` | `m_meshes88` |  |
| +0xa8 | `AdditionalCliList::`<br>`StatMap` | `m_skillStats` | (17, .75, .25, 2.25, 10) |
| +0xf0 | `AdditionalCliList::`<br>`StatMap` | `m_effectStats` |  |
| +0x138 | `std::vector<MS2Ptr<`<br>`Equipment::`<br>`SetEffectInfo> >` | `m_setEffects` | 3 groups |
| +0x150 | `bool` | `m_bHasSetName` |  |
| +0x158 | `CString` | `m_strSetName` |  |
| +0x160 | `Unk_IntervalTimer` | `m_updateTimer` |  |
| +0x168 | `std::map<`<br>`Unk_EquipAttrType, int>` | `m_attrs` |  |
| +0x178 | `std::map<SAType, int>` | `m_abilities` |  |
| +0x188 | `MS2Ptr<`<br>`CEquipmentSlotLayerInfo>` | `m_spLayerInfo` | new<br>CEquipmentSlotLayerInfo(2) |

## CEquipmentSlot

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142ec0258` · source `src/ms2/client/ms2/equipment.h:53` · status partial

RTTI `CEquipmentSlot` · TD `0x143a84140` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // items in, the set item effects and the special ability totals of the worn items. Also CEquipmentSlot (RTTI, 0x80),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nIndex` |  |
| +0x20 | `ATL::CRBMap<CString,`<br>`MS2Ptr<ReplaceObject> >` | `m_replaced` | mesh name -> swapped part<br>(block size 10) |
| +0x50 | `std::vector<MS2Ptr<`<br>`CEquipItem> >` | `m_items` | 6 layers |
| +0x68 | `std::vector<int>` | `m_bShown` | 6 layers |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEquipmentSlot` | `0x1411df670` | `virtual ~CEquipmentSlot(`<br>`)` |

### Vftable `0x142ec0258` · subobject +0x0 · 1 slots

COL `0x14328b908` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411f8560` | `CEquipmentSlot::~CEquipmentSlot` | yes |

Vftable symbol(s): `??_7CEquipmentSlot@@6B@`

## CEquipModel

**class** · size 0x118 (pin) · bases `CPtred` (source) · vftable `0x142ec0ef8` · source `src/ms2/client/ms2/equipmodel.h:43` · status full

RTTI `CEquipModel` · TD `0x143a84218` · 1 RTTI vftables, 33 slots · 33 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `void*` | `m_unk_18` | ctor arg 2 |
| +0x20 | `void*` | `m_unk_20` | ctor arg 3 |
| +0x28 | `MS2Ptr<`<br>`Unk_EquipModelOwner>` | `m_spOwner` |  |
| +0x38 | `CString` | `m_str38` | = "" |
| +0x40 | `int` | `m_nState` | (CNifModel vfunc_6 sets 1,<br>vfunc_9 returns it) |
| +0x44 | `float` | `m_fScale44` | = 1.0 |
| +0x48 | `NiPoint3` | `m_pos48` | = ZERO |
| +0x54 | `NiPoint3` | `m_pos54` | = ZERO |
| +0x60 | `NiPoint3` | `m_pos60` | = ZERO |
| +0x6c | `NiPoint3` | `m_pos6c` | = ZERO |
| +0x78 | `ATL::CAtlMap<`<br>`Unk_EquipEffectSlot, int>` | `m_map78` |  |
| +0xc0 | `ATL::CRBMap<CString,`<br>`int>` | `m_listC0` |  |
| +0xf0 | `NiAVObjectPtr` | `m_unk_f0` | loaded scene root<br>(SmartPointer<NiAVObject><br>ctor 0x14097eba0, dtor<br>0x1405a85c0) |
| +0xf8 | `std::set<NiAVObjectPtr>` | `m_unk_f8` |  |
| +0x108 | `NiNodePtr` | `m_spNode` | (NiPointer ctor<br>0x1409f7170, dtor<br>0x1409f74b0) |
| +0x110 | `bool` | `m_b110` |  |
| +0x111 | `bool` | `m_b111` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CEquipModel` | `0x1411ffcb0` | `virtual ~CEquipModel()` |
| 4 | own | `vfunc_4` | `0x141565700` | `virtual int vfunc_4(CString`<br>`strPath) = 0` |
| 5 | own | `vfunc_5` | `0x1411ffdd0` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual int vfunc_6() = 0` |
| 7 | own | `vfunc_7` | - | `virtual int vfunc_7() = 0` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8() = 0` |
| 9 | own | `vfunc_9` | - | `virtual int vfunc_9() = 0` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10() = 0` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11() = 0` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12() = 0` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13() = 0` |
| 14 | own | `vfunc_14` | - | `virtual void* vfunc_14() = 0` |
| 15 | own | `vfunc_15` | - | `virtual int vfunc_15() = 0` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16() = 0` |
| 17 | own | `vfunc_17` | `0x1411ffe70` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18() = 0` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(double`<br>`fTime) = 0` |
| 20 | own | `vfunc_20` | `0x1411fff90` | `virtual int vfunc_20()` |
| 21 | own | `vfunc_21` | `0x1411fffc0` | `virtual float vfunc_21()` |
| 22 | own | `vfunc_22` | `0x1411fffe0` | `virtual void vfunc_22(float`<br>`f)` |
| 23 | own | `vfunc_23` | `0x141200010` | `virtual NiPoint3 vfunc_23()` |
| 24 | own | `vfunc_24` | `0x141200040` | `virtual void vfunc_24(const`<br>`NiPoint3& p)` |
| 25 | own | `vfunc_25` | `0x141200070` | `virtual NiPoint3 vfunc_25()` |
| 26 | own | `vfunc_26` | `0x1412000a0` | `virtual void vfunc_26(const`<br>`NiPoint3& p)` |
| 27 | own | `vfunc_27` | `0x141200190` | `virtual void vfunc_27(const`<br>`char* psz)` |
| 28 | own | `vfunc_28` | `0x1412001f0` | `virtual void vfunc_28(void*`<br>`a, void* b, float f)` |
| 29 | own | `vfunc_29` | `0x1412001d0` | `virtual void vfunc_29(void*`<br>`a, void* b, float f)` |
| 30 | own | `vfunc_30` | `0x141200210` | `virtual void vfunc_30(void*`<br>`a, void* b, float f)` |
| 31 | own | `vfunc_31` | `0x141200b20` | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | `0x141201750` | `virtual void vfunc_32(int n)` |

### Vftable `0x142ec0ef8` · subobject +0x0 · 33 slots

COL `0x14328bd28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412058b0` | `CEquipModel::~CEquipModel` | yes |
| 1 | `0x141205e10` | `CEquipModel::GetClassDesc` | - |
| 2 | `0x141208280` | `CEquipModel::TypeCast` | - |
| 3 | `0x1412082d0` | `CEquipModel::TypeCast` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x1411ffdd0` | `CEquipModel::vfunc_5` | yes |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 17 | `0x1411ffe70` | `CEquipModel::vfunc_17` | yes |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 20 | `0x1411fff90` | `CEquipModel::vfunc_20` | yes |
| 21 | `0x1411fffc0` | `CEquipModel::vfunc_21` | yes |
| 22 | `0x1411fffe0` | `CEquipModel::vfunc_22` | yes |
| 23 | `0x141200010` | `CEquipModel::vfunc_23` | yes |
| 24 | `0x141200040` | `CEquipModel::vfunc_24` | yes |
| 25 | `0x141200070` | `CEquipModel::vfunc_25` | yes |
| 26 | `0x1412000a0` | `CEquipModel::vfunc_26` | yes |
| 27 | `0x141200190` | `CEquipModel::vfunc_27` | yes |
| 28 | `0x1412001f0` | `CEquipModel::vfunc_28` | yes |
| 29 | `0x1412001d0` | `CEquipModel::vfunc_29` | yes |
| 30 | `0x141200210` | `CEquipModel::vfunc_30` | yes |
| 31 | `0x141200b20` | `CEquipModel::vfunc_31` | yes |
| 32 | `0x141201750` | `CEquipModel::vfunc_32` | yes |

Vftable symbol(s): `??_7CEquipModel@@6B@`

## cErrorHandler

**class** · size 0x8 (scan) · bases `iErrorHandler` (source) · vftable `0x142f49578` · source `src/ms2/client/ms2/pathengine/buildfromphysx.cpp:123` · status partial

RTTI `cErrorHandler` · TD `0x143a92768` · 1 RTTI vftables, 2 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `iErrorHandler` | 0 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x142f49578` · subobject +0x0 · 2 slots

COL `0x1432adf20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141646150` | `cErrorHandler::~cErrorHandler` | - |
| 1 | `0x141648ae0` | `cErrorHandler::handle` | - |

Vftable symbol(s): `??_7cErrorHandler@@6B@`

## CErrorNotificationDlg

**class** · size 0x178 (pin) · bases `CDialogEx` (source) · vftable `0x142e2cb38` · source `src/ms2/client/ms2/memorydepletiondlg.h:38` · status partial

RTTI `CErrorNotificationDlg` · TD `0x143a760d8` · 1 RTTI vftables, 101 slots · flags: no-fields, rtti-vftables

> // browser. CErrorNotificationDlg (RTTI .?AVCErrorNotificationDlg@@) is the plain notification dialog of resource

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDialogEx` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CDialog` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CErrorNotificationDlg` | `0x140d53800` | `virtual`<br>`~CErrorNotificationDlg(`<br>`)` |
| 66 | own | `DoDataExchange` | `0x140d53850` | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |

### Vftable `0x142e2cb38` · subobject +0x0 · 101 slots

COL `0x143270028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d53780` | `CErrorNotificationDlg::GetRuntimeClass` | - |
| 1 | `0x140d538f0` | `CErrorNotificationDlg::`<br>`~CErrorNotificationDlg` | yes |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x142748b50` | `FUN_142748b50` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x140d538b0` | `CErrorNotificationDlg::GetMessageMap` | - |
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
| 63 | `0x142748c10` | `FUN_142748c10` | - |
| 64 | `0x142748a66` | `FUN_142748a66` | - |
| 65 | `0x142748a6c` | `FUN_142748a6c` | - |
| 66 | `0x140d53850` | `CErrorNotificationDlg::DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748ca0` | `FUN_142748ca0` | - |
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
| 85 | `0x142748b56` | `FUN_142748b56` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748b5c` | `FUN_142748b5c` | - |
| 90 | `0x142748b62` | `FUN_142748b62` | - |
| 91 | `0x14098a410` | `CDialog::Create` | - |
| 92 | `0x142748b0e` | `FUN_142748b0e` | - |
| 93 | `0x142748b1a` | `FUN_142748b1a` | - |
| 94 | `0x142748b14` | `FUN_142748b14` | - |
| 95 | `0x142748b26` | `FUN_142748b26` | - |
| 96 | `0x142748b2c` | `FUN_142748b2c` | - |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

Vftable symbol(s): `??_7CErrorNotificationDlg@@6B@`

## CExpEffectInfo

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142ece038` · source `src/ms2/client/ms2/getexp.h:15` · status full

RTTI `CExpEffectInfo` · TD `0x143a85230` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `void*` | `m_pOwner` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `unsigned int` | `m_hEffect` | effect-manager handle, 0 =<br>none |
| - | `int` | `m_pad_28` |  |
| - | `int` | `m_pad_2c` |  |
| +0x30 | `efd::SmartPointer<`<br>`NiNode>` | `m_spNode` | the orb's NiNode |
| +0x38 | `Vector3` | `m_ptPos` | current position |
| +0x44 | `float` | `m_fElapsed` |  |
| +0x48 | `Unk_NiMatrix3` | `m_rot` | orientation |
| +0x6c | `float` | `m_fProgress` | distance / total |
| +0x70 | `float` | `m_fTotal` | total travel distance<br>(scaled, clamped) |
| +0x74 | `Vector3` | `m_ptTarget` | where it flies to (the<br>player) |
| +0x80 | `Vector3` | `m_ptSource` | where it started (the<br>monster) |
| +0x8c | `int` | `m_nState` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CExpEffectInfo` | `0x141272760` | `virtual ~CExpEffectInfo(`<br>`)` |

### Vftable `0x142ece038` · subobject +0x0 · 1 slots

COL `0x14328e320` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141273f50` | `CExpEffectInfo::~CExpEffectInfo` | yes |

Vftable symbol(s): `??_7CExpEffectInfo@@6B@`

## CFarmingCubeObject

**class** · size 0xc8 (pin) · bases `CHomemadeCubeObject` (source) · vftable `0x142ec4fc0` (base subobject) · source `src/ms2/client/ms2/functioncubeobject.h:378` · status partial

RTTI `CFarmingCubeObject` · TD `0x143a84890` · 2 RTTI vftables, 24 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CHomemadeCubeObject` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CFunctionCubeObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CGlobalKeyTextCallback` | 24 | -1 | 0 | 1 | 64 | - |
| 5 | `NiActorManager::`<br>`CallbackObject` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFarmingCubeObject` | `0x14122a730` | `virtual`<br>`~CFarmingCubeObject()` |
| 2 | own | `vfunc_2` | `0x14122a770` | `virtual int vfunc_2(`<br>`Unk_Entity* pEntity,`<br>`const Unk_FcRow* pRow,`<br>`int nCubeId, __int64`<br>`nArg, CubeItemInfo*`<br>`pItem)` |
| 6 | own | `vfunc_6` | `0x14122a900` | `virtual CStringW`<br>`vfunc_6()` |
| 16 | own | `vfunc_16` | `0x14122b040` | `virtual int vfunc_16(`<br>`)` |
| 17 | own | `vfunc_17` | `0x14122b060` | `virtual int vfunc_17(`<br>`)` |

### Vftable `0x142ec4fc0` · subobject +0x0 · 18 slots

COL `0x14328cec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e1c0` | `CFarmingCubeObject::~CFarmingCubeObject` | yes |
| 1 | `0x1412255c0` | `CFunctionCubeObject::vfunc_1` | yes |
| 2 | `0x14122a770` | `CFarmingCubeObject::vfunc_2` | yes |
| 3 | `0x1412284c0` | `CHomemadeCubeObject::vfunc_3` | yes |
| 4 | `0x1412284d0` | `CHomemadeCubeObject::vfunc_4` | yes |
| 5 | `0x141228620` | `CHomemadeCubeObject::vfunc_5` | yes |
| 6 | `0x14122a900` | `CFarmingCubeObject::vfunc_6` | yes |
| 7 | `0x141228720` | `CHomemadeCubeObject::vfunc_7` | yes |
| 8 | `0x141228810` | `CHomemadeCubeObject::vfunc_8` | yes |
| 9 | `0x1412266c0` | `CFunctionCubeObject::vfunc_9` | yes |
| 10 | `0x141226730` | `CFunctionCubeObject::vfunc_10` | yes |
| 11 | `0x141228e40` | `CHomemadeCubeObject::vfunc_11` | yes |
| 12 | `0x141226a90` | `CFunctionCubeObject::vfunc_12` | yes |
| 13 | `0x141228640` | `CHomemadeCubeObject::vfunc_13` | yes |
| 14 | `0x141226b20` | `CFunctionCubeObject::vfunc_14` | yes |
| 15 | `0x141228680` | `CHomemadeCubeObject::vfunc_15` | yes |
| 16 | `0x14122b040` | `CFarmingCubeObject::vfunc_16` | yes |
| 17 | `0x14122b060` | `CFarmingCubeObject::vfunc_17` | yes |

### Vftable `0x142ec5058` · subobject +0x18 · 6 slots

COL `0x14328cf60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e10c` | `CFarmingCubeObject::~CFarmingCubeObject` | yes |
| 1 | `0x140997f20` | `CGlobalKeyTextCallback::AnimActivated` | yes |
| 2 | `0x140997f40` | `CGlobalKeyTextCallback::AnimDeactivated` | yes |
| 3 | `0x140997f60` | `CGlobalKeyTextCallback::AnimCompleted` | yes |
| 4 | `0x140997f80` | `CGlobalKeyTextCallback::TextKeyEvent` | yes |
| 5 | `0x141226d70` | `CFunctionCubeObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CFarmingCubeObject@@6BCPtred@@@`, `??_7CFarmingCubeObject@@6BCGlobalKeyTextCallback@@@`

## CFieldDataCli

**class** · size 0x260 (pin) · bases `CFieldData` (source) · vftable `0x142dc8fb0` · source `src/ms2/client/ms2/fielddatacli.h:40` · status partial

RTTI `CFieldDataCli` · TD `0x143a6ad68` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CFieldData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CObjectCount<class`<br>`CFieldData>` | 24 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x160 | `MS2Ptr<CMinimap>` | `m_spMinimap` |  |
| +0x170 | `NiPoint3` | `m_vecDummyTargetPos` | <camera dummyTargetPos> |
| +0x17c | `Unk_Vec3Cli` | `m_vecUnk17c` |  |
| +0x188 | `unsigned` | `m_nBgmId` | <bgm id> |
| +0x18c | `unsigned` | `m_nBgmParam` |  |
| +0x190 | `float` | `m_fBgmValue` |  |
| +0x194 | `unsigned` | `m_nBossBgmId` |  |
| +0x198 | `unsigned` | `m_nBossBgmParam` |  |
| +0x19c | `float` | `m_fBossBgmValue` |  |
| +0x1a0 | `CString` | `m_strEnterSystemSound` |  |
| +0x1a8 | `CString` | `m_strBgMask` | <ui bgMask> |
| +0x1b0 | `CString` | `m_strBgDay` | <clientProperty bgDay> |
| +0x1b8 | `int` | `m_nVScroll` |  |
| +0x1bc | `int` | `m_nHScroll` |  |
| +0x1c0 | `int` | `m_nUseEffLight` |  |
| +0x1c4 | `int` | `m_nFieldName` |  |
| +0x1c8 | `int` | `m_nEffectLOD` |  |
| +0x1cc | `int` | `m_nInstancingGrid` |  |
| +0x1d0 | `CString` | `m_strMapEffectId` |  |
| +0x1d8 | `bool` | `m_bFastGlow` | <optimize fastglow> |
| +0x1dc | `int` | `m_nFastShimmer` |  |
| +0x1e0 | `int` | `m_nGlobalNameTag` |  |
| +0x1e4 | `int` | `m_nShowHitEffect` |  |
| +0x1e8 | `int` | `m_nApplyCameraOption` |  |
| +0x1ec | `float` | `m_fCameraExtraDistance` |  |
| +0x1f0 | `bool` | `m_bNoSkipFrame` |  |
| +0x1f4 | `float` | `m_fFov` | <fov value> |
| +0x1f8 | `int` | `m_nUseDummyTarget` | <camera usedummytarget> |
| +0x1fc | `bool` | `m_bUnk1fc` |  |
| +0x1fd | `bool` | `m_bFog` | set when the xblock has<br><fog> |
| +0x200 | `unsigned` | `m_nFogColor` |  |
| +0x204 | `float` | `m_fFogNear` |  |
| +0x208 | `float` | `m_fFogFar` |  |
| +0x20c | `bool` | `m_bHeightFog` |  |
| +0x210 | `unsigned` | `m_nHeightFogColor` |  |
| +0x214 | `float` | `m_fHeightFogUpper` |  |
| +0x218 | `float` | `m_fHeightFogLower` |  |
| +0x21c | `float` | `m_fHeightFogPercentage` |  |
| +0x220 | `bool` | `m_bHdr` | set when <hdr> exists |
| +0x224 | `float` | `m_fHdrThreshold` |  |
| +0x228 | `float` | `m_fHdrOffset` |  |
| +0x22c | `float` | `m_fHdrMiddleGray` |  |
| +0x230 | `float` | `m_fHdrBloomScale` |  |
| +0x234 | `float` | `m_fHdrGlowScale` |  |
| +0x238 | `bool` | `m_bUnk238` |  |
| +0x23c | `float` | `m_fCameraDistance` |  |
| +0x240 | `float` | `m_fCameraVAngle` |  |
| +0x244 | `float` | `m_fZoomOutHeightOffset` |  |
| +0x248 | `float` | `m_fZoomInHeightOffset` |  |
| +0x24c | `bool` | `m_bUseFileSetting` |  |
| +0x250 | `float` | `m_fShadowIntensity` |  |
| +0x254 | `float` | `m_fShadowSimple` |  |
| +0x258 | `int` | `m_nShadowOptionHighLevel` |  |
| - | `int` | `m_pad25c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFieldDataCli` | `0x140a54540` | `virtual ~CFieldDataCli()` |
| 1 | own | `vfunc_1` | `0x140a55500` | `virtual bool vfunc_1(`<br>`Unk_140165cf0* node)` |

### Vftable `0x142dc8fb0` · subobject +0x0 · 3 slots

COL `0x143259fd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a56fb0` | `CFieldDataCli::~CFieldDataCli` | yes |
| 1 | `0x140a55500` | `CFieldDataCli::vfunc_1` | yes |
| 2 | `0x1403757a0` | `CFieldData::vfunc_2` | yes |

Vftable symbol(s): `??_7CFieldDataCli@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ridee.cpp:173`, `src/ms2/unnamed/unit_1413a9df0.cpp:69`

## cFileOutputStream

**class** · size 0x10 (scan) · bases `iOutputStream` (source) · vftable `0x142f49478` · source `src/ms2/client/ms2/pathengine/buildfromphysx.cpp:50` · status partial

RTTI `cFileOutputStream` · TD `0x143a92740` · 1 RTTI vftables, 2 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `iOutputStream` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `FILE*` | `_fp` |  |

### Vftable `0x142f49478` · subobject +0x0 · 2 slots

COL `0x1432adea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141646190` | `cFileOutputStream::~cFileOutputStream` | - |
| 1 | `0x141648f30` | `cFileOutputStream::put` | - |

Vftable symbol(s): `??_7cFileOutputStream@@6B@`

## CFilePreload

**class** · size 0x210 (pin) · bases `CThread`, `TSingleton<CFilePreload>` (source) · vftable `0x142ec2420` (base subobject) · source `src/ms2/client/ms2/filepreload_1.h:33` · status partial

RTTI `CFilePreload` · TD `0x143a84318` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CFilePreload>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `ProgressCallback` | `callback` |  |
| - | `Job` | `job` |  |
| - | `int` | `stopped` |  |
| - | `int` | `preloadIds` |  |
| - | `bool` | `asynchronous` |  |
| - | `volatile int` | `initialized` |  |
| - | `int` | `dataReady` |  |
| - | `int` | `phase` |  |
| +0x48 | `CLockCriticalSection` | `stateLock` |  |
| +0x78 | `volatile int` | `state` |  |
| +0x80 | `std::set<unsigned>` | `ids` |  |
| - | `CLockCriticalSection` | `idsLock` |  |
| +0xc0 | `std::set<Unk_PreloadId>` | `itemRequests` |  |
| - | `CLockCriticalSection` | `itemLock` |  |
| +0x100 | `std::set<Unk_PreloadPath>` | `effectRequests` |  |
| - | `CLockCriticalSection` | `effectLock` |  |
| +0x140 | `std::set<Unk_PreloadPath>` | `nifRequests` |  |
| - | `CLockCriticalSection` | `nifLock` |  |
| +0x180 | `std::set<CString>` | `paths` |  |
| - | `CLockCriticalSection` | `pathLock` |  |
| +0x1c0 | `std::set<unsigned>` | `itemIds` |  |
| - | `CLockCriticalSection` | `itemIdsLock` |  |
| +0x200 | `HANDLE` | `semaphore` |  |
| - | `CWinThread*` | `backgroundThread` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFilePreload` | - | `virtual ~CFilePreload()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned vfunc_1(void*,`<br>`Unk_140659080&)` |

### Vftable `0x142ec2420` · subobject +0x0 · 2 slots

COL `0x14328c0b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412151a0` | `CFilePreload::~CFilePreload` | yes |
| 1 | `0x14120fb80` | `CFilePreload::vfunc_1` | yes |

### Vftable `0x142ec2438` · subobject +0x18 · 1 slots

COL `0x14328c1b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412150c8` | `CFilePreload::~CFilePreload` | yes |

Vftable symbol(s): `??_7CFilePreload@@6BCThread@@@`, `??_7CFilePreload@@6B?$TSingleton@VCFilePreload@@@@@`

## CFileSearcher

**class** · size 0x68 (pin) · bases `CThread`, `TSingleton<CFileSearcher>` (source) · vftable `0x142ec28e8` (base subobject) · source `src/ms2/client/ms2/filepreload_2.h:18` · status partial

RTTI `CFileSearcher` · TD `0x143a84448` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CFileSearcher>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `EntryList` | `queries` |  |
| +0x30 | `std::set<CString>` | `directories` |  |
| +0x44 | `int` | `mode` |  |
| +0x48 | `ProgressCallback` | `progress` |  |
| - | `CompletionCallback` | `complete` |  |
| +0x58 | `EntryList` | `results` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFileSearcher` | - | `virtual ~CFileSearcher()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned vfunc_1(void*,`<br>`Unk_140659080&)` |

### Vftable `0x142ec28e8` · subobject +0x0 · 2 slots

COL `0x14328c310` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121a740` | `CFileSearcher::~CFileSearcher` | yes |
| 1 | `0x1412181a0` | `CFileSearcher::vfunc_1` | yes |

### Vftable `0x142ec2900` · subobject +0x18 · 1 slots

COL `0x14328c410` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121a6f0` | `CFileSearcher::~CFileSearcher` | yes |

Vftable symbol(s): `??_7CFileSearcher@@6BCThread@@@`, `??_7CFileSearcher@@6B?$TSingleton@VCFileSearcher@@@@@`

## CFillTargetContext

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142f73328` · source `src/ms2/client/ms2/stateskill.h:53` · status full

RTTI `CFillTargetContext` · TD `0x143a963e0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PCBase*` | `m_pOwner` | the caster |
| +0x20 | `efd::Point3` | `m_ptOwner` | the caster's position |
| +0x30 | `ATL::CAtlArray<efd::`<br>`SmartPointer<GameObject>`<br>`>` | `m_arrTargets` | the picked objects |
| +0x50 | `MS2Ptr<SkillLevelData>` | `m_spLevel` | the skill source |
| +0x60 | `int` | `m_n60` | use the second query kind |
| +0x64 | `int` | `m_nMotion` |  |
| +0x68 | `int` | `m_nAttack` |  |
| +0x6c | `float` | `m_fZOffset` | the shape lookup's z<br>offset (0x141754580) |
| +0x70 | `MS2Ptr<CBaseCollision>` | `m_spCollision` | the pick shape |
| +0x80 | `unsigned` | `m_nKindFlags` | or'ed into the query kind |
| +0x84 | `int` | `m_n84` | test every anchor box |

### Vftable `0x142f73328` · subobject +0x0 · 1 slots

COL `0x1432b7898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f5d30` | `CFillTargetContext::~CFillTargetContext` | - |

Vftable symbol(s): `??_7CFillTargetContext@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/magicdata.cpp:1189`

## CFishCube

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d33d90` · source `src/ms2/client/ms2/fishcube.h:11` · status full

RTTI `CFishCube` · TD `0x143a59a08` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_id` |  |
| +0x1c | `int` | `m_a` |  |
| +0x20 | `int` | `m_b` |  |
| +0x24 | `int` | `m_c` |  |
| +0x28 | `int` | `m_d` |  |

### Vftable `0x142d33d90` · subobject +0x0 · 1 slots

COL `0x1432321d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b0cd0` | `CFishCube::~CFishCube` | - |

Vftable symbol(s): `??_7CFishCube@@6B@`

## CFishingGuideObject

**class** · size 0xe98 (pin) · bases `CGuideObject` (source) · vftable `0x142eaaa88` (base subobject) · source `src/ms2/client/ms2/cubecraft_1.h:161` · status partial

RTTI `CFishingGuideObject` · TD `0x143a825a8` · 2 RTTI vftables, 136 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGuideObject` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `PCBase` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xda8 | `Unk_FishLine` | `m_fishLine` | line effect |
| +0xe50 | `int` | `m_nEffectA` |  |
| +0xe54 | `int` | `m_nEffectB` |  |
| +0xe58 | `int` | `m_nEffectC` |  |
| +0xe60 | `ATL::CAtlArray<efd::Point3>` | `m_line` |  |
| +0xe80 | `MS2Ptr<UIBirdHead>` | `m_spBirdHead` |  |
| +0xe90 | `int` | `m_nShown` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFishingGuideObject` | `0x1410a42e0` | `virtual`<br>`~CFishingGuideObject(`<br>`)` |
| 10 | own | `vfunc_10` | `0x1410a4bc0` | `virtual int vfunc_10(`<br>`) override` |
| 11 | own | `vfunc_11` | `0x1410a4a20` | `virtual int vfunc_11(`<br>`) override` |
| 24 | own | `vfunc_24` | `0x1410a5120` | `virtual void vfunc_24(`<br>`int n) override` |
| 53 | own | `vfunc_53` | `0x1410a5330` | `virtual void vfunc_53(`<br>`float f) override` |
| 124 | own | `vfunc_124` | `0x1410a4480` | `virtual int vfunc_124(`<br>`int nOwnerId, efd::`<br>`Point3 kPos, efd::`<br>`Point3 kDir, PCBase*`<br>`pOwner) override` |
| 127 | own | `vfunc_127` | `0x1410a4720` | `virtual void`<br>`vfunc_127() override` |
| 128 | own | `vfunc_128` | `0x1410a48c0` | `virtual void`<br>`vfunc_128() override` |

### Vftable `0x142eaaa88` · subobject +0x0 · 130 slots

COL `0x143287ce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1410a7ac0` | `CFishingGuideObject::TypeCast` | - |
| 5 | `0x1410a7a70` | `CFishingGuideObject::TypeCast` | - |
| 6 | `0x1410a75d0` | `CFishingGuideObject::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1410a72a0` | `CFishingGuideObject::~CFishingGuideObject` | yes |
| 9 | `0x14166b470` | `PCBase::vfunc_9` | yes |
| 10 | `0x1410a4bc0` | `CFishingGuideObject::vfunc_10` | yes |
| 11 | `0x1410a4a20` | `CFishingGuideObject::vfunc_11` | yes |
| 12 | `0x14166b810` | `PCBase::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14166b880` | `PCBase::vfunc_14` | yes |
| 15 | `0x14166b990` | `PCBase::vfunc_15` | yes |
| 16 | `0x14166b9e0` | `PCBase::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14166c5b0` | `PCBase::vfunc_23` | yes |
| 24 | `0x1410a5120` | `CFishingGuideObject::vfunc_24` | yes |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14166bd70` | `PCBase::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14166c640` | `PCBase::vfunc_52` | yes |
| 53 | `0x1410a5330` | `CFishingGuideObject::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x14166c7d0` | `PCBase::vfunc_57` | yes |
| 58 | `0x14166c7e0` | `PCBase::vfunc_58` | yes |
| 59 | `0x14166c800` | `PCBase::vfunc_59` | yes |
| 60 | `0x14166c9b0` | `PCBase::vfunc_60` | yes |
| 61 | `0x14166ca00` | `PCBase::vfunc_61` | yes |
| 62 | `0x14166ca10` | `PCBase::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x14166cec0` | `PCBase::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x14166cef0` | `PCBase::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x14166e100` | `PCBase::vfunc_68` | yes |
| 69 | `0x14166f9f0` | `PCBase::vfunc_69` | yes |
| 70 | `0x14166fa00` | `PCBase::vfunc_70` | yes |
| 71 | `0x14166fa30` | `PCBase::vfunc_71` | yes |
| 72 | `0x14166fa60` | `PCBase::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x14166fbf0` | `PCBase::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x14166fd50` | `PCBase::vfunc_77` | yes |
| 78 | `0x14166fda0` | `PCBase::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x14166fde0` | `PCBase::vfunc_80` | yes |
| 81 | `0x14166fe20` | `PCBase::vfunc_81` | yes |
| 82 | `0x14166fe60` | `PCBase::vfunc_82` | yes |
| 83 | `0x14166fea0` | `PCBase::vfunc_83` | yes |
| 84 | `0x14166fee0` | `PCBase::vfunc_84` | yes |
| 85 | `0x14166ff20` | `PCBase::vfunc_85` | yes |
| 86 | `0x14166ff60` | `PCBase::vfunc_86` | yes |
| 87 | `0x14166ffa0` | `PCBase::vfunc_87` | yes |
| 88 | `0x14166ffe0` | `PCBase::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141670a90` | `PCBase::vfunc_90` | yes |
| 91 | `0x141670cd0` | `PCBase::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x141671620` | `PCBase::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141671b70` | `PCBase::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141673890` | `PCBase::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1416739c0` | `PCBase::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x141674020` | `PCBase::vfunc_107` | yes |
| 108 | `0x141674bf0` | `PCBase::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141674c50` | `PCBase::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x141674ec0` | `PCBase::vfunc_113` | yes |
| 114 | `0x1410a1720` | `CGuideObject::vfunc_114` | yes |
| 115 | `0x1410a1240` | `CGuideObject::vfunc_115` | yes |
| 116 | `0x1410a1190` | `CGuideObject::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x1416752f0` | `PCBase::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x141676b90` | `PCBase::vfunc_120` | yes |
| 121 | `0x1416773f0` | `PCBase::vfunc_121` | yes |
| 122 | `0x1416781c0` | `PCBase::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x1410a4480` | `CFishingGuideObject::vfunc_124` | yes |
| 125 | `0x1410a11e0` | `CGuideObject::vfunc_125` | yes |
| 126 | `0x1410a1340` | `CGuideObject::vfunc_126` | yes |
| 127 | `0x1410a4720` | `CFishingGuideObject::vfunc_127` | yes |
| 128 | `0x1410a48c0` | `CFishingGuideObject::vfunc_128` | yes |
| 129 | `0x1410a1830` | `CGuideObject::vfunc_129` | yes |

### Vftable `0x142eaaea0` · subobject +0x8 · 6 slots

COL `0x143287e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410a721c` | `CFishingGuideObject::~CFishingGuideObject` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7CFishingGuideObject@@6BIBase@efd@@@`, `??_7CFishingGuideObject@@6BCallbackObject@NiActorManager@@@`

## CFittingDollCubeGuide

**class** · size 0x20 (pin) · bases `CCubeGuideWrapper` (source) · vftable `0x142eabd60` · source `src/ms2/client/ms2/cubeguide.h:85` · status partial

RTTI `CFittingDollCubeGuide` · TD `0x143a826b0` · 1 RTTI vftables, 16 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCubeGuideWrapper` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::SmartPointer<FittingDollPC>` | `doll` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFittingDollCubeGuide` | - | `virtual`<br>`~CFittingDollCubeGuide(`<br>`)` |

### Vftable `0x142eabd60` · subobject +0x0 · 16 slots

COL `0x143288120` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410b22a0` | `CFittingDollCubeGuide::`<br>`~CFittingDollCubeGuide` | yes |
| 1 | `0x1410b2400` | `CCubeGuideWrapper::vfunc_1` | - |
| 2 | `0x1410b0c00` | `CFittingDollCubeGuide::vfunc_2` | - |
| 3 | `0x1410b0c60` | `CFittingDollCubeGuide::vfunc_3` | - |
| 4 | `0x1410b0cb0` | `CFittingDollCubeGuide::vfunc_4` | - |
| 5 | `0x1410b0d30` | `CFittingDollCubeGuide::vfunc_5` | - |
| 6 | `0x1410b0e30` | `CFittingDollCubeGuide::vfunc_6` | - |
| 7 | `0x1410b0e80` | `CFittingDollCubeGuide::vfunc_7` | - |
| 8 | `0x1410b0de0` | `CFittingDollCubeGuide::vfunc_8` | - |
| 9 | `0x1410b0eb0` | `CFittingDollCubeGuide::vfunc_9` | - |
| 10 | `0x1410b0f10` | `CFittingDollCubeGuide::vfunc_10` | - |
| 11 | `0x1410b0f90` | `CFittingDollCubeGuide::vfunc_11` | - |
| 12 | `0x1410b24a0` | `CCubeGuideWrapper::vfunc_12` | - |
| 13 | `0x1410af9a0` | `CCubeGuideWrapper::vfunc_13` | yes |
| 14 | `0x1410afa10` | `CCubeGuideWrapper::vfunc_14` | yes |
| 15 | `0x1410b2490` | `CCubeGuideWrapper::vfunc_15` | - |

Vftable symbol(s): `??_7CFittingDollCubeGuide@@6B@`

## CFlyByCameraMode

**class** · size 0x98 (pin) · bases `CCameraMode` (source) · vftable `0x142ec3740` · source `src/ms2/client/ms2/flybycameramode.h:87` · status full

RTTI `CFlyByCameraMode` · TD `0x143a84528` · 1 RTTI vftables, 37 slots · 37 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `int` | `m_nMode` | (5: the cut-scene variant) |
| - | `float` | `m_7c` |  |
| - | `void*` | `m_80` |  |
| +0x88 | `TInterpolator<`<br>`Unk_CameraSetting>*` | `m_pInterp` |  |
| +0x90 | `float` | `m_fElapsed` |  |
| +0x94 | `float` | `m_fDuration` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFlyByCameraMode` | `0x14121f1c0` | `virtual`<br>`~CFlyByCameraMode()` |
| 6 | own | `vfunc_6` | `0x14121f440` | `virtual void vfunc_6(`<br>`int n)` |
| 7 | own | `vfunc_7` | `0x14121f850` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x14121f260` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x14121f430` | `virtual void vfunc_9()` |

### Vftable `0x142ec3740` · subobject +0x0 · 37 slots

COL `0x14328c698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141220090` | `CFlyByCameraMode::~CFlyByCameraMode` | yes |
| 1 | `0x141220190` | `CFlyByCameraMode::vfunc_1` | - |
| 2 | `0x141220210` | `CFlyByCameraMode::vfunc_2` | - |
| 3 | `0x140afd570` | `CCameraMode::vfunc_3` | yes |
| 4 | `0x140afd5d0` | `CCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x14121f440` | `CFlyByCameraMode::vfunc_6` | yes |
| 7 | `0x14121f850` | `CFlyByCameraMode::vfunc_7` | yes |
| 8 | `0x14121f260` | `CFlyByCameraMode::vfunc_8` | yes |
| 9 | `0x14121f430` | `CFlyByCameraMode::vfunc_9` | yes |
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

Vftable symbol(s): `??_7CFlyByCameraMode@@6B@`

## CFogEffect

**class** · size 0x48 (pin) · bases `CEffect` (source) · vftable `0x142ec3a20` · source `src/ms2/client/ms2/fogeffectparam.h:24` · status full

RTTI `CFogEffect` · TD `0x143a846d0` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `float` | `m_fNearFrom` | fog at start (manager getter<br>0x1409a4960) |
| +0x34 | `float` | `m_fFarFrom` |  |
| +0x38 | `unsigned int` | `m_dwColorFrom` |  |
| +0x3c | `float` | `m_fNear` | target = param m_fNear (100) |
| +0x40 | `float` | `m_fFar` | target = param m_fFar (10000) |
| +0x44 | `unsigned int` | `m_dwColor` | target = param m_dwColor (0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFogEffect` | `0x141220bb0` | `virtual ~CFogEffect()` |
| 3 | own | `vfunc_3` | `0x141220d90` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 7 | own | `vfunc_7` | `0x141220ee0` | `virtual void vfunc_7()` |
| 9 | own | `vfunc_9` | `0x141220e90` | `virtual bool vfunc_9()` |
| 12 | own | `vfunc_12` | `0x141221270` | `virtual int vfunc_12()` |

### Vftable `0x142ec3a20` · subobject +0x0 · 13 slots

COL `0x14328ca28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412211d0` | `CFogEffect::~CFogEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141221280` | `CFogEffect::GetRTTI` | - |
| 3 | `0x141220d90` | `CFogEffect::vfunc_3` | yes |
| 4 | `0x14119f190` | `CEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x141220ee0` | `CFogEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x141220e90` | `CFogEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x141221270` | `CFogEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CFogEffect@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1400e9740_fogeffectheaderstatics.cpp:24`

## CFogEffectParam

**class** · size 0x58 (pin) · bases `CEffectParam` (source) · vftable `0x142ec39d8` · source `src/ms2/client/ms2/fogeffectparam.h:8` · status full

RTTI `CFogEffectParam` · TD `0x143a846a8` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `unsigned int` | `m_dwColor` | fog "color" as D3DCOLOR_XRGB (0xffffffff<br>if fewer than 3 components) |
| +0x4c | `float` | `m_fNear` | fog "near" = 100 |
| +0x50 | `float` | `m_fFar` | fog "far" = 10000 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141220910` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x141220aa0` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142ec39d8` · subobject +0x0 · 8 slots

COL `0x14328c9a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141221230` | `CFogEffectParam::~CFogEffectParam` | - |
| 1 | `0x141220910` | `CFogEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x141220aa0` | `CFogEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CFogEffectParam@@6B@`

## CFPSCameraMode

**class** · size 0x148 (pin) · bases `CConsoleCameraMode` (source) · vftable `0x142ec3bb0` · source `src/ms2/client/ms2/fpscameramode.h:13` · status partial

RTTI `CFPSCameraMode` · TD `0x143a846f8` · 1 RTTI vftables, 40 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CConsoleCameraMode` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CTargetCameraMode` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x130 | `Unk_RpgActor*` | `m_130` | the followed actor |
| +0x138 | `NiAVObject*` | `m_138` | its "FPS_Dummy" node (or root) |
| +0x140 | `int` | `m_140` | FPS_HidePC (ctor 1) |
| +0x144 | `int` | `m_144` | FPS_MouseDownMove (ctor 0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFPSCameraMode` | `0x141221350` | `virtual ~CFPSCameraMode(`<br>`)` |
| 6 | own | `vfunc_6` | `0x141221380` | `virtual void vfunc_6(int`<br>`n)` |
| 7 | own | `vfunc_7` | `0x141221480` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x141221650` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x1412214e0` | `virtual void vfunc_9()` |
| 24 | own | `vfunc_24` | `0x141221c20` | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 31 | own | `vfunc_31` | `0x1412220a0` | `virtual BOOL vfunc_31()` |

### Vftable `0x142ec3bb0` · subobject +0x0 · 40 slots

COL `0x14328cab8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141222180` | `CFPSCameraMode::~CFPSCameraMode` | yes |
| 1 | `0x1412221c0` | `CFPSCameraMode::vfunc_1` | - |
| 2 | `0x1412221d0` | `CFPSCameraMode::vfunc_2` | - |
| 3 | `0x14183bcd0` | `CTargetCameraMode::vfunc_3` | yes |
| 4 | `0x14183bd60` | `CTargetCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x141221380` | `CFPSCameraMode::vfunc_6` | yes |
| 7 | `0x141221480` | `CFPSCameraMode::vfunc_7` | yes |
| 8 | `0x141221650` | `CFPSCameraMode::vfunc_8` | yes |
| 9 | `0x1412214e0` | `CFPSCameraMode::vfunc_9` | yes |
| 10 | `0x14183b570` | `CTargetCameraMode::vfunc_10` | yes |
| 11 | `0x14183ba70` | `CTargetCameraMode::vfunc_11` | yes |
| 12 | `0x14183bae0` | `CTargetCameraMode::vfunc_12` | yes |
| 13 | `0x140afd830` | `CCameraMode::vfunc_13` | yes |
| 14 | `0x140afd870` | `CCameraMode::vfunc_14` | yes |
| 15 | `0x140afd8a0` | `CCameraMode::vfunc_15` | yes |
| 16 | `0x14183bb70` | `CTargetCameraMode::vfunc_16` | yes |
| 17 | `0x140afd8f0` | `CCameraMode::vfunc_17` | yes |
| 18 | `0x140afd910` | `CCameraMode::vfunc_18` | yes |
| 19 | `0x140afd950` | `CCameraMode::vfunc_19` | yes |
| 20 | `0x140afd970` | `CCameraMode::vfunc_20` | yes |
| 21 | `0x14183bdf0` | `CTargetCameraMode::vfunc_21` | yes |
| 22 | `0x14183b5c0` | `CTargetCameraMode::vfunc_22` | yes |
| 23 | `0x14183b5e0` | `CTargetCameraMode::vfunc_23` | yes |
| 24 | `0x141221c20` | `CFPSCameraMode::vfunc_24` | yes |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x141222170` | `CFPSCameraMode::vfunc_27` | - |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x1410a0180` | `CConsoleCameraMode::vfunc_30` | yes |
| 31 | `0x1412220a0` | `CFPSCameraMode::vfunc_31` | yes |
| 32 | `0x1410a0430` | `CConsoleCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x14183cd00` | `CTargetCameraMode::vfunc_37` | yes |
| 38 | `0x14183cec0` | `CTargetCameraMode::vfunc_38` | yes |
| 39 | `0x1410a0480` | `CConsoleCameraMode::vfunc_39` | yes |

Vftable symbol(s): `??_7CFPSCameraMode@@6B@`

## CFrustumCollision

**class** · size 0x190 (pin) · bases `CBaseCollision` (source) · vftable `0x142ec3fb8` · source `src/ms2/client/ms2/frustumcollision.h:18` · status partial

RTTI `name` · TD `0x143a84720` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // frustumcollision.h - CFrustumCollision (RTTI name): a truncated-pyramid (view frustum) collision volume that is

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseCollision` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `float` | `m_fNearHalfWidth` |  |
| +0x7c | `float` | `m_fHeight` | (half height; the volume is twice as<br>tall) |
| +0x80 | `float` | `m_fFarHalfWidth` |  |
| +0x84 | `float` | `m_fDepth` |  |
| +0x88 | `Vector3` | `m_aCorners[8]` | near bottom/top corners, then the far<br>ones (z = the vertical axis) |
| +0xe8 | `Vector3` | `m_ptRight` |  |
| +0xf4 | `Vector3` | `m_ptForward` |  |
| +0x100 | `float` | `m_fHalfAngle` |  |
| +0x104 | `float` | `m_fVertAngle` |  |
| +0x108 | `float` | `m_fTan` |  |
| +0x10c | `float` | `m_fApexDist` | distance from the near plane back to<br>the cone apex |
| +0x110 | `Vector3` | `m_ptOrigin` |  |
| +0x11c | `Vector3` | `m_ptApex` |  |
| +0x128 | `NiPoint3` | `m_aEdgeA[3]` | apex and the two far corners of the<br>first side face |
| +0x14c | `NiPoint3` | `m_aEdgeB[3]` | apex and the two far corners of the<br>second side face |
| +0x170 | `NiPoint2` | `m_akEdge2[4]` | the two side edges projected onto the<br>ground plane (pairs) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFrustumCollision` | `0x141222f20` | `virtual`<br>`~CFrustumCollision()` |
| 3 | own | `vfunc_3` | `0x141222f50` | `virtual void vfunc_3(`<br>`Vector3 ptPos, Vector3`<br>`ptDir, float fScale)` |
| 4 | own | `vfunc_4` | `0x141223bc0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141224920` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x141224800` | `virtual float vfunc_6(`<br>`)` |

### Vftable `0x142ec3fb8` · subobject +0x0 · 8 slots

COL `0x14328cb78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141224ef0` | `CFrustumCollision::~CFrustumCollision` | yes |
| 1 | `0x1409fbf20` | `CBaseCollision::vfunc_1` | yes |
| 2 | `0x1409fbff0` | `CBaseCollision::vfunc_2` | yes |
| 3 | `0x141222f50` | `CFrustumCollision::vfunc_3` | yes |
| 4 | `0x141223bc0` | `CFrustumCollision::vfunc_4` | yes |
| 5 | `0x141224920` | `CFrustumCollision::vfunc_5` | yes |
| 6 | `0x141224800` | `CFrustumCollision::vfunc_6` | yes |
| 7 | `0x1409fc050` | `CBaseCollision::vfunc_7` | yes |

Vftable symbol(s): `??_7CFrustumCollision@@6B@`

## CFunctionCubeObject

**class** · size 0xb0 (pin) · bases `CPtred`, `CGlobalKeyTextCallback` (source) · vftable `0x142ec4d60` (base subobject) · source `src/ms2/client/ms2/functioncubeobject.h:226` · status full

RTTI `CFunctionCubeObject` · TD `0x143a78108` · 2 RTTI vftables, 22 slots · 16 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CGlobalKeyTextCallback` | 24 | -1 | 0 | 1 | 64 | yes |
| 3 | `NiActorManager::`<br>`CallbackObject` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `char` | `m_bAlt` |  |
| +0x21 | `char` | `m_b21` |  |
| +0x28 | `CString` | `m_strId` |  |
| +0x30 | `egf::EntityPtr` | `m_ent` | the cube entity |
| +0x38 | `int` | `m_nState` |  |
| +0x3c | `int` | `m_n3c` | (not initialised by the<br>ctor) |
| +0x40 | `int` | `m_nArg` |  |
| +0x48 | `__int64` | `m_nArg2` |  |
| +0x50 | `MS2Ptr<CBoxCollision>` | `m_spBox` | the interaction box |
| +0x60 | `int` | `m_n60` |  |
| +0x68 | `MS2Ptr<CubeItemInfo>` | `m_spItem` |  |
| +0x78 | `MS2Ptr<`<br>`FunctionCubeData>` | `m_spData` |  |
| +0x88 | `int` | `m_nSoundHandle` |  |
| +0x8c | `unsigned char` | `m_bFxOn` |  |
| +0x90 | `MS2Ptr<UIBootyPopup>` | `m_spBooty` |  |
| +0xa0 | `MS2Ptr<`<br>`UIUGCCubeNoticePopup>` | `m_spNotice` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFunctionCubeObject` | `0x141225270` | `virtual`<br>`~CFunctionCubeObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1412255c0` | `virtual void vfunc_1(`<br>`Unk_FcMsg* pMsg)` |
| 2 | own | `vfunc_2` | `0x141225610` | `virtual int vfunc_2(`<br>`Unk_Entity* pEntity,`<br>`const Unk_FcRow* pRow,`<br>`int nCubeId, __int64`<br>`nArg, CubeItemInfo*`<br>`pItem)` |
| 3 | own | `vfunc_3` | `0x141226300` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x141226310` | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141226320` | `virtual void vfunc_5(`<br>`float)` |
| 6 | own | `vfunc_6` | `0x141226340` | `virtual CStringW`<br>`vfunc_6()` |
| 7 | own | `vfunc_7` | `0x141226580` | `virtual CStringW`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1412265d0` | `virtual void vfunc_8(`<br>`CString str)` |
| 9 | own | `vfunc_9` | `0x1412266c0` | `virtual BOOL vfunc_9(`<br>`CString str)` |
| 10 | own | `vfunc_10` | `0x141226730` | `virtual void vfunc_10(`<br>`int nState, bool`<br>`bFlag)` |
| 11 | own | `vfunc_11` | `0x141226950` | `virtual void vfunc_11(`<br>`int nState)` |
| 12 | own | `vfunc_12` | `0x141226a90` | `virtual void vfunc_12(`<br>`int nState, bool`<br>`bFlag)` |
| 13 | own | `vfunc_13` | `0x14122e7a0` | `virtual void vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x141226b20` | `virtual void vfunc_14(`<br>`MS2Ptr<`<br>`Unk_FcStateMsg> sp)` |
| 15 | own | `vfunc_15` | `0x141226f30` | `virtual int vfunc_15(`<br>`)` |
| 16 | own | `EndOfSequence` | `0x141226d70` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager,`<br>`NiActorManager::`<br>`SequenceID`<br>`eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float`<br>`fEventTime)` |

### Vftable `0x142ec4d60` · subobject +0x0 · 16 slots

COL `0x14328cc80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e200` | `CFunctionCubeObject::~CFunctionCubeObject` | yes |
| 1 | `0x1412255c0` | `CFunctionCubeObject::vfunc_1` | yes |
| 2 | `0x141225610` | `CFunctionCubeObject::vfunc_2` | yes |
| 3 | `0x141226300` | `CFunctionCubeObject::vfunc_3` | yes |
| 4 | `0x141226310` | `CFunctionCubeObject::vfunc_4` | yes |
| 5 | `0x141226320` | `CFunctionCubeObject::vfunc_5` | yes |
| 6 | `0x141226340` | `CFunctionCubeObject::vfunc_6` | yes |
| 7 | `0x141226580` | `CFunctionCubeObject::vfunc_7` | yes |
| 8 | `0x1412265d0` | `CFunctionCubeObject::vfunc_8` | yes |
| 9 | `0x1412266c0` | `CFunctionCubeObject::vfunc_9` | yes |
| 10 | `0x141226730` | `CFunctionCubeObject::vfunc_10` | yes |
| 11 | `0x141226950` | `CFunctionCubeObject::vfunc_11` | yes |
| 12 | `0x141226a90` | `CFunctionCubeObject::vfunc_12` | yes |
| 13 | `0x14122e7a0` | `CFunctionCubeObject::vfunc_13` | yes |
| 14 | `0x141226b20` | `CFunctionCubeObject::vfunc_14` | yes |
| 15 | `0x141226f30` | `CFunctionCubeObject::vfunc_15` | yes |

### Vftable `0x142ec4de8` · subobject +0x18 · 6 slots

COL `0x14328cd10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e118` | `CFunctionCubeObject::~CFunctionCubeObject` | yes |
| 1 | `0x140997f20` | `CGlobalKeyTextCallback::AnimActivated` | yes |
| 2 | `0x140997f40` | `CGlobalKeyTextCallback::AnimDeactivated` | yes |
| 3 | `0x140997f60` | `CGlobalKeyTextCallback::AnimCompleted` | yes |
| 4 | `0x140997f80` | `CGlobalKeyTextCallback::TextKeyEvent` | yes |
| 5 | `0x141226d70` | `CFunctionCubeObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CFunctionCubeObject@@6BCPtred@@@`, `??_7CFunctionCubeObject@@6BCGlobalKeyTextCallback@@@`

## CFunctionCubeService

**class** · size 0xd0 (pin) · bases `efd::ISystemService`, `TSingleton<CFunctionCubeService>` (source) · vftable `0x142ec58b0` (base subobject) · source `src/ms2/client/ms2/functioncubeobject.h:473` · status partial

RTTI `CFunctionCubeService` · TD `0x143a848c0` · 2 RTTI vftables, 17 slots · flags: assumed-names, vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`CFunctionCubeService>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `efd::Category` | `m_catGlobal` | the message service's<br>unique category |
| +0x30 | `CubeMap` | `m_mapCubes` | cube id -> object |
| +0x60 | `CubeMap` | `m_mapPending` | "<a>_<b>" -> object<br>created from the table |
| +0x90 | `TagMap` | `m_mapTags` |  |
| +0xc0 | `std::map<int, std::`<br>`set<CString> >` | `m_mapStrings` | cube item id -> object ids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CFunctionCubeService` | `0x14122f000` | `virtual`<br>`~CFunctionCubeService(`<br>`)` |
| 1 | own | `GetDisplayName` | `0x14122f0f0` | `virtual const char*`<br>`GetDisplayName()`<br>`const` |
| 2 | own | `OnPreInit` | `0x141230670` | `virtual efd::`<br>`SyncResult OnPreInit(`<br>`efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `OnInit` | `0x1412306b0` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 4 | own | `OnTick` | `0x141230950` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 5 | own | `OnShutdown` | `0x1412309e0` | `virtual efd::`<br>`AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142ec58b0` · subobject +0x0 · 16 slots

COL `0x14328d048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412359e0` | `CFunctionCubeService::DeleteThis` | - |
| 1 | `0x1412367e0` | `CFunctionCubeService::IncRefCount` | - |
| 2 | `0x1412359a0` | `CFunctionCubeService::DecRefCount` | - |
| 3 | `0x141235f80` | `CFunctionCubeService::GetRefCount` | - |
| 4 | `0x141238ab0` | `CFunctionCubeService::TypeCast` | - |
| 5 | `0x141238a60` | `CFunctionCubeService::TypeCast` | - |
| 6 | `0x141235d50` | `CFunctionCubeService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1412356a0` | `CFunctionCubeService::~CFunctionCubeService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x141230670` | `CFunctionCubeService::OnPreInit` | yes |
| 12 | `0x1412306b0` | `CFunctionCubeService::OnInit` | yes |
| 13 | `0x141230950` | `CFunctionCubeService::OnTick` | yes |
| 14 | `0x1412309e0` | `CFunctionCubeService::OnShutdown` | yes |
| 15 | `0x14122f0f0` | `CFunctionCubeService::GetDisplayName` | yes |

### Vftable `0x142ec5938` · subobject +0x18 · 1 slots

COL `0x14328d158` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141235548` | `CFunctionCubeService::~CFunctionCubeService` | yes |

Vftable symbol(s): `??_7CFunctionCubeService@@6BISystemService@efd@@@`, `??_7CFunctionCubeService@@6B?$TSingleton@VCFunctionCubeService@@@@@`

## CGameApp

**class** · size 0x1d8 (pin) · bases `CWinApp` (source) · vftable `0x142f1e140` · source `src/ms2/client/ms2/ms2.h:109` · status partial

RTTI `name` · TD `0x143a8bac0` · 1 RTTI vftables, 70 slots · flags: rtti-vftables

> // CGameApp (RTTI name; the MFC application object `theApp`) starts the process in InitInstance: the single-instance

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWinApp` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CWinThread` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nExitCode` |  |
| +0x180 | `Unk_StepProfiler` | `m_profiler` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `InitInstance` | `0x14148f360` | `virtual BOOL InitInstance()` |
| 1 | own | `ExitInstance` | `0x141491d00` | `virtual int ExitInstance()` |

### Vftable `0x142f1e140` · subobject +0x0 · 70 slots

COL `0x14329c640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748de4` | `FUN_142748de4` | - |
| 1 | `0x141498880` | `CGameApp::~CGameApp` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x1427488fe` | `FUN_1427488fe` | - |
| 6 | `0x142748dae` | `FUN_142748dae` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x142748eb6` | `FUN_142748eb6` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x142748db4` | `FUN_142748db4` | - |
| 17 | `0x142748934` | `FUN_142748934` | - |
| 18 | `0x14274893a` | `FUN_14274893a` | - |
| 19 | `0x142748940` | `FUN_142748940` | - |
| 20 | `0x142748946` | `FUN_142748946` | - |
| 21 | `0x14274894c` | `FUN_14274894c` | - |
| 22 | `0x14148f360` | `CGameApp::InitInstance` | yes |
| 23 | `0x142748e98` | `FUN_142748e98` | - |
| 24 | `0x142748dc0` | `FUN_142748dc0` | - |
| 25 | `0x142748dc6` | `FUN_142748dc6` | - |
| 26 | `0x142748e9e` | `FUN_142748e9e` | - |
| 27 | `0x142748dcc` | `FUN_142748dcc` | - |
| 28 | `0x141491d00` | `CGameApp::ExitInstance` | yes |
| 29 | `0x142748ea4` | `FUN_142748ea4` | - |
| 30 | `0x142748dd2` | `FUN_142748dd2` | - |
| 31 | `0x142748dd8` | `FUN_142748dd8` | - |
| 32 | `0x142748dde` | `FUN_142748dde` | - |
| 33 | `0x142748df0` | `FUN_142748df0` | - |
| 34 | `0x142748df6` | `FUN_142748df6` | - |
| 35 | `0x142748dfc` | `FUN_142748dfc` | - |
| 36 | `0x142748e02` | `FUN_142748e02` | - |
| 37 | `0x142748e08` | `FUN_142748e08` | - |
| 38 | `0x142748e0e` | `FUN_142748e0e` | - |
| 39 | `0x142748e14` | `FUN_142748e14` | - |
| 40 | `0x142748e1a` | `FUN_142748e1a` | - |
| 41 | `0x142748e20` | `FUN_142748e20` | - |
| 42 | `0x142748e2c` | `FUN_142748e2c` | - |
| 43 | `0x142748e26` | `FUN_142748e26` | - |
| 44 | `0x142748e32` | `FUN_142748e32` | - |
| 45 | `0x142748e38` | `FUN_142748e38` | - |
| 46 | `0x142748e3e` | `FUN_142748e3e` | - |
| 47 | `0x142748e44` | `FUN_142748e44` | - |
| 48 | `0x142748e4a` | `FUN_142748e4a` | - |
| 49 | `0x142748e50` | `FUN_142748e50` | - |
| 50 | `0x142748e56` | `FUN_142748e56` | - |
| 51 | `0x142748e5c` | `FUN_142748e5c` | - |
| 52 | `0x142748e62` | `FUN_142748e62` | - |
| 53 | `0x142748e6e` | `FUN_142748e6e` | - |
| 54 | `0x142748e68` | `FUN_142748e68` | - |
| 55 | `0x142748e74` | `FUN_142748e74` | - |
| 56 | `0x1414a6950` | `CWinApp::SupportsRestartManager` | - |
| 57 | `0x1414a68f0` | `CWinApp::SupportsApplicationRecovery` | - |
| 58 | `0x1414a6930` | `CWinApp::SupportsAutosaveAtRestart` | - |
| 59 | `0x1414a6910` | `CWinApp::SupportsAutosaveAtInterval` | - |
| 60 | `0x1414a60f0` | `CWinApp::ReopenPreviousFilesAtRestart` | - |
| 61 | `0x1414a61a0` | `CWinApp::RestoreAutosavedFilesAtRestart` | - |
| 62 | `0x1414a5600` | `CWinApp::GetApplicationRestartFlags` | - |
| 63 | `0x1414a55e0` | `CWinApp::GetApplicationRecoveryParameter` | - |
| 64 | `0x1414a55f0` | `CWinApp::GetApplicationRecoveryPingInterval` | - |
| 65 | `0x142748e7a` | `FUN_142748e7a` | - |
| 66 | `0x142748e80` | `FUN_142748e80` | - |
| 67 | `0x142748e92` | `FUN_142748e92` | - |
| 68 | `0x142748eaa` | `FUN_142748eaa` | - |
| 69 | `0x142748ebc` | `FUN_142748ebc` | - |

Vftable symbol(s): `??_7CGameApp@@6B@`

## CGameOptionAccount

**class** · size 0x30 (pin) · bases `CBaseOption` (source) · vftable `0x142e23e68` · source `src/ms2/client/ms2/gameoptionaccount.h:7` · status partial

RTTI `CGameOptionAccount` · TD `0x143a75440` · 1 RTTI vftables, 15 slots · flags: no-fields, rtti-vftables

> // gameoptionaccount.h - CGameOptionAccount (RTTI .?AVCGameOptionAccount@@, base CBaseOption, 0x30 bytes): the "account"

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionAccount` | `0x140cfb250` | `virtual`<br>`~CGameOptionAccount()` |
| 1 | own | `GetTypeName` | `0x140cfb280` | `virtual CString`<br>`GetTypeName()` |
| 5 | own | `vfunc_5` | `0x140cfb2d0` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |

### Vftable `0x142e23e68` · subobject +0x0 · 15 slots

COL `0x14326e8b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cfb2f0` | `CGameOptionAccount::~CGameOptionAccount` | yes |
| 1 | `0x140cfb280` | `CGameOptionAccount::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x140a02c10` | `CBaseOption::vfunc_3` | yes |
| 4 | `0x140a02c60` | `CBaseOption::vfunc_4` | yes |
| 5 | `0x140cfb2d0` | `CGameOptionAccount::vfunc_5` | yes |
| 6 | `0x140a02cc0` | `CBaseOption::vfunc_6` | yes |
| 7 | `0x140a02cd0` | `CBaseOption::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x140a02d00` | `CBaseOption::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x140a02d40` | `CBaseOption::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x140a02d60` | `CBaseOption::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionAccount@@6B@`

## CGameOptionBattle

**class** · size 0x48 (pin) · bases `CBaseOption` (source) · vftable `0x142ec73b0` · source `src/ms2/client/ms2/gameoptionbattle.h:28` · status partial

RTTI `CGameOptionBattle` · TD `0x143a84da0` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

> // gameoptionbattle.h - CGameOptionBattle (RTTI .?AVCGameOptionBattle@@, base CBaseOption, 0x48 bytes): the battle tab.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_BattleState` | `m_state` | (ctor 0x14125ca80) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionBattle` | `0x141246da0` | `virtual`<br>`~CGameOptionBattle()` |
| 1 | own | `GetTypeName` | `0x1412481f0` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x141246dd0` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x141246e20` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x141246e50` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x141246e70` | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | `0x141247770` | `virtual void vfunc_7()` |
| 10 | own | `vfunc_10` | `0x141248140` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x141248190` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x141248240` | `virtual int vfunc_14()` |

### Vftable `0x142ec73b0` · subobject +0x0 · 15 slots

COL `0x14328d818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412484a0` | `CGameOptionBattle::~CGameOptionBattle` | yes |
| 1 | `0x1412481f0` | `CGameOptionBattle::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x141246dd0` | `CGameOptionBattle::vfunc_3` | yes |
| 4 | `0x141246e20` | `CGameOptionBattle::vfunc_4` | yes |
| 5 | `0x141246e50` | `CGameOptionBattle::vfunc_5` | yes |
| 6 | `0x141246e70` | `CGameOptionBattle::vfunc_6` | yes |
| 7 | `0x141247770` | `CGameOptionBattle::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x141248140` | `CGameOptionBattle::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x141248190` | `CGameOptionBattle::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x141248240` | `CGameOptionBattle::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionBattle@@6B@`

## CGameOptionCamera

**class** · size 0x40 (pin) · bases `CBaseOption` (source) · vftable `0x142ec7630` · source `src/ms2/client/ms2/gameoptioncamera.h:17` · status partial

RTTI `CGameOptionCamera` · TD `0x143a84dc8` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

> // gameoptioncamera.h - CGameOptionCamera (RTTI .?AVCGameOptionCamera@@, base CBaseOption, 0x40 bytes): the camera tab (field of view/zoom settings).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_CameraState` | `m_state` | (ctor 0x14125b400) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionCamera` | `0x141248890` | `virtual`<br>`~CGameOptionCamera()` |
| 1 | own | `GetTypeName` | `0x141249220` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x1412488c0` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x141248910` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x141248940` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x141248960` | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | `0x141248c40` | `virtual void vfunc_7()` |
| 10 | own | `vfunc_10` | `0x141248f10` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x1412491c0` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x141249270` | `virtual int vfunc_14()` |

### Vftable `0x142ec7630` · subobject +0x0 · 15 slots

COL `0x14328d8a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412492b0` | `CGameOptionCamera::~CGameOptionCamera` | yes |
| 1 | `0x141249220` | `CGameOptionCamera::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x1412488c0` | `CGameOptionCamera::vfunc_3` | yes |
| 4 | `0x141248910` | `CGameOptionCamera::vfunc_4` | yes |
| 5 | `0x141248940` | `CGameOptionCamera::vfunc_5` | yes |
| 6 | `0x141248960` | `CGameOptionCamera::vfunc_6` | yes |
| 7 | `0x141248c40` | `CGameOptionCamera::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x141248f10` | `CGameOptionCamera::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x1412491c0` | `CGameOptionCamera::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x141249270` | `CGameOptionCamera::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionCamera@@6B@`

## CGameOptionCommunity

**class** · size 0x40 (pin) · bases `CBaseOption` (source) · vftable `0x142ec7aa8` · source `src/ms2/client/ms2/gameoptioncommunity.h:45` · status partial

RTTI `CGameOptionCommunity` · TD `0x143a84df0` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

> // gameoptioncommunity.h - CGameOptionCommunity (RTTI .?AVCGameOptionCommunity@@, base CBaseOption, 0x40 bytes): the community tab.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_CommunityStateA` | `m_stateA` | (ctor 0x14125d130) |
| +0x33 | `Unk_CommunityStateB` | `m_stateB` | (ctor 0x14125d330) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionCommunity` | `0x141249370` | `virtual`<br>`~CGameOptionCommunity(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14124aa20` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x1412493a0` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x141249410` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x141249440` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x141249460` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x141249e50` | `virtual void vfunc_7(`<br>`)` |
| 10 | own | `vfunc_10` | `0x14124a8d0` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x14124a990` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x14124aa70` | `virtual int vfunc_14(`<br>`)` |

### Vftable `0x142ec7aa8` · subobject +0x0 · 15 slots

COL `0x14328d928` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14124aae0` | `CGameOptionCommunity::~CGameOptionCommunity` | yes |
| 1 | `0x14124aa20` | `CGameOptionCommunity::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x1412493a0` | `CGameOptionCommunity::vfunc_3` | yes |
| 4 | `0x141249410` | `CGameOptionCommunity::vfunc_4` | yes |
| 5 | `0x141249440` | `CGameOptionCommunity::vfunc_5` | yes |
| 6 | `0x141249460` | `CGameOptionCommunity::vfunc_6` | yes |
| 7 | `0x141249e50` | `CGameOptionCommunity::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x14124a8d0` | `CGameOptionCommunity::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x14124a990` | `CGameOptionCommunity::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x14124aa70` | `CGameOptionCommunity::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionCommunity@@6B@`

## CGameOptionGamePad

**class** · size 0x40 (pin) · bases `CBaseOption` (source) · vftable `0x142dc92a8` · source `src/ms2/client/ms2/gameoptiongamepad.h:22` · status partial

RTTI `CGameOptionGamePad` · TD `0x143a6adb0` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

> // gameoptiongamepad.h - CGameOptionGamePad (RTTI .?AVCGameOptionGamePad@@, base CBaseOption, 0x40 bytes): the gamepad

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_GpState` | `m_state` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionGamePad` | `0x140a57210` | `virtual`<br>`~CGameOptionGamePad()` |
| 1 | own | `GetTypeName` | `0x140a57d60` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x140a57240` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x140a57290` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x140a572c0` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x140a572e0` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140a57730` | `virtual void vfunc_7(`<br>`)` |
| 10 | own | `vfunc_10` | `0x140a57c20` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x140a57d00` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x140a57db0` | `virtual int vfunc_14(`<br>`)` |

### Vftable `0x142dc92a8` · subobject +0x0 · 15 slots

COL `0x14325a060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a584c0` | `CGameOptionGamePad::~CGameOptionGamePad` | yes |
| 1 | `0x140a57d60` | `CGameOptionGamePad::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x140a57240` | `CGameOptionGamePad::vfunc_3` | yes |
| 4 | `0x140a57290` | `CGameOptionGamePad::vfunc_4` | yes |
| 5 | `0x140a572c0` | `CGameOptionGamePad::vfunc_5` | yes |
| 6 | `0x140a572e0` | `CGameOptionGamePad::vfunc_6` | yes |
| 7 | `0x140a57730` | `CGameOptionGamePad::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x140a57c20` | `CGameOptionGamePad::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x140a57d00` | `CGameOptionGamePad::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x140a57db0` | `CGameOptionGamePad::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionGamePad@@6B@`

## CGameOptionGraphicDefault

**class** · size 0x78 (pin) · bases `CBaseOption` (source) · vftable `0x142ec80e8` · source `src/ms2/client/ms2/gameoptiongraphicdefault.h:47` · status partial

RTTI `CGameOptionGraphicDefault` · TD `0x143a84e20` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

> // gameoptiongraphicdefault.h - CGameOptionGraphicDefault (RTTI .?AVCGameOptionGraphicDefault@@, base CBaseOption, 0x78 bytes): the graphic tab (resolution, quality, effects).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_GraphicState` | `m_state` | (ctor 0x14125d890) |
| +0x60 | `Unk_GraphicState2` | `m_state2` | (ctor 0x14125ec20) |
| +0x74 | `int` | `m_n74` | (default 0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionGraphicDefault` | `0x14124abb0` | `virtual`<br>`~CGameOptionGraphicDefault(`<br>`)` |
| 1 | own | `GetTypeName` | `0x14124d840` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x14124abe0` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x14124ac60` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x14124ac90` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x14124aff0` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x14124bf20` | `virtual void vfunc_7(`<br>`)` |
| 10 | own | `vfunc_10` | `0x14124d6a0` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x14124d7a0` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x14124d890` | `virtual int vfunc_14(`<br>`)` |

### Vftable `0x142ec80e8` · subobject +0x0 · 15 slots

COL `0x14328d9b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14124fe60` | `CGameOptionGraphicDefault::`<br>`~CGameOptionGraphicDefault` | yes |
| 1 | `0x14124d840` | `CGameOptionGraphicDefault::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x14124abe0` | `CGameOptionGraphicDefault::vfunc_3` | yes |
| 4 | `0x14124ac60` | `CGameOptionGraphicDefault::vfunc_4` | yes |
| 5 | `0x14124ac90` | `CGameOptionGraphicDefault::vfunc_5` | yes |
| 6 | `0x14124aff0` | `CGameOptionGraphicDefault::vfunc_6` | yes |
| 7 | `0x14124bf20` | `CGameOptionGraphicDefault::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x14124d6a0` | `CGameOptionGraphicDefault::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x14124d7a0` | `CGameOptionGraphicDefault::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x14124d890` | `CGameOptionGraphicDefault::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionGraphicDefault@@6B@`

## CGameOptionInputDefault

**class** · size 0xe0 (pin) · bases `CBaseOption`, `IMessageListener` (source) · vftable `0x142ec8860` (base subobject) · source `src/ms2/client/ms2/gameoptioninputdefault.h:20` · status partial

RTTI `CGameOptionInputDefault` · TD `0x143a84ee8` · 2 RTTI vftables, 16 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // gameoptioninputdefault.h - CGameOptionInputDefault (RTTI .?AVCGameOptionInputDefault@@, bases CBaseOption + IMessageListener

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IMessageListener` | 48 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `int` | `m_nRelease` | 1 = the player's keys<br>are released (ctor) |
| +0x3c | `int` | `m_bConfirm` | a confirm box is open |
| +0x40 | `int` | `m_bChanged` |  |
| - | `int` | `m_pad_44` |  |
| +0x48 | `MS2Ptr<`<br>`CKeySettingParam>` | `m_spEdit` | the setting being edited |
| +0x58 | `int` | `m_nOldKey` | the key the edited slot<br>had |
| - | `int` | `m_pad_5c` |  |
| +0x60 | `Timer` | `m_timer` | re-enable delay after a<br>bind |
| +0x98 | `ATL::CAtlMap<`<br>`unsigned int,`<br>`Unk_SsQuickEntry>` | `m_mapQuickSlots` | quick slot -> binding |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionInputDefault` | `0x141250b90` | `virtual`<br>`~CGameOptionInputDefault(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1412521b0` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnMessage` | `0x141252f20` | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 3 | own | `vfunc_3` | `0x141250c10` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x141250c80` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x141251a30` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x1412514e0` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x141251510` | `virtual void vfunc_7(`<br>`)` |
| 8 | own | `vfunc_8` | `0x141251540` | `virtual int vfunc_8(`<br>`)` |
| 9 | own | `vfunc_9` | `0x141251db0` | `virtual void vfunc_9(`<br>`)` |
| 10 | own | `vfunc_10` | `0x141251df0` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x141251e90` | `virtual void vfunc_12(`<br>`)` |
| 13 | own | `vfunc_13` | `0x141251490` | `virtual void vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x141251d90` | `virtual int vfunc_14(`<br>`)` |

### Vftable `0x142ec8860` · subobject +0x0 · 15 slots

COL `0x14328da38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141254110` | `CGameOptionInputDefault::`<br>`~CGameOptionInputDefault` | yes |
| 1 | `0x1412521b0` | `CGameOptionInputDefault::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x141250c10` | `CGameOptionInputDefault::vfunc_3` | yes |
| 4 | `0x141250c80` | `CGameOptionInputDefault::vfunc_4` | yes |
| 5 | `0x141251a30` | `CGameOptionInputDefault::vfunc_5` | yes |
| 6 | `0x1412514e0` | `CGameOptionInputDefault::vfunc_6` | yes |
| 7 | `0x141251510` | `CGameOptionInputDefault::vfunc_7` | yes |
| 8 | `0x141251540` | `CGameOptionInputDefault::vfunc_8` | yes |
| 9 | `0x141251db0` | `CGameOptionInputDefault::vfunc_9` | yes |
| 10 | `0x141251df0` | `CGameOptionInputDefault::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x141251e90` | `CGameOptionInputDefault::vfunc_12` | yes |
| 13 | `0x141251490` | `CGameOptionInputDefault::vfunc_13` | yes |
| 14 | `0x141251d90` | `CGameOptionInputDefault::vfunc_14` | yes |

### Vftable `0x142ec88e0` · subobject +0x30 · 1 slots

COL `0x14328daf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141252f20` | `CGameOptionInputDefault::OnMessage` | yes |

Vftable symbol(s): `??_7CGameOptionInputDefault@@6BCBaseOption@@@`, `??_7CGameOptionInputDefault@@6BIMessageListener@@@`

## CGameOptionInterface

**class** · size 0x58 (pin) · bases `CBaseOption`, `IMessageListener` (source) · vftable `0x142ec8c50` (base subobject) · source `src/ms2/client/ms2/gameoptioninterface.h:28` · status partial

RTTI `CGameOptionInterface` · TD `0x143a84f50` · 2 RTTI vftables, 16 slots · flags: vtable-base-only, rtti-vftables

> // gameoptioninterface.h - CGameOptionInterface (RTTI .?AVCGameOptionInterface@@, base CBaseOption, 0x58 bytes): the interface tab. Second base IMessageListener (+0x30), OnMessage = vfunc_o30_0 0x141255b50.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IMessageListener` | 48 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `Unk_InterfaceState` | `m_state` | (ctor 0x14125b770) |
| +0x50 | `Unk_InterfaceFlag` | `m_flag` | (ctor 0x14125bc30) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionInterface` | `0x141255960` | `virtual`<br>`~CGameOptionInterface(`<br>`)` |
| 1 | own | `GetTypeName` | `0x141256c50` | `virtual CString`<br>`GetTypeName()` |
| 2 | own | `OnMessage` | `0x141255b50` | `virtual int OnMessage(`<br>`UISwfEntity* pSender,`<br>`UIMsg* pMsg)` |
| 3 | own | `vfunc_3` | `0x1412559a0` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x141255a10` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x141255a40` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x141255c10` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x1412562f0` | `virtual void vfunc_7(`<br>`)` |
| 10 | own | `vfunc_10` | `0x1412569a0` | `virtual void vfunc_10(`<br>`)` |
| 11 | own | `vfunc_11` | `0x141256b50` | `virtual void vfunc_11(`<br>`)` |
| 12 | own | `vfunc_12` | `0x141256bb0` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x141256ca0` | `virtual int vfunc_14(`<br>`)` |

### Vftable `0x142ec8c50` · subobject +0x0 · 15 slots

COL `0x14328dc28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141256ce0` | `CGameOptionInterface::~CGameOptionInterface` | yes |
| 1 | `0x141256c50` | `CGameOptionInterface::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x1412559a0` | `CGameOptionInterface::vfunc_3` | yes |
| 4 | `0x141255a10` | `CGameOptionInterface::vfunc_4` | yes |
| 5 | `0x141255a40` | `CGameOptionInterface::vfunc_5` | yes |
| 6 | `0x141255c10` | `CGameOptionInterface::vfunc_6` | yes |
| 7 | `0x1412562f0` | `CGameOptionInterface::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x1412569a0` | `CGameOptionInterface::vfunc_10` | yes |
| 11 | `0x141256b50` | `CGameOptionInterface::vfunc_11` | yes |
| 12 | `0x141256bb0` | `CGameOptionInterface::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x141256ca0` | `CGameOptionInterface::vfunc_14` | yes |

### Vftable `0x142ec8cd0` · subobject +0x30 · 1 slots

COL `0x14328dcb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141255b50` | `CGameOptionInterface::OnMessage` | yes |

Vftable symbol(s): `??_7CGameOptionInterface@@6BCBaseOption@@@`, `??_7CGameOptionInterface@@6BIMessageListener@@@`

## CGameOptionLanguage

**class** · size 0x38 (pin) · bases `CBaseOption` (source) · vftable `0x142e24570` · source `src/ms2/client/ms2/gameoptionlanguage.h:18` · status partial

RTTI `CGameOptionLanguage` · TD `0x143a75470` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

> // gameoptionlanguage.h - CGameOptionLanguage (RTTI .?AVCGameOptionLanguage@@, base CBaseOption, 0x38 bytes): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_LgState` | `m_state` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionLanguage` | `0x140cfb4b0` | `virtual`<br>`~CGameOptionLanguage(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140cfce60` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x140cfb4e0` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x140cfb540` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x140cfb570` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x140cfb590` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140cfb9e0` | `virtual void vfunc_7(`<br>`)` |
| 10 | own | `vfunc_10` | `0x140cfcb20` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x140cfce00` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x140cfceb0` | `virtual int vfunc_14(`<br>`)` |

### Vftable `0x142e24570` · subobject +0x0 · 15 slots

COL `0x14326e938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cfd220` | `CGameOptionLanguage::~CGameOptionLanguage` | yes |
| 1 | `0x140cfce60` | `CGameOptionLanguage::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x140cfb4e0` | `CGameOptionLanguage::vfunc_3` | yes |
| 4 | `0x140cfb540` | `CGameOptionLanguage::vfunc_4` | yes |
| 5 | `0x140cfb570` | `CGameOptionLanguage::vfunc_5` | yes |
| 6 | `0x140cfb590` | `CGameOptionLanguage::vfunc_6` | yes |
| 7 | `0x140cfb9e0` | `CGameOptionLanguage::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x140cfcb20` | `CGameOptionLanguage::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x140cfce00` | `CGameOptionLanguage::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x140cfceb0` | `CGameOptionLanguage::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionLanguage@@6B@`

## CGameOptionPersonalInfoAgreement

**class** · size 0x40 (pin) · bases `CBaseOption` (source) · vftable `0x142dc7020` · source `src/ms2/client/ms2/gameoptionpersonalinfoagreement.h:15` · status partial

RTTI `CGameOptionPersonalInfoAgreement` · TD `0x143a6abd0` · 1 RTTI vftables, 15 slots · flags: offsets-incomplete, rtti-vftables

> // gameoptionpersonalinfoagreement.h - CGameOptionPersonalInfoAgreement (RTTI .?AVCGameOptionPersonalInfoAgreement@@): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_PiAgreeState` | `m_state` |  |
| - | `char` | `m_pad_38[0x40 - 0x38]` | the exe allocates 0x40<br>(UIGameOptionDialog<br>ctor); members unknown |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionPersonalInfoAgreement` | `0x140a45da0` | `virtual`<br>`~CGameOptionPersonalInfoAgreement(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140a46340` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x140a45dd0` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x140a45e20` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x140a45e50` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x140a45ed0` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140a46040` | `virtual void vfunc_7(`<br>`)` |
| 10 | own | `vfunc_10` | `0x140a461f0` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x140a462f0` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x140a46390` | `virtual int vfunc_14(`<br>`)` |

### Vftable `0x142dc7020` · subobject +0x0 · 15 slots

COL `0x1432599e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a46820` | `CGameOptionPersonalInfoAgreement::`<br>`~CGameOptionPersonalInfoAgreement` | yes |
| 1 | `0x140a46340` | `CGameOptionPersonalInfoAgreement::`<br>`GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x140a45dd0` | `CGameOptionPersonalInfoAgreement::vfunc_3` | yes |
| 4 | `0x140a45e20` | `CGameOptionPersonalInfoAgreement::vfunc_4` | yes |
| 5 | `0x140a45e50` | `CGameOptionPersonalInfoAgreement::vfunc_5` | yes |
| 6 | `0x140a45ed0` | `CGameOptionPersonalInfoAgreement::vfunc_6` | yes |
| 7 | `0x140a46040` | `CGameOptionPersonalInfoAgreement::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x140a461f0` | `CGameOptionPersonalInfoAgreement::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x140a462f0` | `CGameOptionPersonalInfoAgreement::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x140a46390` | `CGameOptionPersonalInfoAgreement::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionPersonalInfoAgreement@@6B@`

## CGameOptionSoundDefault

**class** · size 0x68 (pin) · bases `CBaseOption` (source) · vftable `0x142ec9058` · source `src/ms2/client/ms2/gameoptionsounddefault.h:38` · status partial

RTTI `CGameOptionSoundDefault` · TD `0x143a84f80` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

> // gameoptionsounddefault.h - CGameOptionSoundDefault (RTTI .?AVCGameOptionSoundDefault@@, base CBaseOption, 0x68 bytes): the sound tab.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_SoundState` | `m_state` | (ctor 0x14125f710) |
| +0x64 | `Unk_SoundFlag` | `m_flag` | (ctor 0x141260380) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionSoundDefault` | `0x141256da0` | `virtual`<br>`~CGameOptionSoundDefault(`<br>`)` |
| 1 | own | `GetTypeName` | `0x1412586e0` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x141256dd0` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x141256e40` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x141256e70` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x141256e90` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x141257a90` | `virtual void vfunc_7(`<br>`)` |
| 10 | own | `vfunc_10` | `0x1412585a0` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x141258650` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x141258730` | `virtual int vfunc_14(`<br>`)` |

### Vftable `0x142ec9058` · subobject +0x0 · 15 slots

COL `0x14328dce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141258960` | `CGameOptionSoundDefault::`<br>`~CGameOptionSoundDefault` | yes |
| 1 | `0x1412586e0` | `CGameOptionSoundDefault::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x141256dd0` | `CGameOptionSoundDefault::vfunc_3` | yes |
| 4 | `0x141256e40` | `CGameOptionSoundDefault::vfunc_4` | yes |
| 5 | `0x141256e70` | `CGameOptionSoundDefault::vfunc_5` | yes |
| 6 | `0x141256e90` | `CGameOptionSoundDefault::vfunc_6` | yes |
| 7 | `0x141257a90` | `CGameOptionSoundDefault::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x1412585a0` | `CGameOptionSoundDefault::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x141258650` | `CGameOptionSoundDefault::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x141258730` | `CGameOptionSoundDefault::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionSoundDefault@@6B@`

## CGameOptionStatus

**class** · size 0x50 (pin) · bases `CBaseOption` (source) · vftable `0x142ec9718` · source `src/ms2/client/ms2/gameoptionstatus.h:48` · status partial

RTTI `CGameOptionStatus` · TD `0x143a84fd0` · 1 RTTI vftables, 15 slots · flags: rtti-vftables

> // gameoptionstatus.h - CGameOptionStatus (RTTI .?AVCGameOptionStatus@@, base CBaseOption, 0x50 bytes): the status tab.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseOption` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_StatusState` | `m_state` | (ctor 0x14125bda0) |
| +0x4c | `Unk_StatusFlag` | `m_flag` | (ctor 0x14125c880) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameOptionStatus` | `0x141258a20` | `virtual`<br>`~CGameOptionStatus()` |
| 1 | own | `GetTypeName` | `0x14125b060` | `virtual CString`<br>`GetTypeName()` |
| 3 | own | `vfunc_3` | `0x141258a50` | `virtual void vfunc_3(`<br>`int n)` |
| 4 | own | `vfunc_4` | `0x141258ac0` | `virtual void vfunc_4(`<br>`int n)` |
| 5 | own | `vfunc_5` | `0x141258af0` | `virtual int vfunc_5(`<br>`const char* pszName,`<br>`void* pArg, int nArg)` |
| 6 | own | `vfunc_6` | `0x141258b10` | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | `0x141259c40` | `virtual void vfunc_7()` |
| 10 | own | `vfunc_10` | `0x14125ae50` | `virtual void vfunc_10(`<br>`)` |
| 12 | own | `vfunc_12` | `0x14125afe0` | `virtual void vfunc_12(`<br>`)` |
| 14 | own | `vfunc_14` | `0x14125b0b0` | `virtual int vfunc_14()` |

### Vftable `0x142ec9718` · subobject +0x0 · 15 slots

COL `0x14328dd68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14125b2a0` | `CGameOptionStatus::~CGameOptionStatus` | yes |
| 1 | `0x14125b060` | `CGameOptionStatus::GetTypeName` | yes |
| 2 | `0x140a02bc0` | `CBaseOption::vfunc_2` | yes |
| 3 | `0x141258a50` | `CGameOptionStatus::vfunc_3` | yes |
| 4 | `0x141258ac0` | `CGameOptionStatus::vfunc_4` | yes |
| 5 | `0x141258af0` | `CGameOptionStatus::vfunc_5` | yes |
| 6 | `0x141258b10` | `CGameOptionStatus::vfunc_6` | yes |
| 7 | `0x141259c40` | `CGameOptionStatus::vfunc_7` | yes |
| 8 | `0x140a02ce0` | `CBaseOption::vfunc_8` | yes |
| 9 | `0x140a02cf0` | `CBaseOption::vfunc_9` | yes |
| 10 | `0x14125ae50` | `CGameOptionStatus::vfunc_10` | yes |
| 11 | `0x140a02d30` | `CBaseOption::vfunc_11` | yes |
| 12 | `0x14125afe0` | `CGameOptionStatus::vfunc_12` | yes |
| 13 | `0x140a02d50` | `CBaseOption::vfunc_13` | yes |
| 14 | `0x14125b0b0` | `CGameOptionStatus::vfunc_14` | yes |

Vftable symbol(s): `??_7CGameOptionStatus@@6B@`

## CGameRankingCli

**class** · size 0x100 (pin) · bases `TSingleton<CGameRankingCli>` (source) · vftable `0x142ddd9c0` · source `src/ms2/client/ms2/gamerankingcli.h:553` · status partial

RTTI `CGameRankingCli` · TD `0x143a6d580` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGameRankingCli>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| - | `int` | `m_38` |  |
| +0x40 | `ATL::CRBMap<Key,`<br>`MS2Ptr<`<br>`CGameRankingParam> >` | `m_params` | the requests in flight |
| +0x70 | `MS2Ptr<GameRanking:`<br>`:IResponse>` | `m_pending` | the answer waiting for<br>the dialog |
| +0x80 | `MS2Ptr<GameRanking:`<br>`:IResponse>` | `m_pendingPersonal` |  |
| +0x90 | `ATL::CRBMap<Key,`<br>`MS2Ptr<GameRanking:`<br>`:IResponse> >` | `m_responses` |  |
| +0xc0 | `ATL::CRBMap<Key,`<br>`MS2Ptr<GameRanking:`<br>`:IResponse> >` | `m_personal` | the personal boards |
| +0xf0 | `MS2Ptr<GameRanking:`<br>`:Page>` | `m_searchPage` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGameRankingCli` | `0x140b2a8a0` | `virtual ~CGameRankingCli(`<br>`)` |

### Vftable `0x142ddd9c0` · subobject +0x0 · 1 slots

COL `0x14325fe68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b2e3b0` | `CGameRankingCli::~CGameRankingCli` | yes |

Vftable symbol(s): `??_7CGameRankingCli@@6B@`

*Other unit-local views:* `src/ms2/placeholder/gamerankingcli.h:164`

## CGameRankingData

**struct** · size 0x308 (pin) · vftable unknown · source `src/ms2/client/ms2/gamerankingcli.h:516` · status full

flags: assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_rank` |  |
| +0x04 | `int` | `m_category` |  |
| +0x08 | `__int64` | `m_point` |  |
| - | `int` | `m_10` |  |
| - | `int` | `m_14` |  |
| - | `int` | `m_18` |  |
| - | `__int64` | `m_20` |  |
| - | `__int64` | `m_28` |  |
| +0x30 | `__int64` | `m_id` |  |
| +0x38 | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_40` |  |
| - | `CStringW` | `m_48` |  |
| - | `CStringW` | `m_50` |  |
| +0x58 | `CStringW` | `m_date` |  |
| - | `CStringW` | `m_60` |  |
| +0x68 | `CStringW` | `m_time` |  |
| - | `CStringW` | `m_70` |  |
| +0x78 | `CStringW` | `m_image` |  |
| - | `CStringW` | `m_80` |  |
| +0x88 | `GameRankingItem::BossKillPartyMember` | `m_members[10]` |  |

## CGameRankingWebResult

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142ddf4c8` · source `src/ms2/client/ms2/gamerankingcli.h:390` · status full

RTTI `CGameRankingWebResult` · TD `0x143a6de40` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_result` | (0 = success) |
| +0x20 | `CByteBuffer` | `m_buffer` |  |

### Vftable `0x142ddf4c8` · subobject +0x0 · 1 slots

COL `0x1432614f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b452f0` | `CGameRankingWebResult::`<br>`~CGameRankingWebResult` | - |

Vftable symbol(s): `??_7CGameRankingWebResult@@6B@`

## CGameSocket

**class** · size 0x1b0 (pin) · bases `ISocketCallBack` (source) · vftable `0x142ecd2c8` · source `src/ms2/client/ms2/gamesocket.h:98` · status full

RTTI `CGameSocket` · TD `0x143a85188` · 1 RTTI vftables, 6 slots · flags: offsets-incomplete, rtti-vftables

> // CGameSocket and its socket worker; names except RTTI/vfunc names are inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ISocketCallBack` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CSimpleSocket` | `m_socket` |  |
| +0x90 | `Unk_SocketState` | `m_state` |  |
| +0x98 | `Unk_BufferPtr` | `m_receiveBuffer` |  |
| - | `int` | `m_received` |  |
| +0xb0 | `ATL::CAtlList<Unk_InPtr>` | `m_packets` |  |
| - | `ATL::CAtlList<Unk_BufferPtr>` | `m_receiveQueue` |  |
| +0x120 | `ATL::CAtlList<Unk_BufferPtr>` | `m_sendQueue` |  |
| - | `volatile int` | `m_disconnect` |  |
| - | `CString` | `m_host` |  |
| - | `CString` | `m_retryHost` |  |
| - | `Unk_SocketOptions` | `m_options` |  |
| - | `int` | `m_sequence` |  |
| +0x190 | `Unk_SocketPtr<COutPacketBuffer>` | `m_out` |  |
| - | `Unk_SocketPtr<CPacketLogger>` | `m_logger` |  |

### Vftable `0x142ecd2c8` · subobject +0x0 · 6 slots

COL `0x14328e0b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14126b050` | `CGameSocket::vfunc_0` | - |
| 1 | `0x141264a70` | `CGameSocket::vfunc_1` | - |
| 2 | `0x141264dd0` | `CGameSocket::vfunc_2` | - |
| 3 | `0x141265140` | `CGameSocket::vfunc_3` | - |
| 4 | `0x14126b090` | `CGameSocket::vfunc_4` | - |
| 5 | `0x1412651a0` | `CGameSocket::OnClose` | - |

Vftable symbol(s): `??_7CGameSocket@@6B@`

## CGetExp

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142ece048` · source `src/ms2/client/ms2/getexp.h:56` · status full

RTTI `CGetExp` · TD `0x143a85258` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlList<MS2Ptr<CExpEffectInfo> >` | `m_list` | (0x30) |
| +0x48 | `int` | `m_bEnabled` |  |
| - | `int` | `m_pad_4c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGetExp` | `0x141273980` | `virtual ~CGetExp()` |

### Vftable `0x142ece048` · subobject +0x0 · 1 slots

COL `0x14328e3a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141273f90` | `CGetExp::~CGetExp` | yes |

Vftable symbol(s): `??_7CGetExp@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:125`

## CGlobalKeyTextCallback

**class** · size 0x8 (pin) · bases `NiActorManager::CallbackObject` (source) · vftable `0x142dd5410` · source `src/ms2/client/ms2/animationcallbackmanager.h:188` · status partial

RTTI `CGlobalKeyTextCallback` · TD `0x143a6c658` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiActorManager::`<br>`CallbackObject` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `AnimActivated` | `0x140997f20` | `virtual void AnimActivated(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 1 | own | `AnimDeactivated` | `0x140997f40` | `virtual void`<br>`AnimDeactivated(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 2 | own | `AnimCompleted` | `0x140997f60` | `virtual void AnimCompleted(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 3 | own | `TextKeyEvent` | `0x140997f80` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`const NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequenc` |
| 4 | own | `EndOfSequence` | `0x140998180` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |

### Vftable `0x142dd5410` · subobject +0x0 · 6 slots

COL `0x14325d718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae19b0` | `CGlobalKeyTextCallback::`<br>`~CGlobalKeyTextCallback` | - |
| 1 | `0x140997f20` | `CGlobalKeyTextCallback::AnimActivated` | yes |
| 2 | `0x140997f40` | `CGlobalKeyTextCallback::AnimDeactivated` | yes |
| 3 | `0x140997f60` | `CGlobalKeyTextCallback::AnimCompleted` | yes |
| 4 | `0x140997f80` | `CGlobalKeyTextCallback::TextKeyEvent` | yes |
| 5 | `0x140998180` | `CGlobalKeyTextCallback::EndOfSequence` | yes |

Vftable symbol(s): `??_7CGlobalKeyTextCallback@@6B@`

## CGodModeInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142efb228` · source `src/ms2/client/ms2/godmodeinfo.h:15` · status full

RTTI `CGodModeInfo` · TD `0x143a88530` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: offsets-incomplete, rtti-vftables

> // godmodeinfo.h - CGodModeInfo (RTTI .?AVCGodModeInfo@@, 0x30 bytes, vftable 0x142efb228, 1 slot): the client-side

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` | the mode index |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `MS2Ptr<UIDebugTooltip>` | `m_spTooltip` | the anchor text object |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGodModeInfo` | `0x141374af0` | `virtual ~CGodModeInfo()` |

### Vftable `0x142efb228` · subobject +0x0 · 1 slots

COL `0x143293f70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141375100` | `CGodModeInfo::~CGodModeInfo` | yes |

Vftable symbol(s): `??_7CGodModeInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubecraft_1.cpp:150`

## CGroundActionData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142efb8e0` · source `src/ms2/client/ms2/groundeffectdata.h:50` · status partial

RTTI `CGroundActionData` · TD `0x143a88650` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CGroundActionData, 0x38 bytes: one <action type="..">.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<EffectPtr>` | `m_effects` | the <effects> blocks |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGroundActionData` | `0x141376e30` | `virtual`<br>`~CGroundActionData()` |

### Vftable `0x142efb8e0` · subobject +0x0 · 1 slots

COL `0x143294260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413787f0` | `CGroundActionData::~CGroundActionData` | yes |

Vftable symbol(s): `??_7CGroundActionData@@6B@`

## CGroundData

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142efb8f0` · source `src/ms2/client/ms2/groundeffectdata.h:64` · status partial

RTTI `CGroundData` · TD `0x143a88678` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CGroundData, 0x48 bytes: one ground xml file.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CRBMap<CString, ActionPtr>` | `m_actions` | by action type |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGroundData` | `0x141376ec0` | `virtual ~CGroundData()` |

### Vftable `0x142efb8f0` · subobject +0x0 · 1 slots

COL `0x1432942e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141378830` | `CGroundData::~CGroundData` | yes |

Vftable symbol(s): `??_7CGroundData@@6B@`

## CGroundEffectData

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142efb8d0` · source `src/ms2/client/ms2/groundeffectdata.h:34` · status partial

RTTI `CGroundEffectData` · TD `0x143a88628` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CGroundEffectData, 0x70 bytes: the effect files of one <effects> block.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<CString>` | `m_files` | "filePath" |
| +0x38 | `ATL::CAtlArray<int>` | `m_percents` | "percent" (0 when absent) |
| +0x58 | `Unk_IndexPool` | `m_pool` | index pool weighted by the<br>percents |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGroundEffectData` | `0x141376d80` | `virtual`<br>`~CGroundEffectData()` |

### Vftable `0x142efb8d0` · subobject +0x0 · 1 slots

COL `0x1432941e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141378870` | `CGroundEffectData::~CGroundEffectData` | yes |

Vftable symbol(s): `??_7CGroundEffectData@@6B@`

## CGroundEffectDataManager

**class** · size 0x38 (pin) · bases `TSingleton<CGroundEffectDataManager>` (source) · vftable `0x142efb910` · source `src/ms2/client/ms2/groundeffectdata.h:78` · status partial

RTTI `CGroundEffectDataManager` · TD `0x143a886a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CGroundEffectDataManager, 0x38 bytes (TSingleton at +0).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGroundEffectDataManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CRBMap<CString,`<br>`GroundPtr>` | `m_grounds` | cache by ground name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGroundEffectDataManager` | `0x141376f50` | `virtual`<br>`~CGroundEffectDataManager(`<br>`)` |

### Vftable `0x142efb910` · subobject +0x0 · 1 slots

COL `0x143294360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413788b0` | `CGroundEffectDataManager::`<br>`~CGroundEffectDataManager` | yes |

Vftable symbol(s): `??_7CGroundEffectDataManager@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mainsystem.cpp:56`

## cGroundPoint

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pathengine/blockconnections.cpp:41` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `iMesh*` | `_mesh` |  |
| - | `short` | `_x` |  |
| - | `short` | `_y` |  |
| - | `float` | `_height` |  |
| - | `tSigned32` | `_endPoint` |  |
| - | `cPosition` | `_position` |  |

## CGroupChat

**class** · size 0x80 (pin) · bases `CPtred` (source) · vftable `0x142efbc48` · source `src/ms2/client/ms2/groupchatmanager.h:78` · status partial

RTTI `CGroupChat` · TD `0x143a88738` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // Group chat (CGroupChatMember / CGroupChat / CGroupChatManager); names from RTTI, Unk_ names are inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_oid` |  |
| +0x20 | `CLockCriticalSection` | `m_lock` |  |
| +0x50 | `ATL::CRBMap<CStringW,`<br>`Unk_ChatMemberPtr>` | `m_members` | , keyed by name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGroupChat` | - | `virtual ~CGroupChat()` |

### Vftable `0x142efbc48` · subobject +0x0 · 1 slots

COL `0x1432944d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14137c3c0` | `CGroupChat::~CGroupChat` | yes |

Vftable symbol(s): `??_7CGroupChat@@6B@`

## CGroupChatManager

**class** · size 0x68 (scan) · bases `TSingleton<CGroupChatManager>` (source) · vftable `0x142efc408` · source `src/ms2/client/ms2/groupchatmanager.h:107` · status partial

RTTI `CGroupChatManager` · TD `0x143a88760` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // Group chat (CGroupChatMember / CGroupChat / CGroupChatManager); names from RTTI, Unk_ names are inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGroupChatManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `ATL::CRBMap<unsigned, Unk_ChatPtrChat>` | `m_chats` | , keyed by oid |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGroupChatManager` | - | `virtual ~CGroupChatManager(`<br>`)` |

### Vftable `0x142efc408` · subobject +0x0 · 1 slots

COL `0x143294558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413812d0` | `CGroupChatManager::~CGroupChatManager` | yes |

Vftable symbol(s): `??_7CGroupChatManager@@6B@`

## CGroupChatMember

**class** · size 0x370 (pin) · bases `CPtred` (source) · vftable `0x142efbc38` · source `src/ms2/client/ms2/groupchatmanager.h:64` · status partial

RTTI `CGroupChatMember` · TD `0x143a88710` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // Group chat (CGroupChatMember / CGroupChat / CGroupChatManager); names from RTTI, Unk_ names are inferred.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_UserProxy` | `m_proxy` |  |
| +0x368 | `int` | `m_state` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGroupChatMember` | - | `virtual ~CGroupChatMember()` |

### Vftable `0x142efbc38` · subobject +0x0 · 1 slots

COL `0x143294458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14137c400` | `CGroupChatMember::~CGroupChatMember` | yes |

Vftable symbol(s): `??_7CGroupChatMember@@6B@`

## CGuideEntity

**class** · size 0xd8 (pin) · bases `CPtred` (source) · vftable `0x142f012e0` · source `src/ms2/client/ms2/guideentity.h:15` · status partial

RTTI `CGuideEntity` · TD `0x143a88e50` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` |  |
| +0x1c | `int` | `m_nState` | 0 idle, 1 / 2 running |
| +0x20 | `CStringW` | `m_strDesc` |  |
| +0x28 | `int` | `m_nForce` |  |
| +0x2c | `unsigned` | `m_nSaveId` |  |
| +0x30 | `unsigned` | `m_nSaveStep` |  |
| +0x34 | `int` | `m_nNoSave` |  |
| +0x38 | `Unk_GcCondList` | `m_condTrigger` |  |
| +0x58 | `Unk_GcCondList` | `m_condOpen` |  |
| +0x78 | `Unk_GcCondList` | `m_condClose` |  |
| +0x98 | `Unk_GcCondList` | `m_condCancel` |  |
| +0xb8 | `CAtlArray<MS2Ptr<`<br>`CGuideAction> >` | `m_actions` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuideEntity` | `0x1413a2b40` | `virtual ~CGuideEntity()` |

### Vftable `0x142f012e0` · subobject +0x0 · 1 slots

COL `0x143295760` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413a4960` | `CGuideEntity::~CGuideEntity` | yes |

Vftable symbol(s): `??_7CGuideEntity@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1413a9df0.cpp:68`

## CGuideObject

**class** · size 0xda8 (pin) · bases `PCBase` (source) · vftable `0x142eaa1b8` (base subobject) · source `src/ms2/client/ms2/cubecraft_1.h:66` · status full

RTTI `CGuideObject` · TD `0x143a825d8` · 2 RTTI vftables, 136 slots · 5 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PCBase` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd40 | `int` | `m_nOwnerId` |  |
| +0xd48 | `StatePcGuideObjectController` | `m_ctrl` |  |
| +0xda0 | `bool` | `m_bBusy` |  |
| +0xda1 | `bool` | `m_bLocal` | this guide belongs to the<br>local player |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuideObject` | `0x1410a0fa0` | `virtual ~CGuideObject()` |
| 53 | own | `vfunc_53` | `0x1410a1930` | `virtual void vfunc_53(float`<br>`f) override` |
| 114 | own | `vfunc_114` | `0x1410a1720` | `virtual void vfunc_114(void*`<br>`p) override` |
| 115 | own | `vfunc_115` | `0x1410a1240` | `virtual float vfunc_115(`<br>`float a, float b, float c,`<br>`float d, int nFlag, int* pOut)`<br>`override` |
| 116 | own | `vfunc_116` | `0x1410a1190` | `virtual int vfunc_116()`<br>`override` |
| 124 | own | `vfunc_124` | `0x1410a0ff0` | `virtual int vfunc_124(int`<br>`nOwnerId, efd::Point3 kPos,`<br>`efd::Point3 kDir, PCBase*`<br>`pOwner)` |
| 125 | own | `vfunc_125` | `0x1410a11e0` | `virtual void vfunc_125(`<br>`double fTime)` |
| 126 | own | `vfunc_126` | `0x1410a1340` | `virtual void vfunc_126()` |
| 127 | own | `vfunc_127` | `0x1410a1780` | `virtual void vfunc_127()` |
| 128 | own | `vfunc_128` | `0x1410a17d0` | `virtual void vfunc_128()` |
| 129 | own | `vfunc_129` | `0x1410a1830` | `virtual void vfunc_129(void*`<br>`pStream)` |

### Vftable `0x142eaa1b8` · subobject +0x0 · 130 slots

COL `0x143287e28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1410a7b60` | `CGuideObject::TypeCast` | - |
| 5 | `0x1410a7b10` | `CGuideObject::TypeCast` | - |
| 6 | `0x1410a75e0` | `CGuideObject::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1410a7300` | `CGuideObject::~CGuideObject` | yes |
| 9 | `0x14166b470` | `PCBase::vfunc_9` | yes |
| 10 | `0x14166b550` | `PCBase::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x14166b810` | `PCBase::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14166b880` | `PCBase::vfunc_14` | yes |
| 15 | `0x14166b990` | `PCBase::vfunc_15` | yes |
| 16 | `0x14166b9e0` | `PCBase::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14166c5b0` | `PCBase::vfunc_23` | yes |
| 24 | `0x1409f3020` | `GameObject::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14166bd70` | `PCBase::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14166c640` | `PCBase::vfunc_52` | yes |
| 53 | `0x1410a1930` | `CGuideObject::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x14166c7d0` | `PCBase::vfunc_57` | yes |
| 58 | `0x14166c7e0` | `PCBase::vfunc_58` | yes |
| 59 | `0x14166c800` | `PCBase::vfunc_59` | yes |
| 60 | `0x14166c9b0` | `PCBase::vfunc_60` | yes |
| 61 | `0x14166ca00` | `PCBase::vfunc_61` | yes |
| 62 | `0x14166ca10` | `PCBase::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x14166cec0` | `PCBase::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x14166cef0` | `PCBase::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x14166e100` | `PCBase::vfunc_68` | yes |
| 69 | `0x14166f9f0` | `PCBase::vfunc_69` | yes |
| 70 | `0x14166fa00` | `PCBase::vfunc_70` | yes |
| 71 | `0x14166fa30` | `PCBase::vfunc_71` | yes |
| 72 | `0x14166fa60` | `PCBase::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x14166fbf0` | `PCBase::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x14166fd50` | `PCBase::vfunc_77` | yes |
| 78 | `0x14166fda0` | `PCBase::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x14166fde0` | `PCBase::vfunc_80` | yes |
| 81 | `0x14166fe20` | `PCBase::vfunc_81` | yes |
| 82 | `0x14166fe60` | `PCBase::vfunc_82` | yes |
| 83 | `0x14166fea0` | `PCBase::vfunc_83` | yes |
| 84 | `0x14166fee0` | `PCBase::vfunc_84` | yes |
| 85 | `0x14166ff20` | `PCBase::vfunc_85` | yes |
| 86 | `0x14166ff60` | `PCBase::vfunc_86` | yes |
| 87 | `0x14166ffa0` | `PCBase::vfunc_87` | yes |
| 88 | `0x14166ffe0` | `PCBase::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141670a90` | `PCBase::vfunc_90` | yes |
| 91 | `0x141670cd0` | `PCBase::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x141671620` | `PCBase::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141671b70` | `PCBase::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141673890` | `PCBase::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1416739c0` | `PCBase::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x141674020` | `PCBase::vfunc_107` | yes |
| 108 | `0x141674bf0` | `PCBase::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141674c50` | `PCBase::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x141674ec0` | `PCBase::vfunc_113` | yes |
| 114 | `0x1410a1720` | `CGuideObject::vfunc_114` | yes |
| 115 | `0x1410a1240` | `CGuideObject::vfunc_115` | yes |
| 116 | `0x1410a1190` | `CGuideObject::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x1416752f0` | `PCBase::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x141676b90` | `PCBase::vfunc_120` | yes |
| 121 | `0x1416773f0` | `PCBase::vfunc_121` | yes |
| 122 | `0x1416781c0` | `PCBase::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x1410a0ff0` | `CGuideObject::vfunc_124` | yes |
| 125 | `0x1410a11e0` | `CGuideObject::vfunc_125` | yes |
| 126 | `0x1410a1340` | `CGuideObject::vfunc_126` | yes |
| 127 | `0x1410a1780` | `CGuideObject::vfunc_127` | yes |
| 128 | `0x1410a17d0` | `CGuideObject::vfunc_128` | yes |
| 129 | `0x1410a1830` | `CGuideObject::vfunc_129` | yes |

### Vftable `0x142eaa5d0` · subobject +0x8 · 6 slots

COL `0x143287e50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410a7228` | `CGuideObject::~CGuideObject` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7CGuideObject@@6BIBase@efd@@@`, `??_7CGuideObject@@6BCallbackObject@NiActorManager@@@`

## CGuildManager

**class** · size 0x480 (pin) · bases `TSingleton<CGuildManager>`, `CGuildInfo` (source) · vftable `0x142f0a5d8` (base subobject) · source `src/ms2/client/ms2/guildmanager.h:36` · status partial

RTTI `CGuildManager` · TD `0x143a89fd0` · 2 RTTI vftables, 4 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // CGuildManager (RTTI .?AVCGuildManager@@): the client's guild state and the guild packet handlers.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CGuildManager>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CGuildInfo` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x378 | `MS2Ptr<`<br>`CGuildInviteInfo>` | `m_invite` |  |
| +0x388 | `std::deque<MS2Ptr<`<br>`CGuildPVPHistoryData>`<br>`>` | `m_pvpHistory` | (newest last, at most<br>10) |
| +0x3b0 | `__int64` | `m_lastPvpHistoryId` |  |
| +0x3b8 | `std::deque<MS2Ptr<`<br>`CGuildPVPSeasonHistoryData>`<br>`>` | `m_pvpSeasonHistory` |  |
| - | `bool` | `m_3e0` |  |
| +0x3e1 | `bool` | `m_noticeAttendance` | (cleared after the<br>first notice) |
| +0x3e8 | `__int64` | `m_nextRefreshTime` |  |
| +0x3f0 | `__int64` | `m_targetGuildId` | (the guild of a<br>pending join /<br>guild-house visit) |
| +0x3f8 | `CStringW` | `m_targetGuildName` |  |
| - | `bool` | `m_400` |  |
| +0x408 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`CSearchGuildJoin>>` | `m_searchResults` |  |
| +0x428 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`CGuildJoinRequestForChar>`<br>`>` | `m_joinRequestsForChar` |  |
| +0x448 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`CGuildJoinRequestForGuild>`<br>`>` | `m_joinRequestsForGuild` |  |
| +0x468 | `int` | `m_468` |  |
| +0x470 | `std::set<std::`<br>`pair<unsigned int,`<br>`unsigned short>>` | `m_470` | (skill id, level) uses<br>awaiting the server<br>ack |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CGuildManager` | - | `virtual ~CGuildManager()` |

### Vftable `0x142f0a5d8` · subobject +0x0 · 1 slots

COL `0x1432982a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413cd720` | `CGuildManager::~CGuildManager` | yes |

### Vftable `0x142f0a5e8` · subobject +0x8 · 3 slots

COL `0x1432983a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404cf7d0` | `CGuildInfo::vfunc_0` | yes |
| 1 | `0x1404cf970` | `CGuildInfo::vfunc_1` | yes |
| 2 | `0x1404d2150` | `CGuildInfo::vfunc_2` | yes |

Vftable symbol(s): `??_7CGuildManager@@6B?$TSingleton@VCGuildManager@@@@@`, `??_7CGuildManager@@6BCGuildInfo@@@`

## ChaosLightEffect

**class** · size 0x150 (pin) · bases `TransitionEffect` (source) · vftable `0x142ea2e68` · source `src/ms2/client/ms2/chaoslighteffect.h:70` · status partial

RTTI `ChaosLightEffect` · TD `0x143a81c30` · 1 RTTI vftables, 14 slots · flags: rtti-vftables

> // 0x150 bytes. vftable 0x142ea3?? (all in ?\uichaoslightdialog.cpp), GetRTTI 0x141044490, ms_RTTI 0x143acd3d0.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TransitionEffect` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CEffect` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x58 | `efd::vector<`<br>`NiAVObjectPtr>` | `m_vecObjects` | the effect's target<br>objects (vfunc_3 fills it) |
| +0x70 | `ATL::CAtlArray<`<br>`NiPointer<`<br>`ChaosLightEffectLayer>`<br>`>` | `m_arrLayers` | the layer made per mesh |
| +0x90 | `ChaosLightEffectParam` | `m_param` | the current (interpolated)<br>values: vfunc_13 writes<br>m_param.m_f*<br>(+0x100..0x114) |
| +0x130 | `double` | `m_dStartTime2` | start of the blink clock |
| +0x138 | `double` | `m_dLastTick` |  |
| +0x140 | `double` | `m_dPhase` | blink phase 0..1 |
| +0x148 | `bool` | `m_bBlinkOn` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChaosLightEffect` | `0x141041750` | `virtual`<br>`~ChaosLightEffect()` |
| 3 | own | `vfunc_3` | `0x1410417c0` | `virtual bool vfunc_3(`<br>`const CEffectParam*`<br>`pParam, Unk_EffectTarget*`<br>`pTarget)` |
| 4 | own | `vfunc_4` | `0x1410419e0` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x141041ae0` | `virtual void vfunc_7()` |
| 9 | own | `vfunc_9` | `0x141041e50` | `virtual bool vfunc_9()` |
| 13 | own | `vfunc_13` | `0x141041c20` | `virtual void vfunc_13(`<br>`TransitionData* pFrom,`<br>`TransitionData* pTo,`<br>`float fT)` |

### Vftable `0x142ea2e68` · subobject +0x0 · 14 slots

COL `0x143286368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410440c0` | `ChaosLightEffect::~ChaosLightEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141044490` | `ChaosLightEffect::GetRTTI` | - |
| 3 | `0x1410417c0` | `ChaosLightEffect::vfunc_3` | yes |
| 4 | `0x1410419e0` | `ChaosLightEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x141041ae0` | `ChaosLightEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x141041e50` | `ChaosLightEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x141044440` | `ChaosLightEffect::vfunc_12` | - |
| 13 | `0x141041c20` | `ChaosLightEffect::vfunc_13` | yes |

Vftable symbol(s): `??_7ChaosLightEffect@@6B@`

## ChaosLightEffectLayer

**class** · size 0xd8 (pin) · bases `Layer` (source) · vftable `0x142ea33d0` · source `src/ms2/client/ms2/chaoslighteffect.h:102` · status full

RTTI `ChaosLightEffectLayer` · TD `0x143a81d00` · 1 RTTI vftables, 21 slots · 21 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Layer` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<`<br>`NiMesh>` | `m_spMesh` |  |
| +0x20 | `efd::SmartPointer<`<br>`NiTexture>` | `m_spTexture` | glow texture |
| +0x28 | `NiMaterial*` | `m_pMaterial` | the chaos material matching<br>the mesh's current material<br>(or null) |
| +0x30 | `ChaosLightEffectParam` | `m_param` |  |
| +0xd0 | `bool` | `m_bActive` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChaosLightEffectLayer` | `0x1410472d0` | `virtual`<br>`~ChaosLightEffectLayer(`<br>`) = default` |
| 18 | own | `vfunc_18` | `0x1410463e0` | `virtual NiMesh*`<br>`vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1410466b0` | `virtual void vfunc_19(`<br>`)` |
| 20 | own | `vfunc_20` | `0x141046820` | `virtual void vfunc_20(`<br>`)` |

### Vftable `0x142ea33d0` · subobject +0x0 · 21 slots

COL `0x143286610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141047670` | `ChaosLightEffectLayer::`<br>`~ChaosLightEffectLayer` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141047bb0` | `NiObject::GetRTTI` | - |
| 3 | `0x141d16f20` | `NiObject::CreateClone` | - |
| 4 | `0x141d171c0` | `NiObject::LoadBinary` | - |
| 5 | `0x141d171b0` | `NiObject::LinkObject` | - |
| 6 | `0x141d17310` | `NiObject::RegisterStreamables` | - |
| 7 | `0x141d17320` | `NiObject::SaveBinary` | - |
| 8 | `0x141d17150` | `NiObject::IsEqual` | - |
| 9 | `0x141d170c0` | `NiObject::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x1410463e0` | `ChaosLightEffectLayer::vfunc_18` | yes |
| 19 | `0x1410466b0` | `ChaosLightEffectLayer::vfunc_19` | yes |
| 20 | `0x141046820` | `ChaosLightEffectLayer::vfunc_20` | yes |

Vftable symbol(s): `??_7ChaosLightEffectLayer@@6B@`

## ChaosLightEffectLayerManager

**class** · size 0x28 (pin) · bases `LayerManager` (source) · vftable `0x142ea3480` · source `src/ms2/client/ms2/chaoslighteffect.h:129` · status partial

RTTI `ChaosLightEffectLayerManager` · TD `0x143a81d50` · 1 RTTI vftables, 19 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LayerManager` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `efd::SmartPointer<NiTexture>` | `m_spTexture` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChaosLightEffectLayerManager` | `0x141047320` | `virtual`<br>`~ChaosLightEffectLayerManager(`<br>`) = default` |
| 18 | own | `vfunc_18` | `0x1410469f0` | `virtual NiPointer<`<br>`Layer> vfunc_18(`<br>`NiAVObject* pObject)` |

### Vftable `0x142ea3480` · subobject +0x0 · 19 slots

COL `0x143286710` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410476d0` | `ChaosLightEffectLayerManager::`<br>`~ChaosLightEffectLayerManager` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141047bb0` | `NiObject::GetRTTI` | - |
| 3 | `0x141d16f20` | `NiObject::CreateClone` | - |
| 4 | `0x141d171c0` | `NiObject::LoadBinary` | - |
| 5 | `0x141d171b0` | `NiObject::LinkObject` | - |
| 6 | `0x141d17310` | `NiObject::RegisterStreamables` | - |
| 7 | `0x141d17320` | `NiObject::SaveBinary` | - |
| 8 | `0x141d17150` | `NiObject::IsEqual` | - |
| 9 | `0x141d170c0` | `NiObject::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x1410469f0` | `ChaosLightEffectLayerManager::vfunc_18` | yes |

Vftable symbol(s): `??_7ChaosLightEffectLayerManager@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

