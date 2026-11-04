# Recovered placeholders (src/ms2/placeholder) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder) · 158 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CNMFDSFileDownloadEventReceivedEvent

**class** · size 0x48 (pin) · bases `CNMEvent` (source) · vftable `0x142f42ef8` · source `src/ms2/placeholder/nmobjects.h:2209` · status partial

TD `0x143a913b8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `std::vector<CNMFileEvent>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFDSFileDownloadEventRe`<br>`ceivedEvent` | - | `virtual`<br>`~CNMFDSFileDownloadEventRe`<br>`ceivedEvent() = default` |

### Vftable `0x142f42ef8` · subobject +0x0 · 12 slots

COL `0x1432ab0f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6450` | `NMScalarDelete_1415f6450` | - |
| 1 | `0x1415be4a0` | `FUN_1415be4a0` | - |
| 2 | `0x1415be3e0` | `FUN_1415be3e0` | - |
| 3 | `0x1415be440` | `FUN_1415be440` | - |
| 4 | `0x1415be680` | `FUN_1415be680` | - |
| 5 | `0x1415be590` | `FUN_1415be590` | - |
| 6 | `0x1415be620` | `FUN_1415be620` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa950` | `CNMFDSFileDownloadEventReceivedEvent::`<br>`vfunc_8` | - |
| 9 | `0x1415fb4f0` | `CNMFDSFileDownloadEventReceivedEvent::`<br>`vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:533`

## CNMFDSGetDownloadDirFunc

**class** · size 0x138 (pin) · bases `CNMFunc` (source) · vftable `0x142f404b0` · source `src/ms2/placeholder/nmobjects.h:2221` · status partial

RTTI `CNMFDSGetDownloadDirFunc` · TD `0x143a90250` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x108]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFDSGetDownloadDirFunc` | - | `virtual`<br>`~CNMFDSGetDownloadDirFunc(`<br>`) = default` |

### Vftable `0x142f404b0` · subobject +0x0 · 9 slots

COL `0x1432a8130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f64d0` | `NMScalarDelete_1415f64d0` | - |
| 1 | `0x1415a2a50` | `CNMFDSGetDownloadDirFunc::Encode` | - |
| 2 | `0x1415a2990` | `CNMFDSGetDownloadDirFunc::EncodeFramed` | - |
| 3 | `0x1415a29f0` | `CNMFDSGetDownloadDirFunc::EncodeDispatch` | - |
| 4 | `0x1415a2bb0` | `CNMFDSGetDownloadDirFunc::Decode` | - |
| 5 | `0x1415a2ac0` | `CNMFDSGetDownloadDirFunc::DecodeFramed` | - |
| 6 | `0x1415a2b50` | `CNMFDSGetDownloadDirFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa960` | `CNMFDSGetDownloadDirFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMFDSGetDownloadDirFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:537`

## CNMFDSSetDownloadDirFunc

**class** · size 0x138 (pin) · bases `CNMFunc` (source) · vftable `0x142f40520` · source `src/ms2/placeholder/nmobjects.h:2241` · status partial

RTTI `CNMFDSSetDownloadDirFunc` · TD `0x143a90280` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x108]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFDSSetDownloadDirFunc` | - | `virtual`<br>`~CNMFDSSetDownloadDirFunc(`<br>`) = default` |

### Vftable `0x142f40520` · subobject +0x0 · 9 slots

COL `0x1432a81b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6510` | `NMScalarDelete_1415f6510` | - |
| 1 | `0x1415a2df0` | `CNMFDSSetDownloadDirFunc::Encode` | - |
| 2 | `0x1415a2d30` | `CNMFDSSetDownloadDirFunc::EncodeFramed` | - |
| 3 | `0x1415a2d90` | `CNMFDSSetDownloadDirFunc::EncodeDispatch` | - |
| 4 | `0x1415a2f50` | `CNMFDSSetDownloadDirFunc::Decode` | - |
| 5 | `0x1415a2e60` | `CNMFDSSetDownloadDirFunc::DecodeFramed` | - |
| 6 | `0x1415a2ef0` | `CNMFDSSetDownloadDirFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa970` | `CNMFDSSetDownloadDirFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMFDSSetDownloadDirFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:541`

## CNMFileEvent

**class** · size 0x128 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c328` · source `src/ms2/placeholder/nmfunc.h:477` · status partial

RTTI `CNMFileEvent` · TD `0x143a8e368` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `char` | `m_14[0x100]` |  |
| +0x114 | `int` | `m_114` |  |
| +0x118 | `int` | `m_118` |  |
| +0x11c | `int` | `m_11c` |  |
| +0x120 | `int` | `m_120` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFileEvent` | `0x1415ed4b0` | `virtual ~CNMFileEvent() =`<br>`default` |

### Vftable `0x142f3c328` · subobject +0x0 · 8 slots

COL `0x1432a2960` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6690` | `NMScalarDelete_1415f6690` | - |
| 1 | `0x141572f60` | `CNMFileEvent::Encode` | - |
| 2 | `0x141572ea0` | `CNMFileEvent::EncodeFramed` | - |
| 3 | `0x141572f00` | `CNMFileEvent::EncodeDispatch` | - |
| 4 | `0x141573100` | `CNMFileEvent::Decode` | - |
| 5 | `0x141573010` | `CNMFileEvent::DecodeFramed` | - |
| 6 | `0x1415730a0` | `CNMFileEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMFileEvent@@6B@`

## CNMFilePath

**class** · size 0x118 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c370` · source `src/ms2/placeholder/nmfunc.h:502` · status partial

RTTI `CNMFilePath` · TD `0x143a8e390` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `char` | `m_10[0x104]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFilePath` | `0x1415ed4d0` | `virtual ~CNMFilePath() =`<br>`default` |

### Vftable `0x142f3c370` · subobject +0x0 · 8 slots

COL `0x1432a29e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f66d0` | `NMScalarDelete_1415f66d0` | - |
| 1 | `0x141573300` | `CNMFilePath::Encode` | - |
| 2 | `0x141573240` | `CNMFilePath::EncodeFramed` | - |
| 3 | `0x1415732a0` | `CNMFilePath::EncodeDispatch` | - |
| 4 | `0x141573440` | `CNMFilePath::Decode` | - |
| 5 | `0x141573350` | `CNMFilePath::DecodeFramed` | - |
| 6 | `0x1415733e0` | `CNMFilePath::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMFilePath@@6B@`

## CNMFinalizeFunc

**class** · size 0x30 (pin) · bases `CNMFunc` (source) · vftable `0x142f40c98` · source `src/ms2/placeholder/nmobjects.h:2374` · status partial

RTTI `CNMFinalizeFunc` · TD `0x143a905e8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFinalizeFunc` | - | `virtual ~CNMFinalizeFunc() =`<br>`default` |

### Vftable `0x142f40c98` · subobject +0x0 · 9 slots

COL `0x1432a8b48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6710` | `NMScalarDelete_1415f6710` | - |
| 1 | `0x1415a7ae0` | `CNMFinalizeFunc::Encode` | - |
| 2 | `0x1415a7a20` | `CNMFinalizeFunc::EncodeFramed` | - |
| 3 | `0x1415a7a80` | `CNMFinalizeFunc::EncodeDispatch` | - |
| 4 | `0x1415a7c20` | `CNMFinalizeFunc::Decode` | - |
| 5 | `0x1415a7b30` | `CNMFinalizeFunc::DecodeFramed` | - |
| 6 | `0x1415a7bc0` | `CNMFinalizeFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa9c0` | `CNMFinalizeFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMFinalizeFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:561`

## CNMFindUserFunc

**class** · size 0x88 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f2b8` · source `src/ms2/placeholder/nmobjects.h:2415` · status partial

RTTI `CNMFindUserFunc` · TD `0x143a8fa20` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMFindUserRequestInfo` | `m_30` |  |
| +0x80 | `int` | `m_80` |  |
| +0x84 | `int` | `m_84` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFindUserFunc` | - | `virtual ~CNMFindUserFunc() =`<br>`default` |

### Vftable `0x142f3f2b8` · subobject +0x0 · 9 slots

COL `0x1432a6a58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6750` | `NMScalarDelete_1415f6750` | - |
| 1 | `0x1415962a0` | `CNMFindUserFunc::Encode` | - |
| 2 | `0x1415961e0` | `CNMFindUserFunc::EncodeFramed` | - |
| 3 | `0x141596240` | `CNMFindUserFunc::EncodeDispatch` | - |
| 4 | `0x141596420` | `CNMFindUserFunc::Decode` | - |
| 5 | `0x141596330` | `CNMFindUserFunc::DecodeFramed` | - |
| 6 | `0x1415963c0` | `CNMFindUserFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa9d0` | `CNMFindUserFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMFindUserFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:565`

## CNMFindUserInfo

**class** · size 0xe0 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c4d8` · source `src/ms2/placeholder/nmfunc.h:522` · status partial

RTTI `CNMFindUserInfo` · TD `0x143a8e468` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `__int64` | `m_10` |  |
| +0x18 | `char` | `m_18[0x40]` |  |
| +0x58 | `char` | `m_58[0x20]` |  |
| +0x78 | `char` | `m_78[0x40]` |  |
| +0xb8 | `int` | `m_b8` |  |
| +0xbc | `int` | `m_bc` |  |
| +0xc0 | `int` | `m_c0` |  |
| +0xc4 | `int` | `m_c4` |  |
| +0xc8 | `CNMAvatarItemInfo` | `m_c8` |  |
| +0xd8 | `int` | `m_d8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFindUserInfo` | `0x1415ed540` | `virtual ~CNMFindUserInfo(`<br>`) = default` |

### Vftable `0x142f3c4d8` · subobject +0x0 · 8 slots

COL `0x1432a2c60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6790` | `NMScalarDelete_1415f6790` | - |
| 1 | `0x141574640` | `CNMFindUserInfo::Encode` | - |
| 2 | `0x141574580` | `CNMFindUserInfo::EncodeFramed` | - |
| 3 | `0x1415745e0` | `CNMFindUserInfo::EncodeDispatch` | - |
| 4 | `0x141574850` | `CNMFindUserInfo::Decode` | - |
| 5 | `0x141574760` | `CNMFindUserInfo::DecodeFramed` | - |
| 6 | `0x1415747f0` | `CNMFindUserInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMFindUserInfo@@6B@`

## CNMFindUserReplyEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f41b98` · source `src/ms2/placeholder/nmobjects.h:2436` · status partial

RTTI `CNMFindUserReplyEvent` · TD `0x143a90c58` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFindUserReplyEvent` | - | `virtual`<br>`~CNMFindUserReplyEvent(`<br>`) = default` |

### Vftable `0x142f41b98` · subobject +0x0 · 12 slots

COL `0x1432a9d50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f67d0` | `NMScalarDelete_1415f67d0` | - |
| 1 | `0x1415b41b0` | `CNMFindUserReplyEvent::Encode` | - |
| 2 | `0x1415b40f0` | `CNMFindUserReplyEvent::EncodeFramed` | - |
| 3 | `0x1415b4150` | `CNMFindUserReplyEvent::EncodeDispatch` | - |
| 4 | `0x1415b4300` | `CNMFindUserReplyEvent::Decode` | - |
| 5 | `0x1415b4210` | `CNMFindUserReplyEvent::DecodeFramed` | - |
| 6 | `0x1415b42a0` | `CNMFindUserReplyEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa9e0` | `CNMFindUserReplyEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMFindUserReplyEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1016`

## CNMFindUserRequestInfo

**class** · size 0x50 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c490` · source `src/ms2/placeholder/nmobjects.h:2390` · status partial

RTTI `CNMFindUserRequestInfo` · TD `0x143a8e438` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `char` | `m_14[0x20]` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `int` | `m_48` |  |
| +0x4c | `int` | `m_4c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFindUserRequestInfo` | - | `virtual`<br>`~CNMFindUserRequestInfo(`<br>`) = default` |

### Vftable `0x142f3c490` · subobject +0x0 · 8 slots

COL `0x1432a2be0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6810` | `NMScalarDelete_1415f6810` | - |
| 1 | `0x1415741c0` | `CNMFindUserRequestInfo::Encode` | - |
| 2 | `0x141574100` | `CNMFindUserRequestInfo::EncodeFramed` | - |
| 3 | `0x141574160` | `CNMFindUserRequestInfo::EncodeDispatch` | - |
| 4 | `0x141574380` | `CNMFindUserRequestInfo::Decode` | - |
| 5 | `0x141574290` | `CNMFindUserRequestInfo::DecodeFramed` | - |
| 6 | `0x141574320` | `CNMFindUserRequestInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMFindUserRequestInfo@@6B@`

## CNMFriendInfo

**class** · size 0x580 (pin) · bases `CNMRealFriendInfo` (source) · vftable `0x142f3bec8` · source `src/ms2/placeholder/nmfunc.h:304` · status partial

RTTI `CNMFriendInfo` · TD `0x143a8e108` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMRealFriendInfo` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CNMDefaultUserInfo` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd8 | `NMFriendKey` | `m_key` |  |
| +0xf0 | `char` | `m_f0[0x40]` |  |
| +0x130 | `char` | `m_130[0x40]` |  |
| +0x170 | `char` | `m_170[0x3e8]` |  |
| +0x558 | `char` | `m_558[0x20]` |  |
| +0x578 | `unsigned int` | `m_578` |  |
| +0x57c | `unsigned int` | `m_57c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFriendInfo` | `0x1415ed5b0` | `virtual ~CNMFriendInfo()`<br>`= default` |

### Vftable `0x142f3bec8` · subobject +0x0 · 8 slots

COL `0x1432a21b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6850` | `NMScalarDelete_1415f6850` | - |
| 1 | `0x14156e1c0` | `CNMFriendInfo::Encode` | - |
| 2 | `0x14156e100` | `CNMFriendInfo::EncodeFramed` | - |
| 3 | `0x14156e160` | `CNMFriendInfo::EncodeDispatch` | - |
| 4 | `0x14156e440` | `CNMFriendInfo::Decode` | - |
| 5 | `0x14156e350` | `CNMFriendInfo::DecodeFramed` | - |
| 6 | `0x14156e3e0` | `CNMFriendInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMFriendInfo@@6B@`

## CNMFriendInfoChangedEvent

**class** · size 0x5c0 (pin) · bases `CNMEvent` (source) · vftable `0x142f42268` · source `src/ms2/placeholder/nmobjects.h:2456` · status partial

TD `0x143a90ee8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CNMFriendInfo` | `m_28` |  |
| +0x5a8 | `int` | `m_5a8` |  |
| +0x5ac | `int` | `m_5ac` |  |
| +0x5b0 | `CNMAvatarFullInfo` | `m_5b0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFriendInfoChangedEvent` | - | `virtual`<br>`~CNMFriendInfoChangedEvent(`<br>`) = default` |

### Vftable `0x142f42268` · subobject +0x0 · 12 slots

COL `0x1432aa438` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6890` | `NMScalarDelete_1415f6890` | - |
| 1 | `0x1415b73a0` | `FUN_1415b73a0` | - |
| 2 | `0x1415b72e0` | `FUN_1415b72e0` | - |
| 3 | `0x1415b7340` | `FUN_1415b7340` | - |
| 4 | `0x1415b7550` | `FUN_1415b7550` | - |
| 5 | `0x1415b7460` | `FUN_1415b7460` | - |
| 6 | `0x1415b74f0` | `FUN_1415b74f0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa9f0` | `CNMFriendInfoChangedEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:569`

## CNMFriendList

**class** · size 0x28 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c058` · source `src/ms2/placeholder/nmobjects.h:2469` · status partial

RTTI `CNMFriendList` · TD `0x143a8e1d8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `std::vector<CNMFriendInfo>` | `m_10` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFriendList` | - | `virtual ~CNMFriendList() =`<br>`default` |

### Vftable `0x142f3c058` · subobject +0x0 · 8 slots

COL `0x1432a2458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f68d0` | `NMScalarDelete_1415f68d0` | - |
| 1 | `0x14156f540` | `CNMFriendList::Encode` | - |
| 2 | `0x14156f480` | `CNMFriendList::EncodeFramed` | - |
| 3 | `0x14156f4e0` | `CNMFriendList::EncodeDispatch` | - |
| 4 | `0x14156f6f0` | `CNMFriendList::Decode` | - |
| 5 | `0x14156f600` | `CNMFriendList::DecodeFramed` | - |
| 6 | `0x14156f690` | `CNMFriendList::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMFriendList@@6B@`

## CNMFUDSGetFileEventFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f40310` · source `src/ms2/placeholder/nmobjects.h:2261` · status partial

RTTI `CNMFUDSGetFileEventFunc` · TD `0x143a901a0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::vector<CNMFileEvent>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFUDSGetFileEventFunc` | - | `virtual`<br>`~CNMFUDSGetFileEventFunc(`<br>`) = default` |

### Vftable `0x142f40310` · subobject +0x0 · 9 slots

COL `0x1432a7f10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6550` | `NMScalarDelete_1415f6550` | - |
| 1 | `0x1415a1af0` | `CNMFUDSGetFileEventFunc::Encode` | - |
| 2 | `0x1415a1a30` | `CNMFUDSGetFileEventFunc::EncodeFramed` | - |
| 3 | `0x1415a1a90` | `CNMFUDSGetFileEventFunc::EncodeDispatch` | - |
| 4 | `0x1415a1cd0` | `CNMFUDSGetFileEventFunc::Decode` | - |
| 5 | `0x1415a1be0` | `CNMFUDSGetFileEventFunc::DecodeFramed` | - |
| 6 | `0x1415a1c70` | `CNMFUDSGetFileEventFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa980` | `CNMFUDSGetFileEventFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMFUDSGetFileEventFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:545`

## CNMFunc

**class** · size 0x30 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3cc28` · source `src/ms2/placeholder/nmfunc.h:41` · status partial

RTTI `CNMFunc` · TD `0x143a8e8c0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_nFuncId` |  |
| +0x14 | `int` | `m_nDirection` | (0 = reply) |
| - | `int` | `m_n18` |  |
| - | `int` | `m_n1c` |  |
| - | `int` | `m_n20` |  |
| - | `int` | `m_n24` |  |
| - | `int` | `m_n28` |  |
| - | `int` | `m_n2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFunc` | `0x1415ed640` | `virtual ~CNMFunc() = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3cc28` · subobject +0x0 · 9 slots

COL `0x1432a38f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6910` | `NMScalarDelete_1415f6910` | - |
| 1 | `0x14157d630` | `CNMFunc::Encode` | - |
| 2 | `0x14157d570` | `CNMFunc::EncodeFramed` | - |
| 3 | `0x14157d5d0` | `CNMFunc::EncodeDispatch` | - |
| 4 | `0x14157d790` | `CNMFunc::Decode` | - |
| 5 | `0x14157d6a0` | `CNMFunc::DecodeFramed` | - |
| 6 | `0x14157d730` | `CNMFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa00` | `CNMFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415eef30.cpp:25`

## CNMFUSControlFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f403e0` · source `src/ms2/placeholder/nmobjects.h:2281` · status partial

RTTI `CNMFUSControlFunc` · TD `0x143a90200` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFUSControlFunc` | - | `virtual ~CNMFUSControlFunc(`<br>`) = default` |

### Vftable `0x142f403e0` · subobject +0x0 · 9 slots

COL `0x1432a8020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6590` | `NMScalarDelete_1415f6590` | - |
| 1 | `0x1415a2320` | `CNMFUSControlFunc::Encode` | - |
| 2 | `0x1415a2260` | `CNMFUSControlFunc::EncodeFramed` | - |
| 3 | `0x1415a22c0` | `CNMFUSControlFunc::EncodeDispatch` | - |
| 4 | `0x1415a2490` | `CNMFUSControlFunc::Decode` | - |
| 5 | `0x1415a23a0` | `CNMFUSControlFunc::DecodeFramed` | - |
| 6 | `0x1415a2430` | `CNMFUSControlFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa990` | `CNMFUSControlFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMFUSControlFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:549`

## CNMFUSFileUploadEventReceivedEvent

**class** · size 0x48 (pin) · bases `CNMEvent` (source) · vftable `0x142f42e68` · source `src/ms2/placeholder/nmobjects.h:2342` · status partial

TD `0x143a91378` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `std::vector<CNMFileEvent>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFUSFileUploadEventRece`<br>`ivedEvent` | - | `virtual`<br>`~CNMFUSFileUploadEventRece`<br>`ivedEvent() = default` |

### Vftable `0x142f42e68` · subobject +0x0 · 12 slots

COL `0x1432ab070` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f65d0` | `NMScalarDelete_1415f65d0` | - |
| 1 | `0x1415bdfd0` | `FUN_1415bdfd0` | - |
| 2 | `0x1415bdf10` | `FUN_1415bdf10` | - |
| 3 | `0x1415bdf70` | `FUN_1415bdf70` | - |
| 4 | `0x1415be1b0` | `FUN_1415be1b0` | - |
| 5 | `0x1415be0c0` | `FUN_1415be0c0` | - |
| 6 | `0x1415be150` | `FUN_1415be150` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa9a0` | `CNMFUSFileUploadEventReceivedEvent::`<br>`vfunc_8` | - |
| 9 | `0x1415fb500` | `CNMFUSFileUploadEventReceivedEvent::`<br>`vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:553`

## CNMFUSSendFileFunc

**class** · size 0x138 (pin) · bases `CNMFunc` (source) · vftable `0x142f40378` · source `src/ms2/placeholder/nmobjects.h:2354` · status partial

RTTI `CNMFUSSendFileFunc` · TD `0x143a901d0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x108]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMFUSSendFileFunc` | - | `virtual ~CNMFUSSendFileFunc(`<br>`) = default` |

### Vftable `0x142f40378` · subobject +0x0 · 9 slots

COL `0x1432a7f98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6650` | `NMScalarDelete_1415f6650` | - |
| 1 | `0x1415a1fb0` | `CNMFUSSendFileFunc::Encode` | - |
| 2 | `0x1415a1ef0` | `CNMFUSSendFileFunc::EncodeFramed` | - |
| 3 | `0x1415a1f50` | `CNMFUSSendFileFunc::EncodeDispatch` | - |
| 4 | `0x1415a2110` | `CNMFUSSendFileFunc::Decode` | - |
| 5 | `0x1415a2020` | `CNMFUSSendFileFunc::DecodeFramed` | - |
| 6 | `0x1415a20b0` | `CNMFUSSendFileFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa9b0` | `CNMFUSSendFileFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMFUSSendFileFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:557`

## CNMGameCode

**class** · size 0x18 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c9e8` · source `src/ms2/placeholder/nmfunc.h:550` · status partial

RTTI `CNMGameCode` · TD `0x143a8e848` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_nGameCode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGameCode` | `0x1415ed9c0` | `virtual ~CNMGameCode() =`<br>`default` |

### Vftable `0x142f3c9e8` · subobject +0x0 · 8 slots

COL `0x1432a3750` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6e10` | `NMScalarDelete_1415f6e10` | - |
| 1 | `0x14157a980` | `CNMGameCode::Encode` | - |
| 2 | `0x14157a8c0` | `CNMGameCode::EncodeFramed` | - |
| 3 | `0x14157a920` | `CNMGameCode::EncodeDispatch` | - |
| 4 | `0x14157aab0` | `CNMGameCode::Decode` | - |
| 5 | `0x14157a9c0` | `CNMGameCode::DecodeFramed` | - |
| 6 | `0x14157aa50` | `CNMGameCode::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGameCode@@6B@`

## CNMGameInfo

**class** · size 0x14a8 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c910` · source `src/ms2/placeholder/nmfunc.h:571` · status partial

RTTI `CNMGameInfo` · TD `0x143a8e7c8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned int` | `m_10` |  |
| +0x14 | `unsigned int` | `m_14` |  |
| +0x18 | `char` | `m_18[0x20]` |  |
| +0x38 | `char` | `m_38[0x40]` |  |
| +0x78 | `char` | `m_78[0x20]` |  |
| +0x98 | `char` | `m_98[0x400]` |  |
| +0x498 | `char` | `m_498[0x400]` |  |
| +0x898 | `char` | `m_898[0x400]` |  |
| +0xc98 | `unsigned char` | `m_c98` |  |
| +0xc9c | `unsigned int` | `m_c9c` |  |
| +0xca0 | `char` | `m_ca0[0x400]` |  |
| +0x10a0 | `char` | `m_10a0[0x400]` |  |
| +0x14a0 | `unsigned int` | `m_14a0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGameInfo` | `0x1415ed9e0` | `virtual ~CNMGameInfo() =`<br>`default` |

### Vftable `0x142f3c910` · subobject +0x0 · 8 slots

COL `0x1432a35d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6e50` | `NMScalarDelete_1415f6e50` | - |
| 1 | `0x141579a50` | `CNMGameInfo::Encode` | - |
| 2 | `0x141579990` | `CNMGameInfo::EncodeFramed` | - |
| 3 | `0x1415799f0` | `CNMGameInfo::EncodeDispatch` | - |
| 4 | `0x141579c90` | `CNMGameInfo::Decode` | - |
| 5 | `0x141579ba0` | `CNMGameInfo::DecodeFramed` | - |
| 6 | `0x141579c30` | `CNMGameInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGameInfo@@6B@`

## CNMGameListData

**class** · size 0x28 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c958` · source `src/ms2/placeholder/nmobjects.h:224` · status partial

RTTI `CNMGameListData` · TD `0x143a8e7f0` · 1 RTTI vftables, 8 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<CNMGameInfo>` | `m_games` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGameListData` | - | `virtual ~CNMGameListData() =`<br>`default` |

### Vftable `0x142f3c958` · subobject +0x0 · 8 slots

COL `0x1432a3650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6e90` | `NMScalarDelete_1415f6e90` | - |
| 1 | `0x141579fc0` | `CNMGameListData::Encode` | - |
| 2 | `0x141579f00` | `CNMGameListData::EncodeFramed` | - |
| 3 | `0x141579f60` | `CNMGameListData::EncodeDispatch` | - |
| 4 | `0x14157a170` | `CNMGameListData::Decode` | - |
| 5 | `0x14157a080` | `CNMGameListData::DecodeFramed` | - |
| 6 | `0x14157a110` | `CNMGameListData::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGameListData@@6B@`

## CNMGameLogFinalizeFunc

**class** · size 0x30 (pin) · bases `CNMFunc` (source) · vftable `0x142f414e8` · source `src/ms2/placeholder/nmobjects.h:2817` · status partial

RTTI `CNMGameLogFinalizeFunc` · TD `0x143a909b8` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGameLogFinalizeFunc` | - | `virtual`<br>`~CNMGameLogFinalizeFunc(`<br>`) = default` |

### Vftable `0x142f414e8` · subobject +0x0 · 9 slots

COL `0x1432a95e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6ed0` | `NMScalarDelete_1415f6ed0` | - |
| 1 | `0x1415acac0` | `CNMGameLogFinalizeFunc::Encode` | - |
| 2 | `0x1415aca00` | `CNMGameLogFinalizeFunc::EncodeFramed` | - |
| 3 | `0x1415aca60` | `CNMGameLogFinalizeFunc::EncodeDispatch` | - |
| 4 | `0x1415acc00` | `CNMGameLogFinalizeFunc::Decode` | - |
| 5 | `0x1415acb10` | `CNMGameLogFinalizeFunc::DecodeFramed` | - |
| 6 | `0x1415acba0` | `CNMGameLogFinalizeFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab30` | `CNMGameLogFinalizeFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGameLogFinalizeFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:645`

## CNMGameLogGetSessionIDFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f41630` · source `src/ms2/placeholder/nmobjects.h:2833` · status partial

RTTI `CNMGameLogGetSessionIDFunc` · TD `0x143a90a58` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x20]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGameLogGetSessionIDFunc` | - | `virtual`<br>`~CNMGameLogGetSessionIDFunc(`<br>`) = default` |

### Vftable `0x142f41630` · subobject +0x0 · 9 slots

COL `0x1432a9780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6f10` | `NMScalarDelete_1415f6f10` | - |
| 1 | `0x1415ad510` | `CNMGameLogGetSessionIDFunc::Encode` | - |
| 2 | `0x1415ad450` | `CNMGameLogGetSessionIDFunc::EncodeFramed` | - |
| 3 | `0x1415ad4b0` | `CNMGameLogGetSessionIDFunc::EncodeDispatch` | - |
| 4 | `0x1415ad670` | `CNMGameLogGetSessionIDFunc::Decode` | - |
| 5 | `0x1415ad580` | `CNMGameLogGetSessionIDFunc::DecodeFramed` | - |
| 6 | `0x1415ad610` | `CNMGameLogGetSessionIDFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab40` | `CNMGameLogGetSessionIDFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGameLogGetSessionIDFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:649`

## CNMGameLogInitializeFunc

**class** · size 0x170 (pin) · bases `CNMFunc` (source) · vftable `0x142f41478` · source `src/ms2/placeholder/nmobjects.h:2851` · status partial

RTTI `CNMGameLogInitializeFunc` · TD `0x143a90988` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x20]` |  |
| +0x50 | `char` | `m_50[0x100]` |  |
| +0x150 | `char` | `m_150[0x20]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGameLogInitializeFunc` | - | `virtual`<br>`~CNMGameLogInitializeFunc(`<br>`) = default` |

### Vftable `0x142f41478` · subobject +0x0 · 9 slots

COL `0x1432a9560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6f50` | `NMScalarDelete_1415f6f50` | - |
| 1 | `0x1415ac740` | `CNMGameLogInitializeFunc::Encode` | - |
| 2 | `0x1415ac680` | `CNMGameLogInitializeFunc::EncodeFramed` | - |
| 3 | `0x1415ac6e0` | `CNMGameLogInitializeFunc::EncodeDispatch` | - |
| 4 | `0x1415ac8d0` | `CNMGameLogInitializeFunc::Decode` | - |
| 5 | `0x1415ac7e0` | `CNMGameLogInitializeFunc::DecodeFramed` | - |
| 6 | `0x1415ac870` | `CNMGameLogInitializeFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab50` | `CNMGameLogInitializeFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGameLogInitializeFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:653`

## CNMGameLogWriteErrorLogFunc

**class** · size 0x138 (pin) · bases `CNMFunc` (source) · vftable `0x142f415c0` · source `src/ms2/placeholder/nmobjects.h:2872` · status partial

RTTI `CNMGameLogWriteErrorLogFunc` · TD `0x143a90a20` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `char` | `m_34[0x104]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGameLogWriteErrorLogFunc` | - | `virtual`<br>`~CNMGameLogWriteErrorLogFunc(`<br>`) = default` |

### Vftable `0x142f415c0` · subobject +0x0 · 9 slots

COL `0x1432a96f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6f90` | `NMScalarDelete_1415f6f90` | - |
| 1 | `0x1415ad1f0` | `CNMGameLogWriteErrorLogFunc::Encode` | - |
| 2 | `0x1415ad130` | `CNMGameLogWriteErrorLogFunc::EncodeFramed` | - |
| 3 | `0x1415ad190` | `CNMGameLogWriteErrorLogFunc::EncodeDispatch` | - |
| 4 | `0x1415ad360` | `CNMGameLogWriteErrorLogFunc::Decode` | - |
| 5 | `0x1415ad270` | `CNMGameLogWriteErrorLogFunc::DecodeFramed` | - |
| 6 | `0x1415ad300` | `CNMGameLogWriteErrorLogFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab60` | `CNMGameLogWriteErrorLogFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGameLogWriteErrorLogFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:657`

## CNMGameLogWriteStageLogFunc

**class** · size 0x138 (pin) · bases `CNMFunc` (source) · vftable `0x142f41550` · source `src/ms2/placeholder/nmobjects.h:2892` · status partial

RTTI `CNMGameLogWriteStageLogFunc` · TD `0x143a909e8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `char` | `m_34[0x104]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGameLogWriteStageLogFunc` | - | `virtual`<br>`~CNMGameLogWriteStageLogFunc(`<br>`) = default` |

### Vftable `0x142f41550` · subobject +0x0 · 9 slots

COL `0x1432a9670` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6fd0` | `NMScalarDelete_1415f6fd0` | - |
| 1 | `0x1415ace20` | `CNMGameLogWriteStageLogFunc::Encode` | - |
| 2 | `0x1415acd60` | `CNMGameLogWriteStageLogFunc::EncodeFramed` | - |
| 3 | `0x1415acdc0` | `CNMGameLogWriteStageLogFunc::EncodeDispatch` | - |
| 4 | `0x1415acf90` | `CNMGameLogWriteStageLogFunc::Decode` | - |
| 5 | `0x1415acea0` | `CNMGameLogWriteStageLogFunc::DecodeFramed` | - |
| 6 | `0x1415acf30` | `CNMGameLogWriteStageLogFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab70` | `CNMGameLogWriteStageLogFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGameLogWriteStageLogFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:661`

## CNMGameServerCode

**class** · size 0x18 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3ca30` · source `src/ms2/placeholder/nmfunc.h:602` · status partial

RTTI `CNMGameServerCode` · TD `0x143a8e870` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_nServerCode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGameServerCode` | `0x1415edad0` | `virtual`<br>`~CNMGameServerCode() =`<br>`default` |

### Vftable `0x142f3ca30` · subobject +0x0 · 8 slots

COL `0x1432a37d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7010` | `NMScalarDelete_1415f7010` | - |
| 1 | `0x14157ac50` | `CNMGameServerCode::Encode` | - |
| 2 | `0x14157ab90` | `CNMGameServerCode::EncodeFramed` | - |
| 3 | `0x14157abf0` | `CNMGameServerCode::EncodeDispatch` | - |
| 4 | `0x14157ad80` | `CNMGameServerCode::Decode` | - |
| 5 | `0x14157ac90` | `CNMGameServerCode::DecodeFramed` | - |
| 6 | `0x14157ad20` | `CNMGameServerCode::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGameServerCode@@6B@`

## CNMGetConfigFunc

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d338` · source `src/ms2/placeholder/nmobjects.h:2912` · status partial

RTTI `CNMGetConfigFunc` · TD `0x143a8ebf0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `CNMMyGameInfo` | `m_48` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetConfigFunc` | - | `virtual ~CNMGetConfigFunc()`<br>`= default` |

### Vftable `0x142f3d338` · subobject +0x0 · 9 slots

COL `0x1432a41f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7050` | `NMScalarDelete_1415f7050` | - |
| 1 | `0x141581890` | `CNMGetConfigFunc::Encode` | - |
| 2 | `0x1415817d0` | `CNMGetConfigFunc::EncodeFramed` | - |
| 3 | `0x141581830` | `CNMGetConfigFunc::EncodeDispatch` | - |
| 4 | `0x141581ab0` | `CNMGetConfigFunc::Decode` | - |
| 5 | `0x1415819c0` | `CNMGetConfigFunc::DecodeFramed` | - |
| 6 | `0x141581a50` | `CNMGetConfigFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab80` | `CNMGetConfigFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetConfigFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:665`

## CNMGetConnConfigFunc

**class** · size 0x98 (pin) · bases `CNMFunc` (source) · vftable `0x142f3cf18` · source `src/ms2/placeholder/nmobjects.h:2937` · status partial

RTTI `CNMGetConnConfigFunc` · TD `0x143a8ea10` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMConnConfig` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetConnConfigFunc` | - | `virtual`<br>`~CNMGetConnConfigFunc()`<br>`= default` |

### Vftable `0x142f3cf18` · subobject +0x0 · 9 slots

COL `0x1432a3ca8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7090` | `NMScalarDelete_1415f7090` | - |
| 1 | `0x14157ee10` | `CNMGetConnConfigFunc::Encode` | - |
| 2 | `0x14157ed50` | `CNMGetConnConfigFunc::EncodeFramed` | - |
| 3 | `0x14157edb0` | `CNMGetConnConfigFunc::EncodeDispatch` | - |
| 4 | `0x14157ef80` | `CNMGetConnConfigFunc::Decode` | - |
| 5 | `0x14157ee90` | `CNMGetConnConfigFunc::DecodeFramed` | - |
| 6 | `0x14157ef20` | `CNMGetConnConfigFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab90` | `CNMGetConnConfigFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetConnConfigFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:669`

## CNMGetCountFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d4e0` · source `src/ms2/placeholder/nmobjects.h:2955` · status partial

RTTI `CNMGetCountFunc` · TD `0x143a8eca8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetCountFunc` | - | `virtual ~CNMGetCountFunc() =`<br>`default` |

### Vftable `0x142f3d4e0` · subobject +0x0 · 9 slots

COL `0x1432a4418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f70d0` | `NMScalarDelete_1415f70d0` | - |
| 1 | `0x141582b10` | `CNMGetCountFunc::Encode` | - |
| 2 | `0x141582a50` | `CNMGetCountFunc::EncodeFramed` | - |
| 3 | `0x141582ab0` | `CNMGetCountFunc::EncodeDispatch` | - |
| 4 | `0x141582c80` | `CNMGetCountFunc::Decode` | - |
| 5 | `0x141582b90` | `CNMGetCountFunc::DecodeFramed` | - |
| 6 | `0x141582c20` | `CNMGetCountFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faba0` | `CNMGetCountFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetCountFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:673`

## CNMGetDomainFunc

**class** · size 0x430 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d740` · source `src/ms2/placeholder/nmobjects.h:2975` · status partial

RTTI `CNMGetDomainFunc` · TD `0x143a8edb0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x400]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetDomainFunc` | - | `virtual ~CNMGetDomainFunc()`<br>`= default` |

### Vftable `0x142f3d740` · subobject +0x0 · 9 slots

COL `0x1432a4748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7110` | `NMScalarDelete_1415f7110` | - |
| 1 | `0x141584000` | `CNMGetDomainFunc::Encode` | - |
| 2 | `0x141583f40` | `CNMGetDomainFunc::EncodeFramed` | - |
| 3 | `0x141583fa0` | `CNMGetDomainFunc::EncodeDispatch` | - |
| 4 | `0x141584160` | `CNMGetDomainFunc::Decode` | - |
| 5 | `0x141584070` | `CNMGetDomainFunc::DecodeFramed` | - |
| 6 | `0x141584100` | `CNMGetDomainFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fabb0` | `CNMGetDomainFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetDomainFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:677`

## CNMGetFindUserResultFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f318` · source `src/ms2/placeholder/nmobjects.h:2993` · status partial

RTTI `CNMGetFindUserResultFunc` · TD `0x143a8fa48` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `std::vector<CNMFindUserInfo>` | `m_38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetFindUserResultFunc` | - | `virtual`<br>`~CNMGetFindUserResultFunc(`<br>`) = default` |

### Vftable `0x142f3f318` · subobject +0x0 · 9 slots

COL `0x1432a6ae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7150` | `NMScalarDelete_1415f7150` | - |
| 1 | `0x141596650` | `CNMGetFindUserResultFunc::Encode` | - |
| 2 | `0x141596590` | `CNMGetFindUserResultFunc::EncodeFramed` | - |
| 3 | `0x1415965f0` | `CNMGetFindUserResultFunc::EncodeDispatch` | - |
| 4 | `0x141596840` | `CNMGetFindUserResultFunc::Decode` | - |
| 5 | `0x141596750` | `CNMGetFindUserResultFunc::DecodeFramed` | - |
| 6 | `0x1415967e0` | `CNMGetFindUserResultFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fabc0` | `CNMGetFindUserResultFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetFindUserResultFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:681`

## CNMGetFriendInfoFunc

**class** · size 0x5c8 (pin) · bases `CNMFunc` (source) · vftable `0x142f3db60` · source `src/ms2/placeholder/nmobjects.h:3014` · status partial

RTTI `CNMGetFriendInfoFunc` · TD `0x143a8ef80` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `CNMFriendInfo` | `m_48` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetFriendInfoFunc` | - | `virtual`<br>`~CNMGetFriendInfoFunc()`<br>`= default` |

### Vftable `0x142f3db60` · subobject +0x0 · 9 slots

COL `0x1432a4c98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7190` | `NMScalarDelete_1415f7190` | - |
| 1 | `0x1415868a0` | `CNMGetFriendInfoFunc::Encode` | - |
| 2 | `0x1415867e0` | `CNMGetFriendInfoFunc::EncodeFramed` | - |
| 3 | `0x141586840` | `CNMGetFriendInfoFunc::EncodeDispatch` | - |
| 4 | `0x141586a70` | `CNMGetFriendInfoFunc::Decode` | - |
| 5 | `0x141586980` | `CNMGetFriendInfoFunc::DecodeFramed` | - |
| 6 | `0x141586a10` | `CNMGetFriendInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fabd0` | `CNMGetFriendInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetFriendInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:685`

## CNMGetFriendListFunc

**class** · size 0x68 (pin) · bases `CNMFunc` (source) · vftable `0x142f3daf8` · source `src/ms2/placeholder/nmobjects.h:3038` · status partial

RTTI `CNMGetFriendListFunc` · TD `0x143a8ef50` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NMKey64` | `m_30` |  |
| +0x38 | `std::vector<CNMCateFriendInfo>` | `m_38` |  |
| +0x50 | `std::vector<CNMFriendInfo>` | `m_50` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetFriendListFunc` | - | `virtual`<br>`~CNMGetFriendListFunc()`<br>`= default` |

### Vftable `0x142f3daf8` · subobject +0x0 · 9 slots

COL `0x1432a4c10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f71d0` | `NMScalarDelete_1415f71d0` | - |
| 1 | `0x141586260` | `CNMGetFriendListFunc::Encode` | - |
| 2 | `0x1415861a0` | `CNMGetFriendListFunc::EncodeFramed` | - |
| 3 | `0x141586200` | `CNMGetFriendListFunc::EncodeDispatch` | - |
| 4 | `0x1415864f0` | `CNMGetFriendListFunc::Decode` | - |
| 5 | `0x141586400` | `CNMGetFriendListFunc::DecodeFramed` | - |
| 6 | `0x141586490` | `CNMGetFriendListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fabe0` | `CNMGetFriendListFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetFriendListFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:689`

## CNMGetGameFriendTitleFunc

**class** · size 0xb8 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ef70` · source `src/ms2/placeholder/nmfunc.h:1229` · status partial

RTTI `CNMGetGameFriendTitleFunc` · TD `0x143a8f8a8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| +0x34 | `char` | `m_szTitle[0x84]` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetGameFriendTitleFunc` | - | `virtual`<br>`~CNMGetGameFriendTitleFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3ef70` · subobject +0x0 · 9 slots

COL `0x1432a6618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7210` | `NMScalarDelete_1415f7210` | - |
| 1 | `0x141594540` | `CNMGetGameFriendTitleFunc::Encode` | - |
| 2 | `0x141594480` | `CNMGetGameFriendTitleFunc::EncodeFramed` | - |
| 3 | `0x1415944e0` | `CNMGetGameFriendTitleFunc::EncodeDispatch` | - |
| 4 | `0x1415946b0` | `CNMGetGameFriendTitleFunc::Decode` | - |
| 5 | `0x1415945c0` | `CNMGetGameFriendTitleFunc::DecodeFramed` | - |
| 6 | `0x141594650` | `CNMGetGameFriendTitleFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fabf0` | `CNMGetGameFriendTitleFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMGetGameFriendTitleFunc@@6B@`

## CNMGetGameFullNameFunc

**class** · size 0xb8 (pin) · bases `CNMFunc` (source) · vftable `0x142f3eea0` · source `src/ms2/placeholder/nmfunc.h:1191` · status partial

RTTI `CNMGetGameFullNameFunc` · TD `0x143a8f848` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| +0x34 | `char` | `m_szName[0x84]` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetGameFullNameFunc` | - | `virtual`<br>`~CNMGetGameFullNameFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3eea0` · subobject +0x0 · 9 slots

COL `0x1432a6508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7250` | `NMScalarDelete_1415f7250` | - |
| 1 | `0x141593e00` | `CNMGetGameFullNameFunc::Encode` | - |
| 2 | `0x141593d40` | `CNMGetGameFullNameFunc::EncodeFramed` | - |
| 3 | `0x141593da0` | `CNMGetGameFullNameFunc::EncodeDispatch` | - |
| 4 | `0x141593f70` | `CNMGetGameFullNameFunc::Decode` | - |
| 5 | `0x141593e80` | `CNMGetGameFullNameFunc::DecodeFramed` | - |
| 6 | `0x141593f10` | `CNMGetGameFullNameFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac00` | `CNMGetGameFullNameFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMGetGameFullNameFunc@@6B@`

## CNMGetGameListFunc

**class** · size 0x58 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f180` · source `src/ms2/placeholder/nmobjects.h:3060` · status partial

RTTI `CNMGetGameListFunc` · TD `0x143a8f990` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMGameListData` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetGameListFunc` | - | `virtual ~CNMGetGameListFunc(`<br>`) = default` |

### Vftable `0x142f3f180` · subobject +0x0 · 9 slots

COL `0x1432a68c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7290` | `NMScalarDelete_1415f7290` | - |
| 1 | `0x141595880` | `CNMGetGameListFunc::Encode` | - |
| 2 | `0x1415957c0` | `CNMGetGameListFunc::EncodeFramed` | - |
| 3 | `0x141595820` | `CNMGetGameListFunc::EncodeDispatch` | - |
| 4 | `0x1415959f0` | `CNMGetGameListFunc::Decode` | - |
| 5 | `0x141595900` | `CNMGetGameListFunc::DecodeFramed` | - |
| 6 | `0x141595990` | `CNMGetGameListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac10` | `CNMGetGameListFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetGameListFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:693`

## CNMGetGameServerListFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ee30` · source `src/ms2/placeholder/nmfunc.h:1171` · status partial

RTTI `CNMGetGameServerListFunc` · TD `0x143a8f818` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| - | `int` | `m_n34` |  |
| +0x38 | `std::vector<CNMGameServerCode>` | `m_aServerCode` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetGameServerListFunc` | - | `virtual`<br>`~CNMGetGameServerListFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3ee30` · subobject +0x0 · 9 slots

COL `0x1432a6480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f72d0` | `NMScalarDelete_1415f72d0` | - |
| 1 | `0x141593980` | `CNMGetGameServerListFunc::Encode` | - |
| 2 | `0x1415938c0` | `CNMGetGameServerListFunc::EncodeFramed` | - |
| 3 | `0x141593920` | `CNMGetGameServerListFunc::EncodeDispatch` | - |
| 4 | `0x141593b70` | `CNMGetGameServerListFunc::Decode` | - |
| 5 | `0x141593a80` | `CNMGetGameServerListFunc::DecodeFramed` | - |
| 6 | `0x141593b10` | `CNMGetGameServerListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac20` | `CNMGetGameServerListFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMGetGameServerListFunc@@6B@`

## CNMGetGameServerNameFunc

**class** · size 0xb8 (pin) · bases `CNMFunc` (source) · vftable `0x142f3efe0` · source `src/ms2/placeholder/nmfunc.h:1248` · status partial

RTTI `CNMGetGameServerNameFunc` · TD `0x143a8f8d8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| +0x34 | `int` | `m_nServerCode` |  |
| +0x38 | `char` | `m_szName[0x80]` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetGameServerNameFunc` | - | `virtual`<br>`~CNMGetGameServerNameFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3efe0` · subobject +0x0 · 9 slots

COL `0x1432a66a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7310` | `NMScalarDelete_1415f7310` | - |
| 1 | `0x1415948f0` | `CNMGetGameServerNameFunc::Encode` | - |
| 2 | `0x141594830` | `CNMGetGameServerNameFunc::EncodeFramed` | - |
| 3 | `0x141594890` | `CNMGetGameServerNameFunc::EncodeDispatch` | - |
| 4 | `0x141594a70` | `CNMGetGameServerNameFunc::Decode` | - |
| 5 | `0x141594980` | `CNMGetGameServerNameFunc::DecodeFramed` | - |
| 6 | `0x141594a10` | `CNMGetGameServerNameFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac30` | `CNMGetGameServerNameFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMGetGameServerNameFunc@@6B@`

## CNMGetGameShortNameFunc

**class** · size 0xb8 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ef08` · source `src/ms2/placeholder/nmfunc.h:1210` · status partial

RTTI `CNMGetGameShortNameFunc` · TD `0x143a8f878` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| +0x34 | `char` | `m_szName[0x84]` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetGameShortNameFunc` | - | `virtual`<br>`~CNMGetGameShortNameFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3ef08` · subobject +0x0 · 9 slots

COL `0x1432a6590` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7350` | `NMScalarDelete_1415f7350` | - |
| 1 | `0x1415941a0` | `CNMGetGameShortNameFunc::Encode` | - |
| 2 | `0x1415940e0` | `CNMGetGameShortNameFunc::EncodeFramed` | - |
| 3 | `0x141594140` | `CNMGetGameShortNameFunc::EncodeDispatch` | - |
| 4 | `0x141594310` | `CNMGetGameShortNameFunc::Decode` | - |
| 5 | `0x141594220` | `CNMGetGameShortNameFunc::DecodeFramed` | - |
| 6 | `0x1415942b0` | `CNMGetGameShortNameFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac40` | `CNMGetGameShortNameFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMGetGameShortNameFunc@@6B@`

## CNMGetGameTokenFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f40a20` · source `src/ms2/placeholder/nmobjects.h:3079` · status partial

RTTI `CNMGetGameTokenFunc` · TD `0x143a904d0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMStr<0x20>` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetGameTokenFunc` | - | `virtual`<br>`~CNMGetGameTokenFunc() =`<br>`default` |

### Vftable `0x142f40a20` · subobject +0x0 · 9 slots

COL `0x1432a8818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7390` | `NMScalarDelete_1415f7390` | - |
| 1 | `0x1415a64d0` | `CNMGetGameTokenFunc::Encode` | - |
| 2 | `0x1415a6410` | `CNMGetGameTokenFunc::EncodeFramed` | - |
| 3 | `0x1415a6470` | `CNMGetGameTokenFunc::EncodeDispatch` | - |
| 4 | `0x1415a6660` | `CNMGetGameTokenFunc::Decode` | - |
| 5 | `0x1415a6570` | `CNMGetGameTokenFunc::DecodeFramed` | - |
| 6 | `0x1415a6600` | `CNMGetGameTokenFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac50` | `CNMGetGameTokenFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetGameTokenFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:697`

## CNMGetLocalConfigFunc

**class** · size 0x438 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d408` · source `src/ms2/placeholder/nmobjects.h:3100` · status partial

RTTI `CNMGetLocalConfigFunc` · TD `0x143a8ec48` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `char` | `m_34[0x404]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetLocalConfigFunc` | - | `virtual`<br>`~CNMGetLocalConfigFunc(`<br>`) = default` |

### Vftable `0x142f3d408` · subobject +0x0 · 9 slots

COL `0x1432a4308` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f73d0` | `NMScalarDelete_1415f73d0` | - |
| 1 | `0x1415823b0` | `CNMGetLocalConfigFunc::Encode` | - |
| 2 | `0x1415822f0` | `CNMGetLocalConfigFunc::EncodeFramed` | - |
| 3 | `0x141582350` | `CNMGetLocalConfigFunc::EncodeDispatch` | - |
| 4 | `0x141582520` | `CNMGetLocalConfigFunc::Decode` | - |
| 5 | `0x141582430` | `CNMGetLocalConfigFunc::DecodeFramed` | - |
| 6 | `0x1415824c0` | `CNMGetLocalConfigFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac60` | `CNMGetLocalConfigFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetLocalConfigFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:701`

## CNMGetMyGuildListExFunc

**class** · size 0x58 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e510` · source `src/ms2/placeholder/nmobjects.h:3121` · status partial

RTTI `CNMGetMyGuildListExFunc` · TD `0x143a8f3f0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMGuildListExInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetMyGuildListExFunc` | - | `virtual`<br>`~CNMGetMyGuildListExFunc(`<br>`) = default` |

### Vftable `0x142f3e510` · subobject +0x0 · 9 slots

COL `0x1432a58d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7410` | `NMScalarDelete_1415f7410` | - |
| 1 | `0x14158cd20` | `CNMGetMyGuildListExFunc::Encode` | - |
| 2 | `0x14158cc60` | `CNMGetMyGuildListExFunc::EncodeFramed` | - |
| 3 | `0x14158ccc0` | `CNMGetMyGuildListExFunc::EncodeDispatch` | - |
| 4 | `0x14158ce90` | `CNMGetMyGuildListExFunc::Decode` | - |
| 5 | `0x14158cda0` | `CNMGetMyGuildListExFunc::DecodeFramed` | - |
| 6 | `0x14158ce30` | `CNMGetMyGuildListExFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac70` | `CNMGetMyGuildListExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetMyGuildListExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:705`

## CNMGetMyInfoFunc

**class** · size 0x11f0 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d200` · source `src/ms2/placeholder/nmobjects.h:3139` · status partial

RTTI `CNMGetMyInfoFunc` · TD `0x143a8eb68` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMRealUserInfo` | `m_30` |  |
| +0x1d8 | `long long` | `m_1d8` |  |
| +0x1e0 | `long long` | `m_1e0` |  |
| +0x1e8 | `int` | `m_1e8` |  |
| +0x1ec | `int` | `m_1ec` |  |
| +0x1f0 | `char` | `m_1f0[0x1000]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetMyInfoFunc` | - | `virtual ~CNMGetMyInfoFunc()`<br>`= default` |

### Vftable `0x142f3d200` · subobject +0x0 · 9 slots

COL `0x1432a4060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7450` | `NMScalarDelete_1415f7450` | - |
| 1 | `0x141580a00` | `CNMGetMyInfoFunc::Encode` | - |
| 2 | `0x141580940` | `CNMGetMyInfoFunc::EncodeFramed` | - |
| 3 | `0x1415809a0` | `CNMGetMyInfoFunc::EncodeDispatch` | - |
| 4 | `0x141580be0` | `CNMGetMyInfoFunc::Decode` | - |
| 5 | `0x141580af0` | `CNMGetMyInfoFunc::DecodeFramed` | - |
| 6 | `0x141580b80` | `CNMGetMyInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac80` | `CNMGetMyInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetMyInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:709`

## CNMGetMyVirtualUserListFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d0b8` · source `src/ms2/placeholder/nmobjects.h:3163` · status partial

RTTI `CNMGetMyVirtualUserListFunc` · TD `0x143a8ead0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `std::vector<CNMVirtualUserInfo>` | `m_38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetMyVirtualUserListFunc` | - | `virtual`<br>`~CNMGetMyVirtualUserListFunc(`<br>`) = default` |

### Vftable `0x142f3d0b8` · subobject +0x0 · 9 slots

COL `0x1432a3ec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7490` | `NMScalarDelete_1415f7490` | - |
| 1 | `0x14157fd50` | `CNMGetMyVirtualUserListFunc::Encode` | - |
| 2 | `0x14157fc90` | `CNMGetMyVirtualUserListFunc::EncodeFramed` | - |
| 3 | `0x14157fcf0` | `CNMGetMyVirtualUserListFunc::EncodeDispatch` | - |
| 4 | `0x14157ff40` | `CNMGetMyVirtualUserListFunc::Decode` | - |
| 5 | `0x14157fe50` | `CNMGetMyVirtualUserListFunc::DecodeFramed` | - |
| 6 | `0x14157fee0` | `CNMGetMyVirtualUserListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fac90` | `CNMGetMyVirtualUserListFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetMyVirtualUserListFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:713`

## CNMGetNexonPassportFunc

**class** · size 0x1038 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d8e0` · source `src/ms2/placeholder/nmobjects.h:3185` · status partial

RTTI `CNMGetNexonPassportFunc` · TD `0x143a8ee60` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `char` | `m_34[0x1004]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetNexonPassportFunc` | - | `virtual`<br>`~CNMGetNexonPassportFunc(`<br>`) = default` |

### Vftable `0x142f3d8e0` · subobject +0x0 · 9 slots

COL `0x1432a4968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f74d0` | `NMScalarDelete_1415f74d0` | - |
| 1 | `0x141584ea0` | `CNMGetNexonPassportFunc::Encode` | - |
| 2 | `0x141584de0` | `CNMGetNexonPassportFunc::EncodeFramed` | - |
| 3 | `0x141584e40` | `CNMGetNexonPassportFunc::EncodeDispatch` | - |
| 4 | `0x141585010` | `CNMGetNexonPassportFunc::Decode` | - |
| 5 | `0x141584f20` | `CNMGetNexonPassportFunc::DecodeFramed` | - |
| 6 | `0x141584fb0` | `CNMGetNexonPassportFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faca0` | `CNMGetNexonPassportFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetNexonPassportFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:717`

## CNMGetNoteBox2Func

**class** · size 0x60 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e358` · source `src/ms2/placeholder/nmobjects.h:241` · status partial

RTTI `CNMGetNoteBox2Func` · TD `0x143a8f328` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_30, m_34,` | `m_38` |  |
| - | `std::vector<CNMNoteInfo2>` | `m_40` |  |
| - | `unsigned` | `m_58` | inferred: reply flag stored<br>from ReadU8 at +0x58; no ctor<br>store. |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetNoteBox2Func` | - | `virtual ~CNMGetNoteBox2Func(`<br>`) = default` |

### Vftable `0x142f3e358` · subobject +0x0 · 9 slots

COL `0x1432a56b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7510` | `NMScalarDelete_1415f7510` | - |
| 1 | `0x14158bbd0` | `CNMGetNoteBox2Func::Encode` | - |
| 2 | `0x14158bb10` | `CNMGetNoteBox2Func::EncodeFramed` | - |
| 3 | `0x14158bb70` | `CNMGetNoteBox2Func::EncodeDispatch` | - |
| 4 | `0x14158bdf0` | `CNMGetNoteBox2Func::Decode` | - |
| 5 | `0x14158bd00` | `CNMGetNoteBox2Func::DecodeFramed` | - |
| 6 | `0x14158bd90` | `CNMGetNoteBox2Func::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415facb0` | `CNMGetNoteBox2Func::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetNoteBox2Func@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:721`

## CNMGetNoteBoxFunc

**class** · size 0x60 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e148` · source `src/ms2/placeholder/nmobjects.h:262` · status partial

RTTI `CNMGetNoteBoxFunc` · TD `0x143a8f240` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_30, m_34,` | `m_38` |  |
| - | `std::vector<CNMNoteInfo>` | `m_40` |  |
| - | `unsigned` | `m_58` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetNoteBoxFunc` | - | `virtual ~CNMGetNoteBoxFunc(`<br>`) = default` |

### Vftable `0x142f3e148` · subobject +0x0 · 9 slots

COL `0x1432a5408` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7550` | `NMScalarDelete_1415f7550` | - |
| 1 | `0x14158a440` | `CNMGetNoteBoxFunc::Encode` | - |
| 2 | `0x14158a380` | `CNMGetNoteBoxFunc::EncodeFramed` | - |
| 3 | `0x14158a3e0` | `CNMGetNoteBoxFunc::EncodeDispatch` | - |
| 4 | `0x14158a660` | `CNMGetNoteBoxFunc::Decode` | - |
| 5 | `0x14158a570` | `CNMGetNoteBoxFunc::DecodeFramed` | - |
| 6 | `0x14158a600` | `CNMGetNoteBoxFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415facc0` | `CNMGetNoteBoxFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetNoteBoxFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:725`

## CNMGetNxHWIDFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3da28` · source `src/ms2/placeholder/nmobjects.h:3205` · status partial

RTTI `CNMGetNxHWIDFunc` · TD `0x143a8eef8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMStr<0x40>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetNxHWIDFunc` | - | `virtual ~CNMGetNxHWIDFunc()`<br>`= default` |

### Vftable `0x142f3da28` · subobject +0x0 · 9 slots

COL `0x1432a4b00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7590` | `NMScalarDelete_1415f7590` | - |
| 1 | `0x1415857f0` | `CNMGetNxHWIDFunc::Encode` | - |
| 2 | `0x141585730` | `CNMGetNxHWIDFunc::EncodeFramed` | - |
| 3 | `0x141585790` | `CNMGetNxHWIDFunc::EncodeDispatch` | - |
| 4 | `0x141585950` | `CNMGetNxHWIDFunc::Decode` | - |
| 5 | `0x141585860` | `CNMGetNxHWIDFunc::DecodeFramed` | - |
| 6 | `0x1415858f0` | `CNMGetNxHWIDFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415facd0` | `CNMGetNxHWIDFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetNxHWIDFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:729`

## CNMGetPathFunc

**class** · size 0x138 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f050` · source `src/ms2/placeholder/nmobjects.h:3223` · status partial

RTTI `CNMGetPathFunc` · TD `0x143a8f908` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `char` | `m_34[0x104]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetPathFunc` | - | `virtual ~CNMGetPathFunc() =`<br>`default` |

### Vftable `0x142f3f050` · subobject +0x0 · 9 slots

COL `0x1432a6728` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f75d0` | `NMScalarDelete_1415f75d0` | - |
| 1 | `0x141594ca0` | `CNMGetPathFunc::Encode` | - |
| 2 | `0x141594be0` | `CNMGetPathFunc::EncodeFramed` | - |
| 3 | `0x141594c40` | `CNMGetPathFunc::EncodeDispatch` | - |
| 4 | `0x141594e10` | `CNMGetPathFunc::Decode` | - |
| 5 | `0x141594d20` | `CNMGetPathFunc::DecodeFramed` | - |
| 6 | `0x141594db0` | `CNMGetPathFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415face0` | `CNMGetPathFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetPathFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:733`

## CNMGetRejectedUserListFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e3c0` · source `src/ms2/placeholder/nmobjects.h:3243` · status partial

RTTI `CNMGetRejectedUserListFunc` · TD `0x143a8f358` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::vector<CNMRejectedUser>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetRejectedUserListFunc` | - | `virtual`<br>`~CNMGetRejectedUserListFunc(`<br>`) = default` |

### Vftable `0x142f3e3c0` · subobject +0x0 · 9 slots

COL `0x1432a5738` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7610` | `NMScalarDelete_1415f7610` | - |
| 1 | `0x14158c0c0` | `CNMGetRejectedUserListFunc::Encode` | - |
| 2 | `0x14158c000` | `CNMGetRejectedUserListFunc::EncodeFramed` | - |
| 3 | `0x14158c060` | `CNMGetRejectedUserListFunc::EncodeDispatch` | - |
| 4 | `0x14158c2a0` | `CNMGetRejectedUserListFunc::Decode` | - |
| 5 | `0x14158c1b0` | `CNMGetRejectedUserListFunc::DecodeFramed` | - |
| 6 | `0x14158c240` | `CNMGetRejectedUserListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415facf0` | `CNMGetRejectedUserListFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetRejectedUserListFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:737`

## CNMGetSecurityCodeCNFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d948` · source `src/ms2/placeholder/nmobjects.h:3261` · status partial

RTTI `CNMGetSecurityCodeCNFunc` · TD `0x143a8ee90` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetSecurityCodeCNFunc` | - | `virtual`<br>`~CNMGetSecurityCodeCNFunc(`<br>`) = default` |

### Vftable `0x142f3d948` · subobject +0x0 · 9 slots

COL `0x1432a49f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7650` | `NMScalarDelete_1415f7650` | - |
| 1 | `0x1415851c0` | `CNMGetSecurityCodeCNFunc::Encode` | - |
| 2 | `0x141585100` | `CNMGetSecurityCodeCNFunc::EncodeFramed` | - |
| 3 | `0x141585160` | `CNMGetSecurityCodeCNFunc::EncodeDispatch` | - |
| 4 | `0x141585320` | `CNMGetSecurityCodeCNFunc::Decode` | - |
| 5 | `0x141585230` | `CNMGetSecurityCodeCNFunc::DecodeFramed` | - |
| 6 | `0x1415852c0` | `CNMGetSecurityCodeCNFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad00` | `CNMGetSecurityCodeCNFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetSecurityCodeCNFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:741`

## CNMGetSecurityQuestionFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d9b8` · source `src/ms2/placeholder/nmobjects.h:3279` · status partial

RTTI `CNMGetSecurityQuestionFunc` · TD `0x143a8eec0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMStr<0x400>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetSecurityQuestionFunc` | - | `virtual`<br>`~CNMGetSecurityQuestionFunc(`<br>`) = default` |

### Vftable `0x142f3d9b8` · subobject +0x0 · 9 slots

COL `0x1432a4a78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7690` | `NMScalarDelete_1415f7690` | - |
| 1 | `0x1415854c0` | `CNMGetSecurityQuestionFunc::Encode` | - |
| 2 | `0x141585400` | `CNMGetSecurityQuestionFunc::EncodeFramed` | - |
| 3 | `0x141585460` | `CNMGetSecurityQuestionFunc::EncodeDispatch` | - |
| 4 | `0x141585620` | `CNMGetSecurityQuestionFunc::Decode` | - |
| 5 | `0x141585530` | `CNMGetSecurityQuestionFunc::DecodeFramed` | - |
| 6 | `0x1415855c0` | `CNMGetSecurityQuestionFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad10` | `CNMGetSecurityQuestionFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetSecurityQuestionFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:745`

## CNMGetServerInfoFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3da90` · source `src/ms2/placeholder/nmobjects.h:284` · status partial

RTTI `CNMGetServerInfoFunc` · TD `0x143a8ef20` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_30,` | `m_34` |  |
| +0x38 | `std::vector<CNMSetServerInfoFunc::`<br>`RequestInfo>` | `m_requests` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetServerInfoFunc` | - | `virtual`<br>`~CNMGetServerInfoFunc()`<br>`= default` |

### Vftable `0x142f3da90` · subobject +0x0 · 9 slots

COL `0x1432a4b88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f76d0` | `NMScalarDelete_1415f76d0` | - |
| 1 | `0x141585b90` | `CNMGetServerInfoFunc::Encode` | - |
| 2 | `0x141585ad0` | `CNMGetServerInfoFunc::EncodeFramed` | - |
| 3 | `0x141585b30` | `CNMGetServerInfoFunc::EncodeDispatch` | - |
| 4 | `0x141585eb0` | `CNMGetServerInfoFunc::Decode` | - |
| 5 | `0x141585dc0` | `CNMGetServerInfoFunc::DecodeFramed` | - |
| 6 | `0x141585e50` | `CNMGetServerInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad20` | `CNMGetServerInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetServerInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:749`

## CNMGetSessionValueFunc

**class** · size 0x150 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f118` · source `src/ms2/placeholder/nmfunc.h:1052` · status partial

RTTI `CNMGetSessionValueFunc` · TD `0x143a8f960` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_szName[0x20]` |  |
| +0x50 | `char` | `m_szValue[0x100]` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetSessionValueFunc` | `0x1415edf70` | `virtual`<br>`~CNMGetSessionValueFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8(`<br>`)` |

### Vftable `0x142f3f118` · subobject +0x0 · 9 slots

COL `0x1432a6838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7710` | `NMScalarDelete_1415f7710` | - |
| 1 | `0x141595530` | `CNMGetSessionValueFunc::Encode` | - |
| 2 | `0x141595470` | `CNMGetSessionValueFunc::EncodeFramed` | - |
| 3 | `0x1415954d0` | `CNMGetSessionValueFunc::EncodeDispatch` | - |
| 4 | `0x1415956a0` | `CNMGetSessionValueFunc::Decode` | - |
| 5 | `0x1415955b0` | `CNMGetSessionValueFunc::DecodeFramed` | - |
| 6 | `0x141595640` | `CNMGetSessionValueFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad30` | `CNMGetSessionValueFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMGetSessionValueFunc@@6B@`

## CNMGetSupportGameListFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3edc0` · source `src/ms2/placeholder/nmfunc.h:1151` · status partial

RTTI `CNMGetSupportGameListFunc` · TD `0x143a8f7e8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n30` |  |
| - | `int` | `m_n34` |  |
| +0x38 | `std::vector<CNMGameCode>` | `m_aGameCode` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetSupportGameListFunc` | `0x1415edf90` | `virtual`<br>`~CNMGetSupportGameListFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8(`<br>`)` |

### Vftable `0x142f3edc0` · subobject +0x0 · 9 slots

COL `0x1432a63f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7750` | `NMScalarDelete_1415f7750` | - |
| 1 | `0x141593500` | `CNMGetSupportGameListFunc::Encode` | - |
| 2 | `0x141593440` | `CNMGetSupportGameListFunc::EncodeFramed` | - |
| 3 | `0x1415934a0` | `CNMGetSupportGameListFunc::EncodeDispatch` | - |
| 4 | `0x1415936f0` | `CNMGetSupportGameListFunc::Decode` | - |
| 5 | `0x141593600` | `CNMGetSupportGameListFunc::DecodeFramed` | - |
| 6 | `0x141593690` | `CNMGetSupportGameListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad40` | `CNMGetSupportGameListFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMGetSupportGameListFunc@@6B@`

## CNMGetUrlExFunc

**class** · size 0x760 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ec20` · source `src/ms2/placeholder/nmfunc.h:1022` · status partial

RTTI `CNMGetUrlExFunc` · TD `0x143a8f730` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nUrlType` |  |
| +0x34 | `int` | `m_nGameCode` | (type 1) |
| +0x38 | `int` | `m_n38` | (type 2) |
| - | `int` | `m_n3c` |  |
| +0x40 | `unsigned __int64` | `m_n40` | (type 3) |
| +0x48 | `char` | `m_sz48[0x200]` | (type 4) |
| +0x248 | `int` | `m_n248` | (type 1) |
| +0x24c | `char` | `m_sz24c[0x100]` | (type 1) |
| - | `int` | `m_n34c` |  |
| - | `int` | `m_n350` |  |
| - | `int` | `m_n354` |  |
| - | `int` | `m_n358` |  |
| +0x35c | `char` | `m_szUrl[0x404]` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetUrlExFunc` | `0x1415edfc0` | `virtual ~CNMGetUrlExFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3ec20` · subobject +0x0 · 9 slots

COL `0x1432a61d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7790` | `NMScalarDelete_1415f7790` | - |
| 1 | `0x141592110` | `CNMGetUrlExFunc::Encode` | - |
| 2 | `0x141592050` | `CNMGetUrlExFunc::EncodeFramed` | - |
| 3 | `0x1415920b0` | `CNMGetUrlExFunc::EncodeDispatch` | - |
| 4 | `0x141592380` | `CNMGetUrlExFunc::Decode` | - |
| 5 | `0x141592290` | `CNMGetUrlExFunc::DecodeFramed` | - |
| 6 | `0x141592320` | `CNMGetUrlExFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad50` | `CNMGetUrlExFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMGetUrlExFunc@@6B@`

## CNMGetUrlFunc

**class** · size 0x650 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ebc0` · source `src/ms2/placeholder/nmobjects.h:3297` · status partial

RTTI `CNMGetUrlFunc` · TD `0x143a8f708` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `char` | `m_40[0x100]` |  |
| +0x140 | `int` | `m_140` |  |
| +0x144 | `char` | `m_144[0x100]` |  |
| +0x244 | `int` | `m_244` |  |
| +0x248 | `int` | `m_248` |  |
| +0x24c | `int` | `m_24c` |  |
| +0x250 | `char` | `m_250[0x400]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetUrlFunc` | - | `virtual ~CNMGetUrlFunc() =`<br>`default` |

### Vftable `0x142f3ebc0` · subobject +0x0 · 9 slots

COL `0x1432a6150` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f77d0` | `NMScalarDelete_1415f77d0` | - |
| 1 | `0x141591b10` | `CNMGetUrlFunc::Encode` | - |
| 2 | `0x141591a50` | `CNMGetUrlFunc::EncodeFramed` | - |
| 3 | `0x141591ab0` | `CNMGetUrlFunc::EncodeDispatch` | - |
| 4 | `0x141591d70` | `CNMGetUrlFunc::Decode` | - |
| 5 | `0x141591c80` | `CNMGetUrlFunc::DecodeFramed` | - |
| 6 | `0x141591d10` | `CNMGetUrlFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad60` | `CNMGetUrlFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetUrlFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:753`

## CNMGetUserDataListFunc

**class** · size 0x80040 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d268` · source `src/ms2/placeholder/nmobjects.h:304` · status partial

RTTI `CNMGetUserDataListFunc` · TD `0x143a8eb90` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `unsigned char` | `m_3c[0x80000]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetUserDataListFunc` | - | `virtual`<br>`~CNMGetUserDataListFunc(`<br>`) = default` |

### Vftable `0x142f3d268` · subobject +0x0 · 9 slots

COL `0x1432a40e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7810` | `NMScalarDelete_1415f7810` | - |
| 1 | `0x141580e30` | `CNMGetUserDataListFunc::Encode` | - |
| 2 | `0x141580d70` | `CNMGetUserDataListFunc::EncodeFramed` | - |
| 3 | `0x141580dd0` | `CNMGetUserDataListFunc::EncodeDispatch` | - |
| 4 | `0x141580fc0` | `CNMGetUserDataListFunc::Decode` | - |
| 5 | `0x141580ed0` | `CNMGetUserDataListFunc::DecodeFramed` | - |
| 6 | `0x141580f60` | `CNMGetUserDataListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad70` | `CNMGetUserDataListFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetUserDataListFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:757`

## CNMGetUserInfoFunc

**class** · size 0x78 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f250` · source `src/ms2/placeholder/nmobjects.h:3325` · status partial

RTTI `CNMGetUserInfoFunc` · TD `0x143a8f9f0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x40]` |  |
| +0x70 | `int` | `m_70` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGetUserInfoFunc` | - | `virtual ~CNMGetUserInfoFunc(`<br>`) = default` |

### Vftable `0x142f3f250` · subobject +0x0 · 9 slots

COL `0x1432a69d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7850` | `NMScalarDelete_1415f7850` | - |
| 1 | `0x141595ee0` | `CNMGetUserInfoFunc::Encode` | - |
| 2 | `0x141595e20` | `CNMGetUserInfoFunc::EncodeFramed` | - |
| 3 | `0x141595e80` | `CNMGetUserInfoFunc::EncodeDispatch` | - |
| 4 | `0x141596050` | `CNMGetUserInfoFunc::Decode` | - |
| 5 | `0x141595f60` | `CNMGetUserInfoFunc::DecodeFramed` | - |
| 6 | `0x141595ff0` | `CNMGetUserInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad80` | `CNMGetUserInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGetUserInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:761`

## CNMGSGetInviteCandidateListFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f40160` · source `src/ms2/placeholder/nmobjects.h:2486` · status partial

RTTI `CNMGSGetInviteCandidateListFunc` · TD `0x143a900d8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::vector<CNMFriendInfo>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSGetInviteCandidateListFunc` | - | `virtual`<br>`~CNMGSGetInviteCandidateListFunc(`<br>`) = default` |

### Vftable `0x142f40160` · subobject +0x0 · 9 slots

COL `0x1432a7cf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6990` | `NMScalarDelete_1415f6990` | - |
| 1 | `0x1415a0ae0` | `CNMGSGetInviteCandidateListFunc::Encode` | - |
| 2 | `0x1415a0a20` | `CNMGSGetInviteCandidateListFunc::`<br>`EncodeFramed` | - |
| 3 | `0x1415a0a80` | `CNMGSGetInviteCandidateListFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x1415a0cc0` | `CNMGSGetInviteCandidateListFunc::Decode` | - |
| 5 | `0x1415a0bd0` | `CNMGSGetInviteCandidateListFunc::`<br>`DecodeFramed` | - |
| 6 | `0x1415a0c60` | `CNMGSGetInviteCandidateListFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa10` | `CNMGSGetInviteCandidateListFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGSGetInviteCandidateListFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:573`

## CNMGSGetMemberListFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f400f8` · source `src/ms2/placeholder/nmobjects.h:2506` · status partial

RTTI `CNMGSGetMemberListFunc` · TD `0x143a900a8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::vector<CNMSessionMemberInfo>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSGetMemberListFunc` | - | `virtual`<br>`~CNMGSGetMemberListFunc(`<br>`) = default` |

### Vftable `0x142f400f8` · subobject +0x0 · 9 slots

COL `0x1432a7c68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f69d0` | `NMScalarDelete_1415f69d0` | - |
| 1 | `0x1415a0660` | `CNMGSGetMemberListFunc::Encode` | - |
| 2 | `0x1415a05a0` | `CNMGSGetMemberListFunc::EncodeFramed` | - |
| 3 | `0x1415a0600` | `CNMGSGetMemberListFunc::EncodeDispatch` | - |
| 4 | `0x1415a0840` | `CNMGSGetMemberListFunc::Decode` | - |
| 5 | `0x1415a0750` | `CNMGSGetMemberListFunc::DecodeFramed` | - |
| 6 | `0x1415a07e0` | `CNMGSGetMemberListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa20` | `CNMGSGetMemberListFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGSGetMemberListFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:577`

## CNMGSGetSessionInfoFunc

**class** · size 0x90 (pin) · bases `CNMFunc` (source) · vftable `0x142f40020` · source `src/ms2/placeholder/nmobjects.h:2554` · status partial

RTTI `CNMGSGetSessionInfoFunc` · TD `0x143a90040` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMSessionInfo` | `m_30` |  |
| +0x78 | `std::vector<CNMSessionMemberInfo>` | `m_78` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSGetSessionInfoFunc` | - | `virtual`<br>`~CNMGSGetSessionInfoFunc(`<br>`) = default` |

### Vftable `0x142f40020` · subobject +0x0 · 9 slots

COL `0x1432a7b58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6a10` | `NMScalarDelete_1415f6a10` | - |
| 1 | `0x14159fe50` | `CNMGSGetSessionInfoFunc::Encode` | - |
| 2 | `0x14159fd90` | `CNMGSGetSessionInfoFunc::EncodeFramed` | - |
| 3 | `0x14159fdf0` | `CNMGSGetSessionInfoFunc::EncodeDispatch` | - |
| 4 | `0x1415a0050` | `CNMGSGetSessionInfoFunc::Decode` | - |
| 5 | `0x14159ff60` | `CNMGSGetSessionInfoFunc::DecodeFramed` | - |
| 6 | `0x14159fff0` | `CNMGSGetSessionInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa30` | `CNMGSGetSessionInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGSGetSessionInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:581`

## CNMGSInviteRejectedEvent

**class** · size 0x100 (pin) · bases `CNMEvent` (source) · vftable `0x142f42cd0` · source `src/ms2/placeholder/nmobjects.h:2574` · status partial

TD `0x143a912d8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionInfo` | `m_30` |  |
| +0x78 | `char` | `m_78[0x40]` |  |
| +0xb8 | `char` | `m_b8[0x40]` |  |
| +0xf8 | `int` | `m_f8` |  |
| +0xfc | `int` | `m_fc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSInviteRejectedEvent` | - | `virtual`<br>`~CNMGSInviteRejectedEvent(`<br>`) = default` |

### Vftable `0x142f42cd0` · subobject +0x0 · 12 slots

COL `0x1432aaed8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6a50` | `NMScalarDelete_1415f6a50` | - |
| 1 | `0x1415bd410` | `FUN_1415bd410` | - |
| 2 | `0x1415bd350` | `FUN_1415bd350` | - |
| 3 | `0x1415bd3b0` | `FUN_1415bd3b0` | - |
| 4 | `0x1415bd5c0` | `FUN_1415bd5c0` | - |
| 5 | `0x1415bd4d0` | `FUN_1415bd4d0` | - |
| 6 | `0x1415bd560` | `FUN_1415bd560` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa40` | `CNMGSInviteRejectedEvent::vfunc_8` | - |
| 9 | `0x1415fb510` | `CNMGSInviteRejectedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:585`

## CNMGSInviteUserExFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f40238` · source `src/ms2/placeholder/nmobjects.h:2590` · status partial

RTTI `CNMGSInviteUserExFunc` · TD `0x143a90140` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSInviteUserExFunc` | - | `virtual`<br>`~CNMGSInviteUserExFunc(`<br>`) = default` |

### Vftable `0x142f40238` · subobject +0x0 · 9 slots

COL `0x1432a7e00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6a90` | `NMScalarDelete_1415f6a90` | - |
| 1 | `0x1415a1350` | `CNMGSInviteUserExFunc::Encode` | - |
| 2 | `0x1415a1290` | `CNMGSInviteUserExFunc::EncodeFramed` | - |
| 3 | `0x1415a12f0` | `CNMGSInviteUserExFunc::EncodeDispatch` | - |
| 4 | `0x1415a14f0` | `CNMGSInviteUserExFunc::Decode` | - |
| 5 | `0x1415a1400` | `CNMGSInviteUserExFunc::DecodeFramed` | - |
| 6 | `0x1415a1490` | `CNMGSInviteUserExFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa50` | `CNMGSInviteUserExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGSInviteUserExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:589`

## CNMGSInviteUserFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f401d0` · source `src/ms2/placeholder/nmobjects.h:2614` · status partial

RTTI `CNMGSInviteUserFunc` · TD `0x143a90110` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSInviteUserFunc` | - | `virtual`<br>`~CNMGSInviteUserFunc() =`<br>`default` |

### Vftable `0x142f401d0` · subobject +0x0 · 9 slots

COL `0x1432a7d78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6ad0` | `NMScalarDelete_1415f6ad0` | - |
| 1 | `0x1415a0f80` | `CNMGSInviteUserFunc::Encode` | - |
| 2 | `0x1415a0ec0` | `CNMGSInviteUserFunc::EncodeFramed` | - |
| 3 | `0x1415a0f20` | `CNMGSInviteUserFunc::EncodeDispatch` | - |
| 4 | `0x1415a1100` | `CNMGSInviteUserFunc::Decode` | - |
| 5 | `0x1415a1010` | `CNMGSInviteUserFunc::DecodeFramed` | - |
| 6 | `0x1415a10a0` | `CNMGSInviteUserFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa60` | `CNMGSInviteUserFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGSInviteUserFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:593`

## CNMGSMemberInfoChangedEvent

**class** · size 0x220 (pin) · bases `CNMEvent` (source) · vftable `0x142f42bc8` · source `src/ms2/placeholder/nmobjects.h:2636` · status partial

TD `0x143a91270` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionMemberInfo` | `m_30` |  |
| +0x128 | `CNMSessionMemberInfo` | `m_128` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSMemberInfoChangedEvent` | - | `virtual`<br>`~CNMGSMemberInfoChangedEvent(`<br>`) = default` |

### Vftable `0x142f42bc8` · subobject +0x0 · 12 slots

COL `0x1432aadc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6b10` | `NMScalarDelete_1415f6b10` | - |
| 1 | `0x1415bc9b0` | `FUN_1415bc9b0` | - |
| 2 | `0x1415bc8f0` | `FUN_1415bc8f0` | - |
| 3 | `0x1415bc950` | `FUN_1415bc950` | - |
| 4 | `0x1415bcb50` | `FUN_1415bcb50` | - |
| 5 | `0x1415bca60` | `FUN_1415bca60` | - |
| 6 | `0x1415bcaf0` | `FUN_1415bcaf0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa70` | `CNMGSMemberInfoChangedEvent::vfunc_8` | - |
| 9 | `0x1415fb520` | `CNMGSMemberInfoChangedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:597`

## CNMGSMemberLeavedEvent

**class** · size 0x128 (pin) · bases `CNMEvent` (source) · vftable `0x142f42b48` · source `src/ms2/placeholder/nmobjects.h:2649` · status partial

TD `0x143a91240` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionMemberInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSMemberLeavedEvent` | - | `virtual`<br>`~CNMGSMemberLeavedEvent(`<br>`) = default` |

### Vftable `0x142f42b48` · subobject +0x0 · 12 slots

COL `0x1432aad40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6b50` | `NMScalarDelete_1415f6b50` | - |
| 1 | `0x1415bc5c0` | `FUN_1415bc5c0` | - |
| 2 | `0x1415bc500` | `FUN_1415bc500` | - |
| 3 | `0x1415bc560` | `FUN_1415bc560` | - |
| 4 | `0x1415bc730` | `FUN_1415bc730` | - |
| 5 | `0x1415bc640` | `FUN_1415bc640` | - |
| 6 | `0x1415bc6d0` | `FUN_1415bc6d0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa80` | `CNMGSMemberLeavedEvent::vfunc_8` | - |
| 9 | `0x1415fb530` | `CNMGSMemberLeavedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:601`

## CNMGSNewMemberJoinedEvent

**class** · size 0x128 (pin) · bases `CNMEvent` (source) · vftable `0x142f42ac0` · source `src/ms2/placeholder/nmobjects.h:2661` · status partial

TD `0x143a91210` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionMemberInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSNewMemberJoinedEvent` | - | `virtual`<br>`~CNMGSNewMemberJoinedEvent(`<br>`) = default` |

### Vftable `0x142f42ac0` · subobject +0x0 · 12 slots

COL `0x1432aacb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6b90` | `NMScalarDelete_1415f6b90` | - |
| 1 | `0x1415bc210` | `FUN_1415bc210` | - |
| 2 | `0x1415bc150` | `FUN_1415bc150` | - |
| 3 | `0x1415bc1b0` | `FUN_1415bc1b0` | - |
| 4 | `0x1415bc380` | `FUN_1415bc380` | - |
| 5 | `0x1415bc290` | `FUN_1415bc290` | - |
| 6 | `0x1415bc320` | `FUN_1415bc320` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faa90` | `CNMGSNewMemberJoinedEvent::vfunc_8` | - |
| 9 | `0x1415fb540` | `CNMGSNewMemberJoinedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:605`

## CNMGSRegisterCallbackFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ff48` · source `src/ms2/placeholder/nmobjects.h:2673` · status partial

RTTI `CNMGSRegisterCallbackFunc` · TD `0x143a8ffe0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSRegisterCallbackFunc` | - | `virtual`<br>`~CNMGSRegisterCallbackFunc(`<br>`) = default` |

### Vftable `0x142f3ff48` · subobject +0x0 · 9 slots

COL `0x1432a7a48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6bd0` | `NMScalarDelete_1415f6bd0` | - |
| 1 | `0x14159f770` | `CNMGSRegisterCallbackFunc::Encode` | - |
| 2 | `0x14159f6b0` | `CNMGSRegisterCallbackFunc::EncodeFramed` | - |
| 3 | `0x14159f710` | `CNMGSRegisterCallbackFunc::EncodeDispatch` | - |
| 4 | `0x14159f8e0` | `CNMGSRegisterCallbackFunc::Decode` | - |
| 5 | `0x14159f7f0` | `CNMGSRegisterCallbackFunc::DecodeFramed` | - |
| 6 | `0x14159f880` | `CNMGSRegisterCallbackFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faaa0` | `CNMGSRegisterCallbackFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGSRegisterCallbackFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:609`

## CNMGSSessionClosedEvent

**class** · size 0x78 (pin) · bases `CNMEvent` (source) · vftable `0x142f429b8` · source `src/ms2/placeholder/nmobjects.h:2693` · status partial

TD `0x143a911a8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSSessionClosedEvent` | - | `virtual`<br>`~CNMGSSessionClosedEvent(`<br>`) = default` |

### Vftable `0x142f429b8` · subobject +0x0 · 12 slots

COL `0x1432aaba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6c10` | `NMScalarDelete_1415f6c10` | - |
| 1 | `0x1415bbab0` | `FUN_1415bbab0` | - |
| 2 | `0x1415bb9f0` | `FUN_1415bb9f0` | - |
| 3 | `0x1415bba50` | `FUN_1415bba50` | - |
| 4 | `0x1415bbc20` | `FUN_1415bbc20` | - |
| 5 | `0x1415bbb30` | `FUN_1415bbb30` | - |
| 6 | `0x1415bbbc0` | `FUN_1415bbbc0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faab0` | `CNMGSSessionClosedEvent::vfunc_8` | - |
| 9 | `0x1415fb550` | `CNMGSSessionClosedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:613`

## CNMGSSessionCreatedEvent

**class** · size 0x98 (pin) · bases `CNMEvent` (source) · vftable `0x142f42828` · source `src/ms2/placeholder/nmobjects.h:2705` · status partial

TD `0x143a91110` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionInfo` | `m_30` |  |
| +0x78 | `std::vector<CNMSessionMemberInfo>` | `m_78` |  |
| +0x90 | `int` | `m_90` |  |
| +0x94 | `int` | `m_94` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSSessionCreatedEvent` | - | `virtual`<br>`~CNMGSSessionCreatedEvent(`<br>`) = default` |

### Vftable `0x142f42828` · subobject +0x0 · 12 slots

COL `0x1432aaa10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6c50` | `NMScalarDelete_1415f6c50` | - |
| 1 | `0x1415baba0` | `FUN_1415baba0` | - |
| 2 | `0x1415baae0` | `FUN_1415baae0` | - |
| 3 | `0x1415bab40` | `FUN_1415bab40` | - |
| 4 | `0x1415badd0` | `FUN_1415badd0` | - |
| 5 | `0x1415bace0` | `FUN_1415bace0` | - |
| 6 | `0x1415bad70` | `FUN_1415bad70` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faac0` | `CNMGSSessionCreatedEvent::vfunc_8` | - |
| 9 | `0x1415fb560` | `CNMGSSessionCreatedEvent::vfunc_9` | - |
| 10 | `0x1415fb320` | `CNMGSSessionCreatedEvent::vfunc_10` | - |
| 11 | `0x1415fb970` | `CNMGSSessionCreatedEvent::vfunc_11` | - |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:617`

## CNMGSSessionEstablishedEvent

**class** · size 0x98 (pin) · bases `CNMEvent` (source) · vftable `0x142f428b0` · source `src/ms2/placeholder/nmobjects.h:2721` · status partial

TD `0x143a91140` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionInfo` | `m_30` |  |
| +0x78 | `std::vector<CNMSessionMemberInfo>` | `m_78` |  |
| +0x90 | `int` | `m_90` |  |
| +0x94 | `int` | `m_94` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSSessionEstablishedEvent` | - | `virtual`<br>`~CNMGSSessionEstablishedEvent(`<br>`) = default` |

### Vftable `0x142f428b0` · subobject +0x0 · 12 slots

COL `0x1432aaa98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6c90` | `NMScalarDelete_1415f6c90` | - |
| 1 | `0x1415bb1a0` | `FUN_1415bb1a0` | - |
| 2 | `0x1415bb0e0` | `FUN_1415bb0e0` | - |
| 3 | `0x1415bb140` | `FUN_1415bb140` | - |
| 4 | `0x1415bb3c0` | `FUN_1415bb3c0` | - |
| 5 | `0x1415bb2d0` | `FUN_1415bb2d0` | - |
| 6 | `0x1415bb360` | `FUN_1415bb360` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faad0` | `CNMGSSessionEstablishedEvent::vfunc_8` | - |
| 9 | `0x1415fb570` | `CNMGSSessionEstablishedEvent::vfunc_9` | - |
| 10 | `0x1415fb340` | `CNMGSSessionEstablishedEvent::vfunc_10` | - |
| 11 | `0x1415fb990` | `CNMGSSessionEstablishedEvent::vfunc_11` | - |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:621`

## CNMGSSessionFailedEvent

**class** · size 0x78 (pin) · bases `CNMEvent` (source) · vftable `0x142f42938` · source `src/ms2/placeholder/nmobjects.h:2737` · status partial

TD `0x143a91178` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSSessionFailedEvent` | - | `virtual`<br>`~CNMGSSessionFailedEvent(`<br>`) = default` |

### Vftable `0x142f42938` · subobject +0x0 · 12 slots

COL `0x1432aab20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6cd0` | `NMScalarDelete_1415f6cd0` | - |
| 1 | `0x1415bb700` | `FUN_1415bb700` | - |
| 2 | `0x1415bb640` | `FUN_1415bb640` | - |
| 3 | `0x1415bb6a0` | `FUN_1415bb6a0` | - |
| 4 | `0x1415bb870` | `FUN_1415bb870` | - |
| 5 | `0x1415bb780` | `FUN_1415bb780` | - |
| 6 | `0x1415bb810` | `FUN_1415bb810` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faae0` | `CNMGSSessionFailedEvent::vfunc_8` | - |
| 9 | `0x1415fb580` | `CNMGSSessionFailedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:625`

## CNMGSSessionInfoChangedEvent

**class** · size 0x78 (pin) · bases `CNMEvent` (source) · vftable `0x142f42a38` · source `src/ms2/placeholder/nmobjects.h:2749` · status partial

TD `0x143a911d8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSSessionInfoChangedEvent` | - | `virtual`<br>`~CNMGSSessionInfoChangedEvent(`<br>`) = default` |

### Vftable `0x142f42a38` · subobject +0x0 · 12 slots

COL `0x1432aac30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6d10` | `NMScalarDelete_1415f6d10` | - |
| 1 | `0x1415bbe60` | `FUN_1415bbe60` | - |
| 2 | `0x1415bbda0` | `FUN_1415bbda0` | - |
| 3 | `0x1415bbe00` | `FUN_1415bbe00` | - |
| 4 | `0x1415bbfd0` | `FUN_1415bbfd0` | - |
| 5 | `0x1415bbee0` | `FUN_1415bbee0` | - |
| 6 | `0x1415bbf70` | `FUN_1415bbf70` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faaf0` | `CNMGSSessionInfoChangedEvent::vfunc_8` | - |
| 9 | `0x1415fb590` | `CNMGSSessionInfoChangedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:629`

## CNMGSSessionInfoEvent

**class** · size 0x98 (pin) · bases `CNMEvent` (source) · vftable `0x142f42c50` · source `src/ms2/placeholder/nmobjects.h:2761` · status partial

TD `0x143a912a8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMSessionInfo` | `m_30` |  |
| +0x78 | `std::vector<CNMSessionMemberInfo>` | `m_78` |  |
| +0x90 | `int` | `m_90` |  |
| +0x94 | `int` | `m_94` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSSessionInfoEvent` | - | `virtual`<br>`~CNMGSSessionInfoEvent(`<br>`) = default` |

### Vftable `0x142f42c50` · subobject +0x0 · 12 slots

COL `0x1432aae50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6d50` | `NMScalarDelete_1415f6d50` | - |
| 1 | `0x1415bce20` | `FUN_1415bce20` | - |
| 2 | `0x1415bcd60` | `FUN_1415bcd60` | - |
| 3 | `0x1415bcdc0` | `FUN_1415bcdc0` | - |
| 4 | `0x1415bd040` | `FUN_1415bd040` | - |
| 5 | `0x1415bcf50` | `FUN_1415bcf50` | - |
| 6 | `0x1415bcfe0` | `FUN_1415bcfe0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab00` | `CNMGSSessionInfoEvent::vfunc_8` | - |
| 9 | `0x1415fb5a0` | `CNMGSSessionInfoEvent::vfunc_9` | - |
| 10 | `0x1415fb360` | `CNMGSSessionInfoEvent::vfunc_10` | - |
| 11 | `0x1415fb9b0` | `CNMGSSessionInfoEvent::vfunc_11` | - |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:633`

## CNMGSSetServingProcessIDFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f40088` · source `src/ms2/placeholder/nmobjects.h:2777` · status partial

RTTI `CNMGSSetServingProcessIDFunc` · TD `0x143a90070` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSSetServingProcessIDFunc` | - | `virtual`<br>`~CNMGSSetServingProcessIDFunc(`<br>`) = default` |

### Vftable `0x142f40088` · subobject +0x0 · 9 slots

COL `0x1432a7be0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6d90` | `NMScalarDelete_1415f6d90` | - |
| 1 | `0x1415a0310` | `CNMGSSetServingProcessIDFunc::Encode` | - |
| 2 | `0x1415a0250` | `CNMGSSetServingProcessIDFunc::EncodeFramed` | - |
| 3 | `0x1415a02b0` | `CNMGSSetServingProcessIDFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x1415a0470` | `CNMGSSetServingProcessIDFunc::Decode` | - |
| 5 | `0x1415a0380` | `CNMGSSetServingProcessIDFunc::DecodeFramed` | - |
| 6 | `0x1415a0410` | `CNMGSSetServingProcessIDFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab10` | `CNMGSSetServingProcessIDFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGSSetServingProcessIDFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:637`

## CNMGSWantCloseFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ffb8` · source `src/ms2/placeholder/nmobjects.h:2798` · status partial

RTTI `CNMGSWantCloseFunc` · TD `0x143a90010` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGSWantCloseFunc` | - | `virtual ~CNMGSWantCloseFunc(`<br>`) = default` |

### Vftable `0x142f3ffb8` · subobject +0x0 · 9 slots

COL `0x1432a7ad0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6dd0` | `NMScalarDelete_1415f6dd0` | - |
| 1 | `0x14159fae0` | `CNMGSWantCloseFunc::Encode` | - |
| 2 | `0x14159fa20` | `CNMGSWantCloseFunc::EncodeFramed` | - |
| 3 | `0x14159fa80` | `CNMGSWantCloseFunc::EncodeDispatch` | - |
| 4 | `0x14159fc30` | `CNMGSWantCloseFunc::Decode` | - |
| 5 | `0x14159fb40` | `CNMGSWantCloseFunc::DecodeFramed` | - |
| 6 | `0x14159fbd0` | `CNMGSWantCloseFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fab20` | `CNMGSWantCloseFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMGSWantCloseFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:641`

## CNMGuildChatMessageEvent

**class** · size 0x6b0 (pin) · bases `CNMEvent` (source) · vftable `0x142f41da0` · source `src/ms2/placeholder/nmobjects.h:3345` · status partial

RTTI `CNMGuildChatMessageEvent` · TD `0x143a90d10` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `long long` | `m_28` |  |
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `CNMChatMessage` | `m_40` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGuildChatMessageEvent` | - | `virtual`<br>`~CNMGuildChatMessageEvent(`<br>`) = default` |

### Vftable `0x142f41da0` · subobject +0x0 · 12 slots

COL `0x1432a9f70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7890` | `NMScalarDelete_1415f7890` | - |
| 1 | `0x1415b5360` | `CNMGuildChatMessageEvent::Encode` | - |
| 2 | `0x1415b52a0` | `CNMGuildChatMessageEvent::EncodeFramed` | - |
| 3 | `0x1415b5300` | `CNMGuildChatMessageEvent::EncodeDispatch` | - |
| 4 | `0x1415b5500` | `CNMGuildChatMessageEvent::Decode` | - |
| 5 | `0x1415b5410` | `CNMGuildChatMessageEvent::DecodeFramed` | - |
| 6 | `0x1415b54a0` | `CNMGuildChatMessageEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fad90` | `CNMGuildChatMessageEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMGuildChatMessageEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1020`

## CNMGuildInfoEx

**class** · size 0x190 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c400` · source `src/ms2/placeholder/nmfunc.h:623` · status partial

RTTI `CNMGuildInfoEx` · TD `0x143a8e3e0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `__int64` | `m_10` |  |
| +0x18 | `char` | `m_18[0x40]` |  |
| +0x58 | `char` | `m_58[0x20]` |  |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `char` | `m_7c[0x100]` |  |
| +0x17c | `int` | `m_17c` |  |
| +0x180 | `int` | `m_180` |  |
| +0x184 | `int` | `m_184` |  |
| +0x188 | `int` | `m_188` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGuildInfoEx` | `0x1415ee070` | `virtual ~CNMGuildInfoEx(`<br>`) = default` |

### Vftable `0x142f3c400` · subobject +0x0 · 8 slots

COL `0x1432a2ae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f78d0` | `NMScalarDelete_1415f78d0` | - |
| 1 | `0x141573970` | `CNMGuildInfoEx::Encode` | - |
| 2 | `0x1415738b0` | `CNMGuildInfoEx::EncodeFramed` | - |
| 3 | `0x141573910` | `CNMGuildInfoEx::EncodeDispatch` | - |
| 4 | `0x141573b50` | `CNMGuildInfoEx::Decode` | - |
| 5 | `0x141573a60` | `CNMGuildInfoEx::DecodeFramed` | - |
| 6 | `0x141573af0` | `CNMGuildInfoEx::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGuildInfoEx@@6B@`

## CNMGuildListExInfo

**class** · size 0x28 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c448` · source `src/ms2/placeholder/nmfunc.h:651` · status partial

RTTI `CNMGuildListExInfo` · TD `0x143a8e408` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `std::vector<CNMGuildInfoEx>` | `m_aGuilds` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGuildListExInfo` | `0x1415ee090` | `virtual`<br>`~CNMGuildListExInfo()`<br>`= default` |

### Vftable `0x142f3c448` · subobject +0x0 · 8 slots

COL `0x1432a2b60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7910` | `NMScalarDelete_1415f7910` | - |
| 1 | `0x141573db0` | `CNMGuildListExInfo::Encode` | - |
| 2 | `0x141573cf0` | `CNMGuildListExInfo::EncodeFramed` | - |
| 3 | `0x141573d50` | `CNMGuildListExInfo::EncodeDispatch` | - |
| 4 | `0x141573f60` | `CNMGuildListExInfo::Decode` | - |
| 5 | `0x141573e70` | `CNMGuildListExInfo::DecodeFramed` | - |
| 6 | `0x141573f00` | `CNMGuildListExInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGuildListExInfo@@6B@`

## CNMGuildMemberInfo

**class** · size 0xb8 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c520` · source `src/ms2/placeholder/nmfunc.h:669` · status partial

RTTI `CNMGuildMemberInfo` · TD `0x143a8e4c0` · 1 RTTI vftables, 8 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned __int64` | `m_nIDCode` |  |
| +0x18 | `char` | `m_szLoginID[0x40]` |  |
| +0x58 | `char` | `m_szNickName[0x40]` |  |
| +0x98 | `CNMAvatarItemInfo` | `m_avatar` |  |
| - | `int` | `m_na8` |  |
| - | `unsigned char` | `m_bac` |  |
| - | `int` | `m_nb0` |  |
| - | `int` | `m_nb4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGuildMemberInfo` | `0x1415ee0c0` | `virtual`<br>`~CNMGuildMemberInfo()`<br>`= default` |

### Vftable `0x142f3c520` · subobject +0x0 · 8 slots

COL `0x1432a2d60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7950` | `NMScalarDelete_1415f7950` | - |
| 1 | `0x141574c60` | `CNMGuildMemberInfo::Encode` | - |
| 2 | `0x141574ba0` | `CNMGuildMemberInfo::EncodeFramed` | - |
| 3 | `0x141574c00` | `CNMGuildMemberInfo::EncodeDispatch` | - |
| 4 | `0x141574e40` | `CNMGuildMemberInfo::Decode` | - |
| 5 | `0x141574d50` | `CNMGuildMemberInfo::DecodeFramed` | - |
| 6 | `0x141574de0` | `CNMGuildMemberInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGuildMemberInfo@@6B@`

## CNMGuildMemberLevelInfo

**class** · size 0x58 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c760` · source `src/ms2/placeholder/nmfunc.h:423` · status partial

RTTI `CNMGuildMemberLevelInfo` · TD `0x143a8e6c0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned char` | `m_10` |  |
| +0x11 | `char` | `m_11[0x40]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGuildMemberLevelInfo` | `0x1415ee0f0` | `virtual`<br>`~CNMGuildMemberLevelInfo(`<br>`) = default` |

### Vftable `0x142f3c760` · subobject +0x0 · 8 slots

COL `0x1432a32d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7990` | `NMScalarDelete_1415f7990` | - |
| 1 | `0x141577500` | `CNMGuildMemberLevelInfo::Encode` | - |
| 2 | `0x141577440` | `CNMGuildMemberLevelInfo::EncodeFramed` | - |
| 3 | `0x1415774a0` | `CNMGuildMemberLevelInfo::EncodeDispatch` | - |
| 4 | `0x141577650` | `CNMGuildMemberLevelInfo::Decode` | - |
| 5 | `0x141577560` | `CNMGuildMemberLevelInfo::DecodeFramed` | - |
| 6 | `0x1415775f0` | `CNMGuildMemberLevelInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGuildMemberLevelInfo@@6B@`

## CNMGuildOnlineInfo

**class** · size 0x58 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c5b0` · source `src/ms2/placeholder/nmobjects.h:326` · status partial

RTTI `CNMGuildOnlineInfo` · TD `0x143a8e5a8` · 1 RTTI vftables, 8 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned m_10, m_14,` | `m_18` |  |
| - | `char` | `m_1c[0x20]` |  |
| - | `unsigned short` | `m_3c` |  |
| - | `std::vector<CNMGuildMemberInfo>` | `m_40` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGuildOnlineInfo` | - | `virtual ~CNMGuildOnlineInfo(`<br>`) = default` |

### Vftable `0x142f3c5b0` · subobject +0x0 · 8 slots

COL `0x1432a2fc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f79d0` | `NMScalarDelete_1415f79d0` | - |
| 1 | `0x141575980` | `CNMGuildOnlineInfo::Encode` | - |
| 2 | `0x1415758c0` | `CNMGuildOnlineInfo::EncodeFramed` | - |
| 3 | `0x141575920` | `CNMGuildOnlineInfo::EncodeDispatch` | - |
| 4 | `0x141575bd0` | `CNMGuildOnlineInfo::Decode` | - |
| 5 | `0x141575ae0` | `CNMGuildOnlineInfo::DecodeFramed` | - |
| 6 | `0x141575b70` | `CNMGuildOnlineInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGuildOnlineInfo@@6B@`

## CNMGuildOnlineInfoEvent

**class** · size 0x80 (pin) · bases `CNMEvent` (source) · vftable `0x142f41d20` · source `src/ms2/placeholder/nmobjects.h:3369` · status partial

RTTI `CNMGuildOnlineInfoEvent` · TD `0x143a90ce0` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CNMGuildOnlineInfo` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGuildOnlineInfoEvent` | - | `virtual`<br>`~CNMGuildOnlineInfoEvent(`<br>`) = default` |

### Vftable `0x142f41d20` · subobject +0x0 · 12 slots

COL `0x1432a9ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7a10` | `NMScalarDelete_1415f7a10` | - |
| 1 | `0x1415b4f80` | `CNMGuildOnlineInfoEvent::Encode` | - |
| 2 | `0x1415b4ec0` | `CNMGuildOnlineInfoEvent::EncodeFramed` | - |
| 3 | `0x1415b4f20` | `CNMGuildOnlineInfoEvent::EncodeDispatch` | - |
| 4 | `0x1415b50e0` | `CNMGuildOnlineInfoEvent::Decode` | - |
| 5 | `0x1415b4ff0` | `CNMGuildOnlineInfoEvent::DecodeFramed` | - |
| 6 | `0x1415b5080` | `CNMGuildOnlineInfoEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fada0` | `CNMGuildOnlineInfoEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMGuildOnlineInfoEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1024`

## CNMGuildOnlineInfoEx

**class** · size 0x68 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c568` · source `src/ms2/placeholder/nmfunc.h:698` · status partial

RTTI `CNMGuildOnlineInfoEx` · TD `0x143a8e578` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned __int64` | `m_10` |  |
| +0x18 | `unsigned int` | `m_18` |  |
| +0x1c | `unsigned int` | `m_1c` |  |
| +0x20 | `char` | `m_20[0x20]` |  |
| +0x40 | `unsigned short` | `m_40` |  |
| +0x48 | `std::vector<CNMGuildMemberInfo>` | `m_aMembers` |  |
| +0x60 | `unsigned int` | `m_60` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGuildOnlineInfoEx` | `0x1415ee170` | `virtual`<br>`~CNMGuildOnlineInfoEx(`<br>`) = default` |

### Vftable `0x142f3c568` · subobject +0x0 · 8 slots

COL `0x1432a2f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7a50` | `NMScalarDelete_1415f7a50` | - |
| 1 | `0x141575240` | `CNMGuildOnlineInfoEx::Encode` | - |
| 2 | `0x141575180` | `CNMGuildOnlineInfoEx::EncodeFramed` | - |
| 3 | `0x1415751e0` | `CNMGuildOnlineInfoEx::EncodeDispatch` | - |
| 4 | `0x1415754a0` | `CNMGuildOnlineInfoEx::Decode` | - |
| 5 | `0x1415753b0` | `CNMGuildOnlineInfoEx::DecodeFramed` | - |
| 6 | `0x141575440` | `CNMGuildOnlineInfoEx::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMGuildOnlineInfoEx@@6B@`

## CNMGuildOnlineInfoExEvent

**class** · size 0x90 (pin) · bases `CNMEvent` (source) · vftable `0x142f420c8` · source `src/ms2/placeholder/nmobjects.h:3390` · status partial

RTTI `CNMGuildOnlineInfoExEvent` · TD `0x143a90e48` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CNMGuildOnlineInfoEx` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMGuildOnlineInfoExEvent` | - | `virtual`<br>`~CNMGuildOnlineInfoExEvent(`<br>`) = default` |

### Vftable `0x142f420c8` · subobject +0x0 · 12 slots

COL `0x1432aa2a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7a90` | `NMScalarDelete_1415f7a90` | - |
| 1 | `0x1415b6750` | `CNMGuildOnlineInfoExEvent::Encode` | - |
| 2 | `0x1415b6690` | `CNMGuildOnlineInfoExEvent::EncodeFramed` | - |
| 3 | `0x1415b66f0` | `CNMGuildOnlineInfoExEvent::EncodeDispatch` | - |
| 4 | `0x1415b68b0` | `CNMGuildOnlineInfoExEvent::Decode` | - |
| 5 | `0x1415b67c0` | `CNMGuildOnlineInfoExEvent::DecodeFramed` | - |
| 6 | `0x1415b6850` | `CNMGuildOnlineInfoExEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fadb0` | `CNMGuildOnlineInfoExEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMGuildOnlineInfoExEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1028`

## CNMInitializeFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f40c30` · source `src/ms2/placeholder/nmobjects.h:3410` · status partial

RTTI `CNMInitializeFunc` · TD `0x143a905c0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMInitializeFunc` | - | `virtual ~CNMInitializeFunc(`<br>`) = default` |

### Vftable `0x142f40c30` · subobject +0x0 · 9 slots

COL `0x1432a8ac0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7ad0` | `NMScalarDelete_1415f7ad0` | - |
| 1 | `0x1415a77e0` | `CNMInitializeFunc::Encode` | - |
| 2 | `0x1415a7720` | `CNMInitializeFunc::EncodeFramed` | - |
| 3 | `0x1415a7780` | `CNMInitializeFunc::EncodeDispatch` | - |
| 4 | `0x1415a7950` | `CNMInitializeFunc::Decode` | - |
| 5 | `0x1415a7860` | `CNMInitializeFunc::DecodeFramed` | - |
| 6 | `0x1415a78f0` | `CNMInitializeFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fadc0` | `CNMInitializeFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMInitializeFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:765`

## CNMInviteVirtualUserEvent

**class** · size 0x1d0 (pin) · bases `CNMEvent` (source) · vftable `0x142f41c18` · source `src/ms2/placeholder/nmobjects.h:347` · status partial

RTTI `CNMInviteVirtualUserEvent` · TD `0x143a90c88` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `long long` | `m_28` |  |
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `char` | `m_48[0x40]` |  |
| +0x88 | `char` | `m_88[0x40]` |  |
| +0xc8 | `char` | `m_c8[0x100]` |  |
| +0x1c8 | `int` | `m_1c8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMInviteVirtualUserEvent` | - | `virtual`<br>`~CNMInviteVirtualUserEvent(`<br>`) = default` |

### Vftable `0x142f41c18` · subobject +0x0 · 12 slots

COL `0x1432a9dd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7b10` | `NMScalarDelete_1415f7b10` | - |
| 1 | `0x1415b4660` | `CNMInviteVirtualUserEvent::Encode` | - |
| 2 | `0x1415b45a0` | `CNMInviteVirtualUserEvent::EncodeFramed` | - |
| 3 | `0x1415b4600` | `CNMInviteVirtualUserEvent::EncodeDispatch` | - |
| 4 | `0x1415b4860` | `CNMInviteVirtualUserEvent::Decode` | - |
| 5 | `0x1415b4770` | `CNMInviteVirtualUserEvent::DecodeFramed` | - |
| 6 | `0x1415b4800` | `CNMInviteVirtualUserEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fadd0` | `CNMInviteVirtualUserEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb380` | `CNMInviteVirtualUserEvent::vfunc_10` | - |
| 11 | `0x1415fb9d0` | `CNMInviteVirtualUserEvent::vfunc_11` | - |

Vftable symbol(s): `??_7CNMInviteVirtualUserEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1032`

## CNMIsNGMInstalledFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e8e8` · source `src/ms2/placeholder/nmfunc.h:1003` · status partial

RTTI `CNMIsNGMInstalledFunc` · TD `0x143a8f5b8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_bInstalled` | (reply) |
| - | `int` | `m_n34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMIsNGMInstalledFunc` | `0x1415ee210` | `virtual`<br>`~CNMIsNGMInstalledFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8(`<br>`)` |

### Vftable `0x142f3e8e8` · subobject +0x0 · 9 slots

COL `0x1432a5d98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7b50` | `NMScalarDelete_1415f7b50` | - |
| 1 | `0x14158fdc0` | `CNMIsNGMInstalledFunc::Encode` | - |
| 2 | `0x14158fd00` | `CNMIsNGMInstalledFunc::EncodeFramed` | - |
| 3 | `0x14158fd60` | `CNMIsNGMInstalledFunc::EncodeDispatch` | - |
| 4 | `0x14158ff20` | `CNMIsNGMInstalledFunc::Decode` | - |
| 5 | `0x14158fe30` | `CNMIsNGMInstalledFunc::DecodeFramed` | - |
| 6 | `0x14158fec0` | `CNMIsNGMInstalledFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fade0` | `CNMIsNGMInstalledFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMIsNGMInstalledFunc@@6B@`

## CNMJoinChannelFunc

**class** · size 0xf0 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fa60` · source `src/ms2/placeholder/nmobjects.h:3430` · status partial

RTTI `CNMJoinChannelFunc` · TD `0x143a8fdb0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `CNMStr<0x400>` | `m_38` |  |
| +0x40 | `CNMStr<0x100>` | `m_40` |  |
| +0x48 | `short` | `m_48` |  |
| +0x4a | `unsigned char` | `m_4a[0x6]` |  |
| +0x50 | `CNMClientChannelInfo` | `m_50` |  |
| +0xb0 | `CNMChannelMemberInfo` | `m_b0` |  |
| +0xe0 | `int` | `m_e0` |  |
| +0xe4 | `int` | `m_e4` |  |
| +0xe8 | `int` | `m_e8` |  |
| +0xec | `int` | `m_ec` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMJoinChannelFunc` | - | `virtual ~CNMJoinChannelFunc(`<br>`) = default` |

### Vftable `0x142f3fa60` · subobject +0x0 · 9 slots

COL `0x1432a73e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7b90` | `NMScalarDelete_1415f7b90` | - |
| 1 | `0x14159c510` | `CNMJoinChannelFunc::Encode` | - |
| 2 | `0x14159c450` | `CNMJoinChannelFunc::EncodeFramed` | - |
| 3 | `0x14159c4b0` | `CNMJoinChannelFunc::EncodeDispatch` | - |
| 4 | `0x14159c770` | `CNMJoinChannelFunc::Decode` | - |
| 5 | `0x14159c680` | `CNMJoinChannelFunc::DecodeFramed` | - |
| 6 | `0x14159c710` | `CNMJoinChannelFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fadf0` | `CNMJoinChannelFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMJoinChannelFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:769`

## CNMJoinToChatRoomExFunc

**class** · size 0x760 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f920` · source `src/ms2/placeholder/nmobjects.h:379` · status partial

RTTI `CNMJoinToChatRoomExFunc` · TD `0x143a8fd18` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMChatRoomInfoEx` | `m_room` |  |
| +0x510 | `CNMChatRoomMemberInfo` | `m_self` |  |
| +0x730 | `char` | `m_730[0x20]` |  |
| - | `unsigned short` | `m_750` |  |
| - | `unsigned char` | `m_752[2]` |  |
| - | `unsigned int` | `m_754` |  |
| - | `unsigned int` | `m_758` |  |
| - | `unsigned int` | `m_75c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMJoinToChatRoomExFunc` | - | `virtual`<br>`~CNMJoinToChatRoomExFunc(`<br>`) = default` |

### Vftable `0x142f3f920` · subobject +0x0 · 9 slots

COL `0x1432a7250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7bd0` | `NMScalarDelete_1415f7bd0` | - |
| 1 | `0x14159b3f0` | `CNMJoinToChatRoomExFunc::Encode` | - |
| 2 | `0x14159b330` | `CNMJoinToChatRoomExFunc::EncodeFramed` | - |
| 3 | `0x14159b390` | `CNMJoinToChatRoomExFunc::EncodeDispatch` | - |
| 4 | `0x14159b610` | `CNMJoinToChatRoomExFunc::Decode` | - |
| 5 | `0x14159b520` | `CNMJoinToChatRoomExFunc::DecodeFramed` | - |
| 6 | `0x14159b5b0` | `CNMJoinToChatRoomExFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae00` | `CNMJoinToChatRoomExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMJoinToChatRoomExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:773`

## CNMJoinToChatRoomFunc

**class** · size 0x880 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f8b8` · source `src/ms2/placeholder/nmobjects.h:407` · status partial

RTTI `CNMJoinToChatRoomFunc` · TD `0x143a8fce8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMChatRoomInfo` | `m_room` |  |
| +0x630 | `CNMChatRoomMemberInfo` | `m_self` |  |
| +0x850 | `char` | `m_850[0x20]` |  |
| - | `unsigned short` | `m_870` |  |
| - | `unsigned char` | `m_872[2]` |  |
| - | `unsigned int` | `m_874` |  |
| - | `unsigned int` | `m_878` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMJoinToChatRoomFunc` | - | `virtual`<br>`~CNMJoinToChatRoomFunc(`<br>`) = default` |

### Vftable `0x142f3f8b8` · subobject +0x0 · 9 slots

COL `0x1432a71c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7c10` | `NMScalarDelete_1415f7c10` | - |
| 1 | `0x14159adb0` | `CNMJoinToChatRoomFunc::Encode` | - |
| 2 | `0x14159acf0` | `CNMJoinToChatRoomFunc::EncodeFramed` | - |
| 3 | `0x14159ad50` | `CNMJoinToChatRoomFunc::EncodeDispatch` | - |
| 4 | `0x14159afb0` | `CNMJoinToChatRoomFunc::Decode` | - |
| 5 | `0x14159aec0` | `CNMJoinToChatRoomFunc::DecodeFramed` | - |
| 6 | `0x14159af50` | `CNMJoinToChatRoomFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae10` | `CNMJoinToChatRoomFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMJoinToChatRoomFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:777`

## CNMLoginAuthFunc

**class** · size 0x13c8 (pin) · bases `CNMFunc` (source) · vftable `0x142f40950` · source `src/ms2/placeholder/nmobjects.h:434` · status partial

RTTI `CNMLoginAuthFunc` · TD `0x143a90470` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_mode` |  |
| +0x34 | `char` | `m_password[0x1000]` |  |
| +0x1034 | `char` | `m_user[0x100]` |  |
| - | `char` | `m_1134[0x80]` |  |
| - | `int` | `m_11b4` |  |
| - | `int` | `m_value` |  |
| +0x11bc | `char` | `m_token[0x200]` |  |
| - | `int` | `m_flags` |  |
| - | `int` | `m_result` |  |
| - | `int` | `m_timeout` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLoginAuthFunc` | - | `virtual ~CNMLoginAuthFunc()`<br>`= default` |

### Vftable `0x142f40950` · subobject +0x0 · 9 slots

COL `0x1432a8708` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7cd0` | `NMScalarDelete_1415f7cd0` | - |
| 1 | `0x1415a5ac0` | `CNMLoginAuthFunc::Encode` | - |
| 2 | `0x1415a5a00` | `CNMLoginAuthFunc::EncodeFramed` | - |
| 3 | `0x1415a5a60` | `CNMLoginAuthFunc::EncodeDispatch` | - |
| 4 | `0x1415a5ce0` | `CNMLoginAuthFunc::Decode` | - |
| 5 | `0x1415a5bf0` | `CNMLoginAuthFunc::DecodeFramed` | - |
| 6 | `0x1415a5c80` | `CNMLoginAuthFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae40` | `CNMLoginAuthFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLoginAuthFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:789`

## CNMLoginAuthSecurityCNFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f409b8` · source `src/ms2/placeholder/nmobjects.h:3490` · status partial

RTTI `CNMLoginAuthSecurityCNFunc` · TD `0x143a90498` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMStr<0x1000>` | `m_30` |  |
| +0x38 | `CNMStr<0x400>` | `m_38` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLoginAuthSecurityCNFunc` | - | `virtual`<br>`~CNMLoginAuthSecurityCNFunc(`<br>`) = default` |

### Vftable `0x142f409b8` · subobject +0x0 · 9 slots

COL `0x1432a8790` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7d10` | `NMScalarDelete_1415f7d10` | - |
| 1 | `0x1415a6070` | `CNMLoginAuthSecurityCNFunc::Encode` | - |
| 2 | `0x1415a5fb0` | `CNMLoginAuthSecurityCNFunc::EncodeFramed` | - |
| 3 | `0x1415a6010` | `CNMLoginAuthSecurityCNFunc::EncodeDispatch` | - |
| 4 | `0x1415a6200` | `CNMLoginAuthSecurityCNFunc::Decode` | - |
| 5 | `0x1415a6110` | `CNMLoginAuthSecurityCNFunc::DecodeFramed` | - |
| 6 | `0x1415a61a0` | `CNMLoginAuthSecurityCNFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae50` | `CNMLoginAuthSecurityCNFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLoginAuthSecurityCNFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:793`

## CNMLoginMessengerFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f40880` · source `src/ms2/placeholder/nmobjects.h:3512` · status partial

RTTI `CNMLoginMessengerFunc` · TD `0x143a90410` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLoginMessengerFunc` | - | `virtual`<br>`~CNMLoginMessengerFunc(`<br>`) = default` |

### Vftable `0x142f40880` · subobject +0x0 · 9 slots

COL `0x1432a85f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7d50` | `NMScalarDelete_1415f7d50` | - |
| 1 | `0x1415a5140` | `CNMLoginMessengerFunc::Encode` | - |
| 2 | `0x1415a5080` | `CNMLoginMessengerFunc::EncodeFramed` | - |
| 3 | `0x1415a50e0` | `CNMLoginMessengerFunc::EncodeDispatch` | - |
| 4 | `0x1415a52a0` | `CNMLoginMessengerFunc::Decode` | - |
| 5 | `0x1415a51b0` | `CNMLoginMessengerFunc::DecodeFramed` | - |
| 6 | `0x1415a5240` | `CNMLoginMessengerFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae60` | `CNMLoginMessengerFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLoginMessengerFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:797`

## CNMLoginNexonPassportFunc

**class** · size 0x1048 (pin) · bases `CNMFunc` (source) · vftable `0x142f40810` · source `src/ms2/placeholder/nmobjects.h:465` · status partial

RTTI `CNMLoginNexonPassportFunc` · TD `0x143a903e0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_30[0x1000]` |  |
| - | `int` | `m_1030` |  |
| - | `unsigned long long` | `m_1038` |  |
| - | `unsigned int` | `m_1040` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLoginNexonPassportFunc` | - | `virtual`<br>`~CNMLoginNexonPassportFunc(`<br>`) = default` |

### Vftable `0x142f40810` · subobject +0x0 · 9 slots

COL `0x1432a8570` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7d90` | `NMScalarDelete_1415f7d90` | - |
| 1 | `0x1415a4d50` | `CNMLoginNexonPassportFunc::Encode` | - |
| 2 | `0x1415a4c90` | `CNMLoginNexonPassportFunc::EncodeFramed` | - |
| 3 | `0x1415a4cf0` | `CNMLoginNexonPassportFunc::EncodeDispatch` | - |
| 4 | `0x1415a4ef0` | `CNMLoginNexonPassportFunc::Decode` | - |
| 5 | `0x1415a4e00` | `CNMLoginNexonPassportFunc::DecodeFramed` | - |
| 6 | `0x1415a4e90` | `CNMLoginNexonPassportFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae70` | `CNMLoginNexonPassportFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLoginNexonPassportFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:801`

## CNMLoginPassportFunc

**class** · size 0x80d0 (pin) · bases `CNMFunc` (source) · vftable `0x142f407a8` · source `src/ms2/placeholder/nmobjects.h:488` · status partial

RTTI `CNMLoginPassportFunc` · TD `0x143a903b0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_30[0x40]` |  |
| - | `char` | `m_70[0x40]` |  |
| - | `int` | `m_b0` |  |
| - | `unsigned long long` | `m_b8` |  |
| - | `unsigned char` | `m_c0[0x8000]` |  |
| - | `int` | `m_80c0` |  |
| - | `int` | `m_80c4` |  |
| - | `int` | `m_80c8` |  |
| - | `int` | `m_80cc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLoginPassportFunc` | - | `virtual`<br>`~CNMLoginPassportFunc()`<br>`= default` |

### Vftable `0x142f407a8` · subobject +0x0 · 9 slots

COL `0x1432a84e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7dd0` | `NMScalarDelete_1415f7dd0` | - |
| 1 | `0x1415a47c0` | `CNMLoginPassportFunc::Encode` | - |
| 2 | `0x1415a4700` | `CNMLoginPassportFunc::EncodeFramed` | - |
| 3 | `0x1415a4760` | `CNMLoginPassportFunc::EncodeDispatch` | - |
| 4 | `0x1415a49c0` | `CNMLoginPassportFunc::Decode` | - |
| 5 | `0x1415a48d0` | `CNMLoginPassportFunc::DecodeFramed` | - |
| 6 | `0x1415a4960` | `CNMLoginPassportFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae80` | `CNMLoginPassportFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLoginPassportFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:805`

## CNMLoginVirtualFunc

**class** · size 0xb8 (pin) · bases `CNMFunc` (source) · vftable `0x142f3cfe8` · source `src/ms2/placeholder/nmobjects.h:3532` · status partial

RTTI `CNMLoginVirtualFunc` · TD `0x143a8ea70` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x40]` |  |
| +0x70 | `int` | `m_70` |  |
| +0x74 | `int` | `m_74` |  |
| +0x78 | `char` | `m_78[0x40]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLoginVirtualFunc` | - | `virtual`<br>`~CNMLoginVirtualFunc() =`<br>`default` |

### Vftable `0x142f3cfe8` · subobject +0x0 · 9 slots

COL `0x1432a3db8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7e10` | `NMScalarDelete_1415f7e10` | - |
| 1 | `0x14157f5d0` | `CNMLoginVirtualFunc::Encode` | - |
| 2 | `0x14157f510` | `CNMLoginVirtualFunc::EncodeFramed` | - |
| 3 | `0x14157f570` | `CNMLoginVirtualFunc::EncodeDispatch` | - |
| 4 | `0x14157f760` | `CNMLoginVirtualFunc::Decode` | - |
| 5 | `0x14157f670` | `CNMLoginVirtualFunc::DecodeFramed` | - |
| 6 | `0x14157f700` | `CNMLoginVirtualFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae90` | `CNMLoginVirtualFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLoginVirtualFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:809`

## CNMLogoutAuthFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f40a88` · source `src/ms2/placeholder/nmobjects.h:3554` · status partial

RTTI `CNMLogoutAuthFunc` · TD `0x143a90500` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLogoutAuthFunc` | - | `virtual ~CNMLogoutAuthFunc(`<br>`) = default` |

### Vftable `0x142f40a88` · subobject +0x0 · 9 slots

COL `0x1432a88a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7e50` | `NMScalarDelete_1415f7e50` | - |
| 1 | `0x1415a68c0` | `CNMLogoutAuthFunc::Encode` | - |
| 2 | `0x1415a6800` | `CNMLogoutAuthFunc::EncodeFramed` | - |
| 3 | `0x1415a6860` | `CNMLogoutAuthFunc::EncodeDispatch` | - |
| 4 | `0x1415a6a30` | `CNMLogoutAuthFunc::Decode` | - |
| 5 | `0x1415a6940` | `CNMLogoutAuthFunc::DecodeFramed` | - |
| 6 | `0x1415a69d0` | `CNMLogoutAuthFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faea0` | `CNMLogoutAuthFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLogoutAuthFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:813`

## CNMLogoutMessengerFunc

**class** · size 0x30 (pin) · bases `CNMFunc` (source) · vftable `0x142f408e8` · source `src/ms2/placeholder/nmobjects.h:3574` · status partial

RTTI `CNMLogoutMessengerFunc` · TD `0x143a90440` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLogoutMessengerFunc` | - | `virtual`<br>`~CNMLogoutMessengerFunc(`<br>`) = default` |

### Vftable `0x142f408e8` · subobject +0x0 · 9 slots

COL `0x1432a8680` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7e90` | `NMScalarDelete_1415f7e90` | - |
| 1 | `0x1415a5420` | `CNMLogoutMessengerFunc::Encode` | - |
| 2 | `0x1415a5360` | `CNMLogoutMessengerFunc::EncodeFramed` | - |
| 3 | `0x1415a53c0` | `CNMLogoutMessengerFunc::EncodeDispatch` | - |
| 4 | `0x1415a5560` | `CNMLogoutMessengerFunc::Decode` | - |
| 5 | `0x1415a5470` | `CNMLogoutMessengerFunc::DecodeFramed` | - |
| 6 | `0x1415a5500` | `CNMLogoutMessengerFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faeb0` | `CNMLogoutMessengerFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLogoutMessengerFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:817`

## CNMLogoutVirtualFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d050` · source `src/ms2/placeholder/nmobjects.h:3590` · status partial

RTTI `CNMLogoutVirtualFunc` · TD `0x143a8eaa0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLogoutVirtualFunc` | - | `virtual`<br>`~CNMLogoutVirtualFunc()`<br>`= default` |

### Vftable `0x142f3d050` · subobject +0x0 · 9 slots

COL `0x1432a3e40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7ed0` | `NMScalarDelete_1415f7ed0` | - |
| 1 | `0x14157f9c0` | `CNMLogoutVirtualFunc::Encode` | - |
| 2 | `0x14157f900` | `CNMLogoutVirtualFunc::EncodeFramed` | - |
| 3 | `0x14157f960` | `CNMLogoutVirtualFunc::EncodeDispatch` | - |
| 4 | `0x14157fb30` | `CNMLogoutVirtualFunc::Decode` | - |
| 5 | `0x14157fa40` | `CNMLogoutVirtualFunc::DecodeFramed` | - |
| 6 | `0x14157fad0` | `CNMLogoutVirtualFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faec0` | `CNMLogoutVirtualFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLogoutVirtualFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:821`

## CNMLogReportSyncEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f43538` · source `src/ms2/placeholder/nmobjects.h:3459` · status partial

TD `0x143a91628` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `short` | `m_28` |  |
| +0x2a | `unsigned char` | `m_2a[0x6]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLogReportSyncEvent` | - | `virtual`<br>`~CNMLogReportSyncEvent(`<br>`) = default` |

### Vftable `0x142f43538` · subobject +0x0 · 12 slots

COL `0x1432ab758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7c50` | `NMScalarDelete_1415f7c50` | - |
| 1 | `0x1415c1340` | `FUN_1415c1340` | - |
| 2 | `0x1415c1280` | `FUN_1415c1280` | - |
| 3 | `0x1415c12e0` | `FUN_1415c12e0` | - |
| 4 | `0x1415c1490` | `FUN_1415c1490` | - |
| 5 | `0x1415c13a0` | `FUN_1415c13a0` | - |
| 6 | `0x1415c1430` | `FUN_1415c1430` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae20` | `CNMLogReportSyncEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:781`

## CNMLogReportSyncFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ea20` · source `src/ms2/placeholder/nmobjects.h:3470` · status partial

RTTI `CNMLogReportSyncFunc` · TD `0x143a8f648` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `short` | `m_30` |  |
| +0x32 | `unsigned char` | `m_32[0x6]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMLogReportSyncFunc` | - | `virtual`<br>`~CNMLogReportSyncFunc()`<br>`= default` |

### Vftable `0x142f3ea20` · subobject +0x0 · 9 slots

COL `0x1432a5f30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7c90` | `NMScalarDelete_1415f7c90` | - |
| 1 | `0x141590930` | `CNMLogReportSyncFunc::Encode` | - |
| 2 | `0x141590870` | `CNMLogReportSyncFunc::EncodeFramed` | - |
| 3 | `0x1415908d0` | `CNMLogReportSyncFunc::EncodeDispatch` | - |
| 4 | `0x141590a90` | `CNMLogReportSyncFunc::Decode` | - |
| 5 | `0x1415909a0` | `CNMLogReportSyncFunc::DecodeFramed` | - |
| 6 | `0x141590a30` | `CNMLogReportSyncFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fae30` | `CNMLogReportSyncFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMLogReportSyncFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:785`

## CNMManager

**class** · size 0x40 (scan) · bases `CNMSingleton<class CNMManager>` (RTTI) · vftable `0x142f436c8` · source `src/ms2/placeholder/nmfunc.h:95` · status partial

RTTI `CNMManager` · TD `0x143a91750` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

> // The library's singleton dispatcher (RTTI CNMManager). Only the two calls the request wrappers make.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSingleton<class`<br>`CNMManager>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f436c8` · subobject +0x0 · 1 slots

COL `0x1432abad0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7f10` | `FUN_1415f7f10` | - |

## CNMMessageData

**class** · size 0x1018 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c838` · source `src/ms2/placeholder/nmobjects.h:2048` · status partial

RTTI `CNMMessageData` · TD `0x143a8e740` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `char` | `m_14[0x1004]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMMessageData` | - | `virtual ~CNMMessageData() =`<br>`default` |

### Vftable `0x142f3c838` · subobject +0x0 · 8 slots

COL `0x1432a3450` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7f50` | `NMScalarDelete_1415f7f50` | - |
| 1 | `0x141578d90` | `CNMMessageData::Encode` | - |
| 2 | `0x141578cd0` | `CNMMessageData::EncodeFramed` | - |
| 3 | `0x141578d30` | `CNMMessageData::EncodeDispatch` | - |
| 4 | `0x141578ee0` | `CNMMessageData::Decode` | - |
| 5 | `0x141578df0` | `CNMMessageData::DecodeFramed` | - |
| 6 | `0x141578e80` | `CNMMessageData::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMMessageData@@6B@`

## CNMMessengerReplyEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f41718` · source `src/ms2/placeholder/nmobjects.h:3610` · status partial

RTTI `CNMMessengerReplyEvent` · TD `0x143a90ab0` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMMessengerReplyEvent` | - | `virtual`<br>`~CNMMessengerReplyEvent(`<br>`) = default` |

### Vftable `0x142f41718` · subobject +0x0 · 12 slots

COL `0x1432a9888` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7f90` | `NMScalarDelete_1415f7f90` | - |
| 1 | `0x1415b2260` | `CNMMessengerReplyEvent::Encode` | - |
| 2 | `0x1415b21a0` | `CNMMessengerReplyEvent::EncodeFramed` | - |
| 3 | `0x1415b2200` | `CNMMessengerReplyEvent::EncodeDispatch` | - |
| 4 | `0x1415b23b0` | `CNMMessengerReplyEvent::Decode` | - |
| 5 | `0x1415b22c0` | `CNMMessengerReplyEvent::DecodeFramed` | - |
| 6 | `0x1415b2350` | `CNMMessengerReplyEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faed0` | `CNMMessengerReplyEvent::vfunc_8` | - |
| 9 | `0x1415fb5b0` | `CNMMessengerReplyEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMMessengerReplyEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1036`

## CNMMinimizeAllFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e9b8` · source `src/ms2/placeholder/nmobjects.h:3631` · status partial

RTTI `CNMMinimizeAllFunc` · TD `0x143a8f618` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMMinimizeAllFunc` | - | `virtual ~CNMMinimizeAllFunc(`<br>`) = default` |

### Vftable `0x142f3e9b8` · subobject +0x0 · 9 slots

COL `0x1432a5ea8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f7fd0` | `NMScalarDelete_1415f7fd0` | - |
| 1 | `0x1415905f0` | `CNMMinimizeAllFunc::Encode` | - |
| 2 | `0x141590530` | `CNMMinimizeAllFunc::EncodeFramed` | - |
| 3 | `0x141590590` | `CNMMinimizeAllFunc::EncodeDispatch` | - |
| 4 | `0x141590750` | `CNMMinimizeAllFunc::Decode` | - |
| 5 | `0x141590660` | `CNMMinimizeAllFunc::DecodeFramed` | - |
| 6 | `0x1415906f0` | `CNMMinimizeAllFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faee0` | `CNMMinimizeAllFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMMinimizeAllFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:825`

## CNMMonitorGuildOnlineInfoExFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e5e8` · source `src/ms2/placeholder/nmobjects.h:3651` · status partial

RTTI `CNMMonitorGuildOnlineInfoExFunc` · TD `0x143a8f458` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMMonitorGuildOnlineInfoExFunc` | - | `virtual`<br>`~CNMMonitorGuildOnlineInfoExFunc(`<br>`) = default` |

### Vftable `0x142f3e5e8` · subobject +0x0 · 9 slots

COL `0x1432a59e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8010` | `NMScalarDelete_1415f8010` | - |
| 1 | `0x14158d680` | `CNMMonitorGuildOnlineInfoExFunc::Encode` | - |
| 2 | `0x14158d5c0` | `CNMMonitorGuildOnlineInfoExFunc::`<br>`EncodeFramed` | - |
| 3 | `0x14158d620` | `CNMMonitorGuildOnlineInfoExFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x14158d820` | `CNMMonitorGuildOnlineInfoExFunc::Decode` | - |
| 5 | `0x14158d730` | `CNMMonitorGuildOnlineInfoExFunc::`<br>`DecodeFramed` | - |
| 6 | `0x14158d7c0` | `CNMMonitorGuildOnlineInfoExFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faef0` | `CNMMonitorGuildOnlineInfoExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMMonitorGuildOnlineInfoExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:829`

## CNMMonitorGuildOnlineInfoFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e578` · source `src/ms2/placeholder/nmobjects.h:3676` · status partial

RTTI `CNMMonitorGuildOnlineInfoFunc` · TD `0x143a8f420` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMMonitorGuildOnlineInfoFunc` | - | `virtual`<br>`~CNMMonitorGuildOnlineInfoFunc(`<br>`) = default` |

### Vftable `0x142f3e578` · subobject +0x0 · 9 slots

COL `0x1432a5958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8050` | `NMScalarDelete_1415f8050` | - |
| 1 | `0x14158d140` | `CNMMonitorGuildOnlineInfoFunc::Encode` | - |
| 2 | `0x14158d080` | `CNMMonitorGuildOnlineInfoFunc::EncodeFramed` | - |
| 3 | `0x14158d0e0` | `CNMMonitorGuildOnlineInfoFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x14158d2c0` | `CNMMonitorGuildOnlineInfoFunc::Decode` | - |
| 5 | `0x14158d1d0` | `CNMMonitorGuildOnlineInfoFunc::DecodeFramed` | - |
| 6 | `0x14158d260` | `CNMMonitorGuildOnlineInfoFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf00` | `CNMMonitorGuildOnlineInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMMonitorGuildOnlineInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:833`

## CNMMoveFriendCategoryFunc

**class** · size 0x58 (pin) · bases `CNMFunc` (source) · vftable `0x142f3deb8` · source `src/ms2/placeholder/nmobjects.h:3699` · status partial

RTTI `CNMMoveFriendCategoryFunc` · TD `0x143a8f110` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NMFriendKey` | `m_key` |  |
| +0x48 | `int` | `m_48` |  |
| +0x4c | `int` | `m_4c` |  |
| +0x50 | `int` | `m_50` |  |
| +0x54 | `int` | `m_54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMMoveFriendCategoryFunc` | - | `virtual`<br>`~CNMMoveFriendCategoryFunc(`<br>`) = default` |

### Vftable `0x142f3deb8` · subobject +0x0 · 9 slots

COL `0x1432a50d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8090` | `NMScalarDelete_1415f8090` | - |
| 1 | `0x141588b20` | `CNMMoveFriendCategoryFunc::Encode` | - |
| 2 | `0x141588a60` | `CNMMoveFriendCategoryFunc::EncodeFramed` | - |
| 3 | `0x141588ac0` | `CNMMoveFriendCategoryFunc::EncodeDispatch` | - |
| 4 | `0x141588d00` | `CNMMoveFriendCategoryFunc::Decode` | - |
| 5 | `0x141588c10` | `CNMMoveFriendCategoryFunc::DecodeFramed` | - |
| 6 | `0x141588ca0` | `CNMMoveFriendCategoryFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf10` | `CNMMoveFriendCategoryFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMMoveFriendCategoryFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:837`

## CNMMsgConnectionClosedEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f41798` · source `src/ms2/placeholder/nmobjects.h:3722` · status partial

RTTI `CNMMsgConnectionClosedEvent` · TD `0x143a90ae0` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMMsgConnectionClosedEvent` | - | `virtual`<br>`~CNMMsgConnectionClosedEvent(`<br>`) = default` |

### Vftable `0x142f41798` · subobject +0x0 · 12 slots

COL `0x1432a9910` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f80d0` | `NMScalarDelete_1415f80d0` | - |
| 1 | `0x1415b2590` | `CNMMsgConnectionClosedEvent::Encode` | - |
| 2 | `0x1415b24d0` | `CNMMsgConnectionClosedEvent::EncodeFramed` | - |
| 3 | `0x1415b2530` | `CNMMsgConnectionClosedEvent::`<br>`EncodeDispatch` | - |
| 4 | `0x1415b26e0` | `CNMMsgConnectionClosedEvent::Decode` | - |
| 5 | `0x1415b25f0` | `CNMMsgConnectionClosedEvent::DecodeFramed` | - |
| 6 | `0x1415b2680` | `CNMMsgConnectionClosedEvent::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf20` | `CNMMsgConnectionClosedEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMMsgConnectionClosedEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1040`

## CNMMyGameInfo

**class** · size 0x38 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c3b8` · source `src/ms2/placeholder/nmobjects.h:1417` · status partial

RTTI `CNMMyGameInfo` · TD `0x143a8e3b8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10[0xa]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMMyGameInfo` | - | `virtual ~CNMMyGameInfo() =`<br>`default` |

### Vftable `0x142f3c3b8` · subobject +0x0 · 8 slots

COL `0x1432a2a60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8110` | `NMScalarDelete_1415f8110` | - |
| 1 | `0x1415735c0` | `CNMMyGameInfo::Encode` | - |
| 2 | `0x141573500` | `CNMMyGameInfo::EncodeFramed` | - |
| 3 | `0x141573560` | `CNMMyGameInfo::EncodeDispatch` | - |
| 4 | `0x141573720` | `CNMMyGameInfo::Decode` | - |
| 5 | `0x141573630` | `CNMMyGameInfo::DecodeFramed` | - |
| 6 | `0x1415736c0` | `CNMMyGameInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMMyGameInfo@@6B@`

## CNMNoteInfo

**class** · size 0xec8 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c1c0` · source `src/ms2/placeholder/nmfunc.h:725` · status partial

RTTI `CNMNoteInfo` · TD `0x143a8e2a0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `int` | `m_14` |  |
| +0x18 | `int` | `m_18` |  |
| +0x1c | `NMKey64` | `m_1c` |  |
| +0x28 | `SYSTEMTIME` | `m_28` |  |
| +0x38 | `char` | `m_38[0x400]` |  |
| +0x438 | `char` | `m_438[0x40]` |  |
| +0x478 | `char` | `m_478[0x40]` |  |
| +0x4b8 | `char` | `m_4b8[0x800]` |  |
| +0xcb8 | `char` | `m_cb8[0x100]` |  |
| +0xdb8 | `char` | `m_db8[0x100]` |  |
| +0xeb8 | `CNMAvatarFullInfo` | `m_eb8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMNoteInfo` | `0x1415ee5d0` | `virtual ~CNMNoteInfo() =`<br>`default` |

### Vftable `0x142f3c1c0` · subobject +0x0 · 8 slots

COL `0x1432a26e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8190` | `NMScalarDelete_1415f8190` | - |
| 1 | `0x141570c20` | `CNMNoteInfo::Encode` | - |
| 2 | `0x141570b60` | `CNMNoteInfo::EncodeFramed` | - |
| 3 | `0x141570bc0` | `CNMNoteInfo::EncodeDispatch` | - |
| 4 | `0x141570ee0` | `CNMNoteInfo::Decode` | - |
| 5 | `0x141570df0` | `CNMNoteInfo::DecodeFramed` | - |
| 6 | `0x141570e80` | `CNMNoteInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMNoteInfo@@6B@`

## CNMNoteInfo2

**class** · size 0xae8 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c250` · source `src/ms2/placeholder/nmfunc.h:762` · status partial

RTTI `CNMNoteInfo2` · TD `0x143a8e278` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned int` | `m_10` |  |
| +0x14 | `unsigned int` | `m_14` |  |
| +0x18 | `unsigned int` | `m_18` |  |
| +0x1c | `SYSTEMTIME` | `m_1c` |  |
| +0x2c | `unsigned int` | `m_2c` |  |
| +0x30 | `unsigned int` | `m_30` |  |
| +0x34 | `char` | `m_34[0x800]` |  |
| +0x834 | `char` | `m_834[0x100]` |  |
| +0x934 | `char` | `m_934[0x100]` |  |
| +0xa38 | `CNMCharacter` | `m_a38` |  |
| +0xad0 | `std::vector<CNMCharacter>` | `m_aCharacters` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMNoteInfo2` | `0x1415ee590` | `virtual ~CNMNoteInfo2() =`<br>`default` |

### Vftable `0x142f3c250` · subobject +0x0 · 8 slots

COL `0x1432a2660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8150` | `NMScalarDelete_1415f8150` | - |
| 1 | `0x141571960` | `CNMNoteInfo2::Encode` | - |
| 2 | `0x1415718a0` | `CNMNoteInfo2::EncodeFramed` | - |
| 3 | `0x141571900` | `CNMNoteInfo2::EncodeDispatch` | - |
| 4 | `0x141571c60` | `CNMNoteInfo2::Decode` | - |
| 5 | `0x141571b70` | `CNMNoteInfo2::DecodeFramed` | - |
| 6 | `0x141571c00` | `CNMNoteInfo2::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMNoteInfo2@@6B@`

## CNMNoteInfoEvent

**class** · size 0xb10 (pin) · bases `CNMEvent` (source) · vftable `0x142f41f30` · source `src/ms2/placeholder/nmobjects.h:3742` · status partial

RTTI `CNMNoteInfoEvent` · TD `0x143a90da8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CNMNoteInfo2` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMNoteInfoEvent` | - | `virtual ~CNMNoteInfoEvent()`<br>`= default` |

### Vftable `0x142f41f30` · subobject +0x0 · 12 slots

COL `0x1432aa108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f81d0` | `NMScalarDelete_1415f81d0` | - |
| 1 | `0x1415b5d70` | `CNMNoteInfoEvent::Encode` | - |
| 2 | `0x1415b5cb0` | `CNMNoteInfoEvent::EncodeFramed` | - |
| 3 | `0x1415b5d10` | `CNMNoteInfoEvent::EncodeDispatch` | - |
| 4 | `0x1415b5ed0` | `CNMNoteInfoEvent::Decode` | - |
| 5 | `0x1415b5de0` | `CNMNoteInfoEvent::DecodeFramed` | - |
| 6 | `0x1415b5e70` | `CNMNoteInfoEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf30` | `CNMNoteInfoEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMNoteInfoEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1044`

## CNMNoteInfoEx

**class** · size 0x8018 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c208` · source `src/ms2/placeholder/nmobjects.h:701` · status partial

RTTI `CNMNoteInfoEx` · TD `0x143a8e2c8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `char` | `m_14[0x8000]` |  |
| +0x8014 | `int` | `m_8014` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMNoteInfoEx` | - | `virtual ~CNMNoteInfoEx() =`<br>`default` |

### Vftable `0x142f3c208` · subobject +0x0 · 8 slots

COL `0x1432a2760` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8210` | `NMScalarDelete_1415f8210` | - |
| 1 | `0x1415712b0` | `CNMNoteInfoEx::Encode` | - |
| 2 | `0x1415711f0` | `CNMNoteInfoEx::EncodeFramed` | - |
| 3 | `0x141571250` | `CNMNoteInfoEx::EncodeDispatch` | - |
| 4 | `0x141571400` | `CNMNoteInfoEx::Decode` | - |
| 5 | `0x141571310` | `CNMNoteInfoEx::DecodeFramed` | - |
| 6 | `0x1415713a0` | `CNMNoteInfoEx::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMNoteInfoEx@@6B@`

## CNMNoteInstantMsgEvent

**class** · size 0xef0 (pin) · bases `CNMEvent` (source) · vftable `0x142f41a98` · source `src/ms2/placeholder/nmobjects.h:3762` · status partial

RTTI `CNMNoteInstantMsgEvent` · TD `0x143a90bf8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CNMNoteInfo` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMNoteInstantMsgEvent` | - | `virtual`<br>`~CNMNoteInstantMsgEvent(`<br>`) = default` |

### Vftable `0x142f41a98` · subobject +0x0 · 12 slots

COL `0x1432a9c40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8250` | `NMScalarDelete_1415f8250` | - |
| 1 | `0x1415b3b30` | `CNMNoteInstantMsgEvent::Encode` | - |
| 2 | `0x1415b3a70` | `CNMNoteInstantMsgEvent::EncodeFramed` | - |
| 3 | `0x1415b3ad0` | `CNMNoteInstantMsgEvent::EncodeDispatch` | - |
| 4 | `0x1415b3c90` | `CNMNoteInstantMsgEvent::Decode` | - |
| 5 | `0x1415b3ba0` | `CNMNoteInstantMsgEvent::DecodeFramed` | - |
| 6 | `0x1415b3c30` | `CNMNoteInstantMsgEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf40` | `CNMNoteInstantMsgEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMNoteInstantMsgEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1048`

## CNMNotifyEvent

**class** · size 0x848 (pin) · bases `CNMEvent` (source) · vftable `0x142f422f0` · source `src/ms2/placeholder/nmobjects.h:520` · status partial

TD `0x143a90f18` · 1 RTTI vftables, 12 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_body[0x820]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMNotifyEvent` | - | `virtual ~CNMNotifyEvent() =`<br>`default` |

### Vftable `0x142f422f0` · subobject +0x0 · 12 slots

COL `0x1432aa4c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8290` | `NMScalarDelete_1415f8290` | - |
| 1 | `0x1415b7780` | `FUN_1415b7780` | - |
| 2 | `0x1415b76c0` | `FUN_1415b76c0` | - |
| 3 | `0x1415b7720` | `FUN_1415b7720` | - |
| 4 | `0x1415b7940` | `FUN_1415b7940` | - |
| 5 | `0x1415b7850` | `FUN_1415b7850` | - |
| 6 | `0x1415b78e0` | `FUN_1415b78e0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf50` | `CNMNotifyEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:841`

## CNMOpenGameSummaryFunc

**class** · size 0x30 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f1e8` · source `src/ms2/placeholder/nmobjects.h:3782` · status partial

RTTI `CNMOpenGameSummaryFunc` · TD `0x143a8f9c0` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMOpenGameSummaryFunc` | - | `virtual`<br>`~CNMOpenGameSummaryFunc(`<br>`) = default` |

### Vftable `0x142f3f1e8` · subobject +0x0 · 9 slots

COL `0x1432a6948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f82d0` | `NMScalarDelete_1415f82d0` | - |
| 1 | `0x141595b80` | `CNMOpenGameSummaryFunc::Encode` | - |
| 2 | `0x141595ac0` | `CNMOpenGameSummaryFunc::EncodeFramed` | - |
| 3 | `0x141595b20` | `CNMOpenGameSummaryFunc::EncodeDispatch` | - |
| 4 | `0x141595cc0` | `CNMOpenGameSummaryFunc::Decode` | - |
| 5 | `0x141595bd0` | `CNMOpenGameSummaryFunc::DecodeFramed` | - |
| 6 | `0x141595c60` | `CNMOpenGameSummaryFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf60` | `CNMOpenGameSummaryFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMOpenGameSummaryFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:845`

## CNMPCBangLoginFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f40af0` · source `src/ms2/placeholder/nmobjects.h:3798` · status partial

RTTI `CNMPCBangLoginFunc` · TD `0x143a90528` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned char` | `m_30[0x8]` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMPCBangLoginFunc` | - | `virtual ~CNMPCBangLoginFunc(`<br>`)` |

### Vftable `0x142f40af0` · subobject +0x0 · 9 slots

COL `0x1432a8928` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8310` | `NMScalarDelete_1415f8310` | - |
| 1 | `0x1415a6c60` | `CNMPCBangLoginFunc::Encode` | - |
| 2 | `0x1415a6ba0` | `CNMPCBangLoginFunc::EncodeFramed` | - |
| 3 | `0x1415a6c00` | `CNMPCBangLoginFunc::EncodeDispatch` | - |
| 4 | `0x1415a6de0` | `CNMPCBangLoginFunc::Decode` | - |
| 5 | `0x1415a6cf0` | `CNMPCBangLoginFunc::DecodeFramed` | - |
| 6 | `0x1415a6d80` | `CNMPCBangLoginFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf70` | `CNMPCBangLoginFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMPCBangLoginFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:849`

## CNMProcessNoteFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e288` · source `src/ms2/placeholder/nmobjects.h:3819` · status partial

RTTI `CNMProcessNoteFunc` · TD `0x143a8f2c8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMProcessNoteFunc` | - | `virtual ~CNMProcessNoteFunc(`<br>`) = default` |

### Vftable `0x142f3e288` · subobject +0x0 · 9 slots

COL `0x1432a55a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8350` | `NMScalarDelete_1415f8350` | - |
| 1 | `0x14158b420` | `CNMProcessNoteFunc::Encode` | - |
| 2 | `0x14158b360` | `CNMProcessNoteFunc::EncodeFramed` | - |
| 3 | `0x14158b3c0` | `CNMProcessNoteFunc::EncodeDispatch` | - |
| 4 | `0x14158b590` | `CNMProcessNoteFunc::Decode` | - |
| 5 | `0x14158b4a0` | `CNMProcessNoteFunc::DecodeFramed` | - |
| 6 | `0x14158b530` | `CNMProcessNoteFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf80` | `CNMProcessNoteFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMProcessNoteFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:853`

## CNMRealFriendInfo

**class** · size 0xd8 (pin) · bases `CNMDefaultUserInfo` (source) · vftable `0x142f3be38` · source `src/ms2/placeholder/nmfunc.h:259` · status partial

RTTI `CNMRealFriendInfo` · TD `0x143a8e0b0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMDefaultUserInfo` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `CNMAvatarItemInfo` | `m_b0` |  |
| +0xc0 | `SYSTEMTIME` | `m_c0` |  |
| +0xd0 | `unsigned char` | `m_d0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRealFriendInfo` | `0x1415ee710` | `virtual`<br>`~CNMRealFriendInfo() =`<br>`default` |

### Vftable `0x142f3be38` · subobject +0x0 · 8 slots

COL `0x1432a20a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8390` | `NMScalarDelete_1415f8390` | - |
| 1 | `0x14156d760` | `CNMRealFriendInfo::Encode` | - |
| 2 | `0x14156d6a0` | `CNMRealFriendInfo::EncodeFramed` | - |
| 3 | `0x14156d700` | `CNMRealFriendInfo::EncodeDispatch` | - |
| 4 | `0x14156d940` | `CNMRealFriendInfo::Decode` | - |
| 5 | `0x14156d850` | `CNMRealFriendInfo::DecodeFramed` | - |
| 6 | `0x14156d8e0` | `CNMRealFriendInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMRealFriendInfo@@6B@`

## CNMRealFriendInfoChangedEvent

**class** · size 0x120 (pin) · bases `CNMEvent` (source) · vftable `0x142f42150` · source `src/ms2/placeholder/nmobjects.h:3839` · status partial

RTTI `CNMRealFriendInfoChangedEvent` · TD `0x143a90e78` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMRealFriendInfo` | `m_30` |  |
| +0x108 | `int` | `m_108` |  |
| +0x10c | `int` | `m_10c` |  |
| +0x110 | `CNMAvatarFullInfo` | `m_110` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRealFriendInfoChangedEvent` | - | `virtual`<br>`~CNMRealFriendInfoChangedEvent(`<br>`) = default` |

### Vftable `0x142f42150` · subobject +0x0 · 12 slots

COL `0x1432aa328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f83d0` | `NMScalarDelete_1415f83d0` | - |
| 1 | `0x1415b6b20` | `CNMRealFriendInfoChangedEvent::Encode` | - |
| 2 | `0x1415b6a60` | `CNMRealFriendInfoChangedEvent::`<br>`EncodeFramed` | - |
| 3 | `0x1415b6ac0` | `CNMRealFriendInfoChangedEvent::`<br>`EncodeDispatch` | - |
| 4 | `0x1415b6ce0` | `CNMRealFriendInfoChangedEvent::Decode` | - |
| 5 | `0x1415b6bf0` | `CNMRealFriendInfoChangedEvent::`<br>`DecodeFramed` | - |
| 6 | `0x1415b6c80` | `CNMRealFriendInfoChangedEvent::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faf90` | `CNMRealFriendInfoChangedEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMRealFriendInfoChangedEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1052`

## CNMRealUserInfo

**class** · size 0x1a8 (pin) · bases `CNMDefaultUserInfo` (source) · vftable `0x142f3bf10` · source `src/ms2/placeholder/nmfunc.h:223` · status partial

RTTI `CNMRealUserInfo` · TD `0x143a8e130` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMDefaultUserInfo` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `char` | `m_b0[0x20]` |  |
| +0xd0 | `char` | `m_d0[0x40]` |  |
| +0x110 | `int` | `m_110` |  |
| +0x114 | `int` | `m_114` |  |
| +0x118 | `int` | `m_118` |  |
| +0x11c | `int` | `m_11c` |  |
| +0x120 | `short` | `m_120` |  |
| +0x124 | `int` | `m_124` |  |
| +0x128 | `short` | `m_128` |  |
| +0x12a | `SYSTEMTIME` | `m_12a` |  |
| +0x140 | `CNMAvatarFullInfo` | `m_140` |  |
| +0x150 | `int` | `m_150` |  |
| +0x154 | `int` | `m_154` |  |
| +0x158 | `int` | `m_158` |  |
| +0x15c | `int` | `m_15c` |  |
| +0x160 | `unsigned char` | `m_160` |  |
| +0x161 | `char` | `m_161[0x40]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRealUserInfo` | `0x1415ee780` | `virtual ~CNMRealUserInfo(`<br>`) = default` |

### Vftable `0x142f3bf10` · subobject +0x0 · 8 slots

COL `0x1432a2240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8410` | `NMScalarDelete_1415f8410` | - |
| 1 | `0x14156e930` | `CNMRealUserInfo::Encode` | - |
| 2 | `0x14156e870` | `CNMRealUserInfo::EncodeFramed` | - |
| 3 | `0x14156e8d0` | `CNMRealUserInfo::EncodeDispatch` | - |
| 4 | `0x14156ec30` | `CNMRealUserInfo::Decode` | - |
| 5 | `0x14156eb40` | `CNMRealUserInfo::DecodeFramed` | - |
| 6 | `0x14156ebd0` | `CNMRealUserInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMRealUserInfo@@6B@`

## CNMRefreshEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f41820` · source `src/ms2/placeholder/nmobjects.h:3864` · status partial

RTTI `CNMRefreshEvent` · TD `0x143a90b18` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRefreshEvent` | - | `virtual ~CNMRefreshEvent() =`<br>`default` |

### Vftable `0x142f41820` · subobject +0x0 · 12 slots

COL `0x1432a9998` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8450` | `NMScalarDelete_1415f8450` | - |
| 1 | `0x1415b28c0` | `CNMRefreshEvent::Encode` | - |
| 2 | `0x1415b2800` | `CNMRefreshEvent::EncodeFramed` | - |
| 3 | `0x1415b2860` | `CNMRefreshEvent::EncodeDispatch` | - |
| 4 | `0x1415b2a10` | `CNMRefreshEvent::Decode` | - |
| 5 | `0x1415b2920` | `CNMRefreshEvent::DecodeFramed` | - |
| 6 | `0x1415b29b0` | `CNMRefreshEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fafa0` | `CNMRefreshEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMRefreshEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1056`

## CNMRefreshMessageEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f41b18` · source `src/ms2/placeholder/nmobjects.h:3883` · status partial

RTTI `CNMRefreshMessageEvent` · TD `0x143a90c28` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRefreshMessageEvent` | - | `virtual`<br>`~CNMRefreshMessageEvent(`<br>`) = default` |

### Vftable `0x142f41b18` · subobject +0x0 · 12 slots

COL `0x1432a9cc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8490` | `NMScalarDelete_1415f8490` | - |
| 1 | `0x1415b3e80` | `CNMRefreshMessageEvent::Encode` | - |
| 2 | `0x1415b3dc0` | `CNMRefreshMessageEvent::EncodeFramed` | - |
| 3 | `0x1415b3e20` | `CNMRefreshMessageEvent::EncodeDispatch` | - |
| 4 | `0x1415b3fd0` | `CNMRefreshMessageEvent::Decode` | - |
| 5 | `0x1415b3ee0` | `CNMRefreshMessageEvent::DecodeFramed` | - |
| 6 | `0x1415b3f70` | `CNMRefreshMessageEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fafb0` | `CNMRefreshMessageEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMRefreshMessageEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1060`

## CNMRegisterCallbackFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f3cc80` · source `src/ms2/placeholder/nmobjects.h:3903` · status partial

RTTI `CNMRegisterCallbackFunc` · TD `0x143a8e8e0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRegisterCallbackFunc` | - | `virtual`<br>`~CNMRegisterCallbackFunc(`<br>`) = default` |

### Vftable `0x142f3cc80` · subobject +0x0 · 9 slots

COL `0x1432a3978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f84d0` | `NMScalarDelete_1415f84d0` | - |
| 1 | `0x14157d990` | `CNMRegisterCallbackFunc::Encode` | - |
| 2 | `0x14157d8d0` | `CNMRegisterCallbackFunc::EncodeFramed` | - |
| 3 | `0x14157d930` | `CNMRegisterCallbackFunc::EncodeDispatch` | - |
| 4 | `0x14157db00` | `CNMRegisterCallbackFunc::Decode` | - |
| 5 | `0x14157da10` | `CNMRegisterCallbackFunc::DecodeFramed` | - |
| 6 | `0x14157daa0` | `CNMRegisterCallbackFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fafc0` | `CNMRegisterCallbackFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRegisterCallbackFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:857`

## CNMRejectedUser

**class** · size 0xc8 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c178` · source `src/ms2/placeholder/nmfunc.h:792` · status partial

RTTI `CNMRejectedUser` · TD `0x143a8e250` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `CNMCharacter` | `m_character` |  |
| +0xa8 | `unsigned char` | `m_a8[0x20]` | (not recovered) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRejectedUser` | - | `virtual ~CNMRejectedUser() =`<br>`default` |

### Vftable `0x142f3c178` · subobject +0x0 · 8 slots

COL `0x1432a25e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8510` | `NMScalarDelete_1415f8510` | - |
| 1 | `0x141570680` | `CNMRejectedUser::Encode` | - |
| 2 | `0x1415705c0` | `CNMRejectedUser::EncodeFramed` | - |
| 3 | `0x141570620` | `CNMRejectedUser::EncodeDispatch` | - |
| 4 | `0x1415707e0` | `CNMRejectedUser::Decode` | - |
| 5 | `0x1415706f0` | `CNMRejectedUser::DecodeFramed` | - |
| 6 | `0x141570780` | `CNMRejectedUser::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMRejectedUser@@6B@`

## CNMRejectedUserListChangedEvent

**class** · size 0x28 (pin) · bases `CNMEvent` (source) · vftable `0x142f41ea8` · source `src/ms2/placeholder/nmobjects.h:3924` · status partial

RTTI `CNMRejectedUserListChangedEvent` · TD `0x143a90d70` · 1 RTTI vftables, 12 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRejectedUserListChangedEvent` | - | `virtual`<br>`~CNMRejectedUserListChangedEvent(`<br>`) = default` |

### Vftable `0x142f41ea8` · subobject +0x0 · 12 slots

COL `0x1432aa080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8550` | `NMScalarDelete_1415f8550` | - |
| 1 | `0x1415b5a40` | `CNMRejectedUserListChangedEvent::Encode` | - |
| 2 | `0x1415b5980` | `CNMRejectedUserListChangedEvent::`<br>`EncodeFramed` | - |
| 3 | `0x1415b59e0` | `CNMRejectedUserListChangedEvent::`<br>`EncodeDispatch` | - |
| 4 | `0x1415b5b80` | `CNMRejectedUserListChangedEvent::Decode` | - |
| 5 | `0x1415b5a90` | `CNMRejectedUserListChangedEvent::`<br>`DecodeFramed` | - |
| 6 | `0x1415b5b20` | `CNMRejectedUserListChangedEvent::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fafd0` | `CNMRejectedUserListChangedEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMRejectedUserListChangedEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1064`

## CNMRemoveMyVirtualUserFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f40738` · source `src/ms2/placeholder/nmobjects.h:3941` · status partial

RTTI `CNMRemoveMyVirtualUserFunc` · TD `0x143a90378` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NMKey64` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRemoveMyVirtualUserFunc` | - | `virtual`<br>`~CNMRemoveMyVirtualUserFunc(`<br>`) = default` |

### Vftable `0x142f40738` · subobject +0x0 · 9 slots

COL `0x1432a8460` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8590` | `NMScalarDelete_1415f8590` | - |
| 1 | `0x1415a40f0` | `CNMRemoveMyVirtualUserFunc::Encode` | - |
| 2 | `0x1415a4030` | `CNMRemoveMyVirtualUserFunc::EncodeFramed` | - |
| 3 | `0x1415a4090` | `CNMRemoveMyVirtualUserFunc::EncodeDispatch` | - |
| 4 | `0x1415a4260` | `CNMRemoveMyVirtualUserFunc::Decode` | - |
| 5 | `0x1415a4170` | `CNMRemoveMyVirtualUserFunc::DecodeFramed` | - |
| 6 | `0x1415a4200` | `CNMRemoveMyVirtualUserFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fafe0` | `CNMRemoveMyVirtualUserFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRemoveMyVirtualUserFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:861`

## CNMRemoveRejectedUserFunc

**class** · size 0xf8 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e4a0` · source `src/ms2/placeholder/nmobjects.h:3961` · status partial

RTTI `CNMRemoveRejectedUserFunc` · TD `0x143a8f3c0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMRejectedUser` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRemoveRejectedUserFunc` | - | `virtual`<br>`~CNMRemoveRejectedUserFunc(`<br>`) = default` |

### Vftable `0x142f3e4a0` · subobject +0x0 · 9 slots

COL `0x1432a5848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f85d0` | `NMScalarDelete_1415f85d0` | - |
| 1 | `0x14158ca00` | `CNMRemoveRejectedUserFunc::Encode` | - |
| 2 | `0x14158c940` | `CNMRemoveRejectedUserFunc::EncodeFramed` | - |
| 3 | `0x14158c9a0` | `CNMRemoveRejectedUserFunc::EncodeDispatch` | - |
| 4 | `0x14158cb70` | `CNMRemoveRejectedUserFunc::Decode` | - |
| 5 | `0x14158ca80` | `CNMRemoveRejectedUserFunc::DecodeFramed` | - |
| 6 | `0x14158cb10` | `CNMRemoveRejectedUserFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415faff0` | `CNMRemoveRejectedUserFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRemoveRejectedUserFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:865`

## CNMReplySessionRequestFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f778` · source `src/ms2/placeholder/nmobjects.h:3980` · status partial

RTTI `CNMReplySessionRequestFunc` · TD `0x143a8fc50` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMReplySessionRequestFunc` | - | `virtual`<br>`~CNMReplySessionRequestFunc(`<br>`) = default` |

### Vftable `0x142f3f778` · subobject +0x0 · 9 slots

COL `0x1432a7030` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8610` | `NMScalarDelete_1415f8610` | - |
| 1 | `0x141599c60` | `CNMReplySessionRequestFunc::Encode` | - |
| 2 | `0x141599ba0` | `CNMReplySessionRequestFunc::EncodeFramed` | - |
| 3 | `0x141599c00` | `CNMReplySessionRequestFunc::EncodeDispatch` | - |
| 4 | `0x141599de0` | `CNMReplySessionRequestFunc::Decode` | - |
| 5 | `0x141599cf0` | `CNMReplySessionRequestFunc::DecodeFramed` | - |
| 6 | `0x141599d80` | `CNMReplySessionRequestFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb000` | `CNMReplySessionRequestFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMReplySessionRequestFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:869`

## CNMReportInfo

**class** · size 0x5e68 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c298` · source `src/ms2/placeholder/nmobjects.h:530` · status partial

RTTI `CNMReportInfo` · TD `0x143a8e2f0` · 1 RTTI vftables, 8 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int m_10, m_14, m_18,` | `m_1c` |  |
| - | `char` | `m_20[0x40]` |  |
| - | `char` | `m_60[4000]` |  |
| - | `char` | `m_1000[20000]` |  |
| - | `unsigned int` | `m_5e20` |  |
| - | `char` | `m_5e24[0x40]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMReportInfo` | - | `virtual ~CNMReportInfo() =`<br>`default` |

### Vftable `0x142f3c298` · subobject +0x0 · 8 slots

COL `0x1432a27e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8650` | `NMScalarDelete_1415f8650` | - |
| 1 | `0x141572480` | `CNMReportInfo::Encode` | - |
| 2 | `0x1415723c0` | `CNMReportInfo::EncodeFramed` | - |
| 3 | `0x141572420` | `CNMReportInfo::EncodeDispatch` | - |
| 4 | `0x141572660` | `CNMReportInfo::Decode` | - |
| 5 | `0x141572570` | `CNMReportInfo::DecodeFramed` | - |
| 6 | `0x141572600` | `CNMReportInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMReportInfo@@6B@`

## CNMRequestChatSessionExFunc

**class** · size 0x58 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f5a8` · source `src/ms2/placeholder/nmobjects.h:4002` · status partial

RTTI `CNMRequestChatSessionExFunc` · TD `0x143a8fb78` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `int` | `m_48` |  |
| +0x4c | `int` | `m_4c` |  |
| +0x50 | `int` | `m_50` |  |
| +0x54 | `int` | `m_54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestChatSessionExFunc` | - | `virtual`<br>`~CNMRequestChatSessionExFunc(`<br>`) = default` |

### Vftable `0x142f3f5a8` · subobject +0x0 · 9 slots

COL `0x1432a6e10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8690` | `NMScalarDelete_1415f8690` | - |
| 1 | `0x141598520` | `CNMRequestChatSessionExFunc::Encode` | - |
| 2 | `0x141598460` | `CNMRequestChatSessionExFunc::EncodeFramed` | - |
| 3 | `0x1415984c0` | `CNMRequestChatSessionExFunc::EncodeDispatch` | - |
| 4 | `0x141598700` | `CNMRequestChatSessionExFunc::Decode` | - |
| 5 | `0x141598610` | `CNMRequestChatSessionExFunc::DecodeFramed` | - |
| 6 | `0x1415986a0` | `CNMRequestChatSessionExFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb010` | `CNMRequestChatSessionExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestChatSessionExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:873`

## CNMRequestChatSessionFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f3f0` · source `src/ms2/placeholder/nmobjects.h:4030` · status partial

RTTI `CNMRequestChatSessionFunc` · TD `0x143a8faa8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `int` | `m_48` |  |
| +0x4c | `int` | `m_4c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestChatSessionFunc` | - | `virtual`<br>`~CNMRequestChatSessionFunc(`<br>`) = default` |

### Vftable `0x142f3f3f0` · subobject +0x0 · 9 slots

COL `0x1432a6bf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f86d0` | `NMScalarDelete_1415f86d0` | - |
| 1 | `0x141596f30` | `CNMRequestChatSessionFunc::Encode` | - |
| 2 | `0x141596e70` | `CNMRequestChatSessionFunc::EncodeFramed` | - |
| 3 | `0x141596ed0` | `CNMRequestChatSessionFunc::EncodeDispatch` | - |
| 4 | `0x1415970f0` | `CNMRequestChatSessionFunc::Decode` | - |
| 5 | `0x141597000` | `CNMRequestChatSessionFunc::DecodeFramed` | - |
| 6 | `0x141597090` | `CNMRequestChatSessionFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb020` | `CNMRequestChatSessionFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestChatSessionFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:877`

## CNMRequestFileUploadSessionExFunc

**class** · size 0x70 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f690` · source `src/ms2/placeholder/nmobjects.h:553` · status partial

RTTI `CNMRequestFileUploadSessionExFunc` · TD `0x143a8fbe8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `m_30` |  |
| - | `unsigned int m_38, m_3c, m_40, m_44, m_48,` | `m_4c` |  |
| +0x50 | `std::vector<CNMFilePath>` | `m_files` |  |
| - | `unsigned int m_68,` | `m_6c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestFileUploadSessionExFunc` | - | `virtual`<br>`~CNMRequestFileUploadSessi`<br>`onExFunc() = default` |

### Vftable `0x142f3f690` · subobject +0x0 · 9 slots

COL `0x1432a6f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8710` | `NMScalarDelete_1415f8710` | - |
| 1 | `0x1415990a0` | `CNMRequestFileUploadSessionExFunc::Encode` | - |
| 2 | `0x141598fe0` | `CNMRequestFileUploadSessionExFunc::`<br>`EncodeFramed` | - |
| 3 | `0x141599040` | `CNMRequestFileUploadSessionExFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x141599320` | `CNMRequestFileUploadSessionExFunc::Decode` | - |
| 5 | `0x141599230` | `CNMRequestFileUploadSessionExFunc::`<br>`DecodeFramed` | - |
| 6 | `0x1415992c0` | `CNMRequestFileUploadSessionExFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb030` | `CNMRequestFileUploadSessionExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestFileUploadSessionExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:881`

## CNMRequestFileUploadSessionFunc

**class** · size 0x68 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f4d0` · source `src/ms2/placeholder/nmobjects.h:577` · status partial

RTTI `CNMRequestFileUploadSessionFunc` · TD `0x143a8fb10` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `m_30` |  |
| - | `unsigned m_38, m_3c,` | `m_40` |  |
| - | `std::vector<CNMFilePath>` | `m_48` |  |
| - | `unsigned m_60,` | `m_64` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestFileUploadSessionFunc` | - | `virtual`<br>`~CNMRequestFileUploadSessionFunc(`<br>`) = default` |

### Vftable `0x142f3f4d0` · subobject +0x0 · 9 slots

COL `0x1432a6d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8750` | `NMScalarDelete_1415f8750` | - |
| 1 | `0x1415979f0` | `CNMRequestFileUploadSessionFunc::Encode` | - |
| 2 | `0x141597930` | `CNMRequestFileUploadSessionFunc::`<br>`EncodeFramed` | - |
| 3 | `0x141597990` | `CNMRequestFileUploadSessionFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x141597c50` | `CNMRequestFileUploadSessionFunc::Decode` | - |
| 5 | `0x141597b60` | `CNMRequestFileUploadSessionFunc::`<br>`DecodeFramed` | - |
| 6 | `0x141597bf0` | `CNMRequestFileUploadSessionFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb040` | `CNMRequestFileUploadSessionFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestFileUploadSessionFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:885`

## CNMRequestMultiChatSessionExFunc

**class** · size 0x58 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f618` · source `src/ms2/placeholder/nmobjects.h:601` · status partial

RTTI `CNMRequestMultiChatSessionExFunc` · TD `0x143a8fbb0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NMKey64` | `m_key` |  |
| - | `std::vector<NMFriendKey>` | `m_targets` |  |
| - | `unsigned int m_50,` | `m_54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestMultiChatSessionExFunc` | - | `virtual`<br>`~CNMRequestMultiChatSessionExFunc(`<br>`) = default` |

### Vftable `0x142f3f618` · subobject +0x0 · 9 slots

COL `0x1432a6e98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8790` | `NMScalarDelete_1415f8790` | - |
| 1 | `0x141598a20` | `CNMRequestMultiChatSessionExFunc::Encode` | - |
| 2 | `0x141598960` | `CNMRequestMultiChatSessionExFunc::`<br>`EncodeFramed` | - |
| 3 | `0x1415989c0` | `CNMRequestMultiChatSessionExFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x141598cb0` | `CNMRequestMultiChatSessionExFunc::Decode` | - |
| 5 | `0x141598bc0` | `CNMRequestMultiChatSessionExFunc::`<br>`DecodeFramed` | - |
| 6 | `0x141598c50` | `CNMRequestMultiChatSessionExFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb050` | `CNMRequestMultiChatSessionExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestMultiChatSessionExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:889`

## CNMRequestMultiChatSessionFunc

**class** · size 0x58 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f460` · source `src/ms2/placeholder/nmobjects.h:623` · status partial

RTTI `CNMRequestMultiChatSessionFunc` · TD `0x143a8fad8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NMKey64` | `m_key` |  |
| - | `std::vector<NMChatSessionTarget>` | `m_targets` |  |
| - | `unsigned int m_50,` | `m_54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestMultiChatSessionFunc` | - | `virtual`<br>`~CNMRequestMultiChatSessionFunc(`<br>`) = default` |

### Vftable `0x142f3f460` · subobject +0x0 · 9 slots

COL `0x1432a6c78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f87d0` | `NMScalarDelete_1415f87d0` | - |
| 1 | `0x1415973e0` | `CNMRequestMultiChatSessionFunc::Encode` | - |
| 2 | `0x141597320` | `CNMRequestMultiChatSessionFunc::`<br>`EncodeFramed` | - |
| 3 | `0x141597380` | `CNMRequestMultiChatSessionFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x141597640` | `CNMRequestMultiChatSessionFunc::Decode` | - |
| 5 | `0x141597550` | `CNMRequestMultiChatSessionFunc::`<br>`DecodeFramed` | - |
| 6 | `0x1415975e0` | `CNMRequestMultiChatSessionFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb060` | `CNMRequestMultiChatSessionFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestMultiChatSessionFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:893`

## CNMRequestNewFriendData

**class** · size 0x1f0 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c880` · source `src/ms2/placeholder/nmobjects.h:4056` · status partial

RTTI `CNMRequestNewFriendData` · TD `0x143a8e768` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `char` | `m_14[0x40]` |  |
| +0x54 | `int` | `m_54` |  |
| +0x58 | `int` | `m_58` |  |
| +0x5c | `int` | `m_5c` |  |
| +0x60 | `char` | `m_60[0x40]` |  |
| +0xa0 | `int` | `m_a0` |  |
| +0xa4 | `int` | `m_a4` |  |
| +0xa8 | `char` | `m_a8[0x40]` |  |
| +0xe8 | `int` | `m_e8` |  |
| +0xec | `char` | `m_ec[0x100]` |  |
| +0x1ec | `int` | `m_1ec` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestNewFriendData` | - | `virtual`<br>`~CNMRequestNewFriendData(`<br>`) = default` |

### Vftable `0x142f3c880` · subobject +0x0 · 8 slots

COL `0x1432a34d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8810` | `NMScalarDelete_1415f8810` | - |
| 1 | `0x141579120` | `CNMRequestNewFriendData::Encode` | - |
| 2 | `0x141579060` | `CNMRequestNewFriendData::EncodeFramed` | - |
| 3 | `0x1415790c0` | `CNMRequestNewFriendData::EncodeDispatch` | - |
| 4 | `0x141579340` | `CNMRequestNewFriendData::Decode` | - |
| 5 | `0x141579250` | `CNMRequestNewFriendData::DecodeFramed` | - |
| 6 | `0x1415792e0` | `CNMRequestNewFriendData::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMRequestNewFriendData@@6B@`

## CNMRequestNewFriendEvent

**class** · size 0x218 (pin) · bases `CNMEvent` (source) · vftable `0x142f41910` · source `src/ms2/placeholder/nmobjects.h:4085` · status partial

RTTI `CNMRequestNewFriendEvent` · TD `0x143a90b68` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CNMRequestNewFriendData` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestNewFriendEvent` | - | `virtual`<br>`~CNMRequestNewFriendEvent(`<br>`) = default` |

### Vftable `0x142f41910` · subobject +0x0 · 12 slots

COL `0x1432a9aa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8850` | `NMScalarDelete_1415f8850` | - |
| 1 | `0x1415b2fd0` | `CNMRequestNewFriendEvent::Encode` | - |
| 2 | `0x1415b2f10` | `CNMRequestNewFriendEvent::EncodeFramed` | - |
| 3 | `0x1415b2f70` | `CNMRequestNewFriendEvent::EncodeDispatch` | - |
| 4 | `0x1415b3130` | `CNMRequestNewFriendEvent::Decode` | - |
| 5 | `0x1415b3040` | `CNMRequestNewFriendEvent::DecodeFramed` | - |
| 6 | `0x1415b30d0` | `CNMRequestNewFriendEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb070` | `CNMRequestNewFriendEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMRequestNewFriendEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1068`

## CNMRequestNewFriendFunc

**class** · size 0x220 (pin) · bases `CNMFunc` (source) · vftable `0x142f3dbc8` · source `src/ms2/placeholder/nmobjects.h:4104` · status partial

RTTI `CNMRequestNewFriendFunc` · TD `0x143a8efb0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMRequestNewFriendData` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestNewFriendFunc` | - | `virtual`<br>`~CNMRequestNewFriendFunc(`<br>`) = default` |

### Vftable `0x142f3dbc8` · subobject +0x0 · 9 slots

COL `0x1432a4d20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8890` | `NMScalarDelete_1415f8890` | - |
| 1 | `0x141586d10` | `CNMRequestNewFriendFunc::Encode` | - |
| 2 | `0x141586c50` | `CNMRequestNewFriendFunc::EncodeFramed` | - |
| 3 | `0x141586cb0` | `CNMRequestNewFriendFunc::EncodeDispatch` | - |
| 4 | `0x141586e80` | `CNMRequestNewFriendFunc::Decode` | - |
| 5 | `0x141586d90` | `CNMRequestNewFriendFunc::DecodeFramed` | - |
| 6 | `0x141586e20` | `CNMRequestNewFriendFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb080` | `CNMRequestNewFriendFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestNewFriendFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:897`

## CNMRequestNewsFunc

**class** · size 0x30 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d670` · source `src/ms2/placeholder/nmobjects.h:4123` · status partial

RTTI `CNMRequestNewsFunc` · TD `0x143a8ed58` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestNewsFunc` | - | `virtual ~CNMRequestNewsFunc(`<br>`) = default` |

### Vftable `0x142f3d670` · subobject +0x0 · 9 slots

COL `0x1432a4638` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f88d0` | `NMScalarDelete_1415f88d0` | - |
| 1 | `0x141583990` | `CNMRequestNewsFunc::Encode` | - |
| 2 | `0x1415838d0` | `CNMRequestNewsFunc::EncodeFramed` | - |
| 3 | `0x141583930` | `CNMRequestNewsFunc::EncodeDispatch` | - |
| 4 | `0x141583ad0` | `CNMRequestNewsFunc::Decode` | - |
| 5 | `0x1415839e0` | `CNMRequestNewsFunc::DecodeFramed` | - |
| 6 | `0x141583a70` | `CNMRequestNewsFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb090` | `CNMRequestNewsFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestNewsFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:901`

## CNMRequestSessionData

**class** · size 0x98 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c8c8` · source `src/ms2/placeholder/nmobjects.h:4139` · status partial

RTTI `CNMRequestSessionData` · TD `0x143a8e798` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `int` | `m_14` |  |
| +0x18 | `char` | `m_18[0x40]` |  |
| +0x58 | `char` | `m_58[0x40]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestSessionData` | - | `virtual`<br>`~CNMRequestSessionData(`<br>`) = default` |

### Vftable `0x142f3c8c8` · subobject +0x0 · 8 slots

COL `0x1432a3550` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8910` | `NMScalarDelete_1415f8910` | - |
| 1 | `0x141579630` | `CNMRequestSessionData::Encode` | - |
| 2 | `0x141579570` | `CNMRequestSessionData::EncodeFramed` | - |
| 3 | `0x1415795d0` | `CNMRequestSessionData::EncodeDispatch` | - |
| 4 | `0x1415797a0` | `CNMRequestSessionData::Decode` | - |
| 5 | `0x1415796b0` | `CNMRequestSessionData::DecodeFramed` | - |
| 6 | `0x141579740` | `CNMRequestSessionData::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMRequestSessionData@@6B@`

## CNMRequestSessionToOtherFunc

**class** · size 0xb0 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f988` · source `src/ms2/placeholder/nmobjects.h:645` · status partial

RTTI `CNMRequestSessionToOtherFunc` · TD `0x143a8fd48` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int m_30, m_34,` | `m_38` |  |
| - | `NMKey64` | `m_3c` | inferred: single qword<br>assignment at 0x14159b8df;<br>4-byte alignment preserves<br>+0x3c. |
| - | `char` | `m_44[0x40]` |  |
| - | `unsigned int` | `m_84` |  |
| +0x88 | `std::vector<`<br>`CNMFilePath>` | `m_files` | (exe serializer decodes<br>CNMFilePath records) |
| - | `unsigned int m_a0, m_a4,` | `m_a8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestSessionToOtherFunc` | - | `virtual`<br>`~CNMRequestSessionToOtherFunc(`<br>`) = default` |

### Vftable `0x142f3f988` · subobject +0x0 · 9 slots

COL `0x1432a72d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8950` | `NMScalarDelete_1415f8950` | - |
| 1 | `0x14159bb70` | `CNMRequestSessionToOtherFunc::Encode` | - |
| 2 | `0x14159bab0` | `CNMRequestSessionToOtherFunc::EncodeFramed` | - |
| 3 | `0x14159bb10` | `CNMRequestSessionToOtherFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x14159be20` | `CNMRequestSessionToOtherFunc::Decode` | - |
| 5 | `0x14159bd30` | `CNMRequestSessionToOtherFunc::DecodeFramed` | - |
| 6 | `0x14159bdc0` | `CNMRequestSessionToOtherFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb0a0` | `CNMRequestSessionToOtherFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestSessionToOtherFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:905`

## CNMRequestWBSessionExFunc

**class** · size 0x58 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f708` · source `src/ms2/placeholder/nmobjects.h:4160` · status partial

RTTI `CNMRequestWBSessionExFunc` · TD `0x143a8fc20` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `int` | `m_48` |  |
| +0x4c | `int` | `m_4c` |  |
| +0x50 | `int` | `m_50` |  |
| +0x54 | `int` | `m_54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestWBSessionExFunc` | - | `virtual`<br>`~CNMRequestWBSessionExFunc(`<br>`) = default` |

### Vftable `0x142f3f708` · subobject +0x0 · 9 slots

COL `0x1432a6fa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8990` | `NMScalarDelete_1415f8990` | - |
| 1 | `0x141599770` | `CNMRequestWBSessionExFunc::Encode` | - |
| 2 | `0x1415996b0` | `CNMRequestWBSessionExFunc::EncodeFramed` | - |
| 3 | `0x141599710` | `CNMRequestWBSessionExFunc::EncodeDispatch` | - |
| 4 | `0x141599970` | `CNMRequestWBSessionExFunc::Decode` | - |
| 5 | `0x141599880` | `CNMRequestWBSessionExFunc::DecodeFramed` | - |
| 6 | `0x141599910` | `CNMRequestWBSessionExFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb0b0` | `CNMRequestWBSessionExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestWBSessionExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:909`

## CNMRequestWBSessionFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f540` · source `src/ms2/placeholder/nmobjects.h:4188` · status partial

RTTI `CNMRequestWBSessionFunc` · TD `0x143a8fb48` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `int` | `m_48` |  |
| +0x4c | `int` | `m_4c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRequestWBSessionFunc` | - | `virtual`<br>`~CNMRequestWBSessionFunc(`<br>`) = default` |

### Vftable `0x142f3f540` · subobject +0x0 · 9 slots

COL `0x1432a6d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f89d0` | `NMScalarDelete_1415f89d0` | - |
| 1 | `0x141598050` | `CNMRequestWBSessionFunc::Encode` | - |
| 2 | `0x141597f90` | `CNMRequestWBSessionFunc::EncodeFramed` | - |
| 3 | `0x141597ff0` | `CNMRequestWBSessionFunc::EncodeDispatch` | - |
| 4 | `0x141598220` | `CNMRequestWBSessionFunc::Decode` | - |
| 5 | `0x141598130` | `CNMRequestWBSessionFunc::DecodeFramed` | - |
| 6 | `0x1415981c0` | `CNMRequestWBSessionFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb0c0` | `CNMRequestWBSessionFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRequestWBSessionFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:913`

## CNMResetCallbackFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3cce8` · source `src/ms2/placeholder/nmobjects.h:4214` · status partial

RTTI `CNMResetCallbackFunc` · TD `0x143a8e910` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `long long` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMResetCallbackFunc` | - | `virtual`<br>`~CNMResetCallbackFunc()`<br>`= default` |

### Vftable `0x142f3cce8` · subobject +0x0 · 9 slots

COL `0x1432a3a00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8a10` | `NMScalarDelete_1415f8a10` | - |
| 1 | `0x14157dd00` | `CNMResetCallbackFunc::Encode` | - |
| 2 | `0x14157dc40` | `CNMResetCallbackFunc::EncodeFramed` | - |
| 3 | `0x14157dca0` | `CNMResetCallbackFunc::EncodeDispatch` | - |
| 4 | `0x14157de60` | `CNMResetCallbackFunc::Decode` | - |
| 5 | `0x14157dd70` | `CNMResetCallbackFunc::DecodeFramed` | - |
| 6 | `0x14157de00` | `CNMResetCallbackFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb0d0` | `CNMResetCallbackFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMResetCallbackFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:917`

## CNMRestrictedWordsFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e950` · source `src/ms2/placeholder/nmobjects.h:4233` · status partial

RTTI `CNMRestrictedWordsFunc` · TD `0x143a8f5e8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `CNMStr<0x400>` | `m_38` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMRestrictedWordsFunc` | - | `virtual`<br>`~CNMRestrictedWordsFunc(`<br>`) = default` |

### Vftable `0x142f3e950` · subobject +0x0 · 9 slots

COL `0x1432a5e20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8a50` | `NMScalarDelete_1415f8a50` | - |
| 1 | `0x141590180` | `CNMRestrictedWordsFunc::Encode` | - |
| 2 | `0x1415900c0` | `CNMRestrictedWordsFunc::EncodeFramed` | - |
| 3 | `0x141590120` | `CNMRestrictedWordsFunc::EncodeDispatch` | - |
| 4 | `0x141590340` | `CNMRestrictedWordsFunc::Decode` | - |
| 5 | `0x141590250` | `CNMRestrictedWordsFunc::DecodeFramed` | - |
| 6 | `0x1415902e0` | `CNMRestrictedWordsFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb0e0` | `CNMRestrictedWordsFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMRestrictedWordsFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:921`

## CNMSelfUserInfo

**class** · size 0x1a8 (pin) · bases `CNMRealUserInfo` (source) · vftable `0x142f3bf58` · source `src/ms2/placeholder/nmobjects.h:673` · status partial

RTTI `CNMSelfUserInfo` · TD `0x143a8e180` · 1 RTTI vftables, 22 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMRealUserInfo` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CNMDefaultUserInfo` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSelfUserInfo` | - | `virtual ~CNMSelfUserInfo() =`<br>`default` |

### Vftable `0x142f3bf58` · subobject +0x0 · 22 slots

COL `0x1432a2348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8a90` | `NMScalarDelete_1415f8a90` | - |
| 1 | `0x14156e930` | `CNMRealUserInfo::Encode` | - |
| 2 | `0x14156e870` | `CNMRealUserInfo::EncodeFramed` | - |
| 3 | `0x14156e8d0` | `CNMRealUserInfo::EncodeDispatch` | - |
| 4 | `0x14156ec30` | `CNMRealUserInfo::Decode` | - |
| 5 | `0x14156eb40` | `CNMRealUserInfo::DecodeFramed` | - |
| 6 | `0x14156ebd0` | `CNMRealUserInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 17 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 20 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 21 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CNMSelfUserInfo@@6B@`

## CNMSendAccuseNoteMsgFunc

**class** · size 0x5e98 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e218` · source `src/ms2/placeholder/nmobjects.h:682` · status partial

RTTI `CNMSendAccuseNoteMsgFunc` · TD `0x143a8f298` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMReportInfo` | `m_report` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSendAccuseNoteMsgFunc` | - | `virtual`<br>`~CNMSendAccuseNoteMsgFunc(`<br>`) = default` |

### Vftable `0x142f3e218` · subobject +0x0 · 9 slots

COL `0x1432a5518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8ad0` | `NMScalarDelete_1415f8ad0` | - |
| 1 | `0x14158b0a0` | `CNMSendAccuseNoteMsgFunc::Encode` | - |
| 2 | `0x14158afe0` | `CNMSendAccuseNoteMsgFunc::EncodeFramed` | - |
| 3 | `0x14158b040` | `CNMSendAccuseNoteMsgFunc::EncodeDispatch` | - |
| 4 | `0x14158b210` | `CNMSendAccuseNoteMsgFunc::Decode` | - |
| 5 | `0x14158b120` | `CNMSendAccuseNoteMsgFunc::DecodeFramed` | - |
| 6 | `0x14158b1b0` | `CNMSendAccuseNoteMsgFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb0f0` | `CNMSendAccuseNoteMsgFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSendAccuseNoteMsgFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:925`

## CNMSendNoteExMsgFunc

**class** · size 0x8048 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f388` · source `src/ms2/placeholder/nmobjects.h:721` · status partial

RTTI `CNMSendNoteExMsgFunc` · TD `0x143a8fa78` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMNoteInfoEx` | `m_note` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSendNoteExMsgFunc` | - | `virtual`<br>`~CNMSendNoteExMsgFunc()`<br>`= default` |

### Vftable `0x142f3f388` · subobject +0x0 · 9 slots

COL `0x1432a6b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8b10` | `NMScalarDelete_1415f8b10` | - |
| 1 | `0x141596b60` | `CNMSendNoteExMsgFunc::Encode` | - |
| 2 | `0x141596aa0` | `CNMSendNoteExMsgFunc::EncodeFramed` | - |
| 3 | `0x141596b00` | `CNMSendNoteExMsgFunc::EncodeDispatch` | - |
| 4 | `0x141596cd0` | `CNMSendNoteExMsgFunc::Decode` | - |
| 5 | `0x141596be0` | `CNMSendNoteExMsgFunc::DecodeFramed` | - |
| 6 | `0x141596c70` | `CNMSendNoteExMsgFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb100` | `CNMSendNoteExMsgFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSendNoteExMsgFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:929`

## CNMSendNoteInfoFunc

**class** · size 0xb20 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e2f0` · source `src/ms2/placeholder/nmobjects.h:740` · status partial

RTTI `CNMSendNoteInfoFunc` · TD `0x143a8f2f8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned char` | `m_30[0x8]` | (not recovered) |
| +0x38 | `CNMNoteInfo2` | `m_note` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSendNoteInfoFunc` | - | `virtual`<br>`~CNMSendNoteInfoFunc() =`<br>`default` |

### Vftable `0x142f3e2f0` · subobject +0x0 · 9 slots

COL `0x1432a5628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8b50` | `NMScalarDelete_1415f8b50` | - |
| 1 | `0x14158b7f0` | `CNMSendNoteInfoFunc::Encode` | - |
| 2 | `0x14158b730` | `CNMSendNoteInfoFunc::EncodeFramed` | - |
| 3 | `0x14158b790` | `CNMSendNoteInfoFunc::EncodeDispatch` | - |
| 4 | `0x14158b970` | `CNMSendNoteInfoFunc::Decode` | - |
| 5 | `0x14158b880` | `CNMSendNoteInfoFunc::DecodeFramed` | - |
| 6 | `0x14158b910` | `CNMSendNoteInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb110` | `CNMSendNoteInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSendNoteInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:933`

## CNMSendNoteMsgFunc

**class** · size 0xf00 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e1b0` · source `src/ms2/placeholder/nmobjects.h:760` · status partial

RTTI `CNMSendNoteMsgFunc` · TD `0x143a8f268` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned char` | `m_30[0x8]` | (not recovered) |
| +0x38 | `CNMNoteInfo` | `m_note` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSendNoteMsgFunc` | - | `virtual ~CNMSendNoteMsgFunc(`<br>`) = default` |

### Vftable `0x142f3e1b0` · subobject +0x0 · 9 slots

COL `0x1432a5490` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8b90` | `NMScalarDelete_1415f8b90` | - |
| 1 | `0x14158ac90` | `CNMSendNoteMsgFunc::Encode` | - |
| 2 | `0x14158abd0` | `CNMSendNoteMsgFunc::EncodeFramed` | - |
| 3 | `0x14158ac30` | `CNMSendNoteMsgFunc::EncodeDispatch` | - |
| 4 | `0x14158ae10` | `CNMSendNoteMsgFunc::Decode` | - |
| 5 | `0x14158ad20` | `CNMSendNoteMsgFunc::DecodeFramed` | - |
| 6 | `0x14158adb0` | `CNMSendNoteMsgFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb120` | `CNMSendNoteMsgFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSendNoteMsgFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:937`

## CNMSendRefreshMessageFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d190` · source `src/ms2/placeholder/nmobjects.h:4256` · status partial

RTTI `CNMSendRefreshMessageFunc` · TD `0x143a8eb38` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSendRefreshMessageFunc` | - | `virtual`<br>`~CNMSendRefreshMessageFunc(`<br>`) = default` |

### Vftable `0x142f3d190` · subobject +0x0 · 9 slots

COL `0x1432a3fd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8bd0` | `NMScalarDelete_1415f8bd0` | - |
| 1 | `0x1415806b0` | `CNMSendRefreshMessageFunc::Encode` | - |
| 2 | `0x1415805f0` | `CNMSendRefreshMessageFunc::EncodeFramed` | - |
| 3 | `0x141580650` | `CNMSendRefreshMessageFunc::EncodeDispatch` | - |
| 4 | `0x141580810` | `CNMSendRefreshMessageFunc::Decode` | - |
| 5 | `0x141580720` | `CNMSendRefreshMessageFunc::DecodeFramed` | - |
| 6 | `0x1415807b0` | `CNMSendRefreshMessageFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb130` | `CNMSendRefreshMessageFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSendRefreshMessageFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:941`

## CNMSerializableDecoder

**class** · size 0x30 (pin) · bases `CNMSimpleStreamDecoder` (source) · vftable `0x142f3bca8` · source `src/ms2/placeholder/nmstream.h:32` · status full

RTTI `CNMSerializableDecoder` · TD `0x143a8e000` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSimpleStreamDecoder` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nStart` |  |
| +0x24 | `int` | `m_bValid` |  |
| +0x28 | `unsigned char` | `m_bVersion` |  |
| +0x2c | `unsigned int` | `m_nEnd` |  |

### Vftable `0x142f3bca8` · subobject +0x0 · 13 slots

COL `0x1432a1ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14156bfb0` | `CNMSerializableDecoder::ReadCount` | - |
| 1 | `0x14156c290` | `CNMSerializableDecoder::ReadU8` | - |
| 2 | `0x14156c2e0` | `CNMSerializableDecoder::ReadU16` | - |
| 3 | `0x14156c330` | `CNMSerializableDecoder::ReadU32` | - |
| 4 | `0x14156c380` | `CNMSerializableDecoder::ReadU64` | - |
| 5 | `0x14156c570` | `CNMSerializableDecoder::ReadWStringBuf` | - |
| 6 | `0x14156c3d0` | `CNMSerializableDecoder::ReadWString` | - |
| 7 | `0x14156ba00` | `CNMSimpleStreamDecoder::ReadStringBuf` | yes |
| 8 | `0x14156b8e0` | `CNMSimpleStreamDecoder::ReadString` | yes |
| 9 | `0x14156bb20` | `CNMSimpleStreamDecoder::ReadStringBufAlias` | yes |
| 10 | `0x14156baf0` | `CNMSimpleStreamDecoder::ReadStringAlias` | yes |
| 11 | `0x14156c730` | `CNMSerializableDecoder::ReadBytes` | - |
| 12 | `0x14156c880` | `CNMSerializableDecoder::ReadU64Alias` | - |

Vftable symbol(s): `??_7CNMSerializableDecoder@@6B@`

## CNMSerializableEncoder

**class** · size 0x10 (comment) · vftable unknown · source `src/ms2/placeholder/nmencoder.h:10` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p00` |  |
| - | `unsigned int` | `m_n08` |  |
| - | `int` | `m_n0c` |  |

---
[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder)

