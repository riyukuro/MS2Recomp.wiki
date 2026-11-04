# Recovered placeholders (src/ms2/placeholder) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder) · 152 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CKeySettingParam

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142f12db0` · source `src/ms2/placeholder/ckeysettingparam.h:10` · status partial

RTTI `CKeySettingParam` · TD `0x143a8ab70` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // ckeysettingparam.h - PLACEHOLDER for CKeySettingParam (RTTI .?AVCKeySettingParam@@, CPtred, 0x38 bytes, vftable

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nAction` | action id (keyGUID; 0x49409 is the<br>fixed one) |
| +0x20 | `int` | `m_nType` |  |
| +0x24 | `int` | `m_nPriority` | primary (0) / secondary (1) /<br>thirdly (2) slot being edited (ctor<br>1) |
| +0x28 | `int` | `m_nPrimaryLocked` | nonzero: the primary key cannot be<br>changed |
| +0x2c | `int` | `m_nSecondaryLocked` |  |
| +0x30 | `int` | `m_nThirdlyLocked` |  |
| - | `int` | `m_pad_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CKeySettingParam` | `0x1414359a0` | `virtual`<br>`~CKeySettingParam() =`<br>`default` |

### Vftable `0x142f12db0` · subobject +0x0 · 1 slots

COL `0x143299fb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141436100` | `CKeySettingParam::~CKeySettingParam` | yes |

Vftable symbol(s): `??_7CKeySettingParam@@6B@`

## CKeyTable

**class** · size 0x2a8 (pin) · bases `TSingleton<CKeyTable>` (source) · vftable `0x142f12de0` · source `src/ms2/placeholder/ckeytable.h:26` · status partial

RTTI `stKeyData::CKeyTable` · TD `0x143a8ab98` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CKeyTable::stKeyData (RTTI .?AVstKeyData@CKeyTable@@, CPtred, 0x38, ??_G 0x141436340): one key and its binding.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CKeyTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nLoaded` | the server's table<br>arrived |
| +0x0c | `int` | `m_bDirty` | the bindings changed<br>(SendKeysToServer<br>sends them) |
| +0x10 | `int` | `m_nMode` | (ctor 1) |
| +0x14 | `int` | `m_nLocked` | nonzero: nothing is<br>sent |
| +0x18 | `ATL::CRBMap<`<br>`unsigned int, unsigned`<br>`int>` | `m_18` |  |
| +0x48 | `KeyMap` | `m_keys` | key code -> binding |
| +0x78 | `KeyMap` | `m_keysBackup` | (BackupKeys /<br>RestoreKeysFromBackup) |
| +0xa8 | `ATL::CRBMultiMap<`<br>`unsigned __int64,`<br>`int, ATL::`<br>`CElementTraits<`<br>`unsigned __int64>,`<br>`KeyTraits>` | `m_actionKeys` | action -> keys |
| +0xd8 | `ATL::CRBMultiMap<`<br>`unsigned int, int,`<br>`ATL::CElementTraits<`<br>`unsigned int>,`<br>`KeyTraits>` | `m_d8` | slot -> keys |
| +0x108 | `KeyPairMap` | `m_pairKeys` | left/right modifier<br>twins |
| +0x150 | `KeyPairMap` | `m_shortKeys` |  |
| +0x198 | `int` | `m_nQuickSlotPage` |  |
| +0x1a0 | `ATL::CAtlArray<`<br>`QuickSlotPage>` | `m_quickSlots` | quick slot pages |
| +0x1c0 | `ATL::CAtlArray<`<br>`__int64>` | `m_quickSlotActions` |  |
| +0x1e0 | `ATL::CAtlArray<`<br>`__int64>` | `m_1e0` |  |
| +0x200 | `ATL::CAtlArray<`<br>`Unk_MyPCKeyId>` | `m_200` |  |
| +0x220 | `ATL::CAtlArray<`<br>`Unk_MyPCKeyId>` | `m_220` |  |
| +0x240 | `ATL::CAtlArray<`<br>`Unk_MyPCKeyId>` | `m_240` |  |
| +0x260 | `ATL::CAtlMap<int,`<br>`SettingList>` | `m_settings` | category -> settings |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CKeyTable` | `0x141428a70` | `virtual ~CKeyTable()` |

### Vftable `0x142f12de0` · subobject +0x0 · 1 slots

COL `0x14329a038` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141436140` | `CKeyTable::~CKeyTable` | yes |

Vftable symbol(s): `??_7CKeyTable@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/lapenshardslot.cpp:57`

*Nested types:* `stKeyData`

## CKillCount

**class** · size 0x10 (pin) · vftable `0x142d6e0f0` · source `src/ms2/placeholder/ckillcount.h:11` · status partial

RTTI `CKillCount` · TD `0x143a60500` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // ckillcount.h - PLACEHOLDER for CKillCount (RTTI .?AVCKillCount@@, 0x10 bytes): the kill-combo counter the HUD kill

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_08` | combo count |
| +0x0c | `int` | `m_0c` | tick of the last kill |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CKillCount` | `0x14064c5d0` | `virtual ~CKillCount()` |

### Vftable `0x142d6e0f0` · subobject +0x0 · 1 slots

COL `0x143241700` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14064c8f0` | `CKillCount::~CKillCount` | yes |

Vftable symbol(s): `??_7CKillCount@@6B@`

## CKRPlatformProxy

**class** · size 0x80 (pin) · bases `CPlatformProxy` (source) · vftable `0x142da5bd0` · source `src/ms2/placeholder/cplatformproxy.h:78` · status partial

RTTI `CKRPlatformProxy` · TD `0x143a67608` · 1 RTTI vftables, 62 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPlatformProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_28` |  |
| - | `int m_30, m_34,` | `m_38` |  |
| - | `__int64` | `m_40` |  |
| - | `CLockCriticalSection` | `m_lock` |  |
| - | `CString` | `m_78` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CKRPlatformProxy` | - | `virtual ~CKRPlatformProxy()`<br>`= default` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`CPlatformProxy *p)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`COutputStream &s)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`CInputStream &s)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`COutputStream &s)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`CInPacket &p)` |
| 8 | own | `vfunc_8` | - | `virtual __int64 vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(__int64`<br>`p)` |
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
| 28 | own | `vfunc_28` | - | `virtual __int64 vfunc_28()` |
| 33 | own | `vfunc_33` | - | `virtual __int64 vfunc_33()` |
| 58 | own | `vfunc_58` | - | `virtual CString vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(CString`<br>`p)` |
| 60 | own | `vfunc_60` | - | `virtual int vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61(int p)` |

### Vftable `0x142da5bd0` · subobject +0x0 · 62 slots

COL `0x143251050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f2a30` | `CKRPlatformProxy::~CKRPlatformProxy` | yes |
| 1 | `0x1408e74d0` | `CKRPlatformProxy::vfunc_1` | yes |
| 2 | `0x1408e7570` | `CKRPlatformProxy::vfunc_2` | yes |
| 3 | `0x1408e7650` | `CKRPlatformProxy::vfunc_3` | yes |
| 4 | `0x1408e7740` | `CKRPlatformProxy::vfunc_4` | yes |
| 5 | `0x1408e7820` | `CKRPlatformProxy::vfunc_5` | yes |
| 6 | `0x1408e78a0` | `CKRPlatformProxy::vfunc_6` | yes |
| 7 | `0x1408f4660` | `CPlatformProxy::vfunc_7` | yes |
| 8 | `0x1408f37f0` | `CKRPlatformProxy::vfunc_8` | yes |
| 9 | `0x1408f4470` | `CKRPlatformProxy::vfunc_9` | yes |
| 10 | `0x1408f3670` | `CKRPlatformProxy::vfunc_10` | yes |
| 11 | `0x1408f4310` | `CKRPlatformProxy::vfunc_11` | yes |
| 12 | `0x1408f35a0` | `CKRPlatformProxy::vfunc_12` | yes |
| 13 | `0x1408f4260` | `CKRPlatformProxy::vfunc_13` | yes |
| 14 | `0x1408f3550` | `CKRPlatformProxy::vfunc_14` | yes |
| 15 | `0x1408f4210` | `CKRPlatformProxy::vfunc_15` | yes |
| 16 | `0x1408f3820` | `CKRPlatformProxy::vfunc_16` | yes |
| 17 | `0x1408f44d0` | `CKRPlatformProxy::vfunc_17` | yes |
| 18 | `0x1408f3510` | `CKRPlatformProxy::vfunc_18` | yes |
| 19 | `0x1408f41a0` | `CKRPlatformProxy::vfunc_19` | yes |
| 20 | `0x1408f33e0` | `CPlatformProxy::vfunc_20` | yes |
| 21 | `0x1408f4080` | `CPlatformProxy::vfunc_21` | yes |
| 22 | `0x1408f31b0` | `CPlatformProxy::vfunc_22` | yes |
| 23 | `0x1408f3d80` | `CPlatformProxy::vfunc_23` | yes |
| 24 | `0x1408f3300` | `CPlatformProxy::vfunc_24` | yes |
| 25 | `0x1408f3fa0` | `CPlatformProxy::vfunc_25` | yes |
| 26 | `0x1408f3a50` | `CPlatformProxy::vfunc_26` | yes |
| 27 | `0x1408f40c0` | `CPlatformProxy::vfunc_27` | yes |
| 28 | `0x1408e7930` | `CKRPlatformProxy::vfunc_28` | yes |
| 29 | `0x1408f4090` | `CPlatformProxy::vfunc_29` | yes |
| 30 | `0x1408f3af0` | `CPlatformProxy::vfunc_30` | yes |
| 31 | `0x1408f3a70` | `CPlatformProxy::vfunc_31` | yes |
| 32 | `0x1408f4100` | `CPlatformProxy::vfunc_32` | yes |
| 33 | `0x1408e7970` | `CKRPlatformProxy::vfunc_33` | yes |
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
| 58 | `0x1408f3390` | `CKRPlatformProxy::vfunc_58` | yes |
| 59 | `0x1408f3ff0` | `CKRPlatformProxy::vfunc_59` | yes |
| 60 | `0x1408f34d0` | `CKRPlatformProxy::vfunc_60` | yes |
| 61 | `0x1408f4140` | `CKRPlatformProxy::vfunc_61` | yes |

Vftable symbol(s): `??_7CKRPlatformProxy@@6B@`

## ClassFunHandler

**class** · size 0x8 (comment) · bases `Functor::Impl` (source) · vftable unknown · source `src/ms2/placeholder/tfunctor.h:25` · status partial

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Object` | `object` |  |
| - | `Method` | `method` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ClassFunHandler` | - | `virtual ~ClassFunHandler() =`<br>`default` |

*Other unit-local views:* `src/ms2/placeholder/tfunctor.h:108`, `src/ms2/placeholder/tfunctor2.h:50`, `src/ms2/placeholder/tfunctor_search.h:26`, `src/ms2/placeholder/tfunctor_small.h:12`

## ClassObject

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142cf1398` · source `src/ms2/placeholder/classobject.h:11` · status partial

RTTI `ClassObject` · TD `0x143a54d20` · 1 RTTI vftables, 2 slots · flags: assumed-names, no-fields, rtti-vftables

> // classobject.h - PLACEHOLDER for ClassObject (RTTI .?AVClassObject@@): the CPtred-derived base of the client's

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ClassObject` | `0x1401f7f20` | `virtual ~ClassObject()` |
| 1 | own | `GetTypeName` | `0x1401f8450` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142cf1398` · subobject +0x0 · 2 slots

COL `0x143227e90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401f8220` | `ClassObject::~ClassObject` | yes |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |

Vftable symbol(s): `??_7ClassObject@@6B@`

## ClassObjectRegistrar

**struct** · size 0x1 (comment) · vftable unknown · source `src/ms2/placeholder/classobject.h:29` · status full

flags: assumed-names

## Client::Constants

**class** · size 0xea98 (pin) · bases `Common::Constants`, `TSingleton<Constants>` (source) · namespace `Client` · vftable `0x142d1ec00` · source `src/ms2/placeholder/clientconstants.h:657` · status partial

RTTI `names` · TD `0x143a55f58` · 2 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

> // and their Object / Value<T> / Values<T> members. RTTI names: Common::Constants::Value<MS2Tick\|MS2Color\|...>.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Common::Constants` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`Client::Constants>` | 44648 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xae70 | `Value<Unk_ConstColor>` | `NameTagColorFriendly` |  |
| +0xaec8 | `Value<Unk_ConstColor>` | `NameTagColorMob` |  |
| +0xaf20 | `Value<Unk_ConstColor>` | `NameTagColorLeader` |  |
| +0xaf78 | `Value<Unk_ConstColor>` | `NameTagColorNamed` |  |
| +0xafd0 | `Value<Unk_ConstColor>` | `NameTagColorBoss` |  |
| +0xb028 | `Value<Unk_ConstColor>` | `NameTagColorMyPC` |  |
| +0xb080 | `Value<Unk_ConstColor>` | `NameTagColorPC` |  |
| +0xb0d8 | `Value<Unk_ConstColor>` | `NameTagColorPCHostile` |  |
| +0xb130 | `Value<Unk_ConstColor>` | `NameTagColorParty` |  |
| +0xb188 | `Value<Unk_ConstColor>` | `NameTagColorDead` |  |
| +0xb1e0 | `Value<MS2Colors>` | `job` |  |
| +0xb270 | `Value<Unk_ConstColor>` | `meso` |  |
| +0xb2c8 | `Value<Unk_ConstColor>` | `merat` |  |
| +0xb320 | `Value<Unk_ConstColor>` | `meratCancel` |  |
| +0xb378 | `Value<MS2Colors>` | `categoryColor` |  |
| +0xb408 | `Value<Unk_ConstColor>` | `exp` |  |
| +0xb460 | `Values<Unk_ConstColor>` | `outlineColor` |  |
| +0xb4d0 | `Value<float>` | `outlineBoost` |  |
| +0xb528 | `Value<Unk_ConstColor>` | `chatUserNormal` |  |
| +0xb580 | `Value<Unk_ConstColor>` | `chatUserNotice` |  |
| +0xb5d8 | `Value<Unk_ConstColor>` | `chatUserWhisper` |  |
| +0xb630 | `Value<Unk_ConstColor>` | `chatUserMapNotice` |  |
| +0xb688 | `Value<Unk_ConstColor>` | `chatUserParty` |  |
| +0xb6e0 | `Value<Unk_ConstColor>` | `chatUserGuild` |  |
| +0xb738 | `Value<Unk_ConstColor>` | `chatUserSuper` |  |
| +0xb790 | `Value<Unk_ConstColor>` | `chatUserWorld` |  |
| +0xb7e8 | `Value<Unk_ConstColor>` | `chatUserChannel` |  |
| +0xb840 | `Value<Unk_ConstColor>` | `chatUserClub` |  |
| +0xb898 | `Value<Unk_ConstColor>` | `chatTextNormal` |  |
| +0xb8f0 | `Value<Unk_ConstColor>` | `chatTextNotice` |  |
| +0xb948 | `Value<Unk_ConstColor>` | `chatTextMapNotice` |  |
| +0xb9a0 | `Value<Unk_ConstColor>` | `chatTextWhisperTo` |  |
| +0xb9f8 | `Value<Unk_ConstColor>` | `chatTextWhisperFail` |  |
| +0xba50 | `Value<Unk_ConstColor>` | `chatTextWhisperFrom` |  |
| +0xbaa8 | `Value<Unk_ConstColor>` | `chatTextParty` |  |
| +0xbb00 | `Value<Unk_ConstColor>` | `chatTextGuild` |  |
| +0xbb58 | `Value<Unk_ConstColor>` | `chatTextSuper` |  |
| +0xbbb0 | `Value<Unk_ConstColor>` | `chatTextWorld` |  |
| +0xbc08 | `Value<Unk_ConstColor>` | `chatTextChannel` |  |
| +0xbc60 | `Value<Unk_ConstColor>` | `chatTextSystemMessage` |  |
| +0xbcb8 | `Value<Unk_ConstColor>` | `chatTextMinorSystemMessage` |  |
| +0xbd10 | `Value<Unk_ConstColor>` | `chatTextGMColor` |  |
| +0xbd68 | `Value<Unk_ConstColor>` | `chatTextClub` |  |
| +0xbdc0 | `Value<int>` | `EnableSkillJumpDown` |  |
| +0xbe18 | `Value<float>` | `SkillGlobalCooldown` |  |
| +0xbe70 | `Value<int>` | `SkillGlobalCooldown_CheckSameSkill` |  |
| +0xbec8 | `Value<float>` | `NPCColorScale` |  |
| +0xbf20 | `Value<float>` | `NPCDuration` |  |
| +0xbf78 | `Value<float>` | `PCColorScale` |  |
| +0xbfd0 | `Value<float>` | `PCDuration` |  |
| +0xc028 | `Value<float>` | `GetEXPColorScale` |  |
| +0xc080 | `Value<float>` | `GetEXPDuration` |  |
| +0xc0d8 | `Value<float>` | `AccumulationRatio` |  |
| +0xc130 | `Value<unsigned int>` | `ShopSellConfirmPrice` |  |
| +0xc188 | `Value<unsigned int>` | `ShopBuyConfirmPrice` |  |
| +0xc1e0 | `Value<int>` | `ShowKillCountMin` |  |
| +0xc238 | `Value<efd::Point3>` | `UgcshopCharCameraLookat` |  |
| +0xc2a0 | `Value<efd::Point3>` | `UgcshopCharCameraPos` |  |
| +0xc308 | `Value<float>` | `UgcshopCharCameraMinDistance` |  |
| +0xc360 | `Value<float>` | `UgcshopCharCameraZoomVelocity` |  |
| +0xc3b8 | `Value<efd::Point3>` | `UgcshopCubeCameraLookat` |  |
| +0xc420 | `Value<efd::Point3>` | `UgcshopCubeCameraPos` |  |
| +0xc488 | `Value<float>` | `UgcshopCubeCameraMinDistance` |  |
| +0xc4e0 | `Value<float>` | `UgcshopCubeCameraZoomVelocity` |  |
| +0xc538 | `Value<efd::Point3>` | `UgcshopRideeCameraLookat` |  |
| +0xc5a0 | `Value<efd::Point3>` | `UgcshopRideeCameraPos` |  |
| +0xc608 | `Value<float>` | `UgcshopRideeCameraMinDistance` |  |
| +0xc660 | `Value<float>` | `UgcshopRideeCameraZoomVelocity` |  |
| +0xc6b8 | `Value<float>` | `UgcshopCharRotateStartDegreeY` |  |
| +0xc710 | `Value<int>` | `UgcshopCharRotateEndDegreeY` |  |
| +0xc768 | `Value<int>` | `OffsetActionTooltipX` |  |
| +0xc7c0 | `Value<int>` | `OffsetActionTooltipY` |  |
| +0xc818 | `Value<float>` | `DamageEffectMinHPPercent` |  |
| +0xc870 | `Value<float>` | `DamageEffectCriticalPercent` |  |
| +0xc8c8 | `Value<int>` | `DamageGap` |  |
| +0xc920 | `Value<int>` | `DamageRenderCount` |  |
| +0xc978 | `Value<int>` | `DamageRenderTotalCount` |  |
| +0xc9d0 | `Value<float>` | `DamageOtherScale` |  |
| +0xca28 | `Value<float>` | `DamageOtherAlpha` |  |
| +0xca80 | `Value<CString>` | `UserRevivalIconPath` |  |
| +0xcae0 | `Value<CString>` | `UserRevivalInvincibleIconPath` |  |
| +0xcb40 | `Value<CString>` | `UserPortalInvincibleIconPath` |  |
| +0xcba0 | `Value<float>` | `BossHpBarAutoDetectRange` |  |
| +0xcbf8 | `Value<float>` | `BossHpBarDuration` |  |
| +0xcc50 | `Value<CString>` | `mirrorGuideMoviePath` |  |
| +0xccb0 | `Value<CString>` | `hairGuideMoviePath` |  |
| +0xcd10 | `Value<CString>` | `makeUpGuideMoviePath` |  |
| +0xcd70 | `Value<CString>` | `charCreateGuideMoviePath` |  |
| +0xcdd0 | `Value<float>` | `FastShimmerRadius` |  |
| +0xce28 | `Value<float>` | `FastShimmerHeight` |  |
| +0xce80 | `Value<unsigned int>` | `SmartRecommendNotify_DurationTick` |  |
| +0xced8 | `Value<unsigned int>` | `KeyIsDownSkill_MaxDurationTick` |  |
| +0xcf30 | `Value<int>` | `WorldmapBossTooltipCount` |  |
| +0xcf88 | `Value<int>` | `BossNotifyAbsLevel` |  |
| +0xcfe0 | `Value<int>` | `RoomExitWaitSecond` |  |
| +0xd038 | `Value<float>` | `BossShimmerScaleUpActiveDistance` |  |
| +0xd090 | `Value<float>` | `BossShimmerScaleUpSize` |  |
| +0xd0e8 | `Value<float>` | `BossKillSoundRange` |  |
| +0xd140 | `Value<int>` | `ShowNameTagEnchantItemGrade` |  |
| +0xd198 | `Value<int>` | `ShowNameTagEnchantLevel` |  |
| +0xd1f0 | `Value<int>` | `MeratMarketHomeBannerShowTick` |  |
| +0xd248 | `Value<int>` | `ShadowWorldAutoReviveDeadAction` |  |
| +0xd2a0 | `Value<int>` | `GoodIteriorRecommendUICloseTime` |  |
| +0xd2f8 | `Value<CString>` | `UGCInfoDetailViewPage` |  |
| +0xd358 | `Value<int>` | `UGCInfoStoryBookID` |  |
| +0xd3b0 | `Value<CString>` | `WriteMusicDetailWebPage` |  |
| +0xd410 | `Value<int>` | `WriteMusicStoryBookID` |  |
| +0xd468 | `Value<float>` | `MusicListenInRadius` |  |
| +0xd4c0 | `Value<float>` | `MusicListenOutRadius` |  |
| +0xd518 | `Value<CString>` | `TriggerEditorHelpURL` |  |
| +0xd578 | `Value<float>` | `CashCallMedicLeaveDelay` |  |
| +0xd5d0 | `Value<CString>` | `NoticeDialogUrl` |  |
| +0xd630 | `Value<unsigned int>` | `NoticeDialogOpenSeconds` |  |
| +0xd688 | `Values<unsigned int>` | `WorldmapSpecialFunctionNpcID` |  |
| +0xd6f8 | `Values<CString>` | `WorldmapSpecialFunctionNpcFrame` |  |
| +0xd768 | `Values<CString>` | `WorldmapSpecialFunctionNpcTooltip` |  |
| +0xd7d8 | `Value<unsigned int>` | `fisherBoreDuration` |  |
| +0xd830 | `Values<CString>` | `fishingStartCastingBarText` |  |
| +0xd8a0 | `Values<CString>` | `fishingStartBalloonText` |  |
| +0xd910 | `Values<CString>` | `fishFightingCastingBarText` |  |
| +0xd980 | `Values<CString>` | `fishFightingBalloonText` |  |
| +0xd9f0 | `Value<unsigned int>` | `MinimapScaleSkipDuration` |  |
| +0xda48 | `Value<unsigned int>` | `MinimapScaleSkipSplitPixel` |  |
| +0xdaa0 | `Value<CString>` | `CashshopFigureAddressPage` |  |
| +0xdb00 | `Value<CString>` | `TencentSecurityWebPage` |  |
| +0xdb60 | `Value<CString>` | `TencentCashChargeWebPage` |  |
| +0xdbc0 | `Value<int>` | `TencentCashChargeWebPageWidth` |  |
| +0xdc18 | `Value<int>` | `TencentCashChargeWebPageHight` |  |
| +0xdc70 | `Value<int>` | `NxaCashChargeWebPageWidth` |  |
| +0xdcc8 | `Value<int>` | `NxaCashChargeWebPageHight` |  |
| +0xdd20 | `Value<unsigned int>` | `extendAutoFishMaxCount` |  |
| +0xdd78 | `Value<unsigned int>` | `extendAutoPlayInstrumentMaxCount` |  |
| +0xddd0 | `Value<float>` | `GatheringObjectMarkOffsetX` |  |
| +0xde28 | `Value<float>` | `GatheringObjectMarkOffsetY` |  |
| +0xde80 | `Value<float>` | `BreedingObjectMarkOffsetX` |  |
| +0xded8 | `Value<float>` | `BreedingObjectMarkOffsetY` |  |
| +0xdf30 | `Value<int>` | `UGCAttention` |  |
| +0xdf88 | `Value<int>` | `UGCInfringementCenter` |  |
| +0xdfe0 | `Value<float>` | `MasteryObjectInteractionDistance` |  |
| +0xe038 | `Value<CString>` | `CharacterSelectBoreIdleEffect_`<br>`Ranger` |  |
| +0xe098 | `Value<CString>` | `CharacterSelectBoreIdleEffect_`<br>`SoulBinder` |  |
| +0xe0f8 | `Value<unsigned int>` | `AutoPressActionKeyDuration` |  |
| +0xe150 | `Value<unsigned int>` | `GlobalPortalMinLevel` |  |
| +0xe1a8 | `Value<unsigned long>` | `CoupleEffectCheckTick` |  |
| +0xe200 | `Value<float>` | `CoupleEffectCheckRadius` |  |
| +0xe258 | `int` | `BirthdayFieldID` |  |
| - | `unsigned char` | `m_pad_e25c[0x4]` |  |
| +0xe260 | `Value<unsigned int>` | `MouseCursorHideTime` |  |
| +0xe2b8 | `Value<float>` | `AutoHideGroupAlpha` |  |
| +0xe310 | `Value<unsigned long>` | `AutoHideGroupHitVisibleTick` |  |
| +0xe368 | `Value<unsigned int>` | `NameColorDeadDuration` |  |
| +0xe3c0 | `Value<CString>` | `ShopProbInfoUrl` |  |
| +0xe420 | `Value<CString>` | `RegionServerUrl_de` |  |
| +0xe480 | `Value<CString>` | `RegionServerUrl_en` |  |
| +0xe4e0 | `Value<CString>` | `RegionServerUrl_bpo` |  |
| +0xe540 | `int` | `TooltipLabelMaxWidth` |  |
| - | `unsigned char` | `m_pad_e544[0x4]` |  |
| +0xe548 | `CStringW` | `RpgModeMoviePath` |  |
| +0xe550 | `CStringW` | `RoyaleModeMoviePath` |  |
| +0xe558 | `Value<unsigned int>` | `HighlightMenuUsingLevel` |  |
| +0xe5b0 | `Value<int>` | `GamePadStickMoveValue` |  |
| +0xe608 | `int` | `PartyVoteReadyTagExpireSeconds` |  |
| - | `unsigned char` | `m_pad_e60c[0x4]` |  |
| +0xe610 | `Value<int>` | `ShieldBarOffsetY` |  |
| +0xe668 | `Value<unsigned int>` | `MouseInteractLimitDistance` |  |
| +0xe6c0 | `Value<unsigned int>` | `AutoInstallEquipmentMinLevel` |  |
| +0xe718 | `Value<unsigned int>` | `AutoInstallEquipmentMaxLevel` |  |
| +0xe770 | `std::vector<int>` | `PartySearchRegisterComboValues` |  |
| +0xe788 | `Value<int>` | `WorldMapShadowUsingContinent` |  |
| +0xe7e0 | `std::vector<unsigned int>` | `DungeonRewardFailEmotions` |  |
| +0xe7f8 | `Value<CString>` | `DiscordAppID` |  |
| +0xe858 | `Value<CString>` | `ItemGachaBoxProbabilityUrl` |  |
| +0xe8b8 | `Value<CString>` | `DeleteAccountTermsUrl` |  |
| +0xe918 | `Value<CString>` | `PersonalInfoAgreementURL` |  |
| +0xe978 | `Value<CString>` | `TencentUserConsultationWebPage` |  |
| +0xe9d8 | `Value<CString>` | `TencentPricavyGuideWebPage` |  |
| +0xea38 | `Value<CString>` | `TencentThirdPartyInformationSh`<br>`aringListWebPage` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |

### Vftable `0x142d1eca0` · subobject +0x0 · 2 slots

COL `0x14322a758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402b8590` | `Client::Constants::vfunc_0` | yes |
| 1 | `0x1402beb90` | `Constants::Client::~Client` | - |

### Vftable `0x142d1ecb8` · subobject +0xae68 · 1 slots

COL `0x14322a808` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be5c0` | `Constants::Client::~Client` | - |

Vftable symbol(s): `??_7Constants@Common@@6B@`, `??_7Constants@Client@@6B0Common@@@`, `??_7Constants@Client@@6B?$TSingleton@VConstants@Client@@@@@`

## ClientLogManager

**class** · size 0x68 (pin) · bases `TSingleton<ClientLogManager>` (source) · vftable `0x142f16228` · source `src/ms2/placeholder/clientlogmanager.h:18` · status partial

RTTI `ClientLogManager` · TD `0x143a8b100` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // clientlogmanager.h - PLACEHOLDER for ClientLogManager (RTTI .?AVClientLogManager@@, 0x68 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`ClientLogManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `MS2Ptr<CLogDialog>` | `m_spDialog` |  |
| +0x18 | `bool` | `m_bQuiet` |  |
| +0x20 | `CLockCriticalSection` | `m_lock` |  |
| +0x50 | `std::list<MS2Ptr<`<br>`LogDialogCtx> >` | `m_logs` |  |
| +0x60 | `std::list<MS2Ptr<`<br>`LogDialogCtx> >::`<br>`iterator` | `m_itPending` | the first line not flushed<br>yet (end: none) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ClientLogManager` | `0x141451500` | `virtual`<br>`~ClientLogManager()` |

### Vftable `0x142f16228` · subobject +0x0 · 1 slots

COL `0x14329ae38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141457bf0` | `ClientLogManager::~ClientLogManager` | yes |

Vftable symbol(s): `??_7ClientLogManager@@6B@`

## CLoadingDescription

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142f14d58` · source `src/ms2/placeholder/cloadingdescriptiontable.h:50` · status partial

RTTI `CLoadingDescriptionTable` · TD `0x143a8af00` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cloadingdescriptiontable.h - PLACEHOLDER for CLoadingDescriptionTable (RTTI .?AVCLoadingDescriptionTable@@, 0x20 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strId` | "id" |
| +0x20 | `CString` | `m_strStart` | "startTime": y-m-d-h-m-s |
| +0x28 | `CString` | `m_strEnd` | "endTime" |
| +0x30 | `CStringW` | `m_strText` | "text" (the \n escape expanded) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLoadingDescription` | `0x14144f220` | `virtual`<br>`~CLoadingDescription(`<br>`) = default` |

### Vftable `0x142f14d58` · subobject +0x0 · 1 slots

COL `0x14329aa10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144f390` | `CLoadingDescription::~CLoadingDescription` | yes |

Vftable symbol(s): `??_7CLoadingDescription@@6B@`

## CLoadingDescriptionCache

**class** · size 0x78 (pin) · bases `CCacheData` (source) · vftable `0x142f14d68` · source `src/ms2/placeholder/cloadingdescriptiontable.h:64` · status partial

RTTI `CLoadingDescriptionCache` · TD `0x143a8af30` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ATL::CAtlArray<DescPtr>` | `m_descs` |  |
| +0x48 | `CLockCriticalSection` | `m_lock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLoadingDescriptionCache` | `0x14144f280` | `virtual`<br>`~CLoadingDescriptionCache(`<br>`) = default` |

### Vftable `0x142f14d68` · subobject +0x0 · 1 slots

COL `0x14329aa90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144f3d0` | `CLoadingDescriptionCache::`<br>`~CLoadingDescriptionCache` | yes |

Vftable symbol(s): `??_7CLoadingDescriptionCache@@6B@`

## CLoadingDescriptionTable

**class** · size 0x20 (pin) · bases `TSingleton<CLoadingDescriptionTable>`, `CValidData<CLoadingDescriptionTable>` (source) · vftable `0x142f1e4c8` (base subobject) · source `src/ms2/placeholder/cloadingdescriptiontable.h:77` · status full

RTTI `CLoadingDescriptionTable` · TD `0x143a8aed0` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // cloadingdescriptiontable.h - PLACEHOLDER for CLoadingDescriptionTable (RTTI .?AVCLoadingDescriptionTable@@, 0x20 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CLoadingDescriptionTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CLoadingDescriptionTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143adc948 |
| +0x10 | `MS2Ptr<CLoadingDescriptionCache>` | `m_spData` |  |

### Vftable `0x142f1e4c8` · subobject +0x0 · 1 slots

COL `0x14329cae8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414988e0` | `CLoadingDescriptionTable::`<br>`~CLoadingDescriptionTable` | - |

### Vftable `0x142f1e4d8` · subobject +0x8 · 1 slots

COL `0x14329cc38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498318` | `CLoadingDescriptionTable::`<br>`~CLoadingDescriptionTable` | - |

Vftable symbol(s): `??_7CLoadingDescriptionTable@@6B?$TSingleton@VCLoadingDescriptionTable@@@@@`, `??_7CLoadingDescriptionTable@@6B?$CValidData@VCLoadingDescriptionTable@@@@@`

## CLoadingDialog

**class** · size 0xf0 (pin) · bases `CPtred` (source) · vftable `0x142e2c130` · source `src/ms2/placeholder/cloadingdialog.h:14` · status partial

RTTI `CLoadingDialog` · TD `0x143a75f50` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // cloadingdialog.h - CLoadingDialog (RTTI .?AVCLoadingDialog@@, 0xf0 bytes): the startup splash window CGameApp::

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `HWND` | `m_hWnd` |  |
| +0x20 | `HINSTANCE` | `m_hInst` |  |
| +0x28 | `bool` | `m_bDestroyed` |  |
| +0x30 | `CString` | `m_strClass` |  |
| +0x38 | `bool` | `m_bLoading` |  |
| +0x39 | `bool` | `m_bClosing` |  |
| +0x3a | `bool` | `m_bInteractive` |  |
| +0x40 | `HANDLE` | `m_hThread` |  |
| +0x48 | `HANDLE` | `m_hEvent` |  |
| +0x50 | `CImage` | `m_imgBack` |  |
| +0xa0 | `CImage` | `m_imgMask` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLoadingDialog` | `0x140d4a3f0` | `virtual ~CLoadingDialog(`<br>`)` |

### Vftable `0x142e2c130` · subobject +0x0 · 1 slots

COL `0x14326fc88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d4c150` | `CLoadingDialog::~CLoadingDialog` | yes |

Vftable symbol(s): `??_7CLoadingDialog@@6B@`

## CLockCriticalSection

**class** · size 0x30 (pin) · bases `_RTL_CRITICAL_SECTION` (RTTI) · vftable `0x142ce6750` · source `src/ms2/placeholder/clockcriticalsection.h:6` · status partial

RTTI `name` · TD `0x143a538b8` · 1 RTTI vftables, 3 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // CLockCriticalSection (RTTI name) and the scoped lock helper the game wraps around it. PLACEHOLDER: layout from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `_RTL_CRITICAL_SECTION` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CRITICAL_SECTION` | `section` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLockCriticalSection` | - | `virtual`<br>`~CLockCriticalSection()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |

### Vftable `0x142ce6750` · subobject +0x0 · 3 slots

COL `0x143224e78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401650f0` | `CLockCriticalSection::~CLockCriticalSection` | yes |
| 1 | `0x140167bb0` | `CLockCriticalSection::vfunc_1` | yes |
| 2 | `0x14016a8a0` | `CLockCriticalSection::vfunc_2` | yes |

Vftable symbol(s): `??_7CLockCriticalSection@@6B@`

## CLuaClient

**class** · size 0x78 (pin) · bases `CLua`, `TSingleton<CLuaClient>` (source) · vftable `0x142d74828` (base subobject) · source `src/ms2/placeholder/cluaclient.h:10` · status partial

RTTI `CLuaClient` · TD `0x143a60a38` · 2 RTTI vftables, 6 slots · flags: vtable-base-only, no-fields, rtti-vftables

> // cluaclient.h - CLuaClient (RTTI .?AVCLuaClient@@, 0x78 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CLua` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CLuaClient>` | 112 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLuaClient` | - | `virtual ~CLuaClient()` |
| 1 | own | `IsClient` | `0x14067bc80` | `virtual bool IsClient()` |
| 2 | own | `Validate` | `0x14067a3f0` | `virtual void Validate()` |

### Vftable `0x142d74828` · subobject +0x0 · 5 slots

COL `0x1432424f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14067bb70` | `CLuaClient::~CLuaClient` | yes |
| 1 | `0x1406731f0` | `CLua::vfunc_1` | yes |
| 2 | `0x14067bc80` | `CLuaClient::IsClient` | yes |
| 3 | `0x14067a3f0` | `CLuaClient::Validate` | yes |
| 4 | `0x140673670` | `CLua::GetContext` | yes |

### Vftable `0x142d74858` · subobject +0x70 · 1 slots

COL `0x1432425f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14067bae0` | `CLuaClient::~CLuaClient` | yes |

Vftable symbol(s): `??_7CLuaClient@@6BCLua@@@`, `??_7CLuaClient@@6B?$TSingleton@VCLuaClient@@@@@`

## Club::NameInfo

**class** · size 0x28 (pin) · bases `CPtred` (source) · namespace `Club` · vftable `0x142cf3928` · source `src/ms2/placeholder/clubuserclub.h:8` · status partial

RTTI `NameInfo` · TD `0x143a54f90` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_18` |  |
| - | `CStringW` | `m_20` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NameInfo` | - | `virtual ~NameInfo()` |

### Vftable `0x142cf3928` · subobject +0x0 · 1 slots

COL `0x1432284d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402128e0` | `NameInfo::Club::~Club` | - |

Vftable symbol(s): `??_7NameInfo@Club@@6B@`

## Club::UserClub

**class** · size 0x48 (pin) · bases `CPtred` (source) · namespace `Club` · vftable `0x142cf3938` · source `src/ms2/placeholder/clubuserclub.h:17` · status partial

RTTI `UserClub` · TD `0x143a54fb8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `JoinMap` | `m_18` | joined clubs by id (CRBMap ctor 0x140211be0, dtor<br>0x140212220) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~UserClub` | - | `virtual ~UserClub()` |

### Vftable `0x142cf3938` · subobject +0x0 · 1 slots

COL `0x143228558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402129a0` | `UserClub::Club::~Club` | - |

Vftable symbol(s): `??_7UserClub@Club@@6B@`

## CMachineIDManager

**class** · size 0x20 (pin) · bases `TSingleton<CMachineIDManager>` (source) · vftable `0x142e2c3a8` · source `src/ms2/placeholder/cmachineidmanager.h:22` · status partial

RTTI `CMachineIDManager` · TD `0x143a75f78` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // cmachineidmanager.h - PLACEHOLDER for CMachineIDManager (RTTI .?AVCMachineIDManager@@, 0x20 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMachineIDManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_8[0x20 - 0x8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMachineIDManager` | - | `virtual ~CMachineIDManager(`<br>`)` |

### Vftable `0x142e2c3a8` · subobject +0x0 · 1 slots

COL `0x14326fd98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d4feb0` | `CMachineIDManager::~CMachineIDManager` | yes |

Vftable symbol(s): `??_7CMachineIDManager@@6B@`

## CMailAdItem

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d76368` · source `src/ms2/placeholder/cmailtypes.h:69` · status full

RTTI `names` · TD `0x143a61168` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CMailAttachItem, CMailAdItem, CMailSendKeep and CMailInfo (RTTI names), all CPtred-derived. Member names are

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x18 | `int` | `m_n1c` |  |
| +0x18 | `int` | `m_n20` |  |
| +0x18 | `int` | `m_n24` |  |
| +0x28 | `__int64` | `m_n28` |  |
| +0x28 | `__int64` | `m_n30` |  |
| +0x28 | `__int64` | `m_n38` |  |

### Vftable `0x142d76368` · subobject +0x0 · 1 slots

COL `0x1432437c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140693040` | `CMailAdItem::~CMailAdItem` | - |

Vftable symbol(s): `??_7CMailAdItem@@6B@`

## CMailAttachItem

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d76358` · source `src/ms2/placeholder/cmailtypes.h:55` · status partial

RTTI `names` · TD `0x143a61140` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CMailAttachItem, CMailAdItem, CMailSendKeep and CMailInfo (RTTI names), all CPtred-derived. Member names are

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nTime` |  |
| +0x18 | `int` | `m_n20` |  |
| +0x18 | `int` | `m_pad_24` |  |
| +0x18 | `__int64` | `m_n28` |  |
| +0x30 | `MS2Ptr<CItem>` | `m_item` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMailAttachItem` | - | `virtual ~CMailAttachItem()` |

### Vftable `0x142d76358` · subobject +0x0 · 1 slots

COL `0x143243740` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140693080` | `CMailAttachItem::~CMailAttachItem` | yes |

Vftable symbol(s): `??_7CMailAttachItem@@6B@`

## CMailInfo

**class** · size 0x138 (pin) · bases `CPtred` (source) · vftable `0x142d76388` · source `src/ms2/placeholder/cmailtypes.h:139` · status partial

RTTI `names` · TD `0x143a611b8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CMailAttachItem, CMailAdItem, CMailSendKeep and CMailInfo (RTTI names), all CPtred-derived. Member names are

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nId` |  |
| +0x18 | `int` | `m_nKind` |  |
| +0x18 | `int` | `m_n24` |  |
| +0x18 | `__int64` | `m_n28` |  |
| +0x30 | `CStringW` | `m_str30` |  |
| +0x30 | `__int64` | `m_n38` |  |
| - | `CStringW` | `m_str40` |  |
| - | `CStringW` | `m_str48` |  |
| - | `CStringW` | `m_str50` |  |
| - | `CStringW` | `m_str58` |  |
| - | `CStringW` | `m_str60` |  |
| - | `CStringW` | `m_str68` |  |
| +0x70 | `ATL::CAtlArray<Unk_MailAttachPtr>` | `m_attach` | (five slots) |
| +0x90 | `ATL::CAtlArray<MS2Ptr<CMailAdItem>`<br>`>` | `m_ads` | (five slots) |
| +0xb0 | `Unk_MailTimeRange` | `m_rangeB0` |  |
| - | `Unk_MailTimeRange` | `m_rangeC0` |  |
| - | `Unk_MailTimeRange` | `m_rangeD0` |  |
| +0xe0 | `Unk_MailBenefitList` | `m_benefits` |  |
| - | `__int64` | `m_n100` |  |
| - | `__int64` | `m_n108` |  |
| - | `__int64` | `m_n110` |  |
| - | `__int64` | `m_n118` |  |
| +0x120 | `CStringW` | `m_str120` |  |
| +0x120 | `__int64` | `m_n128` |  |
| +0x120 | `int` | `m_n130` |  |
| +0x120 | `int` | `m_nState` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMailInfo` | - | `virtual ~CMailInfo()` |

### Vftable `0x142d76388` · subobject +0x0 · 1 slots

COL `0x1432438c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406930c0` | `CMailInfo::~CMailInfo` | yes |

Vftable symbol(s): `??_7CMailInfo@@6B@`

## CMailSendKeep

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d76378` · source `src/ms2/placeholder/cmailtypes.h:90` · status partial

RTTI `names` · TD `0x143a61190` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CMailAttachItem, CMailAdItem, CMailSendKeep and CMailInfo (RTTI names), all CPtred-derived. Member names are

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_kind` |  |
| +0x18 | `int` | `m_pad_1c` |  |
| +0x20 | `Unk_MailAttachPtr` | `m_attach` |  |
| +0x30 | `MS2Ptr<CItem>` | `m_item` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMailSendKeep` | - | `virtual ~CMailSendKeep()` |

### Vftable `0x142d76378` · subobject +0x0 · 1 slots

COL `0x143243840` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140693100` | `CMailSendKeep::~CMailSendKeep` | yes |

Vftable symbol(s): `??_7CMailSendKeep@@6B@`

## CMainSystem

**class** · size 0xd0 (pin) · bases `TSingleton<CMainSystem>`, `efd::ISystemService` (source) · vftable `0x142f17ae8` (base subobject) · source `src/ms2/placeholder/cmainsystem.h:25` · status partial

RTTI `CMainSystem` · TD `0x143a8b680` · 2 RTTI vftables, 17 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // cmainsystem.h - PLACEHOLDER for CMainSystem (RTTI .?AVCMainSystem@@, 0xd0 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMainSystem>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `efd::ISystemService` | 8 | -1 | 0 | 2 | 64 | yes |
| 3 | `efd::IBase` | 8 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 16 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `egf::Scheduler*` | `m_pScheduler` |  |
| +0x30 | `ecr::LightService*` | `m_pLightService` |  |
| +0x38 | `ecr::RenderService*` | `m_pRenderService` |  |
| +0x40 | `NiDefaultClickRenderStep*` | `m_pClickRenderStep` |  |
| +0x48 | `DWORD` | `m_dwStickyKeysFlags` |  |
| +0x4c | `float` | `m_fTimeScale` |  |
| +0x50 | `double` | `m_dFpsTime` |  |
| +0x58 | `double` | `m_dLastTime` |  |
| +0x60 | `double` | `m_dDeltaTime` |  |
| +0x68 | `unsigned int` | `m_uiFrames` |  |
| +0x6c | `float` | `m_fFps` |  |
| +0x70 | `int` | `m_iServerTickBase` |  |
| +0x74 | `int` | `m_i74` |  |
| +0x78 | `int` | `m_i78` |  |
| +0x7c | `int` | `m_i7c` |  |
| +0x80 | `DWORD` | `m_dwLocalTickBase` |  |
| +0x84 | `int` | `m_iServerTick` |  |
| +0x88 | `int` | `m_i88` |  |
| +0x8c | `DWORD` | `m_dwStartTick` |  |
| +0x90 | `__time64_t` | `m_tServerTimeBase` |  |
| +0x98 | `__time64_t` | `m_tLocalTimeBase` |  |
| +0xa0 | `__time64_t` | `m_tA0` |  |
| +0xa8 | `CString` | `m_strDataPath` |  |
| +0xb0 | `DWORD` | `m_dwMainThreadId` |  |
| +0xb8 | `efd::SmartPointer<`<br>`egf::EntityManager>` | `m_spEntityManager` |  |
| +0xc0 | `efd::SmartPointer<`<br>`efd::MessageService>` | `m_spMessageService` |  |
| +0xc8 | `efd::Category` | `m_kCategory` | globally unique,<br>subscribed in OnInit |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMainSystem` | `0x141472dd0` | `virtual ~CMainSystem()` |
| 1 | own | `GetDisplayName` | `0x141472e90` | `virtual const char*`<br>`GetDisplayName() const` |
| 2 | own | `OnPreInit` | `0x141473c20` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pDependencyRegistrar)` |
| 3 | own | `OnInit` | `0x141473ca0` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 4 | own | `OnTick` | `0x141474080` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 5 | own | `OnShutdown` | `0x1414741e0` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142f17ae8` · subobject +0x0 · 1 slots

COL `0x14329ba40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414753c0` | `CMainSystem::~CMainSystem` | yes |

### Vftable `0x142f17af8` · subobject +0x8 · 16 slots

COL `0x14329bb50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141475af0` | `CMainSystem::DeleteThis` | - |
| 1 | `0x141475db0` | `CMainSystem::IncRefCount` | - |
| 2 | `0x141475a30` | `CMainSystem::DecRefCount` | - |
| 3 | `0x141475d50` | `CMainSystem::GetRefCount` | - |
| 4 | `0x141476170` | `CMainSystem::TypeCast` | - |
| 5 | `0x141476120` | `CMainSystem::TypeCast` | - |
| 6 | `0x141475cd0` | `CMainSystem::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141475130` | `CMainSystem::~CMainSystem` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x141473c20` | `CMainSystem::OnPreInit` | yes |
| 12 | `0x141473ca0` | `CMainSystem::OnInit` | yes |
| 13 | `0x141474080` | `CMainSystem::OnTick` | yes |
| 14 | `0x1414741e0` | `CMainSystem::OnShutdown` | yes |
| 15 | `0x141472e90` | `CMainSystem::GetDisplayName` | yes |

Vftable symbol(s): `??_7CMainSystem@@6B?$TSingleton@VCMainSystem@@@@@`, `??_7CMainSystem@@6BISystemService@efd@@@`

## CManufactureManager

**class** · size 0x38 (pin) · bases `TSingleton<CManufactureManager>` (source) · vftable `0x142e2c658` · source `src/ms2/placeholder/cmanufacturemanager.h:19` · status partial

RTTI `CManufactureManager` · TD `0x143a76038` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cmanufacturemanager.h - PLACEHOLDER for CManufactureManager (RTTI .?AVCManufactureManager@@, 0x38 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CManufactureManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ManufactureMap` | `m_mapManufacture` | (CRBMap with block size 10) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CManufactureManager` | - | `virtual`<br>`~CManufactureManager()` |

### Vftable `0x142e2c658` · subobject +0x0 · 1 slots

COL `0x14326fe90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d51e00` | `CManufactureManager::~CManufactureManager` | yes |

Vftable symbol(s): `??_7CManufactureManager@@6B@`

## CMapCameraData

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142dd5ca8` · source `src/ms2/placeholder/mapcameradata.h:14` · status full

RTTI `CMapCameraData` · TD `0x143a6a938` · 1 RTTI vftables, 2 slots · 2 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | (ctor 2) |
| +0x1c | `float` | `m_distance` | "distance" (ctor 1200.0) |
| +0x20 | `float` | `m_vAngle` | "vAngle" (radians, ctor 50 degrees) |
| +0x24 | `float` | `m_hAngle` | "hAngle" (radians, ctor 45 degrees) |
| +0x28 | `float` | `m_zoomOutHeightOffset` | "zoomOutHeightOffset" (ctor 60.0) |
| +0x2c | `float` | `m_zoomInHeightOffset` | "zoomInHeightOffset" (ctor 95.0) |
| +0x30 | `bool` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMapCameraData` | `0x140ae8d10` | `virtual ~CMapCameraData(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140ae8d40` | `virtual void vfunc_1(`<br>`void* pParam)` |

### Vftable `0x142dd5ca8` · subobject +0x0 · 2 slots

COL `0x14325da48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae9330` | `CMapCameraData::~CMapCameraData` | yes |
| 1 | `0x140ae8d40` | `CMapCameraData::vfunc_1` | yes |

Vftable symbol(s): `??_7CMapCameraData@@6B@`

## CMarketBuyLimitProduct

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142d15a88` · source `src/ms2/placeholder/commonstructptred.h:56` · status full

RTTI `CMarketBuyLimitProduct` · TD `0x143a55500` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CMarketBuyLimitProduct (ctor 0x140269020, Reset 0x140269070, Write/Read 0x1402690a0/0x1402690f0).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_productId` |  |
| +0x1c | `int` | `m_count` |  |

### Vftable `0x142d15a88` · subobject +0x0 · 1 slots

COL `0x143229348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fc70` | `Unk_ScalarDeletingDtor` | - |

## CMasteryManager

**class** · size 0x8 (pin) · bases `TSingleton<CMasteryManager>` (source) · vftable `0x142de0508` · source `src/ms2/placeholder/cmasterymanager.h:11` · status partial

RTTI `CMasteryManager` · TD `0x143a6e0c0` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // cmasterymanager.h - PLACEHOLDER for CMasteryManager (RTTI .?AVCMasteryManager@@, 0x8 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMasteryManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMasteryManager` | `0x140b6d0b0` | `virtual ~CMasteryManager(`<br>`)` |

### Vftable `0x142de0508` · subobject +0x0 · 1 slots

COL `0x143261aa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b6ddf0` | `CMasteryManager::~CMasteryManager` | yes |

Vftable symbol(s): `??_7CMasteryManager@@6B@`

## CMatchPartyRecruit

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142d76480` · source `src/ms2/placeholder/cmatchpartyrecruit.h:6` · status partial

RTTI `CMatchPartyRecruit` · TD `0x143a61200` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `recruitId` |  |
| - | `int fieldId, category,` | `kind` |  |
| +0x30 | `CStringW` | `title` |  |
| - | `int minimumLevel, maximumLevel,` | `members` |  |
| - | `__int64 ownerId,` | `created` |  |
| +0x58 | `CStringW` | `ownerName` |  |
| - | `__int64` | `flags` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMatchPartyRecruit` | - | `virtual ~CMatchPartyRecruit(`<br>`)` |

### Vftable `0x142d76480` · subobject +0x0 · 1 slots

COL `0x1432439c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406950b0` | `CMatchPartyRecruit::~CMatchPartyRecruit` | yes |

Vftable symbol(s): `??_7CMatchPartyRecruit@@6B@`

## CMatchPartyRecruitSchCond

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d76470` · source `src/ms2/placeholder/cmatchpartyrecruit.h:33` · status partial

RTTI `CMatchPartyRecruitSchCond` · TD `0x143a61230` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int fieldId,` | `category` |  |
| - | `int` | `kind` | dword in the exe (Reset stores 0xc), sent<br>as a byte |
| - | `CStringW` | `text` |  |
| - | `int page,` | `pageSize` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMatchPartyRecruitSchCond` | `0x140694410` | `virtual`<br>`~CMatchPartyRecruitSchCond(`<br>`)` |

### Vftable `0x142d76470` · subobject +0x0 · 1 slots

COL `0x143243a40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406950f0` | `CMatchPartyRecruitSchCond::`<br>`~CMatchPartyRecruitSchCond` | yes |

Vftable symbol(s): `??_7CMatchPartyRecruitSchCond@@6B@`

## CMentoringMission

**class** · size 0x78 (pin) · bases `CQuest` (source) · vftable `0x142e30af0` (base subobject) · source `src/ms2/placeholder/questkinds.h:134` · status partial

RTTI `CMentoringMission` · TD `0x143a765e0` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CQuest` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMentoringMission` | `0x140d73490` | `virtual`<br>`~CMentoringMission()` |

### Vftable `0x142e30af0` · subobject +0x0 · 20 slots

COL `0x1432709c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d73840` | `CMentoringMission::~CMentoringMission` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x140d73960` | `CQuest::FUN_140d73960` | yes |
| 5 | `0x140d73950` | `CQuest::FUN_140d73950` | yes |
| 6 | `0x140d73970` | `CQuest::FUN_140d73970` | yes |
| 7 | `0x140d738e0` | `CQuest::FUN_140d738e0` | yes |
| 8 | `0x140d738c0` | `CQuest::FUN_140d738c0` | yes |
| 9 | `0x140d738d0` | `CQuest::FUN_140d738d0` | yes |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x140d73930` | `CMentoringMission::GetQuestType` | - |
| 16 | `0x1416c7960` | `CQuest::DecodeStart` | yes |
| 17 | `0x1416c7a60` | `CQuest::DecodeProgress` | yes |
| 18 | `0x1416c7bd0` | `CQuest::Complete` | yes |
| 19 | `0x140d734d0` | `CMentoringMission::ShowExpired` | - |

### Vftable `0x142e30b98` · subobject +0x18 · 11 slots

COL `0x143270a58` · cdOffset 0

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
| 8 | `0x140d734e0` | `CMentoringMission::FUN_1407447c0` | - |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CMentoringMission@@6BCPtred@@@`, `??_7CMentoringMission@@6BCQuestCommon@@@`

## CMeratMarketBasket

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142e2f798` · source `src/ms2/placeholder/cmeratmarketman.h:37` · status partial

RTTI `CMeratMarketMan` · TD `0x143a762e0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cmeratmarketman.h - PLACEHOLDER for CMeratMarketMan (RTTI .?AVCMeratMarketMan@@, 0x2e0 bytes) and CMeratMarketBasket

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CMeratMarketProduct>` | `m_spProduct` |  |
| +0x28 | `__int64` | `m_n28` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x34 | `bool` | `m_b34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMeratMarketBasket` | `0x140d61380` | `virtual`<br>`~CMeratMarketBasket()` |

### Vftable `0x142e2f798` · subobject +0x0 · 1 slots

COL `0x1432700c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d65f80` | `CMeratMarketBasket::~CMeratMarketBasket` | yes |

Vftable symbol(s): `??_7CMeratMarketBasket@@6B@`

## CMeratMarketMan

**class** · size 0x2e0 (pin) · bases `TSingleton<CMeratMarketMan>` (source) · vftable `0x142e2f718` · source `src/ms2/placeholder/cmeratmarketman.h:63` · status partial

RTTI `CMeratMarketMan` · TD `0x143a76310` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cmeratmarketman.h - PLACEHOLDER for CMeratMarketMan (RTTI .?AVCMeratMarketMan@@, 0x2e0 bytes) and CMeratMarketBasket

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMeratMarketMan>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `Unk_MeratProductMap` | `m_products` | every product seen, by<br>key |
| +0x68 | `ATL::CRBMap<unsigned`<br>`__int64, MS2Ptr<`<br>`CUgcCharBookMark> >` | `m_bookMarks` | by bookmark id |
| +0x98 | `ATL::CRBMap<unsigned`<br>`__int64, MS2Ptr<`<br>`CUgcMarketSeller> >` | `m_sellers` | by seller id |
| +0xc8 | `int` | `m_nSellerState` |  |
| +0xd0 | `__int64` | `m_nd0` |  |
| +0xd8 | `__int64` | `m_nd8` |  |
| +0xe0 | `__int64` | `m_ne0` |  |
| +0xe8 | `__int64` | `m_ne8` |  |
| +0xf0 | `__int64` | `m_nf0` |  |
| +0xf8 | `bool` | `m_bf8` |  |
| +0x100 | `Unk_MeratProductArray` | `m_100` |  |
| +0x120 | `Unk_MeratProductMap` | `m_120` |  |
| +0x150 | `Unk_MeratProductArray` | `m_150` |  |
| +0x170 | `Unk_MeratProductMap` | `m_170` |  |
| +0x1a0 | `__int64` | `m_n1a0` |  |
| +0x1a8 | `__int64` | `m_n1a8` |  |
| +0x1b0 | `__int64` | `m_n1b0` |  |
| +0x1b8 | `int` | `m_n1b8` |  |
| +0x1bc | `int` | `m_n1bc` |  |
| +0x1c0 | `int` | `m_n1c0` |  |
| +0x1c4 | `int` | `m_n1c4` | 7 (days) |
| +0x1c8 | `void*` | `m_p1c8` | (not set by the ctor) |
| +0x1d0 | `ATL::CAtlArray<`<br>`MS2Ptr<`<br>`CMeratMarketBasket> >` | `m_basket` |  |
| +0x1f0 | `bool` | `m_b1f0` |  |
| +0x1f8 | `Unk_MeratProductMap` | `m_1f8` |  |
| +0x228 | `Unk_MeratProductArray` | `m_228` |  |
| +0x248 | `Unk_MeratProductArray` | `m_248` |  |
| +0x268 | `int` | `m_nFlags` |  |
| +0x270 | `Unk_MeratProductArray` | `m_270` |  |
| +0x290 | `Unk_MeratProductListMap` | `m_lists` |  |
| +0x2a0 | `int` | `m_n2a0` |  |
| +0x2a4 | `int` | `m_n2a4` |  |
| +0x2a8 | `int` | `m_n2a8` |  |
| +0x2b0 | `ATL::CAtlArray<`<br>`MS2Ptr<CPendingBuyBase>`<br>`>` | `m_pending` | purchases waiting for<br>the server |
| +0x2d0 | `CStringW` | `m_str2d0` |  |
| +0x2d8 | `bool` | `m_b2d8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMeratMarketMan` | `0x140d53da0` | `virtual ~CMeratMarketMan(`<br>`)` |

### Vftable `0x142e2f718` · subobject +0x0 · 1 slots

COL `0x143270250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d66000` | `CMeratMarketMan::~CMeratMarketMan` | yes |

Vftable symbol(s): `??_7CMeratMarketMan@@6B@`

## CMeratMarketPacket

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/cmeratmarketpacket.h:5` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `struct` | `BuyPacket` | meratmarketbasketinfo.h |
| - | `struct` | `ErrorPacket` | meratmarketbasketinfo.h |

*Nested types:* `UgcAddProductBase`, `UgcAddProduct`, `UgcResaleProduct`

## CMeratMarketSchCond

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d782e8` · source `src/ms2/placeholder/cmeratmarketschcond.h:16` · status partial

RTTI `name` · TD `0x143a61438` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cmeratmarketschcond.h - PLACEHOLDER for CMeratMarketSchCond (RTTI name; methods recovered in

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` |  |
| +0x1c | `int` | `m_1c` |  |
| +0x20 | `int` | `m_20` |  |
| +0x24 | `int` | `m_24` |  |
| +0x28 | `CStringW` | `m_str` |  |
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `int` | `m_48` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMeratMarketSchCond` | `0x1406a3580` | `virtual`<br>`~CMeratMarketSchCond(`<br>`)` |

### Vftable `0x142d782e8` · subobject +0x0 · 1 slots

COL `0x143243f78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406a9410` | `CMeratMarketSchCond::~CMeratMarketSchCond` | yes |

Vftable symbol(s): `??_7CMeratMarketSchCond@@6B@`

## CMesoMarketMan

**class** · size 0xf8 (pin) · bases `TSingleton<CMesoMarketMan>` (source) · vftable `0x142e30368` · source `src/ms2/placeholder/cmesomarketman.h:56` · status partial

RTTI `CMesoMarketMan` · TD `0x143a764c0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cmesomarketman.h - PLACEHOLDER for CMesoMarketMan (RTTI .?AVCMesoMarketMan@@, 0xf8 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMesoMarketMan>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `ProductMap` | `m_mapMarket` | the market page by product id |
| +0x68 | `ProductArray` | `m_arrMarket` | the market page in server<br>order |
| +0x88 | `ProductMap` | `m_mapOwn` | the own listing by product id |
| +0xb8 | `int` | `m_nOwn` |  |
| +0xbc | `int` | `m_nBuy` |  |
| +0xc0 | `Unk_MesoLimits` | `m_limits` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMesoMarketMan` | `0x140d6e380` | `virtual ~CMesoMarketMan(`<br>`)` |

### Vftable `0x142e30368` · subobject +0x0 · 1 slots

COL `0x1432705d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d70c60` | `CMesoMarketMan::~CMesoMarketMan` | yes |

Vftable symbol(s): `??_7CMesoMarketMan@@6B@`

## CMesoMarketProductCli

**class** · size 0x58 (pin) · bases `CMesoMarketProduct` (source) · vftable `0x142e30348` · source `src/ms2/placeholder/cmesomarketman.h:22` · status full

RTTI `CMesoMarketProductCli` · TD `0x143a76490` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMesoMarketProduct` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e30348` · subobject +0x0 · 1 slots

COL `0x143270548` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d70ca0` | `CMesoMarketProductCli::`<br>`~CMesoMarketProductCli` | - |

Vftable symbol(s): `??_7CMesoMarketProductCli@@6B@`

## CMicroGameManagerCli

**class** · size 0x8 (pin) · bases `TSingleton<CMicroGameManagerCli>` (source) · vftable `0x142de1f60` · source `src/ms2/placeholder/cmicrogamemanagercli.h:10` · status partial

RTTI `CMicroGameManagerCli` · TD `0x143a6e408` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // cmicrogamemanagercli.h - PLACEHOLDER for CMicroGameManagerCli (RTTI .?AVCMicroGameManagerCli@@, 0x8 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMicroGameManagerCli>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMicroGameManagerCli` | - | `virtual`<br>`~CMicroGameManagerCli()` |

### Vftable `0x142de1f60` · subobject +0x0 · 1 slots

COL `0x143261f10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b76d50` | `CMicroGameManagerCli::~CMicroGameManagerCli` | yes |

Vftable symbol(s): `??_7CMicroGameManagerCli@@6B@`

## CMS2DefaultSurfaceCreator

**class** · size 0x8 (pin) · bases `ecr::IDefaultSurfaceCreator` (source) · vftable `0x142f1f7e0` · source `src/ms2/placeholder/cms2defaultsurfacecreator.h:9` · status partial

RTTI `CMS2DefaultSurfaceCreator` · TD `0x143a8c288` · 1 RTTI vftables, 2 slots · flags: assumed-names, no-fields, rtti-vftables

> // cms2defaultsurfacecreator.h - PLACEHOLDER for CMS2DefaultSurfaceCreator (RTTI .?AVCMS2DefaultSurfaceCreator@@, base

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::`<br>`IDefaultSurfaceCreator` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `CreateDefaultSurface` | - | `virtual bool`<br>`CreateDefaultSurface(`<br>`ecr::RenderService*`<br>`pRenderService, const`<br>`efd::ColorA& color)` |
| 1 | own | `~CMS2DefaultSurfaceCreator` | - | `virtual`<br>`~CMS2DefaultSurfaceCreator(`<br>`)` |

### Vftable `0x142f1f7e0` · subobject +0x0 · 2 slots

COL `0x14329dc70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414b24e0` | `CMS2DefaultSurfaceCreator::`<br>`CreateDefaultSurface` | yes |
| 1 | `0x1414b3520` | `CMS2DefaultSurfaceCreator::`<br>`~CMS2DefaultSurfaceCreator` | yes |

Vftable symbol(s): `??_7CMS2DefaultSurfaceCreator@@6B@`

## CMS2JavascriptHandler

**class** · size 0x28 (pin) · bases `CefV8Handler` (source) · vftable `0x142f208a8` (base subobject) · source `src/ms2/placeholder/cms2javascripthandler.h:10` · status partial

RTTI `CMS2JavascriptHandler` · TD `0x143a8c460` · 2 RTTI vftables, 5 slots · flags: assumed-names, vtable-base-only, no-fields, rtti-vftables

> // cms2javascripthandler.h - PLACEHOLDER for CMS2JavascriptHandler (RTTI .?AVCMS2JavascriptHandler@@, 0x28 bytes: `new` in

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefV8Handler` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMS2JavascriptHandler` | `0x1414bc7a0` | `virtual`<br>`~CMS2JavascriptHandler(`<br>`)` |

### Vftable `0x142f208a8` · subobject +0x0 · 1 slots

COL `0x14329e1a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414bc820` | `CMS2JavascriptHandler::Execute` | - |

### Vftable `0x142f208b8` · subobject +0x20 · 4 slots

COL `0x14329e228` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414bf94c` | `CMS2JavascriptHandler::AddRef` | - |
| 1 | `0x1414bfa00` | `CMS2JavascriptHandler::Release` | - |
| 2 | `0x1414bf9d0` | `CMS2JavascriptHandler::HasOneRef` | - |
| 3 | `0x1414bf8a0` | `CMS2JavascriptHandler::`<br>`~CMS2JavascriptHandler` | yes |

Vftable symbol(s): `??_7CMS2JavascriptHandler@@6BCefV8Handler@@@`, `??_7CMS2JavascriptHandler@@6BCefBaseRefCounted@@@`

## CMsTime

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/mstime.h:25` · status full

flags: assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__time64_t` | `m_time` |  |
| +0x08 | `bool` | `m_bLocal` |  |
| static | `bool` | `s_bTimeZoneSet` |  |
| static | `int` | `s_nZoneSeconds` |  |
| static | `int` | `s_nDstHours` |  |

## CMyCharacter

**class** · size 0x98 (pin) · vftable unknown · source `src/ms2/placeholder/cmycharacter.h:22` · status full

flags: assumed-names

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `MS2Ptr<DungeonRecordManagerCli>` | `m_spRecord` |  |
| +0x10 | `MS2Ptr<RoomStageDungeonCli>` | `m_spStage` |  |
| +0x20 | `__int64` | `m_nExpire` |  |
| +0x28 | `ATL::CAtlMap<int, __int64>` | `m_times` |  |
| +0x70 | `std::map<unsigned long, unsigned>` | `m_states` |  |
| +0x80 | `MS2Ptr<CChatEmoticonCli>` | `m_spChatEmoticon` |  |
| +0x90 | `Unk_UserProxyBits` | `m_titles` |  |

## CNAPlatformProxy

**class** · size 0xd8 (pin) · bases `CPlatformProxy` (source) · vftable `0x142da61d0` · source `src/ms2/placeholder/cplatformproxy.h:202` · status partial

RTTI `CNAPlatformProxy` · TD `0x143a67680` · 1 RTTI vftables, 69 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPlatformProxy` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_28` |  |
| - | `CString m_30,` | `m_38` |  |
| - | `float` | `m_40` |  |
| - | `__int64` | `m_48` |  |
| - | `int` | `m_50` |  |
| - | `CString m_58, m_60, m_68,` | `m_70` |  |
| - | `__int64 m_78, m_80,` | `m_88` |  |
| - | `int` | `m_90` |  |
| - | `__int64` | `m_98` |  |
| - | `CString` | `m_a0` |  |
| - | `CLockCriticalSection` | `m_lock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNAPlatformProxy` | - | `virtual ~CNAPlatformProxy()`<br>`= default` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`CPlatformProxy *p)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`COutputStream &s)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`CInputStream &s)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`COutputStream &s)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`CInPacket &p)` |
| 8 | own | `vfunc_8` | - | `virtual __int64 vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(__int64`<br>`p)` |
| 10 | own | `vfunc_10` | - | `virtual CString vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(CString`<br>`p)` |
| 18 | own | `vfunc_18` | - | `virtual __int64 vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(__int64`<br>`p)` |
| 40 | own | `vfunc_40` | - | `virtual CString vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41(CString`<br>`p)` |
| 42 | own | `vfunc_42` | - | `virtual float vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43(float`<br>`p)` |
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
| 58 | own | `vfunc_58` | - | `virtual CString vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(CString`<br>`p)` |
| 60 | own | `vfunc_60` | - | `virtual int vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61(int p)` |
| 62 | own | `vfunc_62` | - | `virtual CString vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63(const`<br>`CString &p)` |
| 64 | own | `vfunc_64` | - | `virtual CString vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65(const`<br>`CString &p)` |
| 66 | own | `vfunc_66` | - | `virtual CString vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67(const`<br>`CString &p)` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |

### Vftable `0x142da61d0` · subobject +0x0 · 69 slots

COL `0x1432511e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f2a70` | `CNAPlatformProxy::~CNAPlatformProxy` | yes |
| 1 | `0x1408e87b0` | `CNAPlatformProxy::vfunc_1` | yes |
| 2 | `0x1408e8a60` | `CNAPlatformProxy::vfunc_2` | yes |
| 3 | `0x1408e8d60` | `CNAPlatformProxy::vfunc_3` | yes |
| 4 | `0x1408e9090` | `CNAPlatformProxy::vfunc_4` | yes |
| 5 | `0x1408e9380` | `CNAPlatformProxy::vfunc_5` | yes |
| 6 | `0x1408e9440` | `CNAPlatformProxy::vfunc_6` | yes |
| 7 | `0x1408f4660` | `CPlatformProxy::vfunc_7` | yes |
| 8 | `0x1408f3800` | `CNAPlatformProxy::vfunc_8` | yes |
| 9 | `0x1408f4490` | `CNAPlatformProxy::vfunc_9` | yes |
| 10 | `0x1408f3700` | `CNAPlatformProxy::vfunc_10` | yes |
| 11 | `0x1408f4390` | `CNAPlatformProxy::vfunc_11` | yes |
| 12 | `0x1408f35d0` | `CPlatformProxy::vfunc_12` | yes |
| 13 | `0x1408f4280` | `CPlatformProxy::vfunc_13` | yes |
| 14 | `0x1408f3560` | `CPlatformProxy::vfunc_14` | yes |
| 15 | `0x1408f4230` | `CPlatformProxy::vfunc_15` | yes |
| 16 | `0x1408f3830` | `CPlatformProxy::vfunc_16` | yes |
| 17 | `0x1408f44f0` | `CPlatformProxy::vfunc_17` | yes |
| 18 | `0x1408f3520` | `CNAPlatformProxy::vfunc_18` | yes |
| 19 | `0x1408f41c0` | `CNAPlatformProxy::vfunc_19` | yes |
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
| 40 | `0x1408f2f50` | `CNAPlatformProxy::vfunc_40` | yes |
| 41 | `0x1408f3b10` | `CNAPlatformProxy::vfunc_41` | yes |
| 42 | `0x1408f3020` | `CNAPlatformProxy::vfunc_42` | yes |
| 43 | `0x1408f3bb0` | `CNAPlatformProxy::vfunc_43` | yes |
| 44 | `0x1408f30a0` | `CNAPlatformProxy::vfunc_44` | yes |
| 45 | `0x1408f3c20` | `CNAPlatformProxy::vfunc_45` | yes |
| 46 | `0x1408f3120` | `CNAPlatformProxy::vfunc_46` | yes |
| 47 | `0x1408f3c90` | `CNAPlatformProxy::vfunc_47` | yes |
| 48 | `0x1408f3870` | `CNAPlatformProxy::vfunc_48` | yes |
| 49 | `0x1408f4530` | `CNAPlatformProxy::vfunc_49` | yes |
| 50 | `0x1408f32b0` | `CNAPlatformProxy::vfunc_50` | yes |
| 51 | `0x1408f3f20` | `CNAPlatformProxy::vfunc_51` | yes |
| 52 | `0x1408f3840` | `CNAPlatformProxy::vfunc_52` | yes |
| 53 | `0x1408f4500` | `CNAPlatformProxy::vfunc_53` | yes |
| 54 | `0x1408f3140` | `CNAPlatformProxy::vfunc_54` | yes |
| 55 | `0x1408f3d00` | `CNAPlatformProxy::vfunc_55` | yes |
| 56 | `0x1408f3170` | `CNAPlatformProxy::vfunc_56` | yes |
| 57 | `0x1408f3d30` | `CNAPlatformProxy::vfunc_57` | yes |
| 58 | `0x1408e9530` | `CNAPlatformProxy::vfunc_58` | yes |
| 59 | `0x1408f4010` | `CNAPlatformProxy::vfunc_59` | yes |
| 60 | `0x1408f34e0` | `CNAPlatformProxy::vfunc_60` | yes |
| 61 | `0x1408f4150` | `CNAPlatformProxy::vfunc_61` | yes |
| 62 | `0x1408f3940` | `CNAPlatformProxy::vfunc_62` | yes |
| 63 | `0x1408f45d0` | `CNAPlatformProxy::vfunc_63` | yes |
| 64 | `0x1408f3990` | `CNAPlatformProxy::vfunc_64` | yes |
| 65 | `0x1408f4600` | `CNAPlatformProxy::vfunc_65` | yes |
| 66 | `0x1408f39e0` | `CNAPlatformProxy::vfunc_66` | yes |
| 67 | `0x1408f4630` | `CNAPlatformProxy::vfunc_67` | yes |
| 68 | `0x1408f2c50` | `CNAPlatformProxy::vfunc_68` | yes |

Vftable symbol(s): `??_7CNAPlatformProxy@@6B@`

## CNMAddCategoryFunc

**class** · size 0x60 (pin) · bases `CNMFunc` (source) · vftable `0x142f3df28` · source `src/ms2/placeholder/nmobjects.h:781` · status partial

RTTI `CNMAddCategoryFunc` · TD `0x143a8f140` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NMKey64` | `m_30` |  |
| +0x38 | `char` | `m_38[0x20]` |  |
| +0x58 | `int` | `m_58` |  |
| +0x5c | `int` | `m_5c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMAddCategoryFunc` | - | `virtual ~CNMAddCategoryFunc(`<br>`) = default` |

### Vftable `0x142f3df28` · subobject +0x0 · 9 slots

COL `0x1432a5160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4850` | `NMScalarDelete_1415f4850` | - |
| 1 | `0x141589030` | `CNMAddCategoryFunc::Encode` | - |
| 2 | `0x141588f70` | `CNMAddCategoryFunc::EncodeFramed` | - |
| 3 | `0x141588fd0` | `CNMAddCategoryFunc::EncodeDispatch` | - |
| 4 | `0x1415891d0` | `CNMAddCategoryFunc::Decode` | - |
| 5 | `0x1415890e0` | `CNMAddCategoryFunc::DecodeFramed` | - |
| 6 | `0x141589170` | `CNMAddCategoryFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa390` | `CNMAddCategoryFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMAddCategoryFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:225`

## CNMAddFriendToCategoryFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ddd8` · source `src/ms2/placeholder/nmobjects.h:803` · status partial

RTTI `CNMAddFriendToCategoryFunc` · TD `0x143a8f0a0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMAddFriendToCategoryFunc` | - | `virtual`<br>`~CNMAddFriendToCategoryFunc(`<br>`) = default` |

### Vftable `0x142f3ddd8` · subobject +0x0 · 9 slots

COL `0x1432a4fc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4890` | `NMScalarDelete_1415f4890` | - |
| 1 | `0x1415881a0` | `CNMAddFriendToCategoryFunc::Encode` | - |
| 2 | `0x1415880e0` | `CNMAddFriendToCategoryFunc::EncodeFramed` | - |
| 3 | `0x141588140` | `CNMAddFriendToCategoryFunc::EncodeDispatch` | - |
| 4 | `0x141588370` | `CNMAddFriendToCategoryFunc::Decode` | - |
| 5 | `0x141588280` | `CNMAddFriendToCategoryFunc::DecodeFramed` | - |
| 6 | `0x141588310` | `CNMAddFriendToCategoryFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa3a0` | `CNMAddFriendToCategoryFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMAddFriendToCategoryFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:229`

## CNMAppendRejectedUserFunc

**class** · size 0xf8 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e430` · source `src/ms2/placeholder/nmobjects.h:824` · status partial

RTTI `CNMAppendRejectedUserFunc` · TD `0x143a8f390` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMAppendRejectedUserFunc` | - | `virtual`<br>`~CNMAppendRejectedUserFunc(`<br>`) = default` |

### Vftable `0x142f3e430` · subobject +0x0 · 9 slots

COL `0x1432a57c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f48d0` | `NMScalarDelete_1415f48d0` | - |
| 1 | `0x14158c570` | `CNMAppendRejectedUserFunc::Encode` | - |
| 2 | `0x14158c4b0` | `CNMAppendRejectedUserFunc::EncodeFramed` | - |
| 3 | `0x14158c510` | `CNMAppendRejectedUserFunc::EncodeDispatch` | - |
| 4 | `0x14158c6e0` | `CNMAppendRejectedUserFunc::Decode` | - |
| 5 | `0x14158c5f0` | `CNMAppendRejectedUserFunc::DecodeFramed` | - |
| 6 | `0x14158c680` | `CNMAppendRejectedUserFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa3b0` | `CNMAppendRejectedUserFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMAppendRejectedUserFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:233`

## CNMAttachToNMCOServerFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f3cd50` · source `src/ms2/placeholder/nmobjects.h:843` · status partial

RTTI `CNMAttachToNMCOServerFunc` · TD `0x143a8e940` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMAttachToNMCOServerFunc` | - | `virtual`<br>`~CNMAttachToNMCOServerFunc(`<br>`) = default` |

### Vftable `0x142f3cd50` · subobject +0x0 · 9 slots

COL `0x1432a3a88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4910` | `NMScalarDelete_1415f4910` | - |
| 1 | `0x14157e0b0` | `CNMAttachToNMCOServerFunc::Encode` | - |
| 2 | `0x14157dff0` | `CNMAttachToNMCOServerFunc::EncodeFramed` | - |
| 3 | `0x14157e050` | `CNMAttachToNMCOServerFunc::EncodeDispatch` | - |
| 4 | `0x14157e250` | `CNMAttachToNMCOServerFunc::Decode` | - |
| 5 | `0x14157e160` | `CNMAttachToNMCOServerFunc::DecodeFramed` | - |
| 6 | `0x14157e1f0` | `CNMAttachToNMCOServerFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa3c0` | `CNMAttachToNMCOServerFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMAttachToNMCOServerFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:237`

## CNMAttendanceEventEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f43120` · source `src/ms2/placeholder/nmobjects.h:867` · status partial

TD `0x143a91498` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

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
| 0 | own | `~CNMAttendanceEventEvent` | - | `virtual`<br>`~CNMAttendanceEventEvent(`<br>`) = default` |

### Vftable `0x142f43120` · subobject +0x0 · 12 slots

COL `0x1432ab318` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4950` | `NMScalarDelete_1415f4950` | - |
| 1 | `0x1415bf3d0` | `FUN_1415bf3d0` | - |
| 2 | `0x1415bf310` | `FUN_1415bf310` | - |
| 3 | `0x1415bf370` | `FUN_1415bf370` | - |
| 4 | `0x1415bf530` | `FUN_1415bf530` | - |
| 5 | `0x1415bf440` | `FUN_1415bf440` | - |
| 6 | `0x1415bf4d0` | `FUN_1415bf4d0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa3d0` | `CNMAttendanceEventEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:241`

## CNMAuthConnectionClosedEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f41fb0` · source `src/ms2/placeholder/nmobjects.h:878` · status partial

RTTI `CNMAuthConnectionClosedEvent` · TD `0x143a90dd0` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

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
| 0 | own | `~CNMAuthConnectionClosedEvent` | - | `virtual`<br>`~CNMAuthConnectionClosedEvent(`<br>`) = default` |

### Vftable `0x142f41fb0` · subobject +0x0 · 12 slots

COL `0x1432aa190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4990` | `NMScalarDelete_1415f4990` | - |
| 1 | `0x1415b60c0` | `CNMAuthConnectionClosedEvent::Encode` | - |
| 2 | `0x1415b6000` | `CNMAuthConnectionClosedEvent::EncodeFramed` | - |
| 3 | `0x1415b6060` | `CNMAuthConnectionClosedEvent::`<br>`EncodeDispatch` | - |
| 4 | `0x1415b6210` | `CNMAuthConnectionClosedEvent::Decode` | - |
| 5 | `0x1415b6120` | `CNMAuthConnectionClosedEvent::DecodeFramed` | - |
| 6 | `0x1415b61b0` | `CNMAuthConnectionClosedEvent::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa3e0` | `CNMAuthConnectionClosedEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMAuthConnectionClosedEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:996`

## CNMAuthSecondaryConnectionClosedEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f42038` · source `src/ms2/placeholder/nmobjects.h:899` · status partial

RTTI `CNMAuthSecondaryConnectionClosedEvent` · TD `0x143a90e08` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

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
| 0 | own | `~CNMAuthSecondaryConnectio`<br>`nClosedEvent` | - | `virtual`<br>`~CNMAuthSecondaryConnectio`<br>`nClosedEvent() = default` |

### Vftable `0x142f42038` · subobject +0x0 · 12 slots

COL `0x1432aa218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f49d0` | `NMScalarDelete_1415f49d0` | - |
| 1 | `0x1415b63f0` | `CNMAuthSecondaryConnectionClosedEvent::`<br>`Encode` | - |
| 2 | `0x1415b6330` | `CNMAuthSecondaryConnectionClosedEvent::`<br>`EncodeFramed` | - |
| 3 | `0x1415b6390` | `CNMAuthSecondaryConnectionClosedEvent::`<br>`EncodeDispatch` | - |
| 4 | `0x1415b6540` | `CNMAuthSecondaryConnectionClosedEvent::`<br>`Decode` | - |
| 5 | `0x1415b6450` | `CNMAuthSecondaryConnectionClosedEvent::`<br>`DecodeFramed` | - |
| 6 | `0x1415b64e0` | `CNMAuthSecondaryConnectionClosedEvent::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa3f0` | `CNMAuthSecondaryConnectionClosedEvent::`<br>`vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMAuthSecondaryConnectionClosedEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1000`

## CNMAvatarFullInfo

**class** · size 0x10 (pin) · bases `CNMAvatarItemInfo` (source) · vftable `0x142f3bda8` · source `src/ms2/placeholder/nmfunc.h:154` · status partial

RTTI `CNMAvatarFullInfo` · TD `0x143a8e058` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMAvatarItemInfo` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMAvatarFullInfo` | `0x1415ec2e0` | `virtual`<br>`~CNMAvatarFullInfo() =`<br>`default` |

### Vftable `0x142f3bda8` · subobject +0x0 · 8 slots

COL `0x1432a1fa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4a10` | `NMScalarDelete_1415f4a10` | - |
| 1 | `0x14156cf60` | `CNMAvatarFullInfo::Encode` | - |
| 2 | `0x14156cea0` | `CNMAvatarFullInfo::EncodeFramed` | - |
| 3 | `0x14156cf00` | `CNMAvatarFullInfo::EncodeDispatch` | - |
| 4 | `0x14156d0f0` | `CNMAvatarFullInfo::Decode` | - |
| 5 | `0x14156d000` | `CNMAvatarFullInfo::DecodeFramed` | - |
| 6 | `0x14156d090` | `CNMAvatarFullInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMAvatarFullInfo@@6B@`

## CNMAvatarItemInfo

**class** · size 0x10 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3bd60` · source `src/ms2/placeholder/nmfunc.h:136` · status partial

RTTI `CNMAvatarItemInfo` · TD `0x143a8e030` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMAvatarItemInfo` | `0x1415ec300` | `virtual`<br>`~CNMAvatarItemInfo() =`<br>`default` |

### Vftable `0x142f3bd60` · subobject +0x0 · 8 slots

COL `0x1432a1f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4a50` | `NMScalarDelete_1415f4a50` | - |
| 1 | `0x14156cca0` | `CNMAvatarItemInfo::Encode` | - |
| 2 | `0x14156cbe0` | `CNMAvatarItemInfo::EncodeFramed` | - |
| 3 | `0x14156cc40` | `CNMAvatarItemInfo::EncodeDispatch` | - |
| 4 | `0x14156cde0` | `CNMAvatarItemInfo::Decode` | - |
| 5 | `0x14156ccf0` | `CNMAvatarItemInfo::DecodeFramed` | - |
| 6 | `0x14156cd80` | `CNMAvatarItemInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMAvatarItemInfo@@6B@`

## CNMBlockFriendFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3dc98` · source `src/ms2/placeholder/nmobjects.h:920` · status partial

RTTI `CNMBlockFriendFunc` · TD `0x143a8f010` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMBlockFriendFunc` | - | `virtual ~CNMBlockFriendFunc(`<br>`) = default` |

### Vftable `0x142f3dc98` · subobject +0x0 · 9 slots

COL `0x1432a4e30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4a90` | `NMScalarDelete_1415f4a90` | - |
| 1 | `0x1415874a0` | `CNMBlockFriendFunc::Encode` | - |
| 2 | `0x1415873e0` | `CNMBlockFriendFunc::EncodeFramed` | - |
| 3 | `0x141587440` | `CNMBlockFriendFunc::EncodeDispatch` | - |
| 4 | `0x141587650` | `CNMBlockFriendFunc::Decode` | - |
| 5 | `0x141587560` | `CNMBlockFriendFunc::DecodeFramed` | - |
| 6 | `0x1415875f0` | `CNMBlockFriendFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa400` | `CNMBlockFriendFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMBlockFriendFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:245`

## CNMBringForwardStandAloneMsgFunc

**class** · size 0x430 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ce30` · source `src/ms2/placeholder/nmfunc.h:1092` · status partial

RTTI `CNMBringForwardStandAloneMsgFunc` · TD `0x143a8e9a8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_szName[0x400]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMBringForwardStandAloneMsgFunc` | - | `virtual`<br>`~CNMBringForwardStandAloneMsgFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3ce30` · subobject +0x0 · 9 slots

COL `0x1432a3b98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4ad0` | `NMScalarDelete_1415f4ad0` | - |
| 1 | `0x14157e7e0` | `CNMBringForwardStandAloneMsgFunc::Encode` | - |
| 2 | `0x14157e720` | `CNMBringForwardStandAloneMsgFunc::`<br>`EncodeFramed` | - |
| 3 | `0x14157e780` | `CNMBringForwardStandAloneMsgFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x14157e920` | `CNMBringForwardStandAloneMsgFunc::Decode` | - |
| 5 | `0x14157e830` | `CNMBringForwardStandAloneMsgFunc::`<br>`DecodeFramed` | - |
| 6 | `0x14157e8c0` | `CNMBringForwardStandAloneMsgFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa410` | `CNMBringForwardStandAloneMsgFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMBringForwardStandAloneMsgFunc@@6B@`

## CNMCateFriendInfo

**class** · size 0x58 (pin) · bases `CNMCategoryInfo` (source) · vftable `0x142f3c0e8` · source `src/ms2/placeholder/nmfunc.h:353` · status partial

RTTI `CNMCateFriendInfo` · TD `0x143a8e200` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMCategoryInfo` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `std::vector<CNMFriendInfo>` | `m_aFriends` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCateFriendInfo` | `0x1415ec950` | `virtual`<br>`~CNMCateFriendInfo() =`<br>`default` |

### Vftable `0x142f3c0e8` · subobject +0x0 · 8 slots

COL `0x1432a24d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5390` | `NMScalarDelete_1415f5390` | - |
| 1 | `0x14156fcd0` | `CNMCateFriendInfo::Encode` | - |
| 2 | `0x14156fc10` | `CNMCateFriendInfo::EncodeFramed` | - |
| 3 | `0x14156fc70` | `CNMCateFriendInfo::EncodeDispatch` | - |
| 4 | `0x14156fec0` | `CNMCateFriendInfo::Decode` | - |
| 5 | `0x14156fdd0` | `CNMCateFriendInfo::DecodeFramed` | - |
| 6 | `0x14156fe60` | `CNMCateFriendInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMCateFriendInfo@@6B@`

## CNMCategoryInfo

**class** · size 0x40 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c0a0` · source `src/ms2/placeholder/nmfunc.h:329` · status partial

RTTI `CNMCategoryInfo` · TD `0x143a8e158` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `NMKey64` | `m_14` |  |
| +0x1c | `char` | `m_1c[0x20]` |  |
| +0x3c | `unsigned char` | `m_3c` |  |
| +0x3d | `unsigned char` | `m_3d` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCategoryInfo` | `0x1415ec980` | `virtual ~CNMCategoryInfo(`<br>`) = default` |

### Vftable `0x142f3c0a0` · subobject +0x0 · 8 slots

COL `0x1432a22c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f53d0` | `NMScalarDelete_1415f53d0` | - |
| 1 | `0x14156f930` | `CNMCategoryInfo::Encode` | - |
| 2 | `0x14156f870` | `CNMCategoryInfo::EncodeFramed` | - |
| 3 | `0x14156f8d0` | `CNMCategoryInfo::EncodeDispatch` | - |
| 4 | `0x14156fad0` | `CNMCategoryInfo::Decode` | - |
| 5 | `0x14156f9e0` | `CNMCategoryInfo::DecodeFramed` | - |
| 6 | `0x14156fa70` | `CNMCategoryInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMCategoryInfo@@6B@`

## CNMChangeCategoryAllowTypeFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e0d8` · source `src/ms2/placeholder/nmobjects.h:1352` · status partial

RTTI `CNMChangeCategoryAllowTypeFunc` · TD `0x143a8f208` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMChangeCategoryAllowTypeFunc` | - | `virtual`<br>`~CNMChangeCategoryAllowTypeFunc(`<br>`) = default` |

### Vftable `0x142f3e0d8` · subobject +0x0 · 9 slots

COL `0x1432a5380` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5410` | `NMScalarDelete_1415f5410` | - |
| 1 | `0x141589fc0` | `CNMChangeCategoryAllowTypeFunc::Encode` | - |
| 2 | `0x141589f00` | `CNMChangeCategoryAllowTypeFunc::`<br>`EncodeFramed` | - |
| 3 | `0x141589f60` | `CNMChangeCategoryAllowTypeFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x14158a140` | `CNMChangeCategoryAllowTypeFunc::Decode` | - |
| 5 | `0x14158a050` | `CNMChangeCategoryAllowTypeFunc::`<br>`DecodeFramed` | - |
| 6 | `0x14158a0e0` | `CNMChangeCategoryAllowTypeFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa610` | `CNMChangeCategoryAllowTypeFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeCategoryAllowTypeFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:373`

## CNMChangeCategoryNameFunc

**class** · size 0x58 (pin) · bases `CNMFunc` (source) · vftable `0x142f3dff8` · source `src/ms2/placeholder/nmobjects.h:1374` · status partial

RTTI `CNMChangeCategoryNameFunc` · TD `0x143a8f1a0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `char` | `m_34[0x20]` |  |
| +0x54 | `int` | `m_54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChangeCategoryNameFunc` | - | `virtual`<br>`~CNMChangeCategoryNameFunc(`<br>`) = default` |

### Vftable `0x142f3dff8` · subobject +0x0 · 9 slots

COL `0x1432a5270` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5450` | `NMScalarDelete_1415f5450` | - |
| 1 | `0x141589810` | `CNMChangeCategoryNameFunc::Encode` | - |
| 2 | `0x141589750` | `CNMChangeCategoryNameFunc::EncodeFramed` | - |
| 3 | `0x1415897b0` | `CNMChangeCategoryNameFunc::EncodeDispatch` | - |
| 4 | `0x141589990` | `CNMChangeCategoryNameFunc::Decode` | - |
| 5 | `0x1415898a0` | `CNMChangeCategoryNameFunc::DecodeFramed` | - |
| 6 | `0x141589930` | `CNMChangeCategoryNameFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa620` | `CNMChangeCategoryNameFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeCategoryNameFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:377`

## CNMChangeCategoryPropertyFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e068` · source `src/ms2/placeholder/nmobjects.h:1395` · status partial

RTTI `CNMChangeCategoryPropertyFunc` · TD `0x143a8f1d0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMChangeCategoryPropertyFunc` | - | `virtual`<br>`~CNMChangeCategoryPropertyFunc(`<br>`) = default` |

### Vftable `0x142f3e068` · subobject +0x0 · 9 slots

COL `0x1432a52f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5490` | `NMScalarDelete_1415f5490` | - |
| 1 | `0x141589bf0` | `CNMChangeCategoryPropertyFunc::Encode` | - |
| 2 | `0x141589b30` | `CNMChangeCategoryPropertyFunc::EncodeFramed` | - |
| 3 | `0x141589b90` | `CNMChangeCategoryPropertyFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x141589d70` | `CNMChangeCategoryPropertyFunc::Decode` | - |
| 5 | `0x141589c80` | `CNMChangeCategoryPropertyFunc::DecodeFramed` | - |
| 6 | `0x141589d10` | `CNMChangeCategoryPropertyFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa630` | `CNMChangeCategoryPropertyFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeCategoryPropertyFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:381`

## CNMChangeConfigFunc

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d3a0` · source `src/ms2/placeholder/nmobjects.h:1435` · status partial

RTTI `CNMChangeConfigFunc` · TD `0x143a8ec18` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMChangeConfigFunc` | - | `virtual`<br>`~CNMChangeConfigFunc() =`<br>`default` |

### Vftable `0x142f3d3a0` · subobject +0x0 · 9 slots

COL `0x1432a4280` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f54d0` | `NMScalarDelete_1415f54d0` | - |
| 1 | `0x141581eb0` | `CNMChangeConfigFunc::Encode` | - |
| 2 | `0x141581df0` | `CNMChangeConfigFunc::EncodeFramed` | - |
| 3 | `0x141581e50` | `CNMChangeConfigFunc::EncodeDispatch` | - |
| 4 | `0x1415820d0` | `CNMChangeConfigFunc::Decode` | - |
| 5 | `0x141581fe0` | `CNMChangeConfigFunc::DecodeFramed` | - |
| 6 | `0x141582070` | `CNMChangeConfigFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa640` | `CNMChangeConfigFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeConfigFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:385`

## CNMChangeFriendMemoExFunc

**class** · size 0x68 (pin) · bases `CNMFunc` (source) · vftable `0x142f3dd68` · source `src/ms2/placeholder/nmobjects.h:1461` · status partial

RTTI `CNMChangeFriendMemoExFunc` · TD `0x143a8f070` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| +0x48 | `char` | `m_48[0x20]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChangeFriendMemoExFunc` | - | `virtual`<br>`~CNMChangeFriendMemoExFunc(`<br>`) = default` |

### Vftable `0x142f3dd68` · subobject +0x0 · 9 slots

COL `0x1432a4f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5510` | `NMScalarDelete_1415f5510` | - |
| 1 | `0x141587d10` | `CNMChangeFriendMemoExFunc::Encode` | - |
| 2 | `0x141587c50` | `CNMChangeFriendMemoExFunc::EncodeFramed` | - |
| 3 | `0x141587cb0` | `CNMChangeFriendMemoExFunc::EncodeDispatch` | - |
| 4 | `0x141587ec0` | `CNMChangeFriendMemoExFunc::Decode` | - |
| 5 | `0x141587dd0` | `CNMChangeFriendMemoExFunc::DecodeFramed` | - |
| 6 | `0x141587e60` | `CNMChangeFriendMemoExFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa650` | `CNMChangeFriendMemoExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeFriendMemoExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:389`

## CNMChangeFriendMemoFunc

**class** · size 0x58 (pin) · bases `CNMFunc` (source) · vftable `0x142f3dd00` · source `src/ms2/placeholder/nmobjects.h:1485` · status partial

RTTI `CNMChangeFriendMemoFunc` · TD `0x143a8f040` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `long long` | `m_30` |  |
| +0x38 | `char` | `m_38[0x20]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChangeFriendMemoFunc` | - | `virtual`<br>`~CNMChangeFriendMemoFunc(`<br>`) = default` |

### Vftable `0x142f3dd00` · subobject +0x0 · 9 slots

COL `0x1432a4eb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5550` | `NMScalarDelete_1415f5550` | - |
| 1 | `0x141587910` | `CNMChangeFriendMemoFunc::Encode` | - |
| 2 | `0x141587850` | `CNMChangeFriendMemoFunc::EncodeFramed` | - |
| 3 | `0x1415878b0` | `CNMChangeFriendMemoFunc::EncodeDispatch` | - |
| 4 | `0x141587a80` | `CNMChangeFriendMemoFunc::Decode` | - |
| 5 | `0x141587990` | `CNMChangeFriendMemoFunc::DecodeFramed` | - |
| 6 | `0x141587a20` | `CNMChangeFriendMemoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa660` | `CNMChangeFriendMemoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeFriendMemoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:393`

## CNMChangeLocalConfigFunc

**class** · size 0x438 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d470` · source `src/ms2/placeholder/nmobjects.h:1505` · status partial

RTTI `CNMChangeLocalConfigFunc` · TD `0x143a8ec78` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMChangeLocalConfigFunc` | - | `virtual`<br>`~CNMChangeLocalConfigFunc(`<br>`) = default` |

### Vftable `0x142f3d470` · subobject +0x0 · 9 slots

COL `0x1432a4390` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5590` | `NMScalarDelete_1415f5590` | - |
| 1 | `0x141582780` | `CNMChangeLocalConfigFunc::Encode` | - |
| 2 | `0x1415826c0` | `CNMChangeLocalConfigFunc::EncodeFramed` | - |
| 3 | `0x141582720` | `CNMChangeLocalConfigFunc::EncodeDispatch` | - |
| 4 | `0x1415828f0` | `CNMChangeLocalConfigFunc::Decode` | - |
| 5 | `0x141582800` | `CNMChangeLocalConfigFunc::DecodeFramed` | - |
| 6 | `0x141582890` | `CNMChangeLocalConfigFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa670` | `CNMChangeLocalConfigFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeLocalConfigFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:397`

## CNMChangeMetaDataFunc

**class** · size 0x420 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d608` · source `src/ms2/placeholder/nmobjects.h:1526` · status partial

RTTI `CNMChangeMetaDataFunc` · TD `0x143a8ed28` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NMKey64` | `m_30` |  |
| +0x38 | `char` | `m_38[0x3e8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChangeMetaDataFunc` | - | `virtual`<br>`~CNMChangeMetaDataFunc(`<br>`) = default` |

### Vftable `0x142f3d608` · subobject +0x0 · 9 slots

COL `0x1432a45b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f55d0` | `NMScalarDelete_1415f55d0` | - |
| 1 | `0x141583650` | `CNMChangeMetaDataFunc::Encode` | - |
| 2 | `0x141583590` | `CNMChangeMetaDataFunc::EncodeFramed` | - |
| 3 | `0x1415835f0` | `CNMChangeMetaDataFunc::EncodeDispatch` | - |
| 4 | `0x1415837d0` | `CNMChangeMetaDataFunc::Decode` | - |
| 5 | `0x1415836e0` | `CNMChangeMetaDataFunc::DecodeFramed` | - |
| 6 | `0x141583770` | `CNMChangeMetaDataFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa680` | `CNMChangeMetaDataFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeMetaDataFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:401`

## CNMChangeMyInfoFunc

**class** · size 0xc0 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d2d0` · source `src/ms2/placeholder/nmobjects.h:1546` · status partial

RTTI `CNMChangeMyInfoFunc` · TD `0x143a8ebc0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `char` | `m_38[0x40]` |  |
| +0x78 | `char` | `m_78[0x40]` |  |
| +0xb8 | `int` | `m_b8` |  |
| +0xbc | `int` | `m_bc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChangeMyInfoFunc` | - | `virtual`<br>`~CNMChangeMyInfoFunc() =`<br>`default` |

### Vftable `0x142f3d2d0` · subobject +0x0 · 9 slots

COL `0x1432a4170` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5610` | `NMScalarDelete_1415f5610` | - |
| 1 | `0x141581340` | `CNMChangeMyInfoFunc::Encode` | - |
| 2 | `0x141581280` | `CNMChangeMyInfoFunc::EncodeFramed` | - |
| 3 | `0x1415812e0` | `CNMChangeMyInfoFunc::EncodeDispatch` | - |
| 4 | `0x141581540` | `CNMChangeMyInfoFunc::Decode` | - |
| 5 | `0x141581450` | `CNMChangeMyInfoFunc::DecodeFramed` | - |
| 6 | `0x1415814e0` | `CNMChangeMyInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa690` | `CNMChangeMyInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeMyInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:405`

## CNMChangeMyLevelFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f406d0` · source `src/ms2/placeholder/nmobjects.h:1571` · status partial

RTTI `CNMChangeMyLevelFunc` · TD `0x143a90348` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMChangeMyLevelFunc` | - | `virtual`<br>`~CNMChangeMyLevelFunc()`<br>`= default` |

### Vftable `0x142f406d0` · subobject +0x0 · 9 slots

COL `0x1432a83d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5650` | `NMScalarDelete_1415f5650` | - |
| 1 | `0x1415a3d30` | `CNMChangeMyLevelFunc::Encode` | - |
| 2 | `0x1415a3c70` | `CNMChangeMyLevelFunc::EncodeFramed` | - |
| 3 | `0x1415a3cd0` | `CNMChangeMyLevelFunc::EncodeDispatch` | - |
| 4 | `0x1415a3ec0` | `CNMChangeMyLevelFunc::Decode` | - |
| 5 | `0x1415a3dd0` | `CNMChangeMyLevelFunc::DecodeFramed` | - |
| 6 | `0x1415a3e60` | `CNMChangeMyLevelFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa6a0` | `CNMChangeMyLevelFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeMyLevelFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:409`

## CNMChangeMyPositionFunc

**class** · size 0x78 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d128` · source `src/ms2/placeholder/nmobjects.h:1594` · status partial

RTTI `CNMChangeMyPositionFunc` · TD `0x143a8eb08` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NMKey64` | `m_30` |  |
| +0x38 | `char` | `m_38[0x40]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChangeMyPositionFunc` | - | `virtual`<br>`~CNMChangeMyPositionFunc(`<br>`) = default` |

### Vftable `0x142f3d128` · subobject +0x0 · 9 slots

COL `0x1432a3f50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5690` | `NMScalarDelete_1415f5690` | - |
| 1 | `0x141580300` | `CNMChangeMyPositionFunc::Encode` | - |
| 2 | `0x141580240` | `CNMChangeMyPositionFunc::EncodeFramed` | - |
| 3 | `0x1415802a0` | `CNMChangeMyPositionFunc::EncodeDispatch` | - |
| 4 | `0x141580480` | `CNMChangeMyPositionFunc::Decode` | - |
| 5 | `0x141580390` | `CNMChangeMyPositionFunc::DecodeFramed` | - |
| 6 | `0x141580420` | `CNMChangeMyPositionFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa6b0` | `CNMChangeMyPositionFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeMyPositionFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:413`

## CNMChangeNicknameFunc

**class** · size 0x78 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d5a0` · source `src/ms2/placeholder/nmobjects.h:1615` · status partial

RTTI `CNMChangeNicknameFunc` · TD `0x143a8ecf8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NMKey64` | `m_30` |  |
| +0x38 | `char` | `m_38[0x40]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChangeNicknameFunc` | - | `virtual`<br>`~CNMChangeNicknameFunc(`<br>`) = default` |

### Vftable `0x142f3d5a0` · subobject +0x0 · 9 slots

COL `0x1432a4528` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f56d0` | `NMScalarDelete_1415f56d0` | - |
| 1 | `0x141583250` | `CNMChangeNicknameFunc::Encode` | - |
| 2 | `0x141583190` | `CNMChangeNicknameFunc::EncodeFramed` | - |
| 3 | `0x1415831f0` | `CNMChangeNicknameFunc::EncodeDispatch` | - |
| 4 | `0x1415833d0` | `CNMChangeNicknameFunc::Decode` | - |
| 5 | `0x1415832e0` | `CNMChangeNicknameFunc::DecodeFramed` | - |
| 6 | `0x141583370` | `CNMChangeNicknameFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa6c0` | `CNMChangeNicknameFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMChangeNicknameFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:417`

## CNMChannelCreatedEvent

**class** · size 0xc0 (pin) · bases `CNMEvent` (source) · vftable `0x142f43220` · source `src/ms2/placeholder/nmobjects.h:1635` · status partial

TD `0x143a914f8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMClientChannelInfo` | `m_30` |  |
| +0x90 | `CNMChannelMemberInfo` | `m_90` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelCreatedEvent` | - | `virtual`<br>`~CNMChannelCreatedEvent(`<br>`) = default` |

### Vftable `0x142f43220` · subobject +0x0 · 12 slots

COL `0x1432ab428` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5710` | `NMScalarDelete_1415f5710` | - |
| 1 | `0x1415bfaf0` | `FUN_1415bfaf0` | - |
| 2 | `0x1415bfa30` | `FUN_1415bfa30` | - |
| 3 | `0x1415bfa90` | `FUN_1415bfa90` | - |
| 4 | `0x1415bfc90` | `FUN_1415bfc90` | - |
| 5 | `0x1415bfba0` | `FUN_1415bfba0` | - |
| 6 | `0x1415bfc30` | `FUN_1415bfc30` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa6d0` | `CNMChannelCreatedEvent::vfunc_8` | - |
| 9 | `0x1415fb470` | `CNMChannelCreatedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:421`

## CNMChannelErrorEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f431a0` · source `src/ms2/placeholder/nmobjects.h:1648` · status partial

TD `0x143a914c8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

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
| 0 | own | `~CNMChannelErrorEvent` | - | `virtual`<br>`~CNMChannelErrorEvent()`<br>`= default` |

### Vftable `0x142f431a0` · subobject +0x0 · 12 slots

COL `0x1432ab3a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5750` | `NMScalarDelete_1415f5750` | - |
| 1 | `0x1415bf730` | `FUN_1415bf730` | - |
| 2 | `0x1415bf670` | `FUN_1415bf670` | - |
| 3 | `0x1415bf6d0` | `FUN_1415bf6d0` | - |
| 4 | `0x1415bf890` | `FUN_1415bf890` | - |
| 5 | `0x1415bf7a0` | `FUN_1415bf7a0` | - |
| 6 | `0x1415bf830` | `FUN_1415bf830` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa6e0` | `CNMChannelErrorEvent::vfunc_8` | - |
| 9 | `0x1415fb480` | `CNMChannelErrorEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:425`

## CNMChannelEstablishedEvent

**class** · size 0xc0 (pin) · bases `CNMEvent` (source) · vftable `0x142f432a0` · source `src/ms2/placeholder/nmobjects.h:1659` · status partial

TD `0x143a91528` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMClientChannelInfo` | `m_30` |  |
| +0x90 | `CNMChannelMemberInfo` | `m_90` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelEstablishedEvent` | - | `virtual`<br>`~CNMChannelEstablishedEvent(`<br>`) = default` |

### Vftable `0x142f432a0` · subobject +0x0 · 12 slots

COL `0x1432ab4b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5790` | `NMScalarDelete_1415f5790` | - |
| 1 | `0x1415bff30` | `FUN_1415bff30` | - |
| 2 | `0x1415bfe70` | `FUN_1415bfe70` | - |
| 3 | `0x1415bfed0` | `FUN_1415bfed0` | - |
| 4 | `0x1415c00d0` | `FUN_1415c00d0` | - |
| 5 | `0x1415bffe0` | `FUN_1415bffe0` | - |
| 6 | `0x1415c0070` | `FUN_1415c0070` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa6f0` | `CNMChannelEstablishedEvent::vfunc_8` | - |
| 9 | `0x1415fb490` | `CNMChannelEstablishedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:429`

## CNMChannelInfo

**class** · size 0x58 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3cac0` · source `src/ms2/placeholder/nmobjects.h:961` · status partial

RTTI `CNMChannelInfo` · TD `0x143a8e520` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `int` | `m_14` |  |
| +0x18 | `int` | `m_18` |  |
| +0x1c | `int` | `m_1c` |  |
| +0x20 | `int` | `m_20` |  |
| +0x24 | `int` | `m_24` |  |
| +0x28 | `CNMStr<0x400>` | `m_28` |  |
| +0x30 | `CNMStr<0x40>` | `m_30` |  |
| +0x38 | `int` | `m_38` |  |
| +0x3c | `int` | `m_3c` |  |
| +0x40 | `int` | `m_40` |  |
| +0x44 | `int` | `m_44` |  |
| +0x48 | `int` | `m_48` |  |
| +0x4c | `int` | `m_4c` |  |
| +0x50 | `CNMStr<0x40>` | `m_50` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelInfo` | - | `virtual ~CNMChannelInfo() =`<br>`default` |

### Vftable `0x142f3cac0` · subobject +0x0 · 8 slots

COL `0x1432a38d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f57d0` | `NMScalarDelete_1415f57d0` | - |
| 1 | `0x14157b8c0` | `CNMChannelInfo::Encode` | - |
| 2 | `0x14157b800` | `CNMChannelInfo::EncodeFramed` | - |
| 3 | `0x14157b860` | `CNMChannelInfo::EncodeDispatch` | - |
| 4 | `0x14157baf0` | `CNMChannelInfo::Decode` | - |
| 5 | `0x14157ba00` | `CNMChannelInfo::DecodeFramed` | - |
| 6 | `0x14157ba90` | `CNMChannelInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMChannelInfo@@6B@`

## CNMChannelInfoEvent

**class** · size 0xc0 (pin) · bases `CNMEvent` (source) · vftable `0x142f43328` · source `src/ms2/placeholder/nmobjects.h:1672` · status partial

TD `0x143a91560` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMClientChannelInfo` | `m_30` |  |
| +0x90 | `CNMChannelMemberInfo` | `m_90` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelInfoEvent` | - | `virtual`<br>`~CNMChannelInfoEvent() =`<br>`default` |

### Vftable `0x142f43328` · subobject +0x0 · 12 slots

COL `0x1432ab538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5810` | `NMScalarDelete_1415f5810` | - |
| 1 | `0x1415c0370` | `FUN_1415c0370` | - |
| 2 | `0x1415c02b0` | `FUN_1415c02b0` | - |
| 3 | `0x1415c0310` | `FUN_1415c0310` | - |
| 4 | `0x1415c0510` | `FUN_1415c0510` | - |
| 5 | `0x1415c0420` | `FUN_1415c0420` | - |
| 6 | `0x1415c04b0` | `FUN_1415c04b0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa700` | `CNMChannelInfoEvent::vfunc_8` | - |
| 9 | `0x1415fb4a0` | `CNMChannelInfoEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:433`

## CNMChannelMemberInfo

**class** · size 0x30 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3cb50` · source `src/ms2/placeholder/nmfunc.h:374` · status partial

RTTI `CNMChannelMemberInfo` · TD `0x143a8e490` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned char` | `m_10[0x8]` | (not recovered) |
| +0x18 | `CNMStr<0x40>` | `m_18` |  |
| +0x20 | `CNMStr<0x400>` | `m_20` |  |
| +0x28 | `unsigned char` | `m_28[0x8]` | (not recovered) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelMemberInfo` | - | `virtual`<br>`~CNMChannelMemberInfo()`<br>`= default` |

### Vftable `0x142f3cb50` · subobject +0x0 · 8 slots

COL `0x1432a2ce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5850` | `NMScalarDelete_1415f5850` | - |
| 1 | `0x14157c5a0` | `CNMChannelMemberInfo::Encode` | - |
| 2 | `0x14157c4e0` | `CNMChannelMemberInfo::EncodeFramed` | - |
| 3 | `0x14157c540` | `CNMChannelMemberInfo::EncodeDispatch` | - |
| 4 | `0x14157c730` | `CNMChannelMemberInfo::Decode` | - |
| 5 | `0x14157c640` | `CNMChannelMemberInfo::DecodeFramed` | - |
| 6 | `0x14157c6d0` | `CNMChannelMemberInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMChannelMemberInfo@@6B@`

## CNMChannelMemberInfoEvent

**class** · size 0x60 (pin) · bases `CNMEvent` (source) · vftable `0x142f433a8` · source `src/ms2/placeholder/nmobjects.h:1685` · status partial

TD `0x143a91590` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChannelMemberInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelMemberInfoEvent` | - | `virtual`<br>`~CNMChannelMemberInfoEvent(`<br>`) = default` |

### Vftable `0x142f433a8` · subobject +0x0 · 12 slots

COL `0x1432ab5c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5890` | `NMScalarDelete_1415f5890` | - |
| 1 | `0x1415c0790` | `FUN_1415c0790` | - |
| 2 | `0x1415c06d0` | `FUN_1415c06d0` | - |
| 3 | `0x1415c0730` | `FUN_1415c0730` | - |
| 4 | `0x1415c0910` | `FUN_1415c0910` | - |
| 5 | `0x1415c0820` | `FUN_1415c0820` | - |
| 6 | `0x1415c08b0` | `FUN_1415c08b0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa710` | `CNMChannelMemberInfoEvent::vfunc_8` | - |
| 9 | `0x1415fb4b0` | `CNMChannelMemberInfoEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:437`

## CNMChannelMemberInfoList

**class** · size 0x28 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3cb98` · source `src/ms2/placeholder/nmobjects.h:1697` · status partial

RTTI `CNMChannelMemberInfoList` · TD `0x143a8e548` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `std::vector<CNMChannelMemberInfo>` | `m_10` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelMemberInfoList` | - | `virtual`<br>`~CNMChannelMemberInfoList(`<br>`) = default` |

### Vftable `0x142f3cb98` · subobject +0x0 · 8 slots

COL `0x1432a2ec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f58d0` | `NMScalarDelete_1415f58d0` | - |
| 1 | `0x14157c9c0` | `CNMChannelMemberInfoList::Encode` | - |
| 2 | `0x14157c900` | `CNMChannelMemberInfoList::EncodeFramed` | - |
| 3 | `0x14157c960` | `CNMChannelMemberInfoList::EncodeDispatch` | - |
| 4 | `0x14157cb70` | `CNMChannelMemberInfoList::Decode` | - |
| 5 | `0x14157ca80` | `CNMChannelMemberInfoList::DecodeFramed` | - |
| 6 | `0x14157cb10` | `CNMChannelMemberInfoList::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMChannelMemberInfoList@@6B@`

## CNMChannelMemberInfoListEvent

**class** · size 0x48 (pin) · bases `CNMEvent` (source) · vftable `0x142f43430` · source `src/ms2/placeholder/nmobjects.h:1715` · status partial

TD `0x143a915c0` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `std::vector<CNMChannelMemberInfo>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelMemberInfoListEvent` | - | `virtual`<br>`~CNMChannelMemberInfoListEvent(`<br>`) = default` |

### Vftable `0x142f43430` · subobject +0x0 · 12 slots

COL `0x1432ab648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5910` | `NMScalarDelete_1415f5910` | - |
| 1 | `0x1415c0b60` | `FUN_1415c0b60` | - |
| 2 | `0x1415c0aa0` | `FUN_1415c0aa0` | - |
| 3 | `0x1415c0b00` | `FUN_1415c0b00` | - |
| 4 | `0x1415c0d40` | `FUN_1415c0d40` | - |
| 5 | `0x1415c0c50` | `FUN_1415c0c50` | - |
| 6 | `0x1415c0ce0` | `FUN_1415c0ce0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa720` | `CNMChannelMemberInfoListEvent::vfunc_8` | - |
| 9 | `0x1415fb4c0` | `CNMChannelMemberInfoListEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:441`

## CNMChannelMessage

**class** · size 0x48 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3cbe0` · source `src/ms2/placeholder/nmobjects.h:40` · status partial

RTTI `CNMChannelMessage` · TD `0x143a8e318` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned char` | `m_10[0x10]` | (not recovered) |
| +0x20 | `CNMStr<0x40>` | `m_20` |  |
| +0x28 | `unsigned char` | `m_28[0x8]` | (not recovered) |
| +0x30 | `CNMStr<0x1000>` | `m_30` |  |
| +0x38 | `CNMStr<0x400>` | `m_38` |  |
| +0x40 | `unsigned char` | `m_40[0x8]` | (not recovered) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelMessage` | - | `virtual ~CNMChannelMessage(`<br>`) = default` |

### Vftable `0x142f3cbe0` · subobject +0x0 · 8 slots

COL `0x1432a2860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5950` | `NMScalarDelete_1415f5950` | - |
| 1 | `0x14157d140` | `CNMChannelMessage::Encode` | - |
| 2 | `0x14157d080` | `CNMChannelMessage::EncodeFramed` | - |
| 3 | `0x14157d0e0` | `CNMChannelMessage::EncodeDispatch` | - |
| 4 | `0x14157d330` | `CNMChannelMessage::Decode` | - |
| 5 | `0x14157d240` | `CNMChannelMessage::DecodeFramed` | - |
| 6 | `0x14157d2d0` | `CNMChannelMessage::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMChannelMessage@@6B@`

## CNMChannelMessageEvent

**class** · size 0x78 (pin) · bases `CNMEvent` (source) · vftable `0x142f434b8` · source `src/ms2/placeholder/nmobjects.h:1727` · status partial

TD `0x143a915f8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChannelMessage` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChannelMessageEvent` | - | `virtual`<br>`~CNMChannelMessageEvent(`<br>`) = default` |

### Vftable `0x142f434b8` · subobject +0x0 · 12 slots

COL `0x1432ab6d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5990` | `NMScalarDelete_1415f5990` | - |
| 1 | `0x1415c0fe0` | `FUN_1415c0fe0` | - |
| 2 | `0x1415c0f20` | `FUN_1415c0f20` | - |
| 3 | `0x1415c0f80` | `FUN_1415c0f80` | - |
| 4 | `0x1415c1150` | `FUN_1415c1150` | - |
| 5 | `0x1415c1060` | `FUN_1415c1060` | - |
| 6 | `0x1415c10f0` | `FUN_1415c10f0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa730` | `CNMChannelMessageEvent::vfunc_8` | - |
| 9 | `0x1415fb4d0` | `CNMChannelMessageEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:445`

## CNMCharacter

**class** · size 0x98 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c130` · source `src/ms2/placeholder/nmfunc.h:172` · status partial

RTTI `CNMCharacter` · TD `0x143a8e228` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `char` | `m_10[0x40]` |  |
| +0x50 | `NMKey64` | `m_50` |  |
| +0x58 | `char` | `m_58[0x40]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacter` | `0x1415ecdb0` | `virtual ~CNMCharacter() =`<br>`default` |

### Vftable `0x142f3c130` · subobject +0x0 · 8 slots

COL `0x1432a2560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f59d0` | `NMScalarDelete_1415f59d0` | - |
| 1 | `0x1415702a0` | `CNMCharacter::Encode` | - |
| 2 | `0x1415701e0` | `CNMCharacter::EncodeFramed` | - |
| 3 | `0x141570240` | `CNMCharacter::EncodeDispatch` | - |
| 4 | `0x141570410` | `CNMCharacter::Decode` | - |
| 5 | `0x141570320` | `CNMCharacter::DecodeFramed` | - |
| 6 | `0x1415703b0` | `CNMCharacter::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMCharacter@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1400fa560_marketnmheaderstatics.cpp:14`

## CNMCharacterChangeName64Func

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f41050` · source `src/ms2/placeholder/nmobjects.h:1739` · status partial

RTTI `CNMCharacterChangeName64Func` · TD `0x143a90798` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x40]` |  |
| +0x70 | `long long` | `m_70` |  |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterChangeName64Func` | - | `virtual`<br>`~CNMCharacterChangeName64Func(`<br>`) = default` |

### Vftable `0x142f41050` · subobject +0x0 · 9 slots

COL `0x1432a9010` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5a10` | `NMScalarDelete_1415f5a10` | - |
| 1 | `0x1415aa080` | `CNMCharacterChangeName64Func::Encode` | - |
| 2 | `0x1415a9fc0` | `CNMCharacterChangeName64Func::EncodeFramed` | - |
| 3 | `0x1415aa020` | `CNMCharacterChangeName64Func::`<br>`EncodeDispatch` | - |
| 4 | `0x1415aa200` | `CNMCharacterChangeName64Func::Decode` | - |
| 5 | `0x1415aa110` | `CNMCharacterChangeName64Func::DecodeFramed` | - |
| 6 | `0x1415aa1a0` | `CNMCharacterChangeName64Func::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa750` | `CNMCharacterChangeName64Func::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterChangeName64Func@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:449`

## CNMCharacterChangeNameFunc

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f40e30` · source `src/ms2/placeholder/nmobjects.h:1761` · status partial

RTTI `CNMCharacterChangeNameFunc` · TD `0x143a906a0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NMKey64` | `m_30` |  |
| +0x38 | `char` | `m_38[0x40]` |  |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterChangeNameFunc` | - | `virtual`<br>`~CNMCharacterChangeNameFunc(`<br>`) = default` |

### Vftable `0x142f40e30` · subobject +0x0 · 9 slots

COL `0x1432a8d68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5a50` | `NMScalarDelete_1415f5a50` | - |
| 1 | `0x1415a8b40` | `CNMCharacterChangeNameFunc::Encode` | - |
| 2 | `0x1415a8a80` | `CNMCharacterChangeNameFunc::EncodeFramed` | - |
| 3 | `0x1415a8ae0` | `CNMCharacterChangeNameFunc::EncodeDispatch` | - |
| 4 | `0x1415a8cd0` | `CNMCharacterChangeNameFunc::Decode` | - |
| 5 | `0x1415a8be0` | `CNMCharacterChangeNameFunc::DecodeFramed` | - |
| 6 | `0x1415a8c70` | `CNMCharacterChangeNameFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa760` | `CNMCharacterChangeNameFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterChangeNameFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:453`

## CNMCharacterLogin64Func

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f40f08` · source `src/ms2/placeholder/nmobjects.h:1783` · status partial

RTTI `CNMCharacterLogin64Func` · TD `0x143a90708` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x40]` |  |
| +0x70 | `long long` | `m_70` |  |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterLogin64Func` | - | `virtual`<br>`~CNMCharacterLogin64Func(`<br>`) = default` |

### Vftable `0x142f40f08` · subobject +0x0 · 9 slots

COL `0x1432a8e78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5a90` | `NMScalarDelete_1415f5a90` | - |
| 1 | `0x1415a9420` | `CNMCharacterLogin64Func::Encode` | - |
| 2 | `0x1415a9360` | `CNMCharacterLogin64Func::EncodeFramed` | - |
| 3 | `0x1415a93c0` | `CNMCharacterLogin64Func::EncodeDispatch` | - |
| 4 | `0x1415a95a0` | `CNMCharacterLogin64Func::Decode` | - |
| 5 | `0x1415a94b0` | `CNMCharacterLogin64Func::DecodeFramed` | - |
| 6 | `0x1415a9540` | `CNMCharacterLogin64Func::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa770` | `CNMCharacterLogin64Func::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterLogin64Func@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:457`

## CNMCharacterLoginFunc

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f40cf8` · source `src/ms2/placeholder/nmobjects.h:1805` · status partial

RTTI `CNMCharacterLoginFunc` · TD `0x143a90610` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterLoginFunc` | - | `virtual`<br>`~CNMCharacterLoginFunc(`<br>`) = default` |

### Vftable `0x142f40cf8` · subobject +0x0 · 9 slots

COL `0x1432a8bd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5ad0` | `NMScalarDelete_1415f5ad0` | - |
| 1 | `0x1415a7e70` | `CNMCharacterLoginFunc::Encode` | - |
| 2 | `0x1415a7db0` | `CNMCharacterLoginFunc::EncodeFramed` | - |
| 3 | `0x1415a7e10` | `CNMCharacterLoginFunc::EncodeDispatch` | - |
| 4 | `0x1415a8000` | `CNMCharacterLoginFunc::Decode` | - |
| 5 | `0x1415a7f10` | `CNMCharacterLoginFunc::DecodeFramed` | - |
| 6 | `0x1415a7fa0` | `CNMCharacterLoginFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa780` | `CNMCharacterLoginFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterLoginFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:461`

## CNMCharacterLogout64Func

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f40f70` · source `src/ms2/placeholder/nmobjects.h:1828` · status partial

RTTI `CNMCharacterLogout64Func` · TD `0x143a90738` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x40]` |  |
| +0x70 | `long long` | `m_70` |  |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterLogout64Func` | - | `virtual`<br>`~CNMCharacterLogout64Func(`<br>`) = default` |

### Vftable `0x142f40f70` · subobject +0x0 · 9 slots

COL `0x1432a8f00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5b10` | `NMScalarDelete_1415f5b10` | - |
| 1 | `0x1415a9840` | `CNMCharacterLogout64Func::Encode` | - |
| 2 | `0x1415a9780` | `CNMCharacterLogout64Func::EncodeFramed` | - |
| 3 | `0x1415a97e0` | `CNMCharacterLogout64Func::EncodeDispatch` | - |
| 4 | `0x1415a99c0` | `CNMCharacterLogout64Func::Decode` | - |
| 5 | `0x1415a98d0` | `CNMCharacterLogout64Func::DecodeFramed` | - |
| 6 | `0x1415a9960` | `CNMCharacterLogout64Func::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa790` | `CNMCharacterLogout64Func::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterLogout64Func@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:465`

## CNMCharacterLogoutFunc

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f40d60` · source `src/ms2/placeholder/nmobjects.h:1850` · status partial

RTTI `CNMCharacterLogoutFunc` · TD `0x143a90640` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterLogoutFunc` | - | `virtual`<br>`~CNMCharacterLogoutFunc(`<br>`) = default` |

### Vftable `0x142f40d60` · subobject +0x0 · 9 slots

COL `0x1432a8c58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5b50` | `NMScalarDelete_1415f5b50` | - |
| 1 | `0x1415a82c0` | `CNMCharacterLogoutFunc::Encode` | - |
| 2 | `0x1415a8200` | `CNMCharacterLogoutFunc::EncodeFramed` | - |
| 3 | `0x1415a8260` | `CNMCharacterLogoutFunc::EncodeDispatch` | - |
| 4 | `0x1415a8450` | `CNMCharacterLogoutFunc::Decode` | - |
| 5 | `0x1415a8360` | `CNMCharacterLogoutFunc::DecodeFramed` | - |
| 6 | `0x1415a83f0` | `CNMCharacterLogoutFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa7a0` | `CNMCharacterLogoutFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterLogoutFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:469`

## CNMCharacterRemove64Func

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f40fe0` · source `src/ms2/placeholder/nmobjects.h:1873` · status partial

RTTI `CNMCharacterRemove64Func` · TD `0x143a90768` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x40]` |  |
| +0x70 | `long long` | `m_70` |  |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterRemove64Func` | - | `virtual`<br>`~CNMCharacterRemove64Func(`<br>`) = default` |

### Vftable `0x142f40fe0` · subobject +0x0 · 9 slots

COL `0x1432a8f88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5b90` | `NMScalarDelete_1415f5b90` | - |
| 1 | `0x1415a9c60` | `CNMCharacterRemove64Func::Encode` | - |
| 2 | `0x1415a9ba0` | `CNMCharacterRemove64Func::EncodeFramed` | - |
| 3 | `0x1415a9c00` | `CNMCharacterRemove64Func::EncodeDispatch` | - |
| 4 | `0x1415a9de0` | `CNMCharacterRemove64Func::Decode` | - |
| 5 | `0x1415a9cf0` | `CNMCharacterRemove64Func::DecodeFramed` | - |
| 6 | `0x1415a9d80` | `CNMCharacterRemove64Func::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa7b0` | `CNMCharacterRemove64Func::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterRemove64Func@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:473`

## CNMCharacterRemoveFunc

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f40dc8` · source `src/ms2/placeholder/nmobjects.h:1895` · status partial

RTTI `CNMCharacterRemoveFunc` · TD `0x143a90670` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `NMKey64` | `m_30` |  |
| +0x38 | `char` | `m_38[0x40]` |  |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterRemoveFunc` | - | `virtual`<br>`~CNMCharacterRemoveFunc(`<br>`) = default` |

### Vftable `0x142f40dc8` · subobject +0x0 · 9 slots

COL `0x1432a8ce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5bd0` | `NMScalarDelete_1415f5bd0` | - |
| 1 | `0x1415a8700` | `CNMCharacterRemoveFunc::Encode` | - |
| 2 | `0x1415a8640` | `CNMCharacterRemoveFunc::EncodeFramed` | - |
| 3 | `0x1415a86a0` | `CNMCharacterRemoveFunc::EncodeDispatch` | - |
| 4 | `0x1415a8890` | `CNMCharacterRemoveFunc::Decode` | - |
| 5 | `0x1415a87a0` | `CNMCharacterRemoveFunc::DecodeFramed` | - |
| 6 | `0x1415a8830` | `CNMCharacterRemoveFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa7c0` | `CNMCharacterRemoveFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterRemoveFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:477`

## CNMCharacterSync64Func

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f410c0` · source `src/ms2/placeholder/nmobjects.h:1917` · status partial

RTTI `CNMCharacterSync64Func` · TD `0x143a907d0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_30[0x40]` |  |
| +0x70 | `long long` | `m_70` |  |
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterSync64Func` | - | `virtual`<br>`~CNMCharacterSync64Func(`<br>`) = default` |

### Vftable `0x142f410c0` · subobject +0x0 · 9 slots

COL `0x1432a9098` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5c10` | `NMScalarDelete_1415f5c10` | - |
| 1 | `0x1415aa4b0` | `CNMCharacterSync64Func::Encode` | - |
| 2 | `0x1415aa3f0` | `CNMCharacterSync64Func::EncodeFramed` | - |
| 3 | `0x1415aa450` | `CNMCharacterSync64Func::EncodeDispatch` | - |
| 4 | `0x1415aa640` | `CNMCharacterSync64Func::Decode` | - |
| 5 | `0x1415aa550` | `CNMCharacterSync64Func::DecodeFramed` | - |
| 6 | `0x1415aa5e0` | `CNMCharacterSync64Func::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa7d0` | `CNMCharacterSync64Func::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterSync64Func@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:481`

## CNMCharacterSyncFunc

**class** · size 0x80 (pin) · bases `CNMFunc` (source) · vftable `0x142f40ea0` · source `src/ms2/placeholder/nmobjects.h:1939` · status partial

RTTI `CNMCharacterSyncFunc` · TD `0x143a906d8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| +0x78 | `int` | `m_78` |  |
| +0x7c | `int` | `m_7c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCharacterSyncFunc` | - | `virtual`<br>`~CNMCharacterSyncFunc()`<br>`= default` |

### Vftable `0x142f40ea0` · subobject +0x0 · 9 slots

COL `0x1432a8df0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5c50` | `NMScalarDelete_1415f5c50` | - |
| 1 | `0x1415a8fb0` | `CNMCharacterSyncFunc::Encode` | - |
| 2 | `0x1415a8ef0` | `CNMCharacterSyncFunc::EncodeFramed` | - |
| 3 | `0x1415a8f50` | `CNMCharacterSyncFunc::EncodeDispatch` | - |
| 4 | `0x1415a9150` | `CNMCharacterSyncFunc::Decode` | - |
| 5 | `0x1415a9060` | `CNMCharacterSyncFunc::DecodeFramed` | - |
| 6 | `0x1415a90f0` | `CNMCharacterSyncFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa7e0` | `CNMCharacterSyncFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCharacterSyncFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:485`

## CNMChatMessage

**class** · size 0x670 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c2e0` · source `src/ms2/placeholder/nmchatroomfunc.h:20` · status partial

RTTI `CNMChatMessage` · TD `0x143a8e340` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `int` | `m_14` |  |
| +0x18 | `CNMAvatarItemInfo` | `m_avatar` |  |
| +0x28 | `char` | `m_28[0x40]` |  |
| +0x68 | `char` | `m_68[0x100]` |  |
| +0x168 | `char` | `m_168[0x100]` |  |
| +0x268 | `char` | `m_268[0x400]` |  |
| +0x668 | `int` | `m_668` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChatMessage` | - | `virtual ~CNMChatMessage() =`<br>`default` |

### Vftable `0x142f3c2e0` · subobject +0x0 · 8 slots

COL `0x1432a28e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5c90` | `NMScalarDelete_1415f5c90` | - |
| 1 | `0x141572ad0` | `CNMChatMessage::Encode` | - |
| 2 | `0x141572a10` | `CNMChatMessage::EncodeFramed` | - |
| 3 | `0x141572a70` | `CNMChatMessage::EncodeDispatch` | - |
| 4 | `0x141572cb0` | `CNMChatMessage::Decode` | - |
| 5 | `0x141572bc0` | `CNMChatMessage::DecodeFramed` | - |
| 6 | `0x141572c50` | `CNMChatMessage::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMChatMessage@@6B@`

## CNMChatRoomInfo

**class** · size 0x600 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c7f0` · source `src/ms2/placeholder/nmobjects.h:109` · status partial

RTTI `CNMChatRoomInfo` · TD `0x143a8e718` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `int` | `m_14` |  |
| +0x18 | `int` | `m_18` |  |
| +0x1c | `int` | `m_1c` |  |
| +0x20 | `char` | `m_20[0x40]` |  |
| +0x60 | `char` | `m_60[0x400]` |  |
| +0x460 | `int` | `m_460` |  |
| +0x464 | `int` | `m_464` |  |
| +0x468 | `int` | `m_468` |  |
| +0x46c | `char` | `m_46c[0x40]` |  |
| +0x4ac | `int` | `m_4ac` |  |
| +0x4b0 | `long long` | `m_4b0` |  |
| +0x4b8 | `char` | `m_4b8[0x40]` |  |
| +0x4f8 | `char` | `m_4f8[0x40]` |  |
| +0x538 | `char` | `m_538[0x40]` |  |
| +0x578 | `char` | `m_578[0x40]` |  |
| +0x5b8 | `char` | `m_5b8[0x40]` |  |
| +0x5f8 | `int` | `m_5f8` |  |
| +0x5fc | `int` | `m_5fc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChatRoomInfo` | - | `virtual ~CNMChatRoomInfo() =`<br>`default` |

### Vftable `0x142f3c7f0` · subobject +0x0 · 8 slots

COL `0x1432a33d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5cd0` | `NMScalarDelete_1415f5cd0` | - |
| 1 | `0x1415786e0` | `CNMChatRoomInfo::Encode` | - |
| 2 | `0x141578620` | `CNMChatRoomInfo::EncodeFramed` | - |
| 3 | `0x141578680` | `CNMChatRoomInfo::EncodeDispatch` | - |
| 4 | `0x141578970` | `CNMChatRoomInfo::Decode` | - |
| 5 | `0x141578880` | `CNMChatRoomInfo::DecodeFramed` | - |
| 6 | `0x141578910` | `CNMChatRoomInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMChatRoomInfo@@6B@`

## CNMChatRoomInfoEx

**class** · size 0x4e0 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c7a8` · source `src/ms2/placeholder/nmfunc.h:444` · status partial

RTTI `CNMChatRoomInfoEx` · TD `0x143a8e6f0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned int` | `m_10` |  |
| +0x18 | `unsigned __int64` | `m_18` |  |
| +0x20 | `unsigned int` | `m_20` |  |
| +0x24 | `unsigned int` | `m_24` |  |
| +0x28 | `char` | `m_28[0x40]` |  |
| +0x68 | `char` | `m_68[0x400]` | room title |
| +0x468 | `unsigned int` | `m_468` |  |
| +0x46c | `unsigned int` | `m_46c` |  |
| +0x470 | `unsigned int` | `m_470` |  |
| +0x474 | `char` | `m_474[0x40]` |  |
| +0x4b8 | `unsigned __int64` | `m_4b8` |  |
| +0x4c0 | `std::vector<CNMGuildMemberLevelInfo>` | `m_4c0` |  |
| +0x4d8 | `unsigned int` | `m_4d8` |  |
| +0x4dc | `unsigned int` | `m_4dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChatRoomInfoEx` | `0x1415ecf60` | `virtual`<br>`~CNMChatRoomInfoEx() =`<br>`default` |

### Vftable `0x142f3c7a8` · subobject +0x0 · 8 slots

COL `0x1432a3350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5d10` | `NMScalarDelete_1415f5d10` | - |
| 1 | `0x141577940` | `CNMChatRoomInfoEx::Encode` | - |
| 2 | `0x141577880` | `CNMChatRoomInfoEx::EncodeFramed` | - |
| 3 | `0x1415778e0` | `CNMChatRoomInfoEx::EncodeDispatch` | - |
| 4 | `0x141577c00` | `CNMChatRoomInfoEx::Decode` | - |
| 5 | `0x141577b10` | `CNMChatRoomInfoEx::DecodeFramed` | - |
| 6 | `0x141577ba0` | `CNMChatRoomInfoEx::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMChatRoomInfoEx@@6B@`

## CNMChatRoomMemberInfo

**class** · size 0x220 (pin) · bases `CNMRealUserInfo` (source) · vftable `0x142f3c6d0` · source `src/ms2/placeholder/nmfunc.h:397` · status partial

RTTI `CNMChatRoomMemberInfo` · TD `0x143a8e660` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMRealUserInfo` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CNMDefaultUserInfo` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x1a8 | `char` | `m_1a8[0x20]` |  |
| +0x1c8 | `NMKey64` | `m_1c8` |  |
| +0x1d0 | `unsigned int` | `m_1d0` |  |
| +0x1d4 | `char` | `m_1d4[0x40]` |  |
| +0x214 | `unsigned int` | `m_214` |  |
| +0x218 | `unsigned int` | `m_218` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChatRoomMemberInfo` | `0x1415ecf90` | `virtual`<br>`~CNMChatRoomMemberInfo(`<br>`) = default` |

### Vftable `0x142f3c6d0` · subobject +0x0 · 8 slots

COL `0x1432a31c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5d50` | `NMScalarDelete_1415f5d50` | - |
| 1 | `0x141576d60` | `CNMChatRoomMemberInfo::Encode` | - |
| 2 | `0x141576ca0` | `CNMChatRoomMemberInfo::EncodeFramed` | - |
| 3 | `0x141576d00` | `CNMChatRoomMemberInfo::EncodeDispatch` | - |
| 4 | `0x141576f30` | `CNMChatRoomMemberInfo::Decode` | - |
| 5 | `0x141576e40` | `CNMChatRoomMemberInfo::DecodeFramed` | - |
| 6 | `0x141576ed0` | `CNMChatRoomMemberInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMChatRoomMemberInfo@@6B@`

## CNMChatRoomMemberList

**class** · size 0x28 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c718` · source `src/ms2/placeholder/nmobjects.h:65` · status partial

RTTI `CNMChatRoomMemberList` · TD `0x143a8e690` · 1 RTTI vftables, 8 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<CNMChatRoomMemberInfo>` | `m_members` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMChatRoomMemberList` | - | `virtual`<br>`~CNMChatRoomMemberList(`<br>`) = default` |

### Vftable `0x142f3c718` · subobject +0x0 · 8 slots

COL `0x1432a3250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5d90` | `NMScalarDelete_1415f5d90` | - |
| 1 | `0x141577160` | `CNMChatRoomMemberList::Encode` | - |
| 2 | `0x1415770a0` | `CNMChatRoomMemberList::EncodeFramed` | - |
| 3 | `0x141577100` | `CNMChatRoomMemberList::EncodeDispatch` | - |
| 4 | `0x1415772f0` | `CNMChatRoomMemberList::Decode` | - |
| 5 | `0x141577200` | `CNMChatRoomMemberList::DecodeFramed` | - |
| 6 | `0x141577290` | `CNMChatRoomMemberList::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMChatRoomMemberList@@6B@`

## CNMCHBanUserFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f413a0` · source `src/ms2/placeholder/nmobjects.h:941` · status partial

RTTI `CNMCHBanUserFunc` · TD `0x143a90928` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMCHBanUserFunc` | - | `virtual ~CNMCHBanUserFunc()`<br>`= default` |

### Vftable `0x142f413a0` · subobject +0x0 · 9 slots

COL `0x1432a9450` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4b10` | `NMScalarDelete_1415f4b10` | - |
| 1 | `0x1415abf00` | `CNMCHBanUserFunc::Encode` | - |
| 2 | `0x1415abe40` | `CNMCHBanUserFunc::EncodeFramed` | - |
| 3 | `0x1415abea0` | `CNMCHBanUserFunc::EncodeDispatch` | - |
| 4 | `0x1415ac060` | `CNMCHBanUserFunc::Decode` | - |
| 5 | `0x1415abf70` | `CNMCHBanUserFunc::DecodeFramed` | - |
| 6 | `0x1415ac000` | `CNMCHBanUserFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa420` | `CNMCHBanUserFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCHBanUserFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:249`

## CNMCHChangeChannelInfoFunc

**class** · size 0x90 (pin) · bases `CNMFunc` (source) · vftable `0x142f411f0` · source `src/ms2/placeholder/nmobjects.h:1015` · status partial

RTTI `CNMCHChangeChannelInfoFunc` · TD `0x143a90858` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMClientChannelInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCHChangeChannelInfoFunc` | - | `virtual`<br>`~CNMCHChangeChannelInfoFunc(`<br>`) = default` |

### Vftable `0x142f411f0` · subobject +0x0 · 9 slots

COL `0x1432a9230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4b50` | `NMScalarDelete_1415f4b50` | - |
| 1 | `0x1415aaf20` | `CNMCHChangeChannelInfoFunc::Encode` | - |
| 2 | `0x1415aae60` | `CNMCHChangeChannelInfoFunc::EncodeFramed` | - |
| 3 | `0x1415aaec0` | `CNMCHChangeChannelInfoFunc::EncodeDispatch` | - |
| 4 | `0x1415ab090` | `CNMCHChangeChannelInfoFunc::Decode` | - |
| 5 | `0x1415aafa0` | `CNMCHChangeChannelInfoFunc::DecodeFramed` | - |
| 6 | `0x1415ab030` | `CNMCHChangeChannelInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa430` | `CNMCHChangeChannelInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCHChangeChannelInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:253`

## CNMCHChangeMyInfoFunc

**class** · size 0x60 (pin) · bases `CNMFunc` (source) · vftable `0x142f412d0` · source `src/ms2/placeholder/nmobjects.h:1034` · status partial

RTTI `CNMCHChangeMyInfoFunc` · TD `0x143a908c8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMChannelMemberInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCHChangeMyInfoFunc` | - | `virtual`<br>`~CNMCHChangeMyInfoFunc(`<br>`) = default` |

### Vftable `0x142f412d0` · subobject +0x0 · 9 slots

COL `0x1432a9340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4b90` | `NMScalarDelete_1415f4b90` | - |
| 1 | `0x1415ab770` | `CNMCHChangeMyInfoFunc::Encode` | - |
| 2 | `0x1415ab6b0` | `CNMCHChangeMyInfoFunc::EncodeFramed` | - |
| 3 | `0x1415ab710` | `CNMCHChangeMyInfoFunc::EncodeDispatch` | - |
| 4 | `0x1415ab8e0` | `CNMCHChangeMyInfoFunc::Decode` | - |
| 5 | `0x1415ab7f0` | `CNMCHChangeMyInfoFunc::DecodeFramed` | - |
| 6 | `0x1415ab880` | `CNMCHChangeMyInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa440` | `CNMCHChangeMyInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCHChangeMyInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:257`

## CNMCHCloseFunc

**class** · size 0x30 (pin) · bases `CNMFunc` (source) · vftable `0x142f41128` · source `src/ms2/placeholder/nmobjects.h:1054` · status partial

RTTI `CNMCHCloseFunc` · TD `0x143a90800` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCHCloseFunc` | - | `virtual ~CNMCHCloseFunc() =`<br>`default` |

### Vftable `0x142f41128` · subobject +0x0 · 9 slots

COL `0x1432a9120` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4bd0` | `NMScalarDelete_1415f4bd0` | - |
| 1 | `0x1415aa860` | `CNMCHCloseFunc::Encode` | - |
| 2 | `0x1415aa7a0` | `CNMCHCloseFunc::EncodeFramed` | - |
| 3 | `0x1415aa800` | `CNMCHCloseFunc::EncodeDispatch` | - |
| 4 | `0x1415aa9a0` | `CNMCHCloseFunc::Decode` | - |
| 5 | `0x1415aa8b0` | `CNMCHCloseFunc::DecodeFramed` | - |
| 6 | `0x1415aa940` | `CNMCHCloseFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa450` | `CNMCHCloseFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCHCloseFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:261`

## CNMCheckNewsFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f3d6d8` · source `src/ms2/placeholder/nmobjects.h:1962` · status partial

RTTI `CNMCheckNewsFunc` · TD `0x143a8ed88` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` |  |
| +0x34 | `NMKey64` | `m_34` |  |
| +0x3c | `int` | `m_3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCheckNewsFunc` | - | `virtual ~CNMCheckNewsFunc()`<br>`= default` |

### Vftable `0x142f3d6d8` · subobject +0x0 · 9 slots

COL `0x1432a46c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5dd0` | `NMScalarDelete_1415f5dd0` | - |
| 1 | `0x141583cc0` | `CNMCheckNewsFunc::Encode` | - |
| 2 | `0x141583c00` | `CNMCheckNewsFunc::EncodeFramed` | - |
| 3 | `0x141583c60` | `CNMCheckNewsFunc::EncodeDispatch` | - |
| 4 | `0x141583e40` | `CNMCheckNewsFunc::Decode` | - |
| 5 | `0x141583d50` | `CNMCheckNewsFunc::DecodeFramed` | - |
| 6 | `0x141583de0` | `CNMCheckNewsFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa7f0` | `CNMCheckNewsFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCheckNewsFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:489`

## CNMCHGetChannelInfoFunc

**class** · size 0x90 (pin) · bases `CNMFunc` (source) · vftable `0x142f41188` · source `src/ms2/placeholder/nmobjects.h:1071` · status partial

RTTI `CNMCHGetChannelInfoFunc` · TD `0x143a90828` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMClientChannelInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCHGetChannelInfoFunc` | - | `virtual`<br>`~CNMCHGetChannelInfoFunc(`<br>`) = default` |

### Vftable `0x142f41188` · subobject +0x0 · 9 slots

COL `0x1432a91a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4c10` | `NMScalarDelete_1415f4c10` | - |
| 1 | `0x1415aab80` | `CNMCHGetChannelInfoFunc::Encode` | - |
| 2 | `0x1415aaac0` | `CNMCHGetChannelInfoFunc::EncodeFramed` | - |
| 3 | `0x1415aab20` | `CNMCHGetChannelInfoFunc::EncodeDispatch` | - |
| 4 | `0x1415aacf0` | `CNMCHGetChannelInfoFunc::Decode` | - |
| 5 | `0x1415aac00` | `CNMCHGetChannelInfoFunc::DecodeFramed` | - |
| 6 | `0x1415aac90` | `CNMCHGetChannelInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa460` | `CNMCHGetChannelInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCHGetChannelInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:265`

## CNMCHGetMemberInfoListFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f41260` · source `src/ms2/placeholder/nmobjects.h:1090` · status partial

RTTI `CNMCHGetMemberInfoListFunc` · TD `0x143a90890` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::vector<CNMChannelMemberInfo>` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCHGetMemberInfoListFunc` | - | `virtual`<br>`~CNMCHGetMemberInfoListFunc(`<br>`) = default` |

### Vftable `0x142f41260` · subobject +0x0 · 9 slots

COL `0x1432a92b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4c50` | `NMScalarDelete_1415f4c50` | - |
| 1 | `0x1415ab290` | `CNMCHGetMemberInfoListFunc::Encode` | - |
| 2 | `0x1415ab1d0` | `CNMCHGetMemberInfoListFunc::EncodeFramed` | - |
| 3 | `0x1415ab230` | `CNMCHGetMemberInfoListFunc::EncodeDispatch` | - |
| 4 | `0x1415ab470` | `CNMCHGetMemberInfoListFunc::Decode` | - |
| 5 | `0x1415ab380` | `CNMCHGetMemberInfoListFunc::DecodeFramed` | - |
| 6 | `0x1415ab410` | `CNMCHGetMemberInfoListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa470` | `CNMCHGetMemberInfoListFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCHGetMemberInfoListFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:269`

## CNMCHInviteUserFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f41338` · source `src/ms2/placeholder/nmobjects.h:1109` · status partial

RTTI `CNMCHInviteUserFunc` · TD `0x143a908f8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMStr<0x400>` | `m_30` |  |
| +0x38 | `CNMStr<0x800>` | `m_38` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCHInviteUserFunc` | - | `virtual`<br>`~CNMCHInviteUserFunc() =`<br>`default` |

### Vftable `0x142f41338` · subobject +0x0 · 9 slots

COL `0x1432a93c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4c90` | `NMScalarDelete_1415f4c90` | - |
| 1 | `0x1415abb30` | `CNMCHInviteUserFunc::Encode` | - |
| 2 | `0x1415aba70` | `CNMCHInviteUserFunc::EncodeFramed` | - |
| 3 | `0x1415abad0` | `CNMCHInviteUserFunc::EncodeDispatch` | - |
| 4 | `0x1415abcb0` | `CNMCHInviteUserFunc::Decode` | - |
| 5 | `0x1415abbc0` | `CNMCHInviteUserFunc::DecodeFramed` | - |
| 6 | `0x1415abc50` | `CNMCHInviteUserFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa480` | `CNMCHInviteUserFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCHInviteUserFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:273`

## CNMCHSendChannelMessageFunc

**class** · size 0x78 (pin) · bases `CNMFunc` (source) · vftable `0x142f41408` · source `src/ms2/placeholder/nmobjects.h:1129` · status partial

RTTI `CNMCHSendChannelMessageFunc` · TD `0x143a90950` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMChannelMessage` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCHSendChannelMessageFunc` | - | `virtual`<br>`~CNMCHSendChannelMessageFunc(`<br>`) = default` |

### Vftable `0x142f41408` · subobject +0x0 · 9 slots

COL `0x1432a94d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4cd0` | `NMScalarDelete_1415f4cd0` | - |
| 1 | `0x1415ac2f0` | `CNMCHSendChannelMessageFunc::Encode` | - |
| 2 | `0x1415ac230` | `CNMCHSendChannelMessageFunc::EncodeFramed` | - |
| 3 | `0x1415ac290` | `CNMCHSendChannelMessageFunc::EncodeDispatch` | - |
| 4 | `0x1415ac460` | `CNMCHSendChannelMessageFunc::Decode` | - |
| 5 | `0x1415ac370` | `CNMCHSendChannelMessageFunc::DecodeFramed` | - |
| 6 | `0x1415ac400` | `CNMCHSendChannelMessageFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa490` | `CNMCHSendChannelMessageFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCHSendChannelMessageFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:277`

## CNMClientChannelInfo

**class** · size 0x60 (pin) · bases `CNMChannelInfo` (source) · vftable `0x142f3cb08` · source `src/ms2/placeholder/nmobjects.h:994` · status partial

RTTI `CNMClientChannelInfo` · TD `0x143a8e4f0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMChannelInfo` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x58 | `int` | `m_58` |  |
| +0x5c | `int` | `m_5c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMClientChannelInfo` | - | `virtual`<br>`~CNMClientChannelInfo()`<br>`= default` |

### Vftable `0x142f3cb08` · subobject +0x0 · 8 slots

COL `0x1432a2de0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5e10` | `NMScalarDelete_1415f5e10` | - |
| 1 | `0x14157c000` | `CNMClientChannelInfo::Encode` | - |
| 2 | `0x14157bf40` | `CNMClientChannelInfo::EncodeFramed` | - |
| 3 | `0x14157bfa0` | `CNMClientChannelInfo::EncodeDispatch` | - |
| 4 | `0x14157c160` | `CNMClientChannelInfo::Decode` | - |
| 5 | `0x14157c070` | `CNMClientChannelInfo::DecodeFramed` | - |
| 6 | `0x14157c100` | `CNMClientChannelInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMClientChannelInfo@@6B@`

## CNMConfirmNewFriendFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f3dc30` · source `src/ms2/placeholder/nmobjects.h:1983` · status partial

RTTI `CNMConfirmNewFriendFunc` · TD `0x143a8efe0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMConfirmNewFriendFunc` | - | `virtual`<br>`~CNMConfirmNewFriendFunc(`<br>`) = default` |

### Vftable `0x142f3dc30` · subobject +0x0 · 9 slots

COL `0x1432a4da8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5e50` | `NMScalarDelete_1415f5e50` | - |
| 1 | `0x1415870b0` | `CNMConfirmNewFriendFunc::Encode` | - |
| 2 | `0x141586ff0` | `CNMConfirmNewFriendFunc::EncodeFramed` | - |
| 3 | `0x141587050` | `CNMConfirmNewFriendFunc::EncodeDispatch` | - |
| 4 | `0x141587230` | `CNMConfirmNewFriendFunc::Decode` | - |
| 5 | `0x141587140` | `CNMConfirmNewFriendFunc::DecodeFramed` | - |
| 6 | `0x1415871d0` | `CNMConfirmNewFriendFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa800` | `CNMConfirmNewFriendFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMConfirmNewFriendFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:493`

## CNMConnConfig

**class** · size 0x68 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3ca78` · source `src/ms2/placeholder/nmobjects.h:2005` · status partial

RTTI `CNMConnConfig` · TD `0x143a8e898` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `char` | `m_10[0x20]` |  |
| +0x30 | `short` | `m_30` |  |
| +0x32 | `char` | `m_32[0x20]` |  |
| +0x52 | `short` | `m_52` |  |
| +0x54 | `int` | `m_54` |  |
| +0x58 | `CNMStr<0x20>` | `m_58` |  |
| +0x60 | `short` | `m_60` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMConnConfig` | - | `virtual ~CNMConnConfig() =`<br>`default` |

### Vftable `0x142f3ca78` · subobject +0x0 · 8 slots

COL `0x1432a3850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5e90` | `NMScalarDelete_1415f5e90` | - |
| 1 | `0x14157b1c0` | `CNMConnConfig::Encode` | - |
| 2 | `0x14157b100` | `CNMConnConfig::EncodeFramed` | - |
| 3 | `0x14157b160` | `CNMConnConfig::EncodeDispatch` | - |
| 4 | `0x14157b380` | `CNMConnConfig::Decode` | - |
| 5 | `0x14157b290` | `CNMConnConfig::DecodeFramed` | - |
| 6 | `0x14157b320` | `CNMConnConfig::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMConnConfig@@6B@`

## CNMCRBanUserFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fe08` · source `src/ms2/placeholder/nmchatroomfunc.h:154` · status partial

RTTI `CNMCRBanUserFunc` · TD `0x143a8ff58` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned __int64` | `m_uUserKey` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRBanUserFunc` | `0x1415ec4d0` | `virtual`<br>`~CNMCRBanUserFunc() =`<br>`default` |

### Vftable `0x142f3fe08` · subobject +0x0 · 9 slots

COL `0x1432a78b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4d50` | `NMScalarDelete_1415f4d50` | - |
| 1 | `0x14159ebe0` | `CNMCRBanUserFunc::Encode` | - |
| 2 | `0x14159eb20` | `CNMCRBanUserFunc::EncodeFramed` | - |
| 3 | `0x14159eb80` | `CNMCRBanUserFunc::EncodeDispatch` | - |
| 4 | `0x14159ed40` | `CNMCRBanUserFunc::Decode` | - |
| 5 | `0x14159ec50` | `CNMCRBanUserFunc::DecodeFramed` | - |
| 6 | `0x14159ece0` | `CNMCRBanUserFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa4a0` | `CNMCRBanUserFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRBanUserFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:281`

## CNMCRChangeMyInfoFunc

**class** · size 0x250 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fcd0` · source `src/ms2/placeholder/nmobjects.h:1149` · status partial

RTTI `CNMCRChangeMyInfoFunc` · TD `0x143a8fec8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMChatRoomMemberInfo` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChangeMyInfoFunc` | - | `virtual`<br>`~CNMCRChangeMyInfoFunc(`<br>`) = default` |

### Vftable `0x142f3fcd0` · subobject +0x0 · 9 slots

COL `0x1432a7718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4d90` | `NMScalarDelete_1415f4d90` | - |
| 1 | `0x14159dfc0` | `CNMCRChangeMyInfoFunc::Encode` | - |
| 2 | `0x14159df00` | `CNMCRChangeMyInfoFunc::EncodeFramed` | - |
| 3 | `0x14159df60` | `CNMCRChangeMyInfoFunc::EncodeDispatch` | - |
| 4 | `0x14159e130` | `CNMCRChangeMyInfoFunc::Decode` | - |
| 5 | `0x14159e040` | `CNMCRChangeMyInfoFunc::DecodeFramed` | - |
| 6 | `0x14159e0d0` | `CNMCRChangeMyInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa4b0` | `CNMCRChangeMyInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRChangeMyInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:285`

## CNMCRChangeRoomInfoFunc

**class** · size 0x488 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fc68` · source `src/ms2/placeholder/nmchatroomfunc.h:86` · status partial

RTTI `CNMCRChangeRoomInfoFunc` · TD `0x143a8fe98` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned` | `m_uFlags` |  |
| +0x34 | `char` | `m_szTitle[0x400]` |  |
| +0x434 | `unsigned` | `m_434` |  |
| +0x438 | `unsigned` | `m_438` |  |
| +0x43c | `unsigned` | `m_43c` |  |
| +0x440 | `unsigned __int64` | `m_440` |  |
| +0x448 | `char` | `m_448[0x40]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChangeRoomInfoFunc` | `0x1415ec520` | `virtual`<br>`~CNMCRChangeRoomInfoFunc(`<br>`) = default` |

### Vftable `0x142f3fc68` · subobject +0x0 · 9 slots

COL `0x1432a7690` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4dd0` | `NMScalarDelete_1415f4dd0` | - |
| 1 | `0x14159da30` | `CNMCRChangeRoomInfoFunc::Encode` | - |
| 2 | `0x14159d970` | `CNMCRChangeRoomInfoFunc::EncodeFramed` | - |
| 3 | `0x14159d9d0` | `CNMCRChangeRoomInfoFunc::EncodeDispatch` | - |
| 4 | `0x14159dc70` | `CNMCRChangeRoomInfoFunc::Decode` | - |
| 5 | `0x14159db80` | `CNMCRChangeRoomInfoFunc::DecodeFramed` | - |
| 6 | `0x14159dc10` | `CNMCRChangeRoomInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa4c0` | `CNMCRChangeRoomInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRChangeRoomInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:289`

## CNMCRChatRoomCreatedEvent

**class** · size 0x850 (pin) · bases `CNMEvent` (source) · vftable `0x142f42368` · source `src/ms2/placeholder/nmobjects.h:1168` · status partial

TD `0x143a90f40` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChatRoomInfo` | `m_30` |  |
| +0x630 | `CNMChatRoomMemberInfo` | `m_630` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChatRoomCreatedEvent` | - | `virtual`<br>`~CNMCRChatRoomCreatedEvent(`<br>`) = default` |

### Vftable `0x142f42368` · subobject +0x0 · 12 slots

COL `0x1432aa548` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4e50` | `NMScalarDelete_1415f4e50` | - |
| 1 | `0x1415b7ce0` | `FUN_1415b7ce0` | - |
| 2 | `0x1415b7c20` | `FUN_1415b7c20` | - |
| 3 | `0x1415b7c80` | `FUN_1415b7c80` | - |
| 4 | `0x1415b7e80` | `FUN_1415b7e80` | - |
| 5 | `0x1415b7d90` | `FUN_1415b7d90` | - |
| 6 | `0x1415b7e20` | `FUN_1415b7e20` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa4d0` | `CNMCRChatRoomCreatedEvent::vfunc_8` | - |
| 9 | `0x1415fb3c0` | `FUN_1415fb3c0` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:293`

## CNMCRChatRoomCreatedExEvent

**class** · size 0x730 (pin) · bases `CNMEvent` (source) · vftable `0x142f423f0` · source `src/ms2/placeholder/nmobjects.h:1181` · status partial

TD `0x143a90f70` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChatRoomInfoEx` | `m_30` |  |
| +0x510 | `CNMChatRoomMemberInfo` | `m_510` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChatRoomCreatedExEvent` | - | `virtual`<br>`~CNMCRChatRoomCreatedExEvent(`<br>`) = default` |

### Vftable `0x142f423f0` · subobject +0x0 · 12 slots

COL `0x1432aa5d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4e90` | `NMScalarDelete_1415f4e90` | - |
| 1 | `0x1415b81c0` | `FUN_1415b81c0` | - |
| 2 | `0x1415b8100` | `FUN_1415b8100` | - |
| 3 | `0x1415b8160` | `FUN_1415b8160` | - |
| 4 | `0x1415b8360` | `FUN_1415b8360` | - |
| 5 | `0x1415b8270` | `FUN_1415b8270` | - |
| 6 | `0x1415b8300` | `FUN_1415b8300` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa4e0` | `CNMCRChatRoomCreatedExEvent::vfunc_8` | - |
| 9 | `0x1415fb3d0` | `CNMCRChatRoomCreatedExEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:297`

## CNMCRChatRoomErrorEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f42588` · source `src/ms2/placeholder/nmobjects.h:1194` · status partial

TD `0x143a91018` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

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
| 0 | own | `~CNMCRChatRoomErrorEvent` | - | `virtual`<br>`~CNMCRChatRoomErrorEvent(`<br>`) = default` |

### Vftable `0x142f42588` · subobject +0x0 · 12 slots

COL `0x1432aa768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4ed0` | `NMScalarDelete_1415f4ed0` | - |
| 1 | `0x1415b8f60` | `FUN_1415b8f60` | - |
| 2 | `0x1415b8ea0` | `FUN_1415b8ea0` | - |
| 3 | `0x1415b8f00` | `FUN_1415b8f00` | - |
| 4 | `0x1415b90c0` | `FUN_1415b90c0` | - |
| 5 | `0x1415b8fd0` | `FUN_1415b8fd0` | - |
| 6 | `0x1415b9060` | `FUN_1415b9060` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa4f0` | `CNMCRChatRoomErrorEvent::vfunc_8` | - |
| 9 | `0x1415fb3e0` | `CNMCRChatRoomErrorEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:301`

## CNMCRChatRoomEstablishedEvent

**class** · size 0x850 (pin) · bases `CNMEvent` (source) · vftable `0x142f42478` · source `src/ms2/placeholder/nmobjects.h:1205` · status partial

TD `0x143a90fa8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChatRoomInfo` | `m_30` |  |
| +0x630 | `CNMChatRoomMemberInfo` | `m_630` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChatRoomEstablishedEvent` | - | `virtual`<br>`~CNMCRChatRoomEstablishedEvent(`<br>`) = default` |

### Vftable `0x142f42478` · subobject +0x0 · 12 slots

COL `0x1432aa658` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4f10` | `NMScalarDelete_1415f4f10` | - |
| 1 | `0x1415b86a0` | `FUN_1415b86a0` | - |
| 2 | `0x1415b85e0` | `FUN_1415b85e0` | - |
| 3 | `0x1415b8640` | `FUN_1415b8640` | - |
| 4 | `0x1415b8840` | `FUN_1415b8840` | - |
| 5 | `0x1415b8750` | `FUN_1415b8750` | - |
| 6 | `0x1415b87e0` | `FUN_1415b87e0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa500` | `CNMCRChatRoomEstablishedEvent::vfunc_8` | - |
| 9 | `0x1415fb3f0` | `CNMCRChatRoomEstablishedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:305`

## CNMCRChatRoomEstablishedExEvent

**class** · size 0x730 (pin) · bases `CNMEvent` (source) · vftable `0x142f42500` · source `src/ms2/placeholder/nmobjects.h:1218` · status partial

TD `0x143a90fe0` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChatRoomInfoEx` | `m_30` |  |
| +0x510 | `CNMChatRoomMemberInfo` | `m_510` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChatRoomEstablishedExEvent` | - | `virtual`<br>`~CNMCRChatRoomEstablishedExEvent(`<br>`) = default` |

### Vftable `0x142f42500` · subobject +0x0 · 12 slots

COL `0x1432aa6e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4f50` | `NMScalarDelete_1415f4f50` | - |
| 1 | `0x1415b8b80` | `FUN_1415b8b80` | - |
| 2 | `0x1415b8ac0` | `FUN_1415b8ac0` | - |
| 3 | `0x1415b8b20` | `FUN_1415b8b20` | - |
| 4 | `0x1415b8d20` | `FUN_1415b8d20` | - |
| 5 | `0x1415b8c30` | `FUN_1415b8c30` | - |
| 6 | `0x1415b8cc0` | `FUN_1415b8cc0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa510` | `CNMCRChatRoomEstablishedExEvent::vfunc_8` | - |
| 9 | `0x1415fb400` | `CNMCRChatRoomEstablishedExEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:309`

## CNMCRChatRoomInfoEvent

**class** · size 0x850 (pin) · bases `CNMEvent` (source) · vftable `0x142f42690` · source `src/ms2/placeholder/nmobjects.h:1231` · status partial

TD `0x143a91078` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChatRoomInfo` | `m_30` |  |
| +0x630 | `CNMChatRoomMemberInfo` | `m_630` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChatRoomInfoEvent` | - | `virtual`<br>`~CNMCRChatRoomInfoEvent(`<br>`) = default` |

### Vftable `0x142f42690` · subobject +0x0 · 12 slots

COL `0x1432aa878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4f90` | `NMScalarDelete_1415f4f90` | - |
| 1 | `0x1415b9cf0` | `FUN_1415b9cf0` | - |
| 2 | `0x1415b9c30` | `FUN_1415b9c30` | - |
| 3 | `0x1415b9c90` | `FUN_1415b9c90` | - |
| 4 | `0x1415b9e90` | `FUN_1415b9e90` | - |
| 5 | `0x1415b9da0` | `FUN_1415b9da0` | - |
| 6 | `0x1415b9e30` | `FUN_1415b9e30` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa520` | `CNMCRChatRoomInfoEvent::vfunc_8` | - |
| 9 | `0x1415fb410` | `CNMCRChatRoomInfoEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:313`

## CNMCRChatRoomInfoExEvent

**class** · size 0x730 (pin) · bases `CNMEvent` (source) · vftable `0x142f42710` · source `src/ms2/placeholder/nmobjects.h:1244` · status partial

TD `0x143a910a8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChatRoomInfoEx` | `m_30` |  |
| +0x510 | `CNMChatRoomMemberInfo` | `m_510` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChatRoomInfoExEvent` | - | `virtual`<br>`~CNMCRChatRoomInfoExEvent(`<br>`) = default` |

### Vftable `0x142f42710` · subobject +0x0 · 12 slots

COL `0x1432aa900` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f4fd0` | `NMScalarDelete_1415f4fd0` | - |
| 1 | `0x1415ba1d0` | `FUN_1415ba1d0` | - |
| 2 | `0x1415ba110` | `FUN_1415ba110` | - |
| 3 | `0x1415ba170` | `FUN_1415ba170` | - |
| 4 | `0x1415ba370` | `FUN_1415ba370` | - |
| 5 | `0x1415ba280` | `FUN_1415ba280` | - |
| 6 | `0x1415ba310` | `FUN_1415ba310` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa530` | `CNMCRChatRoomInfoExEvent::vfunc_8` | - |
| 9 | `0x1415fb420` | `CNMCRChatRoomInfoExEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:317`

## CNMCRChatRoomMemberEvent

**class** · size 0x488 (pin) · bases `CNMEvent` (source) · vftable `0x142f42608` · source `src/ms2/placeholder/nmobjects.h:1257` · status partial

TD `0x143a91048` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `std::vector<CNMChatRoomMemberInfo>` | `m_30` |  |
| +0x48 | `CNMChatRoomMemberInfo` | `m_48` |  |
| +0x268 | `CNMChatRoomMemberInfo` | `m_268` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChatRoomMemberEvent` | - | `virtual`<br>`~CNMCRChatRoomMemberEvent(`<br>`) = default` |

### Vftable `0x142f42608` · subobject +0x0 · 12 slots

COL `0x1432aa7f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5010` | `NMScalarDelete_1415f5010` | - |
| 1 | `0x1415b95b0` | `FUN_1415b95b0` | - |
| 2 | `0x1415b94f0` | `FUN_1415b94f0` | - |
| 3 | `0x1415b9550` | `FUN_1415b9550` | - |
| 4 | `0x1415b97f0` | `FUN_1415b97f0` | - |
| 5 | `0x1415b9700` | `FUN_1415b9700` | - |
| 6 | `0x1415b9790` | `FUN_1415b9790` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa540` | `CNMCRChatRoomMemberEvent::vfunc_8` | - |
| 9 | `0x1415fb430` | `CNMCRChatRoomMemberEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:321`

## CNMCRChatRoomMessageReceivedEvent

**class** · size 0x6a8 (pin) · bases `CNMEvent` (source) · vftable `0x142f42798` · source `src/ms2/placeholder/nmobjects.h:1271` · status partial

TD `0x143a910d8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChatMessage` | `m_30` |  |
| +0x6a0 | `int` | `m_6a0` |  |
| +0x6a4 | `int` | `m_6a4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRChatRoomMessageReceivedEvent` | - | `virtual`<br>`~CNMCRChatRoomMessageRecei`<br>`vedEvent() = default` |

### Vftable `0x142f42798` · subobject +0x0 · 12 slots

COL `0x1432aa988` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5050` | `NMScalarDelete_1415f5050` | - |
| 1 | `0x1415ba620` | `FUN_1415ba620` | - |
| 2 | `0x1415ba560` | `FUN_1415ba560` | - |
| 3 | `0x1415ba5c0` | `FUN_1415ba5c0` | - |
| 4 | `0x1415ba7c0` | `FUN_1415ba7c0` | - |
| 5 | `0x1415ba6d0` | `FUN_1415ba6d0` | - |
| 6 | `0x1415ba760` | `FUN_1415ba760` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa550` | `CNMCRChatRoomMessageReceivedEvent::`<br>`vfunc_8` | - |
| 9 | `0x1415fb440` | `CNMCRChatRoomMessageReceivedEvent::`<br>`vfunc_9` | - |
| 10 | `0x1415fb2d0` | `CNMCRChatRoomMessageReceivedEvent::`<br>`vfunc_10` | - |
| 11 | `0x1415fb920` | `CNMCRChatRoomMessageReceivedEvent::`<br>`vfunc_11` | - |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:325`

## CNMCRCloseFunc

**class** · size 0x30 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fb38` · source `src/ms2/placeholder/nmchatroomfunc.h:67` · status partial

RTTI `CNMCRCloseFunc` · TD `0x143a8fe10` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRCloseFunc` | `0x1415ec760` | `virtual ~CNMCRCloseFunc(`<br>`) = default` |

### Vftable `0x142f3fb38` · subobject +0x0 · 9 slots

COL `0x1432a74f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5090` | `NMScalarDelete_1415f5090` | - |
| 1 | `0x14159ce30` | `CNMCRCloseFunc::Encode` | - |
| 2 | `0x14159cd70` | `CNMCRCloseFunc::EncodeFramed` | - |
| 3 | `0x14159cdd0` | `CNMCRCloseFunc::EncodeDispatch` | - |
| 4 | `0x14159cf70` | `CNMCRCloseFunc::Decode` | - |
| 5 | `0x14159ce80` | `CNMCRCloseFunc::DecodeFramed` | - |
| 6 | `0x14159cf10` | `CNMCRCloseFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa560` | `CNMCRCloseFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRCloseFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:329`

## CNMCreateChannelFunc

**class** · size 0x30 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f9f8` · source `src/ms2/placeholder/nmobjects.h:2031` · status partial

RTTI `CNMCreateChannelFunc` · TD `0x143a8fd80` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCreateChannelFunc` | - | `virtual`<br>`~CNMCreateChannelFunc()`<br>`= default` |

### Vftable `0x142f3f9f8` · subobject +0x0 · 9 slots

COL `0x1432a7360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5ed0` | `NMScalarDelete_1415f5ed0` | - |
| 1 | `0x14159c1d0` | `CNMCreateChannelFunc::Encode` | - |
| 2 | `0x14159c110` | `CNMCreateChannelFunc::EncodeFramed` | - |
| 3 | `0x14159c170` | `CNMCreateChannelFunc::EncodeDispatch` | - |
| 4 | `0x14159c310` | `CNMCreateChannelFunc::Decode` | - |
| 5 | `0x14159c220` | `CNMCreateChannelFunc::DecodeFramed` | - |
| 6 | `0x14159c2b0` | `CNMCreateChannelFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa810` | `CNMCreateChannelFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCreateChannelFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:497`

## CNMCreateChatRoomExFunc

**class** · size 0x758 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f850` · source `src/ms2/placeholder/nmobjects.h:83` · status partial

RTTI `CNMCreateChatRoomExFunc` · TD `0x143a8fcb8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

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
| - | `int` | `m_754` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCreateChatRoomExFunc` | - | `virtual`<br>`~CNMCreateChatRoomExFunc(`<br>`) = default` |

### Vftable `0x142f3f850` · subobject +0x0 · 9 slots

COL `0x1432a7140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5f10` | `NMScalarDelete_1415f5f10` | - |
| 1 | `0x14159a7f0` | `CNMCreateChatRoomExFunc::Encode` | - |
| 2 | `0x14159a730` | `CNMCreateChatRoomExFunc::EncodeFramed` | - |
| 3 | `0x14159a790` | `CNMCreateChatRoomExFunc::EncodeDispatch` | - |
| 4 | `0x14159a9d0` | `CNMCreateChatRoomExFunc::Decode` | - |
| 5 | `0x14159a8e0` | `CNMCreateChatRoomExFunc::DecodeFramed` | - |
| 6 | `0x14159a970` | `CNMCreateChatRoomExFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa820` | `CNMCreateChatRoomExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCreateChatRoomExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:501`

## CNMCreateChatRoomFunc

**class** · size 0x878 (pin) · bases `CNMFunc` (source) · vftable `0x142f3f7e8` · source `src/ms2/placeholder/nmobjects.h:144` · status partial

RTTI `CNMCreateChatRoomFunc` · TD `0x143a8fc88` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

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
| +0x870 | `unsigned short` | `m_870` |  |
| - | `unsigned char` | `m_872[0x6]` | tail padding |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCreateChatRoomFunc` | - | `virtual`<br>`~CNMCreateChatRoomFunc(`<br>`) = default` |

### Vftable `0x142f3f7e8` · subobject +0x0 · 9 slots

COL `0x1432a70b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5f50` | `NMScalarDelete_1415f5f50` | - |
| 1 | `0x14159a1c0` | `CNMCreateChatRoomFunc::Encode` | - |
| 2 | `0x14159a100` | `CNMCreateChatRoomFunc::EncodeFramed` | - |
| 3 | `0x14159a160` | `CNMCreateChatRoomFunc::EncodeDispatch` | - |
| 4 | `0x14159a390` | `CNMCreateChatRoomFunc::Decode` | - |
| 5 | `0x14159a2a0` | `CNMCreateChatRoomFunc::DecodeFramed` | - |
| 6 | `0x14159a330` | `CNMCreateChatRoomFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa830` | `CNMCreateChatRoomFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCreateChatRoomFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:505`

## CNMCRGetMemberInfoFunc

**class** · size 0x258 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fee0` · source `src/ms2/placeholder/nmchatroomfunc.h:196` · status partial

RTTI `CNMCRGetMemberInfoFunc` · TD `0x143a8ffb0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned` | `m_uWhich` |  |
| +0x34 | `unsigned` | `m_34` |  |
| +0x38 | `CNMChatRoomMemberInfo` | `m_info` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRGetMemberInfoFunc` | `0x1415ec780` | `virtual`<br>`~CNMCRGetMemberInfoFunc(`<br>`) = default` |

### Vftable `0x142f3fee0` · subobject +0x0 · 9 slots

COL `0x1432a79c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f50d0` | `NMScalarDelete_1415f50d0` | - |
| 1 | `0x14159f3d0` | `CNMCRGetMemberInfoFunc::Encode` | - |
| 2 | `0x14159f310` | `CNMCRGetMemberInfoFunc::EncodeFramed` | - |
| 3 | `0x14159f370` | `CNMCRGetMemberInfoFunc::EncodeDispatch` | - |
| 4 | `0x14159f550` | `CNMCRGetMemberInfoFunc::Decode` | - |
| 5 | `0x14159f460` | `CNMCRGetMemberInfoFunc::DecodeFramed` | - |
| 6 | `0x14159f4f0` | `CNMCRGetMemberInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa570` | `CNMCRGetMemberInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRGetMemberInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:333`

## CNMCRGetMemberListFunc

**class** · size 0x48 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fd38` · source `src/ms2/placeholder/nmchatroomfunc.h:113` · status partial

RTTI `CNMCRGetMemberListFunc` · TD `0x143a8fef8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `std::vector<CNMChatRoomMemberInfo>` | `m_aMembers` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRGetMemberListFunc` | `0x1415ec7b0` | `virtual`<br>`~CNMCRGetMemberListFunc(`<br>`) = default` |

### Vftable `0x142f3fd38` · subobject +0x0 · 9 slots

COL `0x1432a77a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5110` | `NMScalarDelete_1415f5110` | - |
| 1 | `0x14159e330` | `CNMCRGetMemberListFunc::Encode` | - |
| 2 | `0x14159e270` | `CNMCRGetMemberListFunc::EncodeFramed` | - |
| 3 | `0x14159e2d0` | `CNMCRGetMemberListFunc::EncodeDispatch` | - |
| 4 | `0x14159e510` | `CNMCRGetMemberListFunc::Decode` | - |
| 5 | `0x14159e420` | `CNMCRGetMemberListFunc::DecodeFramed` | - |
| 6 | `0x14159e4b0` | `CNMCRGetMemberListFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa580` | `CNMCRGetMemberListFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRGetMemberListFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:337`

## CNMCRGetRoomInfoExFunc

**class** · size 0x510 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fc00` · source `src/ms2/placeholder/nmchatroomfunc.h:218` · status partial

RTTI `CNMCRGetRoomInfoExFunc` · TD `0x143a8fe68` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMChatRoomInfoEx` | `m_info` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRGetRoomInfoExFunc` | `0x1415ec7e0` | `virtual`<br>`~CNMCRGetRoomInfoExFunc(`<br>`) = default` |

### Vftable `0x142f3fc00` · subobject +0x0 · 9 slots

COL `0x1432a7608` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5150` | `NMScalarDelete_1415f5150` | - |
| 1 | `0x14159d4e0` | `CNMCRGetRoomInfoExFunc::Encode` | - |
| 2 | `0x14159d420` | `CNMCRGetRoomInfoExFunc::EncodeFramed` | - |
| 3 | `0x14159d480` | `CNMCRGetRoomInfoExFunc::EncodeDispatch` | - |
| 4 | `0x14159d650` | `CNMCRGetRoomInfoExFunc::Decode` | - |
| 5 | `0x14159d560` | `CNMCRGetRoomInfoExFunc::DecodeFramed` | - |
| 6 | `0x14159d5f0` | `CNMCRGetRoomInfoExFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa590` | `CNMCRGetRoomInfoExFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRGetRoomInfoExFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:341`

## CNMCRGetRoomInfoFunc

**class** · size 0x630 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fb98` · source `src/ms2/placeholder/nmobjects.h:1286` · status partial

RTTI `CNMCRGetRoomInfoFunc` · TD `0x143a8fe38` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMChatRoomInfo` | `m_room` | (reply) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRGetRoomInfoFunc` | - | `virtual`<br>`~CNMCRGetRoomInfoFunc()`<br>`= default` |

### Vftable `0x142f3fb98` · subobject +0x0 · 9 slots

COL `0x1432a7580` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5190` | `NMScalarDelete_1415f5190` | - |
| 1 | `0x14159d150` | `CNMCRGetRoomInfoFunc::Encode` | - |
| 2 | `0x14159d090` | `CNMCRGetRoomInfoFunc::EncodeFramed` | - |
| 3 | `0x14159d0f0` | `CNMCRGetRoomInfoFunc::EncodeDispatch` | - |
| 4 | `0x14159d2c0` | `CNMCRGetRoomInfoFunc::Decode` | - |
| 5 | `0x14159d1d0` | `CNMCRGetRoomInfoFunc::DecodeFramed` | - |
| 6 | `0x14159d260` | `CNMCRGetRoomInfoFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa5a0` | `CNMCRGetRoomInfoFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRGetRoomInfoFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:345`

## CNMCRInviteUserFunc

**class** · size 0x830 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fda0` · source `src/ms2/placeholder/nmchatroomfunc.h:133` · status partial

RTTI `CNMCRInviteUserFunc` · TD `0x143a8ff28` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_szUser[0x400]` |  |
| +0x430 | `char` | `m_szMessage[0x400]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRInviteUserFunc` | `0x1415ec840` | `virtual`<br>`~CNMCRInviteUserFunc(`<br>`) = default` |

### Vftable `0x142f3fda0` · subobject +0x0 · 9 slots

COL `0x1432a7828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f51d0` | `NMScalarDelete_1415f51d0` | - |
| 1 | `0x14159e840` | `CNMCRInviteUserFunc::Encode` | - |
| 2 | `0x14159e780` | `CNMCRInviteUserFunc::EncodeFramed` | - |
| 3 | `0x14159e7e0` | `CNMCRInviteUserFunc::EncodeDispatch` | - |
| 4 | `0x14159e9b0` | `CNMCRInviteUserFunc::Decode` | - |
| 5 | `0x14159e8c0` | `CNMCRInviteUserFunc::DecodeFramed` | - |
| 6 | `0x14159e950` | `CNMCRInviteUserFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa5b0` | `CNMCRInviteUserFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRInviteUserFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:349`

## CNMCRRegisterCallbackFunc

**class** · size 0x40 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fac8` · source `src/ms2/placeholder/nmchatroomfunc.h:45` · status partial

RTTI `CNMCRRegisterCallbackFunc` · TD `0x143a8fde0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `HWND` | `m_hWnd` |  |
| +0x38 | `unsigned` | `m_uMsg` |  |
| +0x3c | `unsigned` | `m_3c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRRegisterCallbackFunc` | `0x1415ec860` | `virtual`<br>`~CNMCRRegisterCallbackFunc(`<br>`) = default` |

### Vftable `0x142f3fac8` · subobject +0x0 · 9 slots

COL `0x1432a7470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5210` | `NMScalarDelete_1415f5210` | - |
| 1 | `0x14159cae0` | `CNMCRRegisterCallbackFunc::Encode` | - |
| 2 | `0x14159ca20` | `CNMCRRegisterCallbackFunc::EncodeFramed` | - |
| 3 | `0x14159ca80` | `CNMCRRegisterCallbackFunc::EncodeDispatch` | - |
| 4 | `0x14159cc50` | `CNMCRRegisterCallbackFunc::Decode` | - |
| 5 | `0x14159cb60` | `CNMCRRegisterCallbackFunc::DecodeFramed` | - |
| 6 | `0x14159cbf0` | `CNMCRRegisterCallbackFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa5c0` | `CNMCRRegisterCallbackFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRRegisterCallbackFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:353`

## CNMCRSendChatMessageFunc

**class** · size 0x6f0 (pin) · bases `CNMFunc` (source) · vftable `0x142f3fe70` · source `src/ms2/placeholder/nmchatroomfunc.h:175` · status partial

RTTI `CNMCRSendChatMessageFunc` · TD `0x143a8ff80` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned __int64` | `m_aKeys[10]` |  |
| +0x80 | `CNMChatMessage` | `m_msg` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCRSendChatMessageFunc` | `0x1415ec880` | `virtual`<br>`~CNMCRSendChatMessageFunc(`<br>`) = default` |

### Vftable `0x142f3fe70` · subobject +0x0 · 9 slots

COL `0x1432a7938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5250` | `NMScalarDelete_1415f5250` | - |
| 1 | `0x14159efc0` | `CNMCRSendChatMessageFunc::Encode` | - |
| 2 | `0x14159ef00` | `CNMCRSendChatMessageFunc::EncodeFramed` | - |
| 3 | `0x14159ef60` | `CNMCRSendChatMessageFunc::EncodeDispatch` | - |
| 4 | `0x14159f160` | `CNMCRSendChatMessageFunc::Decode` | - |
| 5 | `0x14159f070` | `CNMCRSendChatMessageFunc::DecodeFramed` | - |
| 6 | `0x14159f100` | `CNMCRSendChatMessageFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa5d0` | `CNMCRSendChatMessageFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCRSendChatMessageFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:357`

## CNMCSChatMessageReceivedEvent

**class** · size 0x6a8 (pin) · bases `CNMEvent` (source) · vftable `0x142f42d58` · source `src/ms2/placeholder/nmobjects.h:1306` · status partial

TD `0x143a91308` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_28` |  |
| +0x2c | `int` | `m_2c` |  |
| +0x30 | `CNMChatMessage` | `m_30` |  |
| +0x6a0 | `int` | `m_6a0` |  |
| +0x6a4 | `int` | `m_6a4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCSChatMessageReceivedEvent` | - | `virtual`<br>`~CNMCSChatMessageReceivedEvent(`<br>`) = default` |

### Vftable `0x142f42d58` · subobject +0x0 · 12 slots

COL `0x1432aaf60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5290` | `NMScalarDelete_1415f5290` | - |
| 1 | `0x1415bd890` | `FUN_1415bd890` | - |
| 2 | `0x1415bd7d0` | `FUN_1415bd7d0` | - |
| 3 | `0x1415bd830` | `FUN_1415bd830` | - |
| 4 | `0x1415bda10` | `FUN_1415bda10` | - |
| 5 | `0x1415bd920` | `FUN_1415bd920` | - |
| 6 | `0x1415bd9b0` | `FUN_1415bd9b0` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa5e0` | `CNMCSChatMessageReceivedEvent::vfunc_8` | - |
| 9 | `0x1415fb450` | `CNMCSChatMessageReceivedEvent::vfunc_9` | - |
| 10 | `0x1415fb2f0` | `CNMCSChatMessageReceivedEvent::vfunc_10` | - |
| 11 | `0x1415fb940` | `CNMCSChatMessageReceivedEvent::vfunc_11` | - |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:361`

## CNMCSLock

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/nmfunc.h:1349` · status partial

flags: assumed-names, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CRITICAL_SECTION*` | `m_pcs` |  |

## CNMCSMultiChatCreatedEvent

**class** · size 0x30 (pin) · bases `CNMEvent` (source) · vftable `0x142f42de0` · source `src/ms2/placeholder/nmobjects.h:1321` · status partial

TD `0x143a91340` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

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
| 0 | own | `~CNMCSMultiChatCreatedEvent` | - | `virtual`<br>`~CNMCSMultiChatCreatedEvent(`<br>`) = default` |

### Vftable `0x142f42de0` · subobject +0x0 · 12 slots

COL `0x1432aafe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5310` | `NMScalarDelete_1415f5310` | - |
| 1 | `0x1415bdc40` | `FUN_1415bdc40` | - |
| 2 | `0x1415bdb80` | `FUN_1415bdb80` | - |
| 3 | `0x1415bdbe0` | `FUN_1415bdbe0` | - |
| 4 | `0x1415bdda0` | `FUN_1415bdda0` | - |
| 5 | `0x1415bdcb0` | `FUN_1415bdcb0` | - |
| 6 | `0x1415bdd40` | `FUN_1415bdd40` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa5f0` | `CNMCSMultiChatCreatedEvent::vfunc_8` | - |
| 9 | `0x1415fb460` | `CNMCSMultiChatCreatedEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:365`

## CNMCSSendChatMessageFunc

**class** · size 0x6a0 (pin) · bases `CNMFunc` (source) · vftable `0x142f402a0` · source `src/ms2/placeholder/nmobjects.h:1332` · status partial

RTTI `CNMCSSendChatMessageFunc` · TD `0x143a90170` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMChatMessage` | `m_30` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCSSendChatMessageFunc` | - | `virtual`<br>`~CNMCSSendChatMessageFunc(`<br>`) = default` |

### Vftable `0x142f402a0` · subobject +0x0 · 9 slots

COL `0x1432a7e88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5350` | `NMScalarDelete_1415f5350` | - |
| 1 | `0x1415a1780` | `CNMCSSendChatMessageFunc::Encode` | - |
| 2 | `0x1415a16c0` | `CNMCSSendChatMessageFunc::EncodeFramed` | - |
| 3 | `0x1415a1720` | `CNMCSSendChatMessageFunc::EncodeDispatch` | - |
| 4 | `0x1415a18f0` | `CNMCSSendChatMessageFunc::Decode` | - |
| 5 | `0x1415a1800` | `CNMCSSendChatMessageFunc::DecodeFramed` | - |
| 6 | `0x1415a1890` | `CNMCSSendChatMessageFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa600` | `CNMCSSendChatMessageFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCSSendChatMessageFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:369`

## CNMCustomMessageEvent

**class** · size 0x1040 (pin) · bases `CNMEvent` (source) · vftable `0x142f41a18` · source `src/ms2/placeholder/nmobjects.h:2068` · status partial

RTTI `CNMCustomMessageEvent` · TD `0x143a90bc8` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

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
| 0 | own | `~CNMCustomMessageEvent` | - | `virtual`<br>`~CNMCustomMessageEvent(`<br>`) = default` |

### Vftable `0x142f41a18` · subobject +0x0 · 12 slots

COL `0x1432a9bb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5f90` | `NMScalarDelete_1415f5f90` | - |
| 1 | `0x1415b36d0` | `CNMCustomMessageEvent::Encode` | - |
| 2 | `0x1415b3610` | `CNMCustomMessageEvent::EncodeFramed` | - |
| 3 | `0x1415b3670` | `CNMCustomMessageEvent::EncodeDispatch` | - |
| 4 | `0x1415b3830` | `CNMCustomMessageEvent::Decode` | - |
| 5 | `0x1415b3740` | `CNMCustomMessageEvent::DecodeFramed` | - |
| 6 | `0x1415b37d0` | `CNMCustomMessageEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa840` | `CNMCustomMessageEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMCustomMessageEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1004`

## CNMCustomNotifyData

**class** · size 0x1d0 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3c9a0` · source `src/ms2/placeholder/nmobjects.h:169` · status partial

RTTI `CNMCustomNotifyData` · TD `0x143a8e818` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_10` |  |
| +0x14 | `int` | `m_14` |  |
| +0x18 | `long long` | `m_18` |  |
| +0x20 | `int` | `m_20` |  |
| +0x24 | `int` | `m_24` |  |
| +0x28 | `long long` | `m_28` |  |
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `char` | `m_38[0x40]` |  |
| +0x78 | `char` | `m_78[0x40]` |  |
| +0xb8 | `char` | `m_b8[0x100]` |  |
| +0x1b8 | `unsigned short` | `m_1b8` |  |
| +0x1ba | `unsigned short` | `m_1ba` |  |
| +0x1bc | `unsigned char` | `m_1bc[0x2]` |  |
| +0x1be | `unsigned short` | `m_1be` |  |
| +0x1c0 | `unsigned char` | `m_1c0[0x8]` |  |
| +0x1c8 | `int` | `m_1c8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCustomNotifyData` | - | `virtual`<br>`~CNMCustomNotifyData() =`<br>`default` |

### Vftable `0x142f3c9a0` · subobject +0x0 · 8 slots

COL `0x1432a36d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f5fd0` | `NMScalarDelete_1415f5fd0` | - |
| 1 | `0x14157a420` | `CNMCustomNotifyData::Encode` | - |
| 2 | `0x14157a360` | `CNMCustomNotifyData::EncodeFramed` | - |
| 3 | `0x14157a3c0` | `CNMCustomNotifyData::EncodeDispatch` | - |
| 4 | `0x14157a660` | `CNMCustomNotifyData::Decode` | - |
| 5 | `0x14157a570` | `CNMCustomNotifyData::DecodeFramed` | - |
| 6 | `0x14157a600` | `CNMCustomNotifyData::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMCustomNotifyData@@6B@`

## CNMCustomNotifyEvent

**class** · size 0x1f8 (pin) · bases `CNMEvent` (source) · vftable `0x142f41e28` · source `src/ms2/placeholder/nmobjects.h:2087` · status partial

RTTI `CNMCustomNotifyEvent` · TD `0x143a90d40` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMEvent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CNMCustomNotifyData` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCustomNotifyEvent` | - | `virtual`<br>`~CNMCustomNotifyEvent()`<br>`= default` |

### Vftable `0x142f41e28` · subobject +0x0 · 12 slots

COL `0x1432a9ff8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6010` | `NMScalarDelete_1415f6010` | - |
| 1 | `0x1415b5760` | `CNMCustomNotifyEvent::Encode` | - |
| 2 | `0x1415b56a0` | `CNMCustomNotifyEvent::EncodeFramed` | - |
| 3 | `0x1415b5700` | `CNMCustomNotifyEvent::EncodeDispatch` | - |
| 4 | `0x1415b58c0` | `CNMCustomNotifyEvent::Decode` | - |
| 5 | `0x1415b57d0` | `CNMCustomNotifyEvent::DecodeFramed` | - |
| 6 | `0x1415b5860` | `CNMCustomNotifyEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa850` | `CNMCustomNotifyEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMCustomNotifyEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:1008`

## CNMCustomNotifyFunc

**class** · size 0x200 (pin) · bases `CNMFunc` (source) · vftable `0x142f40668` · source `src/ms2/placeholder/nmobjects.h:203` · status partial

RTTI `CNMCustomNotifyFunc` · TD `0x143a90318` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CNMCustomNotifyData` | `m_data` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMCustomNotifyFunc` | - | `virtual`<br>`~CNMCustomNotifyFunc() =`<br>`default` |

### Vftable `0x142f40668` · subobject +0x0 · 9 slots

COL `0x1432a8350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6050` | `NMScalarDelete_1415f6050` | - |
| 1 | `0x1415a3980` | `CNMCustomNotifyFunc::Encode` | - |
| 2 | `0x1415a38c0` | `CNMCustomNotifyFunc::EncodeFramed` | - |
| 3 | `0x1415a3920` | `CNMCustomNotifyFunc::EncodeDispatch` | - |
| 4 | `0x1415a3af0` | `CNMCustomNotifyFunc::Decode` | - |
| 5 | `0x1415a3a00` | `CNMCustomNotifyFunc::DecodeFramed` | - |
| 6 | `0x1415a3a90` | `CNMCustomNotifyFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa860` | `CNMCustomNotifyFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMCustomNotifyFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:509`

## CNMDefaultUserInfo

**class** · size 0xb0 (pin) · bases `CNMSerializable` (source) · vftable `0x142f3bdf0` · source `src/ms2/placeholder/nmfunc.h:196` · status partial

RTTI `CNMDefaultUserInfo` · TD `0x143a8e080` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `char` | `m_10[0x40]` |  |
| +0x50 | `__int64` | `m_50` |  |
| +0x58 | `int` | `m_58` |  |
| +0x5c | `char` | `m_5c[0x40]` |  |
| +0x9c | `int` | `m_9c` |  |
| +0xa0 | `int` | `m_a0` |  |
| +0xa4 | `int` | `m_a4` |  |
| +0xa8 | `short` | `m_a8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMDefaultUserInfo` | `0x1415ed1c0` | `virtual`<br>`~CNMDefaultUserInfo()`<br>`= default` |

### Vftable `0x142f3bdf0` · subobject +0x0 · 8 slots

COL `0x1432a2028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6090` | `NMScalarDelete_1415f6090` | - |
| 1 | `0x14156d320` | `CNMDefaultUserInfo::Encode` | - |
| 2 | `0x14156d260` | `CNMDefaultUserInfo::EncodeFramed` | - |
| 3 | `0x14156d2c0` | `CNMDefaultUserInfo::EncodeDispatch` | - |
| 4 | `0x14156d4f0` | `CNMDefaultUserInfo::Decode` | - |
| 5 | `0x14156d400` | `CNMDefaultUserInfo::DecodeFramed` | - |
| 6 | `0x14156d490` | `CNMDefaultUserInfo::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |

Vftable symbol(s): `??_7CNMDefaultUserInfo@@6B@`

## CNMDeleteCategoryFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3df90` · source `src/ms2/placeholder/nmobjects.h:2107` · status partial

RTTI `CNMDeleteCategoryFunc` · TD `0x143a8f170` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMDeleteCategoryFunc` | - | `virtual`<br>`~CNMDeleteCategoryFunc(`<br>`) = default` |

### Vftable `0x142f3df90` · subobject +0x0 · 9 slots

COL `0x1432a51e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f60d0` | `NMScalarDelete_1415f60d0` | - |
| 1 | `0x141589440` | `CNMDeleteCategoryFunc::Encode` | - |
| 2 | `0x141589380` | `CNMDeleteCategoryFunc::EncodeFramed` | - |
| 3 | `0x1415893e0` | `CNMDeleteCategoryFunc::EncodeDispatch` | - |
| 4 | `0x1415895b0` | `CNMDeleteCategoryFunc::Decode` | - |
| 5 | `0x1415894c0` | `CNMDeleteCategoryFunc::DecodeFramed` | - |
| 6 | `0x141589550` | `CNMDeleteCategoryFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa870` | `CNMDeleteCategoryFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMDeleteCategoryFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:513`

## CNMDeleteFriendFromCategoryFunc

**class** · size 0x50 (pin) · bases `CNMFunc` (source) · vftable `0x142f3de48` · source `src/ms2/placeholder/nmobjects.h:2127` · status partial

RTTI `CNMDeleteFriendFromCategoryFunc` · TD `0x143a8f0d8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMDeleteFriendFromCategoryFunc` | - | `virtual`<br>`~CNMDeleteFriendFromCategoryFunc(`<br>`) = default` |

### Vftable `0x142f3de48` · subobject +0x0 · 9 slots

COL `0x1432a5050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6110` | `NMScalarDelete_1415f6110` | - |
| 1 | `0x141588650` | `CNMDeleteFriendFromCategoryFunc::Encode` | - |
| 2 | `0x141588590` | `CNMDeleteFriendFromCategoryFunc::`<br>`EncodeFramed` | - |
| 3 | `0x1415885f0` | `CNMDeleteFriendFromCategoryFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x141588820` | `CNMDeleteFriendFromCategoryFunc::Decode` | - |
| 5 | `0x141588730` | `CNMDeleteFriendFromCategoryFunc::`<br>`DecodeFramed` | - |
| 6 | `0x1415887c0` | `CNMDeleteFriendFromCategoryFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa880` | `CNMDeleteFriendFromCategoryFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMDeleteFriendFromCategoryFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:517`

## CNMDetachFromNMCOServerFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f3cdc0` · source `src/ms2/placeholder/nmobjects.h:2148` · status partial

RTTI `CNMDetachFromNMCOServerFunc` · TD `0x143a8e970` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMDetachFromNMCOServerFunc` | - | `virtual`<br>`~CNMDetachFromNMCOServerFunc(`<br>`) = default` |

### Vftable `0x142f3cdc0` · subobject +0x0 · 9 slots

COL `0x1432a3b10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6150` | `NMScalarDelete_1415f6150` | - |
| 1 | `0x14157e4a0` | `CNMDetachFromNMCOServerFunc::Encode` | - |
| 2 | `0x14157e3e0` | `CNMDetachFromNMCOServerFunc::EncodeFramed` | - |
| 3 | `0x14157e440` | `CNMDetachFromNMCOServerFunc::EncodeDispatch` | - |
| 4 | `0x14157e600` | `CNMDetachFromNMCOServerFunc::Decode` | - |
| 5 | `0x14157e510` | `CNMDetachFromNMCOServerFunc::DecodeFramed` | - |
| 6 | `0x14157e5a0` | `CNMDetachFromNMCOServerFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa890` | `CNMDetachFromNMCOServerFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMDetachFromNMCOServerFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:521`

## CNMDownloadFileFunc

**class** · size 0x230 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ecf0` · source `src/ms2/placeholder/nmfunc.h:1110` · status partial

RTTI `CNMDownloadFileFunc` · TD `0x143a8f790` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_szUrl[0x100]` |  |
| +0x130 | `char` | `m_szPath[0x100]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMDownloadFileFunc` | - | `virtual`<br>`~CNMDownloadFileFunc() =`<br>`default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3ecf0` · subobject +0x0 · 9 slots

COL `0x1432a62e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6190` | `NMScalarDelete_1415f6190` | - |
| 1 | `0x141592ba0` | `CNMDownloadFileFunc::Encode` | - |
| 2 | `0x141592ae0` | `CNMDownloadFileFunc::EncodeFramed` | - |
| 3 | `0x141592b40` | `CNMDownloadFileFunc::EncodeDispatch` | - |
| 4 | `0x141592d10` | `CNMDownloadFileFunc::Decode` | - |
| 5 | `0x141592c20` | `CNMDownloadFileFunc::DecodeFramed` | - |
| 6 | `0x141592cb0` | `CNMDownloadFileFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa8a0` | `CNMDownloadFileFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMDownloadFileFunc@@6B@`

## CNMDownloadGuildMarkFileFunc

**class** · size 0x140 (pin) · bases `CNMFunc` (source) · vftable `0x142f3ec80` · source `src/ms2/placeholder/nmfunc.h:1268` · status partial

RTTI `CNMDownloadGuildMarkFileFunc` · TD `0x143a8f758` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| - | `int` | `m_n34` |  |
| +0x38 | `unsigned __int64` | `m_nGuildKey` |  |
| +0x40 | `char` | `m_szPath[0x100]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMDownloadGuildMarkFileFunc` | - | `virtual`<br>`~CNMDownloadGuildMarkFileFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3ec80` · subobject +0x0 · 9 slots

COL `0x1432a6260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f61d0` | `NMScalarDelete_1415f61d0` | - |
| 1 | `0x141592770` | `CNMDownloadGuildMarkFileFunc::Encode` | - |
| 2 | `0x1415926b0` | `CNMDownloadGuildMarkFileFunc::EncodeFramed` | - |
| 3 | `0x141592710` | `CNMDownloadGuildMarkFileFunc::`<br>`EncodeDispatch` | - |
| 4 | `0x1415928f0` | `CNMDownloadGuildMarkFileFunc::Decode` | - |
| 5 | `0x141592800` | `CNMDownloadGuildMarkFileFunc::DecodeFramed` | - |
| 6 | `0x141592890` | `CNMDownloadGuildMarkFileFunc::`<br>`DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa8b0` | `CNMDownloadGuildMarkFileFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMDownloadGuildMarkFileFunc@@6B@`

## CNMEvent

**class** · size 0x28 (pin) · bases `CNMSerializable` (source) · vftable `0x142f416a0` · source `src/ms2/placeholder/nmobjects.h:14` · status partial

RTTI `CNMEvent` · TD `0x143a90a90` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_nEventId` |  |
| +0x14 | `int` | `m_n14` |  |
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x24 | `int` | `m_n24` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMEvent` | - | `virtual ~CNMEvent() = default` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(unsigned int)` |

### Vftable `0x142f416a0` · subobject +0x0 · 12 slots

COL `0x1432a9808` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6210` | `NMScalarDelete_1415f6210` | - |
| 1 | `0x1415b1f90` | `CNMEvent::Encode` | - |
| 2 | `0x1415b1ed0` | `CNMEvent::EncodeFramed` | - |
| 3 | `0x1415b1f30` | `CNMEvent::EncodeDispatch` | - |
| 4 | `0x1415b20b0` | `CNMEvent::Decode` | - |
| 5 | `0x1415b1fc0` | `CNMEvent::DecodeFramed` | - |
| 6 | `0x1415b2050` | `CNMEvent::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa8c0` | `CNMEvent::vfunc_8` | - |
| 9 | `0x1415fb4e0` | `CNMEvent::vfunc_9` | - |
| 10 | `0x1415fb310` | `CNMEvent::vfunc_10` | - |
| 11 | `0x1415fb960` | `CNMEvent::vfunc_11` | yes |

Vftable symbol(s): `??_7CNMEvent@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415eef30.cpp:19`, `src/ms2/unnamed/unit_1415f9410.cpp:1012`

## CNMExecuteCommonFunc

**class** · size 0x438 (pin) · bases `CNMFunc` (source) · vftable `0x142f3eb58` · source `src/ms2/placeholder/nmobjects.h:2168` · status partial

RTTI `CNMExecuteCommonFunc` · TD `0x143a8f6d8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMExecuteCommonFunc` | - | `virtual`<br>`~CNMExecuteCommonFunc()`<br>`= default` |

### Vftable `0x142f3eb58` · subobject +0x0 · 9 slots

COL `0x1432a60c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6250` | `NMScalarDelete_1415f6250` | - |
| 1 | `0x141591760` | `CNMExecuteCommonFunc::Encode` | - |
| 2 | `0x1415916a0` | `CNMExecuteCommonFunc::EncodeFramed` | - |
| 3 | `0x141591700` | `CNMExecuteCommonFunc::EncodeDispatch` | - |
| 4 | `0x1415918d0` | `CNMExecuteCommonFunc::Decode` | - |
| 5 | `0x1415917e0` | `CNMExecuteCommonFunc::DecodeFramed` | - |
| 6 | `0x141591870` | `CNMExecuteCommonFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa8d0` | `CNMExecuteCommonFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMExecuteCommonFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:525`

## CNMExecuteLauncherFunc

**class** · size 0x810 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e6c0` · source `src/ms2/placeholder/nmfunc.h:877` · status partial

RTTI `CNMExecuteLauncherFunc` · TD `0x143a8f4c0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| - | `int` | `m_n34` |  |
| +0x38 | `char` | `m_szArgument[0x7d0]` |  |
| - | `int` | `m_n808` |  |
| - | `int` | `m_n80c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMExecuteLauncherFunc` | - | `virtual`<br>`~CNMExecuteLauncherFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3e6c0` · subobject +0x0 · 9 slots

COL `0x1432a5af0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6290` | `NMScalarDelete_1415f6290` | - |
| 1 | `0x14158e0d0` | `CNMExecuteLauncherFunc::Encode` | - |
| 2 | `0x14158e010` | `CNMExecuteLauncherFunc::EncodeFramed` | - |
| 3 | `0x14158e070` | `CNMExecuteLauncherFunc::EncodeDispatch` | - |
| 4 | `0x14158e280` | `CNMExecuteLauncherFunc::Decode` | - |
| 5 | `0x14158e190` | `CNMExecuteLauncherFunc::DecodeFramed` | - |
| 6 | `0x14158e220` | `CNMExecuteLauncherFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa8e0` | `CNMExecuteLauncherFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMExecuteLauncherFunc@@6B@`

## CNMExecuteNGMInstallerFunc

**class** · size 0x8e0 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e878` · source `src/ms2/placeholder/nmfunc.h:977` · status partial

RTTI `CNMExecuteNGMInstallerFunc` · TD `0x143a8f580` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| - | `int` | `m_n34` |  |
| - | `int` | `m_n38` |  |
| - | `char` | `m_sz3c[0x400]` |  |
| - | `char` | `m_sz43c[0x400]` |  |
| - | `char` | `m_sz83c[0x20]` |  |
| - | `char` | `m_sz85c[0x80]` |  |
| - | `int` | `m_n8dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMExecuteNGMInstallerFunc` | - | `virtual`<br>`~CNMExecuteNGMInstallerFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3e878` · subobject +0x0 · 9 slots

COL `0x1432a5d10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f62d0` | `NMScalarDelete_1415f62d0` | - |
| 1 | `0x14158f940` | `CNMExecuteNGMInstallerFunc::Encode` | - |
| 2 | `0x14158f880` | `CNMExecuteNGMInstallerFunc::EncodeFramed` | - |
| 3 | `0x14158f8e0` | `CNMExecuteNGMInstallerFunc::EncodeDispatch` | - |
| 4 | `0x14158fb30` | `CNMExecuteNGMInstallerFunc::Decode` | - |
| 5 | `0x14158fa40` | `CNMExecuteNGMInstallerFunc::DecodeFramed` | - |
| 6 | `0x14158fad0` | `CNMExecuteNGMInstallerFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa8f0` | `CNMExecuteNGMInstallerFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMExecuteNGMInstallerFunc@@6B@`

## CNMExecuteNGMLauncherFunc

**class** · size 0x8d0 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e808` · source `src/ms2/placeholder/nmfunc.h:949` · status partial

RTTI `CNMExecuteNGMLauncherFunc` · TD `0x143a8f550` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| - | `int` | `m_n34` |  |
| - | `char` | `m_sz38[0x400]` |  |
| - | `int` | `m_n438` |  |
| - | `char` | `m_sz43c[0x400]` |  |
| - | `int` | `m_n83c` |  |
| - | `char` | `m_sz840[0x8]` |  |
| - | `char` | `m_sz848[0x80]` |  |
| - | `int` | `m_n8c8` |  |
| - | `int` | `m_n8cc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMExecuteNGMLauncherFunc` | - | `virtual`<br>`~CNMExecuteNGMLauncherFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3e808` · subobject +0x0 · 9 slots

COL `0x1432a5c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6310` | `NMScalarDelete_1415f6310` | - |
| 1 | `0x14158f280` | `CNMExecuteNGMLauncherFunc::Encode` | - |
| 2 | `0x14158f1c0` | `CNMExecuteNGMLauncherFunc::EncodeFramed` | - |
| 3 | `0x14158f220` | `CNMExecuteNGMLauncherFunc::EncodeDispatch` | - |
| 4 | `0x14158f490` | `CNMExecuteNGMLauncherFunc::Decode` | - |
| 5 | `0x14158f3a0` | `CNMExecuteNGMLauncherFunc::DecodeFramed` | - |
| 6 | `0x14158f430` | `CNMExecuteNGMLauncherFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa900` | `CNMExecuteNGMLauncherFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMExecuteNGMLauncherFunc@@6B@`

## CNMExecuteNGMPatcher2Func

**class** · size 0x8038 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e798` · source `src/ms2/placeholder/nmfunc.h:929` · status partial

RTTI `CNMExecuteNGMPatcher2Func` · TD `0x143a8f520` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_szArgument[0x8000]` |  |
| - | `int` | `m_n8030` |  |
| - | `int` | `m_n8034` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMExecuteNGMPatcher2Func` | - | `virtual`<br>`~CNMExecuteNGMPatcher2Func(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3e798` · subobject +0x0 · 9 slots

COL `0x1432a5c00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6350` | `NMScalarDelete_1415f6350` | - |
| 1 | `0x14158ed20` | `CNMExecuteNGMPatcher2Func::Encode` | - |
| 2 | `0x14158ec60` | `CNMExecuteNGMPatcher2Func::EncodeFramed` | - |
| 3 | `0x14158ecc0` | `CNMExecuteNGMPatcher2Func::EncodeDispatch` | - |
| 4 | `0x14158ee90` | `CNMExecuteNGMPatcher2Func::Decode` | - |
| 5 | `0x14158eda0` | `CNMExecuteNGMPatcher2Func::DecodeFramed` | - |
| 6 | `0x14158ee30` | `CNMExecuteNGMPatcher2Func::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa910` | `CNMExecuteNGMPatcher2Func::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMExecuteNGMPatcher2Func@@6B@`

## CNMExecuteNGMPatcherFunc

**class** · size 0x85f0 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e728` · source `src/ms2/placeholder/nmfunc.h:899` · status partial

RTTI `CNMExecuteNGMPatcherFunc` · TD `0x143a8f4f0` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_nGameCode` |  |
| +0x34 | `char` | `m_sz2[0x7fff]` |  |
| +0x8033 | `char` | `m_sz3[0x104]` |  |
| +0x8137 | `char` | `m_sz4[0x400]` |  |
| - | `char` | `m_pad8537` |  |
| +0x8538 | `int` | `m_n5` |  |
| - | `int` | `m_n6` |  |
| - | `int` | `m_n7` |  |
| +0x8544 | `char` | `m_sz8[0x20]` |  |
| +0x8564 | `int` | `m_n9` |  |
| +0x8568 | `char` | `m_sz10[0x80]` |  |
| +0x85e8 | `int` | `m_n11` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMExecuteNGMPatcherFunc` | - | `virtual`<br>`~CNMExecuteNGMPatcherFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8()` |

### Vftable `0x142f3e728` · subobject +0x0 · 9 slots

COL `0x1432a5b78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6390` | `NMScalarDelete_1415f6390` | - |
| 1 | `0x14158e730` | `CNMExecuteNGMPatcherFunc::Encode` | - |
| 2 | `0x14158e670` | `CNMExecuteNGMPatcherFunc::EncodeFramed` | - |
| 3 | `0x14158e6d0` | `CNMExecuteNGMPatcherFunc::EncodeDispatch` | - |
| 4 | `0x14158e970` | `CNMExecuteNGMPatcherFunc::Decode` | - |
| 5 | `0x14158e880` | `CNMExecuteNGMPatcherFunc::DecodeFramed` | - |
| 6 | `0x14158e910` | `CNMExecuteNGMPatcherFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa920` | `CNMExecuteNGMPatcherFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMExecuteNGMPatcherFunc@@6B@`

## CNMExecutePatcherFunc

**class** · size 0xa10 (pin) · bases `CNMFunc` (source) · vftable `0x142f3e658` · source `src/ms2/placeholder/nmfunc.h:853` · status partial

RTTI `CNMExecutePatcherFunc` · TD `0x143a8f490` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNMFunc` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CNMSerializable` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `char` | `m_szUrl[0x100]` |  |
| +0x130 | `char` | `m_szPatchDir[0x100]` |  |
| +0x230 | `char` | `m_szExecPath[0x7d0]` |  |
| - | `int` | `m_na00` |  |
| - | `int` | `m_na04` |  |
| - | `int` | `m_na08` |  |
| - | `int` | `m_na0c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNMExecutePatcherFunc` | `0x1415ed360` | `virtual`<br>`~CNMExecutePatcherFunc(`<br>`) = default` |
| 8 | own | `vfunc_8` | - | `virtual char* vfunc_8(`<br>`)` |

### Vftable `0x142f3e658` · subobject +0x0 · 9 slots

COL `0x1432a5a68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f63d0` | `NMScalarDelete_1415f63d0` | - |
| 1 | `0x14158dbb0` | `CNMExecutePatcherFunc::Encode` | - |
| 2 | `0x14158daf0` | `CNMExecutePatcherFunc::EncodeFramed` | - |
| 3 | `0x14158db50` | `CNMExecutePatcherFunc::EncodeDispatch` | - |
| 4 | `0x14158dd80` | `CNMExecutePatcherFunc::Decode` | - |
| 5 | `0x14158dc90` | `CNMExecutePatcherFunc::DecodeFramed` | - |
| 6 | `0x14158dd20` | `CNMExecutePatcherFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa930` | `CNMExecutePatcherFunc::vfunc_8` | yes |

Vftable symbol(s): `??_7CNMExecutePatcherFunc@@6B@`

## CNMFDSControlFunc

**class** · size 0x38 (pin) · bases `CNMFunc` (source) · vftable `0x142f40448` · source `src/ms2/placeholder/nmobjects.h:2188` · status partial

RTTI `CNMFDSControlFunc` · TD `0x143a90228` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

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
| 0 | own | `~CNMFDSControlFunc` | - | `virtual ~CNMFDSControlFunc(`<br>`) = default` |

### Vftable `0x142f40448` · subobject +0x0 · 9 slots

COL `0x1432a80a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415f6410` | `NMScalarDelete_1415f6410` | - |
| 1 | `0x1415a26a0` | `CNMFDSControlFunc::Encode` | - |
| 2 | `0x1415a25e0` | `CNMFDSControlFunc::EncodeFramed` | - |
| 3 | `0x1415a2640` | `CNMFDSControlFunc::EncodeDispatch` | - |
| 4 | `0x1415a2810` | `CNMFDSControlFunc::Decode` | - |
| 5 | `0x1415a2720` | `CNMFDSControlFunc::DecodeFramed` | - |
| 6 | `0x1415a27b0` | `CNMFDSControlFunc::DecodeDispatch` | - |
| 7 | `0x14156c9d0` | `CNMSerializable::CopyFrom` | - |
| 8 | `0x1415fa940` | `CNMFDSControlFunc::vfunc_8` | - |

Vftable symbol(s): `??_7CNMFDSControlFunc@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415f9410.cpp:529`

---
[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder)

