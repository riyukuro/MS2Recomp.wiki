# Recovered placeholders (src/ms2/placeholder) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder) · 123 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CNMServerMessageEvent

**class** · size 0x1040 (pin) · bases `CNMEvent` (source) · vftable `0x142f41998` · source `src/ms2/placeholder/nmobjects.h:4277` · status partial

RTTI `CNMServerMessageEvent` · TD `0x143a90b98` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CNMMessageData` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMServerMessageEvent` | - | `virtual`<br>`~CNMServerMessageEvent(`<br>`) = default` |

### Vftable `0x142f41998` · subobject +0x0 · 12 slots

COL `0x1432a9b30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8c50` | `NMScalarDelete_1415f8c50` | - |
| 1 | `0x1415b3350` | `CNMServerMessageEvent::Encode` | - |
| 2 | `0x1415b3290` | `CNMServerMessageEvent::EncodeFramed` | - |
| 3 | `0x1415b32f0` | `CNMServerMessageEvent::EncodeDispatch` | - |
| 4 | `0x1415b34b0` | `CNMServerMessageEvent::Decode` | - |
| 5 | `0x1415b33c0` | `CNMServerMessageEvent::DecodeFramed` | - |
| 6 | `0x1415b3450` | `CNMServerMessageEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb140` | `CNMServerMessageEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMServerMessageEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1072`

## CNMSessionInfo

**class** · size 0x48 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c5f8` · source `src/ms2/placeholder/nmobjects.h:2526` · status partial

RTTI `CNMSessionInfo` · TD `0x143a8e5d8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `NMKey64` | `m_14` |  |
| +0x1c | `int` | `m_1c` |  |
| +0x20 | `int` | `m_20` |  |
| +0x24 | `int` | `m_24` |  |
| +0x28 | `long long` | `m_28` |  |
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSessionInfo` | - | `virtual ~CNMSessionInfo() =`<br>`default` |

### Vftable `0x142f3c5f8` · subobject +0x0 · 8 slots

COL `0x1432a3040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8c90` | `NMScalarDelete_1415f8c90` | - |
| 1 | `0x141575f10` | `CNMSessionInfo::Encode` | - |
| 2 | `0x141575e50` | `CNMSessionInfo::EncodeFramed` | - |
| 3 | `0x141575eb0` | `CNMSessionInfo::EncodeDispatch` | - |
| 4 | `0x141576110` | `CNMSessionInfo::Decode` | - |
| 5 | `0x141576020` | `CNMSessionInfo::DecodeFramed` | - |
| 6 | `0x1415760b0` | `CNMSessionInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMSessionInfo@@6B@`

## CNMSessionMemberInfo

**class** · size 0xf8 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c640` · source `src/ms2/placeholder/nmfunc.h:813` · status partial

RTTI `CNMSessionMemberInfo` · TD `0x143a8e600` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned char` | `m_10[0xd8]` | (not recovered) |
| +0xe8 | `CNMAvatarFullInfo` | `m_avatar` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSessionMemberInfo` | - | `virtual`<br>`~CNMSessionMemberInfo()`<br>`= default` |

### Vftable `0x142f3c640` · subobject +0x0 · 8 slots

COL `0x1432a30c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8cd0` | `NMScalarDelete_1415f8cd0` | - |
| 1 | `0x141576400` | `CNMSessionMemberInfo::Encode` | - |
| 2 | `0x141576340` | `CNMSessionMemberInfo::EncodeFramed` | - |
| 3 | `0x1415763a0` | `CNMSessionMemberInfo::EncodeDispatch` | - |
| 4 | `0x1415765e0` | `CNMSessionMemberInfo::Decode` | - |
| 5 | `0x1415764f0` | `CNMSessionMemberInfo::DecodeFramed` | - |
| 6 | `0x141576580` | `CNMSessionMemberInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMSessionMemberInfo@@6B@`

## CNMSessionMemberList

**class** · size 0x28 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c688` · source `src/ms2/placeholder/nmobjects.h:4296` · status partial

RTTI `CNMSessionMemberList` · TD `0x143a8e630` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `std::vector<CNMSessionMemberInfo>` | `m_10` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSessionMemberList` | - | `virtual`<br>`~CNMSessionMemberList()`<br>`= default` |

### Vftable `0x142f3c688` · subobject +0x0 · 8 slots

COL `0x1432a3140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8d10` | `NMScalarDelete_1415f8d10` | - |
| 1 | `0x141576840` | `CNMSessionMemberList::Encode` | - |
| 2 | `0x141576780` | `CNMSessionMemberList::EncodeFramed` | - |
| 3 | `0x1415767e0` | `CNMSessionMemberList::EncodeDispatch` | - |
| 4 | `0x1415769f0` | `CNMSessionMemberList::Decode` | - |
| 5 | `0x141576900` | `CNMSessionMemberList::DecodeFramed` | - |
| 6 | `0x141576990` | `CNMSessionMemberList::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMSessionMemberList@@6B@`

## CNMSetAuthClosedCallbackFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f40bc0` · source `src/ms2/placeholder/nmobjects.h:4314` · status partial

RTTI `CNMSetAuthClosedCallbackFunc` · TD `0x143a90588` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMSetAuthClosedCallbackFunc` | - | `virtual`<br>`~CNMSetAuthClosedCallbackFunc(`<br>`) = default` |

### Vftable `0x142f40bc0` · subobject +0x0 · 9 slots

COL `0x1432a8a38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8d50` | `NMScalarDelete_1415f8d50` | - |
| 1 | `0x1415a7480` | `CNMSetAuthClosedCallbackFunc::Encode` | - |
| 2 | `0x1415a73c0` | `CNMSetAuthClosedCallbackFunc::EncodeFramed` | - |
| 3 | `0x1415a7420` | `CNMSetAuthClosedCallbackFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x1415a75e0` | `CNMSetAuthClosedCallbackFunc::Decode` | - |
| 5 | `0x1415a74f0` | `CNMSetAuthClosedCallbackFunc::DecodeFramed` | - |
| 6 | `0x1415a7580` | `CNMSetAuthClosedCallbackFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb150` | `CNMSetAuthClosedCallbackFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSetAuthClosedCallbackFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:945`

## CNMSetCodePageFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d878` · source `src/ms2/placeholder/nmobjects.h:4333` · status partial

RTTI `CNMSetCodePageFunc` · TD `0x143a8ee30` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMSetCodePageFunc` | - | `virtual ~CNMSetCodePageFunc(`<br>`) = default` |

### Vftable `0x142f3d878` · subobject +0x0 · 9 slots

COL `0x1432a48e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8d90` | `NMScalarDelete_1415f8d90` | - |
| 1 | `0x141584b30` | `CNMSetCodePageFunc::Encode` | - |
| 2 | `0x141584a70` | `CNMSetCodePageFunc::EncodeFramed` | - |
| 3 | `0x141584ad0` | `CNMSetCodePageFunc::EncodeDispatch` | - |
| 4 | `0x141584c90` | `CNMSetCodePageFunc::Decode` | - |
| 5 | `0x141584ba0` | `CNMSetCodePageFunc::DecodeFramed` | - |
| 6 | `0x141584c30` | `CNMSetCodePageFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb160` | `CNMSetCodePageFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSetCodePageFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:949`

## CNMSetConnConfigFunc

**class** · size 0x98 (pin) · bases `CNMFunc` (source) · vftable `0x142f3cf80` · source `src/ms2/placeholder/nmobjects.h:4353` · status partial

RTTI `CNMSetConnConfigFunc` · TD `0x143a8ea40` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMSetConnConfigFunc` | - | `virtual`<br>`~CNMSetConnConfigFunc()`<br>`= default` |

### Vftable `0x142f3cf80` · subobject +0x0 · 9 slots

COL `0x1432a3d30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8dd0` | `NMScalarDelete_1415f8dd0` | - |
| 1 | `0x14157f1a0` | `CNMSetConnConfigFunc::Encode` | - |
| 2 | `0x14157f0e0` | `CNMSetConnConfigFunc::EncodeFramed` | - |
| 3 | `0x14157f140` | `CNMSetConnConfigFunc::EncodeDispatch` | - |
| 4 | `0x14157f310` | `CNMSetConnConfigFunc::Decode` | - |
| 5 | `0x14157f220` | `CNMSetConnConfigFunc::DecodeFramed` | - |
| 6 | `0x14157f2b0` | `CNMSetConnConfigFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb170` | `CNMSetConnConfigFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSetConnConfigFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:953`

## CNMSetCountFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d540` · source `src/ms2/placeholder/nmobjects.h:4372` · status partial

RTTI `CNMSetCountFunc` · TD `0x143a8ecd0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMSetCountFunc` | - | `virtual ~CNMSetCountFunc() =`<br>`default` |

### Vftable `0x142f3d540` · subobject +0x0 · 9 slots

COL `0x1432a44a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8e10` | `NMScalarDelete_1415f8e10` | - |
| 1 | `0x141582e90` | `CNMSetCountFunc::Encode` | - |
| 2 | `0x141582dd0` | `CNMSetCountFunc::EncodeFramed` | - |
| 3 | `0x141582e30` | `CNMSetCountFunc::EncodeDispatch` | - |
| 4 | `0x141583000` | `CNMSetCountFunc::Decode` | - |
| 5 | `0x141582f10` | `CNMSetCountFunc::DecodeFramed` | - |
| 6 | `0x141582fa0` | `CNMSetCountFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb180` | `CNMSetCountFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSetCountFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:957`

## CNMSetLocaleFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d810` · source `src/ms2/placeholder/nmobjects.h:4393` · status partial

RTTI `CNMSetLocaleFunc` · TD `0x143a8ee08` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMSetLocaleFunc` | - | `virtual ~CNMSetLocaleFunc()`<br>`= default` |

### Vftable `0x142f3d810` · subobject +0x0 · 9 slots

COL `0x1432a4858` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8e50` | `NMScalarDelete_1415f8e50` | - |
| 1 | `0x1415847c0` | `CNMSetLocaleFunc::Encode` | - |
| 2 | `0x141584700` | `CNMSetLocaleFunc::EncodeFramed` | - |
| 3 | `0x141584760` | `CNMSetLocaleFunc::EncodeDispatch` | - |
| 4 | `0x141584930` | `CNMSetLocaleFunc::Decode` | - |
| 5 | `0x141584840` | `CNMSetLocaleFunc::DecodeFramed` | - |
| 6 | `0x1415848d0` | `CNMSetLocaleFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb190` | `CNMSetLocaleFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSetLocaleFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:961`

## CNMSetServerInfoFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ea88` · source `src/ms2/placeholder/nmfunc.h:1291` · status partial

RTTI `CNMSetServerInfoFunc` · TD `0x143a8f678` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::vector<RequestInfo>` | `m_requests` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSetServerInfoFunc` | - | `virtual`<br>`~CNMSetServerInfoFunc()`<br>`= default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3ea88` · subobject +0x0 · 9 slots

COL `0x1432a5fb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8e90` | `NMScalarDelete_1415f8e90` | - |
| 1 | `0x141590c90` | `CNMSetServerInfoFunc::Encode` | - |
| 2 | `0x141590bd0` | `CNMSetServerInfoFunc::EncodeFramed` | - |
| 3 | `0x141590c30` | `CNMSetServerInfoFunc::EncodeDispatch` | - |
| 4 | `0x141590fd0` | `CNMSetServerInfoFunc::Decode` | - |
| 5 | `0x141590ee0` | `CNMSetServerInfoFunc::DecodeFramed` | - |
| 6 | `0x141590f70` | `CNMSetServerInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb1a0` | `CNMSetServerInfoFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMSetServerInfoFunc@@6B@`

*Nested types:* `ServerAddress`, `RequestInfo`

## CNMSetSessionValueFunc

**class** · size 0x158 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f0b0` · source `src/ms2/placeholder/nmfunc.h:1071` · status partial

RTTI `CNMSetSessionValueFunc` · TD `0x143a8f930` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_szName[0x20]` |  |
| +0x50 | `char` | `m_szValue[0x100]` |  |
| - | `int` | `m_n150` |  |
| - | `int` | `m_n154` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSetSessionValueFunc` | - | `virtual`<br>`~CNMSetSessionValueFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3f0b0` · subobject +0x0 · 9 slots

COL `0x1432a67b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8ed0` | `NMScalarDelete_1415f8ed0` | - |
| 1 | `0x1415950e0` | `CNMSetSessionValueFunc::Encode` | - |
| 2 | `0x141595020` | `CNMSetSessionValueFunc::EncodeFramed` | - |
| 3 | `0x141595080` | `CNMSetSessionValueFunc::EncodeDispatch` | - |
| 4 | `0x141595280` | `CNMSetSessionValueFunc::Decode` | - |
| 5 | `0x141595190` | `CNMSetSessionValueFunc::DecodeFramed` | - |
| 6 | `0x141595220` | `CNMSetSessionValueFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb1b0` | `CNMSetSessionValueFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMSetSessionValueFunc@@6B@`

## CNMSetStatInfoFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d7a8` · source `src/ms2/placeholder/nmobjects.h:4413` · status partial

RTTI `CNMSetStatInfoFunc` · TD `0x143a8edd8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSetStatInfoFunc` | - | `virtual ~CNMSetStatInfoFunc(`<br>`) = default` |

### Vftable `0x142f3d7a8` · subobject +0x0 · 9 slots

COL `0x1432a47d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8f10` | `NMScalarDelete_1415f8f10` | - |
| 1 | `0x1415843c0` | `CNMSetStatInfoFunc::Encode` | - |
| 2 | `0x141584300` | `CNMSetStatInfoFunc::EncodeFramed` | - |
| 3 | `0x141584360` | `CNMSetStatInfoFunc::EncodeDispatch` | - |
| 4 | `0x141584560` | `CNMSetStatInfoFunc::Decode` | - |
| 5 | `0x141584470` | `CNMSetStatInfoFunc::DecodeFramed` | - |
| 6 | `0x141584500` | `CNMSetStatInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb1c0` | `CNMSetStatInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMSetStatInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:965`

## CNMSimpleStreamDecoder

**class** · size 0x20 (pin) · vftable `0x142f3bc38` · source `src/ms2/placeholder/nmstream.h:6` · status partial

RTTI `CNMSimpleStreamDecoder` · TD `0x143a8dfd0` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CNMStream*` | `m_pStream` |  |
| +0x10 | `wchar_t*` | `m_pWide` |  |
| +0x18 | `char*` | `m_pAnsi` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `ReadCount` | - | `virtual unsigned int`<br>`ReadCount()` |
| 1 | own | `ReadU8` | - | `virtual unsigned char ReadU8(`<br>`)` |
| 2 | own | `ReadU16` | - | `virtual unsigned short`<br>`ReadU16()` |
| 3 | own | `ReadU32` | - | `virtual unsigned int ReadU32(`<br>`)` |
| 4 | own | `ReadU64` | - | `virtual unsigned long long`<br>`ReadU64()` |
| 5 | own | `ReadWStringBuf` | - | `virtual wchar_t*`<br>`ReadWStringBuf(wchar_t*`<br>`pBuffer, unsigned int`<br>`capacity)` |
| 6 | own | `ReadWString` | - | `virtual wchar_t* ReadWString(`<br>`)` |
| 7 | own | `ReadStringBuf` | - | `virtual char* ReadStringBuf(`<br>`char* pBuffer, int capacity)` |
| 8 | own | `ReadString` | - | `virtual char* ReadString()` |
| 9 | own | `ReadStringBufAlias` | - | `virtual void`<br>`ReadStringBufAlias(char*`<br>`pBuffer, int capacity)` |
| 10 | own | `ReadStringAlias` | - | `virtual void ReadStringAlias(`<br>`)` |
| 11 | own | `ReadBytes` | - | `virtual unsigned int`<br>`ReadBytes(unsigned char*`<br>`pBuffer, unsigned int count)` |
| 12 | own | `ReadU64Alias` | - | `virtual unsigned long long`<br>`ReadU64Alias()` |

### Vftable `0x142f3bc38` · subobject +0x0 · 13 slots

COL `0x1432a1e28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14156b130` | `CNMSimpleStreamDecoder::ReadCount` | yes |
| 1 | `0x14156b370` | `CNMSimpleStreamDecoder::ReadU8` | yes |
| 2 | `0x14156b410` | `CNMSimpleStreamDecoder::ReadU16` | yes |
| 3 | `0x14156b4b0` | `CNMSimpleStreamDecoder::ReadU32` | yes |
| 4 | `0x14156b550` | `CNMSimpleStreamDecoder::ReadU64` | yes |
| 5 | `0x14156b760` | `CNMSimpleStreamDecoder::ReadWStringBuf` | yes |
| 6 | `0x14156b5f0` | `CNMSimpleStreamDecoder::ReadWString` | yes |
| 7 | `0x14156ba00` | `CNMSimpleStreamDecoder::ReadStringBuf` | yes |
| 8 | `0x14156b8e0` | `CNMSimpleStreamDecoder::ReadString` | yes |
| 9 | `0x14156bb20` | `CNMSimpleStreamDecoder::ReadStringBufAlias` | yes |
| 10 | `0x14156baf0` | `CNMSimpleStreamDecoder::ReadStringAlias` | yes |
| 11 | `0x14156bb60` | `CNMSimpleStreamDecoder::ReadBytes` | yes |
| 12 | `0x14156bc80` | `CNMSimpleStreamDecoder::ReadU64Alias` | yes |

Vftable symbol(s): `??_7CNMSimpleStreamDecoder@@6B@`

## CNMSpecialEvent

**class** · size 0x130 (pin) · bases `CNMEvent` (source) · vftable `0x142f41898` · source `src/ms2/placeholder/nmobjects.h:4437` · status partial

RTTI `CNMSpecialEvent` · TD `0x143a90b40` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `char` | `m_2c[0x104]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMSpecialEvent` | - | `virtual ~CNMSpecialEvent() =`<br>`default` |

### Vftable `0x142f41898` · subobject +0x0 · 12 slots

COL `0x1432a9a20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8f50` | `NMScalarDelete_1415f8f50` | - |
| 1 | `0x1415b2c40` | `CNMSpecialEvent::Encode` | - |
| 2 | `0x1415b2b80` | `CNMSpecialEvent::EncodeFramed` | - |
| 3 | `0x1415b2be0` | `CNMSpecialEvent::EncodeDispatch` | - |
| 4 | `0x1415b2da0` | `CNMSpecialEvent::Decode` | - |
| 5 | `0x1415b2cb0` | `CNMSpecialEvent::DecodeFramed` | - |
| 6 | `0x1415b2d40` | `CNMSpecialEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb1d0` | `CNMSpecialEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMSpecialEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1076`

## CNMStartStandAloneMsgFunc

**class** · size 0x430 (pin) · bases `CNMFunc` (source) · vftable `0x142f3cea8` · source `src/ms2/placeholder/nmobjects.h:4457` · status partial

RTTI `CNMStartStandAloneMsgFunc` · TD `0x143a8e9e0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMStartStandAloneMsgFunc` | - | `virtual`<br>`~CNMStartStandAloneMsgFunc(`<br>`) = default` |

### Vftable `0x142f3cea8` · subobject +0x0 · 9 slots

COL `0x1432a3c20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8f90` | `NMScalarDelete_1415f8f90` | - |
| 1 | `0x14157eb00` | `CNMStartStandAloneMsgFunc::Encode` | - |
| 2 | `0x14157ea40` | `CNMStartStandAloneMsgFunc::EncodeFramed` | - |
| 3 | `0x14157eaa0` | `CNMStartStandAloneMsgFunc::EncodeDispatch` | - |
| 4 | `0x14157ec60` | `CNMStartStandAloneMsgFunc::Decode` | - |
| 5 | `0x14157eb70` | `CNMStartStandAloneMsgFunc::DecodeFramed` | - |
| 6 | `0x14157ec00` | `CNMStartStandAloneMsgFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb1e0` | `CNMStartStandAloneMsgFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMStartStandAloneMsgFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:969`

## CNMStr

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/nmfunc.h:68` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char*` | `m_p` |  |

## CNMTPATokenLoginFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f40b58` · source `src/ms2/placeholder/nmobjects.h:4476` · status partial

RTTI `CNMTPATokenLoginFunc` · TD `0x143a90558` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned char` | `m_30[0x8]` |  |
| +0x38 | `CNMStr<0x40>` | `m_38` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMTPATokenLoginFunc` | - | `virtual`<br>`~CNMTPATokenLoginFunc()` |

### Vftable `0x142f40b58` · subobject +0x0 · 9 slots

COL `0x1432a89b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f8fd0` | `NMScalarDelete_1415f8fd0` | - |
| 1 | `0x1415a7070` | `CNMTPATokenLoginFunc::Encode` | - |
| 2 | `0x1415a6fb0` | `CNMTPATokenLoginFunc::EncodeFramed` | - |
| 3 | `0x1415a7010` | `CNMTPATokenLoginFunc::EncodeDispatch` | - |
| 4 | `0x1415a7200` | `CNMTPATokenLoginFunc::Decode` | - |
| 5 | `0x1415a7110` | `CNMTPATokenLoginFunc::DecodeFramed` | - |
| 6 | `0x1415a71a0` | `CNMTPATokenLoginFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb1f0` | `CNMTPATokenLoginFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMTPATokenLoginFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:973`

## CNMUploadFileFunc

**class** · size 0xa38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ed58` · source `src/ms2/placeholder/nmfunc.h:1129` · status partial

RTTI `CNMUploadFileFunc` · TD `0x143a8f7c0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_szUrl[0x400]` |  |
| - | `char` | `m_sz430[0x100]` |  |
| - | `char` | `m_sz530[0x100]` |  |
| - | `int` | `m_n630` |  |
| +0x634 | `char` | `m_szResult[0x404]` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMUploadFileFunc` | - | `virtual ~CNMUploadFileFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3ed58` · subobject +0x0 · 9 slots

COL `0x1432a6370` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9010` | `NMScalarDelete_1415f9010` | - |
| 1 | `0x141593070` | `CNMUploadFileFunc::Encode` | - |
| 2 | `0x141592fb0` | `CNMUploadFileFunc::EncodeFramed` | - |
| 3 | `0x141593010` | `CNMUploadFileFunc::EncodeDispatch` | - |
| 4 | `0x141593230` | `CNMUploadFileFunc::Decode` | - |
| 5 | `0x141593140` | `CNMUploadFileFunc::DecodeFramed` | - |
| 6 | `0x1415931d0` | `CNMUploadFileFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb200` | `CNMUploadFileFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMUploadFileFunc@@6B@`

## CNMUserInfoEvent

**class** · size 0x1d0 (pin) · bases `CNMEvent` (source) · vftable `0x142f41ca0` · source `src/ms2/placeholder/nmobjects.h:4498` · status partial

RTTI `CNMUserInfoEvent` · TD `0x143a90cb8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CNMRealUserInfo` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMUserInfoEvent` | - | `virtual ~CNMUserInfoEvent()`<br>`= default` |

### Vftable `0x142f41ca0` · subobject +0x0 · 12 slots

COL `0x1432a9e60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9050` | `NMScalarDelete_1415f9050` | - |
| 1 | `0x1415b4b80` | `CNMUserInfoEvent::Encode` | - |
| 2 | `0x1415b4ac0` | `CNMUserInfoEvent::EncodeFramed` | - |
| 3 | `0x1415b4b20` | `CNMUserInfoEvent::EncodeDispatch` | - |
| 4 | `0x1415b4ce0` | `CNMUserInfoEvent::Decode` | - |
| 5 | `0x1415b4bf0` | `CNMUserInfoEvent::DecodeFramed` | - |
| 6 | `0x1415b4c80` | `CNMUserInfoEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb210` | `CNMUserInfoEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMUserInfoEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1080`

## CNMVirtualFriendInfo

**class** · size 0x4c0 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3be80` · source `src/ms2/placeholder/nmfunc.h:281` · status partial

RTTI `CNMVirtualFriendInfo` · TD `0x143a8e0d8` · 1 RTTI vftables, 8 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned long long` | `m_10` |  |
| - | `int m_18, m_1c, m_20,` | `m_24` |  |
| - | `char` | `m_28[0x40]` |  |
| - | `char` | `m_68[0x40]` |  |
| - | `char` | `m_a8[0x3e8]` |  |
| - | `char` | `m_490[0x20]` |  |
| - | `int m_4b0, m_4b4, m_4b8,` | `m_4bc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMVirtualFriendInfo` | - | `virtual`<br>`~CNMVirtualFriendInfo()`<br>`= default` |

### Vftable `0x142f3be80` · subobject +0x0 · 8 slots

COL `0x1432a2130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9090` | `NMScalarDelete_1415f9090` | - |
| 1 | `0x14156dc30` | `CNMVirtualFriendInfo::Encode` | - |
| 2 | `0x14156db70` | `CNMVirtualFriendInfo::EncodeFramed` | - |
| 3 | `0x14156dbd0` | `CNMVirtualFriendInfo::EncodeDispatch` | - |
| 4 | `0x14156de50` | `CNMVirtualFriendInfo::Decode` | - |
| 5 | `0x14156dd60` | `CNMVirtualFriendInfo::DecodeFramed` | - |
| 6 | `0x14156ddf0` | `CNMVirtualFriendInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMVirtualFriendInfo@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415eef30.cpp:31`

## CNMVirtualFriendInfoChangedEvent

**class** · size 0x4f0 (pin) · bases `CNMEvent` (source) · vftable `0x142f421d8` · source `src/ms2/placeholder/nmobjects.h:4517` · status partial

RTTI `CNMVirtualFriendInfoChangedEvent` · TD `0x143a90eb0` · 1 RTTI vftables, 12 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_28` |  |
| - | `CNMVirtualFriendInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMVirtualFriendInfoChangedEvent` | - | `virtual`<br>`~CNMVirtualFriendInfoChangedEvent(`<br>`) = default` |

### Vftable `0x142f421d8` · subobject +0x0 · 12 slots

COL `0x1432aa3b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f90d0` | `NMScalarDelete_1415f90d0` | - |
| 1 | `0x1415b6f80` | `CNMVirtualFriendInfoChangedEvent::Encode` | - |
| 2 | `0x1415b6ec0` | `CNMVirtualFriendInfoChangedEvent::`<br>`EncodeFramed` | - |
| 3 | `0x1415b6f20` | `CNMVirtualFriendInfoChangedEvent::`<br>`EncodeDispatch` | - |
| 4 | `0x1415b70f0` | `CNMVirtualFriendInfoChangedEvent::Decode` | - |
| 5 | `0x1415b7000` | `CNMVirtualFriendInfoChangedEvent::`<br>`DecodeFramed` | - |
| 6 | `0x1415b7090` | `CNMVirtualFriendInfoChangedEvent::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb220` | `CNMVirtualFriendInfoChangedEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMVirtualFriendInfoChangedEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415eef30.cpp:80`, `src/ms2/unnamed/unit_1415f9410.cpp:1084`

## CNMWriteToWiselogFunc

**class** · size 0x430 (pin) · bases `CNMFunc` (source) · vftable `0x142f3eaf0` · source `src/ms2/placeholder/nmfunc.h:1331` · status partial

RTTI `CNMWriteToWiselogFunc` · TD `0x143a8f6a8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_text[0x400]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMWriteToWiselogFunc` | - | `virtual`<br>`~CNMWriteToWiselogFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3eaf0` · subobject +0x0 · 9 slots

COL `0x1432a6040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f92d0` | `NMScalarDelete_1415f92d0` | - |
| 1 | `0x1415913b0` | `CNMWriteToWiselogFunc::Encode` | - |
| 2 | `0x1415912f0` | `CNMWriteToWiselogFunc::EncodeFramed` | - |
| 3 | `0x141591350` | `CNMWriteToWiselogFunc::EncodeDispatch` | - |
| 4 | `0x141591510` | `CNMWriteToWiselogFunc::Decode` | - |
| 5 | `0x141591420` | `CNMWriteToWiselogFunc::DecodeFramed` | - |
| 6 | `0x1415914b0` | `CNMWriteToWiselogFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb280` | `CNMWriteToWiselogFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMWriteToWiselogFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415eef30.cpp:73`

## CNMWSGetAssocSerialKeyFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f405f8` · source `src/ms2/placeholder/nmobjects.h:2322` · status partial

RTTI `CNMWSGetAssocSerialKeyFunc` · TD `0x143a902e0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMWSGetAssocSerialKeyFunc` | - | `virtual`<br>`~CNMWSGetAssocSerialKeyFunc(`<br>`) = default` |

### Vftable `0x142f405f8` · subobject +0x0 · 9 slots

COL `0x1432a82c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f9190` | `NMScalarDelete_1415f9190` | - |
| 1 | `0x1415a3530` | `CNMWSGetAssocSerialKeyFunc::Encode` | - |
| 2 | `0x1415a3470` | `CNMWSGetAssocSerialKeyFunc::EncodeFramed` | - |
| 3 | `0x1415a34d0` | `CNMWSGetAssocSerialKeyFunc::EncodeDispatch` | - |
| 4 | `0x1415a3690` | `CNMWSGetAssocSerialKeyFunc::Decode` | - |
| 5 | `0x1415a35a0` | `CNMWSGetAssocSerialKeyFunc::DecodeFramed` | - |
| 6 | `0x1415a3630` | `CNMWSGetAssocSerialKeyFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb240` | `CNMWSGetAssocSerialKeyFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMWSGetAssocSerialKeyFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415eef30.cpp:49`, `src/ms2/unnamed/unit_1415f9410.cpp:981`

## CNMWSSendWBMessageFunc

**class** · size 0x8038 (pin) · bases `CNMFunc` (source) · vftable `0x142f40590` · source `src/ms2/placeholder/nmobjects.h:2301` · status partial

RTTI `CNMWSSendWBMessageFunc` · TD `0x143a902b0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_30` |  |
| - | `unsigned int` | `m_34` |  |
| - | `unsigned char` | `m_38[0x8000]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMWSSendWBMessageFunc` | - | `virtual`<br>`~CNMWSSendWBMessageFunc(`<br>`) = default` |

### Vftable `0x142f40590` · subobject +0x0 · 9 slots

COL `0x1432a8240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f91d0` | `NMScalarDelete_1415f91d0` | - |
| 1 | `0x1415a31a0` | `CNMWSSendWBMessageFunc::Encode` | - |
| 2 | `0x1415a30e0` | `CNMWSSendWBMessageFunc::EncodeFramed` | - |
| 3 | `0x1415a3140` | `CNMWSSendWBMessageFunc::EncodeDispatch` | - |
| 4 | `0x1415a3310` | `CNMWSSendWBMessageFunc::Decode` | - |
| 5 | `0x1415a3220` | `CNMWSSendWBMessageFunc::DecodeFramed` | - |
| 6 | `0x1415a32b0` | `CNMWSSendWBMessageFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fb250` | `CNMWSSendWBMessageFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMWSSendWBMessageFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415eef30.cpp:55`, `src/ms2/unnamed/unit_1415f9410.cpp:985`

## CNpc

**class** · size 0xf40 (pin) · bases `PCBase` (source) · vftable `0x142ea8b58` (base subobject) · source `src/ms2/placeholder/cnpc.h:60` · status partial

RTTI `CNpc` · TD `0x143a6cd40` · 2 RTTI vftables, 135 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // cnpc.h - shared declaration of CNpc (efd RTTI "CNpc", class id 0x06200028; derives PCBase; 0xf40 bytes): the client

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
| +0xd40 | `efd::Point3` | `m_posD40` | (copied from the ZERO<br>constant 0x143b01a60) |
| +0xd50 | `MS2Ptr<NpcDataCli>` | `m_spNpcData` | the npc table row |
| +0xd60 | `NxActor*` | `m_pD60` | = 0 the dead body's PhysX<br>actor |
| +0xd68 | `NxActor*` | `m_pD68` | = 0 the body's PhysX actor |
| +0xd70 | `MS2Ptr<SkillLevelData>` | `m_spSkillRow` |  |
| +0xd80 | `int` | `m_nD80` | = 3 |
| +0xd84 | `unsigned short` | `m_nD84` | = 4 |
| +0xd88 | `efd::Matrix3` | `m_unkD88` | (identity) |
| +0xdac | `int` | `m_nDAC` | = 0 |
| +0xdb0 | `Unk_NpcBeam` | `m_unkDB0` |  |
| +0xde0 | `int` | `m_nDE0` |  |
| +0xde4 | `int` | `m_nDE4` |  |
| +0xde8 | `unsigned short` | `m_nDE8` |  |
| - | `unsigned short` | `m_padDEA` |  |
| - | `int` | `m_padDEC` |  |
| +0xdf0 | `Unk_QmNpcQuestState` | `m_questState` | the quest icon state<br>(FUN_141093c80) |
| +0xe10 | `int` | `m_nE10` |  |
| +0xe14 | `int` | `m_nE14` |  |
| +0xe18 | `CNpcVibrate` | `m_vibrate` |  |
| +0xe40 | `char` | `m_cE40` |  |
| +0xe48 | `__int64` | `m_nE48` |  |
| +0xe50 | `char` | `m_cE50` |  |
| +0xe54 | `unsigned` | `m_nE54` | effect handle (released by<br>the dtor) |
| +0xe58 | `int` | `m_nE58` |  |
| +0xe60 | `__int64` | `m_nE60` |  |
| +0xe68 | `ATL::CAtlArray<MS2Ptr<`<br>`CBoxCollision> >` | `m_arrE68` |  |
| +0xe88 | `ATL::CAtlArray<MS2Ptr<`<br>`CBoxCollision> >` | `m_arrE88` |  |
| +0xea8 | `int` | `m_nEA8` |  |
| +0xeac | `char` | `m_cEAC` |  |
| +0xeb0 | `int` | `m_nEB0` | = 1 |
| +0xeb4 | `int` | `m_nEB4` |  |
| +0xeb8 | `int` | `m_nEB8` |  |
| +0xebc | `int` | `m_nOwnerId` | object id of the owner<br>actor (0: none) |
| +0xec0 | `int` | `m_nEC0` |  |
| +0xec4 | `int` | `m_nEC4` | effect handle<br>(FUN_141095140) |
| +0xec8 | `CString` | `m_strEC8` |  |
| +0xed0 | `CString` | `m_strED0` |  |
| +0xed8 | `CString` | `m_strED8` |  |
| +0xee0 | `__int64` | `m_nEE0` |  |
| +0xee8 | `Timer` | `m_timerEE8` |  |
| +0xf20 | `int` | `m_nF20` |  |
| +0xf28 | `MS2Ptr<`<br>`CRandomTargetEffect>` | `m_spF28` |  |
| +0xf38 | `bool` | `m_cF38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNpc` | `0x14108ef30` | `virtual ~CNpc()` |
| 10 | own | `vfunc_10` | `0x14108f0a0` | `virtual int vfunc_10() override` |
| 12 | own | `vfunc_12` | `0x14108f710` | `virtual void vfunc_12() override` |
| 14 | own | `vfunc_14` | `0x14108fb00` | `virtual void vfunc_14() override` |
| 27 | own | `vfunc_27` | `0x14108fc70` | `virtual void vfunc_27(ATL::`<br>`CAtlArray<Unk_GoAnchorPtr>&`<br>`kArr) override` |
| 28 | own | `vfunc_28` | `0x14108fcb0` | `virtual void vfunc_28(void* p)`<br>`override` |
| 32 | own | `vfunc_32` | `0x141090cd0` | `virtual void vfunc_32(bool b)`<br>`override` |
| 33 | own | `vfunc_33` | `0x141097c40` | `virtual void vfunc_33(void* a,`<br>`void* b) override` |
| 34 | own | `vfunc_34` | `0x141098390` | `virtual void vfunc_34(void* p)`<br>`override` |
| 35 | own | `vfunc_35` | `0x141098940` | `virtual void vfunc_35(void* p)`<br>`override` |
| 43 | own | `vfunc_43` | `0x1410945c0` | `virtual void vfunc_43(float f)`<br>`override` |
| 45 | own | `vfunc_45` | `0x14108fbb0` | `virtual void vfunc_45(float f)`<br>`override` |
| 46 | own | `vfunc_46` | `0x14108fbe0` | `virtual float vfunc_46(const`<br>`efd::Point3& kPos) override` |
| 47 | own | `vfunc_47` | `0x14108fc10` | `virtual void vfunc_47(bool b)`<br>`override` |
| 49 | own | `vfunc_49` | `0x1410965d0` | `virtual void vfunc_49() override` |
| 50 | own | `vfunc_50` | `0x141095bd0` | `virtual void vfunc_50() override` |
| 51 | own | `vfunc_51` | `0x141096340` | `virtual void vfunc_51(efd::`<br>`Point3* pOffset) override` |
| 53 | own | `vfunc_53` | `0x1410952f0` | `virtual void vfunc_53(float f)`<br>`override` |
| 58 | own | `vfunc_58` | `0x14108fcf0` | `virtual int vfunc_58() override` |
| 64 | own | `vfunc_64` | `0x14108fd90` | `virtual int vfunc_64() override` |
| 66 | own | `vfunc_66` | `0x1410935b0` | `virtual void vfunc_66(int n)`<br>`override` |
| 68 | own | `vfunc_68` | `0x141092d20` | `virtual bool vfunc_68(void* a,`<br>`double t, int b, unsigned c, int`<br>`d) override` |
| 69 | own | `vfunc_69` | `0x141094640` | `virtual int vfunc_69() override` |
| 70 | own | `vfunc_70` | `0x14108fd60` | `virtual Unk_PCBaseFxLib*`<br>`vfunc_70() override` |
| 77 | own | `vfunc_77` | `0x141090bd0` | `virtual CStringW vfunc_77()`<br>`override` |
| 78 | own | `vfunc_78` | `0x14108fdc0` | `virtual unsigned short vfunc_78(`<br>`) override` |
| 79 | own | `vfunc_79` | `0x14108fe10` | `virtual unsigned short vfunc_79(`<br>`) override` |
| 80 | own | `vfunc_80` | `0x14108fe90` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a58> vfunc_80()`<br>`override` |
| 82 | own | `vfunc_82` | `0x141090030` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a78> vfunc_82()`<br>`override` |
| 83 | own | `vfunc_83` | `0x1410903b0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a88> vfunc_83()`<br>`override` |
| 84 | own | `vfunc_84` | `0x1410902f0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a98> vfunc_84()`<br>`override` |
| 85 | own | `vfunc_85` | `0x1410904c0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_aa8> vfunc_85()`<br>`override` |
| 90 | own | `vfunc_90` | `0x1410909a0` | `virtual void vfunc_90(void* p)`<br>`override` |
| 98 | own | `vfunc_98` | `0x141090950` | `virtual float vfunc_98(float f)`<br>`override` |
| 111 | own | `vfunc_111` | `0x141090620` | `virtual void vfunc_111(void* p,`<br>`int a, int b, efd::Point3 kPos)`<br>`override` |
| 112 | own | `vfunc_112` | `0x141090740` | `virtual void vfunc_112(void* p,`<br>`int n) override` |
| 113 | own | `vfunc_113` | `0x141090820` | `virtual void vfunc_113(void* p)`<br>`override` |
| 115 | own | `vfunc_115` | `0x141090850` | `virtual float vfunc_115(float a,`<br>`float b, float c, float d, int`<br>`nFlag, int* pOut) override` |
| 116 | own | `vfunc_116` | `0x141090ba0` | `virtual int vfunc_116() override` |
| 123 | own | `vfunc_123` | `0x1410905c0` | `virtual const char* vfunc_123(`<br>`int n) override` |
| 124 | own | `vfunc_124` | `0x141090d60` | `virtual int vfunc_124(int`<br>`nNpcId)` |
| 125 | own | `vfunc_125` | `0x141091210` | `virtual void vfunc_125(int n)` |
| 126 | own | `vfunc_126` | `0x1410916a0` | `virtual void vfunc_126(int a,`<br>`int b)` |
| 127 | own | `vfunc_127` | `0x141091740` | `virtual int vfunc_127()` |
| 128 | own | `vfunc_128` | `0x141091760` | `virtual int vfunc_128()` |

### Vftable `0x142ea8b58` · subobject +0x0 · 129 slots

COL `0x143287850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x14109ad70` | `CNpc::TypeCast` | - |
| 5 | `0x14109ad20` | `CNpc::TypeCast` | - |
| 6 | `0x14109a6e0` | `CNpc::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14109a400` | `CNpc::~CNpc` | yes |
| 9 | `0x14166b470` | `PCBase::vfunc_9` | yes |
| 10 | `0x14108f0a0` | `CNpc::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x14108f710` | `CNpc::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14108fb00` | `CNpc::vfunc_14` | yes |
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
| 27 | `0x14108fc70` | `CNpc::vfunc_27` | yes |
| 28 | `0x14108fcb0` | `CNpc::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x141090cd0` | `CNpc::vfunc_32` | yes |
| 33 | `0x141097c40` | `CNpc::vfunc_33` | yes |
| 34 | `0x141098390` | `CNpc::vfunc_34` | yes |
| 35 | `0x141098940` | `CNpc::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x1410945c0` | `CNpc::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x14108fbb0` | `CNpc::vfunc_45` | yes |
| 46 | `0x14108fbe0` | `CNpc::vfunc_46` | yes |
| 47 | `0x14108fc10` | `CNpc::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x1410965d0` | `CNpc::vfunc_49` | yes |
| 50 | `0x141095bd0` | `CNpc::vfunc_50` | yes |
| 51 | `0x141096340` | `CNpc::vfunc_51` | yes |
| 52 | `0x14166c640` | `PCBase::vfunc_52` | yes |
| 53 | `0x1410952f0` | `CNpc::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x14166c7d0` | `PCBase::vfunc_57` | yes |
| 58 | `0x14108fcf0` | `CNpc::vfunc_58` | yes |
| 59 | `0x14166c800` | `PCBase::vfunc_59` | yes |
| 60 | `0x14166c9b0` | `PCBase::vfunc_60` | yes |
| 61 | `0x14166ca00` | `PCBase::vfunc_61` | yes |
| 62 | `0x14166ca10` | `PCBase::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x14108fd90` | `CNpc::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x1410935b0` | `CNpc::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x141092d20` | `CNpc::vfunc_68` | yes |
| 69 | `0x141094640` | `CNpc::vfunc_69` | yes |
| 70 | `0x14108fd60` | `CNpc::vfunc_70` | yes |
| 71 | `0x14166fa30` | `PCBase::vfunc_71` | yes |
| 72 | `0x14166fa60` | `PCBase::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x14166fbf0` | `PCBase::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x141090bd0` | `CNpc::vfunc_77` | yes |
| 78 | `0x14108fdc0` | `CNpc::vfunc_78` | yes |
| 79 | `0x14108fe10` | `CNpc::vfunc_79` | yes |
| 80 | `0x14108fe90` | `CNpc::vfunc_80` | yes |
| 81 | `0x14166fe20` | `PCBase::vfunc_81` | yes |
| 82 | `0x141090030` | `CNpc::vfunc_82` | yes |
| 83 | `0x1410903b0` | `CNpc::vfunc_83` | yes |
| 84 | `0x1410902f0` | `CNpc::vfunc_84` | yes |
| 85 | `0x1410904c0` | `CNpc::vfunc_85` | yes |
| 86 | `0x14166ff60` | `PCBase::vfunc_86` | yes |
| 87 | `0x14166ffa0` | `PCBase::vfunc_87` | yes |
| 88 | `0x14166ffe0` | `PCBase::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x1410909a0` | `CNpc::vfunc_90` | yes |
| 91 | `0x141670cd0` | `PCBase::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x141671620` | `PCBase::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x141090950` | `CNpc::vfunc_98` | yes |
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
| 111 | `0x141090620` | `CNpc::vfunc_111` | yes |
| 112 | `0x141090740` | `CNpc::vfunc_112` | yes |
| 113 | `0x141090820` | `CNpc::vfunc_113` | yes |
| 114 | `0x140a4ffb0` | `PCBase::vfunc_114` | - |
| 115 | `0x141090850` | `CNpc::vfunc_115` | yes |
| 116 | `0x141090ba0` | `CNpc::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x1416752f0` | `PCBase::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x141676b90` | `PCBase::vfunc_120` | yes |
| 121 | `0x1416773f0` | `PCBase::vfunc_121` | yes |
| 122 | `0x1416781c0` | `PCBase::vfunc_122` | yes |
| 123 | `0x1410905c0` | `CNpc::vfunc_123` | yes |
| 124 | `0x141090d60` | `CNpc::vfunc_124` | yes |
| 125 | `0x141091210` | `CNpc::vfunc_125` | yes |
| 126 | `0x1410916a0` | `CNpc::vfunc_126` | yes |
| 127 | `0x141091740` | `CNpc::vfunc_127` | yes |
| 128 | `0x141091760` | `CNpc::vfunc_128` | yes |

### Vftable `0x142ea8f68` · subobject +0x8 · 6 slots

COL `0x143287878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14109a3f0` | `CNpc::~CNpc` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7CNpc@@6BIBase@efd@@@`, `??_7CNpc@@6BCallbackObject@NiActorManager@@@`

*Other unit-local views:* `src/ms2/client/ms2/magicdata.cpp:809`, `src/ms2/client/ms2/scenestategame.cpp:3508`, `src/ms2/client/ms2/stateidle.cpp:52`, `src/ms2/unnamed/unit_1400e53e0_clonepcnpcregistrations.cpp:16`

## CNpcShopBuyPeriod

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142d7e6c8` · source `src/ms2/placeholder/cnpcshopbuyperiod.h:20` · status full

RTTI `CNpcShopBuyPeriod` · TD `0x143a61bd0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cnpcshopbuyperiod.h - PLACEHOLDER for CNpcShopBuyPeriod (RTTI .?AVCNpcShopBuyPeriod@@, CPtred-derived, 0x90 bytes:

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CMsTime` | `m_tmWindowStart` | the current buy window<br>(FUN_1406dcf10) |
| +0x28 | `CMsTime` | `m_tmWindowEnd` |  |
| +0x38 | `CMsTime` | `m_tmStart` | first buyable moment (0:<br>open) |
| +0x48 | `CMsTime` | `m_tmEnd` | last buyable moment (0:<br>open) |
| +0x58 | `ATL::CAtlArray<`<br>`Unk_DayTimeRange>` | `m_aPartTimes` | daily buy windows |
| +0x78 | `std::set<int>` | `m_setDays` | week days |
| +0x88 | `bool` | `m_bVisible` |  |

### Vftable `0x142d7e6c8` · subobject +0x0 · 1 slots

COL `0x1432454d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f1000` | `CNpcShopBuyPeriod::~CNpcShopBuyPeriod` | - |

Vftable symbol(s): `??_7CNpcShopBuyPeriod@@6B@`

## CNpcShopItemNew

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142d7e6e8` · source `src/ms2/placeholder/cnpcshopitemnew.h:15` · status full

RTTI `CNpcShopItemNew` · TD `0x143a61c20` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cnpcshopitemnew.h - PLACEHOLDER for CNpcShopItemNew (RTTI .?AVCNpcShopItemNew@@, CPtred-derived, 0x48 bytes: ctor

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nItemId` | id |
| +0x1c | `bool` | `m_bFlag` | premiumItem |
| +0x20 | `unsigned` | `m_nRarity` | grade |
| +0x28 | `CString` | `m_strName` | category |
| +0x30 | `int` | `m_nProductType` | frameType (the product's<br>"property 1") |
| +0x34 | `int` | `m_nProductKind` | (the product's "property<br>2") |
| +0x38 | `MS2SvrPtr<`<br>`CNpcShopBuyPeriod>` | `m_spPeriod` |  |

### Vftable `0x142d7e6e8` · subobject +0x0 · 1 slots

COL `0x1432455d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f10c0` | `CNpcShopItemNew::~CNpcShopItemNew` | - |

Vftable symbol(s): `??_7CNpcShopItemNew@@6B@`

## CNpcShopMeratItemBase

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d7e678` · source `src/ms2/placeholder/cnpcshopmeratitembase.h:14` · status partial

RTTI `CNpcShopMeratItemBase` · TD `0x143a61b70` · 1 RTTI vftables, 4 slots · flags: assumed-names, rtti-vftables

> // cnpcshopmeratitembase.h - PLACEHOLDER for CNpcShopMeratItemBase (RTTI .?AVCNpcShopMeratItemBase@@, CPtred-derived,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nDisplayOrder` |  |
| +0x20 | `MS2Ptr<CMeratMarketPremiumProduct>` | `m_spProduct` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNpcShopMeratItemBase` | `0x1406ef7e0` | `virtual`<br>`~CNpcShopMeratItemBase(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1406f1980` | `virtual void vfunc_1(`<br>`COutputStream* pOut)` |
| 2 | own | `vfunc_2` | `0x1406f1840` | `virtual void vfunc_2(`<br>`CInPacket* pIn)` |
| 3 | own | `vfunc_3` | `0x1406f2470` | `virtual unsigned`<br>`vfunc_3()` |

### Vftable `0x142d7e678` · subobject +0x0 · 4 slots

COL `0x1432453c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f1100` | `CNpcShopMeratItemBase::`<br>`~CNpcShopMeratItemBase` | yes |
| 1 | `0x1406f1980` | `CNpcShopMeratItemBase::vfunc_1` | yes |
| 2 | `0x1406f1840` | `CNpcShopMeratItemBase::vfunc_2` | yes |
| 3 | `0x1406f2470` | `CNpcShopMeratItemBase::vfunc_3` | yes |

Vftable symbol(s): `??_7CNpcShopMeratItemBase@@6B@`

## CNpcSpawnData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d2ef58` · source `src/ms2/placeholder/fieldspawn.h:16` · status partial

RTTI `CNpcSpawnData` · TD `0x143a57838` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int id, count,` | `probability` |  |
| +0x28 | `CStringW` | `tag` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNpcSpawnData` | - | `virtual ~CNpcSpawnData() =`<br>`default` |

### Vftable `0x142d2ef58` · subobject +0x0 · 1 slots

COL `0x14322e220` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140377b10` | `CNpcSpawnData::~CNpcSpawnData` | yes |

Vftable symbol(s): `??_7CNpcSpawnData@@6B@`

## CNpcVibrate

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142ea8b48` · source `src/ms2/placeholder/cnpc.h:26` · status partial

RTTI `CNpcVibrate` · TD `0x143a82438` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `float` | `m_fStart` |  |
| +0x1c | `float` | `m_fEnd` |  |
| +0x20 | `float` | `m_fAmp` |  |
| +0x24 | `int` | `m_bActive` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNpcVibrate` | `0x14108e250` | `virtual ~CNpcVibrate()` |

### Vftable `0x142ea8b48` · subobject +0x0 · 1 slots

COL `0x1432878a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14109a460` | `CNpcVibrate::~CNpcVibrate` | yes |

Vftable symbol(s): `??_7CNpcVibrate@@6B@`

## CObjectCount

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/cobjectcount.h:8` · status partial

RTTI `V?$CObjectCount::V<T>` · flags: size-unknown, no-fields

> // cobjectcount.h - CObjectCount<T> (RTTI .?AV?$CObjectCount@V<T>@@). NOT an original header.

## COffscreenWebBrowser

**class** · size 0x178 (pin) · bases `CefClient`, `CefRenderHandler`, `CefRequestHandler`, `CefLifeSpanHandler`, `CefContextMenuHandler` (source) · vftable `0x142f44f38` (base subobject) · source `src/ms2/placeholder/coffscreenwebbrowser.h:20` · status partial

RTTI `COffscreenWebBrowser` · TD `0x143a91ba8` · 6 RTTI vftables, 59 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // coffscreenwebbrowser.h - PLACEHOLDER for COffscreenWebBrowser (RTTI .?AVCOffscreenWebBrowser@@, 0x178 bytes: `new`

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefClient` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |
| 3 | `CefRenderHandler` | 16 | -1 | 0 | 1 | 64 | yes |
| 4 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |
| 5 | `CefRequestHandler` | 32 | -1 | 0 | 1 | 64 | yes |
| 6 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |
| 7 | `CefLifeSpanHandler` | 48 | -1 | 0 | 1 | 64 | yes |
| 8 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |
| 9 | `CefContextMenuHandler` | 64 | -1 | 0 | 1 | 64 | yes |
| 10 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x58 | `CefRefPtr<`<br>`CefBrowser>` | `m_browser` |  |
| +0x60 | `NiDynamicTexturePtr` | `m_spTexture` | 2048x1024 |
| +0x68 | `unsigned char*` | `m_pPixels` | the view (BGRA,<br>2048x1024) |
| +0x70 | `unsigned char*` | `m_pPopupPixels` | the popup widget |
| +0x78 | `int` | `m_nPaintWidth` | last OnPaint view size |
| +0x7c | `int` | `m_nPaintHeight` |  |
| +0x80 | `HIMC` | `m_hIMC` |  |
| +0x88 | `CefBrowserHost::`<br>`MouseButtonType` | `m_eLastButton` | the last pressed button<br>(click count) |
| +0x8c | `int` | `m_nClickCount` |  |
| +0x90 | `int` | `m_nViewWidth` | GetViewRect |
| +0x94 | `int` | `m_nViewHeight` |  |
| +0x98 | `bool` | `m_bClosed` | OnPaint ignored |
| +0xa0 | `CLockCriticalSection` | `m_lock` | the pixel buffers |
| +0xd0 | `bool` | `m_bDirty` | pixels changed since<br>the last texture copy |
| +0xd8 | `unsigned __int64` | `m_nAccountId` | request headers<br>(FUN_1416124e0) |
| +0xe0 | `unsigned __int64` | `m_nCharacterId` |  |
| +0xe8 | `CStringW` | `m_strCharacterName` |  |
| +0xf0 | `Unk_JobCode` | `m_eJob` |  |
| +0xf4 | `int` | `m_nLevel` |  |
| +0xf8 | `unsigned __int64` | `m_nGuildId` |  |
| +0x100 | `CStringW` | `m_strGuildName` |  |
| +0x108 | `CStringA` | `m_strToken` | sent once |
| +0x110 | `unsigned` | `m_nWindowType` |  |
| +0x114 | `bool` | `m_bPopupShow` |  |
| +0x118 | `CefRect` | `m_rcPopup` | (0x20: vptr,<br>cef_rect_t,<br>attached_to_) |
| +0x140 | `bool` | `m_bKeyboard` |  |
| +0x150 | `CefString` | `m_strLastUrl` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~COffscreenWebBrowser` | `0x141611770` | `virtual`<br>`~COffscreenWebBrowser(`<br>`)` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14(`<br>`CefRefPtr<CefBrowser>`<br>`browser, void* pUnk)` |

### Vftable `0x142f44f38` · subobject +0x0 · 15 slots

COL `0x1432ac800` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141613290` | `COffscreenWebBrowser::GetContextMenuHandler` | - |
| 1 | `0x1416193e0` | `CefClient::GetDialogHandler` | - |
| 2 | `0x141619420` | `CefClient::GetDisplayHandler` | - |
| 3 | `0x141619460` | `CefClient::GetDownloadHandler` | - |
| 4 | `0x1416194a0` | `CefClient::GetDragHandler` | - |
| 5 | `0x1416194e0` | `CefClient::GetFindHandler` | - |
| 6 | `0x141619520` | `CefClient::GetFocusHandler` | - |
| 7 | `0x141619560` | `CefClient::GetJSDialogHandler` | - |
| 8 | `0x1416195a0` | `CefClient::GetKeyboardHandler` | - |
| 9 | `0x141613220` | `COffscreenWebBrowser::GetLifeSpanHandler` | - |
| 10 | `0x141619620` | `CefClient::GetLoadHandler` | - |
| 11 | `0x141613140` | `COffscreenWebBrowser::GetRenderHandler` | - |
| 12 | `0x1416131b0` | `COffscreenWebBrowser::GetRequestHandler` | - |
| 13 | `0x1416146f0` | `COffscreenWebBrowser::`<br>`OnProcessMessageReceived` | - |
| 14 | `0x1416146c0` | `COffscreenWebBrowser::vfunc_14` | yes |

### Vftable `0x142f44fb8` · subobject +0x10 · 14 slots

COL `0x1432ac968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141619310` | `CefRenderHandler::GetAccessibilityHandler` | - |
| 1 | `0x1416140a0` | `COffscreenWebBrowser::GetRootScreenRect` | - |
| 2 | `0x141614160` | `COffscreenWebBrowser::GetViewRect` | - |
| 3 | `0x141614220` | `COffscreenWebBrowser::GetScreenPoint` | - |
| 4 | `0x141619800` | `CefRenderHandler::GetScreenInfo` | - |
| 5 | `0x141614270` | `COffscreenWebBrowser::OnPopupShow` | - |
| 6 | `0x1416143b0` | `COffscreenWebBrowser::OnPopupSize` | - |
| 7 | `0x141614400` | `COffscreenWebBrowser::OnPaint` | - |
| 8 | `0x141619c70` | `CefRenderHandler::OnCursorChange` | - |
| 9 | `0x14161a1e0` | `CefRenderHandler::StartDragging` | - |
| 10 | `0x14161a330` | `CefRenderHandler::UpdateDragCursor` | - |
| 11 | `0x141619f90` | `CefRenderHandler::OnScrollOffsetChanged` | - |
| 12 | `0x141619ca0` | `CefRenderHandler::`<br>`OnImeCompositionRangeChanged` | - |
| 13 | `0x14161a000` | `CefRenderHandler::OnTextSelectionChanged` | - |

### Vftable `0x142f45030` · subobject +0x20 · 18 slots

COL `0x1432ac990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141613300` | `COffscreenWebBrowser::OnBeforeBrowse` | - |
| 1 | `0x141619cd0` | `CefRequestHandler::OnOpenURLFromTab` | - |
| 2 | `0x141613710` | `COffscreenWebBrowser::OnBeforeResourceLoad` | - |
| 3 | `0x1416196e0` | `CefRequestHandler::GetResourceHandler` | - |
| 4 | `0x141619ef0` | `CefRequestHandler::OnResourceRedirect` | - |
| 5 | `0x141619f40` | `CefRequestHandler::OnResourceResponse` | - |
| 6 | `0x141619750` | `CefRequestHandler::GetResourceResponseFilter` | - |
| 7 | `0x1416134b0` | `COffscreenWebBrowser::`<br>`OnResourceLoadComplete` | - |
| 8 | `0x141619350` | `CefRequestHandler::GetAuthCredentials` | - |
| 9 | `0x141619160` | `CefRequestHandler::CanGetCookies` | - |
| 10 | `0x1416191b0` | `CefRequestHandler::CanSetCookie` | - |
| 11 | `0x141619e10` | `CefRequestHandler::OnQuotaRequest` | - |
| 12 | `0x141619de0` | `CefRequestHandler::OnProtocolExecution` | - |
| 13 | `0x141619ba0` | `CefRequestHandler::OnCertificateError` | - |
| 14 | `0x141619fc0` | `CefRequestHandler::OnSelectClientCertificate` | - |
| 15 | `0x141619d10` | `CefRequestHandler::OnPluginCrashed` | - |
| 16 | `0x141619e80` | `CefRequestHandler::OnRenderViewReady` | - |
| 17 | `0x141619e50` | `CefRequestHandler::OnRenderProcessTerminated` | - |

### Vftable `0x142f450c8` · subobject +0x30 · 4 slots

COL `0x1432ac9b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141613fd0` | `COffscreenWebBrowser::OnBeforePopup` | - |
| 1 | `0x141615490` | `COffscreenWebBrowser::OnAfterCreated` | - |
| 2 | `0x141619260` | `CefLifeSpanHandler::DoClose` | - |
| 3 | `0x141619a90` | `CefLifeSpanHandler::OnBeforeClose` | - |

### Vftable `0x142f450f0` · subobject +0x40 · 4 slots

COL `0x1432ac9e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416154e0` | `COffscreenWebBrowser::OnBeforeContextMenu` | - |
| 1 | `0x14161a0e0` | `CefContextMenuHandler::RunContextMenu` | - |
| 2 | `0x141615560` | `COffscreenWebBrowser::OnContextMenuCommand` | - |
| 3 | `0x141619c40` | `CefContextMenuHandler::`<br>`OnContextMenuDismissed` | - |

### Vftable `0x142f45118` · subobject +0x170 · 4 slots

COL `0x1432aca08` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14161911c` | `COffscreenWebBrowser::AddRef` | - |
| 1 | `0x14161a028` | `COffscreenWebBrowser::Release` | - |
| 2 | `0x141619864` | `COffscreenWebBrowser::HasOneRef` | - |
| 3 | `0x141618de4` | `COffscreenWebBrowser::~COffscreenWebBrowser` | yes |

Vftable symbol(s): `??_7COffscreenWebBrowser@@6BCefClient@@@`, `??_7COffscreenWebBrowser@@6BCefRenderHandler@@@`, `??_7COffscreenWebBrowser@@6BCefRequestHandler@@@`, `??_7COffscreenWebBrowser@@6BCefLifeSpanHandler@@@`, `??_7COffscreenWebBrowser@@6BCefContextMenuHandler@@@`, `??_7COffscreenWebBrowser@@6BCefBaseRefCounted@@@`

## Common::Constants

**class** · size 0xae68 (pin) · bases `0Common`, `TSingleton<>` (source) · namespace `Common` · vftable `0x142d1ec00` · source `src/ms2/placeholder/clientconstants.h:53` · status partial

RTTI `names` · TD `0x143a55f30` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

> // and their Object / Value<T> / Values<T> members. RTTI names: Common::Constants::Value<MS2Tick\|MS2Color\|...>.

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `bool` | `m_unk8` | (the exe ctor stores a<br>byte) |
| +0x10 | `CAtlArray<MS2Ptr<`<br>`CCacheData> >` | `cacheRefs` | one per loaded<br>constants xml |
| +0x30 | `ATL::CRBMap<`<br>`CString, CString>` | `values` |  |
| +0x60 | `Value<MS2Tick>` | `LookAtInterval` |  |
| +0xb8 | `Value<float>` | `LookAtDistanceNPC` |  |
| +0x110 | `Value<float>` | `LookAtDistanceCry` |  |
| +0x168 | `Value<float>` | `DamageDistance` |  |
| +0x1c0 | `Value<float>` | `DropIconDistance` |  |
| +0x218 | `Value<float>` | `TalkableDistance` |  |
| +0x270 | `Value<float>` | `ChatBalloonDistance` |  |
| +0x2c8 | `Value<float>` | `HpBarDistance` |  |
| +0x320 | `Value<float>` | `HpBarDistance2` |  |
| +0x378 | `Value<float>` | `BuffBallonDistance` |  |
| +0x3d0 | `Value<float>` | `DropIconHeadOffset` |  |
| +0x428 | `Value<float>` | `OffsetPcHpbar` |  |
| +0x480 | `Value<float>` | `OffsetPcNametag` |  |
| +0x4d8 | `Value<float>` | `OffsetPcChatballoon` |  |
| +0x530 | `Value<float>` | `OffsetPcDamagenumber` |  |
| +0x588 | `Value<float>` | `OffsetNpcHpbar` |  |
| +0x5e0 | `Value<float>` | `OffsetNpcNametag` |  |
| +0x638 | `Value<float>` | `OffsetNpcEmoticon` |  |
| +0x690 | `Value<float>` | `OffsetNpcChatballoon` |  |
| +0x6e8 | `Value<float>` | `OffsetNpcDamagenumber` |  |
| +0x740 | `Value<float>` | `OffsetNpcMonologue` |  |
| +0x798 | `Value<float>` | `OffsetPcPopupMenu` |  |
| +0x7f0 | `Value<float>` | `OffsetPcProfileTag` |  |
| +0x848 | `Value<float>` | `fOffsetOnTombstoneNameTag` |  |
| +0x8a0 | `Value<int>` | `ChatBalloonDuration` |  |
| +0x8f8 | `Value<MS2Tick>` | `MonologueInterval` |  |
| +0x950 | `Value<MS2Tick>` | `MonologueRandom` |  |
| +0x9a8 | `Value<MS2Tick>` | `MonologueShowTime` |  |
| +0xa00 | `Value<int>` | `BoreWaitingTick` |  |
| +0xa58 | `Value<float>` | `SkipFrameGameObject` |  |
| +0xab0 | `Value<float>` | `SkipFrameDistanceGameObject` |  |
| +0xb08 | `Value<int>` | `PassengerProfileImageSize` |  |
| +0xb60 | `Value<MS2Tick>` | `PassengerProfileImageLifeTime` |  |
| +0xbb8 | `Value<int>` | `PassengerProfileImageShowNumber` |  |
| +0xc10 | `Value<MS2Tick>` | `PassengerProfileImageShowCooldown` |  |
| +0xc68 | `Value<MS2Tick>` | `PassengerProfileImageS`<br>`howCooldownParty` |  |
| +0xcc0 | `Value<int>` | `PassengerProfileImageShowRange` |  |
| +0xd18 | `Value<int>` | `UGCCameraDefaultSize` |  |
| +0xd70 | `Value<int>` | `UGCCameraMinSize` |  |
| +0xdc8 | `Value<int>` | `UGCCameraMaxSize` |  |
| +0xe20 | `Value<int>` | `UGCCameraSnapshotPreviewTime` |  |
| +0xe78 | `Value<int>` | `UGCImgUploadSizeLimit` |  |
| +0xed0 | `Value<unsigned int>` | `UGCImgFileCountCheck` |  |
| +0xf28 | `Value<float>` | `InteractionDistance` |  |
| +0xf80 | `Value<float>` | `FunctionCubeDistance` |  |
| +0xfd8 | `Value<float>` | `FunctionCubeDistance2` |  |
| +0x1030 | `Value<float>` | `ConstructUgcDistance` |  |
| +0x1088 | `Value<float>` | `RegistUgcDistance` |  |
| +0x10e0 | `Value<float>` | `RegistUgcDistanceClose` |  |
| +0x1138 | `Value<int>` | `UgcBoundaryStartDistance` |  |
| +0x1190 | `Value<int>` | `UgcBoundaryEndDistance` |  |
| +0x11e8 | `Value<int>` | `DurationForBoundaryDisplay` |  |
| +0x1240 | `Value<int>` | `HouseMarkShowDistance` |  |
| +0x1298 | `Value<float>` | `HouseMarkShowClippingUp` |  |
| +0x12f0 | `Value<float>` | `HouseMarkShowClippingDown` |  |
| +0x1348 | `Value<int>` | `HouseMarkPopupDistance` |  |
| +0x13a0 | `Value<float>` | `VolumeMyPcToNpc` |  |
| +0x13f8 | `Value<float>` | `VolumeMyPcToObject` |  |
| +0x1450 | `Value<float>` | `VolumeMyPcToBreakableObject` |  |
| +0x14a8 | `Value<float>` | `VolumePcToNpc` |  |
| +0x1500 | `Value<float>` | `VolumePcToBreakableObject` |  |
| +0x1558 | `Value<float>` | `VolumeNpcToMyPc` |  |
| +0x15b0 | `Value<float>` | `VolumeNpcToPc` |  |
| +0x1608 | `Value<float>` | `VolumeOtherPc` |  |
| +0x1660 | `Value<float>` | `FieldCachingTime` |  |
| +0x16b8 | `Value<int>` | `FieldCachingCount` |  |
| +0x1710 | `Value<int>` | `FieldCachingMaxCount` |  |
| +0x1768 | `Value<int>` | `FieldUnloadThreshold` |  |
| +0x17c0 | `Value<float>` | `EffectLODOneStepDistance` |  |
| +0x1818 | `Value<float>` | `EffectLODTwoStepDistance` |  |
| +0x1870 | `Value<float>` | `EffectLODThreeStepDistance` |  |
| +0x18c8 | `Value<float>` | `CameraInterpolationTime` |  |
| +0x1920 | `Value<int>` | `EscapeHitMethodSkill` |  |
| +0x1978 | `Value<int>` | `EscapeHitMethodJump` |  |
| +0x19d0 | `Value<int>` | `EscapeHitMethodMove` |  |
| +0x1a28 | `Value<int>` | `EscapeHitMoveKeyIsDown` |  |
| +0x1a80 | `Value<float>` | `CameraFinalLoose` |  |
| +0x1ad8 | `Value<float>` | `CameraCurrentLoose` |  |
| +0x1b30 | `Value<float>` | `CameraUpdateLoose` |  |
| +0x1b88 | `Value<float>` | `CameraExtraDistance` |  |
| +0x1be0 | `Value<float>` | `CameraExtraMoveScaleByMonster` |  |
| +0x1c38 | `Value<float>` | `CameraExtraMoveScaleByMap` |  |
| +0x1c90 | `Value<int>` | `UserRevivalPaneltyPercent` |  |
| +0x1ce8 | `Value<float>` | `RegionSkillFadeOutDuration` |  |
| +0x1d40 | `Value<float>` | `DropItemTargetZPos` |  |
| +0x1d98 | `Value<float>` | `DropItemMaxLength` |  |
| +0x1df0 | `Value<float>` | `DropMoneyMaxLength` |  |
| +0x1e48 | `Value<float>` | `DropItemPickUpVel` |  |
| +0x1ea0 | `Value<float>` | `DropItemPickUpGravity` |  |
| +0x1ef8 | `Value<float>` | `DropItemPickUpCompleteRotateTime` |  |
| +0x1f50 | `Value<float>` | `DropItemPickUpCompleteRotateVel` |  |
| +0x1fa8 | `Value<float>` | `moneyTreeDropHeight` |  |
| +0x2000 | `Value<float>` | `moneyTreeDropBase` |  |
| +0x2058 | `Value<int>` | `moneyTreeDropRandom` |  |
| +0x20b0 | `Value<float>` | `DefaultDropItemAlpha` |  |
| +0x2108 | `Value<float>` | `DropItemPickFailTime` |  |
| +0x2160 | `Value<float>` | `DropItemPickFailHeight` |  |
| +0x21b8 | `Value<float>` | `GetExpMinVelocity` |  |
| +0x2210 | `Value<float>` | `GetExpVelocityPer1Length` |  |
| +0x2268 | `Value<float>` | `GetExpTimeAcceleration` |  |
| +0x22c0 | `Value<float>` | `GetExpCollisionRadius` |  |
| +0x2318 | `Value<efd::Point3>` | `GetExpControlValue0` |  |
| +0x2380 | `Value<efd::Point3>` | `GetExpControlValue1` |  |
| +0x23e8 | `Value<CString>` | `GetExpTargetPCDummyName` |  |
| +0x2448 | `Value<float>` | `NPCRandomDeadPushRate` |  |
| +0x24a0 | `Value<float>` | `unusedFloat24a0` |  |
| +0x24f8 | `Value<float>` | `unusedFloat24f8` |  |
| +0x2550 | `Value<float>` | `unusedFloat2550` |  |
| +0x25a8 | `Value<float>` | `CameraVelocityInPortalMove` |  |
| +0x2600 | `Value<float>` | `EmoticonVisibleDistance` |  |
| +0x2658 | `Value<int>` | `TalkableFrontOnly` |  |
| +0x26b0 | `Value<float>` | `TelescopeFindDistance` |  |
| +0x2708 | `Value<float>` | `ConstructionGuideCamZoomVelocity` |  |
| +0x2760 | `Value<float>` | `ConstructionGuideCamDistance` |  |
| +0x27b8 | `Value<float>` | `ConstructionGuideCamVelocity` |  |
| +0x2810 | `Value<float>` | `FindHoldTargetRange` |  |
| +0x2868 | `Value<float>` | `FindGrabNodeRange` |  |
| +0x28c0 | `Value<float>` | `ClimbVelocityV` |  |
| +0x2918 | `Value<float>` | `ClimbVelocityH` |  |
| +0x2970 | `Value<int>` | `UserRevivalInvincibleTick` |  |
| +0x29c8 | `Value<int>` | `EmotionBoreAnimProbability` |  |
| +0x2a20 | `Value<int>` | `ItemTransferBlackMarketGrade` |  |
| +0x2a78 | `Value<int>` | `TaxiCallDuration` |  |
| +0x2ad0 | `Value<int>` | `TaxiCallBestDriverDuration` |  |
| +0x2b28 | `Value<int>` | `TaxiCallBestDriverLevel` |  |
| +0x2b80 | `Value<int>` | `AirTaxiCashCallDuration` |  |
| +0x2bd8 | `Value<int>` | `AirTaxiMesoCallDuration` |  |
| +0x2c30 | `Value<float>` | `TaxiStationFindDistance` |  |
| +0x2c88 | `Value<int>` | `CancelSwing_KeyIsDown` |  |
| +0x2ce0 | `Value<float>` | `CustomizingHairSecondPartHighlight` |  |
| +0x2d38 | `Value<float>` | `CustomizingHairFirstPartHighlight` |  |
| +0x2d90 | `Value<float>` | `CustomizingWheelSpeed_Morph` |  |
| +0x2de8 | `Value<float>` | `CustomizingWheelSpeed_Makeup` |  |
| +0x2e40 | `Value<float>` | `CustomizingRotationSpeed_Makeup` |  |
| +0x2e98 | `Value<float>` | `CustomizingWheelSpeed_Item` |  |
| +0x2ef0 | `Value<int>` | `ItemDropLevelMaxBoundry` |  |
| +0x2f48 | `Value<float>` | `WindPeriodVar2Cloak` |  |
| +0x2fa0 | `Value<float>` | `WindPeriod2Cloak` |  |
| +0x2ff8 | `Value<float>` | `WindAmp2Cloak` |  |
| +0x3050 | `Value<int>` | `TransparencyCP` |  |
| +0x30a8 | `Value<int>` | `TransparencyEY` |  |
| +0x3100 | `Value<int>` | `TransparencyCL` |  |
| +0x3158 | `Value<int>` | `TransparencyPA` |  |
| +0x31b0 | `Value<int>` | `TransparencyMT` |  |
| +0x3208 | `Value<int>` | `TransparencyEA` |  |
| +0x3260 | `Value<int>` | `TransparencyFH` |  |
| +0x32b8 | `Value<int>` | `TransparencyGL` |  |
| +0x3310 | `Value<int>` | `TransparencyRI` |  |
| +0x3368 | `Value<int>` | `TransparencySH` |  |
| +0x33c0 | `Value<int>` | `SummonRideeDuration` |  |
| +0x3418 | `Value<int>` | `WorldMapAdjustTileX` |  |
| +0x3470 | `Value<int>` | `WorldMapAdjustTileY` |  |
| +0x34c8 | `Value<float>` | `TimeScalePCScale` |  |
| +0x3520 | `Value<float>` | `TimeScalePCDuration` |  |
| +0x3578 | `Value<int>` | `returnHomeSkillMerat` |  |
| +0x35d0 | `Value<int>` | `GoToHomeCastingTime` |  |
| +0x3628 | `Value<int>` | `RecallCastingTime` |  |
| +0x3680 | `Value<int>` | `UserPortalInvincibleTick` |  |
| +0x36d8 | `Value<int>` | `MaxFPS` |  |
| +0x3730 | `Value<int>` | `TalkCooldown` |  |
| +0x3788 | `Value<int>` | `TradeRequestDuration` |  |
| +0x37e0 | `Value<int>` | `CoupleEmotionMaxDistance` |  |
| +0x3838 | `Value<int>` | `CoupleEmotionRequestDuration` |  |
| +0x3890 | `Value<int>` | `MicroGameRequestDuration` |  |
| +0x38e8 | `Value<int>` | `MicroGameMaxDistance` |  |
| +0x3940 | `Value<int>` | `TailEffectDefaultID` |  |
| +0x3998 | `Value<int>` | `UgcBannerCheckTime` |  |
| +0x39f0 | `Value<int>` | `CubeCraftSafetyCapID` |  |
| +0x3a48 | `Value<unsigned int>` | `CubeCraftLightStickLeftID` |  |
| +0x3aa0 | `Value<unsigned int>` | `CubeCraftLightStickRightID` |  |
| +0x3af8 | `Value<int>` | `CubeLiftHeightLimitUp` |  |
| +0x3b50 | `Value<int>` | `CubeLiftHeightLimitDown` |  |
| +0x3ba8 | `Value<int>` | `BoatPrice` |  |
| +0x3c00 | `Value<float>` | `TutorialIntroSkipTime` |  |
| +0x3c58 | `Value<int>` | `FastChat_CheckTime` |  |
| +0x3cb0 | `Value<int>` | `SameChat_CheckTime` |  |
| +0x3d08 | `Value<int>` | `FastChat_CheckCount` |  |
| +0x3d60 | `Value<int>` | `SameChat_CheckCount` |  |
| +0x3db8 | `Value<int>` | `SameChat_RestrictTime` |  |
| +0x3e10 | `Value<int>` | `FastChat_RestrictTime` |  |
| +0x3e68 | `Value<int>` | `RestrictChat_AddRestrictTime` |  |
| +0x3ec0 | `Value<int>` | `AccumWarning_AddRestrictTime` |  |
| +0x3f18 | `Value<int>` | `RestrictWarning_ReleaseTime` |  |
| +0x3f70 | `Value<int>` | `WisperIgnoreTime` |  |
| +0x3fc8 | `Value<int>` | `WisperDurationTime` |  |
| +0x4020 | `Value<int>` | `WisperMaxCount` |  |
| +0x4078 | `Value<int>` | `QuestGuidePageCount` |  |
| +0x40d0 | `Value<int>` | `QuestGuideMaxCount` |  |
| +0x4128 | `Value<int>` | `ShopSeedResetTime` |  |
| +0x4180 | `Value<int>` | `UgcHomeSaleWaitingTime` |  |
| +0x41d8 | `Value<int>` | `UgcContainerExpireDurationNormal` |  |
| +0x4230 | `Value<int>` | `UgcContainerExpireDurationCash` |  |
| +0x4288 | `Value<int>` | `UgcContainerExpireDurationMerat` |  |
| +0x42e0 | `Value<int>` | `UgcHomeExtensionNoticeDate` |  |
| +0x4338 | `Value<int>` | `UgcHomePasswordExpireDuration` |  |
| +0x4390 | `Value<int>` | `AddressPopupDuration` |  |
| +0x43e8 | `Value<CString>` | `AvatarDefaultItemMale` |  |
| +0x4448 | `Value<CString>` | `AvatarDefaultItemFemale` |  |
| +0x44a8 | `Value<int>` | `StoreExpandMaxSlotCount` |  |
| +0x4500 | `Value<int>` | `StoreExpandPrice1Row` |  |
| +0x4558 | `Value<int>` | `StoreDepositMax` |  |
| +0x45b0 | `Value<int>` | `StoreWithdrawMax` |  |
| +0x4608 | `Value<int>` | `UGCShopSellMinPrice` |  |
| +0x4660 | `Value<int>` | `UGCShopSellMaxPrice` |  |
| +0x46b8 | `Value<int>` | `UGCShopAdHour` |  |
| +0x4710 | `Value<__int64>` | `UGCShopAdFeeMerat` |  |
| +0x4770 | `Value<int>` | `UGCShopSaleDay` |  |
| +0x47c8 | `Value<__int64>` | `UGCShopSellingRestrictAmount` |  |
| +0x4828 | `Value<__int64>` | `BlackMarketSellMinPrice` |  |
| +0x4888 | `Value<__int64>` | `BlackMarketSellMaxPrice` |  |
| +0x48e8 | `Value<float>` | `FallMoveSpeed` |  |
| +0x4940 | `Value<int>` | `GuildCreatePrice` |  |
| +0x4998 | `Value<int>` | `GuildCreateMinLevel` |  |
| +0x49f0 | `Value<float>` | `guildFundRate` |  |
| +0x4a48 | `Value<int>` | `guildExpMaxCountForPlayTime` |  |
| +0x4aa0 | `Value<int>` | `guildDonateMeso` |  |
| +0x4af8 | `Value<int>` | `guildStorageGiftNeedPeriod` |  |
| +0x4b50 | `Value<int>` | `PvpFFARewardItem` |  |
| +0x4ba8 | `Value<int>` | `PvpFFARewardCount[10]` |  |
| +0x4f18 | `Value<int>` | `PvpFFAAdditionRewardRate` |  |
| +0x4f70 | `Value<int>` | `pvpBtiRewardItem` |  |
| +0x4fc8 | `Value<int>` | `pvpBtiRewardWinnerCount` |  |
| +0x5020 | `Value<int>` | `pvpBtiRewardLoserCount` |  |
| +0x5078 | `Value<int>` | `BootyPopupDuration` |  |
| +0x50d0 | `Value<int>` | `PeriodOfMaidEmployment` |  |
| +0x5128 | `Value<int>` | `MaidReadyToPay` |  |
| +0x5180 | `Value<int>` | `MaidAffinityMax` |  |
| +0x51d8 | `Value<unsigned int>` | `MeratRevivalDebuffCode` |  |
| +0x5230 | `Value<unsigned int>` | `MeratConsumeSuperChat` |  |
| +0x5288 | `Value<unsigned int>` | `MeratConsumeWorldChat` |  |
| +0x52e0 | `Value<unsigned int>` | `MeratConsumeChannelChat` |  |
| +0x5338 | `Value<int>` | `HonorTokenMax` |  |
| +0x5390 | `Value<int>` | `KarmaTokenMax` |  |
| +0x53e8 | `Value<int>` | `LuTokenMax` |  |
| +0x5440 | `Value<int>` | `HabiTokenMax` |  |
| +0x5498 | `Value<int>` | `ReverseCoinMax` |  |
| +0x54f0 | `Value<int>` | `MentorTokenMax` |  |
| +0x5548 | `Value<int>` | `MenteeTokenMax` |  |
| +0x55a0 | `Value<int>` | `CharacterDestroyDivisionLevel` |  |
| +0x55f8 | `Value<int>` | `CharacterDestroyWaitSecond` |  |
| +0x5650 | `Value<unsigned int>` | `PCBangItemDefaultPeriod` |  |
| +0x56a8 | `Value<float>` | `SwimDashSpeed` |  |
| +0x5700 | `Value<unsigned int>` | `UserTriggerStateMax` |  |
| +0x5758 | `Value<unsigned int>` | `UserTriggerEnterActionMax` |  |
| +0x57b0 | `Value<unsigned int>` | `UserTriggerConditionMax` |  |
| +0x5808 | `Value<unsigned int>` | `UserTriggerConditionActionMax` |  |
| +0x5860 | `Value<unsigned int>` | `HomePasswordUsersKickDelay` |  |
| +0x58b8 | `Value<unsigned int>` | `PCBangAdditionalEffectID` |  |
| +0x5910 | `Value<unsigned int>` | `PCBangAdditionalEffectExp` |  |
| +0x5968 | `Value<unsigned int>` | `PCBangAdditionalEffectMeso` |  |
| +0x59c0 | `Value<int>` | `QuestRewardSAIgnoreLevel` |  |
| +0x5a18 | `Value<float>` | `DropSPEPBallTargetZPos` |  |
| +0x5a70 | `Value<float>` | `DropSPEPBallMaxLength` |  |
| +0x5ac8 | `Value<float>` | `DropSPEPBallPickUpVel` |  |
| +0x5b20 | `Value<float>` | `DropSPEPBallPickUpGravity` |  |
| +0x5b78 | `Value<float>` | `DropSPEPBallPickUpComp`<br>`leteRotateTime` |  |
| +0x5bd0 | `Value<float>` | `DropSPEPBallPickUpComp`<br>`leteRotateVel` |  |
| +0x5c28 | `Value<int>` | `BankCallDuration` |  |
| +0x5c80 | `Value<int>` | `RemakeOptionMaxCount` |  |
| +0x5cd8 | `Values<int>` | `WarpOpenContinent` |  |
| +0x5d48 | `Value<int>` | `BlackMarketSellEndDay` |  |
| +0x5da0 | `Value<int>` | `MailExpiryDays` |  |
| +0x5df8 | `Value<int>` | `MailExpiryDaysPremium` |  |
| +0x5e50 | `Value<int>` | `MailExpiryDaysBlackMarket` |  |
| +0x5ea8 | `Value<int>` | `MailExpiryDaysFittingDoll` |  |
| +0x5f00 | `Value<__int64>` | `TradeMinMeso` |  |
| +0x5f60 | `Value<__int64>` | `TradeMaxMeso` |  |
| +0x5fc0 | `Value<int>` | `TradeFeePercent` |  |
| +0x6018 | `Value<__int64>` | `MesoMarketBasePrice` |  |
| +0x6078 | `Values<__int64>` | `MesoMarketProductUnit` |  |
| +0x60e8 | `Value<int>` | `MesoMarketIconType` |  |
| +0x6140 | `Value<int>` | `MesoMarketBuyPayType` |  |
| +0x6198 | `Value<CString>` | `MesoMarketTokenDetailUrl` |  |
| +0x61f8 | `Value<unsigned int>` | `BeautyHairShopGotoFieldID` |  |
| +0x6250 | `Value<unsigned int>` | `BeautyHairShopGotoPortalID` |  |
| +0x62a8 | `Value<unsigned int>` | `BeautyColorShopGotoFieldID` |  |
| +0x6300 | `Value<unsigned int>` | `BeautyColorShopGotoPortalID` |  |
| +0x6358 | `Value<unsigned int>` | `BeautyFaceShopGotoFieldID` |  |
| +0x63b0 | `Value<unsigned int>` | `BeautyFaceShopGotoPortalID` |  |
| +0x6408 | `Value<unsigned int>` | `shadowWorldBuffHpUp` |  |
| +0x6460 | `Value<unsigned int>` | `shadowWorldBuffMoveProtect` |  |
| +0x64b8 | `Value<__int64>` | `BeautyStyleExpandSlotPrice` |  |
| +0x6518 | `Value<unsigned int>` | `BeautyStyleExpandSlotCount1time` |  |
| +0x6570 | `Value<unsigned int>` | `BeautyStyleDefaultSlotCount` |  |
| +0x65c8 | `Value<unsigned int>` | `BeautyStyleMaxSlotCount` |  |
| +0x6620 | `Value<unsigned int>` | `ItemUnLockTime` |  |
| +0x6678 | `Value<unsigned int>` | `HomeBankCallDuration` |  |
| +0x66d0 | `Value<unsigned int>` | `HomeBankCallCooltime` |  |
| +0x6728 | `Value<CString>` | `HomeBankCallSequence` |  |
| +0x6788 | `Value<unsigned int>` | `HomeDoctorCallDuration` |  |
| +0x67e0 | `Value<unsigned int>` | `HomeDoctorCallCooltime` |  |
| +0x6838 | `Value<CString>` | `HomeDoctorCallSequence` |  |
| +0x6898 | `Value<unsigned int>` | `HomeDoctorNpcID` |  |
| +0x68f0 | `Value<int>` | `HomeDoctorScriptID0` |  |
| +0x6948 | `Value<int>` | `HomeDoctorScriptID1` |  |
| +0x69a0 | `Value<int>` | `EnchantMasterScriptID` |  |
| +0x69f8 | `Value<int>` | `MergeSmithScriptID` |  |
| +0x6a50 | `Value<int>` | `EnchantTransformScriptID` |  |
| +0x6aa8 | `Value<int>` | `PropertyProtectionTime` |  |
| +0x6b00 | `Value<unsigned int>` | `RestExpAcquireRate` |  |
| +0x6b58 | `Value<unsigned int>` | `RestExpMaxAcquireRate` |  |
| +0x6bb0 | `Value<unsigned int>` | `ApartmentPreviewRequireLevel` |  |
| +0x6c08 | `Value<unsigned int>` | `ApartmentPreviewRequireQuestID` |  |
| +0x6c60 | `Value<unsigned int>` | `CharacterAbilityDefaultPoint` |  |
| +0x6cb8 | `Value<unsigned int>` | `CharacterAbilityResetC`<br>`oolTimeMinute` |  |
| +0x6d10 | `Value<__int64>` | `CharacterAbilityResetMeso` |  |
| +0x6d70 | `Value<__int64>` | `CharacterAbilityResetMerat` |  |
| +0x6dd0 | `Value<unsigned int>` | `CharacterAbilityOpenQuestID` |  |
| +0x6e28 | `Value<unsigned int>` | `KeyboardGuideShowLevel` |  |
| +0x6e80 | `int` | `DungeonRoomMaxRewardCount` |  |
| +0x6e84 | `int` | `DungeonMatchRecommendPickCount` |  |
| +0x6e88 | `int` | `DungeonSeasonRankMinLevel` |  |
| - | `unsigned char` | `m_pad_6e8c[0x4]` |  |
| +0x6e90 | `Value<unsigned int>` | `ResetShadowBuffMerat` |  |
| +0x6ee8 | `Value<unsigned int>` | `InventoryExpandPrice1Row` |  |
| +0x6f40 | `Value<unsigned int>` | `VIPServicePeriodLimitDay` |  |
| +0x6f98 | `Value<unsigned int>` | `BreedDuration` |  |
| +0x6ff0 | `Value<unsigned int>` | `HarvestDuration` |  |
| +0x7048 | `Value<unsigned int>` | `RestartQuestStartField` |  |
| +0x70a0 | `Value<unsigned int>` | `RestartQuestStartFieldRuneBlader` |  |
| +0x70f8 | `Value<unsigned int>` | `RestartQuestStartFieldStriker` |  |
| +0x7150 | `Value<unsigned int>` | `RestartQuestStartFieldSoulBinder` |  |
| +0x71a8 | `Value<float>` | `QuestPortalKeepTime` |  |
| +0x7200 | `Value<CString>` | `QuestPortalKeepNif` |  |
| +0x7260 | `Value<float>` | `QuestPortalDimensionY` |  |
| +0x72b8 | `Value<float>` | `QuestPortalDimensionZ` |  |
| +0x7310 | `Value<unsigned int>` | `QuestPortalSummonTime` |  |
| +0x7368 | `Value<unsigned int>` | `QuestPortalDistanceFromNpc` |  |
| +0x73c0 | `Value<unsigned int>` | `PartyRecallMerat` |  |
| +0x7418 | `Value<__int64>` | `PetChangeNameMerat` |  |
| +0x7478 | `Value<CString>` | `VisitorBookURL` |  |
| +0x74d8 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabGameCount` |  |
| +0x7558 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabSkinCount` |  |
| +0x75d8 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabSummonCount` |  |
| +0x7658 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabMaterialCount` |  |
| +0x76d8 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabMasteryCount` |  |
| +0x7758 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabLifeCount` |  |
| +0x77d8 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabQuestCount` |  |
| +0x7858 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabGemCount` |  |
| +0x78d8 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabPetCount` |  |
| +0x7958 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabPetEquipCount` |  |
| +0x79d8 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabActiveSkillCount` |  |
| +0x7a58 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabMiscCount` |  |
| +0x7ad8 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabCoinCount` |  |
| +0x7b58 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabBadgeCount` |  |
| +0x7bd8 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabLapenShardCount` |  |
| +0x7c58 | `Value<std::vector<`<br>`unsigned int>>` | `bagSlotTabPieceCount` |  |
| +0x7cd8 | `Value<float>` | `PetPickDistance` |  |
| +0x7d30 | `Value<unsigned int>` | `PetSummonCastTime` |  |
| +0x7d88 | `Value<unsigned int>` | `PetBoreTime` |  |
| +0x7de0 | `Value<unsigned int>` | `PetIdleTime` |  |
| +0x7e38 | `Value<unsigned int>` | `PetTiredTime` |  |
| +0x7e90 | `Value<unsigned int>` | `PetSkillTime` |  |
| +0x7ee8 | `Value<CString>` | `PetEffectUse` |  |
| +0x7f48 | `Value<CString>` | `PetEffectSkill` |  |
| +0x7fa8 | `Value<CString>` | `PetEffectHappy` |  |
| +0x8008 | `Value<CString>` | `PetGemChatBalloon` |  |
| +0x8068 | `Value<float>` | `PetTrapAreaDistanceEasy` |  |
| +0x80c0 | `Value<float>` | `PetTrapAreaDistanceNormal` |  |
| +0x8118 | `Value<float>` | `PetTrapAreaDistanceHard` |  |
| +0x8170 | `Value<CString>` | `PetTrapAreaEffectEasy` |  |
| +0x81d0 | `Value<CString>` | `PetTrapAreaEffectNormal` |  |
| +0x8230 | `Value<CString>` | `PetTrapAreaEffectHard` |  |
| +0x8290 | `Value<CString>` | `PetTrapAreaEffectOtherUser` |  |
| +0x82f0 | `Value<CString>` | `PetTamingMaxPointEffect` |  |
| +0x8350 | `Value<CString>` | `PetTamingAttackMissEffect` |  |
| +0x83b0 | `Value<CString>` | `PetTrapDropItemEffect` |  |
| +0x8410 | `Value<unsigned int>` | `TamingPetEscapeTime` |  |
| +0x8468 | `Value<unsigned int>` | `TamingPetMaxPoint` |  |
| +0x84c0 | `Value<unsigned int>` | `PetMaxLevel` |  |
| +0x8518 | `Value<float>` | `PetRunSpeed` |  |
| +0x8570 | `Value<unsigned int>` | `PetTrapDropVisibleDelay` |  |
| +0x85c8 | `Value<bool>` | `DisableSoloPlayHighLevelDungeon` |  |
| +0x8620 | `Value<int>` | `WebBrowserSizeWidthMin` |  |
| +0x8678 | `Value<int>` | `WebBrowserSizeWidthMax` |  |
| +0x86d0 | `Value<int>` | `WebBrowserSizeHeightMin` |  |
| +0x8728 | `Value<int>` | `WebBrowserSizeHeightMax` |  |
| +0x8780 | `Value<bool>` | `WebBrowserEnableSizingButton` |  |
| +0x87d8 | `Value<CString>` | `LiveBroadcastURL` |  |
| +0x8838 | `Value<CString>` | `TencentWebURL` |  |
| +0x8898 | `Value<int>` | `MaxChatLength` |  |
| +0x88f0 | `Value<unsigned int>` | `CodiTabMaxDay` |  |
| +0x8948 | `Value<int>` | `WebBrowserPopupSizeWidthMin` |  |
| +0x89a0 | `Value<int>` | `WebBrowserPopupSizeWidthMax` |  |
| +0x89f8 | `Value<int>` | `WebBrowserPopupSizeHeightMin` |  |
| +0x8a50 | `Value<int>` | `WebBrowserPopupSizeHeightMax` |  |
| +0x8aa8 | `Value<__int64>` | `MeratAirTaxiPrice` |  |
| +0x8b08 | `Value<int>` | `MentorMaxWaitingCount` |  |
| +0x8b60 | `Value<int>` | `MenteeMaxReceivedCount` |  |
| +0x8bb8 | `Value<unsigned int>` | `SkillBookTreeAddTabFeeMerat` |  |
| +0x8c10 | `Value<unsigned int>` | `MentorRequireLevel` |  |
| +0x8c68 | `Value<unsigned int>` | `MenteeRequireLevel` |  |
| +0x8cc0 | `Value<float>` | `MeratRevivalFeeReduceLimit` |  |
| +0x8d18 | `Value<unsigned int>` | `DailyPetEnchantMaxCount` |  |
| +0x8d70 | `Values<unsigned`<br>`int>` | `FameContentsSkyFortressMapID` |  |
| +0x8de0 | `Value<unsigned int>` | `FameContentsSkyFortressGotoMapID` |  |
| +0x8e38 | `Value<unsigned int>` | `FameContentsSkyFortres`<br>`sGotoPortalID` |  |
| +0x8e90 | `Value<unsigned int>` | `FameContentsSkyFortressBridgeID` |  |
| +0x8ee8 | `Value<int>` | `FameContentsMissionAttackCount` |  |
| +0x8f40 | `Value<unsigned int>` | `FameContentsFieldQuestPickAccept` |  |
| +0x8f98 | `Value<unsigned int>` | `FameContentsFieldQuestPickComplete` |  |
| +0x8ff0 | `Value<unsigned int>` | `UgcMarketNewMusicScoreItemID` |  |
| +0x9048 | `Value<unsigned int>` | `TreewateringEmotion` |  |
| +0x90a0 | `Value<float>` | `GamePadRumbleMultiple` |  |
| +0x90f8 | `float` | `MesoRevivalFeeReduceLimit` |  |
| +0x90fc | `float` | `IngredientFeeReduceLimit` |  |
| +0x9100 | `int` | `StatPointLimit[35]` | , by stat key: str 0,<br>dex 1, int 2, luk 3,<br>hp 4, cap 0x11 |
| - | `unsigned char` | `m_pad_918c[4]` |  |
| +0x9190 | `Value<unsigned int>` | `AdventureLevelLvUpRewardItem` |  |
| +0x91e8 | `Value<unsigned int>` | `AdventureLevelLvUpExp` |  |
| +0x9240 | `Value<unsigned int>` | `AdventureLevelMaxExp` |  |
| +0x9298 | `Value<unsigned int>` | `AdventureLevelStartLevel` |  |
| +0x92f0 | `Value<unsigned int>` | `AdventureLevelLimit` |  |
| +0x9348 | `Value<unsigned int>` | `unusedUInt9348` |  |
| +0x93a0 | `Value<unsigned int>` | `ConstructExpMaxCount` |  |
| +0x93f8 | `Value<unsigned int>` | `NurturingEatMaxCount` |  |
| +0x9450 | `Value<unsigned int>` | `NurturingPlayMaxCount` |  |
| +0x94a8 | `Value<CStringW>` | `NurturingQuestTag` |  |
| +0x9508 | `Value<unsigned int>` | `NurturingDuration` |  |
| +0x9560 | `Value<unsigned int>` | `NurturingInteractionDistance` |  |
| +0x95b8 | `Value<unsigned int>` | `NurturingEatGrowth` |  |
| +0x9610 | `Value<unsigned int>` | `NurturingPlayGrowth` |  |
| +0x9668 | `Value<unsigned int>` | `NurturingPlayMaxGrowth` |  |
| +0x96c0 | `Value<unsigned int>` | `NurturingHungryTime` |  |
| +0x9718 | `unsigned short` | `SkillPointLimitLevel1` |  |
| +0x971a | `unsigned short` | `SkillPointLimitLevel2` |  |
| - | `unsigned char` | `m_pad_971c[0x4]` |  |
| +0x9720 | `Value<unsigned int>` | `EnchantEquipIngredientMaxCount` |  |
| +0x9778 | `Value<int>` | `EnchantEquipIngredientOpenRank` |  |
| +0x97d0 | `Value<int>` | `EnchantEquipIngredientOpenLevel` |  |
| +0x9828 | `Value<unsigned int>` | `EnchantFailStackUsingMaxCount` |  |
| +0x9880 | `Value<unsigned int>` | `EnchantFailStackTakeMaxCount` |  |
| +0x98d8 | `Value<int>` | `EnchantFailStackOpenLevel` |  |
| +0x9930 | `Value<unsigned int>` | `EnchantFailStackTakeMaxSuccessProb` |  |
| +0x9988 | `Value<unsigned int>` | `EnchantEquipIngredient`<br>`MaxSuccessProb` |  |
| +0x99e0 | `Value<unsigned int>` | `EnchantItemBindingRequireLevel` |  |
| +0x9a38 | `Value<unsigned int>` | `HomePVPRevivalItemId` |  |
| +0x9a90 | `int` | `SummonRideSkillID` |  |
| +0x9a94 | `int` | `HoldAttackSkillID` |  |
| +0x9a98 | `int` | `GlideItemSkillID` |  |
| +0x9a9c | `int` | `GmGlideSkillID` |  |
| +0x9aa0 | `Value<unsigned int>` | `SellPriceNormalMax` |  |
| +0x9af8 | `Value<unsigned int>` | `SellPriceRareMax` |  |
| +0x9b50 | `Value<unsigned int>` | `SellPriceEliteMax` |  |
| +0x9ba8 | `Value<unsigned int>` | `SellPriceExcellentMax` |  |
| +0x9c00 | `Value<unsigned int>` | `SellPriceLegendaryMax` |  |
| +0x9c58 | `Value<unsigned int>` | `SellPriceArtifactMax` |  |
| +0x9cb0 | `Value<int>` | `PetNameLengthMin` |  |
| +0x9d08 | `Value<int>` | `PetNameLengthMax` |  |
| +0x9d60 | `Value<int>` | `GuildNameLengthMin` |  |
| +0x9db8 | `Value<int>` | `GuildNameLengthMax` |  |
| +0x9e10 | `Value<int>` | `ClubNameLengthMin` |  |
| +0x9e68 | `Value<int>` | `ClubNameLengthMax` |  |
| +0x9ec0 | `Value<int>` | `UgcNameLengthMin` |  |
| +0x9f18 | `Value<int>` | `UgcNameLengthMax` |  |
| +0x9f70 | `Value<int>` | `UgcTagLengthMax` |  |
| +0x9fc8 | `Value<unsigned int>` | `ChangeJobLevel` |  |
| +0xa020 | `CAtlArray<Value<`<br>`unsigned int>*>` | `tierItems` |  |
| +0xa040 | `Value<std::vector<`<br>`unsigned int>>` | `LapenShardOpenQuestID` |  |
| +0xa0c0 | `Value<int>` | `MaidNameLengthMin` |  |
| +0xa118 | `Value<int>` | `MaidNameLengthMax` |  |
| +0xa170 | `Value<int>` | `MaidDescLengthMin` |  |
| +0xa1c8 | `Value<int>` | `MaidDescLengthMax` |  |
| +0xa220 | `Value<unsigned int>` | `gemPetSkinBaseItemID` |  |
| +0xa278 | `bool` | `LimitMeratRevival` |  |
| - | `unsigned char` | `m_pad_a279[0x3]` |  |
| +0xa27c | `int` | `MaxClosetMaxCount` |  |
| +0xa280 | `int` | `MaxClosetTabNameLength` |  |
| +0xa284 | `int` | `SummonPetSkillID` |  |
| +0xa288 | `Value<int>` | `UGCMapSetItemEffectCountLimit` |  |
| +0xa2e0 | `int` | `StatScaleMarkingAdditionalEffect` |  |
| - | `unsigned char` | `m_pad_a2e4[0x4]` |  |
| +0xa2e8 | `Value<int>` | `ItemBoxMultiOpenMaxCount` |  |
| +0xa340 | `Value<int>` | `ItemBoxMultiOpenLimitCount` |  |
| +0xa398 | `Value<unsigned int>` | `WeddingProposeItemID` |  |
| +0xa3f0 | `Value<unsigned int>` | `WeddingInvitationMaxCount` |  |
| +0xa448 | `Value<unsigned int>` | `WeddingProposeCooltime` |  |
| +0xa4a0 | `Value<unsigned int>` | `WeddingDivorceFieldID` |  |
| +0xa4f8 | `Value<unsigned int>` | `WeddingInvitationMeso` |  |
| +0xa550 | `Value<unsigned int>` | `WeddingDivorceMeso` |  |
| +0xa5a8 | `Value<unsigned int>` | `WeddingCoolingOffDay` |  |
| +0xa600 | `Value<unsigned int>` | `WeddingPromiseLimitDay` |  |
| +0xa658 | `Value<unsigned int>` | `WeddingHallModifyLimitHour` |  |
| +0xa6b0 | `Value<unsigned int>` | `WeddingDivorceRequireMarriageDay` |  |
| +0xa708 | `Value<int>` | `PaybackStartDate` |  |
| +0xa760 | `Value<int>` | `PaybackEndDate` |  |
| +0xa7b8 | `Value<std::vector<`<br>`int>>` | `unusedIntList` |  |
| +0xa838 | `Value<int>` | `PaybackRewardMinutes` |  |
| +0xa890 | `Value<unsigned int>` | `DeleteAccountPendingDay` |  |
| +0xa8e8 | `Value<unsigned`<br>`short>` | `AdventureProtectedRequireLevel` |  |
| +0xa940 | `Value<unsigned int>` | `AdventureProtectedRequireQuest` |  |
| +0xa998 | `Value<int>` | `AdventureProtectedCharCreateTime` |  |
| +0xa9f0 | `Value<int>` | `PvpOnePunchRewardItem` |  |
| +0xaa48 | `Value<int>` | `PvpOnePunchRewardCount[10]` |  |
| +0xadb8 | `Value<int>` | `PvpOnePunchScoreNpcKill` |  |
| +0xae10 | `Value<float>` | `BothHandGearScorePenaltyDiv` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `~Constants` | - | `virtual ~Constants()` |

### Vftable `0x142d1ec00` · subobject +0x0 · 2 slots

COL `0x14322a6e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402ab440` | `Common::Constants::vfunc_0` | yes |
| 1 | `0x1402bebd0` | `Constants::Common::~Common` | - |

Vftable symbol(s): `??_7Constants@Common@@6B@`, `??_7Constants@Client@@6B0Common@@@`, `??_7Constants@Client@@6B?$TSingleton@VConstants@Client@@@@@`

*Nested types:* `Object`

## CommonResource

**class** · size 0x608 (pin) · bases `TSingleton<CommonResource>`, `CValidData<CommonResource>` (source) · vftable `0x142e1c780` (base subobject) · source `src/ms2/placeholder/commonresource.h:22` · status partial

RTTI `CommonResource` · TD `0x143a74108` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // commonresource.h - PLACEHOLDER for CommonResource (RTTI .?AVCommonResource@@, 0x608 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CommonResource>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CommonResource>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ac0498 |
| +0x10 | `ATL::CAtlArray<`<br>`MS2Ptr<CCacheData>`<br>`>` | `m_caches` | the loaded files |
| +0x30 | `Unk_CrKeyMap` | `m_map` | key -> value of the<br>xml |
| +0x60 | `CString` | `m_strResourcePath` | "RESOURCE_PATH" |
| +0x68 | `CString` | `m_strImagePath` | "IMAGE_PATH" |
| +0x70 | `CString` | `m_strModelPath` | "MODEL_PATH" |
| +0x78 | `CString` | `m_strSoundPath` | "SOUND_PATH" |
| +0x80 | `CString` | `m_strSoundFmodPath` | "SOUND_FMOD_PATH" |
| +0x88 | `CString` | `m_strIllustPath` | "ILLUST_PATH" |
| +0x90 | `CString` | `m_strDefaultProfileImagePath` | "DEFAULT_PROFILE_IMAGE_PATH" |
| +0x98 | `CString` | `m_strDefaultGuildMarkImagePath` | "DEFAULT_GUILD_MARK_IMAGE_PATH" |
| +0xa0 | `CString` | `m_strDefaultGuildMarkI`<br>`mageBattlePath` | "DEFAULT_GUILD_MARK_IMAGE_BATTLE_PATH" |
| +0xa8 | `CString` | `m_strDefaultBlindImagePath` | "DEFAULT_BLIND_IMAGE_PATH" |
| +0xb0 | `CString` | `m_strDefaultBlindBannerPath` | "DEFAULT_BLIND_BANNER_PATH" |
| +0xb8 | `CString` | `m_strDefaultMeratmarketImagePath` | "DEFAULT_MERATMARKET_IMAGE_PATH" |
| +0xc0 | `CString` | `m_strDefaultMeratmarke`<br>`tLimitedIconPath` | "DEFAULT_MERATMARKET_LIMITED_ICON_PATH" |
| +0xc8 | `CString` | `m_strDefaultBlueprintT`<br>`ooltipImagePath` | "DEFAULT_BLUEPRINT_TOOLTIP_IMAGE_PATH" |
| +0xd0 | `CString` | `m_strWorldmapTilePath` | "WORLDMAP_TILE_PATH" |
| +0xd8 | `CString` | `m_strUgcIconCaptureFileFullPath` | "UGC_ICON_CAPTURE_FILE_FULL_PATH" |
| +0xe0 | `CString` | `m_strHdrPath` | "HDR_PATH" |
| +0xe8 | `CString` | `m_strDistortionPath` | "distortion_path" |
| +0xf0 | `CString` | `m_strObjectShadowDDS` | "objectShadowDDS" |
| +0xf8 | `CString` | `m_strVectorNoiseDDS` | "vectorNoiseDDS" |
| +0x100 | `CString` | `m_strRainDropPath` | "rainDropPath" |
| +0x108 | `CString` | `m_strFittingDollMDefaultC` | "fittingDoll_M_Default_C" |
| +0x110 | `CString` | `m_strFittingDollMDefaultS` | "fittingDoll_M_Default_S" |
| +0x118 | `CString` | `m_strFittingDollMDefaultCPath` | "fittingDoll_M_Default_C_Path" |
| +0x120 | `CString` | `m_strFittingDollMDefaultSPath` | "fittingDoll_M_Default_S_Path" |
| +0x128 | `CString` | `m_strBloodTexturePath` | "bloodTexturePath" |
| +0x130 | `CString` | `m_strDecalTextureName01` | "decalTextureName01" |
| +0x138 | `CString` | `m_strDecalTextureName02` | "decalTextureName02" |
| +0x140 | `CString` | `m_strDecalTextureName03` | "decalTextureName03" |
| +0x148 | `CString` | `m_strDecalTextureName04` | "decalTextureName04" |
| +0x150 | `CString` | `m_strExpIconPath` | "exp_icon_path" |
| +0x158 | `CString` | `m_strMesoIconPath` | "meso_icon_path" |
| +0x160 | `CString` | `m_strFieldEnteranceIconPath` | "field_enterance_icon_path" |
| +0x168 | `CString` | `m_strShopUnlockIconPath` | "shop_unlock_icon_path" |
| +0x170 | `CString` | `m_strTitleIconPath` | "title_icon_path" |
| +0x178 | `CString` | `m_strKarmaTokenIconPath` | "karma_token_icon_path" |
| +0x180 | `CString` | `m_strHonorTokenIconPath` | "honor_token_icon_path" |
| +0x188 | `CString` | `m_strLuTokenIconPath` | "lu_token_icon_path" |
| +0x190 | `CString` | `m_strHabiTokenIconPath` | "habi_token_icon_path" |
| +0x198 | `CString` | `m_strShardTokenIconPath` | "shard_token_icon_path" |
| +0x1a0 | `CString` | `m_strReverseCoinIconPath` | "reverse_coin_icon_path" |
| +0x1a8 | `CString` | `m_strMentorTokenIconPath` | "mentor_token_icon_path" |
| +0x1b0 | `CString` | `m_strMenteeTokenIconPath` | "mentee_token_icon_path" |
| +0x1b8 | `CString` | `m_strStarPointIconPath` | "star_point_icon_path" |
| +0x1c0 | `CString` | `m_strMesoMarketTokenIconPath` | "meso_market_token_icon_path" |
| +0x1c8 | `CString` | `m_strSkillPointIconPath` | "skill_point_icon_path" |
| +0x1d0 | `CString` | `m_strStatPointIconPath` | "stat_point_icon_path" |
| +0x1d8 | `CString` | `m_strSkillPoint2IconPath` | "skill_point2_icon_path" |
| +0x1e0 | `CString` | `m_strCenterMark` | "centerMark" |
| +0x1e8 | `CString` | `m_strCubeMarkEnable` | "cubeMarkEnable" |
| +0x1f0 | `CString` | `m_strCubeMarkDisable` | "cubeMarkDisable" |
| +0x1f8 | `CString` | `m_strCubeMarkEmpty` | "cubeMarkEmpty" |
| +0x200 | `CString` | `m_strPortalArrow` | "portalArrow" |
| +0x208 | `CString` | `m_strWeatherSnowSoft` | "weatherSnowSoft" |
| +0x210 | `CString` | `m_strWeatherSnowHeavy` | "weatherSnowHeavy" |
| +0x218 | `CString` | `m_strWeatherRainSoft` | "weatherRainSoft" |
| +0x220 | `CString` | `m_strWeatherRainHeavy` | "weatherRainHeavy" |
| +0x228 | `CString` | `m_strWeatherSandstorm` | "weatherSandstorm" |
| +0x230 | `CString` | `m_strWeatherCherryBlossom` | "weatherCherryBlossom" |
| +0x238 | `CString` | `m_strWeatherLeafFall` | "weatherLeafFall" |
| +0x240 | `CString` | `m_strSelectGizmo` | "selectGizmo" |
| +0x248 | `CString` | `m_strTranslateGizmo` | "translateGizmo" |
| +0x250 | `CString` | `m_strBossItemBonusIconLv1` | "bossItemBonusIconLv1" |
| +0x258 | `CString` | `m_strBossItemBonusIconLv2` | "bossItemBonusIconLv2" |
| +0x260 | `CString` | `m_strBossItemBonusIconLv3` | "bossItemBonusIconLv3" |
| +0x268 | `CString` | `m_strRevivalInvincible` | "Revival_Invincible" |
| +0x270 | `CString` | `m_strJumpDash` | "jump_Dash" |
| +0x278 | `CString` | `m_strDeadStartMyPCPvP` | "dead_Start_MyPC_PvP" |
| +0x280 | `CString` | `m_strDeadStartMyPC` | "dead_Start_MyPC" |
| +0x288 | `CString` | `m_strNpcSuperArmor` | "NPC_SuperArmor" |
| +0x290 | `CString` | `m_strEnchantSuccess` | "enchant_Success" |
| +0x298 | `CString` | `m_strEnchantFail` | "enchant_Fail" |
| +0x2a0 | `CString` | `m_strRemoveCube` | "remove_Cube" |
| +0x2a8 | `CString` | `m_strTrophyBuff` | "TROPHY_BUFF" |
| +0x2b0 | `CString` | `m_strItemRideUse` | "item_Ride_Use" |
| +0x2b8 | `CString` | `m_strItemRideUnUse` | "item_Ride_UnUse" |
| +0x2c0 | `CString` | `m_strQuestobjectOn` | "questobject_On" |
| +0x2c8 | `CString` | `m_strChangeJobs` | "changeJobs" |
| +0x2d0 | `CString` | `m_strFemaleDropDamgVoice` | "female_DropDamg_Voice" |
| +0x2d8 | `CString` | `m_strMaleDropDamgVoice` | "male_DropDamg_Voice" |
| +0x2e0 | `CString` | `m_strCustomizingFinish` | "customizing_Finish" |
| +0x2e8 | `CString` | `m_strProjector` | "projector" |
| +0x2f0 | `CString` | `m_strTimeLimit` | "timeLimit" |
| +0x2f8 | `CString` | `m_strTutorialSoundArrow` | "tutorial_Sound_arrow" |
| +0x300 | `CString` | `m_strComForsaleA01` | "com_forsaleA_01" |
| +0x308 | `CString` | `m_strRegenerateCube` | "regenerate_Cube" |
| +0x310 | `CString` | `m_strEffectCustomizingReleaseMouse` | "EFFECT_CUSTOMIZING_RELEASE_MOUSE" |
| +0x318 | `CString` | `m_strEffectSwooshTest` | "EFFECT_SWOOSH_TEST" |
| +0x320 | `CString` | `m_strEffectFullscreenGrayscale` | "EFFECT_FULLSCREEN_GRAYSCALE" |
| +0x328 | `CString` | `m_strEffectLevelUp` | "EFFECT_LEVEL_UP" |
| +0x330 | `CString` | `m_strEffectRevivalPc` | "EFFECT_REVIVAL_PC" |
| +0x338 | `CString` | `m_strEffectGetExp` | "EFFECT_GET_EXP" |
| +0x340 | `CString` | `m_strEffectGetExpEnd` | "EFFECT_GET_EXP_END" |
| +0x348 | `CString` | `m_strEffectLiftableCubeMarker` | "EFFECT_LIFTABLE_CUBE_MARKER" |
| +0x350 | `CString` | `m_strEffectLiftableQuestEffect` | "EFFECT_LIFTABLE_QUEST_EFFECT" |
| +0x358 | `CString` | `m_strEffectResolvePanelty` | "EFFECT_RESOLVE_PANELTY" |
| +0x360 | `CString` | `m_strEffectTaxiDefault` | "EFFECT_TAXI_DEFAULT" |
| +0x368 | `CString` | `m_strEffectTaxiArrive` | "EFFECT_TAXI_ARRIVE" |
| +0x370 | `CString` | `m_strEffectTaxiWait` | "EFFECT_TAXI_WAIT" |
| +0x378 | `CString` | `m_strEffectTaxiLeave` | "EFFECT_TAXI_LEAVE" |
| +0x380 | `CString` | `m_strEffectTaxiReveal` | "EFFECT_TAXI_REVEAL" |
| +0x388 | `CString` | `m_strEffectTaxiArriveBestdriver` | "EFFECT_TAXI_ARRIVE_BESTDRIVER" |
| +0x390 | `CString` | `m_strEffectTaxiWaitBestdriver` | "EFFECT_TAXI_WAIT_BESTDRIVER" |
| +0x398 | `CString` | `m_strEffectTaxiLeaveBestdriver` | "EFFECT_TAXI_LEAVE_BESTDRIVER" |
| +0x3a0 | `CString` | `m_strEffectAirtaxiCash` | "EFFECT_AIRTAXI_CASH" |
| +0x3a8 | `CString` | `m_strEffectAirtaxiMeso` | "EFFECT_AIRTAXI_MESO" |
| +0x3b0 | `CString` | `m_strEffectCashCallMedic` | "EFFECT_CASH_CALL_MEDIC" |
| +0x3b8 | `CString` | `m_strEffectCashCallBlackMarket` | "EFFECT_CASH_CALL_BLACK_MARKET" |
| +0x3c0 | `CString` | `m_strEffectWeatherRain` | "EFFECT_WEATHER_RAIN" |
| +0x3c8 | `CString` | `m_strEffectWeatherHeabyRain` | "EFFECT_WEATHER_HEABY_RAIN" |
| +0x3d0 | `CString` | `m_strEffectWeatherSnow` | "EFFECT_WEATHER_SNOW" |
| +0x3d8 | `CString` | `m_strEffectWeatherHeabySnow` | "EFFECT_WEATHER_HEABY_SNOW" |
| +0x3e0 | `CString` | `m_strEffectWeatherSandstorm` | "EFFECT_WEATHER_SANDSTORM" |
| +0x3e8 | `CString` | `m_strEffectWeatherCherryblossom` | "EFFECT_WEATHER_CHERRYBLOSSOM" |
| +0x3f0 | `CString` | `m_strEffectWeatherLeafFall` | "EFFECT_WEATHER_LEAF_FALL" |
| +0x3f8 | `CString` | `m_strFishingCursorEnabled` | "FISHING_CURSOR_ENABLED" |
| +0x400 | `CString` | `m_strFishingCursorDisabled` | "FISHING_CURSOR_DISABLED" |
| +0x408 | `CString` | `m_strFishingWaterSplash` | "FISHING_WATER_SPLASH" |
| +0x410 | `CString` | `m_strFishingFloatBaitEffect` | "FISHING_FLOAT_BAIT_EFFECT" |
| +0x418 | `CString` | `m_strFishingLineEffect` | "FISHING_LINE_EFFECT" |
| +0x420 | `CString` | `m_strFishGuideCubeEffect` | "FISH_GUIDE_CUBE_EFFECT" |
| +0x428 | `CString` | `m_strFishHintEffect[4]` | "FISH_HINT_EFFECT_SMALL/MEDIUM/LARGE/BIG_FISH" |
| +0x448 | `CString` | `m_strFishBoundEffect[4]` | "FISH_BOUND_EFFECT_SMALL/MEDIUM/LARGE/BIG_FISH" |
| +0x468 | `CString` | `m_strFishingFloatAsset[0x16]` | [1..21] by float tier<br>(BEGINNER 1-4,<br>INTERMEDIATE 5-8, ..) |
| +0x518 | `CString` | `m_strEffectInstrumentPlayDirect` | "EFFECT_INSTRUMENT_PLAY_DIRECT" |
| +0x520 | `CString` | `m_strEffectInstrumentPlayScoreSolo` | "EFFECT_INSTRUMENT_PLAY_SCORE_SOLO" |
| +0x528 | `CString` | `m_strEffectInstrumentW`<br>`aitScoreEnsemble` | "EFFECT_INSTRUMENT_WAIT_SCORE_ENSEMBLE" |
| +0x530 | `CString` | `m_strEffectInstrumentP`<br>`layScoreEnsemble` | "EFFECT_INSTRUMENT_PLAY_SCORE_ENSEMBLE" |
| +0x538 | `CString` | `m_strEffectInstrumentMuteDirect` | "EFFECT_INSTRUMENT_MUTE_DIRECT" |
| +0x540 | `CString` | `m_strEffectInstrumentMuteScoreSolo` | "EFFECT_INSTRUMENT_MUTE_SCORE_SOLO" |
| +0x548 | `CString` | `m_strEffectInstrumentM`<br>`uteScoreEnsemble` | "EFFECT_INSTRUMENT_MUTE_SCORE_ENSEMBLE" |
| +0x550 | `CString` | `m_strEffectInstrumentP`<br>`layDirectExpensive` | "EFFECT_INSTRUMENT_PLAY_DIRECT_EXPENSIVE" |
| +0x558 | `CString` | `m_strEffectInstrumentP`<br>`layScoreSoloExpensive` | "EFFECT_INSTRUMENT_PLAY_SCORE_SOLO_EXPENSIVE" |
| +0x560 | `CString` | `m_strEffectInstrumentW`<br>`aitScoreEnsembleExpens`<br>`ive` | "EFFECT_INSTRUMENT_WAIT_SCORE_ENSEMBLE_EXPENSIVE" |
| +0x568 | `CString` | `m_strEffectInstrumentP`<br>`layScoreEnsembleExpens`<br>`ive` | "EFFECT_INSTRUMENT_PLAY_SCORE_ENSEMBLE_EXPENSIVE" |
| +0x570 | `CString` | `m_strEffectInstrumentM`<br>`uteDirectExpensive` | "EFFECT_INSTRUMENT_MUTE_DIRECT_EXPENSIVE" |
| +0x578 | `CString` | `m_strEffectInstrumentM`<br>`uteScoreSoloExpensive` | "EFFECT_INSTRUMENT_MUTE_SCORE_SOLO_EXPENSIVE" |
| +0x580 | `CString` | `m_strEffectInstrumentM`<br>`uteScoreEnsembleExpens`<br>`ive` | "EFFECT_INSTRUMENT_MUTE_SCORE_ENSEMBLE_EXPENSIVE" |
| +0x588 | `CString` | `m_strEffectInstrumentStartMusic` | "EFFECT_INSTRUMENT_START_MUSIC" |
| +0x590 | `CString` | `m_strEffectInstrumentStopMusic` | "EFFECT_INSTRUMENT_STOP_MUSIC" |
| +0x598 | `CString` | `m_strEffectInstrumentC`<br>`oncertFirework` | "EFFECT_INSTRUMENT_CONCERT_FIREWORK" |
| +0x5a0 | `CString` | `m_strEffectSummonPortal` | "EFFECT_SUMMON_PORTAL" |
| +0x5a8 | `CString` | `m_strMusicScorePremiumShopSample` | "MUSIC_SCORE_PREMIUM_SHOP_SAMPLE" |
| +0x5b0 | `CString` | `m_strEffectAdventureLevelUp` | "EFFECT_ADVENTURE_LEVEL_UP" |
| +0x5b8 | `CString` | `m_strAllianceSidePopupIllust[10]` | [1..9]<br>"allinace_sidepopup_illust_{0}" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CommonResource` | `0x140cc3a80` | `virtual ~CommonResource(`<br>`)` |

### Vftable `0x142e1c780` · subobject +0x0 · 1 slots

COL `0x14326c5c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cca590` | `CommonResource::~CommonResource` | yes |

### Vftable `0x142e1c790` · subobject +0x8 · 1 slots

COL `0x14326c678` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cca500` | `CommonResource::~CommonResource` | yes |

Vftable symbol(s): `??_7CommonResource@@6B?$TSingleton@VCommonResource@@@@@`, `??_7CommonResource@@6B?$CValidData@VCommonResource@@@@@`

## ConditionContext

**struct** · size 0x8 (pin) · vftable `0x142f555e8` · source `src/ms2/placeholder/questcondition.h:8` · status partial

RTTI `ConditionContext` · TD `0x143a94398` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `FUN_1402a90e0` | - | `virtual int FUN_1402a90e0() = 0` |

### Vftable `0x142f555e8` · subobject +0x0 · 1 slots

COL `0x1432b1860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7ConditionContext@@6B@`

## ConditionUserFindContext

**struct** · size 0x48 (pin) · bases `ConditionContext` (source) · vftable `0x142f555f8` · source `src/ms2/placeholder/questcondition.h:13` · status full

RTTI `ConditionUserFindContext` · TD `0x143a943c0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ConditionContext` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_user` |  |
| +0x10 | `unsigned short` | `m_level` |  |
| - | `int m_targetKind, m_myKind, m_job, m_gender,` | `m_24` |  |
| +0x28 | `ATL::CAtlArray<unsigned>` | `m_skills` |  |

### Vftable `0x142f555f8` · subobject +0x0 · 1 slots

COL `0x1432b18d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402a90e0` | `ConditionUserFindContext::FUN_1402a90e0` | - |

Vftable symbol(s): `??_7ConditionUserFindContext@@6B@`

## ConfigParser

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/placeholder/fontconfigparser.h:22` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Scaleform::WStringBuffer` | `Buffer` |  |
| +0x20 | `int` | `Pos` |  |
| +0x24 | `unsigned` | `Line` |  |
| +0x28 | `Scaleform::String` | `ParentPath` |  |

*Nested types:* `Token`, `TokenLine`

## COnlinePatchFileBuffer

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d30640` · source `src/ms2/placeholder/conlinepatchfilebuffer.h:5` · status partial

RTTI `and` · TD `0x143a57d80` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // COnlinePatchFileBuffer: RTTI and allocation at 14038bf20; fields from ctor 14038e1b0.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `name` |  |
| - | `void*` | `data` |  |
| +0x28 | `unsigned __int64` | `size` |  |
| - | `CString` | `digest` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~COnlinePatchFileBuffer` | - | `virtual`<br>`~COnlinePatchFileBuffer(`<br>`)` |

### Vftable `0x142d30640` · subobject +0x0 · 1 slots

COL `0x14322ef38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fb50` | `COnlinePatchFileBuffer::`<br>`~COnlinePatchFileBuffer` | yes |

Vftable symbol(s): `??_7COnlinePatchFileBuffer@@6B@`

## COnlinePatchFileContext

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142dcd938` · source `src/ms2/placeholder/conlinepatchfilecontext.h:9` · status partial

RTTI `COnlinePatchFileContext` · TD `0x143a6b748` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // conlinepatchfilecontext.h - PLACEHOLDER for COnlinePatchFileContext (RTTI .?AVCOnlinePatchFileContext@@, 0x40 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strPath` |  |
| +0x20 | `char*` | `m_pData` | operator new[](m_nSize) |
| +0x28 | `unsigned __int64` | `m_nSize` |  |
| +0x30 | `unsigned __int64` | `m_nReceived` |  |
| +0x38 | `CString` | `m_strDigest` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~COnlinePatchFileContext` | `0x140a87080` | `virtual`<br>`~COnlinePatchFileContext(`<br>`)` |

### Vftable `0x142dcd938` · subobject +0x0 · 1 slots

COL `0x14325b368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a87600` | `COnlinePatchFileContext::`<br>`~COnlinePatchFileContext` | yes |

Vftable symbol(s): `??_7COnlinePatchFileContext@@6B@`

## COnlinePatchManagerCli

**class** · size 0x30 (pin) · bases `TSingleton<COnlinePatchManagerCli>` (source) · vftable `0x142dcd958` · source `src/ms2/placeholder/conlinepatchmanagercli.h:20` · status partial

RTTI `COnlinePatchManagerCli` · TD `0x143a6b778` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // conlinepatchmanagercli.h - PLACEHOLDER for COnlinePatchManagerCli (RTTI .?AVCOnlinePatchManagerCli@@, 0x30 bytes). NOT an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`COnlinePatchManagerCli>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::list<CString>` | `m_files` | paths still to download |
| +0x18 | `std::map<CString, MS2Ptr<`<br>`COnlinePatchFileContext>>` | `m_contexts` |  |
| +0x28 | `int` | `m_nState` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~COnlinePatchManagerCli` | `0x140a84910` | `virtual`<br>`~COnlinePatchManagerCli(`<br>`)` |

### Vftable `0x142dcd958` · subobject +0x0 · 1 slots

COL `0x14325b3e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a87640` | `COnlinePatchManagerCli::`<br>`~COnlinePatchManagerCli` | yes |

Vftable symbol(s): `??_7COnlinePatchManagerCli@@6B@`

## CooltimeManager

**class** · size 0x30 (pin) · bases `TSingleton<CooltimeManager>`, `CValidData<CooltimeManager>` (source) · vftable `0x142dc6988` (base subobject) · source `src/ms2/placeholder/cooltimemanager.h:12` · status partial

RTTI `CooltimeManager` · TD `0x143a6ab38` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // cooltimemanager.h - PLACEHOLDER for CooltimeManager (RTTI .?AVCooltimeManager@@, 0x30 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CooltimeManager>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CooltimeManager>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab6720 |
| +0x10 | `std::map<unsigned,`<br>`unsigned>` | `m_ticks` | cooltimeID -> cooltimeTick |
| +0x20 | `std::map<unsigned,`<br>`unsigned>` | `m_ready` | cooltimeID -> time it is<br>usable again |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CooltimeManager` | - | `virtual ~CooltimeManager()` |

### Vftable `0x142dc6988` · subobject +0x0 · 1 slots

COL `0x143259820` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a42270` | `CooltimeManager::~CooltimeManager` | yes |

### Vftable `0x142dc6998` · subobject +0x8 · 1 slots

COL `0x143259970` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a421d8` | `CooltimeManager::~CooltimeManager` | yes |

Vftable symbol(s): `??_7CooltimeManager@@6B?$TSingleton@VCooltimeManager@@@@@`, `??_7CooltimeManager@@6B?$CValidData@VCooltimeManager@@@@@`

## COptimizer

**class** · size 0xa8 (pin) · bases `TSingleton<COptimizer>` (source) · vftable `0x142f45c28` · source `src/ms2/placeholder/coptimizer.h:13` · status partial

RTTI `COptimizer` · TD `0x143a91bd8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // COptimizer (RTTI, size 0xa8; ctor 0x14161b900, ?\optimizer.cpp 0x14161b8c0-0x1416252b0). Heap-only singleton:

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`COptimizer>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `int` | `ms_nModelCulling` | model node culling<br>enabled |
| +0x08 | `std::set<unsigned`<br>`__int64>` | `m_players` |  |
| +0x18 | `std::set<egf::`<br>`EntityID>` | `m_suppress` |  |
| +0x28 | `unsigned __int64` | `m_nTotalMemory` | physical MB |
| +0x30 | `float` | `m_fMemoryTime` |  |
| +0x34 | `float` | `m_fUpdateTime` |  |
| +0x38 | `int` | `preloadMode` | mode flags (2 party, 4<br>guild, 8 nearest) |
| +0x3c | `int` | `m_nSuppressed` |  |
| +0x40 | `int` | `m_nEnabled` |  |
| +0x44 | `int` | `m_nMode` |  |
| +0x48 | `int` | `m_nLimit` |  |
| +0x50 | `std::map<unsigned`<br>`__int64, Entry>` | `m_selected` |  |
| +0x60 | `float` | `m_fFrameLimit` |  |
| +0x64 | `int` | `m_nFrameDelay` |  |
| +0x68 | `int` | `m_nUpdateOn` |  |
| +0x6c | `int` | `m_nUpdateOn2` |  |
| +0x70 | `int` | `m_nStartTick` |  |
| +0x74 | `int` | `m_nFirstLoadTick` |  |
| +0x78 | `Unk_IntervalTimer` | `m_sampleTimer` |  |
| +0x80 | `std::vector<float>` | `m_samples` |  |
| +0x98 | `unsigned __int64` | `m_nSampleCount` |  |
| +0xa0 | `int` | `m_nSampleCycle` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~COptimizer` | - | `virtual ~COptimizer()` |

### Vftable `0x142f45c28` · subobject +0x0 · 1 slots

COL `0x1432aca30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141622750` | `COptimizer::~COptimizer` | yes |

Vftable symbol(s): `??_7COptimizer@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:169`

*Nested types:* `Entry`

## CostumeSet

**class** · size 0xb0 (pin) · bases `CPtred` (source) · vftable `0x142d589a0` · source `src/ms2/placeholder/costumeset.h:13` · status partial

RTTI `CostumeSet` · TD `0x143a5d060` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // costumeset.h - CostumeSet (RTTI .?AVCostumeSet@@, 0xb0 bytes, base CPtred): one row of Table/CostumeSet.xml. NOT an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nSetId` | "id" of the <costumeSet> |
| +0x20 | `CostumeSlotMap` | `m_mapSlotItems` | slot index -> item id<br>("slot_N" attributes) |
| +0x68 | `CostumeSlotMap` | `m_mapTransparency` | slot -> Transparency constant<br>(from "transparencySlots") |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CostumeSet` | `0x140535c80` | `virtual ~CostumeSet()` |

### Vftable `0x142d589a0` · subobject +0x0 · 1 slots

COL `0x14323b1b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140537150` | `CostumeSet::~CostumeSet` | yes |

Vftable symbol(s): `??_7CostumeSet@@6B@`

## CostumeSetTable

**class** · size 0xe0 (pin) · bases `TSingleton<CostumeSetTable>`, `CValidData<CostumeSetTable>` (source) · vftable `0x142d589d0` (base subobject) · source `src/ms2/placeholder/costumesettable.h:20` · status partial

RTTI `CostumeSetTable` · TD `0x143a5d038` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // costumesettable.h - CostumeSetTable (RTTI .?AVCostumeSetTable@@, 0xe0 bytes): Table/CostumeSet.xml, the costume sets

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CostumeSetTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CostumeSetTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143aaf320 |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `MS2Ptr<CCacheData>` | `m_cache` |  |
| +0x50 | `ATL::CAtlMap<unsigned,`<br>`CostumeSetPtr>` | `m_sets[2]` | by gender (0, 1) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CostumeSetTable` | `0x140535f80` | `virtual ~CostumeSetTable(`<br>`)` |

### Vftable `0x142d589d0` · subobject +0x0 · 1 slots

COL `0x14323b230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140537190` | `CostumeSetTable::~CostumeSetTable` | yes |

### Vftable `0x142d589e0` · subobject +0x8 · 1 slots

COL `0x14323b380` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140537030` | `CostumeSetTable::~CostumeSetTable` | yes |

Vftable symbol(s): `??_7CostumeSetTable@@6B?$TSingleton@VCostumeSetTable@@@@@`, `??_7CostumeSetTable@@6B?$CValidData@VCostumeSetTable@@@@@`

## CoupleEmotionAnimInfo

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable `0x142de5930` · source `src/ms2/placeholder/statecoupleemotion.h:62` · status full

RTTI `CoupleEmotionAnimInfo` · TD `0x143a6e590` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_bLoop` | the row's <pair>_loop |
| - | `char` | `m_pad_19[7]` |  |
| +0x20 | `CString` | `m_strTeleportEffect` | the row's<br>teleport_effect |
| +0x28 | `CString` | `m_strOwnerNode` | node name of the first<br>actor ("A" / "B") |
| +0x30 | `CString` | `m_strPeerNode` | node name of the<br>second actor |
| +0x38 | `std::vector<`<br>`CString>` | `m_aniNames` | partner's animation<br>names |
| +0x50 | `std::vector<`<br>`CString>` | `m_nifPaths` | one nif per animation |
| +0x68 | `float` | `m_fStartTime` | clock at which the<br>current nif was<br>started |
| +0x6c | `float` | `m_fDuration` | longest controller of<br>the owner node |
| +0x70 | `NiAVObjectPtr` | `m_spNifRoot` | scene root of the<br>loaded nif |
| +0x78 | `NiNodePtr` | `m_spOwnerNode` | node named<br>m_strOwnerNode |
| +0x80 | `NiNodePtr` | `m_spPeerNode` | node named<br>m_strPeerNode |
| +0x88 | `NiNodePtr` | `m_spCenterNode` | "Eff_center" (falls<br>back to the owner<br>node) |
| +0x90 | `Unk_TargetPtr` | `m_spTarget` |  |

### Vftable `0x142de5930` · subobject +0x0 · 1 slots

COL `0x1432625a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b86040` | `CoupleEmotionAnimInfo::`<br>`~CoupleEmotionAnimInfo` | - |

Vftable symbol(s): `??_7CoupleEmotionAnimInfo@@6B@`

## COutPacket

**class** · size 0x38 (pin) · bases `COutputStream` (source) · vftable `0x142cf27e8` · source `src/ms2/placeholder/coutpacket.h:19` · status full

RTTI `COutPacket` · TD `0x143a54e00` · 1 RTTI vftables, 17 slots · 17 recovered slots · flags: rtti-vftables

> // coutpacket.h - COutPacket (RTTI .?AVCOutPacket@@, base COutputStream, vftable 0x142cf27e8, 17 slots).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `COutputStream` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `unsigned` | `m_nSequence` |  |
| +0x0c | `unsigned` | `m_nLength` | write cursor / payload length |
| +0x10 | `int` | `m_nFlag` | (ctor argument 2) |
| +0x14 | `int` | `m_n14` |  |
| +0x18 | `Unk_PodArray<char>` | `m_aBuffer` | (data, count, alloc, grow) |

### Vftable `0x142cf27e8` · subobject +0x0 · 17 slots

COL `0x143228060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140710710` | `COutPacket::WriteBool` | - |
| 1 | `0x14020ac70` | `COutPacket::Encode1` | - |
| 2 | `0x14020ad10` | `COutPacket::Encode2` | - |
| 3 | `0x14020adb0` | `COutPacket::Encode4` | - |
| 4 | `0x14020ae50` | `COutPacket::Encode8` | - |
| 5 | `0x14020b450` | `COutPacket::WriteFloat` | - |
| 6 | `0x14020afc0` | `COutPacket::WriteUnicodeStringA` | - |
| 7 | `0x14020b090` | `COutPacket::WriteString` | - |
| 8 | `0x14020b1e0` | `COutPacket::WriteUnicodeString` | - |
| 9 | `0x14020aef0` | `COutPacket::WriteBytes` | - |
| 10 | `0x14020b2c0` | `COutPacket::WriteVector3` | - |
| 11 | `0x14020b2f0` | `COutPacket::WriteVector3Short` | - |
| 12 | `0x14020b510` | `COutPacket::WriteShortX10` | - |
| 13 | `0x14020b4d0` | `COutPacket::WriteShortX100` | - |
| 14 | `0x14020b550` | `COutPacket::WriteShortScaled` | - |
| 15 | `0x14020b5a0` | `COutPacket::WriteShortDiv10` | - |
| 16 | `0x14020b5e0` | `COutPacket::WriteShortDivScaled` | - |

Vftable symbol(s): `??_7COutPacket@@6B@`

## CPacketBuffer

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d81088` · source `src/ms2/placeholder/cpacketbuffer.h:7` · status partial

RTTI `and` · TD `0x143a621b0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CPacketBuffer: RTTI and commonfiles\packet.cpp layout; names inferred. A reference counted view of received or

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `_WSABUF` | 24 | -1 | 0 | 0 | 77 | - |
| 3 | `CPtredAccessorBase` | 40 | -1 | 0 | 0 | 77 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_size` |  |
| +0x20 | `char*` | `m_data` |  |
| +0x28 | `Unk_SocketPtr<CPacketBuffer>` | `m_parent` | (pad, pointer) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPacketBuffer` | `0x1407132c0` | `virtual ~CPacketBuffer()` |

### Vftable `0x142d81088` · subobject +0x0 · 1 slots

COL `0x1432463a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407137f0` | `CPacketBuffer::~CPacketBuffer` | yes |

Vftable symbol(s): `??_7CPacketBuffer@@6B@`

## CPartyMember

**class** · size 0x3f8 (pin) · bases `CPtred` (source) · vftable `0x142f481e8` · source `src/ms2/placeholder/cpartymember.h:7` · status partial

RTTI `CPartyMember` · TD `0x143a92540` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `index` |  |
| - | `int` | `role` |  |
| - | `int` | `leader` |  |
| - | `bool` | `offline` |  |
| +0x28 | `Unk_UserProxy` | `user` |  |
| +0x378 | `Unk_LockedIntMap` | `counters` |  |
| +0x3f0 | `int` | `readyState` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPartyMember` | - | `virtual ~CPartyMember()` |

### Vftable `0x142f481e8` · subobject +0x0 · 1 slots

COL `0x1432ad8c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141637d10` | `CPartyMember::~CPartyMember` | yes |

Vftable symbol(s): `??_7CPartyMember@@6B@`

## CPCEffectDummy

**class** · size 0x18 (pin) · bases `TSingleton<CPCEffectDummy>` (source) · vftable `0x142f4cfa8` · source `src/ms2/placeholder/cpceffectdummy.h:14` · status full

RTTI `CPCEffectDummy` · TD `0x143a92870` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CPCEffectDummy>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<int, std::vector<`<br>`CEffectDummy> >` | `m_dummies` | rows by gender |

### Vftable `0x142f4cfa8` · subobject +0x0 · 1 slots

COL `0x1432ae238` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416875a0` | `CPCEffectDummy::~CPCEffectDummy` | - |

Vftable symbol(s): `??_7CPCEffectDummy@@6B@`

## CPet

**class** · size 0x10b0 (pin) · bases `CNpc` (source) · vftable `0x142dd98e0` (base subobject) · source `src/ms2/placeholder/cpet.h:22` · status partial

RTTI `CPet` · TD `0x143a6cd20` · 2 RTTI vftables, 136 slots · flags: vtable-base-only, rtti-vftables

> // cpet.h - shared declaration of CPet (efd RTTI "CPet", class id 0x06200074; derives CNpc; 0x10b0 bytes): the summoned /

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNpc` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `PCBase` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xf40 | `int` | `m_nPetId` |  |
| +0xf44 | `int` | `m_nF44` | = 1 |
| +0xf48 | `MS2Ptr<Unk_PetRow>` | `m_spRow` |  |
| +0xf58 | `CCPetInfoPacket::`<br>`Info` | `m_info` |  |
| +0x1030 | `Timer` | `m_timer1030` | (armed 1000 ms) |
| +0x1068 | `Unk_IntervalTimer` | `m_tm1068` |  |
| +0x1070 | `int` | `m_nKind` |  |
| +0x1078 | `unsigned __int64` | `m_nTamingPoint` |  |
| +0x1080 | `unsigned short` | `m_nGrade` |  |
| +0x1084 | `int` | `m_nGradeFx` | = 1 |
| +0x1088 | `int` | `m_nFxOther` | effect handle (other<br>user's trap area /<br>grade) |
| +0x108c | `int` | `m_nFxMax` | effect handle (max<br>point) |
| +0x1090 | `MS2Ptr<UITamingBar::`<br>`Entity>` | `m_spBar` |  |
| +0x10a0 | `int` | `m_nTargetId` |  |
| +0x10a4 | `int` | `m_nIdleMs` |  |
| +0x10a8 | `Unk_IntervalTimer` | `m_tm10a8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPet` | `0x140b0f840` | `virtual ~CPet()` |
| 16 | own | `vfunc_16` | `0x140b0fdf0` | `virtual void vfunc_16() override` |
| 52 | own | `vfunc_52` | `0x140b0ff40` | `virtual void vfunc_52(double`<br>`fTime) override` |
| 53 | own | `vfunc_53` | `0x140b0fb90` | `virtual void vfunc_53(float f)`<br>`override` |
| 58 | own | `vfunc_58` | `0x140b100f0` | `virtual int vfunc_58() override` |
| 89 | own | `vfunc_89` | `0x140b0fca0` | `virtual float vfunc_89()`<br>`override` |
| 97 | own | `vfunc_97` | `0x140b0f9d0` | `virtual float vfunc_97()`<br>`override` |
| 116 | own | `vfunc_116` | `0x140b0f9b0` | `virtual int vfunc_116() override` |
| 124 | own | `vfunc_124` | `0x140b0f930` | `virtual int vfunc_124(int`<br>`nNpcId) override` |
| 125 | own | `vfunc_125` | `0x140b0fe30` | `virtual void vfunc_125(int n)`<br>`override` |
| 126 | own | `vfunc_126` | `0x140b0f970` | `virtual void vfunc_126(int a,`<br>`int b) override` |
| 127 | own | `vfunc_127` | `0x140b11460` | `virtual int vfunc_127() override` |
| 128 | own | `vfunc_128` | `0x140b10140` | `virtual int vfunc_128() override` |
| 129 | own | `vfunc_129` | `0x140b11050` | `virtual MS2Ptr<UITamingBar::`<br>`Entity> vfunc_129()` |

### Vftable `0x142dd98e0` · subobject +0x0 · 130 slots

COL `0x14325e938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x140b12500` | `CPet::TypeCast` | - |
| 5 | `0x140b124b0` | `CPet::TypeCast` | - |
| 6 | `0x140b12370` | `CPet::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140b12310` | `CPet::~CPet` | yes |
| 9 | `0x14166b470` | `PCBase::vfunc_9` | yes |
| 10 | `0x14108f0a0` | `CNpc::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x14108f710` | `CNpc::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14108fb00` | `CNpc::vfunc_14` | yes |
| 15 | `0x14166b990` | `PCBase::vfunc_15` | yes |
| 16 | `0x140b0fdf0` | `CPet::vfunc_16` | yes |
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
| 27 | `0x14108fc70` | `CNpc::vfunc_27` | yes |
| 28 | `0x14108fcb0` | `CNpc::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x141090cd0` | `CNpc::vfunc_32` | yes |
| 33 | `0x141097c40` | `CNpc::vfunc_33` | yes |
| 34 | `0x141098390` | `CNpc::vfunc_34` | yes |
| 35 | `0x141098940` | `CNpc::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x1410945c0` | `CNpc::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x14108fbb0` | `CNpc::vfunc_45` | yes |
| 46 | `0x14108fbe0` | `CNpc::vfunc_46` | yes |
| 47 | `0x14108fc10` | `CNpc::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x1410965d0` | `CNpc::vfunc_49` | yes |
| 50 | `0x141095bd0` | `CNpc::vfunc_50` | yes |
| 51 | `0x141096340` | `CNpc::vfunc_51` | yes |
| 52 | `0x140b0ff40` | `CPet::vfunc_52` | yes |
| 53 | `0x140b0fb90` | `CPet::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x14166c7d0` | `PCBase::vfunc_57` | yes |
| 58 | `0x140b100f0` | `CPet::vfunc_58` | yes |
| 59 | `0x14166c800` | `PCBase::vfunc_59` | yes |
| 60 | `0x14166c9b0` | `PCBase::vfunc_60` | yes |
| 61 | `0x14166ca00` | `PCBase::vfunc_61` | yes |
| 62 | `0x14166ca10` | `PCBase::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x14108fd90` | `CNpc::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x1410935b0` | `CNpc::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x141092d20` | `CNpc::vfunc_68` | yes |
| 69 | `0x141094640` | `CNpc::vfunc_69` | yes |
| 70 | `0x14108fd60` | `CNpc::vfunc_70` | yes |
| 71 | `0x14166fa30` | `PCBase::vfunc_71` | yes |
| 72 | `0x14166fa60` | `PCBase::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x14166fbf0` | `PCBase::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x141090bd0` | `CNpc::vfunc_77` | yes |
| 78 | `0x14108fdc0` | `CNpc::vfunc_78` | yes |
| 79 | `0x14108fe10` | `CNpc::vfunc_79` | yes |
| 80 | `0x14108fe90` | `CNpc::vfunc_80` | yes |
| 81 | `0x14166fe20` | `PCBase::vfunc_81` | yes |
| 82 | `0x141090030` | `CNpc::vfunc_82` | yes |
| 83 | `0x1410903b0` | `CNpc::vfunc_83` | yes |
| 84 | `0x1410902f0` | `CNpc::vfunc_84` | yes |
| 85 | `0x1410904c0` | `CNpc::vfunc_85` | yes |
| 86 | `0x14166ff60` | `PCBase::vfunc_86` | yes |
| 87 | `0x14166ffa0` | `PCBase::vfunc_87` | yes |
| 88 | `0x14166ffe0` | `PCBase::vfunc_88` | yes |
| 89 | `0x140b0fca0` | `CPet::vfunc_89` | yes |
| 90 | `0x1410909a0` | `CNpc::vfunc_90` | yes |
| 91 | `0x141670cd0` | `PCBase::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x141671620` | `PCBase::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x140b0f9d0` | `CPet::vfunc_97` | yes |
| 98 | `0x141090950` | `CNpc::vfunc_98` | yes |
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
| 111 | `0x141090620` | `CNpc::vfunc_111` | yes |
| 112 | `0x141090740` | `CNpc::vfunc_112` | yes |
| 113 | `0x141090820` | `CNpc::vfunc_113` | yes |
| 114 | `0x140a4ffb0` | `PCBase::vfunc_114` | - |
| 115 | `0x141090850` | `CNpc::vfunc_115` | yes |
| 116 | `0x140b0f9b0` | `CPet::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x1416752f0` | `PCBase::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x141676b90` | `PCBase::vfunc_120` | yes |
| 121 | `0x1416773f0` | `PCBase::vfunc_121` | yes |
| 122 | `0x1416781c0` | `PCBase::vfunc_122` | yes |
| 123 | `0x1410905c0` | `CNpc::vfunc_123` | yes |
| 124 | `0x140b0f930` | `CPet::vfunc_124` | yes |
| 125 | `0x140b0fe30` | `CPet::vfunc_125` | yes |
| 126 | `0x140b0f970` | `CPet::vfunc_126` | yes |
| 127 | `0x140b11460` | `CPet::vfunc_127` | yes |
| 128 | `0x140b10140` | `CPet::vfunc_128` | yes |
| 129 | `0x140b11050` | `CPet::vfunc_129` | yes |

### Vftable `0x142dd9cf8` · subobject +0x8 · 6 slots

COL `0x14325ea58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b12300` | `CPet::~CPet` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7CPet@@6BIBase@efd@@@`, `??_7CPet@@6BCallbackObject@NiActorManager@@@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:882`

## CPetData

**class** · size 0xd0 (pin) · bases `CPtred` (source) · vftable `0x142d82d60` · source `src/ms2/placeholder/cpetdatatable.h:21` · status partial

RTTI `CPetData` · TD `0x143a623a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // cpetdatatable.h - CPetData (RTTI .?AVCPetData@@, 0xd0 bytes) and CPetDataTable (RTTI .?AVCPetDataTable@@, 0x130 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | "type" |
| +0x1c | `bool` | `m_bEnablePetExtraction` | "enablePetExtraction" |
| +0x1d | `bool` | `m_bCollectPreview` | "isCollectPreview"<br>(default true) |
| +0x20 | `unsigned int` | `m_nCollectGroupId` | "collectGroupId" |
| +0x24 | `unsigned int` | `m_nTamingGroupId` | "tamingGroupID" |
| +0x28 | `ATL::CAtlArray<`<br>`CStringA>` | `m_tamingAiPresets` | "tamingAiPresets" |
| +0x48 | `ATL::CAtlMap<int,`<br>`unsigned short>` | `m_passiveSkills` | "passiveSkillId" -><br>"passiveSkillLevel" |
| +0x90 | `float` | `m_fWarpDistance` | "warpDistance" (1500) |
| +0x94 | `float` | `m_fTraceDistance` | "traceDistance" (300) |
| +0x98 | `float` | `m_fBattleTraceDistance` | "battleTraceDistance"<br>(600) |
| +0x9c | `float` | `m_fNameTagOffsetY` | "nameTagOffsetY" |
| +0xa0 | `unsigned int` | `m_nSlotNum` | "slotNum" |
| +0xa4 | `unsigned short` | `m_nOptionLevel` | "optionLevel" |
| +0xa8 | `float` | `m_fConstantOptionFactor` | "constantOptionFactor" |
| +0xac | `unsigned int` | `m_nItemIds` | "itemIDs" |
| +0xb0 | `std::vector<std::`<br>`pair<unsigned int,`<br>`unsigned short> >` | `m_additionalEffects` | "additionalEffectID/Level" |
| +0xc8 | `unsigned int` | `m_nId` | "code" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPetData` | `0x1407282b0` | `virtual ~CPetData()` |

### Vftable `0x142d82d60` · subobject +0x0 · 1 slots

COL `0x143246a10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140729c00` | `CPetData::~CPetData` | yes |

Vftable symbol(s): `??_7CPetData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:319`

## CPetDataTable

**class** · size 0x130 (pin) · bases `TSingleton<CPetDataTable>`, `CValidData<CPetDataTable>`, `CCacheData` (source) · vftable `0x142d82d90` (base subobject) · source `src/ms2/placeholder/cpetdatatable.h:52` · status partial

RTTI `CPetData` · TD `0x143a623c0` · 3 RTTI vftables, 3 slots · flags: vtable-base-only, rtti-vftables

> // cpetdatatable.h - CPetData (RTTI .?AVCPetData@@, 0xd0 bytes) and CPetDataTable (RTTI .?AVCPetDataTable@@, 0x130 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CPetDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CPetDataTable>` | 8 | -1 | 0 | 0 | 64 | yes |
| 3 | `CCacheData` | 16 | -1 | 0 | 1 | 64 | yes |
| 4 | `CPtred` | 16 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `ATL::CAtlMap<unsigned`<br>`int, PetPtr>` | `m_pets` | by pet id |
| +0xb0 | `CPetCollectTable` | `m_collect` |  |
| +0xe8 | `ATL::CAtlMap<CStringA,`<br>`PetPtr, ATL::`<br>`CStringElementTraits<`<br>`CStringA> >` | `m_petsByKfm` | taming pets by model kfm |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPetDataTable` | `0x140728970` | `virtual ~CPetDataTable()` |

### Vftable `0x142d82d90` · subobject +0x0 · 1 slots

COL `0x143246a90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140729c40` | `CPetDataTable::~CPetDataTable` | yes |

### Vftable `0x142d82da0` · subobject +0x8 · 1 slots

COL `0x143246c40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140729ae0` | `CPetDataTable::~CPetDataTable` | yes |

### Vftable `0x142d82db0` · subobject +0x10 · 1 slots

COL `0x143246c68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140729aec` | `CPetDataTable::~CPetDataTable` | yes |

Vftable symbol(s): `??_7CPetDataTable@@6B?$TSingleton@VCPetDataTable@@@@@`, `??_7CPetDataTable@@6B?$CValidData@VCPetDataTable@@@@@`, `??_7CPetDataTable@@6BCCacheData@@@`

## CPetInventory

**class** · size 0x88 (pin) · vftable unknown · source `src/ms2/placeholder/cpetmanager.h:25` · status full

RTTI `CPetManager` · flags: assumed-names

> // cpetmanager.h - PLACEHOLDER for CPetManager (RTTI .?AVCPetManager@@, 0x198 bytes) and CPetInventory (0x88 bytes, the

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `ItemMap` | `m_items` |  |
| +0x60 | `ItemArray` | `m_slots` |  |
| +0x80 | `int` | `m_n80` |  |

## CPetManager

**class** · size 0x198 (pin) · bases `TSingleton<CPetManager>` (source) · vftable `0x142e14348` · source `src/ms2/placeholder/cpetmanager.h:82` · status partial

RTTI `CPetManager` · TD `0x143a73320` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cpetmanager.h - PLACEHOLDER for CPetManager (RTTI .?AVCPetManager@@, 0x198 bytes) and CPetInventory (0x88 bytes, the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CPetManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `__int64` | `m_8` |  |
| +0x10 | `__int64` | `m_nSummonUid` | the summoned pet's item<br>uid |
| +0x18 | `CPetInventory` | `m_inv` |  |
| +0xa0 | `Unk_PetManagerEmpty` | `m_a0` |  |
| +0xa8 | `CCPetInfoPacket::Info` | `m_info` |  |
| +0x180 | `std::map<unsigned`<br>`long, long>` | `m_counts` |  |
| +0x190 | `int` | `m_nAuto` | (1) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPetManager` | `0x140c89570` | `virtual ~CPetManager()` |

### Vftable `0x142e14348` · subobject +0x0 · 1 slots

COL `0x14326a3e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c8da70` | `CPetManager::~CPetManager` | yes |

Vftable symbol(s): `??_7CPetManager@@6B@`

## CPhysXError

**class** · size 0x8 (pin) · bases `NxUserOutputStream` (source) · vftable `0x142f4d1d8` · source `src/ms2/placeholder/physxerror.h:9` · status partial

RTTI `CPhysXError` · TD `0x143a92900` · 1 RTTI vftables, 4 slots · flags: assumed-names, no-fields, rtti-vftables

> // physxerror.h - PLACEHOLDER for CPhysXError (RTTI .?AVCPhysXError@@, base NxUserOutputStream): the game's PhysX

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxUserOutputStream` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPhysXError` | `0x141688a30` | `virtual ~CPhysXError(`<br>`)` |
| 1 | own | `reportError` | - | `virtual void`<br>`reportError(`<br>`NxErrorCode code,`<br>`const char* message,`<br>`const char* file, int`<br>`line)` |
| 2 | own | `reportAssertViolation` | - | `virtual`<br>`NxAssertResponse`<br>`reportAssertViolation(`<br>`const char* message,`<br>`const char* file, int`<br>`line)` |
| 3 | own | `print` | - | `virtual void print(`<br>`const char* message)` |

### Vftable `0x142f4d1d8` · subobject +0x0 · 4 slots

COL `0x1432ae3a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141688a60` | `CPhysXError::reportError` | yes |
| 1 | `0x141688f50` | `CPhysXError::reportAssertViolation` | yes |
| 2 | `0x141689040` | `CPhysXError::print` | yes |
| 3 | `0x141689100` | `CPhysXError::~CPhysXError` | yes |

Vftable symbol(s): `??_7CPhysXError@@6B@`

## CPlatformProxy

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142da59d8` · source `src/ms2/placeholder/cplatformproxy.h:7` · status partial

RTTI `CPlatformProxy` · TD `0x143a675e0` · 1 RTTI vftables, 62 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_20,` | `m_24` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPlatformProxy` | - | `virtual ~CPlatformProxy() =`<br>`default` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`CPlatformProxy *p)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`COutputStream &s)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`CInputStream &s)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`COutputStream &s)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(CInPacket`<br>`&p)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(void *p)` |
| 8 | own | `vfunc_8` | - | `virtual __int64 vfunc_8() = 0` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(__int64`<br>`p) = 0` |
| 10 | own | `vfunc_10` | - | `virtual CString vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(CString`<br>`p)` |
| 12 | own | `vfunc_12` | - | `virtual int vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(int p)` |
| 14 | own | `vfunc_14` | - | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(int p)` |
| 16 | own | `vfunc_16` | - | `virtual int vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17(int p)` |
| 18 | own | `vfunc_18` | - | `virtual __int64 vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(__int64`<br>`p)` |
| 20 | own | `vfunc_20` | - | `virtual int vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(int p)` |
| 22 | own | `vfunc_22` | - | `virtual int vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(int p)` |
| 24 | own | `vfunc_24` | - | `virtual float vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(float p)` |
| 26 | own | `vfunc_26` | - | `virtual int vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27(int p)` |
| 28 | own | `vfunc_28` | - | `virtual __int64 vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29(__int64`<br>`p)` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual int vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(int p)` |
| 33 | own | `vfunc_33` | - | `virtual __int64 vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34(__int64`<br>`p)` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36(int p)` |
| 37 | own | `vfunc_37` | - | `virtual int vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual int vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39(int p)` |
| 40 | own | `vfunc_40` | - | `virtual CString vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41(CString`<br>`p)` |
| 42 | own | `vfunc_42` | - | `virtual float vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43(float p)` |
| 44 | own | `vfunc_44` | - | `virtual __int64 vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45(__int64`<br>`p)` |
| 46 | own | `vfunc_46` | - | `virtual int vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47(int p)` |
| 48 | own | `vfunc_48` | - | `virtual CString vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49(CString`<br>`p)` |
| 50 | own | `vfunc_50` | - | `virtual __int64 vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51(__int64`<br>`p)` |
| 52 | own | `vfunc_52` | - | `virtual __int64 vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53(__int64`<br>`p)` |
| 54 | own | `vfunc_54` | - | `virtual int vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55(int p)` |
| 56 | own | `vfunc_56` | - | `virtual __int64 vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57(__int64`<br>`p)` |
| 58 | own | `vfunc_58` | - | `virtual CString vfunc_58() = 0` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(CString`<br>`p) = 0` |
| 60 | own | `vfunc_60` | - | `virtual int vfunc_60() = 0` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61(int p) =`<br>`0` |

### Vftable `0x142da59d8` · subobject +0x0 · 62 slots

COL `0x143250fd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f2ab0` | `CPlatformProxy::~CPlatformProxy` | yes |
| 1 | `0x1408e7100` | `CPlatformProxy::vfunc_1` | yes |
| 2 | `0x1408e7140` | `CPlatformProxy::vfunc_2` | yes |
| 3 | `0x1408e7180` | `CPlatformProxy::vfunc_3` | yes |
| 4 | `0x1408e71d0` | `CPlatformProxy::vfunc_4` | yes |
| 5 | `0x1408f2f40` | `CPlatformProxy::vfunc_5` | yes |
| 6 | `0x1408f2e30` | `CPlatformProxy::vfunc_6` | yes |
| 7 | `0x1408f4660` | `CPlatformProxy::vfunc_7` | yes |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x1408f3790` | `CPlatformProxy::vfunc_10` | yes |
| 11 | `0x1408f4410` | `CPlatformProxy::vfunc_11` | yes |
| 12 | `0x1408f35d0` | `CPlatformProxy::vfunc_12` | yes |
| 13 | `0x1408f4280` | `CPlatformProxy::vfunc_13` | yes |
| 14 | `0x1408f3560` | `CPlatformProxy::vfunc_14` | yes |
| 15 | `0x1408f4230` | `CPlatformProxy::vfunc_15` | yes |
| 16 | `0x1408f3830` | `CPlatformProxy::vfunc_16` | yes |
| 17 | `0x1408f44f0` | `CPlatformProxy::vfunc_17` | yes |
| 18 | `0x1408f3530` | `CPlatformProxy::vfunc_18` | yes |
| 19 | `0x1408f41e0` | `CPlatformProxy::vfunc_19` | yes |
| 20 | `0x1408f33e0` | `CPlatformProxy::vfunc_20` | yes |
| 21 | `0x1408f4080` | `CPlatformProxy::vfunc_21` | yes |
| 22 | `0x1408f31b0` | `CPlatformProxy::vfunc_22` | yes |
| 23 | `0x1408f3d80` | `CPlatformProxy::vfunc_23` | yes |
| 24 | `0x1408f3300` | `CPlatformProxy::vfunc_24` | yes |
| 25 | `0x1408f3fa0` | `CPlatformProxy::vfunc_25` | yes |
| 26 | `0x1408f3a50` | `CPlatformProxy::vfunc_26` | yes |
| 27 | `0x1408f40c0` | `CPlatformProxy::vfunc_27` | yes |
| 28 | `0x1408f3400` | `CPlatformProxy::vfunc_28` | yes |
| 29 | `0x1408f4090` | `CPlatformProxy::vfunc_29` | yes |
| 30 | `0x1408f3af0` | `CPlatformProxy::vfunc_30` | yes |
| 31 | `0x1408f3a70` | `CPlatformProxy::vfunc_31` | yes |
| 32 | `0x1408f4100` | `CPlatformProxy::vfunc_32` | yes |
| 33 | `0x1408f3420` | `CPlatformProxy::vfunc_33` | yes |
| 34 | `0x1408f40d0` | `CPlatformProxy::vfunc_34` | yes |
| 35 | `0x1408f3b00` | `CPlatformProxy::vfunc_35` | yes |
| 36 | `0x1408f4680` | `CPlatformProxy::vfunc_36` | yes |
| 37 | `0x1408f3a30` | `CPlatformProxy::vfunc_37` | yes |
| 38 | `0x1408f32e0` | `CPlatformProxy::vfunc_38` | yes |
| 39 | `0x1408f3f50` | `CPlatformProxy::vfunc_39` | yes |
| 40 | `0x1408f2fe0` | `CPlatformProxy::vfunc_40` | yes |
| 41 | `0x1408f3b90` | `CPlatformProxy::vfunc_41` | yes |
| 42 | `0x1408f3090` | `CPlatformProxy::vfunc_42` | yes |
| 43 | `0x1408f3c10` | `CPlatformProxy::vfunc_43` | yes |
| 44 | `0x1408f3110` | `CPlatformProxy::vfunc_44` | yes |
| 45 | `0x1408f3c80` | `CPlatformProxy::vfunc_45` | yes |
| 46 | `0x1408f3130` | `CPlatformProxy::vfunc_46` | yes |
| 47 | `0x1408f3cf0` | `CPlatformProxy::vfunc_47` | yes |
| 48 | `0x1408f3900` | `CPlatformProxy::vfunc_48` | yes |
| 49 | `0x1408f45b0` | `CPlatformProxy::vfunc_49` | yes |
| 50 | `0x1408f32d0` | `CPlatformProxy::vfunc_50` | yes |
| 51 | `0x1408f3f40` | `CPlatformProxy::vfunc_51` | yes |
| 52 | `0x1408f3860` | `CPlatformProxy::vfunc_52` | yes |
| 53 | `0x1408f4520` | `CPlatformProxy::vfunc_53` | yes |
| 54 | `0x1408f3160` | `CPlatformProxy::vfunc_54` | yes |
| 55 | `0x1408f3d20` | `CPlatformProxy::vfunc_55` | yes |
| 56 | `0x1408f3190` | `CPlatformProxy::vfunc_56` | yes |
| 57 | `0x1408f3d50` | `CPlatformProxy::vfunc_57` | yes |
| 58 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 59 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 60 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 61 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CPlatformProxy@@6B@`

## CPopupProfileImageData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142f4e748` · source `src/ms2/placeholder/cpopupprofileimageman.h:17` · status partial

RTTI `CPopupProfileImageData` · TD `0x143a92db8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CPopupProfileImageData (RTTI .?AVCPopupProfileImageData@@, 0x28 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned __int64` | `m_nId` |  |
| +0x20 | `int` | `m_nTime` |  |
| - | `int` | `m_pad_24` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPopupProfileImageData` | `0x141697eb0` | `virtual`<br>`~CPopupProfileImageData(`<br>`) = default` |

### Vftable `0x142f4e748` · subobject +0x0 · 1 slots

COL `0x1432aecd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141698080` | `CPopupProfileImageData::`<br>`~CPopupProfileImageData` | yes |

Vftable symbol(s): `??_7CPopupProfileImageData@@6B@`

## CPopupProfileImageMan

**class** · size 0x98 (pin) · bases `TSingleton<CPopupProfileImageMan>` (source) · vftable `0x142f4e768` · source `src/ms2/placeholder/cpopupprofileimageman.h:36` · status partial

RTTI `CPopupProfileImageMan` · TD `0x143a92de8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cpopupprofileimageman.h - PLACEHOLDER for CPopupProfileImageMan (RTTI .?AVCPopupProfileImageMan@@, 0x98 bytes) and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CPopupProfileImageMan>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `DataMap` | `m_pending` |  |
| +0x68 | `DataMap` | `m_shown` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPopupProfileImageMan` | `0x1416973a0` | `virtual`<br>`~CPopupProfileImageMan(`<br>`)` |

### Vftable `0x142f4e768` · subobject +0x0 · 1 slots

COL `0x1432aed50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416980c0` | `CPopupProfileImageMan::`<br>`~CPopupProfileImageMan` | yes |

Vftable symbol(s): `??_7CPopupProfileImageMan@@6B@`

## CPriortyCutting

**class** · size 0x18 (pin) · bases `IEquipmentCutting` (source) · vftable `0x142ec0598` · source `src/ms2/placeholder/cpriortycutting.h:30` · status partial

RTTI `CPriortyCutting` · TD `0x143a841f0` · 1 RTTI vftables, 3 slots · flags: assumed-names, rtti-vftables

> // cpriortycutting.h - PLACEHOLDER for IEquipmentCutting (RTTI, 0x10, vftable 0x142ec0578) and CPriortyCutting (RTTI,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IEquipmentCutting` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `Unk_CuttingTarget*` | `m_pTarget` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPriortyCutting` | `0x1411ff510` | `virtual ~CPriortyCutting(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1411ff540` | `virtual void vfunc_2()` |

### Vftable `0x142ec0598` · subobject +0x0 · 3 slots

COL `0x14328bc98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411ff740` | `CPriortyCutting::~CPriortyCutting` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1411ff540` | `CPriortyCutting::vfunc_2` | yes |

Vftable symbol(s): `??_7CPriortyCutting@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1411ff4c0_equipmentcuttinginterface.cpp:56`

## CProxyGameObject

**class** · size 0xe8 (pin) · bases `CPtred` (source) · vftable `0x142f54b78` · source `src/ms2/placeholder/cproxygameobject.h:38` · status partial

RTTI `CProxyGameObject` · TD `0x143a94320` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CProxyGameObject (RTTI .?AVCProxyGameObject@@, 0xe8 bytes, CPtred), the per-field-object proxy the world keeps.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<CPortal>` | `m_18` | ctor 0x1416c2ba0, dtor<br>0x140964a70 |
| +0x28 | `MS2Ptr<NpcDataCli>` | `m_28` | template data |
| +0x38 | `int` | `m_proxyId` | (object id) |
| - | `int` | `m_pad_3c` |  |
| - | `__int64` | `m_40` | owner character id<br>(scenestategame 0x7e) |
| - | `__int64` | `m_48` |  |
| - | `CString` | `m_50` |  |
| - | `CStringW` | `m_58` |  |
| - | `CStringW` | `m_60` |  |
| +0x68 | `int` | `kind` | initialized to zero at +68; party<br>member count tests it |
| +0x6c | `Vector3` | `m_6c` |  |
| - | `int` | `m_78` | template id |
| - | `int` | `m_7c` |  |
| - | `int` | `m_80` |  |
| - | `int` | `m_84` |  |
| +0x88 | `Unk_ProxyValue88` | `m_88` |  |
| +0xa4 | `int` | `m_a4` |  |
| - | `unsigned short` | `m_a8` |  |
| - | `int` | `m_ac` |  |
| - | `int` | `m_b0` |  |
| - | `unsigned` | `m_b4` |  |
| - | `int` | `m_b8` |  |
| - | `int` | `m_bc` |  |
| +0xc0 | `CStringW` | `m_c0` |  |
| - | `int` | `m_c8` |  |
| - | `int` | `m_cc` |  |
| +0xd0 | `Unk_ProxyValueD0` | `m_d0` |  |
| +0xdc | `unsigned char` | `m_dc` |  |
| - | `int` | `m_e0` |  |
| - | `int` | `m_e4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CProxyGameObject` | `0x1416c1f00` | `virtual`<br>`~CProxyGameObject()` |

### Vftable `0x142f54b78` · subobject +0x0 · 1 slots

COL `0x1432b1618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c2bc0` | `CProxyGameObject::~CProxyGameObject` | yes |

Vftable symbol(s): `??_7CProxyGameObject@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_2.cpp:132`, `src/ms2/client/ms2/uiminimapentity.cpp:104`, `src/ms2/client/ms2/uipartysearchdialog.cpp:72`, `src/ms2/client/ms2/worldservice_4.cpp:209`

## CPtred

**class** · size 0x18 (pin) · vftable `0x142ce54a0` · source `src/ms2/placeholder/cptred.h:23` · status full

RTTI `CPtred` · TD `0x143a537b0` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // cptred.h - CPtred (RTTI .?AVCPtred@@, vftable 0x142ce54a0, 1 slot), the intrusively reference-counted base of

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `long` | `m_nRef` | reference count |
| +0x10 | `void*` | `m_pad_10` | unknown (zeroed by the ctor) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPtred` | `0x140159b30` | `virtual ~CPtred()` |

### Vftable `0x142ce54a0` · subobject +0x0 · 1 slots

COL `0x143224ba0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140159b30` | `CPtred::~CPtred` | yes |

Vftable symbol(s): `??_7CPtred@@6B@`

## CPushControl

**class** · size 0x48 (pin) · bases `CHitControl` (source) · vftable `0x142f0c9d8` · source `src/ms2/placeholder/pushcontrol.h:13` · status partial

RTTI `CPushControl` · TD `0x143a8a390` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // pushcontrol.h - CPushControl (RTTI .?AVCPushControl@@, derives CHitControl : CPtred, 0x48 bytes): the knock-back mover

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CHitControl` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::Point3` | `m_kDir` | push direction (ZERO: not<br>pushing) |
| +0x24 | `float` | `m_fSpeed` |  |
| +0x28 | `float` | `m_f28` |  |
| +0x2c | `float` | `m_f2c` | elapsed |
| +0x30 | `int` | `m_b30` |  |
| +0x34 | `int` | `m_n34` |  |
| +0x38 | `bool` | `m_b38` |  |
| +0x3c | `int` | `m_nPriority` | a weaker push cannot interrupt<br>this one |
| +0x40 | `IDistanceCalculator*` | `m_pCalc` | (deleted by the reset) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPushControl` | `0x1413fcad0` | `virtual ~CPushControl()` |
| 1 | own | `vfunc_1` | `0x1413fcb30` | `virtual bool vfunc_1(`<br>`GameObject* pActor, double`<br>`dTime)` |

### Vftable `0x142f0c9d8` · subobject +0x0 · 2 slots

COL `0x143298ae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413fd0e0` | `CPushControl::~CPushControl` | yes |
| 1 | `0x1413fcb30` | `CPushControl::vfunc_1` | yes |

Vftable symbol(s): `??_7CPushControl@@6B@`

## CPvpRankDuelComponent

**class** · size 0x38 (pin) · vftable `0x142e38058` · source `src/ms2/placeholder/cpvprankduelcomponent.h:35` · status partial

RTTI `CPvpRankDuelComponent` · TD `0x143a77dc8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cpvprankduelcomponent.h - PLACEHOLDER for CPvpRankDuelComponent (RTTI .?AVCPvpRankDuelComponent@@, 0x38 bytes, vftable

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<int, MS2Ptr<`<br>`RankDuelStatisticalData>`<br>`>` | `m_records` | (the key is the record's<br>m_key) |
| +0x18 | `int` | `m_state` | 0 idle, 1 queued, 2 matched |
| +0x1c | `int` | `m_league` |  |
| +0x20 | `int` | `m_value20` | rating (1000 by default) |
| +0x24 | `int` | `m_value24` | 1000 by default |
| +0x28 | `int` | `m_value28` |  |
| +0x2c | `int` | `m_total2c` | sum of the records' +0x1c |
| +0x30 | `int` | `m_total30` | sum of the records' +0x20 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CPvpRankDuelComponent` | `0x140dbde10` | `virtual`<br>`~CPvpRankDuelComponent(`<br>`)` |

### Vftable `0x142e38058` · subobject +0x0 · 1 slots

COL `0x143273de8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dc1930` | `CPvpRankDuelComponent::`<br>`~CPvpRankDuelComponent` | yes |

Vftable symbol(s): `??_7CPvpRankDuelComponent@@6B@`

## CQuestConditionChecker

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142d197e0` · source `src/ms2/placeholder/questcondition.h:28` · status partial

RTTI `CQuestConditionChecker` · TD `0x143a55c68` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestConditionChecker` | `0x1402a5a60` | `virtual`<br>`~CQuestConditionChecker(`<br>`) = default` |
| 1 | own | `Check` | - | `virtual bool Check(`<br>`CConditionCommonData*,`<br>`ConditionContext*) =`<br>`0` |

### Vftable `0x142d197e0` · subobject +0x0 · 2 slots

COL `0x14322a160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402aa550` | `CQuestConditionChecker::`<br>`~CQuestConditionChecker` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CQuestConditionChecker@@6B@`

## CQuestConditionCheckerUserFind

**class** · size 0x60 (pin) · bases `CQuestConditionChecker` (source) · vftable `0x142d197f8` · source `src/ms2/placeholder/questcondition.h:34` · status partial

RTTI `CQuestConditionCheckerUserFind` · TD `0x143a55c98` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CQuestConditionChecker` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlMap<CString, Handler, ATL::`<br>`CStringElementTraitsI<CString> >` | `m_handlers` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestConditionCheckerUserFind` | `0x1402a5a80` | `virtual`<br>`~CQuestConditionCheckerUserFind(`<br>`) = default` |

### Vftable `0x142d197f8` · subobject +0x0 · 2 slots

COL `0x14322a1e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402aa590` | `CQuestConditionCheckerUserFind::`<br>`~CQuestConditionCheckerUserFind` | yes |
| 1 | `0x1402a9a40` | `CQuestConditionCheckerUserFind::Check` | - |

Vftable symbol(s): `??_7CQuestConditionCheckerUserFind@@6B@`

## CQuestData

**class** · size 0x3f0 (pin) · bases `CPtred` (source) · vftable `0x142d87168` · source `src/ms2/placeholder/questdata.h:15` · status partial

RTTI `CQuestData` · TD `0x143a62798` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_id, m_type, m_20,`<br>`m_level,` | `m_28` |  |
| - | `unsigned char m_2c, m_2d,`<br>`m_2e, m_2f, m_30, m_31,`<br>`m_flag, m_33,` | `m_34` |  |
| - | `int m_durationMinutes,` | `m_resetType` |  |
| - | `CStringW` | `m_schedule` |  |
| - | `int` | `m_48` |  |
| - | `Unk_FameAlliance` | `m_4c` |  |
| - | `int` | `m_50` |  |
| - | `std::bitset<4>` | `m_54` | ctor 0x1402a5610 |
| +0x58 | `Require` | `m_require` |  |
| +0x248 | `CompleteReward` | `m_complete` |  |
| +0x2b8 | `std::vector<`<br>`QuestRewardItem>` | `m_rewards` |  |
| +0x2d0 | `Sound` | `m_2d0` |  |
| - | `int m_2e8,` | `m_2ec` |  |
| +0x2f0 | `Quad` | `m_2f0` |  |
| - | `Tri300` | `m_300` |  |
| +0x30c | `Room` | `m_30c` |  |
| - | `Pair` | `m_318` |  |
| - | `Triple m_320,` | `m_32c` |  |
| +0x338 | `Grade` | `m_338` |  |
| +0x350 | `Flag` | `m_350` |  |
| +0x358 | `Named` | `m_358` |  |
| +0x368 | `ATL::CAtlArray<`<br>`unsigned>` | `m_fields` |  |
| +0x388 | `ATL::CAtlArray<MS2Ptr<`<br>`CConditionCommonData>>` | `m_conditions` |  |
| +0x3a8 | `ATL::CAtlMap<int,`<br>`Unk_SocketPtr<`<br>`NavigationData> >` | `m_navigation` | (17 bins, 0.75, 0.25,<br>2.25, block 10) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestData` | - | `virtual ~CQuestData()` |

### Vftable `0x142d87168` · subobject +0x0 · 1 slots

COL `0x1432475c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140759e60` | `CQuestData::~CQuestData` | yes |

Vftable symbol(s): `??_7CQuestData@@6B@`

*Nested types:* `QuestRewardItem`, `NavigationTarget`, `NavigationData`, `GroupPickData`, `Require`, `CompleteReward`, `Sound`, `Quad`, `Tri300`, `Room`, `Pair`, `Triple`, `Grade`, `Flag`, `Named`

## CQuestManagerCommon

**class** · size 0x10 (pin) · vftable `0x142f573c0` · source `src/ms2/placeholder/cquestmanagercommon.h:11` · status partial

RTTI `CQuestManagerCommon` · TD `0x143a94510` · 1 RTTI vftables, 24 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_selector` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_o10_0` | - | `virtual int vfunc_o10_0(int, int) =`<br>`0` |
| 1 | own | `vfunc_o10_1` | - | `virtual int vfunc_o10_1(int) = 0` |
| 2 | own | `vfunc_o10_2` | - | `virtual int vfunc_o10_2(int) = 0` |
| 3 | own | `vfunc_o10_3` | - | `virtual Unk_PayloadPtr<CQuest>`<br>`vfunc_o10_3(int) = 0` |
| 4 | own | `vfunc_o10_4` | - | `virtual unsigned short vfunc_o10_4(`<br>`) = 0` |
| 5 | own | `vfunc_o10_5` | - | `virtual int vfunc_o10_5() = 0` |
| 6 | own | `vfunc_o10_6` | - | `virtual int vfunc_o10_6() = 0` |
| 7 | own | `vfunc_o10_7` | - | `virtual int vfunc_o10_7() = 0` |
| 8 | own | `vfunc_o10_8` | - | `virtual __int64 vfunc_o10_8() = 0` |
| 9 | own | `vfunc_o10_9` | - | `virtual int vfunc_o10_9() = 0` |
| 10 | own | `vfunc_o10_10` | - | `virtual int vfunc_o10_10() = 0` |
| 11 | own | `vfunc_o10_11` | - | `virtual int vfunc_o10_11() = 0` |
| 12 | own | `vfunc_o10_12` | - | `virtual __int64 vfunc_o10_12() = 0` |
| 13 | own | `vfunc_o10_13` | - | `virtual int vfunc_o10_13(int) = 0` |
| 14 | own | `vfunc_o10_14` | - | `virtual int vfunc_o10_14(int) = 0` |
| 15 | own | `vfunc_o10_15` | - | `virtual int vfunc_o10_15(int) = 0` |
| 16 | own | `vfunc_o10_16` | - | `virtual int vfunc_o10_16(int) = 0` |
| 17 | own | `vfunc_o10_17` | - | `virtual int vfunc_o10_17(int) = 0` |
| 18 | own | `vfunc_o10_18` | - | `virtual int vfunc_o10_18() = 0` |
| 19 | own | `vfunc_o10_19` | - | `virtual int vfunc_o10_19() = 0` |
| 20 | own | `vfunc_o10_20` | - | `virtual int vfunc_o10_20(const ATL:`<br>`:CAtlArray<unsigned>&) = 0` |
| 21 | own | `vfunc_o10_21` | - | `virtual int vfunc_o10_21(int, int,`<br>`int)` |
| 22 | own | `vfunc_o10_22` | - | `virtual __int64 vfunc_o10_22() = 0` |
| 23 | own | `vfunc_o10_23` | - | `virtual unsigned vfunc_o10_23(`<br>`const Unk_QuestCondition&)` |

### Vftable `0x142f573c0` · subobject +0x0 · 24 slots

COL `0x1432b1958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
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
| 17 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 20 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 21 | `0x140744d40` | `CQuestManagerCommon::vfunc_o10_21` | yes |
| 22 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 23 | `0x1407470f0` | `CQuestManagerCommon::vfunc_o10_23` | yes |

Vftable symbol(s): `??_7CQuestManagerCommon@@6B@`

## CQuestNavigationMap

**class** · size 0xe0 (pin) · bases `TSingleton<CQuestNavigationMap>` (source) · vftable `0x142e14e88` · source `src/ms2/placeholder/cquestnavigationmap.h:82` · status partial

RTTI `CQuestNavigationMap` · TD `0x143a735d8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cquestnavigationmap.h - PLACEHOLDER for CQuestNavigationMap (RTTI .?AVCQuestNavigationMap@@, 0xe0 bytes) and the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CQuestNavigationMap>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_8` | paths built |
| +0x10 | `ATL::CAtlArray<unsigned>` | `m_10` | index -> map id |
| +0x30 | `ATL::CAtlMap<unsigned,`<br>`short>` | `m_30` | map id -> index |
| +0x78 | `ATL::CAtlArray<ATL::`<br>`CAtlArray<short> >` | `m_78` | [from][to] -> intermediate<br>index |
| +0x98 | `ATL::CAtlMap<unsigned,`<br>`MS2BoxPtr<TargetTable> >` | `m_98` | quest id -> condition targets |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestNavigationMap` | `0x140c90920` | `virtual`<br>`~CQuestNavigationMap(`<br>`)` |

### Vftable `0x142e14e88` · subobject +0x0 · 1 slots

COL `0x14326ab68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c94a20` | `CQuestNavigationMap::~CQuestNavigationMap` | yes |

Vftable symbol(s): `??_7CQuestNavigationMap@@6B@`

*Nested types:* `TraceTarget`

## CQuestNavigator

**class** · size 0xc0 (pin) · bases `TSingleton<CQuestNavigator>`, `UIQuestEventListener` (source) · vftable `0x142e152e0` (base subobject) · source `src/ms2/placeholder/cquestnavigator.h:19` · status partial

RTTI `CQuestNavigator` · TD `0x143a73800` · 2 RTTI vftables, 14 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // cquestnavigator.h - PLACEHOLDER for CQuestNavigator (RTTI .?AVCQuestNavigator@@, 0xc0 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CQuestNavigator>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `UIQuestEventListener` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `NiPointer<NiNode>` | `m_10` | the beam effect |
| +0x18 | `QuestNavigation::TraceResult` | `m_18` |  |
| +0x68 | `int` | `m_68` | the context needs a rebuild |
| - | `int` | `m_6c` |  |
| +0x70 | `QuestNavigation::TraceContext` | `m_70` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestNavigator` | `0x140c99990` | `virtual ~CQuestNavigator(`<br>`)` |
| 1 | own | `vfunc_o178_1` | `0x140c99c40` | `virtual void vfunc_o178_1(`<br>`void* pQuest)` |
| 2 | own | `vfunc_o178_2` | `0x140c99d20` | `virtual void vfunc_o178_2(`<br>`void* pQuest)` |
| 3 | own | `vfunc_o178_3` | `0x140c99d80` | `virtual void vfunc_o178_3(`<br>`void* pQuest)` |
| 4 | own | `vfunc_o178_5` | `0x140c99da0` | `virtual void vfunc_o178_5(`<br>`void* pQuest)` |
| 5 | own | `vfunc_o178_6` | `0x140c99be0` | `virtual void vfunc_o178_6(`<br>`void* pQuest)` |
| 6 | own | `vfunc_o178_7` | `0x140c99e00` | `virtual void vfunc_o178_7(`<br>`int nQuestId, int a2)` |

### Vftable `0x142e152e0` · subobject +0x0 · 1 slots

COL `0x14326ad60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c9b870` | `CQuestNavigator::~CQuestNavigator` | yes |

### Vftable `0x142e152f0` · subobject +0x8 · 13 slots

COL `0x14326ae60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c9b7e0` | `CQuestNavigator::~CQuestNavigator` | yes |
| 1 | `0x140c99c40` | `CQuestNavigator::vfunc_o178_1` | yes |
| 2 | `0x140c99d20` | `CQuestNavigator::vfunc_o178_2` | yes |
| 3 | `0x140c99d80` | `CQuestNavigator::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x140c99da0` | `CQuestNavigator::vfunc_o178_5` | yes |
| 6 | `0x140c99be0` | `CQuestNavigator::vfunc_o178_6` | yes |
| 7 | `0x140c99e00` | `CQuestNavigator::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

Vftable symbol(s): `??_7CQuestNavigator@@6B?$TSingleton@VCQuestNavigator@@@@@`, `??_7CQuestNavigator@@6BUIQuestEventListener@@@`

## CQuestTable

**class** · size 0x58 (pin) · bases `TSingleton<CQuestTable>`, `CValidData<CQuestTable>` (source) · vftable `0x142f57968` (base subobject) · source `src/ms2/placeholder/cquesttable.h:14` · status partial

RTTI `CQuestTable` · TD `0x143a945f0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // cquesttable.h - CQuestTable (RTTI .?AVCQuestTable@@, 0x58 bytes): the quest -> field list table read from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CQuestTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CQuestTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `FieldMap` | `m_mapFields` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CQuestTable` | `0x1416e38b0` | `virtual ~CQuestTable()` |

### Vftable `0x142f57968` · subobject +0x0 · 1 slots

COL `0x1432b1d78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416e3df0` | `CQuestTable::~CQuestTable` | yes |

### Vftable `0x142f57978` · subobject +0x8 · 1 slots

COL `0x1432b1ec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416e3d60` | `CQuestTable::~CQuestTable` | yes |

Vftable symbol(s): `??_7CQuestTable@@6B?$TSingleton@VCQuestTable@@@@@`, `??_7CQuestTable@@6B?$CValidData@VCQuestTable@@@@@`

## CrashManagerCli

**class** · size 0xd0 (pin) · bases `CCrashManager`, `TSingleton<CrashManagerCli>` (source) · vftable `0x142f1e5f8` (base subobject) · source `src/ms2/placeholder/crashmanagercli.h:14` · status full

RTTI `CrashManagerCli` · TD `0x143a8bee0` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // crashmanagercli.h - PLACEHOLDER for CrashManagerCli (RTTI .?AVCrashManagerCli@@, 0xd0 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCrashManager` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CrashManagerCli>` | 104 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `CLockCriticalSection` | `m_lock` |  |
| +0xa0 | `ATL::CRBMap<DWORD, CString>` | `m_map` | log entries by id |

### Vftable `0x142f1e5f8` · subobject +0x0 · 1 slots

COL `0x14329d3d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414989e0` | `CrashManagerCli::~CrashManagerCli` | - |

### Vftable `0x142f1e608` · subobject +0x68 · 1 slots

COL `0x14329d4d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498348` | `CrashManagerCli::~CrashManagerCli` | - |

Vftable symbol(s): `??_7CrashManagerCli@@6BCCrashManager@@@`, `??_7CrashManagerCli@@6B?$TSingleton@VCrashManagerCli@@@@@`

## CRecommendItem

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d95638` · source `src/ms2/placeholder/csmartrecommendshoptable.h:18` · status partial

RTTI `CRecommendItem` · TD `0x143a65928` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <recommend> row (RTTI .?AVCRecommendItem@@, 0x60 bytes): the shop offer shown by the smart recommend dialog.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_nCode` | "code" |
| +0x1c | `unsigned int` | `m_nItemId` | "itemID" |
| +0x20 | `int` | `m_nItemRank` | "itemRank" |
| +0x24 | `int` | `m_nItemCount` | "itemCount" |
| +0x28 | `CStringW` | `m_strItemDescription` | "itemDescription" |
| +0x30 | `CStringW` | `m_strStoreDescription` | "storeDescription" |
| +0x38 | `CStringW` | `m_strBuyButtonText` | "buyButtonText" |
| +0x40 | `int` | `m_nNpcImageType` | "npcImageType" |
| +0x48 | `__int64` | `m_nRequireMoney` | "requireMoney" |
| +0x50 | `unsigned int` | `m_nRequireItemId` | "requireItemID" |
| +0x54 | `int` | `m_nRequireItemRank` | "requireItemRank" |
| +0x58 | `int` | `m_nRequireItemCount` | "requireItemCount" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRecommendItem` | `0x1408165d0` | `virtual ~CRecommendItem(`<br>`) = default` |

### Vftable `0x142d95638` · subobject +0x0 · 1 slots

COL `0x14324c650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140816770` | `CRecommendItem::~CRecommendItem` | yes |

Vftable symbol(s): `??_7CRecommendItem@@6B@`

## CReservedWordTable

**class** · size 0x170 (pin) · bases `TSingleton<CReservedWordTable>` (source) · vftable `0x142f5b040` · source `src/ms2/placeholder/creservedwordtable.h:17` · status partial

RTTI `CReservedWordTable` · TD `0x143a94930` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // creservedwordtable.h - PLACEHOLDER for CReservedWordTable (RTTI .?AVCReservedWordTable@@, 0x170 bytes). NOT an original header;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CReservedWordTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `WordMap` | `m_mapValue` |  |
| +0x50 | `WordMap` | `m_mapObject` |  |
| +0x98 | `WordMap` | `m_mapBold` |  |
| +0xe0 | `WordMap` | `m_mapPlain` |  |
| +0x128 | `TextMap` | `m_mapColor` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CReservedWordTable` | - | `virtual ~CReservedWordTable(`<br>`)` |

### Vftable `0x142f5b040` · subobject +0x0 · 1 slots

COL `0x1432b2728` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416ffff0` | `CReservedWordTable::~CReservedWordTable` | yes |

Vftable symbol(s): `??_7CReservedWordTable@@6B@`

## CRideeData

**class** · size 0x298 (pin) · bases `CCacheData` (source) · vftable `0x142d8a948` · source `src/ms2/placeholder/crideedata.h:207` · status partial

RTTI `CRideeData` · TD `0x143a63470` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`CRideeData>` | 40 | -1 | 0 | 0 | 64 | - |
| 2 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `RideeData::Basic` | `m_basic` |  |
| +0x100 | `RideeData::Collision` | `m_collision` |  |
| +0x118 | `RideeData::Shadow` | `m_shadow` |  |
| +0x128 | `RideeData::Stat` | `m_stat` |  |
| +0x248 | `RideeData::FaceCamera` | `m_faceCamera` |  |
| +0x268 | `RideeData::Passengers` | `m_passengers` |  |
| +0x280 | `std::vector<CEffectDummy>` | `m_effectDummies` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CRideeData` | `0x140784320` | `virtual ~CRideeData()` |

### Vftable `0x142d8a948` · subobject +0x0 · 1 slots

COL `0x1432498e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140789970` | `CRideeData::~CRideeData` | yes |

Vftable symbol(s): `??_7CRideeData@@6B@`

## CSAdventureLevelMission

**class** · size 0x20 (pin) · vftable `0x142d8c5c0` · source `src/ms2/placeholder/csadventurelevelmission.h:23` · status partial

RTTI `CSAdventureLevelMission` · TD `0x143a63978` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // csadventurelevelmission.h - PLACEHOLDER for CSAdventureLevelMission (RTTI .?AVCSAdventureLevelMission@@, 0x20 bytes,

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_kind` | (8 = none) |
| - | `int` | `m_0c` |  |
| +0x10 | `std::map<unsigned int,`<br>`CAdventureLevelMissionData*>` | `m_missions` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSAdventureLevelMission` | `0x1407a8db0` | `virtual`<br>`~CSAdventureLevelMission(`<br>`)` |

### Vftable `0x142d8c5c0` · subobject +0x0 · 1 slots

COL `0x14324a268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407ab500` | `CSAdventureLevelMission::`<br>`~CSAdventureLevelMission` | yes |

Vftable symbol(s): `??_7CSAdventureLevelMission@@6B@`

## CScriptContent

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d8ae50` · source `src/ms2/placeholder/cinematiccontent.h:21` · status partial

RTTI `CCinematicContent` · TD `0x143a634d0` · 1 RTTI vftables, 7 slots · flags: assumed-names, rtti-vftables

> // cinematiccontent.h - PLACEHOLDER for CCinematicContent (RTTI .?AVCCinematicContent@@, base CScriptContent : CPtred,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_name` |  |
| +0x20 | `CStringA` | `m_unk20` |  |
| +0x28 | `CStringA` | `m_unk28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CScriptContent` | - | `virtual ~CScriptContent()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |

### Vftable `0x142d8ae50` · subobject +0x0 · 7 slots

COL `0x1432499e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14078f520` | `CScriptContent::~CScriptContent` | yes |
| 1 | `0x14078cfb0` | `CScriptContent::vfunc_1` | yes |
| 2 | `0x14078cfd0` | `CScriptContent::vfunc_2` | - |
| 3 | `0x1407906b0` | `CScriptContent::vfunc_3` | - |
| 4 | `0x1407906c0` | `CScriptContent::vfunc_4` | - |
| 5 | `0x14078d080` | `CScriptContent::vfunc_5` | - |
| 6 | `0x14078d140` | `CScriptContent::vfunc_6` | - |

Vftable symbol(s): `??_7CScriptContent@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/scriptcontent.h:18`, `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:252`

## CScriptTable

**class** · size 0x58 (pin) · bases `TSingleton<CScriptTable>`, `CValidData<CScriptTable>` (source) · vftable `0x142e9da10` (base subobject) · source `src/ms2/placeholder/cscripttable.h:14` · status partial

RTTI `CScriptTable` · TD `0x143a810a8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // cscripttable.h - CScriptTable (RTTI .?AVCScriptTable@@, 0x58 bytes): the NPC script strings read from the script*.xml files

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CScriptTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CScriptTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `ScriptMap` | `m_mapScripts` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CScriptTable` | `0x141020c80` | `virtual ~CScriptTable()` |

### Vftable `0x142e9da10` · subobject +0x0 · 1 slots

COL `0x143285240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141021870` | `CScriptTable::~CScriptTable` | yes |

### Vftable `0x142e9da20` · subobject +0x8 · 1 slots

COL `0x143285390` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410217a0` | `CScriptTable::~CScriptTable` | yes |

Vftable symbol(s): `??_7CScriptTable@@6B?$TSingleton@VCScriptTable@@@@@`, `??_7CScriptTable@@6B?$CValidData@VCScriptTable@@@@@`

## CSEReduceSkillGroupCooltimeCtx

**class** · size 0x40 (pin) · bases `CSpecialEffectCtx` (source) · vftable `0x142f62e40` · source `src/ms2/placeholder/cspecialeffectctx.h:56` · status partial

RTTI `CSEReduceSkillGroupCooltimeCtx` · TD `0x143a65ab0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CSpecialEffectCtx` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `float` | `m_fReduceRate` | accumulated reduce rate |
| +0x3c | `int` | `m_nGroupId` | skill group id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSEReduceSkillGroupCooltimeCtx` | `0x14176cdb0` | `virtual`<br>`~CSEReduceSkillGroupCooltimeCtx(`<br>`)` |

### Vftable `0x142f62e40` · subobject +0x0 · 1 slots

COL `0x1432b4558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14176cf60` | `CSEReduceSkillGroupCooltimeCtx::`<br>`~CSEReduceSkillGroupCooltimeCtx` | yes |

Vftable symbol(s): `??_7CSEReduceSkillGroupCooltimeCtx@@6B@`

## CServerString

**class** · size 0x260 (pin) · bases `TSingleton<CServerString>` (source) · vftable `0x142d9d7c8` · source `src/ms2/placeholder/cserverstring.h:44` · status partial

RTTI `CServerString` · TD `0x143a66600` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cserverstring.h - PLACEHOLDER for CServerString (RTTI .?AVCServerString@@, 0x260 bytes) and CServerStringGroup

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CServerString>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CServerStringGroup` | `m_trigger` | stringTrigger.xml |
| +0xd0 | `CServerStringGroup` | `m_npcAi` | stringNpcAi.xml |
| +0x198 | `CServerStringGroup` | `m_gameEvent` | stringGameEvent.xml |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CServerString` | `0x14087f280` | `virtual ~CServerString()` |

### Vftable `0x142d9d7c8` · subobject +0x0 · 1 slots

COL `0x14324e5a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14087f730` | `CServerString::~CServerString` | yes |

Vftable symbol(s): `??_7CServerString@@6B@`

## CServerStringGroup

**class** · size 0xc8 (pin) · bases `CCacheData`, `CValidData<CServerStringGroup>` (source) · vftable `0x142d9d798` (base subobject) · source `src/ms2/placeholder/cserverstring.h:18` · status partial

RTTI `CServerString` · TD `0x143a66590` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // cserverstring.h - PLACEHOLDER for CServerString (RTTI .?AVCServerString@@, 0x260 bytes) and CServerStringGroup

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CValidData<class`<br>`CServerStringGroup>` | 40 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab2078 |
| +0x30 | `CStringA` | `m_strFile` |  |
| +0x38 | `CServerStringMap` | `m_mapFile` |  |
| +0x80 | `CServerStringMap` | `m_mapRuntime` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CServerStringGroup` | `0x14087e9c0` | `virtual`<br>`~CServerStringGroup()` |

### Vftable `0x142d9d798` · subobject +0x0 · 1 slots

COL `0x14324e450` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14087f770` | `CServerStringGroup::~CServerStringGroup` | yes |

### Vftable `0x142d9d7a8` · subobject +0x28 · 1 slots

COL `0x14324e558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14087f660` | `CServerStringGroup::~CServerStringGroup` | yes |

Vftable symbol(s): `??_7CServerStringGroup@@6BCCacheData@@@`, `??_7CServerStringGroup@@6B?$CValidData@VCServerStringGroup@@@@@`

## CSetItemManager

**class** · size 0x108 (pin) · bases `CPtred` (source) · vftable `0x142d8d400` · source `src/ms2/placeholder/csetitemmanager.h:32` · status full

RTTI `name` · TD `0x143a63aa8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // csetitemmanager.h - CSetItemManager (RTTI name, 0x108 bytes, base CPtred, vftable 0x142d8d400, ctor 0x1407af440) and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `TPtrValue<std::map<`<br>`LayerKey, TPtrValue<`<br>`UidList> > >` | `m_uids` |  |
| +0x58 | `TPtrValue<std::map<`<br>`LayerKey, int> >` | `m_counts` |  |
| +0x68 | `TPtrValue<std::map<`<br>`LayerKey, MS2Ptr<`<br>`CSetItemProxy> > >` | `m_proxies` |  |
| +0x78 | `Unk_EnchantMap` | `m_options` |  |
| +0xc0 | `std::map<SAType, int>` | `m_specials` |  |
| +0xd0 | `UidList` | `m_effects` | AdditionalLevelData keys |
| +0x100 | `int` | `m_n100` |  |
| +0x104 | `float` | `m_f104` |  |

### Vftable `0x142d8d400` · subobject +0x0 · 1 slots

COL `0x14324a460` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407b7010` | `CSetItemManager::~CSetItemManager` | - |

Vftable symbol(s): `??_7CSetItemManager@@6B@`

## CSetItemProxy

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d8d3f0` · source `src/ms2/placeholder/csetitemmanager.h:23` · status full

RTTI `name` · TD `0x143a63a80` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CSetItemProxy (RTTI name, 0x28 bytes, vftable 0x142d8d3f0, ctor 0x1407b59a0): the equipped set items of a player,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `SetItemInfo*` | `m_pInfo` |  |
| +0x20 | `bool` | `m_bActive` |  |

### Vftable `0x142d8d3f0` · subobject +0x0 · 1 slots

COL `0x14324a3e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407b7050` | `CSetItemProxy::~CSetItemProxy` | - |

Vftable symbol(s): `??_7CSetItemProxy@@6B@`

## CShopEventManager

**class** · size 0x80 (pin) · bases `TSingleton<CShopEventManager>` (source) · vftable `0x142d8ea48` · source `src/ms2/placeholder/cshopeventmanager.h:16` · status partial

RTTI `CShopEventManager` · TD `0x143a642c0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cshopeventmanager.h - PLACEHOLDER for CShopEventManager (RTTI .?AVCShopEventManager@@, 0x80 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CShopEventManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `ATL::CAtlMap<int, MS2Ptr<`<br>`PreminmMarketSaleEventContext> >` | `m_events` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CShopEventManager` | - | `virtual ~CShopEventManager(`<br>`)` |

### Vftable `0x142d8ea48` · subobject +0x0 · 1 slots

COL `0x14324ae50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407cec90` | `CShopEventManager::~CShopEventManager` | yes |

Vftable symbol(s): `??_7CShopEventManager@@6B@`

## CShutdownEventCoupleEmotion

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142d8f8f8` · source `src/ms2/placeholder/cshutdownevent.h:153` · status full

RTTI `CShutdownEventCoupleEmotion` · TD `0x143a64428` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `ATL::CAtlMap<int, int>` | `m_emotions` |  |

### Vftable `0x142d8f8f8` · subobject +0x0 · 1 slots

COL `0x14324b1c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407d9cc0` | `CShutdownEventCoupleEmotion::`<br>`~CShutdownEventCoupleEmotion` | - |

Vftable symbol(s): `??_7CShutdownEventCoupleEmotion@@6B@`

## CShutdownEventDropBox

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d8f8a8` · source `src/ms2/placeholder/cshutdownevent.h:61` · status full

RTTI `CShutdownEventDropBox` · TD `0x143a64320` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `std::map<unsigned long, int>` | `m_ids` |  |

### Vftable `0x142d8f8a8` · subobject +0x0 · 1 slots

COL `0x14324af48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407d9d00` | `CShutdownEventDropBox::`<br>`~CShutdownEventDropBox` | - |

Vftable symbol(s): `??_7CShutdownEventDropBox@@6B@`

## CShutdownEventFunctionItem

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d8f8e8` · source `src/ms2/placeholder/cshutdownevent.h:97` · status full

RTTI `CShutdownEventFunctionItem` · TD `0x143a643f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `std::map<unsigned long, int>` | `m_items` |  |

### Vftable `0x142d8f8e8` · subobject +0x0 · 1 slots

COL `0x14324b148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407d9d40` | `CShutdownEventFunctionItem::`<br>`~CShutdownEventFunctionItem` | - |

Vftable symbol(s): `??_7CShutdownEventFunctionItem@@6B@`

## CShutdownEventGroup

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d8f918` · source `src/ms2/placeholder/cshutdownevent.h:200` · status full

RTTI `CShutdownEventGroup` · TD `0x143a64490` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::vector<MS2Ptr<CShutdownEventValue> >` | `m_values` |  |

### Vftable `0x142d8f918` · subobject +0x0 · 1 slots

COL `0x14324b2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407d9d80` | `CShutdownEventGroup::~CShutdownEventGroup` | - |

Vftable symbol(s): `??_7CShutdownEventGroup@@6B@`

## CShutdownEventInteractObject

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d8f8b8` · source `src/ms2/placeholder/cshutdownevent.h:81` · status full

RTTI `CShutdownEventInteractObject` · TD `0x143a64350` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `std::map<std::pair<unsigned, int>, long>` | `m_objects` |  |

### Vftable `0x142d8f8b8` · subobject +0x0 · 1 slots

COL `0x14324afc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407d9dc0` | `CShutdownEventInteractObject::`<br>`~CShutdownEventInteractObject` | - |

Vftable symbol(s): `??_7CShutdownEventInteractObject@@6B@`

## CShutdownEventItemRemakeOption

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142d8f928` · source `src/ms2/placeholder/cshutdownevent.h:169` · status full

RTTI `CShutdownEventItemRemakeOption` · TD `0x143a644c0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `ATL::CAtlMap<int, int>` | `m_options` |  |

### Vftable `0x142d8f928` · subobject +0x0 · 1 slots

COL `0x14324b348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407d9e00` | `CShutdownEventItemRemakeOption::`<br>`~CShutdownEventItemRemakeOption` | - |

Vftable symbol(s): `??_7CShutdownEventItemRemakeOption@@6B@`

## CShutdownEventItemTransfer

**class** · size 0x90 (pin) · bases `CPtred` (source) · vftable `0x142d8f8d8` · source `src/ms2/placeholder/cshutdownevent.h:137` · status full

RTTI `CShutdownEventItemTransfer` · TD `0x143a643b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `ATL::CAtlMap<int, int>` | `m_items` |  |

### Vftable `0x142d8f8d8` · subobject +0x0 · 1 slots

COL `0x14324b0c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407d9e40` | `CShutdownEventItemTransfer::`<br>`~CShutdownEventItemTransfer` | - |

Vftable symbol(s): `??_7CShutdownEventItemTransfer@@6B@`

## CShutdownEventKeyCountMap

**class** · size unknown · bases `CPtred` (source) · vftable `0x142d499d0` · source `src/ms2/placeholder/cshutdownevent.h:23` · status partial

flags: vtable-slots-unknown, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `std::map<unsigned long, V>` | `m_counts` |  |

## CShutdownEventQuest

**class** · size 0xd8 (pin) · bases `CPtred` (source) · vftable `0x142d8f8c8` · source `src/ms2/placeholder/cshutdownevent.h:118` · status full

RTTI `CShutdownEventQuest` · TD `0x143a64388` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `ATL::CAtlMap<int, int>` | `m_quests` |  |
| +0x90 | `ATL::CAtlMap<Unk_ShutdownQuestKey, int>` | `m_keys` |  |

### Vftable `0x142d8f8c8` · subobject +0x0 · 1 slots

COL `0x14324b048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407d9e80` | `CShutdownEventQuest::~CShutdownEventQuest` | - |

Vftable symbol(s): `??_7CShutdownEventQuest@@6B@`

## CShutdownEventUGCUpload

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/placeholder/cgameeventvaluemanager.h:57` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| - | `std::map<unsigned,`<br>`Unk_ShutdownUGCUploadInfo>` | `m_events` | the key is unsigned<br>(less<unsigned> in<br>0x1407d1f70) |

## CShutdownEventUnkDualSet

**class** · size 0x50 (pin) · vftable unknown · source `src/ms2/placeholder/cgameeventvaluemanager.h:73` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `std::set<Unk_ShutdownDualKeyA>` | `m_first` |  |
| +0x40 | `std::set<Unk_ShutdownDualKeyB>` | `m_second` |  |

## CShutdownEventValue

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d8f908` · source `src/ms2/placeholder/cshutdownevent.h:184` · status full

RTTI `CShutdownEventValue` · TD `0x143a64460` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `std::map<unsigned long,`<br>`unsigned long>` | `m_ids` | (the exe map is <DWORD,<br>DWORD>: 0x140445750 /<br>0x140446b20) |

### Vftable `0x142d8f908` · subobject +0x0 · 1 slots

COL `0x14324b248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407d9ec0` | `CShutdownEventValue::~CShutdownEventValue` | - |

Vftable symbol(s): `??_7CShutdownEventValue@@6B@`

## CSkillSet

**class** · size 0xa0 (pin) · bases `CPtred` (source) · vftable `0x142d94780` · source `src/ms2/placeholder/cskillsettable.h:22` · status partial

RTTI `CSkillSet` · TD `0x143a655f8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | "id" |
| +0x1c | `int` | `m_nVersion` | "version" (1 by<br>default) |
| +0x20 | `int` | `m_nSlotLock` | "slotLock" (1 by<br>default) |
| +0x28 | `std::vector<`<br>`unsigned>` | `m_arrSkillIds` | "skillIDs" |
| +0x40 | `std::vector<`<br>`unsigned short>` | `m_arrSkillLevels` | "skillLevels" |
| +0x58 | `std::vector<`<br>`unsigned>` | `m_arrLearnSkillIds` | "learnSkillIDs" |
| +0x70 | `std::vector<`<br>`unsigned short>` | `m_arrLearnSkillLevels` | "learnSkillLevels" |
| +0x88 | `std::vector<`<br>`unsigned>` | `m_arrItemIds` | "itemIDs" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSkillSet` | `0x140809380` | `virtual ~CSkillSet()` |

### Vftable `0x142d94780` · subobject +0x0 · 1 slots

COL `0x14324bf40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14080a590` | `CSkillSet::~CSkillSet` | yes |

Vftable symbol(s): `??_7CSkillSet@@6B@`

## CSkillSetTable

**class** · size 0x98 (pin) · bases `TSingleton<CSkillSetTable>`, `CValidData<CSkillSetTable>` (source) · vftable `0x142d947b0` (base subobject) · source `src/ms2/placeholder/cskillsettable.h:50` · status partial

RTTI `CSkillSet` · TD `0x143a655d0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // cskillsettable.h - CSkillSet / CSkillSetTable (RTTI .?AVCSkillSet@@ / .?AVCSkillSetTable@@). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSkillSetTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CSkillSetTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `MS2Ptr<CCacheData>` | `m_spCache` | the loaded file |
| +0x50 | `ATL::CAtlMap<int, CSkillSetPtr>` | `m_map` | set id -> row |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSkillSetTable` | `0x140809730` | `virtual ~CSkillSetTable(`<br>`)` |

### Vftable `0x142d947b0` · subobject +0x0 · 1 slots

COL `0x14324bfc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14080a5d0` | `CSkillSetTable::~CSkillSetTable` | yes |

### Vftable `0x142d947c0` · subobject +0x8 · 1 slots

COL `0x14324c110` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14080a4c0` | `CSkillSetTable::~CSkillSetTable` | yes |

Vftable symbol(s): `??_7CSkillSetTable@@6B?$TSingleton@VCSkillSetTable@@@@@`, `??_7CSkillSetTable@@6B?$CValidData@VCSkillSetTable@@@@@`

## CSmartRecommendShopTable

**class** · size 0x28 (pin) · bases `TSingleton<CSmartRecommendShopTable>`, `CValidData<CSmartRecommendShopTable>` (source) · vftable `0x142f1e548` (base subobject) · source `src/ms2/placeholder/csmartrecommendshoptable.h:53` · status full

RTTI `CSmartRecommendShopTable` · TD `0x143a658f8` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // csmartrecommendshoptable.h - PLACEHOLDER for CSmartRecommendShopTable (RTTI .?AVCSmartRecommendShopTable@@, 0x28 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSmartRecommendShopTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CSmartRecommendShopTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `MS2Ptr<Unk_SmartRecommendShops>` | `m_spData` |  |
| +0x20 | `int` | `m_bLoaded` |  |
| - | `int` | `m_pad_24` |  |

### Vftable `0x142f1e548` · subobject +0x0 · 1 slots

COL `0x14329ce78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498960` | `CSmartRecommendShopTable::`<br>`~CSmartRecommendShopTable` | - |

### Vftable `0x142f1e558` · subobject +0x8 · 1 slots

COL `0x14329cfc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498330` | `CSmartRecommendShopTable::`<br>`~CSmartRecommendShopTable` | - |

Vftable symbol(s): `??_7CSmartRecommendShopTable@@6B?$TSingleton@VCSmartRecommendShopTable@@@@@`, `??_7CSmartRecommendShopTable@@6B?$CValidData@VCSmartRecommendShopTable@@@@@`

## CSoapClient

**class** · size 0xa0 (pin) · bases `TSingleton<CSoapClient>` (source) · vftable `0x142f63440` · source `src/ms2/placeholder/csoapclient.h:24` · status partial

RTTI `CSoapClient` · TD `0x143a954e0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // csoapclient.h - PLACEHOLDER for CSoapClient (RTTI .?AVCSoapClient@@, 0xa0 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSoapClient>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlArray<HANDLE>` | `m_handles` | (0x20): dtor 0x140658770 =<br>CAtlArray<void*><br>(logstring.cpp's) |
| +0x28 | `CLockCriticalSection` | `m_lock` | (0x30) |
| +0x58 | `ATL::CAtlList<`<br>`UploadPtr>` | `m_queue` | (0x30): block size 10<br>(0x141772580) |
| +0x88 | `CString` | `m_strError` | last "[E] soap" message<br>(0x14176fe30) |
| +0x90 | `CString` | `m_strPath` | service path, set with the<br>mode (0x14176fcf0) |
| +0x98 | `int` | `m_nMode` | 1 = plain, 2 = soap<br>(0x14176fcf0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSoapClient` | - | `virtual ~CSoapClient()` |

### Vftable `0x142f63440` · subobject +0x0 · 1 slots

COL `0x1432b4858` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141772ce0` | `CSoapClient::~CSoapClient` | yes |

Vftable symbol(s): `??_7CSoapClient@@6B@`

## CSpecialDungeonDataTable

**class** · size 0x10 (pin) · bases `TSingleton<CSpecialDungeonDataTable>`, `CValidData<CSpecialDungeonDataTable>` (source) · vftable `0x142f1e508` (base subobject) · source `src/ms2/placeholder/cspecialdungeondatatable.h:11` · status full

RTTI `CSpecialDungeonDataTable` · TD `0x143a8bca8` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, no-fields, rtti-vftables

> // cspecialdungeondatatable.h - PLACEHOLDER for CSpecialDungeonDataTable (RTTI .?AVCSpecialDungeonDataTable@@, 0x10 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CSpecialDungeonDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CSpecialDungeonDataTable>` | 8 | -1 | 0 | 0 | 77 | yes |

### Vftable `0x142f1e508` · subobject +0x0 · 1 slots

COL `0x14329ccb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414989a0` | `CSpecialDungeonDataTable::`<br>`~CSpecialDungeonDataTable` | - |

### Vftable `0x142f1e518` · subobject +0x8 · 1 slots

COL `0x14329ce00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14149833c` | `CSpecialDungeonDataTable::`<br>`~CSpecialDungeonDataTable` | - |

Vftable symbol(s): `??_7CSpecialDungeonDataTable@@6B?$TSingleton@VCSpecialDungeonDataTable@@@@@`, `??_7CSpecialDungeonDataTable@@6B?$CValidData@VCSpecialDungeonDataTable@@@@@`

## CSpecialEffectCtx

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d96868` · source `src/ms2/placeholder/cspecialeffectctx.h:34` · status partial

RTTI `CSpecialEffectCtx` · TD `0x143a65a88` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // cspecialeffectctx.h - CSpecialEffectCtx (RTTI .?AVCSpecialEffectCtx@@, vftable 0x142d96868) and its subclass

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` |  |
| +0x20 | `MS2Ptr<CXmlData>` | `m_pParam` | the attribute block (ctor<br>0x1401822f0, dtor 0x1401836d0) |
| +0x30 | `int` | `m_n30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CSpecialEffectCtx` | `0x140827500` | `virtual`<br>`~CSpecialEffectCtx()` |

### Vftable `0x142d96868` · subobject +0x0 · 1 slots

COL `0x14324c958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140827540` | `CSpecialEffectCtx::~CSpecialEffectCtx` | yes |

Vftable symbol(s): `??_7CSpecialEffectCtx@@6B@`

## CStarting

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d2ef48` · source `src/ms2/placeholder/fieldspawn.h:5` · status partial

RTTI `CStarting` · TD `0x143a57818` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `id` |  |
| - | `bool` | `enabled` |  |
| - | `Unk_CommonPosition position,` | `rotation` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStarting` | - | `virtual ~CStarting() = default` |

### Vftable `0x142d2ef48` · subobject +0x0 · 1 slots

COL `0x14322e1a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140377b50` | `CStarting::~CStarting` | yes |

Vftable symbol(s): `??_7CStarting@@6B@`

## CStoryQuest

**class** · size 0x80 (pin) · bases `CQuest` (source) · vftable `0x142f7eef8` (base subobject) · source `src/ms2/placeholder/questkinds.h:8` · status partial

RTTI `CStoryQuest` · TD `0x143a945c8` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CQuest` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int m_78,` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStoryQuest` | - | `virtual ~CStoryQuest()` |

### Vftable `0x142f7eef8` · subobject +0x0 · 20 slots

COL `0x1432b90a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418108b0` | `CStoryQuest::~CStoryQuest` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x14180f5c0` | `CStoryQuest::FUN_140d73960` | - |
| 5 | `0x14180fa50` | `CStoryQuest::FUN_140d73950` | - |
| 6 | `0x14180fa70` | `CStoryQuest::FUN_140d73970` | - |
| 7 | `0x14180fbb0` | `CStoryQuest::FUN_140d738e0` | - |
| 8 | `0x14180fbe0` | `CStoryQuest::FUN_140d738c0` | - |
| 9 | `0x14180fc30` | `CStoryQuest::FUN_140d738d0` | - |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x141810970` | `CStoryQuest::GetQuestType` | - |
| 16 | `0x14180f0d0` | `CStoryQuest::DecodeStart` | - |
| 17 | `0x14180f290` | `CStoryQuest::DecodeProgress` | - |
| 18 | `0x14180f2c0` | `CStoryQuest::Complete` | - |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142f7efa0` · subobject +0x18 · 11 slots

COL `0x1432b90c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CStoryQuest@@6BCPtred@@@`, `??_7CStoryQuest@@6BCQuestCommon@@@`

## CStringTable

**class** · size 0x2a0 (pin) · bases `TSingleton<CStringTable>`, `CValidData<CStringTable>` (source) · vftable `0x142f80490` (base subobject) · source `src/ms2/placeholder/cstringtable.h:23` · status partial

RTTI `CStringTable` · TD `0x143a96da8` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // cstringtable.h - CStringTable (RTTI .?AVCStringTable@@, 0x2a0 bytes): the string.xml tables and the item / skill

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CStringTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CStringTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `CacheMap` | `m_caches` | table id -> table |
| +0x88 | `DescMap` | `m_itemDescs` | korItemDescription.xml |
| +0xd0 | `DescMap` | `m_skillDescs` | stringSkillDescription.xml |
| +0x118 | `LevelDescMap` | `m_levelDescs` | stringAdditionalDescription.xml |
| +0x160 | `DescMap` | `m_setItemNames` | SetItemName.xml |
| +0x1a8 | `CCacheData` | `m_itemDescStamp` |  |
| +0x1d0 | `CCacheData` | `m_skillDescStamp` |  |
| +0x1f8 | `CachePtr` | `m_spAdditional` | the<br>stringAdditionalDescription.xml<br>table |
| +0x208 | `CCacheData` | `m_setItemNameStamp` |  |
| +0x230 | `DescMap` | `m_ugcSetItemNames` | UGCMapSetItemName.xml |
| +0x278 | `CCacheData` | `m_ugcSetItemNameStamp` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CStringTable` | - | `virtual ~CStringTable()` |

### Vftable `0x142f80490` · subobject +0x0 · 1 slots

COL `0x1432b9718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418175b0` | `CStringTable::~CStringTable` | yes |

### Vftable `0x142f804a0` · subobject +0x8 · 1 slots

COL `0x1432b97c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14181729c` | `CStringTable::~CStringTable` | yes |

Vftable symbol(s): `??_7CStringTable@@6B?$TSingleton@VCStringTable@@@@@`, `??_7CStringTable@@6B?$CValidData@VCStringTable@@@@@`

*Nested types:* `CStringCache`, `CDesc`, `CLevelDesc`

## CTaxiManager

**class** · size 0x18 (pin) · bases `TSingleton<CTaxiManager>` (source) · vftable `0x142d9af10` · source `src/ms2/placeholder/ctaximanager.h:13` · status partial

RTTI `CTaxiManager` · TD `0x143a662a8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // ctaximanager.h - PLACEHOLDER for CTaxiManager (RTTI .?AVCTaxiManager@@, 0x18 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CTaxiManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<std::pair<`<br>`unsigned int, unsigned`<br>`int>, int>` | `m_mapRouteLength` | (lower station, higher<br>station) -> hops |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTaxiManager` | `0x14085f6a0` | `virtual ~CTaxiManager()` |

### Vftable `0x142d9af10` · subobject +0x0 · 1 slots

COL `0x14324db00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140862cc0` | `CTaxiManager::~CTaxiManager` | yes |

Vftable symbol(s): `??_7CTaxiManager@@6B@`

## CTextLogFile

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142d9b308` · source `src/ms2/placeholder/ctextlogfile.h:16` · status partial

RTTI `CTextLogFile` · TD `0x143a66358` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // ctextlogfile.h - PLACEHOLDER for CTextLogFile (RTTI .?AVCTextLogFile@@, vftable 0x142d9b308, deleting dtor 0x140867dc0): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_name` |  |
| +0x20 | `std::list<std::pair<`<br>`__time64_t, CString> >` | `m_lines` | the head lines (time,<br>text) |
| +0x30 | `std::list<std::pair<`<br>`__time64_t, CString> >` | `m_tail` | the body lines |
| +0x40 | `unsigned __int64` | `m_nLimit` | the byte limit (-1 =<br>unlimited) |
| +0x48 | `unsigned __int64` | `m_nRemain` | bytes left |
| +0x50 | `int` | `m_nLineExtra` | bytes added to every line<br>(0x18) |
| - | `int` | `m_nPad54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTextLogFile` | `0x140866c00` | `virtual ~CTextLogFile()` |

### Vftable `0x142d9b308` · subobject +0x0 · 1 slots

COL `0x14324dcf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140867dc0` | `CTextLogFile::~CTextLogFile` | yes |

Vftable symbol(s): `??_7CTextLogFile@@6B@`

## CThread

**class** · size 0x18 (pin) · vftable `0x142ceee30` · source `src/ms2/placeholder/cthread.h:6` · status partial

RTTI `and` · TD `0x143a54848` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

> // CThread: RTTI and deleting destructor establish the 0x18-byte worker base.

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `DWORD` | `m_threadId` |  |
| - | `HANDLE` | `m_thread` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CThread` | - | `virtual ~CThread()` |
| 1 | own | `vfunc_1` | `0x1401d4030` | `virtual unsigned int vfunc_1(`<br>`void*, Unk_140659080&)` |

### Vftable `0x142ceee30` · subobject +0x0 · 2 slots

COL `0x143227050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d2dd0` | `CThread::~CThread` | yes |
| 1 | `0x1401d4030` | `CThread::vfunc_1` | yes |

Vftable symbol(s): `??_7CThread@@6B@`

## CTwoCircleCollision

**class** · size 0xb0 (pin) · bases `CBaseCollision` (source) · vftable `0x142f88a18` · source `src/ms2/placeholder/ctwocirclecollision.h:9` · status partial

RTTI `CTwoCircleCollision` · TD `0x143a976a8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseCollision` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `NiMeshPtr` | `m_spInner` | inner circle mesh |
| +0x80 | `NiMeshPtr` | `m_spOuter` | outer circle mesh |
| +0x88 | `NiMeshPtr` | `m_aspDraw[2]` | meshes vfunc_1 renders |
| +0x98 | `float` | `m_fInnerRadius` |  |
| +0x9c | `float` | `m_fOuterRadius` |  |
| +0xa0 | `Vector3` | `m_ptCenter` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTwoCircleCollision` | `0x141868bd0` | `virtual`<br>`~CTwoCircleCollision(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141868d10` | `virtual void vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141868c60` | `virtual void vfunc_3(`<br>`Vector3 ptPos, Vector3`<br>`ptDir, float fScale)` |
| 5 | own | `vfunc_5` | `0x141868db0` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x1418694c0` | `virtual float vfunc_6(`<br>`)` |

### Vftable `0x142f88a18` · subobject +0x0 · 8 slots

COL `0x1432bb040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141869480` | `CTwoCircleCollision::~CTwoCircleCollision` | yes |
| 1 | `0x141868d10` | `CTwoCircleCollision::vfunc_1` | yes |
| 2 | `0x1409fbff0` | `CBaseCollision::vfunc_2` | yes |
| 3 | `0x141868c60` | `CTwoCircleCollision::vfunc_3` | yes |
| 4 | `0x1409fc040` | `CBaseCollision::vfunc_4` | yes |
| 5 | `0x141868db0` | `CTwoCircleCollision::vfunc_5` | yes |
| 6 | `0x1418694c0` | `CTwoCircleCollision::vfunc_6` | yes |
| 7 | `0x1409fc050` | `CBaseCollision::vfunc_7` | yes |

Vftable symbol(s): `??_7CTwoCircleCollision@@6B@`

## Cube

**class** · size 0x110 (pin) · bases `CPtred` (source) · vftable `0x142da1c38` · source `src/ms2/placeholder/cube.h:28` · status partial

RTTI `Cube` · TD `0x143a67198` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // Cube (RTTI), heap-only declaration from ctor1408b4a00/dtor1408b4da0.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObjectCount<class`<br>`Cube>` | 24 | -1 | 0 | 0 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `field18` |  |
| +0x20 | `efd::SmartPointer<egf:`<br>`:Entity>` | `entity` |  |
| +0x28 | `Unk_PayloadPtr<`<br>`CubeItemInfo>` | `item` |  |
| +0x38 | `#ifdef`<br>`MS2_CUBE_POSITION_POINT`<br>`Unk_CubePoint` | `position` | Cube::Cube (ugcmapoptions):<br>the exe zeroes it with the<br>Unk_CubePoint ctor |
| +0x38 | `#else Unk_Int3` | `position` | trivial elsewhere: the<br>by-value position args in<br>other units don't slice |
| +0x80 | `Unk_PayloadPtr<`<br>`ObjectWeaponInfo>` | `weapon` |  |
| +0x90 | `NiPoint3` | `offset` |  |
| +0xa0 | `CString` | `textA0` |  |
| - | `float` | `fieldB8` | static angle (copied from<br>ItemInstallData::staticAngle<br>by 0x1408a0480) |
| +0xbc | `NiPoint3` | `pointBc` |  |
| - | `bool` | `fieldD0` |  |
| +0xe0 | `Unk_CubeTextRecord` | `record` |  |
| +0x100 | `Unk_PayloadPtr<`<br>`NoticeCubeInfo>` | `notice` |  |
| static | `long` | `ms_nCount` | live instances (ctor/dtor) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Cube` | - | `virtual ~Cube()` |

### Vftable `0x142da1c38` · subobject +0x0 · 1 slots

COL `0x1432503b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b74b0` | `Cube::~Cube` | yes |

Vftable symbol(s): `??_7Cube@@6B@`

## CubeItemInfo

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142da1bd8` · source `src/ms2/placeholder/cubeiteminfo.h:12` · status partial

RTTI `CubeItemInfo` · TD `0x143a67238` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `itemId` |  |
| - | `__int64` | `instanceId` |  |
| - | `__int64` | `count` |  |
| +0x30 | `MS2Ptr<CUgcItemLook>` | `look` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CubeItemInfo` | - | `virtual ~CubeItemInfo()` |

### Vftable `0x142da1bd8` · subobject +0x0 · 1 slots

COL `0x1432505b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408b74f0` | `CubeItemInfo::~CubeItemInfo` | yes |

Vftable symbol(s): `??_7CubeItemInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_4.cpp:203`

## CUgcDownloadDown

**class** · size 0xf8 (pin) · bases `CThread`, `TSingleton<CUgcDownloadDown>` (source) · vftable `0x142f8b228` (base subobject) · source `src/ms2/placeholder/cugcdownloaddown.h:22` · status partial

RTTI `CUgcDownloadDown` · TD `0x143a97b48` · 2 RTTI vftables, 3 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // cugcdownloaddown.h - PLACEHOLDER for CUgcDownloadDown (RTTI .?AVCUgcDownloadDown@@, 0xf8 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CUgcDownloadDown>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CLockCriticalSection` | `m_lock` |  |
| +0x50 | `CCtrlMap` | `m_mapWait` | queued, not started |
| +0x80 | `CCtrlMap` | `m_mapActive` | started |
| +0xb0 | `CCtrlMap` | `m_mapAll` | every unfinished download |
| +0xe0 | `HANDLE` | `m_hEvent` |  |
| +0xe8 | `HANDLE` | `m_hSemaphore` | one count per queued download |
| +0xf0 | `int` | `m_bStop` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadDown` | `0x141874b40` | `virtual`<br>`~CUgcDownloadDown()` |
| 1 | own | `vfunc_1` | `0x141874c20` | `virtual unsigned int`<br>`vfunc_1(void* pParam,`<br>`Unk_140659080& start)` |

### Vftable `0x142f8b228` · subobject +0x0 · 2 slots

COL `0x1432bc038` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418783e0` | `CUgcDownloadDown::~CUgcDownloadDown` | yes |
| 1 | `0x141874c20` | `CUgcDownloadDown::vfunc_1` | yes |

### Vftable `0x142f8b240` · subobject +0x18 · 1 slots

COL `0x1432bc138` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877eb0` | `CUgcDownloadDown::~CUgcDownloadDown` | yes |

Vftable symbol(s): `??_7CUgcDownloadDown@@6BCThread@@@`, `??_7CUgcDownloadDown@@6B?$TSingleton@VCUgcDownloadDown@@@@@`

## CUgcDownloadLoad

**class** · size 0x98 (pin) · bases `CThread`, `TSingleton<CUgcDownloadLoad>` (source) · vftable `0x142f89388` (base subobject) · source `src/ms2/placeholder/cugcdownloadload.h:17` · status partial

RTTI `CUgcLoadData::CUgcDownloadLoad` · TD `0x143a976d8` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, rtti-vftables

> // One downloaded file waiting to be loaded (RTTI .?AVCUgcLoadData@CUgcDownloadLoad@@, 0x38 bytes).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CUgcDownloadLoad>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CLockCriticalSection` | `m_lock` |  |
| +0x50 | `CAtlList<MS2Ptr<`<br>`CUgcLoadData> >` | `m_list` |  |
| +0x80 | `HANDLE` | `m_hEvent` |  |
| +0x88 | `HANDLE` | `m_hSemaphore` | one count per queued file |
| +0x90 | `int` | `m_bStop` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadLoad` | - | `virtual ~CUgcDownloadLoad()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned int vfunc_1(`<br>`void* pParam, Unk_140659080&`<br>`start)` |

### Vftable `0x142f89388` · subobject +0x0 · 2 slots

COL `0x1432bb0c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14186e690` | `CUgcDownloadLoad::~CUgcDownloadLoad` | yes |
| 1 | `0x14186d350` | `CUgcDownloadLoad::vfunc_1` | yes |

### Vftable `0x142f893a0` · subobject +0x18 · 1 slots

COL `0x1432bb1c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14186e600` | `CUgcDownloadLoad::~CUgcDownloadLoad` | yes |

Vftable symbol(s): `??_7CUgcDownloadLoad@@6BCThread@@@`, `??_7CUgcDownloadLoad@@6B?$TSingleton@VCUgcDownloadLoad@@@@@`

*Nested types:* `CUgcLoadData`

## CUgcGetCostTable

**class** · size 0x68 (pin) · bases `TSingleton<CUgcGetCostTable>` (source) · vftable `0x142da0038` · source `src/ms2/placeholder/cugcgetcosttable.h:18` · status partial

RTTI `CUgcGetCostTable` · TD `0x143a66fa0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cugcgetcosttable.h - PLACEHOLDER for CUgcGetCostTable (RTTI .?AVCUgcGetCostTable@@, 0x68 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CUgcGetCostTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `CostMap` | `m_table` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcGetCostTable` | `0x140898070` | `virtual`<br>`~CUgcGetCostTable()` |

### Vftable `0x142da0038` · subobject +0x0 · 1 slots

COL `0x14324fdb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a1d0` | `CUgcGetCostTable::~CUgcGetCostTable` | yes |

Vftable symbol(s): `??_7CUgcGetCostTable@@6B@`

## CUgcItemLook

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d9ff78` · source `src/ms2/placeholder/cugcitemlook.h:11` · status partial

RTTI `CUgcItemLook` · TD `0x143a66a58` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `CStringA` | `m_str20` |  |
| +0x28 | `CStringW` | `m_str28` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x34 | `int` | `m_n34` |  |
| +0x38 | `__int64` | `m_n38` |  |
| +0x40 | `__int64` | `m_n40` |  |
| +0x48 | `CStringW` | `m_str48` |  |
| +0x50 | `__int64` | `m_n50` |  |
| +0x58 | `CStringA` | `m_strUrl` |  |
| +0x60 | `int` | `m_n60` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcItemLook` | `0x140892bf0` | `virtual ~CUgcItemLook()` |

### Vftable `0x142d9ff78` · subobject +0x0 · 1 slots

COL `0x14324ed18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14089a310` | `CUgcItemLook::~CUgcItemLook` | yes |

Vftable symbol(s): `??_7CUgcItemLook@@6B@`

## CUgcManager

**class** · size 0x1c0 (pin) · bases `TSingleton<CUgcManager>` (source) · vftable `0x142f8dd68` · source `src/ms2/placeholder/cugcmanager.h:130` · status partial

RTTI `CUgcManager` · TD `0x143a97e20` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cugcmanager.h - PLACEHOLDER for CUgcManager (RTTI .?AVCUgcManager@@, 0x1c0 bytes, vftable 0x142f8dd68). NOT an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CUgcManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `int` | `m_bInit` |  |
| +0x3c | `int` | `m_nMode` | 1: uploads are<br>disabled |
| +0x40 | `bool` | `m_bReserveChanged` |  |
| +0x44 | `int` | `m_bLocked` | an upload is being<br>sent |
| +0x48 | `MS2Ptr<`<br>`CUgcUploadCtrl>` | `m_spUpload` | the current upload |
| +0x58 | `CAtlArray<MS2Ptr<`<br>`CUploadFile> >` | `m_files` |  |
| +0x78 | `CAtlArray<CStringW>` | `m_extensions` | the file types an<br>upload may use |
| +0x98 | `CCtrlMap` | `m_mapDownload` |  |
| +0xc8 | `std::set<CString>` | `m_setC8` |  |
| +0xd8 | `CRBMap<unsigned int,`<br>`MS2Ptr<`<br>`CUgcRegistBanner> >` | `m_mapBanner` | banner id -><br>registration |
| +0x108 | `CRBMap<unsigned int,`<br>`Unk_UgcBoxPtr<`<br>`CReserveMap> >` | `m_mapReserve` | banner id -><br>reservations |
| +0x138 | `CRBMap<unsigned int,`<br>`efd::SmartPointer<`<br>`NiTexture> >` | `m_mapTexture` | object id -> image |
| +0x168 | `efd::SmartPointer<`<br>`NiTexture>` | `m_spDefaultTexture` |  |
| +0x170 | `CAtlArray<MS2Ptr<`<br>`CUgcBannerRollingImage>`<br>`>` | `m_rollingImages` |  |
| +0x190 | `std::map<CStringW,`<br>`CStringW>` | `m_map190` |  |
| +0x1a0 | `__int64` | `m_n1a0` |  |
| +0x1a8 | `CString` | `m_str1a8` |  |
| +0x1b0 | `CStringW` | `m_str1b0` |  |
| +0x1b8 | `CStringW` | `m_str1b8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcManager` | `0x14187eff0` | `virtual ~CUgcManager()` |

### Vftable `0x142f8dd68` · subobject +0x0 · 1 slots

COL `0x1432bc368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141894790` | `CUgcManager::~CUgcManager` | yes |

Vftable symbol(s): `??_7CUgcManager@@6B@`

## CUgcUploadCtrl

**class** · size 0xe8 (pin) · bases `CUgcUpload` (source) · vftable `0x142f8f020` · source `src/ms2/placeholder/cugcuploadctrl.h:266` · status partial

RTTI `CUgcUploadCtrl` · TD `0x143a97f10` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // cugcuploadctrl.h - PLACEHOLDER for CUgcUploadCtrl (RTTI .?AVCUgcUploadCtrl@@, 0xe8 bytes, vftable 0x142f8f020) and the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcUpload` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x98 | `MS2Ptr<IUgcViewer>` | `m_spViewer` |  |
| +0xa8 | `MS2Ptr<CUploadFile>` | `m_spFile` |  |
| +0xb8 | `__int64` | `m_itemUid` |  |
| +0xc0 | `CStringW` | `m_strResult` |  |
| +0xc8 | `MS2Ptr<CUgcUploadCtrl>` | `m_spImage` | the second upload of a<br>blueprint (the image) |
| +0xd8 | `int` | `m_nDialog` |  |
| - | `int` | `m_unk_dc` |  |
| +0xe0 | `__int64` | `m_nExtra` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcUploadCtrl` | `0x1418a3740` | `virtual ~CUgcUploadCtrl(`<br>`)` |

### Vftable `0x142f8f020` · subobject +0x0 · 1 slots

COL `0x1432bc658` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a6de0` | `CUgcUploadCtrl::~CUgcUploadCtrl` | yes |

Vftable symbol(s): `??_7CUgcUploadCtrl@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:80`

## CUgcViewerBanner

**class** · size 0x88 (pin) · bases `IUgcViewer` (source) · vftable `0x142f8ece8` · source `src/ms2/placeholder/cugcuploadctrl.h:213` · status partial

RTTI `CUgcViewerBanner` · TD `0x143a97f38` · 1 RTTI vftables, 14 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcViewer` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcBannerPost` | `m_post` | the posted banner (its<br>m_nBannerId at +0x30) |
| +0x68 | `int` | `m_nLoaded` | the decal state |
| +0x70 | `efd::SmartPointer<`<br>`NiTexture>` | `m_spImage` | the image shown on the<br>banner |
| +0x78 | `Unk_BannerPtr` | `m_spBanner` | the banner row<br>(TPtr<CFieldBannerData>) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcViewerBanner` | `0x1418a0250` | `virtual`<br>`~CUgcViewerBanner()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`MS2Ptr<CUploadFile>`<br>`spFile)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`COutPacket& packet)` |
| 9 | own | `vfunc_9` | - | `virtual int vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual __int64`<br>`vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual CString`<br>`vfunc_11()` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`MS2Ptr<IUgcProxy>`<br>`spProxy)` |

### Vftable `0x142f8ece8` · subobject +0x0 · 14 slots

COL `0x1432bc7f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a6e20` | `CUgcViewerBanner::~CUgcViewerBanner` | yes |
| 1 | `0x1418a02f0` | `CUgcViewerBanner::vfunc_1` | yes |
| 2 | `0x1418a04d0` | `CUgcViewerBanner::vfunc_2` | yes |
| 3 | `0x1418a0580` | `CUgcViewerBanner::vfunc_3` | yes |
| 4 | `0x1418a0800` | `CUgcViewerBanner::vfunc_4` | yes |
| 5 | `0x1418a0b10` | `CUgcViewerBanner::vfunc_5` | yes |
| 6 | `0x1418a0e20` | `CUgcViewerBanner::vfunc_6` | yes |
| 7 | `0x1418a71b0` | `IUgcViewer::vfunc_7` | yes |
| 8 | `0x1418a70b0` | `IUgcViewer::vfunc_8` | yes |
| 9 | `0x1418a0f20` | `CUgcViewerBanner::vfunc_9` | yes |
| 10 | `0x1418a70e0` | `CUgcViewerBanner::vfunc_10` | yes |
| 11 | `0x1418a0d70` | `CUgcViewerBanner::vfunc_11` | yes |
| 12 | `0x1418a71c0` | `IUgcViewer::vfunc_12` | yes |
| 13 | `0x1418a0e60` | `CUgcViewerBanner::vfunc_13` | yes |

Vftable symbol(s): `??_7CUgcViewerBanner@@6B@`

## CUgcViewerBlueprintImage

**class** · size 0xf0 (pin) · bases `IUgcViewer` (source) · vftable `0x142f8efb0` · source `src/ms2/placeholder/cugcuploadctrl.h:243` · status partial

RTTI `CUgcViewerBlueprintImage` · TD `0x143a98018` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcViewer` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcBlueprintImageProxy` | `m_proxy` | m_n18 =<br>CBlueprintItemData::m_n18,<br>m_n20 = the item |
| +0x50 | `CUgcItemIconPC` | `m_icon` |  |
| +0xe8 | `int` | `m_bRefreshed` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcViewerBlueprintImage` | `0x1418a30f0` | `virtual`<br>`~CUgcViewerBlueprintImage(`<br>`)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`MS2Ptr<CUploadFile>`<br>`spFile)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`COutPacket& packet)` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(`<br>`MS2Ptr<IUgcProxy>`<br>`spProxy, int nKind)` |
| 10 | own | `vfunc_10` | - | `virtual __int64`<br>`vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual CString`<br>`vfunc_11()` |

### Vftable `0x142f8efb0` · subobject +0x0 · 13 slots

COL `0x1432bcb20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a6e60` | `CUgcViewerBlueprintImage::`<br>`~CUgcViewerBlueprintImage` | yes |
| 1 | `0x1418a71e0` | `IUgcViewer::vfunc_1` | yes |
| 2 | `0x1418a70a0` | `IUgcViewer::vfunc_2` | yes |
| 3 | `0x1418a3140` | `CUgcViewerBlueprintImage::vfunc_3` | yes |
| 4 | `0x1418a33a0` | `CUgcViewerBlueprintImage::vfunc_4` | yes |
| 5 | `0x1418a33d0` | `CUgcViewerBlueprintImage::vfunc_5` | yes |
| 6 | `0x1418a34a0` | `CUgcViewerBlueprintImage::vfunc_6` | yes |
| 7 | `0x1418a71b0` | `IUgcViewer::vfunc_7` | yes |
| 8 | `0x1418a34e0` | `CUgcViewerBlueprintImage::vfunc_8` | yes |
| 9 | `0x1418a7180` | `IUgcViewer::vfunc_9` | yes |
| 10 | `0x1418a70f0` | `CUgcViewerBlueprintImage::vfunc_10` | yes |
| 11 | `0x1418a33f0` | `CUgcViewerBlueprintImage::vfunc_11` | yes |
| 12 | `0x1418a71c0` | `IUgcViewer::vfunc_12` | yes |

Vftable symbol(s): `??_7CUgcViewerBlueprintImage@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:74`

## CUgcViewerCube

**class** · size 0x108 (pin) · bases `IUgcViewer` (source) · vftable `0x142f8ec78` · source `src/ms2/placeholder/cugcuploadctrl.h:85` · status partial

RTTI `CUgcViewerCube` · TD `0x143a97c20` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcViewer` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcItemCube` | `m_item` |  |
| +0x68 | `CUgcItemIconPC` | `m_icon` |  |
| +0x100 | `CString` | `m_strMesh` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcViewerCube` | `0x14189f840` | `virtual ~CUgcViewerCube(`<br>`)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`MS2Ptr<CUploadFile>`<br>`spFile)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`COutPacket& packet)` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(`<br>`MS2Ptr<IUgcProxy>`<br>`spProxy, int nKind)` |
| 10 | own | `vfunc_10` | - | `virtual __int64 vfunc_10(`<br>`)` |
| 11 | own | `vfunc_11` | - | `virtual CString vfunc_11(`<br>`)` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(`<br>`__int64 itemUid)` |

### Vftable `0x142f8ec78` · subobject +0x0 · 13 slots

COL `0x1432bc768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a6ea0` | `CUgcViewerCube::~CUgcViewerCube` | yes |
| 1 | `0x1418a71e0` | `IUgcViewer::vfunc_1` | yes |
| 2 | `0x14189f8b0` | `CUgcViewerCube::vfunc_2` | yes |
| 3 | `0x14189fab0` | `CUgcViewerCube::vfunc_3` | yes |
| 4 | `0x14189fcd0` | `CUgcViewerCube::vfunc_4` | yes |
| 5 | `0x14189fd80` | `CUgcViewerCube::vfunc_5` | yes |
| 6 | `0x14189ff60` | `CUgcViewerCube::vfunc_6` | yes |
| 7 | `0x1418a71b0` | `IUgcViewer::vfunc_7` | yes |
| 8 | `0x14189ffa0` | `CUgcViewerCube::vfunc_8` | yes |
| 9 | `0x1418a7180` | `IUgcViewer::vfunc_9` | yes |
| 10 | `0x1418a7100` | `CUgcViewerCube::vfunc_10` | yes |
| 11 | `0x14189fe90` | `CUgcViewerCube::vfunc_11` | yes |
| 12 | `0x1418a00e0` | `CUgcViewerCube::vfunc_12` | yes |

Vftable symbol(s): `??_7CUgcViewerCube@@6B@`

## CUgcViewerEquip

**class** · size 0x128 (pin) · bases `IUgcViewer` (source) · vftable `0x142f8ec08` · source `src/ms2/placeholder/cugcuploadctrl.h:50` · status partial

RTTI `CUgcViewerEquip` · TD `0x143a97bf8` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcViewer` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcItemPC` | `m_item` |  |
| +0x68 | `CUgcItemIconPC` | `m_icon` |  |
| +0x100 | `CString` | `m_strMesh` | the UGC mesh name of the<br>item |
| +0x108 | `int` | `m_n108` |  |
| +0x110 | `efd::SmartPointer<`<br>`NiAVObject>` | `m_spMesh` |  |
| +0x118 | `efd::SmartPointer<`<br>`NiTexturingProperty>` | `m_spProperty` |  |
| +0x120 | `efd::SmartPointer<`<br>`NiSourceTexture>` | `m_spTexture` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcViewerEquip` | `0x14189ed40` | `virtual ~CUgcViewerEquip(`<br>`)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`MS2Ptr<CUploadFile>`<br>`spFile)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`COutPacket& packet)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(`<br>`void* p)` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(`<br>`MS2Ptr<IUgcProxy>`<br>`spProxy, int nKind)` |
| 10 | own | `vfunc_10` | - | `virtual __int64 vfunc_10(`<br>`)` |
| 11 | own | `vfunc_11` | - | `virtual CString vfunc_11(`<br>`)` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(`<br>`__int64 itemUid)` |

### Vftable `0x142f8ec08` · subobject +0x0 · 13 slots

COL `0x1432bc6e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a6ee0` | `CUgcViewerEquip::~CUgcViewerEquip` | yes |
| 1 | `0x1418a71e0` | `IUgcViewer::vfunc_1` | yes |
| 2 | `0x14189ee30` | `CUgcViewerEquip::vfunc_2` | yes |
| 3 | `0x14189f040` | `CUgcViewerEquip::vfunc_3` | yes |
| 4 | `0x14189f260` | `CUgcViewerEquip::vfunc_4` | yes |
| 5 | `0x14189f360` | `CUgcViewerEquip::vfunc_5` | yes |
| 6 | `0x14189f560` | `CUgcViewerEquip::vfunc_6` | yes |
| 7 | `0x14189f5a0` | `CUgcViewerEquip::vfunc_7` | yes |
| 8 | `0x14189f5c0` | `CUgcViewerEquip::vfunc_8` | yes |
| 9 | `0x1418a7180` | `IUgcViewer::vfunc_9` | yes |
| 10 | `0x1418a7110` | `CUgcViewerEquip::vfunc_10` | yes |
| 11 | `0x14189f490` | `CUgcViewerEquip::vfunc_11` | yes |
| 12 | `0x14189f700` | `CUgcViewerEquip::vfunc_12` | yes |

Vftable symbol(s): `??_7CUgcViewerEquip@@6B@`

## CUgcViewerGuildMark

**class** · size 0x48 (pin) · bases `IUgcViewer` (source) · vftable `0x142f8ee50` · source `src/ms2/placeholder/cugcuploadctrl.h:173` · status partial

RTTI `CUgcViewerGuildMark` · TD `0x143a97fb8` · 1 RTTI vftables, 14 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcViewer` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcGuildMarkProxy` | `m_mark` |  |
| +0x40 | `int` | `m_bRefreshed` |  |
| - | `char` | `m_pad_44[0x48 - 0x44]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcViewerGuildMark` | `0x1418a1bd0` | `virtual`<br>`~CUgcViewerGuildMark(`<br>`)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`MS2Ptr<CUploadFile>`<br>`spFile)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`COutPacket& packet)` |
| 9 | own | `vfunc_9` | - | `virtual int vfunc_9(`<br>`)` |
| 10 | own | `vfunc_10` | - | `virtual __int64`<br>`vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual CString`<br>`vfunc_11()` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`MS2Ptr<IUgcProxy>`<br>`spProxy)` |

### Vftable `0x142f8ee50` · subobject +0x0 · 14 slots

COL `0x1432bc988` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a6f20` | `CUgcViewerGuildMark::~CUgcViewerGuildMark` | yes |
| 1 | `0x1418a71e0` | `IUgcViewer::vfunc_1` | yes |
| 2 | `0x1418a70a0` | `IUgcViewer::vfunc_2` | yes |
| 3 | `0x1418a1c10` | `CUgcViewerGuildMark::vfunc_3` | yes |
| 4 | `0x1418a1ee0` | `CUgcViewerGuildMark::vfunc_4` | yes |
| 5 | `0x1418a1f20` | `CUgcViewerGuildMark::vfunc_5` | yes |
| 6 | `0x1418a2000` | `CUgcViewerGuildMark::vfunc_6` | yes |
| 7 | `0x1418a71b0` | `IUgcViewer::vfunc_7` | yes |
| 8 | `0x1418a70b0` | `IUgcViewer::vfunc_8` | yes |
| 9 | `0x1418a2100` | `CUgcViewerGuildMark::vfunc_9` | yes |
| 10 | `0x1418a7120` | `CUgcViewerGuildMark::vfunc_10` | yes |
| 11 | `0x1418a1f40` | `CUgcViewerGuildMark::vfunc_11` | yes |
| 12 | `0x1418a71c0` | `IUgcViewer::vfunc_12` | yes |
| 13 | `0x1418a2040` | `CUgcViewerGuildMark::vfunc_13` | yes |

Vftable symbol(s): `??_7CUgcViewerGuildMark@@6B@`

## CUgcViewerGuildPoster

**class** · size 0x50 (pin) · bases `IUgcViewer` (source) · vftable `0x142f8eec8` · source `src/ms2/placeholder/cugcuploadctrl.h:192` · status partial

RTTI `CUgcViewerGuildPoster` · TD `0x143a97fe8` · 1 RTTI vftables, 14 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcViewer` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcGuildPosterProxy` | `m_poster` |  |
| +0x48 | `int` | `m_bRefreshed` |  |
| - | `char` | `m_pad_4c[0x50 - 0x4c]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcViewerGuildPoster` | `0x1418a21a0` | `virtual`<br>`~CUgcViewerGuildPoster(`<br>`)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`MS2Ptr<CUploadFile>`<br>`spFile)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`COutPacket& packet)` |
| 9 | own | `vfunc_9` | - | `virtual int vfunc_9(`<br>`)` |
| 10 | own | `vfunc_10` | - | `virtual __int64`<br>`vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual CString`<br>`vfunc_11()` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`MS2Ptr<IUgcProxy>`<br>`spProxy)` |

### Vftable `0x142f8eec8` · subobject +0x0 · 14 slots

COL `0x1432bca10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a6f60` | `CUgcViewerGuildPoster::`<br>`~CUgcViewerGuildPoster` | yes |
| 1 | `0x1418a71e0` | `IUgcViewer::vfunc_1` | yes |
| 2 | `0x1418a70a0` | `IUgcViewer::vfunc_2` | yes |
| 3 | `0x1418a21e0` | `CUgcViewerGuildPoster::vfunc_3` | yes |
| 4 | `0x1418a2520` | `CUgcViewerGuildPoster::vfunc_4` | yes |
| 5 | `0x1418a25d0` | `CUgcViewerGuildPoster::vfunc_5` | yes |
| 6 | `0x1418a26b0` | `CUgcViewerGuildPoster::vfunc_6` | yes |
| 7 | `0x1418a71b0` | `IUgcViewer::vfunc_7` | yes |
| 8 | `0x1418a70b0` | `IUgcViewer::vfunc_8` | yes |
| 9 | `0x1418a27b0` | `CUgcViewerGuildPoster::vfunc_9` | yes |
| 10 | `0x1418a7130` | `CUgcViewerGuildPoster::vfunc_10` | yes |
| 11 | `0x1418a25f0` | `CUgcViewerGuildPoster::vfunc_11` | yes |
| 12 | `0x1418a71c0` | `IUgcViewer::vfunc_12` | yes |
| 13 | `0x1418a26f0` | `CUgcViewerGuildPoster::vfunc_13` | yes |

Vftable symbol(s): `??_7CUgcViewerGuildPoster@@6B@`

## CUgcViewerProfile

**class** · size 0x60 (pin) · bases `IUgcViewer` (source) · vftable `0x142f8ed60` · source `src/ms2/placeholder/cugcuploadctrl.h:137` · status partial

RTTI `CUgcViewerProfile` · TD `0x143a97f60` · 1 RTTI vftables, 14 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcViewer` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcUserProxy` | `m_user` |  |
| +0x58 | `int` | `m_bRefreshed` |  |
| - | `char` | `m_pad_5c[0x60 - 0x5c]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcViewerProfile` | `0x1418a1160` | `virtual`<br>`~CUgcViewerProfile()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`MS2Ptr<CUploadFile>`<br>`spFile)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 9 | own | `vfunc_9` | - | `virtual int vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual __int64`<br>`vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual CString`<br>`vfunc_11()` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`MS2Ptr<IUgcProxy>`<br>`spProxy)` |

### Vftable `0x142f8ed60` · subobject +0x0 · 14 slots

COL `0x1432bc878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a6fa0` | `CUgcViewerProfile::~CUgcViewerProfile` | yes |
| 1 | `0x1418a71e0` | `IUgcViewer::vfunc_1` | yes |
| 2 | `0x1418a70a0` | `IUgcViewer::vfunc_2` | yes |
| 3 | `0x1418a11a0` | `CUgcViewerProfile::vfunc_3` | yes |
| 4 | `0x1418a1430` | `CUgcViewerProfile::vfunc_4` | yes |
| 5 | `0x1418a1470` | `CUgcViewerProfile::vfunc_5` | yes |
| 6 | `0x1418a71a0` | `IUgcViewer::vfunc_6` | yes |
| 7 | `0x1418a71b0` | `IUgcViewer::vfunc_7` | yes |
| 8 | `0x1418a70b0` | `IUgcViewer::vfunc_8` | yes |
| 9 | `0x1418a1600` | `CUgcViewerProfile::vfunc_9` | yes |
| 10 | `0x1418a7140` | `CUgcViewerProfile::vfunc_10` | yes |
| 11 | `0x1418a1490` | `CUgcViewerProfile::vfunc_11` | yes |
| 12 | `0x1418a71c0` | `IUgcViewer::vfunc_12` | yes |
| 13 | `0x1418a1540` | `CUgcViewerProfile::vfunc_13` | yes |

Vftable symbol(s): `??_7CUgcViewerProfile@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder)

