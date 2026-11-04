# Client gameplay (src/ms2/client/ms2) (S - T)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 94 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## StateFishingFloat

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142e3bd18` · source `src/ms2/client/ms2/statefishingdata.h:90` · status partial

RTTI `StateFishingFloat` · TD `0x143a789e8` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateFishingFloat` | `0x140ddbf90` | `virtual`<br>`~StateFishingFloat()` |
| 1 | own | `vfunc_1` | `0x140ddcc70` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x140ddbff0` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140ddbfc0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140ddbfe0` | `virtual void vfunc_5(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x140ddc180` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x140ddc240` | `virtual void vfunc_9(`<br>`double fTime)` |

### Vftable `0x142e3bd18` · subobject +0x0 · 36 slots

COL `0x143275628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ddcb90` | `StateFishingFloat::~StateFishingFloat` | yes |
| 1 | `0x140ddcc70` | `StateFishingFloat::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140ddbff0` | `StateFishingFloat::vfunc_3` | yes |
| 4 | `0x140ddbfc0` | `StateFishingFloat::vfunc_4` | yes |
| 5 | `0x140ddbfe0` | `StateFishingFloat::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x140ddc180` | `StateFishingFloat::vfunc_8` | yes |
| 9 | `0x140ddc240` | `StateFishingFloat::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateFishingFloat@@6B@`

## StateFloat

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142f6e4d8` · source `src/ms2/client/ms2/statefloat.h:15` · status full

RTTI `StateFloat` · TD `0x143a95f10` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_nBand` | surface band the actor is in |
| +0x44 | `bool` | `m_bBandChanged` | the band changed since the last check |

### Vftable `0x142f6e4d8` · subobject +0x0 · 36 slots

COL `0x1432b67e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c88b0` | `StateFloat::~StateFloat` | - |
| 1 | `0x1417c88f0` | `StateFloat::vfunc_1` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417c8310` | `StateFloat::vfunc_3` | - |
| 4 | `0x1417c82d0` | `StateFloat::vfunc_4` | - |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417c84b0` | `StateFloat::vfunc_8` | - |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateFloat@@6B@`

## StateGlide

**class** · size 0xa0 (pin) · bases `StateMoveSkill` (source) · vftable `0x142f6e830` · source `src/ms2/client/ms2/stateglide.h:16` · status partial

RTTI `StateGlide` · TD `0x143a95f38` · 1 RTTI vftables, 39 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateMoveSkill` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `State` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `int` | `m_nAnim` | the animation set playing<br>(99 or 100) |
| +0x7c | `int` | `m_nEffect` | effect id (0 = none) |
| +0x80 | `MS2Ptr<SkillGlideData>` | `m_spRow` |  |
| +0x90 | `float` | `m_fTime` |  |
| +0x94 | `float` | `m_fStartZ` |  |
| +0x98 | `bool` | `m_bHeightErr` |  |
| +0x99 | `bool` | `m_bTooHigh` |  |
| - | `char` | `m_pad_9a[6]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateGlide` | `0x1417c89e0` | `virtual ~StateGlide()` |
| 1 | own | `vfunc_1` | `0x1417ca260` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417c8f60` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417c8a60` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417c9110` | `virtual void vfunc_5(int n)` |
| 7 | own | `vfunc_7` | `0x1417c9250` | `virtual void vfunc_7(int n)` |
| 8 | own | `vfunc_8` | `0x1417c92a0` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417c9360` | `virtual void vfunc_9(double`<br>`fTime)` |
| 22 | own | `vfunc_22` | `0x1417c9710` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 27 | own | `vfunc_27` | `0x1417ca1e0` | `virtual MS2Ptr<StateData>`<br>`vfunc_27()` |
| 28 | own | `vfunc_28` | `0x1417c9660` | `virtual bool vfunc_28(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 38 | own | `vfunc_38` | `0x1417c9790` | `virtual bool vfunc_38(`<br>`StateData* pData)` |

### Vftable `0x142f6e830` · subobject +0x0 · 39 slots

COL `0x1432b6868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417ca1a0` | `StateGlide::~StateGlide` | yes |
| 1 | `0x1417ca260` | `StateGlide::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417c8f60` | `StateGlide::vfunc_3` | yes |
| 4 | `0x1417c8a60` | `StateGlide::vfunc_4` | yes |
| 5 | `0x1417c9110` | `StateGlide::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417c9250` | `StateGlide::vfunc_7` | yes |
| 8 | `0x1417c92a0` | `StateGlide::vfunc_8` | yes |
| 9 | `0x1417c9360` | `StateGlide::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417bef20` | `StateMoveSkill::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417c9710` | `StateGlide::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417ca1e0` | `StateGlide::vfunc_27` | yes |
| 28 | `0x1417c9660` | `StateGlide::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |
| 36 | `0x1417df480` | `StateMoveSkill::vfunc_36` | yes |
| 37 | `0x1417df4e0` | `StateMoveSkill::vfunc_37` | yes |
| 38 | `0x1417c9790` | `StateGlide::vfunc_38` | yes |

Vftable symbol(s): `??_7StateGlide@@6B@`

## StateGlideData

**class** · size 0x28 (pin) · bases `StateSkillData` (source) · vftable `0x142f6cf00` · source `src/ms2/client/ms2/statedata.h:128` · status partial

RTTI `StateGlideData` · TD `0x143a95bd0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateSkillData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `StateData` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_n20` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateGlideData` | `0x1417c1ba0` | `virtual ~StateGlideData(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x1417c1120` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417c1160` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6cf00` · subobject +0x0 · 3 slots

COL `0x1432b5bf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c1ec0` | `StateGlideData::~StateGlideData` | yes |
| 1 | `0x1417c1120` | `StateGlideData::vfunc_1` | yes |
| 2 | `0x1417c1160` | `StateGlideData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateGlideData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/avatarpc.cpp:270`

## StateGoToHome

**class** · size 0x50 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142f74000` (base subobject) · source `src/ms2/client/ms2/statesummon.h:46` · status full

RTTI `StateGoToHome` · TD `0x143a96480` · 2 RTTI vftables, 38 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | the cast-finished flag |

### Vftable `0x142f74000` · subobject +0x0 · 36 slots

COL `0x1432b7b78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f9ec0` | `StateGoToHome::~StateGoToHome` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417f82b0` | `StateGoToHome::vfunc_4` | - |
| 5 | `0x1417f84c0` | `StateGoToHome::vfunc_5` | - |
| 6 | `0x1417f8550` | `StateGoToHome::vfunc_6` | - |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417f8520` | `StateGoToHome::vfunc_8` | - |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417fa0c0` | `StateGoToHome::vfunc_20` | - |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142f74128` · subobject +0x40 · 2 slots

COL `0x1432b7c00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f85a0` | `StateGoToHome::OnCastingFinished` | - |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateGoToHome@@6BState@@@`, `??_7StateGoToHome@@6BICastingEventListener@@@`

## StateGrabTarget

**class** · size 0x68 (pin) · bases `State` (source) · vftable `0x142e9df50` · source `src/ms2/client/ms2/statedatagrabtarget.h:33` · status partial

RTTI `StateGrabTarget` · TD `0x143a811c0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `efd::Point3` | `m_kPos` | (the owner's position before<br>the grab) |
| +0x4c | `efd::Point3` | `m_kDir` | (the owner's direction<br>before the grab) |
| +0x58 | `MS2Ptr<`<br>`StateDataGrabTarget>` | `m_spGrab` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateGrabTarget` | `0x1410243f0` | `virtual ~StateGrabTarget(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141024c80` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x141024680` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x141024430` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1410245e0` | `virtual void vfunc_5(int`<br>`n)` |
| 8 | own | `vfunc_8` | `0x141024940` | `virtual void vfunc_8(`<br>`double fTime)` |
| 17 | own | `vfunc_17` | `0x141024a20` | `virtual int vfunc_17()` |
| 22 | own | `vfunc_22` | `0x1410249f0` | `virtual int vfunc_22(`<br>`MS2Ptr<Unk_StateArg22>`<br>`p)` |
| 27 | own | `vfunc_27` | `0x141024960` | `virtual MS2Ptr<`<br>`StateData> vfunc_27()` |

### Vftable `0x142e9df50` · subobject +0x0 · 36 slots

COL `0x143285598` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141024c40` | `StateGrabTarget::~StateGrabTarget` | yes |
| 1 | `0x141024c80` | `StateGrabTarget::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x141024680` | `StateGrabTarget::vfunc_3` | yes |
| 4 | `0x141024430` | `StateGrabTarget::vfunc_4` | yes |
| 5 | `0x1410245e0` | `StateGrabTarget::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x141024940` | `StateGrabTarget::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x141024a20` | `StateGrabTarget::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1410249f0` | `StateGrabTarget::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x141024960` | `StateGrabTarget::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateGrabTarget@@6B@`

## StateHit

**class** · size 0xd0 (pin) · bases `State` (source) · vftable `0x142f6eb98` · source `src/ms2/client/ms2/statehit.h:18` · status partial

RTTI `StateHit` · TD `0x143a95f60` · 1 RTTI vftables, 37 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `Timer` | `m_timer` |  |
| +0x78 | `efd::utf8string` | `m_strAnim` | the hit animation |
| +0x98 | `float` | `m_fEndTime` | the clock time the hit state ends |
| +0x9c | `float` | `m_f9c` |  |
| +0xa0 | `float` | `m_fA0` | the clock time the hit lasts until |
| +0xa4 | `float` | `m_fA4` | the duration |
| +0xa8 | `float` | `m_fA8` |  |
| +0xac | `float` | `m_fAc` | the actor's height when the hit<br>began |
| +0xb0 | `float` | `m_fB0` | the fly-away height |
| +0xb4 | `int` | `m_nB4` |  |
| +0xb8 | `int` | `m_nB8` |  |
| +0xbc | `int` | `m_nBc` |  |
| +0xc0 | `CString` | `m_strC0` | the animation name the record asks<br>for |
| +0xc8 | `bool` | `m_bC8` | the state has ended |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateHit` | `0x1417ca300` | `virtual ~StateHit()` |
| 1 | own | `vfunc_1` | `0x1417cb960` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417ca8a0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417ca370` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417caa10` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417cad10` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417caa80` | `virtual void vfunc_9(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x1417caaf0` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 15 | own | `vfunc_15` | `0x1417cb950` | `virtual int vfunc_15()` |
| 32 | own | `vfunc_32` | `0x1417cb980` | `virtual bool vfunc_32()` |
| 33 | own | `vfunc_33` | `0x1417cb9a0` | `virtual void vfunc_33(bool`<br>`b)` |
| 36 | own | `vfunc_36` | `0x1417cb120` | `virtual int vfunc_36()` |

### Vftable `0x142f6eb98` · subobject +0x0 · 37 slots

COL `0x1432b68f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417cb8d0` | `StateHit::~StateHit` | yes |
| 1 | `0x1417cb960` | `StateHit::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417ca8a0` | `StateHit::vfunc_3` | yes |
| 4 | `0x1417ca370` | `StateHit::vfunc_4` | yes |
| 5 | `0x1417caa10` | `StateHit::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417cad10` | `StateHit::vfunc_8` | yes |
| 9 | `0x1417caa80` | `StateHit::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417caaf0` | `StateHit::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417cb950` | `StateHit::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x1417cb980` | `StateHit::vfunc_32` | yes |
| 33 | `0x1417cb9a0` | `StateHit::vfunc_33` | yes |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |
| 36 | `0x1417cb120` | `StateHit::vfunc_36` | yes |

Vftable symbol(s): `??_7StateHit@@6B@`

## StateHitData

**class** · size 0x40 (pin) · bases `StateData` (source) · vftable `0x142f6cec0` · source `src/ms2/client/ms2/statedata.h:96` · status partial

RTTI `StateHitData` · TD `0x143a95b80` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `float` | `m_f18` | 1.0 the hit animation speed |
| +0x1c | `float` | `m_f1c` |  |
| +0x20 | `float` | `m_f20` | (not set by the ctor) |
| +0x24 | `float` | `m_f24` |  |
| +0x28 | `float` | `m_f28` |  |
| +0x2c | `int` | `m_n2c` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x38 | `CString` | `m_str` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateHitData` | `0x1417c1bc0` | `virtual ~StateHitData() =`<br>`default` |

### Vftable `0x142f6cec0` · subobject +0x0 · 3 slots

COL `0x1432b5ae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c1f00` | `StateHitData::~StateHitData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateHitData@@6B@`

## StateHitNPC

**class** · size 0x60 (pin) · bases `State` (source) · vftable `0x142f6ecc8` · source `src/ms2/client/ms2/statehit.h:64` · status partial

RTTI `StateHitNPC` · TD `0x143a95f80` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_n40` |  |
| +0x44 | `float` | `m_f44` |  |
| +0x48 | `float` | `m_fEndTime` |  |
| +0x4c | `float` | `m_f4c` |  |
| +0x50 | `float` | `m_f50` |  |
| +0x54 | `float` | `m_f54` |  |
| +0x58 | `float` | `m_f58` |  |
| +0x5c | `int` | `m_n5c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateHitNPC` | `0x1417cb370` | `virtual ~StateHitNPC()` |
| 1 | own | `vfunc_1` | `0x1417cb970` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417cb4c0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417cb3a0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 13 | own | `EndOfSequence` | `0x1417cb5d0` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |

### Vftable `0x142f6ecc8` · subobject +0x0 · 36 slots

COL `0x1432b6970` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417cb910` | `StateHitNPC::~StateHitNPC` | yes |
| 1 | `0x1417cb970` | `StateHitNPC::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417cb4c0` | `StateHitNPC::vfunc_3` | yes |
| 4 | `0x1417cb3a0` | `StateHitNPC::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417cb5d0` | `StateHitNPC::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateHitNPC@@6B@`

## StateHold

**class** · size 0xa8 (pin) · bases `StateMoveSkill` (source) · vftable `0x142f6ef68` · source `src/ms2/client/ms2/stateholddata.h:19` · status partial

RTTI `StateHold` · TD `0x143a95fd0` · 1 RTTI vftables, 39 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateMoveSkill` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `State` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `MS2Ptr<StateHoldData>` | `m_spHold` |  |
| +0x88 | `efd::Point3` | `m_kPos` | (the owner's position before<br>the hold) |
| +0x94 | `efd::Point3` | `m_kDir` | (the owner's direction before<br>the hold) |
| +0xa0 | `bool` | `m_bRiding` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateHold` | `0x1417cbc70` | `virtual ~StateHold()` |
| 1 | own | `vfunc_1` | `0x1417cd410` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417cbfa0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417cbcb0` | `virtual void vfunc_4(StateData*`<br>`pData)` |
| 5 | own | `vfunc_5` | `0x1417cbe70` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417cc440` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417cc5a0` | `virtual void vfunc_9(double`<br>`fTime)` |
| 15 | own | `vfunc_15` | `0x1417cccf0` | `virtual int vfunc_15()` |
| 16 | own | `vfunc_16` | `0x1417ccd20` | `virtual int vfunc_16()` |
| 27 | own | `vfunc_27` | `0x1417cd390` | `virtual MS2Ptr<StateData>`<br>`vfunc_27()` |
| 36 | own | `vfunc_36` | `0x1417cd120` | `virtual int vfunc_36()` |
| 37 | own | `vfunc_37` | `0x1417cd1b0` | `virtual int vfunc_37()` |

### Vftable `0x142f6ef68` · subobject +0x0 · 39 slots

COL `0x1432b6a80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417cd310` | `StateHold::~StateHold` | yes |
| 1 | `0x1417cd410` | `StateHold::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417cbfa0` | `StateHold::vfunc_3` | yes |
| 4 | `0x1417cbcb0` | `StateHold::vfunc_4` | yes |
| 5 | `0x1417cbe70` | `StateHold::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417df280` | `StateMoveSkill::vfunc_7` | yes |
| 8 | `0x1417cc440` | `StateHold::vfunc_8` | yes |
| 9 | `0x1417cc5a0` | `StateHold::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417cccf0` | `StateHold::vfunc_15` | yes |
| 16 | `0x1417ccd20` | `StateHold::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417cd390` | `StateHold::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |
| 36 | `0x1417cd120` | `StateHold::vfunc_36` | yes |
| 37 | `0x1417cd1b0` | `StateHold::vfunc_37` | yes |
| 38 | `0x1417df570` | `StateMoveSkill::vfunc_38` | yes |

Vftable symbol(s): `??_7StateHold@@6B@`

## StateHoldData

**class** · size 0x30 (pin) · bases `StateSkillData` (source) · vftable `0x142f6ef48` · source `src/ms2/client/ms2/statedata.h:382` · status partial

RTTI `StateHoldData` · TD `0x143a95fa8` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateSkillData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `StateData` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nTargetId` |  |
| - | `int` | `m_pad_24` |  |
| +0x28 | `CString` | `m_strTargetName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417cba30` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417cbaf0` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6ef48` · subobject +0x0 · 3 slots

COL `0x1432b69f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417cd350` | `StateHoldData::~StateHoldData` | - |
| 1 | `0x1417cba30` | `StateHoldData::vfunc_1` | yes |
| 2 | `0x1417cbaf0` | `StateHoldData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateHoldData@@6B@`

## StateHomeConvenient

**class** · size 0x60 (pin) · bases `State` (source) · vftable `0x142e3c030` · source `src/ms2/client/ms2/statehomeconvenient.h:30` · status partial

RTTI `StateHomeConvenient` · TD `0x143a78a40` · 1 RTTI vftables, 36 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_n40` | the end packet was sent |
| +0x44 | `int` | `m_n44` |  |
| +0x48 | `int` | `m_n48` |  |
| - | `int` | `m_pad_4c` |  |
| +0x50 | `MS2Ptr<StateHomeConvenientData>` | `m_spHome` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateHomeConvenient` | `0x140ddd0d0` | `virtual`<br>`~StateHomeConvenient(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140dddf30` | `virtual int vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140ddd4c0` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140ddd120` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140ddd420` | `virtual void vfunc_5(`<br>`int n)` |
| 6 | own | `vfunc_6` | `0x140ddd6b0` | `virtual void vfunc_6(`<br>`)` |
| 7 | own | `vfunc_7` | `0x140ddd3b0` | `virtual void vfunc_7(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x140ddd5b0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 27 | own | `vfunc_27` | `0x140dddeb0` | `virtual MS2Ptr<`<br>`StateData> vfunc_27(`<br>`)` |

### Vftable `0x142e3c030` · subobject +0x0 · 36 slots

COL `0x143275730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ddde30` | `StateHomeConvenient::~StateHomeConvenient` | yes |
| 1 | `0x140dddf30` | `StateHomeConvenient::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140ddd4c0` | `StateHomeConvenient::vfunc_3` | yes |
| 4 | `0x140ddd120` | `StateHomeConvenient::vfunc_4` | yes |
| 5 | `0x140ddd420` | `StateHomeConvenient::vfunc_5` | yes |
| 6 | `0x140ddd6b0` | `StateHomeConvenient::vfunc_6` | yes |
| 7 | `0x140ddd3b0` | `StateHomeConvenient::vfunc_7` | yes |
| 8 | `0x140ddd5b0` | `StateHomeConvenient::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140dddeb0` | `StateHomeConvenient::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateHomeConvenient@@6B@`

## StateHomeConvenientData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142e3c010` · source `src/ms2/client/ms2/statehomeconvenient.h:14` · status partial

RTTI `StateHomeConvenientData` · TD `0x143a78a10` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` |  |
| - | `int` | `m_pad_1c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140ddcf90` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x140ddd010` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142e3c010` · subobject +0x0 · 3 slots

COL `0x1432756a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ddde70` | `StateHomeConvenientData::`<br>`~StateHomeConvenientData` | - |
| 1 | `0x140ddcf90` | `StateHomeConvenientData::vfunc_1` | yes |
| 2 | `0x140ddd010` | `StateHomeConvenientData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateHomeConvenientData@@6B@`

## StateHomemade

**class** · size 0x78 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142e16b80` (base subobject) · source `src/ms2/client/ms2/statehomemade.h:20` · status partial

RTTI `StateHomemade` · TD `0x143a73aa8` · 2 RTTI vftables, 38 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | casting finished |
| +0x50 | `MS2Ptr<StateHomemadeData>` | `m_spHarvest` | the data of the running<br>harvest |
| +0x60 | `std::vector<MS2Ptr<`<br>`CHomemadeCubeObject> >` | `m_aCubes` | homemade cubes in reach |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateHomemade` | `0x140ca4400` | `virtual ~StateHomemade(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140ca65d0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x140ca49d0` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140ca4460` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140ca4930` | `virtual void vfunc_5(`<br>`int n)` |
| 7 | own | `vfunc_7` | `0x140ca48c0` | `virtual void vfunc_7(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x140ca4ad0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 13 | own | `EndOfSequence` | `0x140ca4d50` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 25 | own | `vfunc_25` | `0x140ca4de0` | `virtual bool vfunc_25(`<br>`int n, void* p)` |
| 27 | own | `vfunc_27` | `0x140ca64d0` | `virtual MS2Ptr<`<br>`StateData> vfunc_27()` |
| 0 | listener | `OnCastingFinished` | `0x140ca4d30` | `virtual void`<br>`OnCastingFinished()` |

### Vftable `0x142e16b80` · subobject +0x0 · 36 slots

COL `0x14326b3a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ca6490` | `StateHomemade::~StateHomemade` | yes |
| 1 | `0x140ca65d0` | `StateHomemade::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140ca49d0` | `StateHomemade::vfunc_3` | yes |
| 4 | `0x140ca4460` | `StateHomemade::vfunc_4` | yes |
| 5 | `0x140ca4930` | `StateHomemade::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x140ca48c0` | `StateHomemade::vfunc_7` | yes |
| 8 | `0x140ca4ad0` | `StateHomemade::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x140ca4d50` | `StateHomemade::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x140ca4de0` | `StateHomemade::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140ca64d0` | `StateHomemade::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142e16ca8` · subobject +0x40 · 2 slots

COL `0x14326b430` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ca4d30` | `StateHomemade::OnCastingFinished` | yes |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateHomemade@@6BState@@@`, `??_7StateHomemade@@6BICastingEventListener@@@`

## StateHomemadeData

**class** · size 0x28 (pin) · bases `StateData` (source) · vftable `0x142f6cfc0` · source `src/ms2/client/ms2/statedata.h:199` · status partial

RTTI `StateHomemadeData` · TD `0x143a73a80` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_str` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_n24` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateHomemadeData` | `0x1417c1bf0` | `virtual`<br>`~StateHomemadeData() =`<br>`default` |
| 2 | own | `vfunc_2` | `0x1417c1460` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6cfc0` · subobject +0x0 · 3 slots

COL `0x1432b5f28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c1f40` | `StateHomemadeData::~StateHomemadeData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c1460` | `StateHomemadeData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateHomemadeData@@6B@`

## StateIdle

**class** · size 0xb8 (pin) · bases `State` (source) · vftable `0x142f6f6d0` · source `src/ms2/client/ms2/stateidle.h:20` · status partial

RTTI `StateIdle` · TD `0x143a95ff0` · 1 RTTI vftables, 36 slots · flags: assumed-names, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `Timer` | `m_timerBore` | bore wait |
| +0x78 | `Timer` | `m_timerLeave` | leave the sub state |
| +0xb0 | `int` | `m_nSoundIdle` | effect id of the idle sound |
| +0xb4 | `int` | `m_nSoundEmotion` | effect id of the emotion idle sound |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateIdle` | `0x1417cd4a0` | `virtual ~StateIdle()` |
| 1 | own | `vfunc_1` | `0x1417d0a60` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417cd680` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417cd520` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417cd700` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417cd770` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417cdbb0` | `virtual void vfunc_9(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x1417ce460` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 14 | own | `vfunc_14` | `0x1417ce600` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x1417cd740` | `virtual int vfunc_15()` |
| 16 | own | `vfunc_16` | `0x1417ce630` | `virtual int vfunc_16()` |
| 21 | own | `vfunc_21` | `0x1417ce5b0` | `virtual void vfunc_21(int n)` |
| 22 | own | `vfunc_22` | `0x1417ce680` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 29 | own | `vfunc_29` | `0x1417cf4f0` | `virtual void vfunc_29(`<br>`MS2Ptr<Unk_StateArg29> p)` |

### Vftable `0x142f6f6d0` · subobject +0x0 · 36 slots

COL `0x1432b6b08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d08e0` | `StateIdle::~StateIdle` | yes |
| 1 | `0x1417d0a60` | `StateIdle::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417cd680` | `StateIdle::vfunc_3` | yes |
| 4 | `0x1417cd520` | `StateIdle::vfunc_4` | yes |
| 5 | `0x1417cd700` | `StateIdle::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417cd770` | `StateIdle::vfunc_8` | yes |
| 9 | `0x1417cdbb0` | `StateIdle::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417ce460` | `StateIdle::EndOfSequence` | yes |
| 14 | `0x1417ce600` | `StateIdle::vfunc_14` | yes |
| 15 | `0x1417cd740` | `StateIdle::vfunc_15` | yes |
| 16 | `0x1417ce630` | `StateIdle::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417ce5b0` | `StateIdle::vfunc_21` | yes |
| 22 | `0x1417ce680` | `StateIdle::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417cf4f0` | `StateIdle::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateIdle@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ridee.cpp:57`

## StateIdleFittingDoll

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f6fc98` · source `src/ms2/client/ms2/stateidle.h:132` · status partial

RTTI `StateIdleFittingDoll` · TD `0x143a960b0` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateIdleFittingDoll` | `0x1417d07c0` | `virtual`<br>`~StateIdleFittingDoll(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1417d0a70` | `virtual int vfunc_1(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1417d07f0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417d0890` | `virtual void vfunc_5(`<br>`int n)` |

### Vftable `0x142f6fc98` · subobject +0x0 · 36 slots

COL `0x1432b6d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d0920` | `StateIdleFittingDoll::~StateIdleFittingDoll` | yes |
| 1 | `0x1417d0a70` | `StateIdleFittingDoll::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417d07f0` | `StateIdleFittingDoll::vfunc_4` | yes |
| 5 | `0x1417d0890` | `StateIdleFittingDoll::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateIdleFittingDoll@@6B@`

## StateIdleNPC

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f6f7f8` · source `src/ms2/client/ms2/stateidle.h:67` · status partial

RTTI `StateIdleNPC` · TD `0x143a96010` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateIdleNPC` | `0x1417cf750` | `virtual ~StateIdleNPC()` |
| 1 | own | `vfunc_1` | `0x1417d0a80` | `virtual int vfunc_1()` |
| 4 | own | `vfunc_4` | `0x1417cf780` | `virtual void vfunc_4(`<br>`StateData* pData)` |

### Vftable `0x142f6f7f8` · subobject +0x0 · 36 slots

COL `0x1432b6b88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d0960` | `StateIdleNPC::~StateIdleNPC` | yes |
| 1 | `0x1417d0a80` | `StateIdleNPC::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417cf780` | `StateIdleNPC::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateIdleNPC@@6B@`

## StateIdlePet

**class** · size 0x58 (pin) · bases `State` (source) · vftable `0x142f6f920` · source `src/ms2/client/ms2/stateidle.h:80` · status partial

RTTI `StateIdlePet` · TD `0x143a96038` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_nVoiced` | a voice was said in this sub<br>state |
| +0x44 | `int` | `m_nTired` | the first-enter timers were<br>armed |
| +0x48 | `Unk_IntervalTimer` | `m_timerVoiceA` |  |
| +0x50 | `Unk_IntervalTimer` | `m_timerVoiceB` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateIdlePet` | `0x1417cfa00` | `virtual ~StateIdlePet()` |
| 1 | own | `vfunc_1` | `0x1417d0a90` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417cfa80` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417cfa30` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417cfaf0` | `virtual void vfunc_5(int n)` |
| 9 | own | `vfunc_9` | `0x1417cfb30` | `virtual void vfunc_9(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x1417cfd60` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |

### Vftable `0x142f6f920` · subobject +0x0 · 36 slots

COL `0x1432b6c08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d09a0` | `StateIdlePet::~StateIdlePet` | yes |
| 1 | `0x1417d0a90` | `StateIdlePet::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417cfa80` | `StateIdlePet::vfunc_3` | yes |
| 4 | `0x1417cfa30` | `StateIdlePet::vfunc_4` | yes |
| 5 | `0x1417cfaf0` | `StateIdlePet::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417cfb30` | `StateIdlePet::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417cfd60` | `StateIdlePet::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateIdlePet@@6B@`

## StateIdleSpawnObject

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142dd23d0` · source `src/ms2/client/ms2/statenurturing.h:67` · status partial

RTTI `StateIdleSpawnObject` · TD `0x143a6c0a0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `Unk_IntervalTimer` | `m_timer` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateIdleSpawnObject` | `0x140ac1e90` | `virtual`<br>`~StateIdleSpawnObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140ac3210` | `virtual int vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140ac1ec0` | `virtual void vfunc_2(`<br>`int n)` |
| 3 | own | `vfunc_3` | `0x140ac2050` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140ac1f30` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140ac2020` | `virtual void vfunc_5(`<br>`int n)` |
| 13 | own | `EndOfSequence` | `0x140ac21a0` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float`<br>`fEventTime)` |

### Vftable `0x142dd23d0` · subobject +0x0 · 36 slots

COL `0x14325c830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac3150` | `StateIdleSpawnObject::~StateIdleSpawnObject` | yes |
| 1 | `0x140ac3210` | `StateIdleSpawnObject::vfunc_1` | yes |
| 2 | `0x140ac1ec0` | `StateIdleSpawnObject::vfunc_2` | yes |
| 3 | `0x140ac2050` | `StateIdleSpawnObject::vfunc_3` | yes |
| 4 | `0x140ac1f30` | `StateIdleSpawnObject::vfunc_4` | yes |
| 5 | `0x140ac2020` | `StateIdleSpawnObject::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x140ac21a0` | `StateIdleSpawnObject::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateIdleSpawnObject@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubespawnobject.cpp:93`

## StateInteractData

**class** · size 0x38 (pin) · bases `StateData` (source) · vftable `0x142f70330` · source `src/ms2/client/ms2/statedata.h:364` · status partial

RTTI `StateInteractData` · TD `0x143a960e0` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nObjectId` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `CString` | `m_strObjectId` |  |
| +0x28 | `CString` | `m_strAnim` | the reaction animation |
| +0x30 | `int` | `m_nFlag` |  |
| - | `int` | `m_pad_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateInteractData` | `0x1417d0c50` | `virtual`<br>`~StateInteractData()` |
| 1 | own | `vfunc_1` | `0x1417d0cb0` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417d0d10` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f70330` · subobject +0x0 · 3 slots

COL `0x1432b6e08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d4800` | `StateInteractData::~StateInteractData` | yes |
| 1 | `0x1417d0cb0` | `StateInteractData::vfunc_1` | yes |
| 2 | `0x1417d0d10` | `StateInteractData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateInteractData@@6B@`

## StateInteraction

**class** · size 0x78 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142f70350` (base subobject) · source `src/ms2/client/ms2/stateinteraction.h:25` · status partial

RTTI `StateInteraction` · TD `0x143a96108` · 2 RTTI vftables, 38 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | casting finished |
| +0x4c | `int` | `m_nEffect` | reaction effect handle |
| +0x50 | `MS2Ptr<StateInteractData>` | `m_spInteract` |  |
| +0x60 | `std::vector<MS2Ptr<`<br>`CInteractObject> >` | `m_aObjects` | usable objects in reach |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateInteraction` | `0x1417d0e10` | `virtual`<br>`~StateInteraction()` |
| 1 | own | `vfunc_1` | `0x1417d4980` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417d1700` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417d0e70` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417d1780` | `virtual void vfunc_5(`<br>`int n)` |
| 6 | own | `vfunc_6` | `0x1417d1db0` | `virtual void vfunc_6(`<br>`)` |
| 8 | own | `vfunc_8` | `0x1417d18c0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 13 | own | `EndOfSequence` | `0x1417d1e00` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 25 | own | `vfunc_25` | `0x1417d1eb0` | `virtual bool vfunc_25(`<br>`int n, void* p)` |
| 27 | own | `vfunc_27` | `0x1417d48c0` | `virtual MS2Ptr<`<br>`StateData> vfunc_27()` |
| 0 | listener | `OnCastingFinished` | `0x1417d2210` | `virtual void`<br>`OnCastingFinished()` |

### Vftable `0x142f70350` · subobject +0x0 · 36 slots

COL `0x1432b6e90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d4840` | `StateInteraction::~StateInteraction` | yes |
| 1 | `0x1417d4980` | `StateInteraction::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417d1700` | `StateInteraction::vfunc_3` | yes |
| 4 | `0x1417d0e70` | `StateInteraction::vfunc_4` | yes |
| 5 | `0x1417d1780` | `StateInteraction::vfunc_5` | yes |
| 6 | `0x1417d1db0` | `StateInteraction::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417d18c0` | `StateInteraction::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417d1e00` | `StateInteraction::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417d1eb0` | `StateInteraction::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417d48c0` | `StateInteraction::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142f70478` · subobject +0x40 · 2 slots

COL `0x1432b6f18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d2210` | `StateInteraction::OnCastingFinished` | yes |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateInteraction@@6BState@@@`, `??_7StateInteraction@@6BICastingEventListener@@@`

## StateInteractionNpc

**class** · size 0x60 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142f70490` (base subobject) · source `src/ms2/client/ms2/stateinteraction.h:61` · status partial

RTTI `StateInteractionNpc` · TD `0x143a96130` · 2 RTTI vftables, 38 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | casting finished |
| +0x50 | `MS2Ptr<StateInteractNpcData>` | `m_spNpc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateInteractionNpc` | `0x1417d2ae0` | `virtual`<br>`~StateInteractionNpc(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1417d4990` | `virtual int vfunc_1(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1417d2b30` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417d2e70` | `virtual void vfunc_5(`<br>`int n)` |
| 6 | own | `vfunc_6` | `0x1417d30d0` | `virtual void vfunc_6(`<br>`)` |
| 8 | own | `vfunc_8` | `0x1417d2ed0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 0 | listener | `OnCastingFinished` | `0x1417d3120` | `virtual void`<br>`OnCastingFinished()` |

### Vftable `0x142f70490` · subobject +0x0 · 36 slots

COL `0x1432b6f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d4880` | `StateInteractionNpc::~StateInteractionNpc` | yes |
| 1 | `0x1417d4990` | `StateInteractionNpc::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417d2b30` | `StateInteractionNpc::vfunc_4` | yes |
| 5 | `0x1417d2e70` | `StateInteractionNpc::vfunc_5` | yes |
| 6 | `0x1417d30d0` | `StateInteractionNpc::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417d2ed0` | `StateInteractionNpc::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142f705b8` · subobject +0x40 · 2 slots

COL `0x1432b6fc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d3120` | `StateInteractionNpc::OnCastingFinished` | yes |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateInteractionNpc@@6BState@@@`, `??_7StateInteractionNpc@@6BICastingEventListener@@@`

## StateInterActionSpawnObject

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142dd22a8` · source `src/ms2/client/ms2/statenurturing.h:53` · status partial

RTTI `StateInterActionSpawnObject` · TD `0x143a6c068` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateInterActionSpawnObject` | `0x140ac1c70` | `virtual`<br>`~StateInterActionSpawnObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140ac3220` | `virtual int vfunc_1(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140ac1ca0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140ac1d40` | `virtual void vfunc_5(`<br>`int n)` |

### Vftable `0x142dd22a8` · subobject +0x0 · 36 slots

COL `0x14325c7b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac3190` | `StateInterActionSpawnObject::`<br>`~StateInterActionSpawnObject` | yes |
| 1 | `0x140ac3220` | `StateInterActionSpawnObject::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x140ac1ca0` | `StateInterActionSpawnObject::vfunc_4` | yes |
| 5 | `0x140ac1d40` | `StateInterActionSpawnObject::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateInterActionSpawnObject@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubespawnobject.cpp:100`

## StateInteractNpcData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f6cea0` · source `src/ms2/client/ms2/statedata.h:85` · status partial

RTTI `StateInteractNpcData` · TD `0x143a95b50` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nNpc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateInteractNpcData` | `0x1417c1c20` | `virtual`<br>`~StateInteractNpcData(`<br>`) = default` |

### Vftable `0x142f6cea0` · subobject +0x0 · 3 slots

COL `0x1432b5a58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c1f80` | `StateInteractNpcData::~StateInteractNpcData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateInteractNpcData@@6B@`

## StateJump

**class** · size 0xa0 (pin) · bases `State` (source) · vftable `0x142f70930` · source `src/ms2/client/ms2/statejump.h:21` · status partial

RTTI `StateJump` · TD `0x143a96190` · 1 RTTI vftables, 36 slots · flags: assumed-names, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `efd::Point3` | `m_vDir` | the launch direction<br>(world) |
| +0x4c | `int` | `m_nOnGround` | launched from the ground |
| +0x50 | `float` | `m_fSpeed` | the move speed to restore<br>on leave |
| +0x54 | `int` | `m_n54` | the direction has not been<br>taken yet |
| +0x58 | `egf::Entity*` | `m_pSeat` | the nearby object to sit /<br>lie on |
| +0x60 | `float` | `m_f60` |  |
| +0x64 | `efd::Point3` | `m_v64` |  |
| +0x70 | `int` | `m_aSub[4]` | Jump, Jump2, JumpSpecial,<br>JumpSpecial2 sub ids |
| +0x80 | `int` | `m_n80` | the minimum flight time<br>(ms) |
| +0x84 | `Unk_IntervalTimer` | `m_tick` | the jump start tick |
| +0x90 | `MS2Ptr<StateJumpData>` | `m_spJump` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateJump` | `0x1417d52e0` | `virtual ~StateJump()` |
| 1 | own | `vfunc_1` | `0x1417d6ad0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417d58d0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417d5320` | `virtual void vfunc_4(StateData*`<br>`pData)` |
| 5 | own | `vfunc_5` | `0x1417d5700` | `virtual void vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x1417d57b0` | `virtual void vfunc_6()` |
| 8 | own | `vfunc_8` | `0x1417d5c70` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417d6000` | `virtual void vfunc_9(double`<br>`fTime)` |
| 15 | own | `vfunc_15` | `0x1417d6ac0` | `virtual int vfunc_15()` |
| 19 | own | `vfunc_19` | `0x1417d6ae0` | `virtual int vfunc_19()` |
| 22 | own | `vfunc_22` | `0x1417d64c0` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 28 | own | `vfunc_28` | `0x1417d6560` | `virtual bool vfunc_28(MS2Ptr<`<br>`Unk_StateArg22> p)` |

### Vftable `0x142f70930` · subobject +0x0 · 36 slots

COL `0x1432b70a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d6a80` | `StateJump::~StateJump` | yes |
| 1 | `0x1417d6ad0` | `StateJump::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417d58d0` | `StateJump::vfunc_3` | yes |
| 4 | `0x1417d5320` | `StateJump::vfunc_4` | yes |
| 5 | `0x1417d5700` | `StateJump::vfunc_5` | yes |
| 6 | `0x1417d57b0` | `StateJump::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417d5c70` | `StateJump::vfunc_8` | yes |
| 9 | `0x1417d6000` | `StateJump::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417d6ac0` | `StateJump::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417d6ae0` | `StateJump::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417d64c0` | `StateJump::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417d6560` | `StateJump::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateJump@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ridee.cpp:89`

## StateJumpData

**class** · size 0x28 (pin) · bases `StateData` (source) · vftable `0x142f6ce40` · source `src/ms2/client/ms2/statedata.h:49` · status partial

RTTI `StateJumpData` · TD `0x143a95ad8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::Point3` | `m_pos` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateJumpData` | `0x1417c0d90` | `virtual ~StateJumpData()` |

### Vftable `0x142f6ce40` · subobject +0x0 · 3 slots

COL `0x1432b58c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c1fc0` | `StateJumpData::~StateJumpData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateJumpData@@6B@`

## StateJumpNpc

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142f6fa48` · source `src/ms2/client/ms2/stateidle.h:109` · status partial

RTTI `StateJumpNpc` · TD `0x143a96060` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `CNpc*` | `m_pNpc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417d0aa0` | `virtual int vfunc_1()` |
| 4 | own | `vfunc_4` | `0x1417d0620` | `virtual void vfunc_4(StateData*`<br>`pData)` |

### Vftable `0x142f6fa48` · subobject +0x0 · 36 slots

COL `0x1432b6c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d09e0` | `StateJumpNpc::~StateJumpNpc` | - |
| 1 | `0x1417d0aa0` | `StateJumpNpc::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417d0620` | `StateJumpNpc::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateJumpNpc@@6B@`

## StateJumpTo

**class** · size 0x68 (pin) · bases `State` (source) · vftable `0x142f70bd8` · source `src/ms2/client/ms2/statejumpto.h:16` · status partial

RTTI `StateJumpTo` · TD `0x143a961b0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `NiPointer<`<br>`CArcController>` | `m_spArc` |  |
| +0x48 | `int` | `m_n48` | the rising animation has<br>ended |
| +0x4c | `int` | `m_nRiseAnim` | animation slot of the jump<br>(4 or 0x2a) |
| +0x50 | `int` | `m_nFallAnim` | animation slot of the fall<br>(2 or 0x2b) |
| +0x54 | `int` | `m_nPad54` |  |
| +0x58 | `MS2Ptr<StateJumpToData>` | `m_spJump` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateJumpTo` | `0x1417d6cb0` | `virtual ~StateJumpTo()` |
| 1 | own | `vfunc_1` | `0x1417d77b0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417d7090` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417d6d00` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417d6f80` | `virtual void vfunc_5(int n)` |
| 9 | own | `vfunc_9` | `0x1417d7230` | `virtual void vfunc_9(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x1417d74a0` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |

### Vftable `0x142f70bd8` · subobject +0x0 · 36 slots

COL `0x1432b7120` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d7770` | `StateJumpTo::~StateJumpTo` | yes |
| 1 | `0x1417d77b0` | `StateJumpTo::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417d7090` | `StateJumpTo::vfunc_3` | yes |
| 4 | `0x1417d6d00` | `StateJumpTo::vfunc_4` | yes |
| 5 | `0x1417d6f80` | `StateJumpTo::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417d7230` | `StateJumpTo::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417d74a0` | `StateJumpTo::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateJumpTo@@6B@`

## StateJumpToData

**class** · size 0x40 (pin) · bases `StateData` (source) · vftable `0x142f6ce20` · source `src/ms2/client/ms2/statedata.h:32` · status partial

RTTI `StateJumpToData` · TD `0x143a95ab0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::Point3` | `m_pos` |  |
| +0x24 | `float` | `m_f24` |  |
| +0x28 | `float` | `m_fGravity` | 9.8 |
| +0x2c | `bool` | `m_b2c` |  |
| +0x30 | `float` | `m_fScale` | 1.0 |
| +0x34 | `int` | `m_n34` |  |
| +0x38 | `float` | `m_f38` | yaw (z rotation) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateJumpToData` | `0x1417c0cf0` | `virtual ~StateJumpToData(`<br>`)` |

### Vftable `0x142f6ce20` · subobject +0x0 · 3 slots

COL `0x1432b5838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c2000` | `StateJumpToData::~StateJumpToData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateJumpToData@@6B@`

## StateLadder

**class** · size 0x278 (pin) · bases `State` (source) · vftable `0x142f70db8` · source `src/ms2/client/ms2/stateladder.h:35` · status partial

RTTI `StateLadder` · TD `0x143a961d8` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `egf::Entity*` | `m_pLadder` |  |
| +0x48 | `bool` | `m_bUpFlip` |  |
| +0x49 | `bool` | `m_bDownFlip` |  |
| +0x50 | `Timer` | `m_timerUp` |  |
| +0x88 | `Timer` | `m_timerDown` |  |
| +0xc0 | `Timer` | `m_timerPos` |  |
| +0xf8 | `Unk_LadderStep` | `m_step0` |  |
| +0x158 | `Unk_LadderStep` | `m_step1` |  |
| +0x1b8 | `Unk_LadderStep` | `m_step2` |  |
| +0x218 | `Unk_LadderStep` | `m_step3` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateLadder` | `0x1417d7c30` | `virtual ~StateLadder()` |
| 1 | own | `vfunc_1` | `0x1417d9c30` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417d8370` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417d7ce0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417d82a0` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417d8490` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417d86d0` | `virtual void vfunc_9(double`<br>`fTime)` |
| 12 | own | `TextKeyEvent` | `0x1417d8840` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`const NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequence* pkSeq,`<br>`floa` |
| 13 | own | `EndOfSequence` | `0x1417d8980` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 18 | own | `vfunc_18` | `0x1417d9c40` | `virtual int vfunc_18()` |
| 34 | own | `vfunc_34` | `0x1417d9c50` | `virtual void vfunc_34()` |

### Vftable `0x142f70db8` · subobject +0x0 · 36 slots

COL `0x1432b71a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d9bf0` | `StateLadder::~StateLadder` | yes |
| 1 | `0x1417d9c30` | `StateLadder::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417d8370` | `StateLadder::vfunc_3` | yes |
| 4 | `0x1417d7ce0` | `StateLadder::vfunc_4` | yes |
| 5 | `0x1417d82a0` | `StateLadder::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417d8490` | `StateLadder::vfunc_8` | yes |
| 9 | `0x1417d86d0` | `StateLadder::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417d8840` | `StateLadder::TextKeyEvent` | yes |
| 13 | `0x1417d8980` | `StateLadder::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417d9c40` | `StateLadder::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417d9c50` | `StateLadder::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateLadder@@6B@`

## StateLand

**class** · size 0x50 (pin) · bases `State` (source) · vftable `0x142f70fe8` · source `src/ms2/client/ms2/stateland.h:11` · status partial

RTTI `StateLand` · TD `0x143a96200` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<StateLandData>` | `m_spLand` | the requested animation name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateLand` | `0x1417d9ce0` | `virtual ~StateLand()` |
| 1 | own | `vfunc_1` | `0x1417da790` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417da070` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417d9d20` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 8 | own | `vfunc_8` | `0x1417da0f0` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417da290` | `virtual void vfunc_9(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x1417da580` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 15 | own | `vfunc_15` | `0x1417da780` | `virtual int vfunc_15()` |

### Vftable `0x142f70fe8` · subobject +0x0 · 36 slots

COL `0x1432b7220` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417da740` | `StateLand::~StateLand` | yes |
| 1 | `0x1417da790` | `StateLand::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417da070` | `StateLand::vfunc_3` | yes |
| 4 | `0x1417d9d20` | `StateLand::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417da0f0` | `StateLand::vfunc_8` | yes |
| 9 | `0x1417da290` | `StateLand::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417da580` | `StateLand::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417da780` | `StateLand::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateLand@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ridee.cpp:73`

## StateLandData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f6ce60` · source `src/ms2/client/ms2/statedata.h:60` · status partial

RTTI `StateLandData` · TD `0x143a95b00` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_str` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateLandData` | `0x1417c0e30` | `virtual ~StateLandData()` |

### Vftable `0x142f6ce60` · subobject +0x0 · 3 slots

COL `0x1432b5948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c2040` | `StateLandData::~StateLandData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateLandData@@6B@`

## StateLocalController

**class** · size 0x50 (pin) · vftable `0x142f6c208` · source `src/ms2/client/ms2/cubecraft_1.h:27` · status partial

RTTI `StateLocalController` · TD `0x143a82578` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlList<MS2Ptr<Unk_GuideRecord> >` | `m_records` | (0x30) |
| +0x38 | `MS2Ptr<Unk_GuideRecord>` | `m_spCurrent` |  |
| +0x48 | `PCBase*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |

### Vftable `0x142f6c208` · subobject +0x0 · 1 slots

COL `0x1432b54c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417b7860` | `StateLocalController::vfunc_0` | yes |

Vftable symbol(s): `??_7StateLocalController@@6B@`

## StateMicroGameCoupleDance

**class** · size 0x80 (pin) · bases `State` (source) · vftable `0x142de7458` · source `src/ms2/client/ms2/statemicrogame.h:61` · status partial

RTTI `StateMicroGameCoupleDance` · TD `0x143a6e338` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

> // client\ms2\statemicrogame.cpp and the RTTI). Their payloads are StateMicroGameRpsData / StateMicroGameCoupleDanceData

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `CStringA` | `m_strAnim` | the animation of the stage |
| +0x48 | `MS2Ptr<`<br>`StateMicroGameCoupleDanceData>` | `m_spDance` |  |
| +0x58 | `std::vector<int>` | `m_aStages` |  |
| +0x70 | `int` | `m_nStage` |  |
| +0x74 | `int` | `m_nDeadline` | clock tick of the next<br>advance (0: none) |
| +0x78 | `int` | `m_nScore` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateMicroGameCoupleDance` | `0x140b88b40` | `virtual`<br>`~StateMicroGameCoupleDance(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140b8be10` | `virtual int vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140b88c90` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140b88bb0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140b88c50` | `virtual void vfunc_5(`<br>`int n)` |
| 6 | own | `vfunc_6` | `0x140b892f0` | `virtual void vfunc_6(`<br>`)` |
| 8 | own | `vfunc_8` | `0x140b89040` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x140b89160` | `virtual void vfunc_9(`<br>`double fTime)` |
| 13 | own | `EndOfSequence` | `0x140b88f30` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float`<br>`fEventTime)` |
| 22 | own | `vfunc_22` | `0x140b88e20` | `virtual int vfunc_22(`<br>`MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 27 | own | `vfunc_27` | `0x140b8bd10` | `virtual MS2Ptr<`<br>`StateData> vfunc_27(`<br>`)` |
| 28 | own | `vfunc_28` | `0x140b89350` | `virtual bool vfunc_28(`<br>`MS2Ptr<`<br>`Unk_StateArg22> p)` |

### Vftable `0x142de7458` · subobject +0x0 · 36 slots

COL `0x143262728` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b8bc90` | `StateMicroGameCoupleDance::`<br>`~StateMicroGameCoupleDance` | yes |
| 1 | `0x140b8be10` | `StateMicroGameCoupleDance::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140b88c90` | `StateMicroGameCoupleDance::vfunc_3` | yes |
| 4 | `0x140b88bb0` | `StateMicroGameCoupleDance::vfunc_4` | yes |
| 5 | `0x140b88c50` | `StateMicroGameCoupleDance::vfunc_5` | yes |
| 6 | `0x140b892f0` | `StateMicroGameCoupleDance::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x140b89040` | `StateMicroGameCoupleDance::vfunc_8` | yes |
| 9 | `0x140b89160` | `StateMicroGameCoupleDance::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x140b88f30` | `StateMicroGameCoupleDance::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x140b88e20` | `StateMicroGameCoupleDance::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140b8bd10` | `StateMicroGameCoupleDance::vfunc_27` | yes |
| 28 | `0x140b89350` | `StateMicroGameCoupleDance::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateMicroGameCoupleDance@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimicrogamecoupledance.cpp:853`

## StateMicroGameCoupleDanceData

**class** · size 0x28 (pin) · bases `StateData` (source) · vftable `0x142f6d020` · source `src/ms2/client/ms2/statedata.h:244` · status partial

RTTI `StateMicroGameCoupleDanceData` · TD `0x143a6e620` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `bool` | `m_b1c` |  |
| +0x20 | `CString` | `m_str` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateMicroGameCoupleDanceData` | `0x1417c1c40` | `virtual`<br>`~StateMicroGameCoupleDanceData(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x1417c1890` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417c1910` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6d020` · subobject +0x0 · 3 slots

COL `0x1432b60c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c2080` | `StateMicroGameCoupleDanceData::`<br>`~StateMicroGameCoupleDanceData` | yes |
| 1 | `0x1417c1890` | `StateMicroGameCoupleDanceData::vfunc_1` | yes |
| 2 | `0x1417c1910` | `StateMicroGameCoupleDanceData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateMicroGameCoupleDanceData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimessagebox.cpp:329`

## StateMicroGameRps

**class** · size 0x50 (pin) · bases `State` (source) · vftable `0x142de7330` · source `src/ms2/client/ms2/statemicrogame.h:24` · status partial

RTTI `StateMicroGameRps` · TD `0x143a6e6e8` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

> // client\ms2\statemicrogame.cpp and the RTTI). Their payloads are StateMicroGameRpsData / StateMicroGameCoupleDanceData

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<StateMicroGameRpsData>` | `m_spRps` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateMicroGameRps` | `0x140b86730` | `virtual`<br>`~StateMicroGameRps()` |
| 1 | own | `vfunc_1` | `0x140b8be20` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x140b86860` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140b86770` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140b86810` | `virtual void vfunc_5(`<br>`int n)` |
| 6 | own | `vfunc_6` | `0x140b870a0` | `virtual void vfunc_6()` |
| 8 | own | `vfunc_8` | `0x140b86d80` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x140b86ea0` | `virtual void vfunc_9(`<br>`double fTime)` |
| 13 | own | `EndOfSequence` | `0x140b86ad0` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned int`<br>`eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 22 | own | `vfunc_22` | `0x140b869c0` | `virtual int vfunc_22(`<br>`MS2Ptr<Unk_StateArg22>`<br>`p)` |
| 27 | own | `vfunc_27` | `0x140b8bd90` | `virtual MS2Ptr<`<br>`StateData> vfunc_27()` |
| 28 | own | `vfunc_28` | `0x140b87100` | `virtual bool vfunc_28(`<br>`MS2Ptr<Unk_StateArg22>`<br>`p)` |

### Vftable `0x142de7330` · subobject +0x0 · 36 slots

COL `0x1432626a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b8bcd0` | `StateMicroGameRps::~StateMicroGameRps` | yes |
| 1 | `0x140b8be20` | `StateMicroGameRps::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140b86860` | `StateMicroGameRps::vfunc_3` | yes |
| 4 | `0x140b86770` | `StateMicroGameRps::vfunc_4` | yes |
| 5 | `0x140b86810` | `StateMicroGameRps::vfunc_5` | yes |
| 6 | `0x140b870a0` | `StateMicroGameRps::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x140b86d80` | `StateMicroGameRps::vfunc_8` | yes |
| 9 | `0x140b86ea0` | `StateMicroGameRps::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x140b86ad0` | `StateMicroGameRps::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x140b869c0` | `StateMicroGameRps::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140b8bd90` | `StateMicroGameRps::vfunc_27` | yes |
| 28 | `0x140b87100` | `StateMicroGameRps::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateMicroGameRps@@6B@`

## StateMicroGameRpsData

**class** · size 0x30 (pin) · bases `StateData` (source) · vftable `0x142f6d000` · source `src/ms2/client/ms2/statedata.h:226` · status partial

RTTI `StateMicroGameRpsData` · TD `0x143a6e5f0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` | 1 |
| +0x20 | `int` | `m_n20` | 1 |
| +0x28 | `CStringW` | `m_str` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateMicroGameRpsData` | `0x1417c1c70` | `virtual`<br>`~StateMicroGameRpsData(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x1417c1590` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417c1620` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6d000` · subobject +0x0 · 3 slots

COL `0x1432b6038` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c20c0` | `StateMicroGameRpsData::`<br>`~StateMicroGameRpsData` | yes |
| 1 | `0x1417c1590` | `StateMicroGameRpsData::vfunc_1` | yes |
| 2 | `0x1417c1620` | `StateMicroGameRpsData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateMicroGameRpsData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimessagebox.cpp:322`

## StateMoveSkill

**class** · size 0x78 (pin) · bases `State` (source) · vftable `0x142f716b0` · source `src/ms2/client/ms2/statemanager.h:177` · status partial

RTTI `StateMoveSkill` · TD `0x143a959f0` · 1 RTTI vftables, 39 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_nMode` | 0 = slot 36 check, 1 =<br>slot 37 check |
| - | `int` | `m_n44` |  |
| +0x48 | `int` | `m_nFallbackState` |  |
| +0x4c | `int` | `m_nFallbackSub` |  |
| +0x50 | `Unk_IntervalTimer` | `m_tick` |  |
| +0x58 | `MS2Ptr<`<br>`Unk_SMSkillData>` | `m_spData` |  |
| +0x68 | `MS2Ptr<`<br>`SkillLevelData>` | `m_spRec` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateMoveSkill` | `0x1417df130` | `virtual ~StateMoveSkill(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1417df180` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417df1f0` | `virtual void vfunc_5(int`<br>`n)` |
| 7 | own | `vfunc_7` | `0x1417df280` | `virtual void vfunc_7(int`<br>`n)` |
| 8 | own | `vfunc_8` | `0x1417df2d0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 15 | own | `vfunc_15` | `0x1417bef20` | `virtual int vfunc_15()` |
| 27 | own | `vfunc_27` | `0x1417beea0` | `virtual MS2Ptr<StateData>`<br>`vfunc_27()` |
| 36 | own | `vfunc_36` | `0x1417df480` | `virtual int vfunc_36()` |
| 37 | own | `vfunc_37` | `0x1417df4e0` | `virtual int vfunc_37()` |
| 38 | own | `vfunc_38` | `0x1417df570` | `virtual bool vfunc_38(`<br>`StateData* pData)` |

### Vftable `0x142f716b0` · subobject +0x0 · 39 slots

COL `0x1432b7320` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417df870` | `StateMoveSkill::~StateMoveSkill` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417df180` | `StateMoveSkill::vfunc_4` | yes |
| 5 | `0x1417df1f0` | `StateMoveSkill::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417df280` | `StateMoveSkill::vfunc_7` | yes |
| 8 | `0x1417df2d0` | `StateMoveSkill::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417bef20` | `StateMoveSkill::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417beea0` | `StateMoveSkill::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |
| 36 | `0x1417df480` | `StateMoveSkill::vfunc_36` | yes |
| 37 | `0x1417df4e0` | `StateMoveSkill::vfunc_37` | yes |
| 38 | `0x1417df570` | `StateMoveSkill::vfunc_38` | yes |

Vftable symbol(s): `??_7StateMoveSkill@@6B@`

## StateNone

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f71870` · source `src/ms2/client/ms2/statemanager.h:213` · status partial

RTTI `StateNone` · TD `0x143a96248` · 1 RTTI vftables, 36 slots · flags: assumed-names, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417dfb50` | `virtual int vfunc_1()` |
| 4 | own | `vfunc_4` | `0x1417df900` | `virtual void vfunc_4(StateData*`<br>`pData)` |
| 5 | own | `vfunc_5` | `0x1417df9b0` | `virtual void vfunc_5(int n)` |
| 25 | own | `vfunc_25` | `0x1417dfa80` | `virtual bool vfunc_25(int n,`<br>`void* p)` |

### Vftable `0x142f71870` · subobject +0x0 · 36 slots

COL `0x1432b7348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417dfb10` | `StateNone::~StateNone` | - |
| 1 | `0x1417dfb50` | `StateNone::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417df900` | `StateNone::vfunc_4` | yes |
| 5 | `0x1417df9b0` | `StateNone::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417dfa80` | `StateNone::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateNone@@6B@`

## StateNurturing

**class** · size 0x78 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142dd2168` (base subobject) · source `src/ms2/client/ms2/statenurturing.h:21` · status partial

RTTI `StateNurturing` · TD `0x143a6c040` · 2 RTTI vftables, 38 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | casting finished |
| +0x50 | `MS2Ptr<CNurturingCubeObject>` | `m_spTarget` | nearest usable cube |
| +0x60 | `std::vector<MS2Ptr<`<br>`CNurturingCubeObject> >` | `m_aCubes` | usable cubes in reach |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateNurturing` | `0x140ac0980` | `virtual`<br>`~StateNurturing()` |
| 1 | own | `vfunc_1` | `0x140ac3230` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x140ac10c0` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140ac09e0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140ac0f80` | `virtual void vfunc_5(`<br>`int n)` |
| 7 | own | `vfunc_7` | `0x140ac0f10` | `virtual void vfunc_7(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x140ac11c0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 13 | own | `EndOfSequence` | `0x140ac12c0` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 0 | listener | `OnCastingFinished` | `0x140ac12a0` | `virtual void`<br>`OnCastingFinished()` |

### Vftable `0x142dd2168` · subobject +0x0 · 36 slots

COL `0x14325c6d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac31d0` | `StateNurturing::~StateNurturing` | yes |
| 1 | `0x140ac3230` | `StateNurturing::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140ac10c0` | `StateNurturing::vfunc_3` | yes |
| 4 | `0x140ac09e0` | `StateNurturing::vfunc_4` | yes |
| 5 | `0x140ac0f80` | `StateNurturing::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x140ac0f10` | `StateNurturing::vfunc_7` | yes |
| 8 | `0x140ac11c0` | `StateNurturing::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x140ac12c0` | `StateNurturing::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142dd2290` · subobject +0x40 · 2 slots

COL `0x14325c788` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac12a0` | `StateNurturing::OnCastingFinished` | yes |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateNurturing@@6BState@@@`, `??_7StateNurturing@@6BICastingEventListener@@@`

## StateObserver

**class** · size 0x60 (pin) · bases `State` (source) · vftable `0x142dd29a0` · source `src/ms2/client/ms2/stateobserver.h:30` · status full

RTTI `StateObserver` · TD `0x143a6c1d0` · 1 RTTI vftables, 36 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<StateObserverData>` | `m_spObserve` |  |
| +0x50 | `int` | `m_nSwitchTick` |  |
| - | `int` | `m_pad_54` |  |
| +0x58 | `__int64` | `m_nPending` |  |

### Vftable `0x142dd29a0` · subobject +0x0 · 36 slots

COL `0x14325c990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac5c00` | `StateObserver::~StateObserver` | - |
| 1 | `0x140ac5e90` | `StateObserver::vfunc_1` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140ac3f50` | `StateObserver::vfunc_3` | - |
| 4 | `0x140ac3d60` | `StateObserver::vfunc_4` | - |
| 5 | `0x140ac3ed0` | `StateObserver::vfunc_5` | - |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x140ac3ff0` | `StateObserver::vfunc_8` | - |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x140ac4040` | `StateObserver::vfunc_22` | - |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140ac5c80` | `StateObserver::vfunc_27` | - |
| 28 | `0x140ac40f0` | `StateObserver::vfunc_28` | - |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateObserver@@6B@`

## StateObserverData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142dd2980` · source `src/ms2/client/ms2/stateobserver.h:17` · status partial

RTTI `StateObserverData` · TD `0x143a6c0f0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nTarget` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140ac3b90` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x140ac3c10` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142dd2980` · subobject +0x0 · 3 slots

COL `0x14325c8b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac5c40` | `StateObserverData::~StateObserverData` | - |
| 1 | `0x140ac3b90` | `StateObserverData::vfunc_1` | yes |
| 2 | `0x140ac3c10` | `StateObserverData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateObserverData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:1139`

## StatePcGuideObjectController

**class** · size 0x58 (pin) · bases `StateLocalController` (source) · vftable `0x142eaa1a8` · source `src/ms2/client/ms2/cubecraft_1.h:40` · status partial

RTTI `StatePcGuideObjectController` · TD `0x143a82540` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateLocalController` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `int` | `m_nKind` | (3: never sent) |
| - | `int` | `m_pad_54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1417b7a00` | `virtual void vfunc_0() override` |

### Vftable `0x142eaa1a8` · subobject +0x0 · 1 slots

COL `0x143287c10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417b7a00` | `StatePcGuideObjectController::vfunc_0` | yes |

Vftable symbol(s): `??_7StatePcGuideObjectController@@6B@`

## StatePlayInstrument

**class** · size 0xb8 (pin) · bases `State` (source) · vftable `0x142e3c408` · source `src/ms2/client/ms2/stateplayinstrumentdata.h:45` · status partial

RTTI `StatePlayInstrument` · TD `0x143a78aa0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<`<br>`StatePlayInstrumentData>` | `m_spInstrumentData` |  |
| +0x50 | `efd::SmartPointer<`<br>`NiNode>` | `m_spEffect` |  |
| +0x58 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0x68 | `int` | `m_nEffect68` | id of the ready / play<br>effect |
| +0x6c | `int` | `m_nEffect6c` | id of the instrument<br>effect |
| +0x70 | `MS2Ptr<`<br>`CInstrumentData>` | `m_spInstrument` |  |
| +0x80 | `CString` | `m_str80` |  |
| +0x88 | `Vector3` | `m_vPos` |  |
| +0x98 | `egf::EntityPtr` | `m_spEntity` |  |
| +0xa0 | `bool` | `m_bA0` | the first level<br>animation was requested |
| +0xa8 | `CString` | `m_strLastAnim` |  |
| +0xb0 | `int` | `m_nB0` | the owner's slot 25<br>value (visibility) |
| +0xb4 | `bool` | `m_bB4` | the entity is attached<br>to the avatar |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StatePlayInstrument` | `0x140dde3b0` | `virtual`<br>`~StatePlayInstrument(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140de0c80` | `virtual int vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140ddf9e0` | `virtual void vfunc_2(`<br>`int n)` |
| 3 | own | `vfunc_3` | `0x140ddf4b0` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140dde460` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140ddf110` | `virtual void vfunc_5(`<br>`int n)` |
| 13 | own | `EndOfSequence` | `0x140ddfae0` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float`<br>`fEventTime)` |
| 19 | own | `vfunc_19` | `0x140de0c90` | `virtual int vfunc_19(`<br>`)` |
| 22 | own | `vfunc_22` | `0x140ddfb10` | `virtual int vfunc_22(`<br>`MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 27 | own | `vfunc_27` | `0x140de0c00` | `virtual MS2Ptr<`<br>`StateData> vfunc_27(`<br>`)` |

### Vftable `0x142e3c408` · subobject +0x0 · 36 slots

COL `0x143275838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de0b80` | `StatePlayInstrument::~StatePlayInstrument` | yes |
| 1 | `0x140de0c80` | `StatePlayInstrument::vfunc_1` | yes |
| 2 | `0x140ddf9e0` | `StatePlayInstrument::vfunc_2` | yes |
| 3 | `0x140ddf4b0` | `StatePlayInstrument::vfunc_3` | yes |
| 4 | `0x140dde460` | `StatePlayInstrument::vfunc_4` | yes |
| 5 | `0x140ddf110` | `StatePlayInstrument::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x140ddfae0` | `StatePlayInstrument::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x140de0c90` | `StatePlayInstrument::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x140ddfb10` | `StatePlayInstrument::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140de0c00` | `StatePlayInstrument::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StatePlayInstrument@@6B@`

## StatePlayInstrumentData

**class** · size 0x30 (pin) · bases `StateData` (source) · vftable `0x142e3c3e8` · source `src/ms2/client/ms2/stateplayinstrumentdata.h:25` · status partial

RTTI `StatePlayInstrumentData` · TD `0x143a78a70` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CItemData>` | `m_spItem` |  |
| +0x28 | `__int64` | `m_n28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140dde130` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x140dde180` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142e3c3e8` · subobject +0x0 · 3 slots

COL `0x1432757b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140de0bc0` | `StatePlayInstrumentData::`<br>`~StatePlayInstrumentData` | - |
| 1 | `0x140dde130` | `StatePlayInstrumentData::vfunc_1` | yes |
| 2 | `0x140dde180` | `StatePlayInstrumentData::vfunc_2` | yes |

Vftable symbol(s): `??_7StatePlayInstrumentData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/avatarpc.cpp:291`

## StatePuppetNpc

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f6fb70` · source `src/ms2/client/ms2/stateidle.h:121` · status partial

RTTI `StatePuppetNpc` · TD `0x143a96088` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417d0ab0` | `virtual int vfunc_1()` |
| 13 | own | `EndOfSequence` | `0x1417d0720` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |

### Vftable `0x142f6fb70` · subobject +0x0 · 36 slots

COL `0x1432b6d08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d0a20` | `StatePuppetNpc::~StatePuppetNpc` | - |
| 1 | `0x1417d0ab0` | `StatePuppetNpc::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417b7e80` | `State::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417d0720` | `StatePuppetNpc::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StatePuppetNpc@@6B@`

## StatePush

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f71a18` · source `src/ms2/client/ms2/statemanager.h:225` · status partial

RTTI `StatePush` · TD `0x143a96268` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StatePush` | `0x1417dfbb0` | `virtual ~StatePush()` |
| 1 | own | `vfunc_1` | `0x1417dfc60` | `virtual int vfunc_1()` |
| 4 | own | `vfunc_4` | `0x1417dfbe0` | `virtual void vfunc_4(StateData*`<br>`pData)` |

### Vftable `0x142f71a18` · subobject +0x0 · 36 slots

COL `0x1432b73c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417dfc20` | `StatePush::~StatePush` | yes |
| 1 | `0x1417dfc60` | `StatePush::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417dfbe0` | `StatePush::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StatePush@@6B@`

## StatePvPWinLose

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142ecfe78` · source `src/ms2/client/ms2/statepvpwinlose.h:13` · status partial

RTTI `StatePvPWinLose` · TD `0x143a85460` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StatePvPWinLose` | `0x141282490` | `virtual ~StatePvPWinLose(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1412827d0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x141282670` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1412824c0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 13 | own | `EndOfSequence` | `0x1412826f0` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned int`<br>`eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 15 | own | `vfunc_15` | `0x1412827c0` | `virtual int vfunc_15()` |

### Vftable `0x142ecfe78` · subobject +0x0 · 36 slots

COL `0x14328e838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141282780` | `StatePvPWinLose::~StatePvPWinLose` | yes |
| 1 | `0x1412827d0` | `StatePvPWinLose::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x141282670` | `StatePvPWinLose::vfunc_3` | yes |
| 4 | `0x1412824c0` | `StatePvPWinLose::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1412826f0` | `StatePvPWinLose::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1412827c0` | `StatePvPWinLose::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StatePvPWinLose@@6B@`

## StateReact

**class** · size 0x60 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142de7a40` (base subobject) · source `src/ms2/client/ms2/statereact.h:42` · status partial

RTTI `StateReact` · TD `0x143a6e7f0` · 2 RTTI vftables, 38 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | casting finished |
| +0x50 | `MS2Ptr<StateReactData>` | `m_spData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateReact` | `0x140b8d630` | `virtual ~StateReact()` |
| 1 | own | `vfunc_1` | `0x140b8e630` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x140b8d900` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140b8d680` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140b8d9c0` | `virtual void vfunc_5(`<br>`int n)` |
| 6 | own | `vfunc_6` | `0x140b8dde0` | `virtual void vfunc_6(`<br>`)` |
| 8 | own | `vfunc_8` | `0x140b8da40` | `virtual void vfunc_8(`<br>`double fTime)` |
| 13 | own | `EndOfSequence` | `0x140b8de30` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 25 | own | `vfunc_25` | `0x140b8deb0` | `virtual bool vfunc_25(`<br>`int n, void* p)` |
| 27 | own | `vfunc_27` | `0x140b8e560` | `virtual MS2Ptr<`<br>`StateData> vfunc_27()` |
| 0 | listener | `OnCastingFinished` | `0x140b8dfb0` | `virtual void`<br>`OnCastingFinished()` |

### Vftable `0x142de7a40` · subobject +0x0 · 36 slots

COL `0x143262928` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b8e4e0` | `StateReact::~StateReact` | yes |
| 1 | `0x140b8e630` | `StateReact::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140b8d900` | `StateReact::vfunc_3` | yes |
| 4 | `0x140b8d680` | `StateReact::vfunc_4` | yes |
| 5 | `0x140b8d9c0` | `StateReact::vfunc_5` | yes |
| 6 | `0x140b8dde0` | `StateReact::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x140b8da40` | `StateReact::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x140b8de30` | `StateReact::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x140b8deb0` | `StateReact::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140b8e560` | `StateReact::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142de7b68` · subobject +0x40 · 2 slots

COL `0x1432629b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b8dfb0` | `StateReact::OnCastingFinished` | yes |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateReact@@6BState@@@`, `??_7StateReact@@6BICastingEventListener@@@`

## StateReactData

**class** · size 0x30 (pin) · bases `StateData` (source) · vftable `0x142de7a20` · source `src/ms2/client/ms2/statereact.h:23` · status partial

RTTI `StateReactData` · TD `0x143a6e7c8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x20 | `CString` | `m_strTarget` |  |
| +0x28 | `CString` | `m_strAnim` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateReactData` | `0x140b8d480` | `virtual ~StateReactData(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140b8d4e0` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x140b8d540` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142de7a20` · subobject +0x0 · 3 slots

COL `0x1432628a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b8e520` | `StateReactData::~StateReactData` | yes |
| 1 | `0x140b8d4e0` | `StateReactData::vfunc_1` | yes |
| 2 | `0x140b8d540` | `StateReactData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateReactData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/statedata.h:399`

## StateRecall

**class** · size 0x60 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142f74140` (base subobject) · source `src/ms2/client/ms2/statesummon.h:63` · status full

RTTI `StateRecall` · TD `0x143a964a8` · 2 RTTI vftables, 38 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | the cast-finished flag |
| +0x50 | `MS2Ptr<StateRecallData>` | `m_spData` | the recall data |

### Vftable `0x142f74140` · subobject +0x0 · 36 slots

COL `0x1432b7c28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f9f00` | `StateRecall::~StateRecall` | - |
| 1 | `0x1417fa0f0` | `StateRecall::vfunc_1` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417f86a0` | `StateRecall::vfunc_4` | - |
| 5 | `0x1417f88b0` | `StateRecall::vfunc_5` | - |
| 6 | `0x1417f8b60` | `StateRecall::vfunc_6` | - |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417f8920` | `StateRecall::vfunc_8` | - |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417fa0d0` | `StateRecall::vfunc_20` | - |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142f74268` · subobject +0x40 · 2 slots

COL `0x1432b7cb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f8bb0` | `StateRecall::OnCastingFinished` | - |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateRecall@@6BState@@@`, `??_7StateRecall@@6BICastingEventListener@@@`

## StateRecallData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f6cf80` · source `src/ms2/client/ms2/statedata.h:176` · status partial

RTTI `StateRecallData` · TD `0x143a95c70` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `void*` | `m_p18` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateRecallData` | `0x1417c1ca0` | `virtual ~StateRecallData(`<br>`) = default` |

### Vftable `0x142f6cf80` · subobject +0x0 · 3 slots

COL `0x1432b5e18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c2100` | `StateRecallData::~StateRecallData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateRecallData@@6B@`

## StateRegen

**class** · size 0x88 (pin) · bases `State` (source) · vftable `0x142f71c60` · source `src/ms2/client/ms2/statemanager.h:236` · status partial

RTTI `StateRegen` · TD `0x143a96288` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `Timer` | `m_timer` | delay before the first animation |
| +0x78 | `int` | `m_nStarted` |  |
| +0x7c | `int` | `m_nVariantB` | "Regen_B" is used |
| +0x80 | `int` | `m_nSpecial` |  |
| +0x84 | `int` | `m_nSkip` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateRegen` | `0x1417dfd10` | `virtual ~StateRegen()` |
| 1 | own | `vfunc_1` | `0x1417e05a0` | `virtual int vfunc_1()` |
| 4 | own | `vfunc_4` | `0x1417dfd50` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417e0120` | `virtual void vfunc_5(int n)` |
| 9 | own | `vfunc_9` | `0x1417e01d0` | `virtual void vfunc_9(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x1417e04e0` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |

### Vftable `0x142f71c60` · subobject +0x0 · 36 slots

COL `0x1432b7448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417e0550` | `StateRegen::~StateRegen` | yes |
| 1 | `0x1417e05a0` | `StateRegen::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417dfd50` | `StateRegen::vfunc_4` | yes |
| 5 | `0x1417e0120` | `StateRegen::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417e01d0` | `StateRegen::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417e04e0` | `StateRegen::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateRegen@@6B@`

## StateRevival

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f6d460` · source `src/ms2/client/ms2/statedead.h:56` · status partial

RTTI `StateRevival` · TD `0x143a95d38` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateRevival` | `0x1417c3270` | `virtual ~StateRevival()` |
| 1 | own | `vfunc_1` | `0x1417c3540` | `virtual int vfunc_1()` |
| 4 | own | `vfunc_4` | `0x1417c32a0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 13 | own | `EndOfSequence` | `0x1417c3350` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 15 | own | `vfunc_15` | `0x1417c3510` | `virtual int vfunc_15()` |

### Vftable `0x142f6d460` · subobject +0x0 · 36 slots

COL `0x1432b6248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c34c0` | `StateRevival::~StateRevival` | yes |
| 1 | `0x1417c3540` | `StateRevival::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417c32a0` | `StateRevival::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417c3350` | `StateRevival::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417c3510` | `StateRevival::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateRevival@@6B@`

## StateRide

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f71e30` · source `src/ms2/client/ms2/statemanager.h:257` · status partial

RTTI `StateRide` · TD `0x143a962b0` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateRide` | `0x1417e0600` | `virtual ~StateRide()` |
| 1 | own | `vfunc_1` | `0x1417e0d20` | `virtual int vfunc_1()` |
| 4 | own | `vfunc_4` | `0x1417e0630` | `virtual void vfunc_4(StateData*`<br>`pData)` |
| 5 | own | `vfunc_5` | `0x1417e06d0` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417e0710` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417e0780` | `virtual void vfunc_9(double`<br>`fTime)` |

### Vftable `0x142f71e30` · subobject +0x0 · 36 slots

COL `0x1432b74c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417e0ce0` | `StateRide::~StateRide` | yes |
| 1 | `0x1417e0d20` | `StateRide::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417e0630` | `StateRide::vfunc_4` | yes |
| 5 | `0x1417e06d0` | `StateRide::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417e0710` | `StateRide::vfunc_8` | yes |
| 9 | `0x1417e0780` | `StateRide::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateRide@@6B@`

## StateRideeController

**class** · size 0x50 (pin) · bases `StateLocalController` (source) · vftable `0x142f5b728` · source `src/ms2/client/ms2/ridee.h:21` · status partial

RTTI `StateRideeController` · TD `0x143a94a18` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateLocalController` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1417b7b70` | `virtual void vfunc_0() override` |

### Vftable `0x142f5b728` · subobject +0x0 · 1 slots

COL `0x1432b2a00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417b7b70` | `StateRideeController::vfunc_0` | yes |

Vftable symbol(s): `??_7StateRideeController@@6B@`

## StateRope

**class** · size 0x150 (pin) · bases `State` (source) · vftable `0x142f72008` · source `src/ms2/client/ms2/statemanager.h:271` · status partial

RTTI `StateRope` · TD `0x143a962d0` · 1 RTTI vftables, 36 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `egf::Entity*` | `m_pRope` | rope entity |
| +0x48 | `efd::Point3` | `m_pos48` | start position |
| +0x54 | `efd::Point3` | `m_pos54` | rope top |
| +0x60 | `float` | `m_f60` | (the ctor stores 0.0f via movss) |
| +0x68 | `Timer` | `m_timer68` | grab delay |
| +0xa0 | `Timer` | `m_timerA0` | climb |
| +0xd8 | `Timer` | `m_timerD8` | horizontal input |
| +0x110 | `Timer` | `m_time110` | vertical input |
| +0x148 | `float` | `m_fAngle` | facing angle |
| - | `int` | `m_pad_14c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateRope` | `0x1417e0e50` | `virtual ~StateRope()` |
| 1 | own | `vfunc_1` | `0x1417e2450` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417e1400` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417e0ed0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417e1330` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417e18d0` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417e1ba0` | `virtual void vfunc_9(double`<br>`fTime)` |
| 12 | own | `TextKeyEvent` | `0x1417e1c70` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`const NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequence* pkSeq,`<br>`floa` |
| 13 | own | `EndOfSequence` | `0x1417e1d00` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |

### Vftable `0x142f72008` · subobject +0x0 · 36 slots

COL `0x1432b7548` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417e2410` | `StateRope::~StateRope` | yes |
| 1 | `0x1417e2450` | `StateRope::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417e1400` | `StateRope::vfunc_3` | yes |
| 4 | `0x1417e0ed0` | `StateRope::vfunc_4` | yes |
| 5 | `0x1417e1330` | `StateRope::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417e18d0` | `StateRope::vfunc_8` | yes |
| 9 | `0x1417e1ba0` | `StateRope::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417e1c70` | `StateRope::TextKeyEvent` | yes |
| 13 | `0x1417e1d00` | `StateRope::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateRope@@6B@`

## StateSkill

**class** · size 0x168 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142f73338` (base subobject) · source `src/ms2/client/ms2/stateskill.h:76` · status full

RTTI `StateSkill` · TD `0x143a8d968` · 2 RTTI vftables, 38 slots · 36 recovered slots · flags: vtable-base-only, rtti-vftables

> // StateSkill (RTTI .?AVStateSkill@@, 0x168 bytes, vftable 0x142f73338 36 slots + ICastingEventListener at +0x40,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `bool` | `m_b48` | the chain input is<br>held |
| +0x49 | `bool` | `m_b49` | the combo input |
| +0x4a | `bool` | `m_b4a` | the self combo input |
| +0x4b | `bool` | `m_bMoved` | the motion controller<br>moved the actor this<br>tick |
| +0x50 | `MS2Ptr<CSkillRecord>` | `m_spNext` | the queued next cast |
| +0x60 | `MS2Ptr<CSkillRecord>` | `m_spRecord` | the running cast |
| +0x70 | `MS2Ptr<CSkillRecord>` | `m_spCharge` | the charging cast |
| +0x80 | `int` | `m_nAttack` | the next attack index<br>of the motion |
| +0x84 | `unsigned` | `m_nSequenceId` |  |
| +0x88 | `float` | `m_fStartTime` |  |
| +0x90 | `CMotionController*` | `m_pMotion` |  |
| +0x98 | `float` | `m_fLoopStart` |  |
| +0x9c | `float` | `m_fLoopEnd` |  |
| +0xa0 | `unsigned` | `m_nLoopSequenceId` |  |
| +0xa4 | `bool` | `m_bCharging` |  |
| +0xa5 | `bool` | `m_bA5` |  |
| +0xa8 | `float` | `m_fChargeTime` |  |
| +0xb0 | `NiControllerSequence*` | `m_pSequence` |  |
| +0xb8 | `Unk_SkillPauseEvent` | `m_pause` |  |
| +0xd0 | `efd::Point3` | `m_ptSentRot` | the last sent aim |
| +0xdc | `efd::Point3` | `m_ptSentPos` |  |
| +0xe8 | `bool` | `m_bSentCharging` |  |
| +0xe9 | `bool` | `m_bSentLoop` |  |
| +0xec | `float` | `m_fSpeed` | the sequence frequency |
| +0xf0 | `int` | `m_nEffectId` |  |
| +0xf8 | `CString` | `m_strSequence` |  |
| +0x100 | `int` | `m_nRepeat` |  |
| +0x104 | `efd::Point3` | `m_ptPush` | the knock-back of the<br>cast |
| +0x110 | `bool` | `m_b110` |  |
| +0x111 | `bool` | `m_b111` |  |
| +0x112 | `bool` | `m_b112` |  |
| +0x113 | `bool` | `m_bLoop` | in the charging loop |
| +0x114 | `bool` | `m_b114` |  |
| +0x115 | `bool` | `m_b115` |  |
| +0x116 | `bool` | `m_b116` |  |
| +0x117 | `bool` | `m_b117` |  |
| +0x118 | `int` | `m_nChainType` | the next skill's chain<br>type |
| +0x11c | `bool` | `m_b11c` |  |
| +0x11d | `bool` | `m_b11d` |  |
| +0x11e | `bool` | `m_b11e` |  |
| +0x120 | `int` | `m_nComboTick` |  |
| +0x124 | `int` | `m_nSelfComboTick` |  |
| +0x128 | `int` | `m_nChargingComboTick` |  |
| +0x12c | `int` | `m_nChargingAttackTick` |  |
| +0x130 | `unsigned` | `m_nStartTick` |  |
| +0x134 | `unsigned` | `m_n134` | the loop length (ms) |
| +0x138 | `unsigned` | `m_n138` | the loop start tick |
| +0x13c | `unsigned` | `m_nChargeTick` | the charge time (ms) |
| +0x140 | `bool` | `m_bMove0` |  |
| +0x141 | `bool` | `m_bMove2` |  |
| +0x144 | `efd::Point3` | `m_pt144` |  |
| +0x150 | `unsigned` | `m_nCastEnd` | the casting bar end<br>tick |
| +0x154 | `int` | `m_nCastDuration` |  |
| +0x158 | `__int64` | `m_nCastId` | the cast the bar was<br>shown for |
| +0x160 | `int` | `m_nLoopEffectId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateSkill` | `0x1417e5210` | `virtual ~StateSkill()` |
| 1 | own | `vfunc_1` | `0x1417f5f00` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417e6820` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417e5350` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417e5ee0` | `virtual void vfunc_5(int n)` |
| 7 | own | `vfunc_7` | `0x1417e6690` | `virtual void vfunc_7(int n)` |
| 8 | own | `vfunc_8` | `0x1417e6990` | `virtual void vfunc_8(double`<br>`fTime)` |
| 11 | own | `AnimActivated` | `0x1417e71d0` | `virtual void AnimActivated(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 12 | own | `TextKeyEvent` | `0x1417e7660` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`const NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequence* pkSeq,`<br>`floa` |
| 13 | own | `EndOfSequence` | `0x1417e9130` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 14 | own | `vfunc_14` | `0x1417ecbd0` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x1417e92c0` | `virtual int vfunc_15()` |
| 18 | own | `vfunc_18` | `0x1417e7150` | `virtual int vfunc_18()` |
| 22 | own | `vfunc_22` | `0x1417e67c0` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 26 | own | `vfunc_26` | `0x1417e91f0` | `virtual void vfunc_26(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f73338` · subobject +0x0 · 36 slots

COL `0x1432b7918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f5df0` | `StateSkill::~StateSkill` | yes |
| 1 | `0x1417f5f00` | `StateSkill::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417e6820` | `StateSkill::vfunc_3` | yes |
| 4 | `0x1417e5350` | `StateSkill::vfunc_4` | yes |
| 5 | `0x1417e5ee0` | `StateSkill::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417e6690` | `StateSkill::vfunc_7` | yes |
| 8 | `0x1417e6990` | `StateSkill::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417e71d0` | `StateSkill::AnimActivated` | yes |
| 12 | `0x1417e7660` | `StateSkill::TextKeyEvent` | yes |
| 13 | `0x1417e9130` | `StateSkill::EndOfSequence` | yes |
| 14 | `0x1417ecbd0` | `StateSkill::vfunc_14` | yes |
| 15 | `0x1417e92c0` | `StateSkill::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417e7150` | `StateSkill::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417e67c0` | `StateSkill::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417e91f0` | `StateSkill::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142f73460` · subobject +0x40 · 2 slots

COL `0x1432b79a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac3240` | `ICastingEventListener::OnCastingFinished` | - |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateSkill@@6BState@@@`, `??_7StateSkill@@6BICastingEventListener@@@`

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:1155`, `src/ms2/client/ms2/ridee.cpp:97`, `src/ms2/client/ms2/scenestategame.cpp:3362`

## StateSkillData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f6cee0` · source `src/ms2/client/ms2/statedata.h:114` · status partial

RTTI `StateSkillData` · TD `0x143a95ba8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nSkill` |  |
| +0x1c | `short` | `m_nLevel` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateSkillData` | `0x1417c1cc0` | `virtual ~StateSkillData(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x1417c1040` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417c1090` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6cee0` · subobject +0x0 · 3 slots

COL `0x1432b5b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c2140` | `StateSkillData::~StateSkillData` | yes |
| 1 | `0x1417c1040` | `StateSkillData::vfunc_1` | yes |
| 2 | `0x1417c1090` | `StateSkillData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateSkillData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/avatarpc.cpp:278`, `src/ms2/client/ms2/statemanager.cpp:769`

## StateSkillMagicControl

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142dd1b70` · source `src/ms2/client/ms2/stateskillmagiccontrol.h:6` · status partial

RTTI `StateSkillMagicControl` · TD `0x143a6bf98` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateSkillMagicControl` | `0x140ac0320` | `virtual`<br>`~StateSkillMagicControl(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140ac0790` | `virtual int vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140ac0380` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140ac0350` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 8 | own | `vfunc_8` | `0x140ac0640` | `virtual void vfunc_8(`<br>`double fTime)` |
| 15 | own | `vfunc_15` | `0x140ac0780` | `virtual int vfunc_15(`<br>`)` |

### Vftable `0x142dd1b70` · subobject +0x0 · 36 slots

COL `0x14325c590` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac0740` | `StateSkillMagicControl::`<br>`~StateSkillMagicControl` | yes |
| 1 | `0x140ac0790` | `StateSkillMagicControl::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140ac0380` | `StateSkillMagicControl::vfunc_3` | yes |
| 4 | `0x140ac0350` | `StateSkillMagicControl::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x140ac0640` | `StateSkillMagicControl::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x140ac0780` | `StateSkillMagicControl::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateSkillMagicControl@@6B@`

## StateSpawn

**class** · size 0x90 (pin) · bases `State` (source) · vftable `0x142f73578` · source `src/ms2/client/ms2/statespawn.h:15` · status full

RTTI `StateSpawn` · TD `0x143a96410` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `float` | `m_fElapsed` |  |
| +0x44 | `float` | `m_fDuration` | spawn animation length |
| +0x48 | `Timer` | `m_timer` |  |
| +0x80 | `MS2Ptr<StateSpawnData>` | `m_spSpawn` |  |

### Vftable `0x142f73578` · subobject +0x0 · 36 slots

COL `0x1432b79c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f6750` | `StateSpawn::~StateSpawn` | - |
| 1 | `0x1417f67a0` | `StateSpawn::vfunc_1` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417f62f0` | `StateSpawn::vfunc_3` | - |
| 4 | `0x1417f6140` | `StateSpawn::vfunc_4` | - |
| 5 | `0x1417f6260` | `StateSpawn::vfunc_5` | - |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417f6680` | `StateSpawn::vfunc_9` | - |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417f6790` | `StateSpawn::vfunc_15` | - |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateSpawn@@6B@`

## StateSpawnData

**class** · size 0x30 (pin) · bases `StateData` (source) · vftable `0x142f6ce00` · source `src/ms2/client/ms2/statedata.h:20` · status partial

RTTI `StateSpawnData` · TD `0x143a95a88` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::Point3` | `m_pos` |  |
| +0x28 | `CString` | `m_str` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateSpawnData` | `0x1417c0bf0` | `virtual ~StateSpawnData(`<br>`)` |

### Vftable `0x142f6ce00` · subobject +0x0 · 3 slots

COL `0x1432b57b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c2180` | `StateSpawnData::~StateSpawnData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateSpawnData@@6B@`

## StateStun

**class** · size 0x50 (pin) · bases `State` (source) · vftable `0x142f73930` · source `src/ms2/client/ms2/statestun.h:16` · status partial

RTTI `StateStun` · TD `0x143a96438` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `const char**` | `m_pAnims` | the animation name table (10 entries) of<br>this stun |
| +0x48 | `int` | `m_nKind` | the stun kind (6 = the long one) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateStun` | `0x1417f6840` | `virtual ~StateStun()` |
| 2 | own | `vfunc_2` | `0x1417f70c0` | `virtual void vfunc_2(int n)` |
| 3 | own | `vfunc_3` | `0x1417f6bd0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417f6870` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417f6b70` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417f70a0` | `virtual void vfunc_8(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x1417f6e60` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |

### Vftable `0x142f73930` · subobject +0x0 · 36 slots

COL `0x1432b7a48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f72b0` | `StateStun::~StateStun` | yes |
| 1 | `0x1417f7300` | `StateStun::vfunc_1` | - |
| 2 | `0x1417f70c0` | `StateStun::vfunc_2` | yes |
| 3 | `0x1417f6bd0` | `StateStun::vfunc_3` | yes |
| 4 | `0x1417f6870` | `StateStun::vfunc_4` | yes |
| 5 | `0x1417f6b70` | `StateStun::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417f70a0` | `StateStun::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417f6e60` | `StateStun::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x1417f7310` | `StateStun::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateStun@@6B@`

## StateStunData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f6cf40` · source `src/ms2/client/ms2/statedata.h:154` · status partial

RTTI `StateStunData` · TD `0x143a95c20` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `long` | `m_n18` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateStunData` | `0x1417c1ce0` | `virtual ~StateStunData()`<br>`= default` |

### Vftable `0x142f6cf40` · subobject +0x0 · 3 slots

COL `0x1432b5d08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c21c0` | `StateStunData::~StateStunData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateStunData@@6B@`

## StateSummon

**class** · size 0x60 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142f73ec0` (base subobject) · source `src/ms2/client/ms2/statesummon.h:25` · status full

RTTI `StateSummon` · TD `0x143a96458` · 2 RTTI vftables, 38 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | the cast-finished flag |
| +0x50 | `MS2Ptr<StateSummonData>` | `m_spData` | the summon data |

### Vftable `0x142f73ec0` · subobject +0x0 · 36 slots

COL `0x1432b7ac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f9f40` | `StateSummon::~StateSummon` | - |
| 1 | `0x1417fa100` | `StateSummon::vfunc_1` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417f7a70` | `StateSummon::vfunc_3` | - |
| 4 | `0x1417f7630` | `StateSummon::vfunc_4` | - |
| 5 | `0x1417f7af0` | `StateSummon::vfunc_5` | - |
| 6 | `0x1417f8190` | `StateSummon::vfunc_6` | - |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417f7b60` | `StateSummon::vfunc_8` | - |
| 9 | `0x1417f8060` | `StateSummon::vfunc_9` | - |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417fa0e0` | `StateSummon::vfunc_20` | - |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

### Vftable `0x142f73fe8` · subobject +0x40 · 2 slots

COL `0x1432b7b50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f81e0` | `StateSummon::OnCastingFinished` | - |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateSummon@@6BState@@@`, `??_7StateSummon@@6BICastingEventListener@@@`

## StateSummonData

**class** · size 0x28 (pin) · bases `StateData` (source) · vftable `0x142f6cf20` · source `src/ms2/client/ms2/statedata.h:141` · status partial

RTTI `StateSummonData` · TD `0x143a95bf8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_b18` |  |
| +0x20 | `void*` | `m_pSummon` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateSummonData` | `0x1417c1d00` | `virtual ~StateSummonData(`<br>`) = default` |

### Vftable `0x142f6cf20` · subobject +0x0 · 3 slots

COL `0x1432b5c80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c2200` | `StateSummonData::~StateSummonData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateSummonData@@6B@`

## StateSummonExpire

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142f744d0` · source `src/ms2/client/ms2/statesummon.h:119` · status full

RTTI `StateSummonExpire` · TD `0x143a96520` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `Unk_IntervalTimer` | `m_t40` |  |

### Vftable `0x142f744d0` · subobject +0x0 · 36 slots

COL `0x1432b7dd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f9f80` | `StateSummonExpire::~StateSummonExpire` | - |
| 1 | `0x1417fa110` | `StateSummonExpire::vfunc_1` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417f9900` | `StateSummonExpire::vfunc_3` | - |
| 4 | `0x1417f98c0` | `StateSummonExpire::vfunc_4` | - |
| 5 | `0x1417f99c0` | `StateSummonExpire::vfunc_5` | - |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateSummonExpire@@6B@`

## StateSummonIdle

**class** · size 0x58 (pin) · bases `State` (source) · vftable `0x142f74280` · source `src/ms2/client/ms2/statesummon.h:82` · status full

RTTI `StateSummonIdle` · TD `0x143a964d0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_n40` | playing a pet motion (0 = free) |
| +0x44 | `int` | `m_n44` | the idle timer is armed |
| +0x48 | `Unk_IntervalTimer` | `m_t48` | idle motion timer |
| +0x50 | `Unk_IntervalTimer` | `m_t50` | skill motion timer |

### Vftable `0x142f74280` · subobject +0x0 · 36 slots

COL `0x1432b7cd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f9fc0` | `StateSummonIdle::~StateSummonIdle` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417f8ce0` | `StateSummonIdle::vfunc_3` | - |
| 4 | `0x1417f8c90` | `StateSummonIdle::vfunc_4` | - |
| 5 | `0x1417f8d50` | `StateSummonIdle::vfunc_5` | - |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417f8d90` | `StateSummonIdle::vfunc_9` | - |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417f8fc0` | `StateSummonIdle::EndOfSequence` | - |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateSummonIdle@@6B@`

## StateSummonItemPick

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f745f8` · source `src/ms2/client/ms2/statesummon.h:133` · status full

RTTI `StateSummonItemPick` · TD `0x143a96548` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x142f745f8` · subobject +0x0 · 36 slots

COL `0x1432b7e58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fa000` | `StateSummonItemPick::~StateSummonItemPick` | - |
| 1 | `0x1417fa120` | `StateSummonItemPick::vfunc_1` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417f9a60` | `StateSummonItemPick::vfunc_3` | - |
| 4 | `0x1417f9a30` | `StateSummonItemPick::vfunc_4` | - |
| 5 | `0x1417f9b20` | `StateSummonItemPick::vfunc_5` | - |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateSummonItemPick@@6B@`

## StateSummonPortal

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f74720` · source `src/ms2/client/ms2/statesummon.h:145` · status full

RTTI `StateSummonPortal` · TD `0x143a96578` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x142f74720` · subobject +0x0 · 36 slots

COL `0x1432b7ed8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fa040` | `StateSummonPortal::~StateSummonPortal` | - |
| 1 | `0x1417fa130` | `StateSummonPortal::vfunc_1` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417f9b90` | `StateSummonPortal::vfunc_4` | - |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateSummonPortal@@6B@`

## StateSummonRevive

**class** · size 0x80 (pin) · bases `State` (source) · vftable `0x142f743a8` · source `src/ms2/client/ms2/statesummon.h:103` · status full

RTTI `StateSummonRevive` · TD `0x143a964f8` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_n40` | poll interval (3000 ms) |
| +0x48 | `Timer` | `m_timer` |  |

### Vftable `0x142f743a8` · subobject +0x0 · 36 slots

COL `0x1432b7d58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fa080` | `StateSummonRevive::~StateSummonRevive` | - |
| 1 | `0x1417fa140` | `StateSummonRevive::vfunc_1` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417f95c0` | `StateSummonRevive::vfunc_3` | - |
| 4 | `0x1417f9570` | `StateSummonRevive::vfunc_4` | - |
| 5 | `0x1417f96c0` | `StateSummonRevive::vfunc_5` | - |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417f9700` | `StateSummonRevive::vfunc_9` | - |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateSummonRevive@@6B@`

## StateSwim

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142f74a08` · source `src/ms2/client/ms2/stateswim.h:11` · status partial

RTTI `StateSwim` · TD `0x143a965a0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_nEffect` | effect id (0 = none) |
| +0x44 | `int` | `m_nMode` | last picked mode (service value) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateSwim` | `0x1417fa3d0` | `virtual ~StateSwim()` |
| 1 | own | `vfunc_1` | `0x1417fb580` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417fa660` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417fa420` | `virtual void vfunc_4(StateData*`<br>`pData)` |
| 5 | own | `vfunc_5` | `0x1417fa600` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417fa950` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417fac90` | `virtual void vfunc_9(double`<br>`fTime)` |
| 10 | own | `vfunc_10` | `0x1417fafb0` | `virtual void vfunc_10(float a,`<br>`float b, float c, float d, int e)` |
| 14 | own | `vfunc_14` | `0x1417fb570` | `virtual int vfunc_14()` |
| 19 | own | `vfunc_19` | `0x1417fb590` | `virtual int vfunc_19()` |
| 22 | own | `vfunc_22` | `0x1417fb040` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 29 | own | `vfunc_29` | `0x1417fb160` | `virtual void vfunc_29(MS2Ptr<`<br>`Unk_StateArg29> p)` |
| 34 | own | `vfunc_34` | `0x1417fb5a0` | `virtual void vfunc_34()` |

### Vftable `0x142f74a08` · subobject +0x0 · 36 slots

COL `0x1432b7f58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fb530` | `StateSwim::~StateSwim` | yes |
| 1 | `0x1417fb580` | `StateSwim::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417fa660` | `StateSwim::vfunc_3` | yes |
| 4 | `0x1417fa420` | `StateSwim::vfunc_4` | yes |
| 5 | `0x1417fa600` | `StateSwim::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417fa950` | `StateSwim::vfunc_8` | yes |
| 9 | `0x1417fac90` | `StateSwim::vfunc_9` | yes |
| 10 | `0x1417fafb0` | `StateSwim::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417fb570` | `StateSwim::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417fb590` | `StateSwim::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417fb040` | `StateSwim::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417fb160` | `StateSwim::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417fb5a0` | `StateSwim::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateSwim@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ridee.cpp:105`

## StateSwimDash

**class** · size 0x80 (pin) · bases `StateMoveSkill` (source) · vftable `0x142f74c40` · source `src/ms2/client/ms2/stateswimdash.h:11` · status partial

RTTI `StateSwimDash` · TD `0x143a965c0` · 1 RTTI vftables, 39 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateMoveSkill` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `State` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `int` | `m_nEffect` | effect id (0 = none) |
| +0x7c | `int` | `m_nPad7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateSwimDash` | `0x1417fb620` | `virtual ~StateSwimDash()` |
| 1 | own | `vfunc_1` | `0x1417fc000` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417fb730` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417fb670` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417fb6d0` | `virtual void vfunc_5(int`<br>`n)` |
| 8 | own | `vfunc_8` | `0x1417fb910` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x1417fbb50` | `virtual void vfunc_9(`<br>`double fTime)` |
| 10 | own | `vfunc_10` | `0x1417fbd70` | `virtual void vfunc_10(`<br>`float a, float b, float c,`<br>`float d, int e)` |
| 14 | own | `vfunc_14` | `0x1417fbff0` | `virtual int vfunc_14()` |
| 36 | own | `vfunc_36` | `0x1417fbe00` | `virtual int vfunc_36()` |

### Vftable `0x142f74c40` · subobject +0x0 · 39 slots

COL `0x1432b7fd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fbfb0` | `StateSwimDash::~StateSwimDash` | yes |
| 1 | `0x1417fc000` | `StateSwimDash::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417fb730` | `StateSwimDash::vfunc_3` | yes |
| 4 | `0x1417fb670` | `StateSwimDash::vfunc_4` | yes |
| 5 | `0x1417fb6d0` | `StateSwimDash::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417df280` | `StateMoveSkill::vfunc_7` | yes |
| 8 | `0x1417fb910` | `StateSwimDash::vfunc_8` | yes |
| 9 | `0x1417fbb50` | `StateSwimDash::vfunc_9` | yes |
| 10 | `0x1417fbd70` | `StateSwimDash::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417fbff0` | `StateSwimDash::vfunc_14` | yes |
| 15 | `0x1417bef20` | `StateMoveSkill::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417beea0` | `StateMoveSkill::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |
| 36 | `0x1417fbe00` | `StateSwimDash::vfunc_36` | yes |
| 37 | `0x1417df4e0` | `StateMoveSkill::vfunc_37` | yes |
| 38 | `0x1417df570` | `StateMoveSkill::vfunc_38` | yes |

Vftable symbol(s): `??_7StateSwimDash@@6B@`

## StateSyncObject

**class** · size 0xb8 (scan) · bases `CPtred` (RTTI) · vftable `0x142d97a28` · source `src/ms2/client/ms2/stateweddingemotiondata.cpp:54` · status partial

RTTI `names` · TD `0x143a65ca0` · 1 RTTI vftables, 3 slots · flags: unit-local-view, no-fields, rtti-vftables

> // The dynamic_cast views: the exe casts StateSyncObject -> StateSyncObjectWeddingEmotion (RTTI names are compared, so

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateSyncObject` | - | `virtual ~StateSyncObject()` |

### Vftable `0x142d97a28` · subobject +0x0 · 3 slots

COL `0x14324cdd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408372b0` | `Unk_StateArg22::~Unk_StateArg22` | yes |
| 1 | `0x140835750` | `Unk_StateArg22::vfunc_1` | yes |
| 2 | `0x140835bd0` | `Unk_StateArg22::vfunc_2` | yes |

## StateTalk

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142f74e78` · source `src/ms2/client/ms2/statetalk.h:21` · status partial

RTTI `StateTalk` · TD `0x143a965e8` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_n40` | the phase the last update saw |
| +0x44 | `int` | `m_n44` | the spawned dialogue effect (0: none) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTalk` | `0x1417fc070` | `virtual ~StateTalk()` |
| 1 | own | `vfunc_1` | `0x1417fcdf0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417fc4e0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417fc0a0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417fc460` | `virtual void vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x1417fc960` | `virtual void vfunc_6()` |
| 8 | own | `vfunc_8` | `0x1417fc9a0` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417fc560` | `virtual void vfunc_9(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x1417fc9c0` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |

### Vftable `0x142f74e78` · subobject +0x0 · 36 slots

COL `0x1432b8060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fcd70` | `StateTalk::~StateTalk` | yes |
| 1 | `0x1417fcdf0` | `StateTalk::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417fc4e0` | `StateTalk::vfunc_3` | yes |
| 4 | `0x1417fc0a0` | `StateTalk::vfunc_4` | yes |
| 5 | `0x1417fc460` | `StateTalk::vfunc_5` | yes |
| 6 | `0x1417fc960` | `StateTalk::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417fc9a0` | `StateTalk::vfunc_8` | yes |
| 9 | `0x1417fc560` | `StateTalk::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417fc9c0` | `StateTalk::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateTalk@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ridee.cpp:113`

## StateTalkNpc

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f74fa0` · source `src/ms2/client/ms2/statetalk.h:45` · status partial

RTTI `StateTalkNpc` · TD `0x143a96608` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTalkNpc` | `0x1417fcb00` | `virtual ~StateTalkNpc()` |
| 1 | own | `vfunc_1` | `0x1417fce00` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417fccf0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417fcb30` | `virtual void vfunc_4(`<br>`StateData* pData)` |

### Vftable `0x142f74fa0` · subobject +0x0 · 36 slots

COL `0x1432b80e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fcdb0` | `StateTalkNpc::~StateTalkNpc` | yes |
| 1 | `0x1417fce00` | `StateTalkNpc::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417fccf0` | `StateTalkNpc::vfunc_3` | yes |
| 4 | `0x1417fcb30` | `StateTalkNpc::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateTalkNpc@@6B@`

## StateTaxiCall

**class** · size 0x80 (pin) · bases `State` (source) · vftable `0x142f752e0` · source `src/ms2/client/ms2/statetaxicalldata.h:36` · status partial

RTTI `StateTaxiCall` · TD `0x143a96658` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `unsigned int` | `m_nStart` | clock at enter |
| +0x44 | `unsigned int` | `m_nElapsed` |  |
| +0x48 | `unsigned int` | `m_nEnd` |  |
| +0x50 | `CString` | `m_strCall` | effect of the call phase |
| +0x58 | `CString` | `m_strArrive` |  |
| +0x60 | `CString` | `m_strLeave` |  |
| +0x68 | `bool` | `m_bSurprise` | plays "suprise_A" on<br>arrival |
| +0x70 | `MS2Ptr<StateTaxiCallData>` | `m_spData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTaxiCall` | `0x1417fd150` | `virtual ~StateTaxiCall()` |
| 1 | own | `vfunc_1` | `0x1417fe2f0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417fd690` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417fd1d0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417fd600` | `virtual void vfunc_5(int`<br>`n)` |
| 6 | own | `vfunc_6` | `0x1417fdae0` | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | `0x1417fd5b0` | `virtual void vfunc_7(int`<br>`n)` |
| 8 | own | `vfunc_8` | `0x1417fd9e0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 20 | own | `vfunc_20` | `0x1417fe2e0` | `virtual int vfunc_20()` |
| 27 | own | `vfunc_27` | `0x1417fe260` | `virtual MS2Ptr<StateData>`<br>`vfunc_27()` |

### Vftable `0x142f752e0` · subobject +0x0 · 36 slots

COL `0x1432b81e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fe1e0` | `StateTaxiCall::~StateTaxiCall` | yes |
| 1 | `0x1417fe2f0` | `StateTaxiCall::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417fd690` | `StateTaxiCall::vfunc_3` | yes |
| 4 | `0x1417fd1d0` | `StateTaxiCall::vfunc_4` | yes |
| 5 | `0x1417fd600` | `StateTaxiCall::vfunc_5` | yes |
| 6 | `0x1417fdae0` | `StateTaxiCall::vfunc_6` | yes |
| 7 | `0x1417fd5b0` | `StateTaxiCall::vfunc_7` | yes |
| 8 | `0x1417fd9e0` | `StateTaxiCall::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417fe2e0` | `StateTaxiCall::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417fe260` | `StateTaxiCall::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateTaxiCall@@6B@`

## StateTaxiCallData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f752c0` · source `src/ms2/client/ms2/statetaxicalldata.h:13` · status partial

RTTI `StateTaxiCallData` · TD `0x143a96630` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nTaxiId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417fcfc0` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417fd040` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f752c0` · subobject +0x0 · 3 slots

COL `0x1432b8160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fe220` | `StateTaxiCallData::~StateTaxiCallData` | - |
| 1 | `0x1417fcfc0` | `StateTaxiCallData::vfunc_1` | yes |
| 2 | `0x1417fd040` | `StateTaxiCallData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateTaxiCallData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:3351`

## StateTransform

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142f755a0` · source `src/ms2/client/ms2/statetransform.h:14` · status partial

RTTI `StateTransform` · TD `0x143a96680` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_nEffect` | effect id (0 = none) |
| +0x44 | `int` | `m_nPad44` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTransform` | `0x1417fe460` | `virtual ~StateTransform(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1417fea50` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417fe640` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417fe4d0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417fe610` | `virtual void vfunc_5(int`<br>`n)` |
| 13 | own | `EndOfSequence` | `0x1417fe670` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |

### Vftable `0x142f755a0` · subobject +0x0 · 36 slots

COL `0x1432b8268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fe9d0` | `StateTransform::~StateTransform` | yes |
| 1 | `0x1417fea50` | `StateTransform::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417fe640` | `StateTransform::vfunc_3` | yes |
| 4 | `0x1417fe4d0` | `StateTransform::vfunc_4` | yes |
| 5 | `0x1417fe610` | `StateTransform::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417fe670` | `StateTransform::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateTransform@@6B@`

## StateTransformDoll

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142f756c8` · source `src/ms2/client/ms2/statetransform.h:33` · status partial

RTTI `StateTransformDoll` · TD `0x143a966a8` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_nEffect` | effect id |
| +0x44 | `unsigned` | `m_nEndTime` | millisecond clock at which the state ends |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTransformDoll` | `0x1417fe770` | `virtual`<br>`~StateTransformDoll()` |
| 1 | own | `vfunc_1` | `0x1417fea60` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417fe970` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417fe7e0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417fe930` | `virtual void vfunc_5(`<br>`int n)` |

### Vftable `0x142f756c8` · subobject +0x0 · 36 slots

COL `0x1432b82e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417fea10` | `StateTransformDoll::~StateTransformDoll` | yes |
| 1 | `0x1417fea60` | `StateTransformDoll::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417fe970` | `StateTransformDoll::vfunc_3` | yes |
| 4 | `0x1417fe7e0` | `StateTransformDoll::vfunc_4` | yes |
| 5 | `0x1417fe930` | `StateTransformDoll::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateTransformDoll@@6B@`

## StateTriggerEmotion

**class** · size 0x88 (pin) · bases `State` (source) · vftable `0x142f6d9f8` · source `src/ms2/client/ms2/stateemotionidle.h:86` · status partial

RTTI `StateTriggerEmotion` · TD `0x143a95e10` · 1 RTTI vftables, 36 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `ATL::CAtlArray<`<br>`CStringA>` | `m_aEmotions` | emotion names |
| +0x60 | `int` | `m_nIndex` | current name |
| +0x64 | `int` | `m_nFlag` |  |
| +0x68 | `int` | `m_nMode` | 0 = list, else hold the<br>first for m_nDuration |
| +0x6c | `int` | `m_nDuration` | ms |
| +0x70 | `unsigned` | `m_nStart` | start time |
| - | `int` | `m_pad_74` |  |
| +0x78 | `MS2Ptr<`<br>`StateTriggerEmotionData>` | `m_spData2` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTriggerEmotion` | `0x1417c44b0` | `virtual`<br>`~StateTriggerEmotion(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1417c5790` | `virtual int vfunc_1(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1417c4500` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417c4770` | `virtual void vfunc_5(`<br>`int n)` |
| 13 | own | `EndOfSequence` | `0x1417c47d0` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float`<br>`fEventTime)` |
| 16 | own | `vfunc_16` | `0x1417c47b0` | `virtual int vfunc_16(`<br>`)` |
| 27 | own | `vfunc_27` | `0x1417c5680` | `virtual MS2Ptr<`<br>`StateData> vfunc_27(`<br>`)` |

### Vftable `0x142f6d9f8` · subobject +0x0 · 36 slots

COL `0x1432b6458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c5540` | `StateTriggerEmotion::~StateTriggerEmotion` | yes |
| 1 | `0x1417c5790` | `StateTriggerEmotion::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417c4500` | `StateTriggerEmotion::vfunc_4` | yes |
| 5 | `0x1417c4770` | `StateTriggerEmotion::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417c47d0` | `StateTriggerEmotion::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417c47b0` | `StateTriggerEmotion::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417c5680` | `StateTriggerEmotion::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateTriggerEmotion@@6B@`

## StateTriggerFollowNpc

**class** · size 0x58 (pin) · bases `State` (source) · vftable `0x142f6db40` · source `src/ms2/client/ms2/stateemotionidle.h:113` · status partial

RTTI `StateTriggerFollowNpc` · TD `0x143a95e40` · 1 RTTI vftables, 36 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<StateDataTriggerFollowNpc>` | `m_spData2` |  |
| +0x50 | `short` | `m_nAnim` | last animation key |
| - | `short` | `m_pad_52` |  |
| - | `int` | `m_pad_54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTriggerFollowNpc` | `0x1417c4b00` | `virtual`<br>`~StateTriggerFollowNpc(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1417c57a0` | `virtual int vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1417c4c90` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417c4b40` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 25 | own | `vfunc_25` | `0x1417c4fe0` | `virtual bool vfunc_25(`<br>`int n, void* p)` |
| 27 | own | `vfunc_27` | `0x1417c5700` | `virtual MS2Ptr<`<br>`StateData> vfunc_27(`<br>`)` |

### Vftable `0x142f6db40` · subobject +0x0 · 36 slots

COL `0x1432b6560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c55c0` | `StateTriggerFollowNpc::`<br>`~StateTriggerFollowNpc` | yes |
| 1 | `0x1417c57a0` | `StateTriggerFollowNpc::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417c4c90` | `StateTriggerFollowNpc::vfunc_3` | yes |
| 4 | `0x1417c4b40` | `StateTriggerFollowNpc::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417c4fe0` | `StateTriggerFollowNpc::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417c5700` | `StateTriggerFollowNpc::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateTriggerFollowNpc@@6B@`

## StateTurnData

**class** · size 0x28 (pin) · bases `StateData` (source) · vftable `0x142f6ce80` · source `src/ms2/client/ms2/statedata.h:71` · status partial

RTTI `StateTurnData` · TD `0x143a95b28` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `float` | `m_f18` | (the ctor stores 0.0f) |
| +0x1c | `float` | `m_f1c` |  |
| +0x20 | `float` | `m_f20` |  |
| +0x24 | `float` | `m_f24` | 1.0 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateTurnData` | `0x1417c0ee0` | `virtual ~StateTurnData()` |

### Vftable `0x142f6ce80` · subobject +0x0 · 3 slots

COL `0x1432b59d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c2240` | `StateTurnData::~StateTurnData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateTurnData@@6B@`

## StateUseFurniture

**class** · size 0x78 (pin) · bases `State` (source) · vftable `0x142ed01a8` · source `src/ms2/client/ms2/stateusefurnituredata.h:34` · status partial

RTTI `StateUseFurniture` · TD `0x143a854b8` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<CFunctionCubeObject>` | `m_spCube` |  |
| +0x50 | `MS2Ptr<StateUseFurnitureData>` | `m_spFurniture` |  |
| +0x60 | `int` | `m_nEffect` |  |
| +0x64 | `int` | `m_n64` |  |
| +0x68 | `Vector3` | `m_vPos` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateUseFurniture` | `0x141282c50` | `virtual`<br>`~StateUseFurniture()` |
| 1 | own | `vfunc_1` | `0x1412849a0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x141283340` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x141282ca0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x141284050` | `virtual void vfunc_5(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x141283d80` | `virtual void vfunc_8(`<br>`double fTime)` |
| 11 | own | `AnimActivated` | `0x141284470` | `virtual void`<br>`AnimActivated(`<br>`NiActorManager*`<br>`pkManager, unsigned int`<br>`eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 27 | own | `vfunc_27` | `0x141284920` | `virtual MS2Ptr<`<br>`StateData> vfunc_27()` |

### Vftable `0x142ed01a8` · subobject +0x0 · 36 slots

COL `0x14328e940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412848a0` | `StateUseFurniture::~StateUseFurniture` | yes |
| 1 | `0x1412849a0` | `StateUseFurniture::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x141283340` | `StateUseFurniture::vfunc_3` | yes |
| 4 | `0x141282ca0` | `StateUseFurniture::vfunc_4` | yes |
| 5 | `0x141284050` | `StateUseFurniture::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x141283d80` | `StateUseFurniture::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x141284470` | `StateUseFurniture::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x141284920` | `StateUseFurniture::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateUseFurniture@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:651`

## StateUseFurnitureData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142ed0188` · source `src/ms2/client/ms2/stateusefurnituredata.h:19` · status partial

RTTI `StateUseFurnitureData` · TD `0x143a85488` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strKey` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141282b10` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x141282b60` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142ed0188` · subobject +0x0 · 3 slots

COL `0x14328e8b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412848e0` | `StateUseFurnitureData::`<br>`~StateUseFurnitureData` | - |
| 1 | `0x141282b10` | `StateUseFurnitureData::vfunc_1` | yes |
| 2 | `0x141282b60` | `StateUseFurnitureData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateUseFurnitureData@@6B@`

## StateWaitingSelect

**class** · size 0x40 (pin) · bases `State` (source) · vftable `0x142f75a88` · source `src/ms2/client/ms2/statewaitingselect.h:14` · status partial

RTTI `StateWaitingSelect` · TD `0x143a966d8` · 1 RTTI vftables, 36 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateWaitingSelect` | `0x1417feab0` | `virtual`<br>`~StateWaitingSelect()` |
| 1 | own | `vfunc_1` | `0x1417ff720` | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | `0x1417feae0` | `virtual void vfunc_2(`<br>`int n)` |
| 3 | own | `vfunc_3` | `0x1417ff3f0` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417ff2e0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417ff370` | `virtual void vfunc_5(`<br>`int n)` |
| 13 | own | `EndOfSequence` | `0x1417ff470` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 15 | own | `vfunc_15` | `0x1417ff6c0` | `virtual int vfunc_15(`<br>`)` |

### Vftable `0x142f75a88` · subobject +0x0 · 36 slots

COL `0x1432b8368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417ff6e0` | `StateWaitingSelect::~StateWaitingSelect` | yes |
| 1 | `0x1417ff720` | `StateWaitingSelect::vfunc_1` | yes |
| 2 | `0x1417feae0` | `StateWaitingSelect::vfunc_2` | yes |
| 3 | `0x1417ff3f0` | `StateWaitingSelect::vfunc_3` | yes |
| 4 | `0x1417ff2e0` | `StateWaitingSelect::vfunc_4` | yes |
| 5 | `0x1417ff370` | `StateWaitingSelect::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417ff470` | `StateWaitingSelect::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417ff6c0` | `StateWaitingSelect::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateWaitingSelect@@6B@`

## StateWalk

**class** · size 0x58 (pin) · bases `State` (source) · vftable `0x142f75cf8` · source `src/ms2/client/ms2/statewalk.h:10` · status partial

RTTI `StateWalk` · TD `0x143a96708` · 1 RTTI vftables, 38 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `float` | `m_fSpeed1` | the owner's slot 96 value at the last animation<br>change |
| +0x44 | `float` | `m_fSpeed2` | the owner's slot 97 value at the last animation<br>change |
| +0x48 | `int` | `m_n48` | 0 = the animation is the run-in (slot 115 out<br>value) |
| +0x4c | `int` | `m_n4c` | 1 = forced sprint (set by slot 36) |
| +0x50 | `int` | `m_n50` | the gait changed |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateWalk` | `0x1417ff7d0` | `virtual ~StateWalk()` |
| 1 | own | `vfunc_1` | `0x141800ff0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417ffba0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417ff800` | `virtual void vfunc_4(StateData*`<br>`pData)` |
| 5 | own | `vfunc_5` | `0x1417ffb40` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417fff20` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x141800580` | `virtual void vfunc_9(double`<br>`fTime)` |
| 10 | own | `vfunc_10` | `0x141800ac0` | `virtual void vfunc_10(float a,`<br>`float b, float c, float d, int e)` |
| 15 | own | `vfunc_15` | `0x141800a90` | `virtual int vfunc_15()` |
| 19 | own | `vfunc_19` | `0x141801010` | `virtual int vfunc_19()` |
| 22 | own | `vfunc_22` | `0x141800b60` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 34 | own | `vfunc_34` | `0x141801020` | `virtual void vfunc_34()` |
| 36 | own | `vfunc_36` | `0x141800b90` | `virtual void vfunc_36(int n)` |
| 37 | own | `vfunc_37` | `0x141800bb0` | `virtual int vfunc_37()` |

### Vftable `0x142f75cf8` · subobject +0x0 · 38 slots

COL `0x1432b83e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141800f70` | `StateWalk::~StateWalk` | yes |
| 1 | `0x141800ff0` | `StateWalk::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417ffba0` | `StateWalk::vfunc_3` | yes |
| 4 | `0x1417ff800` | `StateWalk::vfunc_4` | yes |
| 5 | `0x1417ffb40` | `StateWalk::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417fff20` | `StateWalk::vfunc_8` | yes |
| 9 | `0x141800580` | `StateWalk::vfunc_9` | yes |
| 10 | `0x141800ac0` | `StateWalk::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x141800a90` | `StateWalk::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x141801010` | `StateWalk::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x141800b60` | `StateWalk::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x141801020` | `StateWalk::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |
| 36 | `0x141800b90` | `StateWalk::vfunc_36` | yes |
| 37 | `0x141800bb0` | `StateWalk::vfunc_37` | yes |

Vftable symbol(s): `??_7StateWalk@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ridee.cpp:65`

## StateWalkNPC

**class** · size 0x50 (pin) · bases `State` (source) · vftable `0x142f75e30` · source `src/ms2/client/ms2/statewalk.h:40` · status partial

RTTI `StateWalkNPC` · TD `0x143a96728` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `float` | `m_fSpeed1` |  |
| +0x44 | `float` | `m_fSpeed2` |  |
| +0x48 | `int` | `m_n48` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateWalkNPC` | `0x141800c20` | `virtual ~StateWalkNPC()` |
| 1 | own | `vfunc_1` | `0x141801000` | `virtual int vfunc_1()` |
| 4 | own | `vfunc_4` | `0x141800c50` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 9 | own | `vfunc_9` | `0x141800cb0` | `virtual void vfunc_9(double`<br>`fTime)` |
| 10 | own | `vfunc_10` | `0x141800ed0` | `virtual void vfunc_10(float`<br>`a, float b, float c, float d,`<br>`int e)` |

### Vftable `0x142f75e30` · subobject +0x0 · 36 slots

COL `0x1432b8468` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141800fb0` | `StateWalkNPC::~StateWalkNPC` | yes |
| 1 | `0x141801000` | `StateWalkNPC::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x141800c50` | `StateWalkNPC::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x141800cb0` | `StateWalkNPC::vfunc_9` | yes |
| 10 | `0x141800ed0` | `StateWalkNPC::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateWalkNPC@@6B@`

## StoreSlot

**class** · size 0xa0 (pin) · bases `MS2DragSlot`, `UIQuestEventListener` (source) · vftable `0x142f7e548` · source `src/ms2/client/ms2/storeslot.h:18` · status full

RTTI `StoreSlot` · TD `0x143a96a38` · 3 RTTI vftables, 41 slots · 26 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |
| 7 | `UIQuestEventListener` | 144 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x98 | `unsigned __int64` | `m_nStoreItemId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14180a970` | `virtual int vfunc_0(void* p)`<br>`override` |
| 1 | own | `~StoreSlot` | `0x141808810` | `virtual ~StoreSlot()` |
| 2 | own | `vfunc_o178_1` | `0x14180ad80` | `virtual void vfunc_o178_1(`<br>`void* p) override` |
| 3 | own | `vfunc_o178_2` | `0x14180ad50` | `virtual void vfunc_o178_2(`<br>`void* p) override` |
| 4 | own | `vfunc_o178_5` | `0x14180adb0` | `virtual void vfunc_o178_5(`<br>`void* p) override` |
| 6 | own | `vfunc_6` | `0x1418089a0` | `virtual void vfunc_6(void* p)`<br>`override` |
| 8 | own | `vfunc_8` | `0x14180ab10` | `virtual int vfunc_8(void* p)` |
| 11 | own | `vfunc_11` | `0x141808d30` | `virtual int vfunc_11()`<br>`override` |
| 13 | own | `vfunc_13` | `0x141808d60` | `virtual int vfunc_13()`<br>`override` |
| 14 | own | `vfunc_14` | `0x141808d90` | `virtual int vfunc_14()`<br>`override` |
| 15 | own | `vfunc_15` | `0x141809280` | `virtual int vfunc_15()`<br>`override` |
| 17 | own | `vfunc_17` | `0x141809310` | `virtual int vfunc_17()`<br>`override` |
| 18 | own | `vfunc_18` | `0x141809460` | `virtual int vfunc_18(void* p)`<br>`override` |
| 20 | own | `vfunc_20` | `0x141809ba0` | `virtual int vfunc_20()`<br>`override` |
| 21 | own | `vfunc_21` | `0x141809d10` | `virtual int vfunc_21()`<br>`override` |
| 22 | own | `vfunc_22` | `0x14180ac70` | `virtual CStringW vfunc_22()`<br>`override` |
| 23 | own | `vfunc_23` | `0x14180acb0` | `virtual void vfunc_23(void*`<br>`p) override` |
| 24 | own | `vfunc_24` | `0x14180ad00` | `virtual void vfunc_24(void*`<br>`p) override` |
| 25 | own | `vfunc_25` | `0x141809b20` | `virtual MS2Ptr<CItem>`<br>`vfunc_25() override` |
| 26 | own | `vfunc_26` | `0x141809ea0` | `virtual int vfunc_26(MS2Ptr<`<br>`CItem> spItem)` |

### Vftable `0x142f7e458` · subobject +0x0 · 27 slots

COL `0x1432b8c08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180b000` | `StoreSlot::~StoreSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14180b060` | `StoreSlot::GetClassDesc` | - |
| 3 | `0x14180b0d0` | `StoreSlot::TypeCast` | - |
| 4 | `0x14180b120` | `StoreSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1418089a0` | `StoreSlot::vfunc_6` | yes |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x14180ab10` | `StoreSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x141808d30` | `StoreSlot::vfunc_11` | yes |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x141808d60` | `StoreSlot::vfunc_13` | yes |
| 14 | `0x141808d90` | `StoreSlot::vfunc_14` | yes |
| 15 | `0x141809280` | `StoreSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x141809310` | `StoreSlot::vfunc_17` | yes |
| 18 | `0x141809460` | `StoreSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x141809ba0` | `StoreSlot::vfunc_20` | yes |
| 21 | `0x141809d10` | `StoreSlot::vfunc_21` | yes |
| 22 | `0x14180ac70` | `StoreSlot::vfunc_22` | yes |
| 23 | `0x14180acb0` | `StoreSlot::vfunc_23` | yes |
| 24 | `0x14180ad00` | `StoreSlot::vfunc_24` | yes |
| 25 | `0x141809b20` | `StoreSlot::vfunc_25` | yes |
| 26 | `0x141809ea0` | `StoreSlot::vfunc_26` | yes |

### Vftable `0x142f7e538` · subobject +0x78 · 1 slots

COL `0x1432b8cc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180a970` | `StoreSlot::vfunc_0` | yes |

### Vftable `0x142f7e548` · subobject +0x90 · 13 slots

COL `0x1432b8ce8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180afe8` | `StoreSlot::~StoreSlot` | yes |
| 1 | `0x14180ad80` | `StoreSlot::vfunc_o178_1` | yes |
| 2 | `0x14180ad50` | `StoreSlot::vfunc_o178_2` | yes |
| 3 | `0x140bfc750` | `UIQuestEventListener::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x14180adb0` | `StoreSlot::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x140bfc740` | `UIQuestEventListener::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

Vftable symbol(s): `??_7StoreSlot@@6B@`, `??_7StoreSlot@@6BBindData@NotifyContext@@@`, `??_7StoreSlot@@6BITooltip@@@`

## StoreSlotBag

**class** · size 0x98 (pin) · bases `DragSlotBag`, `UIItemEventListener` (source) · vftable `0x142f7e738` (base subobject) · source `src/ms2/client/ms2/storeslot.h:63` · status full

RTTI `StoreSlotBag` · TD `0x143a96a58` · 2 RTTI vftables, 52 slots · 17 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `UIItemEventListener` | 136 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `int` | `m_nStoreId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StoreSlotBag` | `0x14180b340` | `virtual ~StoreSlotBag()` |
| 1 | own | `vfunc_il11` | `0x14180b640` | `virtual void vfunc_il11(`<br>`void* p) override` |
| 9 | own | `vfunc_9` | `0x14180b560` | `virtual void vfunc_9(void*`<br>`p) override` |
| 10 | own | `vfunc_10` | `0x14180b5e0` | `virtual void vfunc_10(void*`<br>`p) override` |
| 12 | own | `vfunc_12` | `0x14180b6c0` | `virtual void vfunc_12()`<br>`override` |
| 16 | own | `vfunc_16` | `0x14180b710` | `virtual DragSlot* vfunc_16(`<br>`int nIndex) override` |

### Vftable `0x142f7e738` · subobject +0x0 · 17 slots

COL `0x1432b8d10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180b9a0` | `StoreSlotBag::~StoreSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14180ba00` | `StoreSlotBag::GetClassDesc` | - |
| 3 | `0x14180ba70` | `StoreSlotBag::TypeCast` | - |
| 4 | `0x14180bac0` | `StoreSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x1422cd120` | `DragSlotBag::vfunc_15` | - |
| 16 | `0x14180b710` | `StoreSlotBag::vfunc_16` | yes |

### Vftable `0x142f7e7c8` · subobject +0x88 · 35 slots

COL `0x1432b8db0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14180b98c` | `StoreSlotBag::~StoreSlotBag` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140c255d0` | `UIItemEventListener::vfunc_3` | - |
| 4 | `0x140be54a0` | `UIItemEventListener::vfunc_4` | - |
| 5 | `0x140be54b0` | `UIItemEventListener::vfunc_5` | - |
| 6 | `0x140be54c0` | `UIItemEventListener::vfunc_il6` | - |
| 7 | `0x140be54e0` | `UIItemEventListener::vfunc_il7` | - |
| 8 | `0x140be54d0` | `UIItemEventListener::vfunc_il8` | - |
| 9 | `0x14180b560` | `StoreSlotBag::vfunc_9` | yes |
| 10 | `0x14180b5e0` | `StoreSlotBag::vfunc_10` | yes |
| 11 | `0x14180b640` | `StoreSlotBag::vfunc_il11` | yes |
| 12 | `0x14180b6c0` | `StoreSlotBag::vfunc_12` | yes |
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

Vftable symbol(s): `??_7StoreSlotBag@@6BDragSlotBag@@@`, `??_7StoreSlotBag@@6BUIItemEventListener@@@`

## SystemSoundProperty

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable `0x142f691e0` · source `src/ms2/client/ms2/soundproperty.h:48` · status full

RTTI `SystemSoundProperty` · TD `0x143a95798` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nUnk18` |  |
| +0x20 | `CString` | `m_strGroup` | "group" |
| +0x28 | `bool` | `m_bByGender` | "byGender" |
| +0x29 | `bool` | `m_bByJob` | "byJob" |
| +0x2c | `unsigned` | `m_nCooltimeId` | "cooltimeID" |
| +0x30 | `ATL::CAtlArray<CString>` | `m_sounds` | "soundID" |
| +0x50 | `Unk_JobSoundMap` | `m_jobSounds` | "jobSoundID" |

### Vftable `0x142f691e0` · subobject +0x0 · 1 slots

COL `0x1432b4fd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417a37e0` | `SystemSoundProperty::~SystemSoundProperty` | - |

Vftable symbol(s): `??_7SystemSoundProperty@@6B@`

## TabContentsPetCollect

**class** · size 0x48 (pin) · bases `PetSystemTabContents`, `IUIAvatarEventListener` (source) · vftable `0x142e17aa0` (base subobject) · source `src/ms2/client/ms2/tabcontentspetcollect.h:17` · status partial

RTTI `TabContentsPetCollect` · TD `0x143a73b88` · 2 RTTI vftables, 15 slots · flags: vtable-base-only, rtti-vftables

> // tabcontentspetcollect.h - the pet collection tab of the pet system dialog: TabContentsPetCollect (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetSystemTabContents` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IUIAvatarEventListener` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |
| +0x30 | `MS2Ptr<UIAvatarPet>` | `m_avatar` |  |
| +0x40 | `int` | `m_nGroup` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TabContentsPetCollect` | `0x140cb0000` | `virtual`<br>`~TabContentsPetCollect(`<br>`) = default` |
| 0 | own | `vfunc_o178_0` | `0x140caec50` | `virtual int`<br>`vfunc_o178_0(void*`<br>`pAvatar)` |
| 1 | own | `vfunc_1` | `0x140cac660` | `virtual void vfunc_1(`<br>`)` |
| 1 | own | `vfunc_o178_1` | `0x140caec10` | `virtual int`<br>`vfunc_o178_1(void*`<br>`pAvatar)` |
| 3 | own | `vfunc_3` | `0x140cac5c0` | `virtual void vfunc_3(`<br>`MS2Ptr<ASUIComponent>`<br>`ui)` |
| 4 | own | `vfunc_4` | `0x140cad910` | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x140cad9a0` | `virtual void vfunc_5(`<br>`void* pOut, void*`<br>`pName, void* pData)` |
| 6 | own | `vfunc_6` | `0x140cae560` | `virtual int vfunc_6(`<br>`const char* szEvent,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned nArgs)` |
| 7 | own | `vfunc_7` | `0x140cae970` | `virtual void vfunc_7(`<br>`void* a1, TPtr<`<br>`Unk_UISwfEntity_25>`<br>`a2, void* a3, void* a4)` |
| 8 | own | `vfunc_8` | `0x140caed20` | `virtual int vfunc_8(`<br>`)` |

### Vftable `0x142e17aa0` · subobject +0x0 · 11 slots

COL `0x14326b648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb1790` | `TabContentsPetCollect::`<br>`~TabContentsPetCollect` | yes |
| 1 | `0x140cac660` | `TabContentsPetCollect::vfunc_1` | yes |
| 2 | `0x140c8ef40` | `PetSystemTabContents::vfunc_2` | yes |
| 3 | `0x140cac5c0` | `TabContentsPetCollect::vfunc_3` | yes |
| 4 | `0x140cad910` | `TabContentsPetCollect::vfunc_4` | yes |
| 5 | `0x140cad9a0` | `TabContentsPetCollect::vfunc_5` | yes |
| 6 | `0x140cae560` | `TabContentsPetCollect::vfunc_6` | yes |
| 7 | `0x140cae970` | `TabContentsPetCollect::vfunc_7` | yes |
| 8 | `0x140caed20` | `TabContentsPetCollect::vfunc_8` | yes |
| 9 | `0x140ace4d0` | `PetSystemTabContents::vfunc_9` | yes |
| 10 | `0x140c8efd0` | `PetSystemTabContents::vfunc_10` | yes |

### Vftable `0x142e17b00` · subobject +0x18 · 4 slots

COL `0x14326b700` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140caec50` | `TabContentsPetCollect::vfunc_o178_0` | yes |
| 1 | `0x140caec10` | `TabContentsPetCollect::vfunc_o178_1` | yes |
| 2 | `0x140cb1810` | `IUIAvatarEventListener::vfunc_o178_2` | yes |
| 3 | `0x140cb1820` | `IUIAvatarEventListener::vfunc_o178_3` | yes |

Vftable symbol(s): `??_7TabContentsPetCollect@@6BPetSystemTabContents@@@`, `??_7TabContentsPetCollect@@6BIUIAvatarEventListener@@@`

## TabContentsPetCompose

**class** · size 0xf0 (pin) · bases `PetSystemTabContents` (source) · vftable `0x142e186c8` · source `src/ms2/client/ms2/tabcontentspetcompose.h:84` · status partial

RTTI `TabContentsPetCompose` · TD `0x143a73bb8` · 1 RTTI vftables, 11 slots · flags: rtti-vftables

> // tabcontentspetcompose.h - the pet compose tab of the pet system dialog: TabContentsPetCompose (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetSystemTabContents` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned __int64` | `m_uidPet` |  |
| +0x20 | `ATL::CAtlArray<unsigned __int64>` | `m_petCards` |  |
| +0x40 | `ATL::CAtlArray<unsigned __int64>` | `m_candidates` |  |
| +0x60 | `ATL::CAtlArray<IdCount>` | `m_pool` |  |
| +0x80 | `ATL::CAtlArray<IdCount>` | `m_selected` |  |
| +0xa0 | `ATL::CAtlList<MS2Ptr<PetComposeBase> >` | `m_parts` |  |
| +0xd0 | `__int64` | `m_nGainBase` |  |
| +0xd8 | `__int64` | `m_nGainBonus` |  |
| +0xe0 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140cb4050` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140cb4290` | `virtual void vfunc_2(int nTab)` |
| 3 | own | `vfunc_3` | `0x140cb43f0` | `virtual void vfunc_3(MS2Ptr<`<br>`ASUIComponent> ui)` |
| 4 | own | `vfunc_4` | `0x140cb4150` | `virtual void vfunc_4()` |
| 6 | own | `vfunc_6` | `0x140cb4590` | `virtual int vfunc_6(const char*`<br>`szEvent, const Scaleform::GFx::`<br>`Value* pArgs, unsigned nArgs)` |
| 8 | own | `vfunc_8` | `0x140cb4790` | `virtual int vfunc_8()` |

### Vftable `0x142e186c8` · subobject +0x0 · 11 slots

COL `0x14326b728` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb70f0` | `TabContentsPetCompose::`<br>`~TabContentsPetCompose` | - |
| 1 | `0x140cb4050` | `TabContentsPetCompose::vfunc_1` | yes |
| 2 | `0x140cb4290` | `TabContentsPetCompose::vfunc_2` | yes |
| 3 | `0x140cb43f0` | `TabContentsPetCompose::vfunc_3` | yes |
| 4 | `0x140cb4150` | `TabContentsPetCompose::vfunc_4` | yes |
| 5 | `0x140c8ef60` | `PetSystemTabContents::vfunc_5` | yes |
| 6 | `0x140cb4590` | `TabContentsPetCompose::vfunc_6` | yes |
| 7 | `0x140c8efa0` | `PetSystemTabContents::vfunc_7` | yes |
| 8 | `0x140cb4790` | `TabContentsPetCompose::vfunc_8` | yes |
| 9 | `0x140ace4d0` | `PetSystemTabContents::vfunc_9` | yes |
| 10 | `0x140c8efd0` | `PetSystemTabContents::vfunc_10` | yes |

Vftable symbol(s): `??_7TabContentsPetCompose@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimessagebox.cpp:355`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

