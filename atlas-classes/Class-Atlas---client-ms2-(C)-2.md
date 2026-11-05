# Client gameplay (src/ms2/client/ms2) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 113 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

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

## ChaosLightEffectParam

**class** · size 0xa0 (pin) · bases `TransitionEffectParam` (source) · vftable `0x142ea2e20` · source `src/ms2/client/ms2/chaoslighteffect.h:41` · status full

RTTI `ChaosLightEffectParam` · TD `0x143a81bd0` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TransitionEffectParam` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `float` | `m_fFresnelBoost` | "fresnelBoost" 26.09 |
| +0x74 | `float` | `m_fFresnelExponent` | "fresnelExponent" 5.36 |
| +0x78 | `float` | `m_fDimmer` | "dimmer" 0 |
| +0x7c | `float` | `m_fRed` | "rgb" 0.95 |
| +0x80 | `float` | `m_fGreen` | 0.57 |
| +0x84 | `float` | `m_fBlue` | 0.22 |
| +0x88 | `int` | `m_nLayer` | "layer" |
| +0x8c | `bool` | `m_bBlink` | "blink" |
| +0x90 | `int` | `m_nBlinkBoostStart` | "blinkBoostStart" |
| +0x98 | `CString` | `m_strNode` | "node" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ChaosLightEffectParam` | `0x1410439b0` | `virtual`<br>`~ChaosLightEffectParam(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x141045a60` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x141046110` | `virtual CEffectPtr`<br>`vfunc_6()` |

### Vftable `0x142ea2e20` · subobject +0x0 · 8 slots

COL `0x143286278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141044120` | `ChaosLightEffectParam::~ChaosLightEffectParam` | yes |
| 1 | `0x141045a60` | `ChaosLightEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x141046110` | `ChaosLightEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7ChaosLightEffectParam@@6B@`

## ChaosLightTransitionData

**class** · size 0x38 (pin) · bases `TransitionData` (source) · vftable `0x142ea33b8` · source `src/ms2/client/ms2/chaoslighteffect.h:23` · status full

RTTI `ChaosLightTransitionData` · TD `0x143a81cd0` · 1 RTTI vftables, 2 slots · 2 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TransitionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `float` | `m_fFresnelBoost` | "fresnelBoost" |
| +0x24 | `float` | `m_fFresnelExponent` | "fresnelExponent" |
| +0x28 | `float` | `m_fDimmer` | "dimmer" |
| +0x2c | `float` | `m_fRed` | "rgb" ("r,g,b" floats) |
| +0x30 | `float` | `m_fGreen` |  |
| +0x34 | `float` | `m_fBlue` |  |

### Vftable `0x142ea33b8` · subobject +0x0 · 2 slots

COL `0x143286580` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141047730` | `ChaosLightTransitionData::`<br>`~ChaosLightTransitionData` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7ChaosLightTransitionData@@6B@`

## ChaosPixelRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/chaoslighttransitiondata.cpp:79` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiPixelData*` | `m_p` |  |

## ChatEmoticonGroupInfo

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142dc6538` · source `src/ms2/client/ms2/chatemoticoncli.h:20` · status full

RTTI `ChatEmoticonGroupInfo` · TD `0x143a6a9e0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // the chat emoticon packs) and ChatEmoticonGroupInfo (RTTI, 0x28 bytes: one owned pack with its expiry time). The

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` |  |
| +0x20 | `__int64` | `m_nExpire` |  |

### Vftable `0x142dc6538` · subobject +0x0 · 1 slots

COL `0x1432595d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a3dc20` | `ChatEmoticonGroupInfo::~ChatEmoticonGroupInfo` | - |

Vftable symbol(s): `??_7ChatEmoticonGroupInfo@@6B@`

## cHeightNear

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/pathengine/blockconnections.cpp:84` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `_height` |  |

## CHitControl

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142f0c9c0` · source `src/ms2/client/ms2/hitcontrol.h:10` · status partial

RTTI `CHitControl` · TD `0x143a8a368` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

> // hitcontrol.h - CHitControl (RTTI .?AVCHitControl@@, derives CPtred, 0x18 bytes): the base of the per-actor hit-reaction

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CHitControl` | `0x1413fca10` | `virtual ~CHitControl()` |
| 1 | own | `vfunc_1` | `0x1413fca40` | `virtual bool vfunc_1(`<br>`GameObject* pActor, double`<br>`dTime)` |

### Vftable `0x142f0c9c0` · subobject +0x0 · 2 slots

COL `0x143298a60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413fd0a0` | `CHitControl::~CHitControl` | yes |
| 1 | `0x1413fca40` | `CHitControl::vfunc_1` | yes |

Vftable symbol(s): `??_7CHitControl@@6B@`

## CHoleCylinderCollision

**class** · size 0xe8 (pin) · bases `CBaseCollision` (source) · vftable `0x142e255c8` · source `src/ms2/client/ms2/holecylindercollision.h:7` · status partial

RTTI `name` · TD `0x143a75608` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // holecylindercollision.h - CHoleCylinderCollision (RTTI name): a ring-shaped (hollow cylinder) collision volume with

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CBaseCollision` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `NiMeshPtr` | `m_spInnerTop` | inner ring at the top (m_spMesh is<br>the outer ring at the center) |
| +0x80 | `NiMeshPtr` | `m_spInnerBottom` |  |
| +0x88 | `NiMeshPtr` | `m_spOuterTop` |  |
| +0x90 | `NiMeshPtr` | `m_spOuterBottom` |  |
| +0x98 | `NiMeshPtr` | `m_spLines` | the 24 edge lines |
| +0xa0 | `NiMeshPtr` | `m_aspDraw[6]` | meshes vfunc_1 renders |
| +0xd0 | `float` | `m_fInnerRadius` |  |
| +0xd4 | `float` | `m_fOuterRadius` |  |
| +0xd8 | `Vector3` | `m_ptCenter` |  |
| +0xe4 | `float` | `m_fHeight` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CHoleCylinderCollision` | `0x140d03780` | `virtual`<br>`~CHoleCylinderCollision(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140d05650` | `virtual void vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140d03840` | `virtual void vfunc_3(`<br>`Vector3 ptPos, Vector3`<br>`ptDir, float fScale)` |
| 5 | own | `vfunc_5` | `0x140d03a60` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140d038d0` | `virtual float vfunc_6(`<br>`)` |

### Vftable `0x142e255c8` · subobject +0x0 · 8 slots

COL `0x14326ed50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d05930` | `CHoleCylinderCollision::`<br>`~CHoleCylinderCollision` | yes |
| 1 | `0x140d05650` | `CHoleCylinderCollision::vfunc_1` | yes |
| 2 | `0x1409fbff0` | `CBaseCollision::vfunc_2` | yes |
| 3 | `0x140d03840` | `CHoleCylinderCollision::vfunc_3` | yes |
| 4 | `0x1409fc040` | `CBaseCollision::vfunc_4` | yes |
| 5 | `0x140d03a60` | `CHoleCylinderCollision::vfunc_5` | yes |
| 6 | `0x140d038d0` | `CHoleCylinderCollision::vfunc_6` | yes |
| 7 | `0x1409fc050` | `CBaseCollision::vfunc_7` | yes |

Vftable symbol(s): `??_7CHoleCylinderCollision@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/skillcollisionmanager.cpp:80`

## CHomeCameraMode

**class** · size 0x118 (pin) · bases `CCameraMode` (source) · vftable `0x142ddfac0` · source `src/ms2/client/ms2/homecameramode.h:50` · status partial

RTTI `CHomeCameraMode` · TD `0x143a6df60` · 1 RTTI vftables, 39 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `int` | `m_78` | zooming |
| +0x7c | `Unk_HomeNiPoint3` | `m_7c` | eye offset from the target |
| +0x88 | `Unk_HomeNiPoint3` | `m_88` | target position |
| +0x94 | `float` | `m_94` | zoom speed |
| +0x98 | `float` | `m_98` | wanted distance |
| +0x9c | `float` | `m_9c` | extra zoom range |
| +0xa0 | `float` | `m_a0` | (ctor 1) |
| +0xa4 | `float` | `m_a4` | (ctor 40) |
| +0xa8 | `float` | `m_a8` | (not set by the ctor) |
| - | `int` | `m_ac` |  |
| - | `int` | `m_b0` |  |
| - | `int` | `m_b4` |  |
| - | `float` | `m_b8` |  |
| - | `int` | `m_bc` |  |
| - | `int` | `m_c0` |  |
| +0xc4 | `Unk_HomeCameraPose` | `m_c4` | wanted pose |
| +0xdc | `Unk_HomeCameraPose` | `m_dc` | shown pose |
| - | `float` | `m_f4` |  |
| - | `float` | `m_f8` |  |
| - | `float` | `m_fc` |  |
| +0x100 | `Unk_HomeNiPoint3` | `m_100` | direction of the zoom axis |
| +0x10c | `Unk_HomeNiPoint3` | `m_10c` | up vector |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CHomeCameraMode` | `0x140b64e40` | `virtual ~CHomeCameraMode(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(int`<br>`n)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(`<br>`float f)` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16(`<br>`float f)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 27 | own | `vfunc_27` | - | `virtual float vfunc_27()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37(`<br>`double fTime)` |
| 38 | own | `vfunc_38` | - | `virtual BOOL vfunc_38(`<br>`Vector3 ptPos, Vector3`<br>`ptRot)` |

### Vftable `0x142ddfac0` · subobject +0x0 · 39 slots

COL `0x1432616d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b67cd0` | `CHomeCameraMode::~CHomeCameraMode` | yes |
| 1 | `0x140b64e70` | `CHomeCameraMode::vfunc_1` | - |
| 2 | `0x140b64e90` | `CHomeCameraMode::vfunc_2` | - |
| 3 | `0x140afd570` | `CCameraMode::vfunc_3` | yes |
| 4 | `0x140afd5d0` | `CCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x140b64ea0` | `CHomeCameraMode::vfunc_6` | yes |
| 7 | `0x140b651d0` | `CHomeCameraMode::vfunc_7` | yes |
| 8 | `0x140b65310` | `CHomeCameraMode::vfunc_8` | yes |
| 9 | `0x140b65e70` | `CHomeCameraMode::vfunc_9` | yes |
| 10 | `0x140b652c0` | `CHomeCameraMode::vfunc_10` | yes |
| 11 | `0x140b660b0` | `CHomeCameraMode::vfunc_11` | yes |
| 12 | `0x140afd7f0` | `CCameraMode::vfunc_12` | yes |
| 13 | `0x140afd830` | `CCameraMode::vfunc_13` | yes |
| 14 | `0x140afd870` | `CCameraMode::vfunc_14` | yes |
| 15 | `0x140afd8a0` | `CCameraMode::vfunc_15` | yes |
| 16 | `0x140b66120` | `CHomeCameraMode::vfunc_16` | yes |
| 17 | `0x140afd8f0` | `CCameraMode::vfunc_17` | yes |
| 18 | `0x140afd910` | `CCameraMode::vfunc_18` | yes |
| 19 | `0x140afd950` | `CCameraMode::vfunc_19` | yes |
| 20 | `0x140afd970` | `CCameraMode::vfunc_20` | yes |
| 21 | `0x140afd9a0` | `CCameraMode::vfunc_21` | yes |
| 22 | `0x140afd9d0` | `CCameraMode::vfunc_22` | yes |
| 23 | `0x140afd9e0` | `CCameraMode::vfunc_23` | yes |
| 24 | `0x140b661e0` | `CHomeCameraMode::vfunc_24` | yes |
| 25 | `0x140afda10` | `CCameraMode::vfunc_25` | yes |
| 26 | `0x140afda20` | `CCameraMode::vfunc_26` | yes |
| 27 | `0x140b66690` | `CHomeCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x140afda80` | `CCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x140afe2c0` | `CCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x140b65f50` | `CHomeCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140afe360` | `CCameraMode::vfunc_35` | yes |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x140b66bc0` | `CHomeCameraMode::vfunc_37` | yes |
| 38 | `0x140b671a0` | `CHomeCameraMode::vfunc_38` | yes |

Vftable symbol(s): `??_7CHomeCameraMode@@6B@`

## CHomeDoctorCinematicComponent

**class** · size 0x38 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6da8` · source `src/ms2/client/ms2/cinematiccomponent.h:211` · status partial

RTTI `CHomeDoctorCinematicComponent` · TD `0x143a82230` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CHomeDoctorCinematicComponent` | `0x141080fc0` | `virtual`<br>`~CHomeDoctorCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141080ff0` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082dd0` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x1410811e0` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6da8` · subobject +0x0 · 6 slots

COL `0x1432871d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082840` | `CHomeDoctorCinematicComponent::`<br>`~CHomeDoctorCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x141080ff0` | `CHomeDoctorCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082dd0` | `CHomeDoctorCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x1410811e0` | `CHomeDoctorCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CHomeDoctorCinematicComponent@@6B@`

## CHomemadeCubeObject

**class** · size 0xc8 (pin) · bases `CFunctionCubeObject` (source) · vftable `0x142ec4e20` (base subobject) · source `src/ms2/client/ms2/functioncubeobject.h:320` · status full

RTTI `CHomemadeCubeObject` · TD `0x143a78138` · 2 RTTI vftables, 24 slots · 18 recovered slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CFunctionCubeObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CGlobalKeyTextCallback` | 24 | -1 | 0 | 1 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `__int64` | `m_nB0` |  |
| +0xb8 | `__int64` | `m_nB8` |  |
| +0xc0 | `int` | `m_nSoundHandle2` |  |
| - | `char` | `m_pad_c4[4]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CHomemadeCubeObject` | `0x141228430` | `virtual`<br>`~CHomemadeCubeObject(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1412284c0` | `virtual void vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1412284d0` | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141228620` | `virtual void vfunc_5(`<br>`float)` |
| 6 | own | `vfunc_6` | `0x1412286d0` | `virtual CStringW`<br>`vfunc_6()` |
| 7 | own | `vfunc_7` | `0x141228720` | `virtual CStringW`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | `0x141228810` | `virtual void vfunc_8(`<br>`CString str)` |
| 11 | own | `vfunc_11` | `0x141228e40` | `virtual void vfunc_11(`<br>`int nState)` |
| 13 | own | `vfunc_13` | `0x141228640` | `virtual void vfunc_13(`<br>`)` |
| 15 | own | `vfunc_15` | `0x141228680` | `virtual int vfunc_15(`<br>`)` |
| 16 | own | `vfunc_16` | `0x141228fa0` | `virtual int vfunc_16(`<br>`)` |
| 17 | own | `vfunc_17` | `0x1412291e0` | `virtual int vfunc_17(`<br>`)` |

### Vftable `0x142ec4e20` · subobject +0x0 · 18 slots

COL `0x14328cd38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e240` | `CHomemadeCubeObject::~CHomemadeCubeObject` | yes |
| 1 | `0x1412255c0` | `CFunctionCubeObject::vfunc_1` | yes |
| 2 | `0x141225610` | `CFunctionCubeObject::vfunc_2` | yes |
| 3 | `0x1412284c0` | `CHomemadeCubeObject::vfunc_3` | yes |
| 4 | `0x1412284d0` | `CHomemadeCubeObject::vfunc_4` | yes |
| 5 | `0x141228620` | `CHomemadeCubeObject::vfunc_5` | yes |
| 6 | `0x1412286d0` | `CHomemadeCubeObject::vfunc_6` | yes |
| 7 | `0x141228720` | `CHomemadeCubeObject::vfunc_7` | yes |
| 8 | `0x141228810` | `CHomemadeCubeObject::vfunc_8` | yes |
| 9 | `0x1412266c0` | `CFunctionCubeObject::vfunc_9` | yes |
| 10 | `0x141226730` | `CFunctionCubeObject::vfunc_10` | yes |
| 11 | `0x141228e40` | `CHomemadeCubeObject::vfunc_11` | yes |
| 12 | `0x141226a90` | `CFunctionCubeObject::vfunc_12` | yes |
| 13 | `0x141228640` | `CHomemadeCubeObject::vfunc_13` | yes |
| 14 | `0x141226b20` | `CFunctionCubeObject::vfunc_14` | yes |
| 15 | `0x141228680` | `CHomemadeCubeObject::vfunc_15` | yes |
| 16 | `0x141228fa0` | `CHomemadeCubeObject::vfunc_16` | yes |
| 17 | `0x1412291e0` | `CHomemadeCubeObject::vfunc_17` | yes |

### Vftable `0x142ec4eb8` · subobject +0x18 · 6 slots

COL `0x14328cdd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e124` | `CHomemadeCubeObject::~CHomemadeCubeObject` | yes |
| 1 | `0x140997f20` | `CGlobalKeyTextCallback::AnimActivated` | yes |
| 2 | `0x140997f40` | `CGlobalKeyTextCallback::AnimDeactivated` | yes |
| 3 | `0x140997f60` | `CGlobalKeyTextCallback::AnimCompleted` | yes |
| 4 | `0x140997f80` | `CGlobalKeyTextCallback::TextKeyEvent` | yes |
| 5 | `0x141226d70` | `CFunctionCubeObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CHomemadeCubeObject@@6BCPtred@@@`, `??_7CHomemadeCubeObject@@6BCGlobalKeyTextCallback@@@`

## CIndividualArenaDataTable

**class** · size 0x58 (pin) · bases `TSingleton<CIndividualArenaDataTable>`, `CValidData<CIndividualArenaDataTable>` (source) · vftable `0x142d55bc8` (base subobject) · source `src/ms2/client/ms2/individualarenadata.h:39` · status partial

RTTI `names` · TD `0x143a5cb70` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // individualarenadata.h - IndividualArenaData / CIndividualArenaDataTable (RTTI names): the individual-arena (PvP) table

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CIndividualArenaDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CIndividualArenaDataTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `Map` | `m_map` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CIndividualArenaDataTable` | `0x14051a300` | `virtual`<br>`~CIndividualArenaDataTable(`<br>`)` |

### Vftable `0x142d55bc8` · subobject +0x0 · 1 slots

COL `0x14323a8a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14051b0c0` | `CIndividualArenaDataTable::`<br>`~CIndividualArenaDataTable` | yes |

### Vftable `0x142d55bd8` · subobject +0x8 · 1 slots

COL `0x14323a9f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14051afe8` | `CIndividualArenaDataTable::`<br>`~CIndividualArenaDataTable` | yes |

Vftable symbol(s): `??_7CIndividualArenaDataTable@@6B?$TSingleton@VCIndividualArenaDataTable@@@@@`, `??_7CIndividualArenaDataTable@@6B?$CValidData@VCIndividualArenaDataTable@@@@@`

*Other unit-local views:* `src/ms2/placeholder/cindividualarenadatatable.h:11`

## CInstrumentManager

**class** · size 0x6c0 (pin) · bases `IWorldServiceCallback`, `UIBuddyEventListener`, `TSingleton<CInstrumentManager>` (source) · vftable `0x142e26878` (base subobject) · source `src/ms2/client/ms2/instrumentmanager.h:37` · status partial

RTTI `CInstrumentManager` · TD `0x143a756c0` · 3 RTTI vftables, 24 slots · flags: vtable-base-only, rtti-vftables

> // instrumentmanager.h - CInstrumentManager (RTTI .?AVCInstrumentManager@@, 0x6c0 bytes): the instrument play mode

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IWorldServiceCallback` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `UIBuddyEventListener` | 8 | -1 | 0 | 0 | 64 | yes |
| 3 | `TSingleton<class`<br>`CInstrumentManager>` | 16 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_flags` | who keeps the music<br>fade (AddFlags) |
| +0x1c | `int` | `m_instrument` |  |
| +0x20 | `__int64` | `m_instrumentUid` | the instrument item |
| +0x28 | `__int64` | `m_scoreUid` | the score item being<br>played |
| +0x30 | `bool` | `m_ensemble` |  |
| +0x31 | `bool` | `m_playing` | keyboard play announced |
| +0x32 | `bool` | `m_performing` | a score is playing |
| +0x34 | `int` | `m_refs` | performers heard (music<br>fade) |
| +0x38 | `bool` | `m_remote` | the local performance<br>is remote controlled |
| +0x40 | `std::map<int, std::`<br>`pair<int, int> >` | `m_40` | (unused by this unit) |
| +0x50 | `int` | `m_baseTime` | the field's tick base<br>(0x7fffffff = unset) |
| +0x58 | `CMidiOutput` | `m_midi` |  |
| +0x440 | `std::map<unsigned,`<br>`int>` | `m_slotIndex` | performer key -><br>channel (unsigned<br>less<>) |
| +0x450 | `Slot` | `m_slots[16]` |  |
| +0x690 | `std::map<unsigned,`<br>`RemoteVoice>` | `m_remoteVoices` | (unsigned less<>) |
| +0x6a0 | `std::map<unsigned,`<br>`Unk_ImScoreEvents>` | `m_events` | performer owner -><br>score events |
| +0x6b0 | `bool` | `m_muted` |  |
| +0x6b4 | `int` | `m_volume` | the auto play volume |
| +0x6b8 | `Unk_ImNullableInt` | `m_programOverride` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInstrumentManager` | `0x140d05e50` | `virtual`<br>`~CInstrumentManager()` |
| 1 | own | `vfunc_1` | `0x140d05f70` | `virtual void vfunc_1(`<br>`int nMap)` |
| 2 | own | `vfunc_buddy_4` | `0x140d06030` | `virtual void`<br>`vfunc_buddy_4(__int64`<br>`nId, int n)` |
| 3 | own | `vfunc_buddy_7` | `0x140d06130` | `virtual void`<br>`vfunc_buddy_7(__int64`<br>`nId)` |
| 4 | own | `vfunc_4` | `0x140d05fe0` | `virtual void vfunc_4(`<br>`int nMap)` |

### Vftable `0x142e26878` · subobject +0x0 · 8 slots

COL `0x14326ee50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x140d05f70` | `CInstrumentManager::vfunc_1` | yes |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x140d05fe0` | `CInstrumentManager::vfunc_4` | yes |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

### Vftable `0x142e268c0` · subobject +0x8 · 15 slots

COL `0x14326efd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d13adc` | `CInstrumentManager::~CInstrumentManager` | yes |
| 1 | `0x140d13cd0` | `UIBuddyEventListener::vfunc_buddy_1` | - |
| 2 | `0x140d13cf0` | `UIBuddyEventListener::vfunc_buddy_2` | - |
| 3 | `0x140d13cc0` | `UIBuddyEventListener::vfunc_buddy_3` | - |
| 4 | `0x140d06030` | `CInstrumentManager::vfunc_buddy_4` | yes |
| 5 | `0x140d13d10` | `UIBuddyEventListener::vfunc_buddy_5` | - |
| 6 | `0x140d13d00` | `UIBuddyEventListener::vfunc_buddy_6` | - |
| 7 | `0x140d06130` | `CInstrumentManager::vfunc_buddy_7` | yes |
| 8 | `0x140d13ce0` | `UIBuddyEventListener::vfunc_buddy_8` | - |
| 9 | `0x140d13d40` | `UIBuddyEventListener::vfunc_buddy_9` | - |
| 10 | `0x140d13d50` | `UIBuddyEventListener::vfunc_buddy_10` | - |
| 11 | `0x140d13d30` | `UIBuddyEventListener::vfunc_buddy_11` | - |
| 12 | `0x140d13d60` | `UIBuddyEventListener::vfunc_buddy_12` | - |
| 13 | `0x140d13d70` | `UIBuddyEventListener::vfunc_buddy_13` | - |
| 14 | `0x140d13d20` | `UIBuddyEventListener::vfunc_buddy_14` | - |

### Vftable `0x142e26940` · subobject +0x10 · 1 slots

COL `0x14326eff8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d13ae8` | `CInstrumentManager::~CInstrumentManager` | yes |

Vftable symbol(s): `??_7CInstrumentManager@@6BIWorldServiceCallback@@@`, `??_7CInstrumentManager@@6BUIBuddyEventListener@@@`, `??_7CInstrumentManager@@6B?$TSingleton@VCInstrumentManager@@@@@`

*Other unit-local views:* `src/ms2/client/ms2/mainsystem.cpp:72`

*Nested types:* `Voice`, `RemoteVoice`, `Slot`

## CInteractBillBoardObject

**class** · size 0xe8 (pin) · bases `CInteractMeshObject` (source) · vftable `0x142f0d6a8` · source `src/ms2/client/ms2/interactobject.h:276` · status partial

RTTI `CInteractBillBoardObject` · TD `0x143a68148` · 1 RTTI vftables, 17 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInteractMeshObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CInteractObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd8 | `__int64` | `m_nBoard` |  |
| +0xe0 | `CStringW` | `m_strText` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractBillBoardObject` | `0x141403340` | `virtual`<br>`~CInteractBillBoardObject(`<br>`)` |
| 4 | own | `vfunc_4` | `0x141403390` | `virtual int vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141403fa0` | `virtual int vfunc_5(`<br>`)` |

### Vftable `0x142f0d6a8` · subobject +0x0 · 17 slots

COL `0x143298f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141403cd0` | `CInteractBillBoardObject::`<br>`~CInteractBillBoardObject` | yes |
| 1 | `0x1413febf0` | `CInteractMeshObject::vfunc_1` | yes |
| 2 | `0x141404060` | `CInteractMeshObject::vfunc_2` | yes |
| 3 | `0x1413fef20` | `CInteractMeshObject::vfunc_3` | yes |
| 4 | `0x141403390` | `CInteractBillBoardObject::vfunc_4` | yes |
| 5 | `0x141403fa0` | `CInteractBillBoardObject::vfunc_5` | yes |
| 6 | `0x1413fd9b0` | `CInteractObject::vfunc_6` | yes |
| 7 | `0x141404070` | `CInteractObject::vfunc_7` | yes |
| 8 | `0x1413ff110` | `CInteractMeshObject::vfunc_8` | yes |
| 9 | `0x1413ff140` | `CInteractMeshObject::vfunc_9` | yes |
| 10 | `0x1413fe440` | `CInteractObject::vfunc_10` | yes |
| 11 | `0x1413fe580` | `CInteractObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1413fe7d0` | `CInteractObject::vfunc_13` | yes |
| 14 | `0x1414040c0` | `CInteractObject::vfunc_14` | yes |
| 15 | `0x141403f90` | `CInteractObject::vfunc_15` | yes |
| 16 | `0x141403f10` | `CInteractObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractBillBoardObject@@6B@`

## CInteractDisplayImage

**class** · size 0xf0 (pin) · bases `CInteractObject` (source) · vftable `0x142f0d4f8` · source `src/ms2/client/ms2/interactobject.h:198` · status partial

RTTI `CInteractDisplayImage` · TD `0x143a86320` · 1 RTTI vftables, 17 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInteractObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `CString` | `m_strUrl` | resolved image address |
| +0xb8 | `CWinThread*` | `m_pThread` |  |
| +0xc0 | `CStringW` | `m_strGuildName` |  |
| +0xc8 | `int` | `m_nGuildRank` | (also: rank of a guild) |
| +0xcc | `int` | `m_nGuildTrophy` |  |
| +0xd0 | `int` | `m_nGuildScore` |  |
| - | `int` | `m_pad_d4` |  |
| +0xd8 | `CStringW` | `m_strCharName` |  |
| +0xe0 | `int` | `m_nCharRank` |  |
| +0xe4 | `int` | `m_nCharTrophy` |  |
| +0xe8 | `int` | `m_nCharBuildPoint` |  |
| +0xec | `int` | `m_nCharScore` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractDisplayImage` | `0x141400600` | `virtual`<br>`~CInteractDisplayImage(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141400670` | `virtual int vfunc_1(`<br>`Unk_Entity* pEntity,`<br>`int nState)` |
| 5 | own | `vfunc_5` | `0x141403fb0` | `virtual int vfunc_5(`<br>`)` |

### Vftable `0x142f0d4f8` · subobject +0x0 · 17 slots

COL `0x143298d80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141403d10` | `CInteractDisplayImage::`<br>`~CInteractDisplayImage` | yes |
| 1 | `0x141400670` | `CInteractDisplayImage::vfunc_1` | yes |
| 2 | `0x1413fd6b0` | `CInteractObject::vfunc_2` | yes |
| 3 | `0x1413fd6d0` | `CInteractObject::vfunc_3` | yes |
| 4 | `0x1413fd740` | `CInteractObject::vfunc_4` | yes |
| 5 | `0x141403fb0` | `CInteractDisplayImage::vfunc_5` | yes |
| 6 | `0x1413fd9b0` | `CInteractObject::vfunc_6` | yes |
| 7 | `0x141404070` | `CInteractObject::vfunc_7` | yes |
| 8 | `0x1413fe370` | `CInteractObject::vfunc_8` | yes |
| 9 | `0x1413fe430` | `CInteractObject::vfunc_9` | yes |
| 10 | `0x1413fe440` | `CInteractObject::vfunc_10` | yes |
| 11 | `0x1413fe580` | `CInteractObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1413fe7d0` | `CInteractObject::vfunc_13` | yes |
| 14 | `0x1414040c0` | `CInteractObject::vfunc_14` | yes |
| 15 | `0x141403f90` | `CInteractObject::vfunc_15` | yes |
| 16 | `0x141403f10` | `CInteractObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractDisplayImage@@6B@`

## CInteractGatheringObject

**class** · size 0xe0 (pin) · bases `CInteractMeshObject` (source) · vftable `0x142f0d588` · source `src/ms2/client/ms2/interactobject.h:232` · status partial

RTTI `CInteractGatheringObject` · TD `0x143a68118` · 1 RTTI vftables, 17 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInteractMeshObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CInteractObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd8 | `int` | `m_nRespawnTick` | tick at which the node comes back (0:<br>present) |
| - | `int` | `m_pad_dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractGatheringObject` | `0x141402400` | `virtual`<br>`~CInteractGatheringObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141402430` | `virtual int vfunc_1(`<br>`Unk_Entity* pEntity,`<br>`int nState)` |
| 2 | own | `vfunc_2` | `0x141402490` | `virtual void vfunc_2(`<br>`Unk_InteractMsg*`<br>`pMsg)` |
| 5 | own | `vfunc_5` | `0x141403fc0` | `virtual int vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x1414027c0` | `virtual void vfunc_6(`<br>`Unk_InteractCursor*`<br>`pOut)` |
| 7 | own | `vfunc_7` | `0x141402940` | `virtual int vfunc_7(`<br>`)` |
| 11 | own | `vfunc_11` | `0x141402750` | `virtual void vfunc_11(`<br>`)` |
| 13 | own | `vfunc_13` | `0x1414028c0` | `virtual CString`<br>`vfunc_13()` |
| 14 | own | `vfunc_14` | `0x1414040a0` | `virtual void vfunc_14(`<br>`int n)` |
| 15 | own | `vfunc_15` | `0x141403f70` | `virtual int vfunc_15(`<br>`)` |
| 16 | own | `vfunc_16` | `0x141402ad0` | `virtual int vfunc_16(`<br>`)` |

### Vftable `0x142f0d588` · subobject +0x0 · 17 slots

COL `0x143298e08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141403d50` | `CInteractGatheringObject::`<br>`~CInteractGatheringObject` | yes |
| 1 | `0x141402430` | `CInteractGatheringObject::vfunc_1` | yes |
| 2 | `0x141402490` | `CInteractGatheringObject::vfunc_2` | yes |
| 3 | `0x1413fef20` | `CInteractMeshObject::vfunc_3` | yes |
| 4 | `0x1413ff0f0` | `CInteractMeshObject::vfunc_4` | yes |
| 5 | `0x141403fc0` | `CInteractGatheringObject::vfunc_5` | yes |
| 6 | `0x1414027c0` | `CInteractGatheringObject::vfunc_6` | yes |
| 7 | `0x141402940` | `CInteractGatheringObject::vfunc_7` | yes |
| 8 | `0x1413ff110` | `CInteractMeshObject::vfunc_8` | yes |
| 9 | `0x1413ff140` | `CInteractMeshObject::vfunc_9` | yes |
| 10 | `0x1413fe440` | `CInteractObject::vfunc_10` | yes |
| 11 | `0x141402750` | `CInteractGatheringObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1414028c0` | `CInteractGatheringObject::vfunc_13` | yes |
| 14 | `0x1414040a0` | `CInteractGatheringObject::vfunc_14` | yes |
| 15 | `0x141403f70` | `CInteractGatheringObject::vfunc_15` | yes |
| 16 | `0x141402ad0` | `CInteractGatheringObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractGatheringObject@@6B@`

## CInteractGuildPosterObject

**class** · size 0xb0 (pin) · bases `CInteractObject` (source) · vftable `0x142f0d618` · source `src/ms2/client/ms2/interactobject.h:259` · status partial

RTTI `CInteractGuildPosterObject` · TD `0x143a89e78` · 1 RTTI vftables, 17 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInteractObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractGuildPosterObject` | `0x141402d30` | `virtual`<br>`~CInteractGuildPosterObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141402d60` | `virtual int vfunc_1(`<br>`Unk_Entity* pEntity,`<br>`int nState)` |
| 5 | own | `vfunc_5` | `0x141403fd0` | `virtual int vfunc_5(`<br>`)` |
| 10 | own | `vfunc_10` | `0x141402dd0` | `virtual void vfunc_10(`<br>`)` |

### Vftable `0x142f0d618` · subobject +0x0 · 17 slots

COL `0x143298e98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141403d90` | `CInteractGuildPosterObject::`<br>`~CInteractGuildPosterObject` | yes |
| 1 | `0x141402d60` | `CInteractGuildPosterObject::vfunc_1` | yes |
| 2 | `0x1413fd6b0` | `CInteractObject::vfunc_2` | yes |
| 3 | `0x1413fd6d0` | `CInteractObject::vfunc_3` | yes |
| 4 | `0x1413fd740` | `CInteractObject::vfunc_4` | yes |
| 5 | `0x141403fd0` | `CInteractGuildPosterObject::vfunc_5` | yes |
| 6 | `0x1413fd9b0` | `CInteractObject::vfunc_6` | yes |
| 7 | `0x141404070` | `CInteractObject::vfunc_7` | yes |
| 8 | `0x1413fe370` | `CInteractObject::vfunc_8` | yes |
| 9 | `0x1413fe430` | `CInteractObject::vfunc_9` | yes |
| 10 | `0x141402dd0` | `CInteractGuildPosterObject::vfunc_10` | yes |
| 11 | `0x1413fe580` | `CInteractObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1413fe7d0` | `CInteractObject::vfunc_13` | yes |
| 14 | `0x1414040c0` | `CInteractObject::vfunc_14` | yes |
| 15 | `0x141403f90` | `CInteractObject::vfunc_15` | yes |
| 16 | `0x141403f10` | `CInteractObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractGuildPosterObject@@6B@`

## CInteractMeshObject

**class** · size 0xd8 (pin) · bases `CInteractObject` (source) · vftable `0x142f0d348` · source `src/ms2/client/ms2/interactobject.h:132` · status partial

RTTI `CInteractMeshObject` · TD `0x143a8a458` · 1 RTTI vftables, 17 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInteractObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `NxActor*` | `m_pActor` | the box actor |
| +0xb8 | `efd::SmartPointer<`<br>`egfPhysX::`<br>`EntityActorData>` | `m_spProp` |  |
| +0xc0 | `unsigned char` | `m_nAssetType` | 1: AssetID properties, 2:<br>utf8 properties |
| +0xc8 | `CString` | `m_strAssetA` |  |
| +0xd0 | `CString` | `m_strAssetB` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractMeshObject` | `0x1413feb40` | `virtual`<br>`~CInteractMeshObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1413febf0` | `virtual int vfunc_1(`<br>`Unk_Entity* pEntity,`<br>`int nState)` |
| 2 | own | `vfunc_2` | `0x141404060` | `virtual void vfunc_2(`<br>`Unk_InteractMsg*`<br>`pMsg)` |
| 3 | own | `vfunc_3` | `0x1413fef20` | `virtual void vfunc_3(`<br>`int nState)` |
| 4 | own | `vfunc_4` | `0x1413ff0f0` | `virtual int vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141403fe0` | `virtual int vfunc_5(`<br>`)` |
| 8 | own | `vfunc_8` | `0x1413ff110` | `virtual void vfunc_8(`<br>`)` |
| 9 | own | `vfunc_9` | `0x1413ff140` | `virtual void vfunc_9(`<br>`)` |

### Vftable `0x142f0d348` · subobject +0x0 · 17 slots

COL `0x143298be8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141403dd0` | `CInteractMeshObject::~CInteractMeshObject` | yes |
| 1 | `0x1413febf0` | `CInteractMeshObject::vfunc_1` | yes |
| 2 | `0x141404060` | `CInteractMeshObject::vfunc_2` | yes |
| 3 | `0x1413fef20` | `CInteractMeshObject::vfunc_3` | yes |
| 4 | `0x1413ff0f0` | `CInteractMeshObject::vfunc_4` | yes |
| 5 | `0x141403fe0` | `CInteractMeshObject::vfunc_5` | yes |
| 6 | `0x1413fd9b0` | `CInteractObject::vfunc_6` | yes |
| 7 | `0x141404070` | `CInteractObject::vfunc_7` | yes |
| 8 | `0x1413ff110` | `CInteractMeshObject::vfunc_8` | yes |
| 9 | `0x1413ff140` | `CInteractMeshObject::vfunc_9` | yes |
| 10 | `0x1413fe440` | `CInteractObject::vfunc_10` | yes |
| 11 | `0x1413fe580` | `CInteractObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1413fe7d0` | `CInteractObject::vfunc_13` | yes |
| 14 | `0x1414040c0` | `CInteractObject::vfunc_14` | yes |
| 15 | `0x141403f90` | `CInteractObject::vfunc_15` | yes |
| 16 | `0x141403f10` | `CInteractObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractMeshObject@@6B@`

## CInteractObject

**class** · size 0xb0 (pin) · bases `CPtred` (source) · vftable `0x142f0d2b8` · source `src/ms2/client/ms2/interactobject.h:52` · status partial

RTTI `CInteractObject` · TD `0x143a680f0` · 1 RTTI vftables, 17 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<`<br>`egf::Entity>` | `m_ent` | the map entity |
| +0x20 | `CString` | `m_strName` | name of the entity's<br>template |
| +0x28 | `int` | `m_nState` | current state (0 / 1 / 2) |
| +0x2c | `int` | `m_nShownState` | state the effect was<br>created for (3: none) |
| +0x30 | `int` | `m_nEffect` | handle of the state effect |
| +0x34 | `int` | `m_nParticle` | handle of the placed<br>particle |
| +0x38 | `MS2Ptr<`<br>`CInteractObjectData>` | `m_spRow` |  |
| +0x48 | `int` | `m_nRowId` | id of the table row |
| +0x4c | `Vector3` | `m_vPos` | entity position |
| +0x58 | `Vector3` | `m_vRot` | entity rotation, degrees |
| +0x64 | `int` | `m_nVisible` |  |
| +0x68 | `unsigned char` | `m_bHighlight` | registered with the<br>highlight manager |
| +0x70 | `Timer` | `m_timer` |  |
| +0xa8 | `unsigned char` | `m_bSpawned` | created by the field<br>(scenestategame 0x63) |
| - | `char` | `m_pad_a9[7]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractObject` | `0x1413fd380` | `virtual ~CInteractObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1413fd460` | `virtual int vfunc_1(`<br>`Unk_Entity* pEntity, int`<br>`nState)` |
| 2 | own | `vfunc_2` | `0x1413fd6b0` | `virtual void vfunc_2(`<br>`Unk_InteractMsg* pMsg)` |
| 3 | own | `vfunc_3` | `0x1413fd6d0` | `virtual void vfunc_3(int`<br>`nState)` |
| 4 | own | `vfunc_4` | `0x1413fd740` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141403ff0` | `virtual int vfunc_5()` |
| 6 | own | `vfunc_6` | `0x1413fd9b0` | `virtual void vfunc_6(`<br>`Unk_InteractCursor* pOut)` |
| 7 | own | `vfunc_7` | `0x141404070` | `virtual int vfunc_7()` |
| 8 | own | `vfunc_8` | `0x1413fe370` | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | `0x1413fe430` | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | `0x1413fe440` | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | `0x1413fe580` | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | `0x1413fe5d0` | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | `0x1413fe7d0` | `virtual CString vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1414040c0` | `virtual void vfunc_14(`<br>`int n)` |
| 15 | own | `vfunc_15` | `0x141403f90` | `virtual int vfunc_15()` |
| 16 | own | `vfunc_16` | `0x141403f10` | `virtual int vfunc_16()` |

### Vftable `0x142f0d2b8` · subobject +0x0 · 17 slots

COL `0x143298b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141403e10` | `CInteractObject::~CInteractObject` | yes |
| 1 | `0x1413fd460` | `CInteractObject::vfunc_1` | yes |
| 2 | `0x1413fd6b0` | `CInteractObject::vfunc_2` | yes |
| 3 | `0x1413fd6d0` | `CInteractObject::vfunc_3` | yes |
| 4 | `0x1413fd740` | `CInteractObject::vfunc_4` | yes |
| 5 | `0x141403ff0` | `CInteractObject::vfunc_5` | yes |
| 6 | `0x1413fd9b0` | `CInteractObject::vfunc_6` | yes |
| 7 | `0x141404070` | `CInteractObject::vfunc_7` | yes |
| 8 | `0x1413fe370` | `CInteractObject::vfunc_8` | yes |
| 9 | `0x1413fe430` | `CInteractObject::vfunc_9` | yes |
| 10 | `0x1413fe440` | `CInteractObject::vfunc_10` | yes |
| 11 | `0x1413fe580` | `CInteractObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1413fe7d0` | `CInteractObject::vfunc_13` | yes |
| 14 | `0x1414040c0` | `CInteractObject::vfunc_14` | yes |
| 15 | `0x141403f90` | `CInteractObject::vfunc_15` | yes |
| 16 | `0x141403f10` | `CInteractObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractObject@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1413a6e30.cpp:39`, `src/ms2/unnamed/unit_1413a9df0.h:102`

## CInteractTelescopeObject

**class** · size 0xb8 (pin) · bases `CInteractObject` (source) · vftable `0x142f0d3d8` · source `src/ms2/client/ms2/interactobject.h:165` · status partial

RTTI `CInteractTelescopeObject` · TD `0x143a8a488` · 1 RTTI vftables, 17 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInteractObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `int` | `m_bActive` |  |
| - | `int` | `m_pad_b4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractTelescopeObject` | `0x1413ff920` | `virtual`<br>`~CInteractTelescopeObject(`<br>`)` |
| 2 | own | `vfunc_2` | `0x1413ff980` | `virtual void vfunc_2(`<br>`Unk_InteractMsg*`<br>`pMsg)` |
| 5 | own | `vfunc_5` | `0x141404000` | `virtual int vfunc_5(`<br>`)` |

### Vftable `0x142f0d3d8` · subobject +0x0 · 17 slots

COL `0x143298c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141403e50` | `CInteractTelescopeObject::`<br>`~CInteractTelescopeObject` | yes |
| 1 | `0x1413fd460` | `CInteractObject::vfunc_1` | yes |
| 2 | `0x1413ff980` | `CInteractTelescopeObject::vfunc_2` | yes |
| 3 | `0x1413fd6d0` | `CInteractObject::vfunc_3` | yes |
| 4 | `0x1413fd740` | `CInteractObject::vfunc_4` | yes |
| 5 | `0x141404000` | `CInteractTelescopeObject::vfunc_5` | yes |
| 6 | `0x1413fd9b0` | `CInteractObject::vfunc_6` | yes |
| 7 | `0x141404070` | `CInteractObject::vfunc_7` | yes |
| 8 | `0x1413fe370` | `CInteractObject::vfunc_8` | yes |
| 9 | `0x1413fe430` | `CInteractObject::vfunc_9` | yes |
| 10 | `0x1413fe440` | `CInteractObject::vfunc_10` | yes |
| 11 | `0x1413fe580` | `CInteractObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1413fe7d0` | `CInteractObject::vfunc_13` | yes |
| 14 | `0x1414040c0` | `CInteractObject::vfunc_14` | yes |
| 15 | `0x141403f90` | `CInteractObject::vfunc_15` | yes |
| 16 | `0x141403f10` | `CInteractObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractTelescopeObject@@6B@`

## CInteractUIObject

**class** · size 0xb8 (pin) · bases `CInteractObject` (source) · vftable `0x142f0d468` · source `src/ms2/client/ms2/interactobject.h:182` · status partial

RTTI `CInteractUIObject` · TD `0x143a8a4b8` · 1 RTTI vftables, 17 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInteractObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `int` | `m_nDialogId` |  |
| - | `int` | `m_pad_b4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractUIObject` | `0x141400230` | `virtual`<br>`~CInteractUIObject()` |
| 2 | own | `vfunc_2` | `0x141400260` | `virtual void vfunc_2(`<br>`Unk_InteractMsg* pMsg)` |
| 5 | own | `vfunc_5` | `0x141404010` | `virtual int vfunc_5()` |
| 11 | own | `vfunc_11` | `0x1414003c0` | `virtual void vfunc_11(`<br>`)` |

### Vftable `0x142f0d468` · subobject +0x0 · 17 slots

COL `0x143298cf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141403e90` | `CInteractUIObject::~CInteractUIObject` | yes |
| 1 | `0x1413fd460` | `CInteractObject::vfunc_1` | yes |
| 2 | `0x141400260` | `CInteractUIObject::vfunc_2` | yes |
| 3 | `0x1413fd6d0` | `CInteractObject::vfunc_3` | yes |
| 4 | `0x1413fd740` | `CInteractObject::vfunc_4` | yes |
| 5 | `0x141404010` | `CInteractUIObject::vfunc_5` | yes |
| 6 | `0x1413fd9b0` | `CInteractObject::vfunc_6` | yes |
| 7 | `0x141404070` | `CInteractObject::vfunc_7` | yes |
| 8 | `0x1413fe370` | `CInteractObject::vfunc_8` | yes |
| 9 | `0x1413fe430` | `CInteractObject::vfunc_9` | yes |
| 10 | `0x1413fe440` | `CInteractObject::vfunc_10` | yes |
| 11 | `0x1414003c0` | `CInteractUIObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1413fe7d0` | `CInteractObject::vfunc_13` | yes |
| 14 | `0x1414040c0` | `CInteractObject::vfunc_14` | yes |
| 15 | `0x141403f90` | `CInteractObject::vfunc_15` | yes |
| 16 | `0x141403f10` | `CInteractObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractUIObject@@6B@`

## CInteractWatchTowerObject

**class** · size 0xe0 (pin) · bases `CInteractMeshObject` (source) · vftable `0x142f0d738` · source `src/ms2/client/ms2/interactobject.h:291` · status partial

RTTI `CInteractWatchTowerObject` · TD `0x143a8a4e0` · 1 RTTI vftables, 17 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CInteractMeshObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CInteractObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd8 | `unsigned char` | `m_bNear` |  |
| - | `int` | `m_pad_dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CInteractWatchTowerObject` | `0x141403440` | `virtual`<br>`~CInteractWatchTowerObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141403470` | `virtual int vfunc_1(`<br>`Unk_Entity* pEntity,`<br>`int nState)` |
| 3 | own | `vfunc_3` | `0x1414034e0` | `virtual void vfunc_3(`<br>`int nState)` |
| 4 | own | `vfunc_4` | `0x1414034d0` | `virtual int vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141404020` | `virtual int vfunc_5(`<br>`)` |
| 7 | own | `vfunc_7` | `0x1414034c0` | `virtual int vfunc_7(`<br>`)` |
| 11 | own | `vfunc_11` | `0x1414035d0` | `virtual void vfunc_11(`<br>`)` |

### Vftable `0x142f0d738` · subobject +0x0 · 17 slots

COL `0x143298fb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141403ed0` | `CInteractWatchTowerObject::`<br>`~CInteractWatchTowerObject` | yes |
| 1 | `0x141403470` | `CInteractWatchTowerObject::vfunc_1` | yes |
| 2 | `0x141404060` | `CInteractMeshObject::vfunc_2` | yes |
| 3 | `0x1414034e0` | `CInteractWatchTowerObject::vfunc_3` | yes |
| 4 | `0x1414034d0` | `CInteractWatchTowerObject::vfunc_4` | yes |
| 5 | `0x141404020` | `CInteractWatchTowerObject::vfunc_5` | yes |
| 6 | `0x1413fd9b0` | `CInteractObject::vfunc_6` | yes |
| 7 | `0x1414034c0` | `CInteractWatchTowerObject::vfunc_7` | yes |
| 8 | `0x1413ff110` | `CInteractMeshObject::vfunc_8` | yes |
| 9 | `0x1413ff140` | `CInteractMeshObject::vfunc_9` | yes |
| 10 | `0x1413fe440` | `CInteractObject::vfunc_10` | yes |
| 11 | `0x1414035d0` | `CInteractWatchTowerObject::vfunc_11` | yes |
| 12 | `0x1413fe5d0` | `CInteractObject::vfunc_12` | yes |
| 13 | `0x1413fe7d0` | `CInteractObject::vfunc_13` | yes |
| 14 | `0x1414040c0` | `CInteractObject::vfunc_14` | yes |
| 15 | `0x141403f90` | `CInteractObject::vfunc_15` | yes |
| 16 | `0x141403f10` | `CInteractObject::vfunc_16` | yes |

Vftable symbol(s): `??_7CInteractWatchTowerObject@@6B@`

## CItemCustomizeController

**class** · size 0xb8 (pin) · bases `NiRefObject` (source) · vftable `0x142f0f790` · source `src/ms2/client/ms2/itemcustomizecontroller_1.h:60` · status partial

RTTI `CItemCustomizeController` · TD `0x143a6c9e8` · 1 RTTI vftables, 42 slots · flags: rtti-vftables

> // itemcustomizecontroller_1.h - CItemCustomizeController (RTTI .?AVCItemCustomizeController@@, NiRefObject-based,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `int` | `m_nSlot` | equip slot (Initialize; 6<br>= cap, 1 = hair) |
| +0x18 | `MS2Ptr<CEquipItem>` | `m_spEquipItem` |  |
| +0x28 | `int` | `m_bUseButton1` | enables OnMouseButton1 |
| +0x2c | `int` | `m_bUseButton2` | enables OnMouseButton2 |
| +0x30 | `int` | `m_bEnabled` |  |
| +0x34 | `int` | `m_nCurIndex` | index into m_afValue |
| +0x38 | `float` | `m_afValue[2]` |  |
| +0x40 | `NiPointer<`<br>`CItemPickingHelper>` | `m_spPicker` |  |
| +0x48 | `CAtlArray<CString>` | `m_aPartNames` | attach part names of the<br>item (ctor 0x140163230,<br>RemoveAll 0x1402c2890) |
| +0x68 | `CAtlArray<CString>` | `m_aMeshNames` | picking mesh names |
| +0x88 | `efd::Point2` | `m_kCursorStart` |  |
| +0x90 | `efd::Point2` | `m_kScreenStart` |  |
| +0x98 | `int` | `m_n98` | cleared at the end of<br>vfunc_38 |
| +0xa0 | `Unk_ItemCustomizeListener*` | `m_pListener` |  |
| +0xa8 | `int` | `m_bDragging2` |  |
| +0xac | `int` | `m_bDragging1` |  |
| +0xb0 | `int` | `m_bDragging` |  |
| +0xb4 | `int` | `m_nPartCount` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemCustomizeController` | `0x141410e60` | `virtual`<br>`~CItemCustomizeController(`<br>`) = 0` |
| 3 | own | `vfunc_3` | `0x1414111d0` | `virtual int vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x1414111f0` | `virtual void vfunc_4(`<br>`)` |
| 7 | own | `vfunc_7` | `0x141411340` | `virtual void vfunc_7(`<br>`float fValue)` |
| 8 | own | `vfunc_8` | `0x1414113c0` | `virtual void vfunc_8(`<br>`int nIndex, float`<br>`fValue)` |
| 11 | own | `vfunc_11` | `0x141411450` | `virtual void vfunc_11(`<br>`)` |
| 12 | own | `vfunc_12` | `0x1414114c0` | `virtual int vfunc_12(`<br>`)` |
| 13 | own | `vfunc_13` | `0x141411580` | `virtual void vfunc_13(`<br>`MS2Ptr<CEquipItem>`<br>`spOld)` |
| 23 | own | `vfunc_23` | `0x1414115f0` | `virtual const`<br>`Unk_CustomizeRange*`<br>`vfunc_23()` |
| 24 | own | `vfunc_24` | `0x141411680` | `virtual const`<br>`Unk_CustomizeRange*`<br>`vfunc_24(int nIndex)` |
| 38 | own | `vfunc_38` | `0x141411b20` | `virtual int vfunc_38(`<br>`int bActive, const`<br>`efd::Point3& kPos)` |
| 39 | own | `vfunc_39` | `0x141412500` | `virtual void vfunc_39(`<br>`int bActive)` |
| 41 | own | `vfunc_41` | `0x1414126d0` | `virtual int vfunc_41(`<br>`)` |

### Vftable `0x142f0f790` · subobject +0x0 · 42 slots

COL `0x143299448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141412ed0` | `CItemCustomizeController::GetRTTI` | - |
| 3 | `0x1414111d0` | `CItemCustomizeController::vfunc_3` | yes |
| 4 | `0x1414111f0` | `CItemCustomizeController::vfunc_4` | yes |
| 5 | `0x140b02d50` | `CItemCustomizeController::vfunc_5` | - |
| 6 | `0x141413140` | `CItemCustomizeController::vfunc_6` | - |
| 7 | `0x141411340` | `CItemCustomizeController::vfunc_7` | yes |
| 8 | `0x1414113c0` | `CItemCustomizeController::vfunc_8` | yes |
| 9 | `0x140b02dc0` | `CItemCustomizeController::vfunc_9` | - |
| 10 | `0x140b02db0` | `CItemCustomizeController::vfunc_10` | - |
| 11 | `0x141411450` | `CItemCustomizeController::vfunc_11` | yes |
| 12 | `0x1414114c0` | `CItemCustomizeController::vfunc_12` | yes |
| 13 | `0x141411580` | `CItemCustomizeController::vfunc_13` | yes |
| 14 | `0x140b02d70` | `CItemCustomizeController::vfunc_14` | - |
| 15 | `0x140b02d80` | `CItemCustomizeController::vfunc_15` | - |
| 16 | `0x140b02d60` | `CItemCustomizeController::vfunc_16` | - |
| 17 | `0x140b02c20` | `CItemCustomizeController::vfunc_17` | - |
| 18 | `0x140b02bf0` | `CItemCustomizeController::vfunc_18` | - |
| 19 | `0x140b02cd0` | `CItemCustomizeController::vfunc_19` | - |
| 20 | `0x140b02cc0` | `CItemCustomizeController::vfunc_20` | - |
| 21 | `0x140b02c40` | `CItemCustomizeController::vfunc_21` | - |
| 22 | `0x140b02c60` | `CItemCustomizeController::vfunc_22` | - |
| 23 | `0x1414115f0` | `CItemCustomizeController::vfunc_23` | yes |
| 24 | `0x141411680` | `CItemCustomizeController::vfunc_24` | yes |
| 25 | `0x140b02ce0` | `CItemCustomizeController::vfunc_25` | - |
| 26 | `0x140b02d10` | `CItemCustomizeController::vfunc_26` | - |
| 27 | `0x140b02c00` | `CItemCustomizeController::vfunc_27` | - |
| 28 | `0x141413080` | `CItemCustomizeController::vfunc_28` | - |
| 29 | `0x1414131b0` | `CItemCustomizeController::vfunc_29` | - |
| 30 | `0x141413120` | `CItemCustomizeController::vfunc_30` | - |
| 31 | `0x141413110` | `CItemCustomizeController::vfunc_31` | - |
| 32 | `0x1414130f0` | `CItemCustomizeController::vfunc_32` | - |
| 33 | `0x1414130c0` | `CItemCustomizeController::vfunc_33` | - |
| 34 | `0x141413130` | `CItemCustomizeController::vfunc_34` | - |
| 35 | `0x1414130e0` | `CItemCustomizeController::vfunc_35` | - |
| 36 | `0x1414130d0` | `CItemCustomizeController::vfunc_36` | - |
| 37 | `0x140b02be0` | `CItemCustomizeController::vfunc_37` | - |
| 38 | `0x141411b20` | `CItemCustomizeController::vfunc_38` | yes |
| 39 | `0x141412500` | `CItemCustomizeController::vfunc_39` | yes |
| 40 | `0x140b02c10` | `CItemCustomizeController::vfunc_40` | - |
| 41 | `0x1414126d0` | `CItemCustomizeController::vfunc_41` | yes |

Vftable symbol(s): `??_7CItemCustomizeController@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1400c6730_cameraheaderstatics.cpp:18`

## CItemLoader

**class** · size 0x58 (pin) · bases `CThread`, `TSingleton<CItemLoader>` (source) · vftable `0x142e2ab78` (base subobject) · source `src/ms2/client/ms2/itemloadinfo.h:50` · status partial

RTTI `CItemLoadInfo` · TD `0x143a75a78` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, rtti-vftables

> // itemloadinfo.h - CItemLoadInfo (RTTI .?AVCItemLoadInfo@@, 0x58 bytes) and CItemLoader (RTTI .?AVCItemLoader@@, 0x58 bytes), the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CItemLoader>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `ItemLoadInfoMap` | `m_pending` | queued requests by id |
| +0x30 | `ItemLoadInfoMap` | `m_loaded` | finished requests by id |
| +0x40 | `int` | `m_bStop` |  |
| +0x48 | `HANDLE` | `m_hStop` | created by the thread |
| +0x50 | `HANDLE` | `m_hWake` | semaphore, one count per request |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemLoader` | `0x140d31860` | `virtual ~CItemLoader()` |
| 1 | own | `vfunc_1` | `0x140d31910` | `virtual unsigned vfunc_1(`<br>`void* pUser, Unk_140659080&`<br>`start)` |

### Vftable `0x142e2ab78` · subobject +0x0 · 2 slots

COL `0x14326f1c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d38670` | `CItemLoader::~CItemLoader` | yes |
| 1 | `0x140d31910` | `CItemLoader::vfunc_1` | yes |

### Vftable `0x142e2ab90` · subobject +0x18 · 1 slots

COL `0x14326f2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d38478` | `CItemLoader::~CItemLoader` | yes |

Vftable symbol(s): `??_7CItemLoader@@6BCThread@@@`, `??_7CItemLoader@@6B?$TSingleton@VCItemLoader@@@@@`

## CItemLoadInfo

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142e2ab58` · source `src/ms2/client/ms2/itemloadinfo.h:32` · status partial

RTTI `CItemLoadInfo` · TD `0x143a75a50` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // itemloadinfo.h - CItemLoadInfo (RTTI .?AVCItemLoadInfo@@, 0x58 bytes) and CItemLoader (RTTI .?AVCItemLoader@@, 0x58 bytes), the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_type` |  |
| +0x20 | `MS2Ptr<CItem>` | `m_item` |  |
| +0x30 | `MS2Ptr<CPtred>` | `m_target` | a CPtred-derived target<br>(type 2) |
| +0x40 | `int` | `m_40` | caller value |
| +0x48 | `std::map<std::string,`<br>`std::list<NiAVObjectPtr>`<br>`>` | `m_nifs` | the loaded nifs by model<br>path |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemLoadInfo` | `0x140d31700` | `virtual ~CItemLoadInfo()` |

### Vftable `0x142e2ab58` · subobject +0x0 · 1 slots

COL `0x14326f148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d38630` | `CItemLoadInfo::~CItemLoadInfo` | yes |

Vftable symbol(s): `??_7CItemLoadInfo@@6B@`

## CItemMorphController

**class** · size 0xc0 (pin) · bases `CItemCustomizeController` (source) · vftable `0x142f10200` · source `src/ms2/client/ms2/itemmorphcontroller.h:15` · status partial

RTTI `CItemMorphController` · TD `0x143a8a630` · 1 RTTI vftables, 43 slots · flags: rtti-vftables

> // itemmorphcontroller.h - CItemMorphController (RTTI .?AVCItemMorphController@@, 0xc0 bytes): the customize

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemCustomizeController` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb8 | `float` | `m_fWheelStep` | wheel step (client config +0x2d90) |
| +0xbc | `int` | `m_nBC` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemMorphController` | `0x141416e20` | `virtual`<br>`~CItemMorphController(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141416e50` | `virtual int vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x141416eb0` | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141416f00` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | `0x141416ed0` | `virtual void vfunc_6(`<br>`)` |
| 11 | own | `vfunc_11` | `0x141417230` | `virtual void vfunc_11(`<br>`)` |
| 14 | own | `vfunc_14` | `0x141417100` | `virtual void vfunc_14(`<br>`float fValue)` |
| 15 | own | `vfunc_15` | `0x141417140` | `virtual void vfunc_15(`<br>`int nIndex, float`<br>`fValue)` |
| 19 | own | `vfunc_19` | `0x141416f10` | `virtual float`<br>`vfunc_19()` |
| 20 | own | `vfunc_20` | `0x141416f40` | `virtual float`<br>`vfunc_20()` |
| 23 | own | `vfunc_23` | `0x141416f70` | `virtual const`<br>`Unk_CustomizeRange*`<br>`vfunc_23()` |
| 24 | own | `vfunc_24` | `0x141416fd0` | `virtual const`<br>`Unk_CustomizeRange*`<br>`vfunc_24(int nIndex)` |
| 25 | own | `vfunc_25` | `0x141417030` | `virtual void vfunc_25(`<br>`float* pfMin, float*`<br>`pfMax)` |
| 26 | own | `vfunc_26` | `0x141417090` | `virtual void vfunc_26(`<br>`int nIndex, float*`<br>`pfMin, float* pfMax)` |
| 27 | own | `vfunc_27` | `0x1414171e0` | `virtual int vfunc_27(`<br>`)` |
| 28 | own | `vfunc_28` | `0x141417470` | `virtual void vfunc_28(`<br>`)` |
| 29 | own | `vfunc_29` | `0x141417310` | `virtual int vfunc_29(`<br>`)` |
| 38 | own | `vfunc_38` | `0x141417870` | `virtual int vfunc_38(`<br>`int bActive, const`<br>`efd::Point3& kPos)` |
| 40 | own | `vfunc_40` | `0x1414175c0` | `virtual float`<br>`vfunc_40()` |
| 41 | own | `vfunc_41` | `0x1414175e0` | `virtual int vfunc_41(`<br>`)` |
| 42 | own | `vfunc_42` | `0x141417660` | `virtual void vfunc_42(`<br>`int nIndex, float`<br>`fValue,`<br>`NiInterpController*`<br>`pCtrl)` |

### Vftable `0x142f10200` · subobject +0x0 · 43 slots

COL `0x1432995d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141418a70` | `CItemMorphController::~CItemMorphController` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141418ad0` | `CItemMorphController::GetRTTI` | - |
| 3 | `0x141416e50` | `CItemMorphController::vfunc_3` | yes |
| 4 | `0x141416eb0` | `CItemMorphController::vfunc_4` | yes |
| 5 | `0x141416f00` | `CItemMorphController::vfunc_5` | yes |
| 6 | `0x141416ed0` | `CItemMorphController::vfunc_6` | yes |
| 7 | `0x141411340` | `CItemCustomizeController::vfunc_7` | yes |
| 8 | `0x1414113c0` | `CItemCustomizeController::vfunc_8` | yes |
| 9 | `0x140b02dc0` | `CItemCustomizeController::vfunc_9` | - |
| 10 | `0x140b02db0` | `CItemCustomizeController::vfunc_10` | - |
| 11 | `0x141417230` | `CItemMorphController::vfunc_11` | yes |
| 12 | `0x1414114c0` | `CItemCustomizeController::vfunc_12` | yes |
| 13 | `0x141411580` | `CItemCustomizeController::vfunc_13` | yes |
| 14 | `0x141417100` | `CItemMorphController::vfunc_14` | yes |
| 15 | `0x141417140` | `CItemMorphController::vfunc_15` | yes |
| 16 | `0x140b02d60` | `CItemCustomizeController::vfunc_16` | - |
| 17 | `0x140b02c20` | `CItemCustomizeController::vfunc_17` | - |
| 18 | `0x140b02bf0` | `CItemCustomizeController::vfunc_18` | - |
| 19 | `0x141416f10` | `CItemMorphController::vfunc_19` | yes |
| 20 | `0x141416f40` | `CItemMorphController::vfunc_20` | yes |
| 21 | `0x140b02c40` | `CItemCustomizeController::vfunc_21` | - |
| 22 | `0x140b02c60` | `CItemCustomizeController::vfunc_22` | - |
| 23 | `0x141416f70` | `CItemMorphController::vfunc_23` | yes |
| 24 | `0x141416fd0` | `CItemMorphController::vfunc_24` | yes |
| 25 | `0x141417030` | `CItemMorphController::vfunc_25` | yes |
| 26 | `0x141417090` | `CItemMorphController::vfunc_26` | yes |
| 27 | `0x1414171e0` | `CItemMorphController::vfunc_27` | yes |
| 28 | `0x141417470` | `CItemMorphController::vfunc_28` | yes |
| 29 | `0x141417310` | `CItemMorphController::vfunc_29` | yes |
| 30 | `0x141413120` | `CItemCustomizeController::vfunc_30` | - |
| 31 | `0x141413110` | `CItemCustomizeController::vfunc_31` | - |
| 32 | `0x1414130f0` | `CItemCustomizeController::vfunc_32` | - |
| 33 | `0x1414130c0` | `CItemCustomizeController::vfunc_33` | - |
| 34 | `0x141413130` | `CItemCustomizeController::vfunc_34` | - |
| 35 | `0x1414130e0` | `CItemCustomizeController::vfunc_35` | - |
| 36 | `0x1414130d0` | `CItemCustomizeController::vfunc_36` | - |
| 37 | `0x140b02be0` | `CItemCustomizeController::vfunc_37` | - |
| 38 | `0x141417870` | `CItemMorphController::vfunc_38` | yes |
| 39 | `0x141412500` | `CItemCustomizeController::vfunc_39` | yes |
| 40 | `0x1414175c0` | `CItemMorphController::vfunc_40` | yes |
| 41 | `0x1414175e0` | `CItemMorphController::vfunc_41` | yes |
| 42 | `0x141417660` | `CItemMorphController::vfunc_42` | yes |

Vftable symbol(s): `??_7CItemMorphController@@6B@`

## CItemPickingHelper

**class** · size 0x68 (pin) · bases `NiRefObject` (source) · vftable `0x142f10558` · source `src/ms2/client/ms2/itempickinghelper.h:69` · status partial

RTTI `CItemPickingHelper` · TD `0x143a8a660` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // itempickinghelper.h - CItemPickingHelper (RTTI .?AVCItemPickingHelper@@, NiRefObject-based, 0x68 bytes): ray-picks

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `Unk_PickMeshPtr` | `m_spMesh` | mesh hit by the last<br>successful pick |
| +0x18 | `int` | `m_nMode` | (w22: m_nUnk18) 0 = idle, 1<br>= dragging |
| +0x20 | `Unk_UVPickerPtr` | `m_spPicker` |  |
| +0x28 | `CAtlArray<MS2Ptr<`<br>`CEquipModel> >` | `m_targets` |  |
| +0x48 | `int` | `m_nPicked` | index into m_targets, -1 =<br>none |
| +0x4c | `efd::Point2` | `m_kUv0` |  |
| +0x54 | `efd::Point2` | `m_kUv1` |  |
| +0x60 | `Unk_PickMeshPtr` | `m_spLast` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CItemPickingHelper` | `0x141418cd0` | `virtual`<br>`~CItemPickingHelper()` |

### Vftable `0x142f10558` · subobject +0x0 · 2 slots

COL `0x143299668` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141419870` | `CItemPickingHelper::~CItemPickingHelper` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CItemPickingHelper@@6B@`

## CItemUgcMesh

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142f119f8` · source `src/ms2/client/ms2/itemugcmesh.h:21` · status full

RTTI `names` · TD `0x143a8ab48` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // itemugcmesh.h - CItemUgcMesh and CItemUgcMeshContainer (RTTI names), the UGC (user-made texture) mesh list of an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_str18` |  |
| +0x20 | `NiAVObjectPtr` | `m_spObject` | mesh object |
| +0x28 | `NiTexturePtr` | `m_spTexture` | UGC texture (CloneCube::FUN_141085700<br>returns it) |

### Vftable `0x142f119f8` · subobject +0x0 · 1 slots

COL `0x143299e40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141427800` | `CItemUgcMesh::~CItemUgcMesh` | - |

Vftable symbol(s): `??_7CItemUgcMesh@@6B@`

## CItemUgcMeshContainer

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142ea73f8` · source `src/ms2/client/ms2/itemugcmesh.h:36` · status full

RTTI `names` · TD `0x143a82408` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // itemugcmesh.h - CItemUgcMesh and CItemUgcMeshContainer (RTTI names), the UGC (user-made texture) mesh list of an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<MS2Ptr<CItemUgcMesh> >` | `m_meshes` |  |

### Vftable `0x142ea73f8` · subobject +0x0 · 1 slots

COL `0x143287730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141086480` | `CItemUgcMeshContainer::~CItemUgcMeshContainer` | - |

Vftable symbol(s): `??_7CItemUgcMeshContainer@@6B@`

## CKfmCubeGuide

**class** · size 0x38 (pin) · bases `CCubeGuideWrapper` (source) · vftable `0x142eabde8` · source `src/ms2/client/ms2/cubeguide.h:105` · status partial

RTTI `CCubeGuideWrapper` · TD `0x143a826e0` · 1 RTTI vftables, 16 slots · flags: offsets-incomplete, rtti-vftables

> // cubeguide.h - cube placement guide wrappers (RTTI CCubeGuideWrapper, CNifCubeGuide, CKfmCubeGuide,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCubeGuideWrapper` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::SmartPointer<egf::Entity>` | `entity` |  |
| +0x20 | `NiNode*` | `parent` |  |
| - | `int` | `pendingAlpha` |  |
| - | `float` | `alpha` |  |
| - | `int` | `rootReady` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CKfmCubeGuide` | - | `virtual ~CKfmCubeGuide()` |

### Vftable `0x142eabde8` · subobject +0x0 · 16 slots

COL `0x1432881a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410b22e0` | `CKfmCubeGuide::~CKfmCubeGuide` | yes |
| 1 | `0x1410b1420` | `CKfmCubeGuide::vfunc_1` | - |
| 2 | `0x1410b1710` | `CKfmCubeGuide::vfunc_2` | - |
| 3 | `0x1410b1750` | `CKfmCubeGuide::vfunc_3` | - |
| 4 | `0x1410b17c0` | `CKfmCubeGuide::vfunc_4` | - |
| 5 | `0x1410b1820` | `CKfmCubeGuide::vfunc_5` | - |
| 6 | `0x1410b1ce0` | `CKfmCubeGuide::vfunc_6` | - |
| 7 | `0x1410b1d40` | `CKfmCubeGuide::vfunc_7` | - |
| 8 | `0x1410b18d0` | `CKfmCubeGuide::vfunc_8` | - |
| 9 | `0x1410b1da0` | `CKfmCubeGuide::vfunc_9` | - |
| 10 | `0x1410b1de0` | `CKfmCubeGuide::vfunc_10` | - |
| 11 | `0x1410b1e80` | `CKfmCubeGuide::vfunc_11` | - |
| 12 | `0x1410b24a0` | `CCubeGuideWrapper::vfunc_12` | - |
| 13 | `0x1410af9a0` | `CCubeGuideWrapper::vfunc_13` | yes |
| 14 | `0x1410afa10` | `CCubeGuideWrapper::vfunc_14` | yes |
| 15 | `0x1410b2490` | `CCubeGuideWrapper::vfunc_15` | - |

Vftable symbol(s): `??_7CKfmCubeGuide@@6B@`

## CKfmModel

**class** · size 0x140 (pin) · bases `CEquipModel`, `NiActorManager::CallbackObject` (source) · vftable `0x142f134b0` (base subobject) · source `src/ms2/client/ms2/kfmmodel.h:56` · status partial

RTTI `CKfmModel` · TD `0x143a8ad60` · 2 RTTI vftables, 41 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEquipModel` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `NiActorManager::`<br>`CallbackObject` | 280 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x120 | `int` | `m_nUpdateHR` | (vfunc_10 pending) |
| +0x124 | `int` | `m_nUpdateTransform` | (vfunc_11 pending) |
| +0x128 | `unsigned char` | `m_bPhysicsLoaded` | set by vfunc_33 |
| +0x130 | `egf::EntityPtr` | `m_spEntity` |  |
| +0x138 | `efd::SmartPointer<`<br>`Unk_KfmPhysics>` | `m_pPhysics` | intrusive-counted<br>physics helper<br>(FUN_1414423d0 assigns) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CKfmModel` | `0x14143d680` | `virtual ~CKfmModel()` |
| 1 | own | `AnimActivated` | `0x1414406d0` | `virtual void AnimActivated(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 2 | own | `AnimDeactivated` | `0x1414406f0` | `virtual void`<br>`AnimDeactivated(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 3 | own | `AnimCompleted` | `0x141440710` | `virtual void AnimCompleted(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 4 | own | `vfunc_4` | `0x14143d730` | `virtual int vfunc_4(`<br>`CString strPath)` |
| 5 | own | `vfunc_5` | `0x14143da90` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x14143db00` | `virtual int vfunc_6()` |
| 7 | own | `vfunc_7` | `0x14143e090` | `virtual int vfunc_7()` |
| 8 | own | `vfunc_8` | `0x14143e190` | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | `0x14143e1b0` | `virtual int vfunc_9()` |
| 10 | own | `vfunc_10` | `0x14143e240` | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | `0x14143e3e0` | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | `0x14143e670` | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | `0x14143e900` | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | `0x14143ee10` | `virtual void* vfunc_14()` |
| 15 | own | `vfunc_15` | `0x14143ed00` | `virtual int vfunc_15()` |
| 16 | own | `vfunc_16` | `0x14143ee70` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x14143eee0` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x14143f110` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | `0x14143f140` | `virtual void vfunc_19(`<br>`double fTime)` |
| 20 | own | `TextKeyEvent` | `0x141440730` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`const NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequenc` |
| 21 | own | `EndOfSequence` | `0x1414408c0` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 22 | own | `vfunc_22` | `0x14143f970` | `virtual void vfunc_22(`<br>`float f)` |
| 24 | own | `vfunc_24` | `0x14143f9f0` | `virtual void vfunc_24(`<br>`const NiPoint3& p)` |
| 26 | own | `vfunc_26` | `0x14143fa80` | `virtual void vfunc_26(`<br>`const NiPoint3& p)` |
| 28 | own | `vfunc_28` | `0x14143fc70` | `virtual void vfunc_28(`<br>`void* pPos, void* pMatrix3,`<br>`float fScale)` |
| 29 | own | `vfunc_29` | `0x14143fb10` | `virtual void vfunc_29(`<br>`void* pPos, void* pRotDeg,`<br>`float fScale)` |
| 30 | own | `vfunc_30` | `0x14143fd30` | `virtual void vfunc_30(`<br>`void* pPos, void* pRot,`<br>`float fScale)` |
| 31 | own | `vfunc_31` | `0x14143fe10` | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | `0x14143f2a0` | `virtual void vfunc_32(int`<br>`n)` |
| 33 | own | `vfunc_33` | `0x14143e0d0` | `virtual int vfunc_33()` |
| 34 | own | `vfunc_34` | `0x14143e160` | `virtual void vfunc_34()` |

### Vftable `0x142f134b0` · subobject +0x0 · 35 slots

COL `0x14329a448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141442670` | `CKfmModel::~CKfmModel` | yes |
| 1 | `0x141442890` | `CKfmModel::GetClassDesc` | - |
| 2 | `0x141442960` | `CKfmModel::TypeCast` | - |
| 3 | `0x1414429b0` | `CKfmModel::TypeCast` | - |
| 4 | `0x14143d730` | `CKfmModel::vfunc_4` | yes |
| 5 | `0x14143da90` | `CKfmModel::vfunc_5` | yes |
| 6 | `0x14143db00` | `CKfmModel::vfunc_6` | yes |
| 7 | `0x14143e090` | `CKfmModel::vfunc_7` | yes |
| 8 | `0x14143e190` | `CKfmModel::vfunc_8` | yes |
| 9 | `0x14143e1b0` | `CKfmModel::vfunc_9` | yes |
| 10 | `0x14143e240` | `CKfmModel::vfunc_10` | yes |
| 11 | `0x14143e3e0` | `CKfmModel::vfunc_11` | yes |
| 12 | `0x14143e670` | `CKfmModel::vfunc_12` | yes |
| 13 | `0x14143e900` | `CKfmModel::vfunc_13` | yes |
| 14 | `0x14143ee10` | `CKfmModel::vfunc_14` | yes |
| 15 | `0x14143ed00` | `CKfmModel::vfunc_15` | yes |
| 16 | `0x14143ee70` | `CKfmModel::vfunc_16` | yes |
| 17 | `0x14143eee0` | `CKfmModel::vfunc_17` | yes |
| 18 | `0x14143f110` | `CKfmModel::vfunc_18` | yes |
| 19 | `0x14143f140` | `CKfmModel::vfunc_19` | yes |
| 20 | `0x1411fff90` | `CEquipModel::vfunc_20` | yes |
| 21 | `0x1411fffc0` | `CEquipModel::vfunc_21` | yes |
| 22 | `0x14143f970` | `CKfmModel::vfunc_22` | yes |
| 23 | `0x141200010` | `CEquipModel::vfunc_23` | yes |
| 24 | `0x14143f9f0` | `CKfmModel::vfunc_24` | yes |
| 25 | `0x141200070` | `CEquipModel::vfunc_25` | yes |
| 26 | `0x14143fa80` | `CKfmModel::vfunc_26` | yes |
| 27 | `0x141200190` | `CEquipModel::vfunc_27` | yes |
| 28 | `0x14143fc70` | `CKfmModel::vfunc_28` | yes |
| 29 | `0x14143fb10` | `CKfmModel::vfunc_29` | yes |
| 30 | `0x14143fd30` | `CKfmModel::vfunc_30` | yes |
| 31 | `0x14143fe10` | `CKfmModel::vfunc_31` | yes |
| 32 | `0x14143f2a0` | `CKfmModel::vfunc_32` | yes |
| 33 | `0x14143e0d0` | `CKfmModel::vfunc_33` | yes |
| 34 | `0x14143e160` | `CKfmModel::vfunc_34` | yes |

### Vftable `0x142f135d0` · subobject +0x118 · 6 slots

COL `0x14329a500` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141442600` | `CKfmModel::~CKfmModel` | yes |
| 1 | `0x1414406d0` | `CKfmModel::AnimActivated` | yes |
| 2 | `0x1414406f0` | `CKfmModel::AnimDeactivated` | yes |
| 3 | `0x141440710` | `CKfmModel::AnimCompleted` | yes |
| 4 | `0x141440730` | `CKfmModel::TextKeyEvent` | yes |
| 5 | `0x1414408c0` | `CKfmModel::EndOfSequence` | yes |

Vftable symbol(s): `??_7CKfmModel@@6BCEquipModel@@@`, `??_7CKfmModel@@6BCallbackObject@NiActorManager@@@`

## ClearCachedShaderFunctor

**class** · size 0x18 (pin) · bases `SceneGraphService::EntitySceneGraphFunctor`, `SceneGraphService::HandleSceneGraphFunctor` (source) · vftable `0x142f26760` (base subobject) · source `src/ms2/client/ms2/ms2scenegraphservice.cpp:117` · status full

RTTI `ClearCachedShaderFunctor` · TD `0x143a8d278` · 2 RTTI vftables, 4 slots · flags: unit-local-view, vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::`<br>`SceneGraphService::`<br>`EntitySceneGraphFunctor` | 0 | -1 | 0 | 0 | 64 | - |
| 2 | `ecr::`<br>`SceneGraphService::`<br>`HandleSceneGraphFunctor` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiRenderer*` | `m_pkRenderer` |  |

### Vftable `0x142f26760` · subobject +0x0 · 2 slots

COL `0x14329fd98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414fc1e0` | `RClearCachedShaderFunctor` | - |
| 1 | `0x1414fc560` | `ClearCachedShaderFunctor::`<br>`~ClearCachedShaderFunctor` | - |

### Vftable `0x142f26778` · subobject +0x8 · 2 slots

COL `0x14329fe20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414fc0d0` | `RClearCachedShaderFunctor` | - |
| 1 | `0x1414fc2f0` | `ClearCachedShaderFunctor::`<br>`~ClearCachedShaderFunctor` | - |

Vftable symbol(s): `??_7ClearCachedShaderFunctor@@6BEntitySceneGraphFunctor@SceneGraphService@ecr@@@`, `??_7ClearCachedShaderFunctor@@6BHandleSceneGraphFunctor@SceneGraphService@ecr@@@`

## CLiftableObject

**class** · size 0x120 (pin) · bases `CPtred` (source) · vftable `0x142f13bd8` · source `src/ms2/client/ms2/liftableobject.h:13` · status full

RTTI `CLiftableObject` · TD `0x143a8ad80` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // liftableobject.h - CLiftableObject (RTTI .?AVCLiftableObject@@, vftable 0x142f13bd8, 1 slot): the client-side state of a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nState` |  |
| +0x1c | `bool` | `m_bFixed` |  |
| +0x20 | `int` | `m_nKind` |  |
| +0x28 | `QuestMask` | `m_maskA` |  |
| +0x68 | `QuestMask` | `m_maskB` |  |
| +0xa8 | `int` | `m_nA8` |  |
| +0xb0 | `CString` | `m_strName` |  |
| +0xb8 | `egf::EntityPtr` | `m_ent` |  |
| +0xc0 | `bool` | `m_bC0` |  |
| +0xc1 | `bool` | `m_bC1` |  |
| +0xc2 | `bool` | `m_bC2` |  |
| +0xc4 | `Vector3` | `m_vC4` |  |
| +0xd0 | `Timer` | `m_timer` |  |
| +0x108 | `bool` | `m_b108` |  |
| +0x10c | `Vector3` | `m_v10c` |  |
| +0x118 | `float` | `m_fRange` |  |
| +0x11c | `int` | `m_nEffect` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLiftableObject` | `0x1414471b0` | `virtual ~CLiftableObject(`<br>`)` |

### Vftable `0x142f13bd8` · subobject +0x0 · 1 slots

COL `0x14329a550` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141448150` | `CLiftableObject::~CLiftableObject` | yes |

Vftable symbol(s): `??_7CLiftableObject@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiquestnavigation.cpp:44`, `src/ms2/client/ms2/worldservice_1.cpp:3446`

## CLiftableTarget

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142f13d58` · source `src/ms2/client/ms2/liftabletarget.h:11` · status full

RTTI `CLiftableTarget` · TD `0x143a8ada8` · 1 RTTI vftables, 3 slots · 3 recovered slots · flags: rtti-vftables

> // liftabletarget.h - CLiftableTarget (RTTI .?AVCLiftableTarget@@, 0x48 bytes, vftable 3 slots) and its two kinds

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | target id (property 0x79ec600a) |
| +0x1c | `Vector3` | `m_vPos` | position (property 0xfd95ca52) |
| +0x28 | `Vector3` | `m_vRot` | rotation in degrees (property 0x68c7c29d) |
| +0x38 | `egf::EntityPtr` | `m_ent` |  |
| +0x40 | `int` | `m_nFx` | effect handle |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLiftableTarget` | `0x141448230` | `virtual ~CLiftableTarget(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1414482a0` | `virtual int vfunc_1(`<br>`egf::EntityPtr ent)` |
| 2 | own | `vfunc_2` | - | `virtual CString vfunc_2(`<br>`) = 0` |

### Vftable `0x142f13d58` · subobject +0x0 · 3 slots

COL `0x14329a5d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141448b50` | `CLiftableTarget::~CLiftableTarget` | yes |
| 1 | `0x1414482a0` | `CLiftableTarget::vfunc_1` | yes |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CLiftableTarget@@6B@`

## CLiftableTargetBox

**class** · size 0x48 (pin) · bases `CLiftableTarget` (source) · vftable `0x142ffecf0` · source `src/ms2/client/ms2/liftabletarget.h:31` · status partial

RTTI `CLiftableTargetBox` · TD `0x143a9ecc8` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CLiftableTarget` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x141448970` | `virtual CString vfunc_2()` |

### Vftable `0x142ffecf0` · subobject +0x0 · 3 slots

COL `0x1432cc978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bfa1b0` | `CLiftableTargetBox::~CLiftableTargetBox` | - |
| 1 | `0x1414482a0` | `CLiftableTarget::vfunc_1` | yes |
| 2 | `0x141448970` | `CLiftableTargetBox::vfunc_2` | yes |

Vftable symbol(s): `??_7CLiftableTargetBox@@6B@`

## CLiftableTargetGuide

**class** · size 0x50 (pin) · bases `CLiftableTarget` (source) · vftable `0x142ffed10` · source `src/ms2/client/ms2/liftabletarget.h:38` · status partial

RTTI `CLiftableTargetGuide` · TD `0x143a9ecf8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CLiftableTarget` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `CString` | `m_strGuide` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1414489c0` | `virtual int vfunc_1(egf::`<br>`EntityPtr ent)` |
| 2 | own | `vfunc_2` | `0x141448b00` | `virtual CString vfunc_2()` |

### Vftable `0x142ffed10` · subobject +0x0 · 3 slots

COL `0x1432cca00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bfa1f0` | `CLiftableTargetGuide::~CLiftableTargetGuide` | - |
| 1 | `0x1414489c0` | `CLiftableTargetGuide::vfunc_1` | yes |
| 2 | `0x141448b00` | `CLiftableTargetGuide::vfunc_2` | yes |

Vftable symbol(s): `??_7CLiftableTargetGuide@@6B@`

## CLightEffect

**class** · size 0x88 (pin) · bases `TransitionEffect` (source) · vftable `0x142f14568` · source `src/ms2/client/ms2/lighteffectparam.h:86` · status full

RTTI `CLightEffect` · TD `0x143a8ae50` · 1 RTTI vftables, 14 slots · 14 recovered slots · flags: rtti-vftables

> // 0x88 bytes. vftable 0x142f8b3e8 (14 slots). dtor 0x14144a240, ??_G 0x14144b510. RTTI "CLightEffect" 0x143adc900.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TransitionEffect` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CEffect` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x58 | `efd::SmartPointer<`<br>`NiNode>` | `m_spParent` | node the light hangs from<br>(effect root or the named<br>node) |
| +0x60 | `efd::SmartPointer<`<br>`NiNode>` | `m_spOuter` | root or the SeparateNode<br>wrapping it |
| +0x68 | `efd::SmartPointer<`<br>`NiNode>` | `m_spLightNode` | "Light Effect Root"<br>EffectNode |
| +0x70 | `egf::EntityPtr` | `m_entity` | the "EffectPointLight"<br>entity |
| +0x78 | `float` | `m_fDimmer` |  |
| +0x7c | `Vector3` | `m_ptTranslate` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLightEffect` | - | `virtual ~CLightEffect()` |
| 3 | own | `vfunc_3` | `0x14144a2d0` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 4 | own | `vfunc_4` | `0x14144ad00` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x14144adf0` | `virtual void vfunc_7()` |
| 9 | own | `vfunc_9` | `0x14144acc0` | `virtual bool vfunc_9()` |
| 10 | own | `vfunc_10` | `0x14144b060` | `virtual void vfunc_10(bool`<br>`bVisible)` |
| 12 | own | `vfunc_12` | `0x14144b610` | `virtual int vfunc_12()` |
| 13 | own | `vfunc_13` | `0x14144ae60` | `virtual void vfunc_13(`<br>`TransitionData* pFrom,`<br>`TransitionData* pTo, float`<br>`fT)` |

### Vftable `0x142f14568` · subobject +0x0 · 14 slots

COL `0x14329a838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144b510` | `CLightEffect::~CLightEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14144b620` | `CLightEffect::GetRTTI` | - |
| 3 | `0x14144a2d0` | `CLightEffect::vfunc_3` | yes |
| 4 | `0x14144ad00` | `CLightEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x14144adf0` | `CLightEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x14144acc0` | `CLightEffect::vfunc_9` | yes |
| 10 | `0x14144b060` | `CLightEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x14144b610` | `CLightEffect::vfunc_12` | yes |
| 13 | `0x14144ae60` | `CLightEffect::vfunc_13` | yes |

Vftable symbol(s): `??_7CLightEffect@@6B@`

## CLightEffectParam

**class** · size 0xb8 (pin) · bases `TransitionEffectParam` (source) · vftable `0x142f14520` · source `src/ms2/client/ms2/lighteffectparam.h:57` · status full

RTTI `CLightEffectParam` · TD `0x143a8ae28` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TransitionEffectParam` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `CString` | `m_strParentNode` | <attachInfo<br>parentNode> |
| +0x78 | `Vector3` | `m_ptTranslate` | <transform translate> |
| +0x84 | `Unk_LightColor` | `m_clrDiffuse` | <light diffuse><br>(default 1,1,1 if not<br>3 components) |
| +0x90 | `Unk_LightColor` | `m_clrSpecular` | <light specular> |
| +0x9c | `float` | `m_fDimmer` | 1.0 |
| +0xa0 | `float` | `m_fRange` | 1000.0 |
| +0xa4 | `float` | `m_fAttConstant` | 1.0 |
| +0xa8 | `float` | `m_fAttLinear` |  |
| +0xac | `float` | `m_fAttQuadratic` |  |
| +0xb0 | `bool` | `m_bUsePreDataTransform` |  |
| +0xb1 | `Unk_LightUpdateBits` | `m_update` | <update<br>translate/rotation/scale> |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141449600` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x14144a0f0` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142f14520` · subobject +0x0 · 8 slots

COL `0x14329a7a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144b570` | `CLightEffectParam::~CLightEffectParam` | - |
| 1 | `0x141449600` | `CLightEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x14144a0f0` | `CLightEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CLightEffectParam@@6B@`

## CLinearMotionController

**class** · size 0x60 (pin) · bases `CMotionController` (source) · vftable `0x142f73268` · source `src/ms2/client/ms2/motioncontroller.h:107` · status partial

RTTI `CLinearMotionController` · TD `0x143a96350` · 1 RTTI vftables, 7 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMotionController` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x58 | `char` | `m_pad58[8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417f5ee0` | `virtual const NiRTTI* vfunc_1()` |
| 2 | own | `vfunc_2` | `0x141488df0` | `virtual int vfunc_2(`<br>`Unk_MotionData* pData, PCBase*`<br>`pTarget)` |
| 3 | own | `vfunc_3` | `0x141488e30` | `virtual Vector3 vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141488e60` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141488e80` | `virtual bool vfunc_5(double fTime)` |

### Vftable `0x142f73268` · subobject +0x0 · 7 slots

COL `0x1432b7700` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f5d70` | `CLinearMotionController::`<br>`~CLinearMotionController` | - |
| 1 | `0x1417f5ee0` | `CLinearMotionController::vfunc_1` | yes |
| 2 | `0x141488df0` | `CLinearMotionController::vfunc_2` | yes |
| 3 | `0x141488e30` | `CLinearMotionController::vfunc_3` | yes |
| 4 | `0x141488e60` | `CLinearMotionController::vfunc_4` | yes |
| 5 | `0x141488e80` | `CLinearMotionController::vfunc_5` | yes |
| 6 | `0x141488470` | `CMotionController::vfunc_6` | yes |

Vftable symbol(s): `??_7CLinearMotionController@@6B@`

## CLoadingImageTable

**class** · size 0xa8 (pin) · bases `TSingleton<CLoadingImageTable>`, `CValidData<CLoadingImageTable>` (source) · vftable `0x142e2bef8` (base subobject) · source `src/ms2/client/ms2/loadingimagetable.h:51` · status partial

RTTI `CLoadingImageTable` · TD `0x143a75d88` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // loadingimagetable.h - CLoadingImageTable (RTTI .?AVCLoadingImageTable@@, 0xa8 bytes) and its rows

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CLoadingImageTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CLoadingImageTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ac2b28 |
| +0x10 | `ATL::CAtlArray<ImagePtr>` | `m_images` | rows valid for every map |
| +0x30 | `ATL::CRBMultiMap<unsigned,`<br>`ImagePtr>` | `m_mapImages` | rows by map code |
| +0x60 | `ATL::CAtlMap<int,`<br>`MoviePtr>` | `m_movies` | by map code |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLoadingImageTable` | `0x140d444e0` | `virtual`<br>`~CLoadingImageTable()` |

### Vftable `0x142e2bef8` · subobject +0x0 · 1 slots

COL `0x14326f7c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d47760` | `CLoadingImageTable::~CLoadingImageTable` | yes |

### Vftable `0x142e2bf08` · subobject +0x8 · 1 slots

COL `0x14326f918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d47690` | `CLoadingImageTable::~CLoadingImageTable` | yes |

Vftable symbol(s): `??_7CLoadingImageTable@@6B?$TSingleton@VCLoadingImageTable@@@@@`, `??_7CLoadingImageTable@@6B?$CValidData@VCLoadingImageTable@@@@@`

*Nested types:* `Unk_MapRange`, `LoadingImage`, `LoadingMovie`

## CLocalTargetCameraMode

**class** · size 0x1f8 (pin) · bases `CTargetCameraMode` (source) · vftable `0x142e2c200` · source `src/ms2/client/ms2/localtargetcameramode.h:38` · status full

RTTI `CLocalTargetCameraMode` · TD `0x143a6c7e0` · 1 RTTI vftables, 40 slots · 40 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CTargetCameraMode` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x108 | `Unk_CameraSetup` | `m_108` | the wanted setup |
| +0x178 | `int` | `m_178` | blending |
| +0x17c | `int` | `m_17c` | follow-type setup |
| - | `int` | `m_180` |  |
| +0x184 | `int` | `m_184` | aborting |
| +0x188 | `float` | `m_188` | blend time |
| +0x18c | `float` | `m_18c` |  |
| +0x190 | `float` | `m_190` |  |
| +0x194 | `Vector3` | `m_194` |  |
| +0x1a0 | `Vector3` | `m_1a0` |  |
| +0x1ac | `Vector3` | `m_1ac` |  |
| - | `float` | `m_1b8` |  |
| - | `float` | `m_1bc` |  |
| - | `float` | `m_1c0` |  |
| +0x1c4 | `Unk_CameraSetting` | `m_1c4` | the previous setting |
| +0x1ec | `int` | `m_1ec` | previous mode id |
| - | `int` | `m_1f0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLocalTargetCameraMode` | `0x140d4e2b0` | `virtual`<br>`~CLocalTargetCameraMode(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`int n)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(`<br>`)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`double fTime)` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10(`<br>`)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37(`<br>`)` |

### Vftable `0x142e2c200` · subobject +0x0 · 40 slots

COL `0x14326fd08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d4fc40` | `CLocalTargetCameraMode::`<br>`~CLocalTargetCameraMode` | yes |
| 1 | `0x140d4fc80` | `CLocalTargetCameraMode::vfunc_1` | - |
| 2 | `0x140a4e620` | `CLocalTargetCameraMode::vfunc_2` | - |
| 3 | `0x14183bcd0` | `CTargetCameraMode::vfunc_3` | yes |
| 4 | `0x14183bd60` | `CTargetCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x140d4e2e0` | `CLocalTargetCameraMode::vfunc_6` | yes |
| 7 | `0x140d4e320` | `CLocalTargetCameraMode::vfunc_7` | yes |
| 8 | `0x140d4e390` | `CLocalTargetCameraMode::vfunc_8` | yes |
| 9 | `0x14183b270` | `CTargetCameraMode::vfunc_9` | yes |
| 10 | `0x140d4f520` | `CLocalTargetCameraMode::vfunc_10` | yes |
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
| 24 | `0x140d4f570` | `CLocalTargetCameraMode::vfunc_24` | yes |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x14183bc30` | `CTargetCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x14183d970` | `CTargetCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x140d4f9f0` | `CLocalTargetCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x140d4f630` | `CLocalTargetCameraMode::vfunc_37` | yes |
| 38 | `0x140d4f9d0` | `CLocalTargetCameraMode::vfunc_38` | - |
| 39 | `0x14183da00` | `CTargetCameraMode::vfunc_39` | yes |

Vftable symbol(s): `??_7CLocalTargetCameraMode@@6B@`

## CLockCameraMode

**class** · size 0x78 (pin) · bases `CCameraMode` (source) · vftable `0x142f14da8` · source `src/ms2/client/ms2/lockcameramode.h:9` · status full

RTTI `CLockCameraMode` · TD `0x143a8af60` · 1 RTTI vftables, 37 slots · 37 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLockCameraMode` | `0x14144fdb0` | `virtual ~CLockCameraMode(`<br>`)` |
| 8 | own | `vfunc_8` | `0x14144fde0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x14144fe00` | `virtual void vfunc_9()` |
| 22 | own | `vfunc_22` | `0x14144fe20` | `virtual float vfunc_22()` |

### Vftable `0x142f14da8` · subobject +0x0 · 37 slots

COL `0x14329ab18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144fe30` | `CLockCameraMode::~CLockCameraMode` | yes |
| 1 | `0x14144fe70` | `CLockCameraMode::vfunc_1` | - |
| 2 | `0x14144fe80` | `CLockCameraMode::vfunc_2` | - |
| 3 | `0x140afd570` | `CCameraMode::vfunc_3` | yes |
| 4 | `0x140afd5d0` | `CCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x140afd670` | `CCameraMode::vfunc_6` | yes |
| 7 | `0x140afd740` | `CCameraMode::vfunc_7` | yes |
| 8 | `0x14144fde0` | `CLockCameraMode::vfunc_8` | yes |
| 9 | `0x14144fe00` | `CLockCameraMode::vfunc_9` | yes |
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
| 22 | `0x14144fe20` | `CLockCameraMode::vfunc_22` | yes |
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

Vftable symbol(s): `??_7CLockCameraMode@@6B@`

## CLogDialog

**class** · size 0x4e0 (pin) · bases `CToolBaseDialog`, `CPtred` (source) · vftable `0x142f15ed8` (base subobject) · source `src/ms2/client/ms2/logdialog.h:41` · status partial

RTTI `name` · TD `0x143a8b0d8` · 2 RTTI vftables, 102 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // logdialog.h - CLogDialog (RTTI name, 0x4e0 bytes, CObject::operator new in ClientLogManager::ToggleDialog) and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CToolBaseDialog` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CDialog` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CPtred` | 312 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x150 | `int` | `m_nCategory` | the category filter (0<br>all) |
| +0x158 | `CColorListCtrl` | `m_list` | control 0x4b5 (virtual<br>list) |
| +0x2a0 | `CComboBox` | `m_comboCategory` | control 0x4b6 |
| +0x388 | `CEdit` | `m_editCommand` | control 0x4e1 |
| +0x470 | `std::map<Unk_LogLevel,`<br>`bool>` | `m_levels` | the shown levels (checks<br>0x4b8..0x4bb) |
| +0x480 | `std::vector<int>` | `m_categories` | the combo entries |
| +0x498 | `CStringA` | `m_strFilter` | the text filter (edit<br>0x4e2) |
| +0x4a0 | `std::deque<`<br>`LogDialogCtxPtr>` | `m_all` | every line (at most<br>1001) |
| +0x4c8 | `std::vector<`<br>`LogDialogCtxPtr>` | `m_shown` | the rows after filtering |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CLogDialog` | `0x141450130` | `virtual ~CLogDialog()` |
| 66 | own | `DoDataExchange` | `0x1414503c0` | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |
| 69 | own | `PreTranslateMessage` | `0x1414507c0` | `virtual BOOL`<br>`PreTranslateMessage(`<br>`MSG* pMsg)` |
| 96 | own | `OnInitDialog` | `0x141450440` | `virtual BOOL`<br>`OnInitDialog()` |

### Vftable `0x142f15ed8` · subobject +0x0 · 101 slots

COL `0x14329ad40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144fec0` | `CLogDialog::GetRuntimeClass` | - |
| 1 | `0x141457b90` | `CLogDialog::~CLogDialog` | yes |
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
| 12 | `0x141450880` | `CLogDialog::GetMessageMap` | - |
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
| 66 | `0x1414503c0` | `CLogDialog::DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x1414507c0` | `CLogDialog::PreTranslateMessage` | yes |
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
| 96 | `0x141450440` | `CLogDialog::OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

### Vftable `0x142f16208` · subobject +0x138 · 1 slots

COL `0x14329ae10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414579fc` | `CLogDialog::~CLogDialog` | yes |

Vftable symbol(s): `??_7CLogDialog@@6BCToolBaseDialog@@@`, `??_7CLogDialog@@6BCPtred@@@`

## CloneCube

**class** · size 0x1a0 (pin) · bases `GameObject` (source) · vftable `0x142ea7408` (base subobject) · source `src/ms2/client/ms2/clonecube.h:35` · status partial

RTTI `CloneCube` · TD `0x143a69fa8` · 2 RTTI vftables, 68 slots · flags: vtable-base-only, rtti-vftables

> // clonecube.h - CloneCube (efd RTTI "CloneCube", class id 0x06200060): a GameObject that shows one item model

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `UIModelView*` | `m_pModelView` | raw (no reference held) |
| +0x148 | `bool` | `m_bDirty` | model must be handed to<br>the view (vfunc_53) |
| +0x149 | `bool` | `m_bVisible` | gates vfunc_55/56 |
| +0x150 | `IAvatarObjectEventListener*` | `m_pListener` |  |
| +0x158 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0x168 | `MS2Ptr<CItemData>` | `m_spItemData` |  |
| +0x178 | `CString` | `m_strModel` | ctor argument |
| +0x180 | `CString` | `m_strModelFormat` | "urn:gamebryo-scenegraph:%s" |
| +0x188 | `bool` | `m_bReloading` | set while a changed<br>model reloads |
| +0x190 | `MS2Ptr<`<br>`CItemUgcMeshContainer>` | `m_spUgcMesh` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CloneCube` | `0x141084ad0` | `virtual ~CloneCube()` |
| 9 | own | `vfunc_9` | `0x1410858d0` | `virtual void vfunc_9(void* p)` |
| 10 | own | `vfunc_10` | `0x141085910` | `virtual int vfunc_10()` |
| 12 | own | `vfunc_12` | `0x141085990` | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | `0x1410859e0` | `virtual void vfunc_13(void* a,`<br>`efd::Category cat)` |
| 49 | own | `vfunc_49` | `0x141085c70` | `virtual void vfunc_49()` |
| 53 | own | `vfunc_53` | `0x141085c80` | `virtual void vfunc_53(float f)` |
| 55 | own | `vfunc_55` | `0x141085d10` | `virtual bool vfunc_55(float a,`<br>`float b)` |
| 56 | own | `vfunc_56` | `0x141085cd0` | `virtual bool vfunc_56(float f)` |
| 57 | own | `vfunc_57` | `0x141084be0` | `virtual bool vfunc_57()` |
| 58 | own | `vfunc_58` | `0x141084d80` | `virtual bool vfunc_58(MS2Ptr<`<br>`CItemData> spData, MS2Ptr<`<br>`CItem> spItem)` |
| 59 | own | `vfunc_59` | `0x141085d60` | `virtual void vfunc_59(MS2Ptr<`<br>`CItem> spItem)` |
| 60 | own | `vfunc_60` | `0x141085d90` | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | `0x141085e50` | `virtual bool vfunc_61(MS2Ptr<`<br>`CItemData> spData, MS2Ptr<`<br>`CItem> spItem)` |

### Vftable `0x142ea7408` · subobject +0x0 · 62 slots

COL `0x1432877b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1410867b0` | `CloneCube::TypeCast` | - |
| 5 | `0x141086760` | `CloneCube::TypeCast` | - |
| 6 | `0x1410866c0` | `CloneCube::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1410864c0` | `CloneCube::~CloneCube` | yes |
| 9 | `0x1410858d0` | `CloneCube::vfunc_9` | yes |
| 10 | `0x141085910` | `CloneCube::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x141085990` | `CloneCube::vfunc_12` | yes |
| 13 | `0x1410859e0` | `CloneCube::vfunc_13` | yes |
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
| 49 | `0x141085c70` | `CloneCube::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x141085c80` | `CloneCube::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x141085d10` | `CloneCube::vfunc_55` | yes |
| 56 | `0x141085cd0` | `CloneCube::vfunc_56` | yes |
| 57 | `0x141084be0` | `CloneCube::vfunc_57` | yes |
| 58 | `0x141084d80` | `CloneCube::vfunc_58` | yes |
| 59 | `0x141085d60` | `CloneCube::vfunc_59` | yes |
| 60 | `0x141085d90` | `CloneCube::vfunc_60` | yes |
| 61 | `0x141085e50` | `CloneCube::vfunc_61` | yes |

### Vftable `0x142ea7600` · subobject +0x8 · 6 slots

COL `0x1432877d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141086434` | `CloneCube::~CloneCube` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14123d620` | `GameObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CloneCube@@6BIBase@efd@@@`, `??_7CloneCube@@6BCallbackObject@NiActorManager@@@`

## ClonePC

**class** · size 0x1340 (pin) · bases `PC` (source) · vftable `0x142ea7b80` (base subobject) · source `src/ms2/client/ms2/clonepc.h:38` · status partial

RTTI `ClonePC` · TD `0x143a6a048` · 2 RTTI vftables, 159 slots · flags: vtable-base-only, rtti-vftables

> // clonepc.h - ClonePC (RTTI "ClonePC"): a PC that mirrors another PC's look for a UI model view (the "Mannequin").

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PC` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `PCBase` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x12e0 | `PC*` | `m_pSourcePC` | ctor argument |
| +0x12e8 | `int` | `m_nSourceId` | m_pSourcePC->FUN_14123c580() |
| +0x12f0 | `efd::SmartPointer<`<br>`UIModelView>` | `m_spModelView` |  |
| +0x12f8 | `bool` | `m_b12f8` | = 0 |
| +0x12f9 | `bool` | `m_b12f9` | = 0 |
| +0x12fa | `bool` | `m_b12fa` | = 0 (gates vfunc_55/56) |
| +0x12fb | `bool` | `m_b12fb` | = 1 |
| +0x12fc | `int` | `m_unk_12fc` | = 1 |
| +0x1300 | `efd::list<NiAVObject*>` | `m_kList1300` | (ctor 0x141043710, dtor<br>0x141043950) |
| +0x1318 | `Unk_CloneTimer` | `m_unk_1318` | 8-byte timer value (ctor<br>0x140517b00 zeroes it) |
| +0x1320 | `std::vector<MS2Ptr<`<br>`AdditionalCli> >` | `m_kClis` | (ctor 0x14108b300, dtor<br>0x14108b4c0) |
| +0x1338 | `bool` | `m_b1338` | = 0 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ClonePC` | `0x141086ae0` | `virtual ~ClonePC()` |
| 9 | own | `vfunc_9` | `0x141086b70` | `virtual void vfunc_9(void* p)` |
| 12 | own | `vfunc_12` | `0x1410875f0` | `virtual void vfunc_12()` |
| 14 | own | `vfunc_14` | `0x1410876b0` | `virtual void vfunc_14()` |
| 26 | own | `vfunc_26` | `0x141086e60` | `virtual Unk_GoAttachment*`<br>`vfunc_26()` |
| 49 | own | `vfunc_49` | `0x141086cb0` | `virtual void vfunc_49()` |
| 55 | own | `vfunc_55` | `0x141087cd0` | `virtual bool vfunc_55(float a,`<br>`float b)` |
| 56 | own | `vfunc_56` | `0x141087c90` | `virtual bool vfunc_56(float f)` |
| 68 | own | `vfunc_68` | `0x141086ea0` | `virtual bool vfunc_68(void* a,`<br>`double t, int b, unsigned c, int`<br>`d)` |
| 80 | own | `vfunc_80` | `0x141086ce0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a58> vfunc_80()` |
| 82 | own | `vfunc_82` | `0x141086d20` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a78> vfunc_82()` |
| 83 | own | `vfunc_83` | `0x141086d60` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a88> vfunc_83()` |
| 85 | own | `vfunc_85` | `0x141086da0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_aa8> vfunc_85()` |
| 86 | own | `vfunc_86` | `0x141086de0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_ab8> vfunc_86()` |
| 87 | own | `vfunc_87` | `0x141086e20` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_ac8> vfunc_87()` |
| 88 | own | `vfunc_88` | `0x141086e70` | `virtual UISwfEntity* vfunc_88()` |
| 93 | own | `vfunc_93` | `0x141087290` | `virtual void vfunc_93(bool b)` |
| 133 | own | `vfunc_133` | `0x141086e80` | `virtual int vfunc_133(CItem*`<br>`pItem, bool b)` |
| 139 | own | `vfunc_139` | `0x141086c30` | `virtual void vfunc_139()` |
| 143 | own | `vfunc_143` | `0x141086cc0` | `virtual void vfunc_143()` |
| 145 | own | `vfunc_145` | `0x1410872a0` | `virtual int vfunc_145()` |
| 147 | own | `vfunc_147` | `0x141086bc0` | `virtual void vfunc_147(`<br>`UIModelView* pView)` |
| 148 | own | `vfunc_148` | `0x141086c00` | `virtual UIModelView* vfunc_148(`<br>`)` |
| 149 | own | `vfunc_149` | `0x141086ec0` | `virtual void vfunc_149()` |
| 150 | own | `vfunc_150` | `0x141087280` | `virtual int vfunc_150()` |
| 151 | own | `vfunc_151` | `0x141087d20` | `virtual void vfunc_151()` |
| 152 | own | `vfunc_152` | `0x1410884f0` | `virtual void vfunc_152(ATL::`<br>`CAtlList<MS2Ptr<CEquipItem> >`<br>`* pList, Unk_PCEquipSet* pEquip)` |

### Vftable `0x142ea7b80` · subobject +0x0 · 153 slots

COL `0x143287800` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x14108c2b0` | `ClonePC::TypeCast` | - |
| 5 | `0x14108c260` | `ClonePC::TypeCast` | - |
| 6 | `0x14108be60` | `ClonePC::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14108bbf0` | `ClonePC::~ClonePC` | yes |
| 9 | `0x141086b70` | `ClonePC::vfunc_9` | yes |
| 10 | `0x141651370` | `PC::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x1410875f0` | `ClonePC::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x1410876b0` | `ClonePC::vfunc_14` | yes |
| 15 | `0x141651d00` | `PC::vfunc_15` | yes |
| 16 | `0x141651d40` | `PC::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14165c320` | `PC::vfunc_23` | yes |
| 24 | `0x1409f7f40` | `ClonePC::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x141086e60` | `ClonePC::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x141652030` | `PC::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x141652080` | `PC::vfunc_33` | yes |
| 34 | `0x1416529f0` | `PC::vfunc_34` | yes |
| 35 | `0x141652e20` | `PC::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14165d8d0` | `PC::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14165dad0` | `PC::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14165dd80` | `PC::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x141086cb0` | `ClonePC::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x141651d80` | `PC::vfunc_52` | yes |
| 53 | `0x141660240` | `PC::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x141087cd0` | `ClonePC::vfunc_55` | yes |
| 56 | `0x141087c90` | `ClonePC::vfunc_56` | yes |
| 57 | `0x141653ce0` | `PC::vfunc_57` | yes |
| 58 | `0x14166c7e0` | `PCBase::vfunc_58` | yes |
| 59 | `0x1416537d0` | `PC::vfunc_59` | yes |
| 60 | `0x141658a30` | `PC::vfunc_60` | yes |
| 61 | `0x141658b80` | `PC::vfunc_61` | yes |
| 62 | `0x141658c40` | `PC::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x141654840` | `PC::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x1416544f0` | `PC::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x141086ea0` | `ClonePC::vfunc_68` | yes |
| 69 | `0x14165f480` | `PC::vfunc_69` | yes |
| 70 | `0x14166fa00` | `PCBase::vfunc_70` | yes |
| 71 | `0x14165ff00` | `PC::vfunc_71` | yes |
| 72 | `0x14165ff80` | `PC::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x141656af0` | `PC::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x141656c70` | `PC::vfunc_77` | yes |
| 78 | `0x1416578f0` | `PC::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x141086ce0` | `ClonePC::vfunc_80` | yes |
| 81 | `0x141656f80` | `PC::vfunc_81` | yes |
| 82 | `0x141086d20` | `ClonePC::vfunc_82` | yes |
| 83 | `0x141086d60` | `ClonePC::vfunc_83` | yes |
| 84 | `0x1416572b0` | `PC::vfunc_84` | yes |
| 85 | `0x141086da0` | `ClonePC::vfunc_85` | yes |
| 86 | `0x141086de0` | `ClonePC::vfunc_86` | yes |
| 87 | `0x141086e20` | `ClonePC::vfunc_87` | yes |
| 88 | `0x141086e70` | `ClonePC::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141657910` | `PC::vfunc_90` | yes |
| 91 | `0x141657c40` | `PC::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141087290` | `ClonePC::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x14165e4a0` | `PC::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141654850` | `PC::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141673890` | `PCBase::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1416739c0` | `PCBase::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x14165f720` | `PC::vfunc_107` | yes |
| 108 | `0x141674bf0` | `PCBase::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141674c50` | `PCBase::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x14165fec0` | `PC::vfunc_113` | yes |
| 114 | `0x14165c4e0` | `PC::vfunc_114` | yes |
| 115 | `0x14165e500` | `PC::vfunc_115` | yes |
| 116 | `0x14165ebe0` | `PC::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x141655a30` | `PC::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x1416561e0` | `PC::vfunc_120` | yes |
| 121 | `0x1416562d0` | `PC::vfunc_121` | yes |
| 122 | `0x14165f5d0` | `PC::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x141653840` | `PC::vfunc_124` | yes |
| 125 | `0x141654900` | `PC::vfunc_125` | yes |
| 126 | `0x141655230` | `PC::vfunc_126` | yes |
| 127 | `0x1416563c0` | `PC::vfunc_127` | yes |
| 128 | `0x1416564a0` | `PC::vfunc_128` | yes |
| 129 | `0x141656ba0` | `PC::vfunc_129` | yes |
| 130 | `0x141656c00` | `PC::vfunc_130` | yes |
| 131 | `0x141657820` | `PC::vfunc_131` | yes |
| 132 | `0x141657e20` | `PC::vfunc_132` | yes |
| 133 | `0x141086e80` | `ClonePC::vfunc_133` | yes |
| 134 | `0x141658cd0` | `PC::vfunc_134` | yes |
| 135 | `0x141659450` | `PC::vfunc_135` | yes |
| 136 | `0x14165c240` | `PC::vfunc_136` | yes |
| 137 | `0x14165d6d0` | `PC::vfunc_137` | yes |
| 138 | `0x14165f050` | `PC::vfunc_138` | yes |
| 139 | `0x141086c30` | `ClonePC::vfunc_139` | yes |
| 140 | `0x1416600c0` | `PC::vfunc_140` | yes |
| 141 | `0x141660100` | `PC::vfunc_141` | yes |
| 142 | `0x141660740` | `PC::vfunc_142` | yes |
| 143 | `0x141086cc0` | `ClonePC::vfunc_143` | yes |
| 144 | `0x141660f80` | `PC::vfunc_144` | yes |
| 145 | `0x1410872a0` | `ClonePC::vfunc_145` | yes |
| 146 | `0x141662e50` | `PC::vfunc_146` | yes |
| 147 | `0x141086bc0` | `ClonePC::vfunc_147` | yes |
| 148 | `0x141086c00` | `ClonePC::vfunc_148` | yes |
| 149 | `0x141086ec0` | `ClonePC::vfunc_149` | yes |
| 150 | `0x141087280` | `ClonePC::vfunc_150` | yes |
| 151 | `0x141087d20` | `ClonePC::vfunc_151` | yes |
| 152 | `0x1410884f0` | `ClonePC::vfunc_152` | yes |

### Vftable `0x142ea8050` · subobject +0x8 · 6 slots

COL `0x143287828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14108bb58` | `ClonePC::~ClonePC` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7ClonePC@@6BIBase@efd@@@`, `??_7ClonePC@@6BCallbackObject@NiActorManager@@@`

## ClosestHitReport

**class** · size 0x58 (pin) · bases `NxUserRaycastReport` (source) · vftable `0x142f4d558` · source `src/ms2/client/ms2/physxhelper.h:45` · status partial

RTTI `ClosestHitReport` · TD `0x143a92958` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxUserRaycastReport` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `NxActor*` | `m_pIgnoreA` |  |
| +0x10 | `NxActor*` | `m_pIgnoreB` |  |
| +0x18 | `NxRaycastHit` | `m_hit` | (distance at +0x40, -1 while empty) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `onHit` | `0x14168b3a0` | `virtual bool onHit(const`<br>`NxRaycastHit& hit)` |

### Vftable `0x142f4d558` · subobject +0x0 · 2 slots

COL `0x1432ae4a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14168b3a0` | `ClosestHitReport::onHit` | yes |
| 1 | `0x14168b070` | `ClosestHitReport::~ClosestHitReport` | - |

Vftable symbol(s): `??_7ClosestHitReport@@6B@`

## CMagic

**class** · size 0x548 (pin) · bases `CPtred` (source) · vftable `0x142f16dc8` · source `src/ms2/client/ms2/magicdata.h:135` · status partial

RTTI `CMagic` · TD `0x143a8b188` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nState` |  |
| +0x1c | `unsigned` | `m_nStateTick` |  |
| +0x20 | `Unk_MagicTagPtr` | `m_spSkill` |  |
| +0x30 | `Unk_MagicTagPtr` | `m_spCaster` |  |
| +0x40 | `Vector3` | `m_ptStart` |  |
| +0x4c | `Vector3` | `m_ptTarget` |  |
| +0x58 | `Vector3` | `m_ptCurrent` |  |
| +0x64 | `Vector3` | `m_ptDirection` |  |
| +0x70 | `Vector3` | `m_ptLast` |  |
| +0x7c | `Vector3` | `m_ptPredicted` |  |
| +0x88 | `Unk_NiMatrix3` | `m_matRotation` |  |
| +0xac | `Vector3` | `m_ptAc` |  |
| +0xb8 | `Vector3` | `m_ptB8` |  |
| +0xc4 | `float` | `m_fTotalTime` |  |
| +0xc8 | `float` | `m_fRemainTime` |  |
| +0xcc | `unsigned` | `m_nLastTick` |  |
| +0xd0 | `int` | `m_nD0` |  |
| +0xd8 | `efd::SmartPointer<class`<br>`NiNode>` | `m_spScene` | "Scene Root" |
| +0xe0 | `unsigned` | `m_nEffectId` |  |
| +0xe4 | `unsigned` | `m_nEffectId2` |  |
| +0xe8 | `CMagicData` | `m_data` | working copy of the move |
| +0x1a8 | `ATL::CAtlArray<`<br>`Unk_MagicNodeLink*>` | `m_arr1A8` |  |
| - | `int` | `m_n1C8` |  |
| - | `int` | `m_n1CC` |  |
| - | `int` | `m_n1D0` |  |
| +0x1d8 | `ATL::CAtlMap<unsigned`<br>`int, float>` | `m_map1D8` | id -> id hash map |
| +0x220 | `ATL::CAtlMap<unsigned`<br>`int, float>` | `m_map220` |  |
| - | `int` | `m_n268` |  |
| - | `int` | `m_n26C` |  |
| +0x270 | `Unk_MagicValPtr` | `m_spVal` |  |
| - | `int` | `m_n280` |  |
| - | `int` | `m_n284` |  |
| +0x288 | `ATL::CAtlArray<`<br>`Unk_MagicTargetRef*>` | `m_arr288` |  |
| +0x2a8 | `Unk_MagicSlot` | `m_slots[16]` |  |
| - | `int` | `m_n528` |  |
| - | `int` | `m_n52C` |  |
| - | `int` | `m_n530` |  |
| - | `int` | `m_n534` |  |
| - | `int` | `m_n538` |  |
| - | `int` | `m_n53C` |  |
| +0x540 | `__int64` | `m_nCollision` | handle of the debug<br>collision shape |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMagic` | `0x14145d390` | `virtual ~CMagic()` |

### Vftable `0x142f16dc8` · subobject +0x0 · 1 slots

COL `0x14329b0a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141469470` | `CMagic::~CMagic` | yes |

Vftable symbol(s): `??_7CMagic@@6B@`

## CMagicData

**class** · size 0xc0 (pin) · bases `CPtred` (source) · vftable `0x142f16db8` · source `src/ms2/client/ms2/magicdata.h:22` · status partial

RTTI `base` · TD `0x143a8b160` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <move> element of magicPath.xml (0xc0 bytes, RTTI base CPtred).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Vector3` | `m_ptFireOffset` | fireOffsetPosition |
| +0x24 | `Vector3` | `m_ptFireFixed` | fireFixedPosition |
| +0x30 | `CString` | `m_strFireNode` | fireNode |
| +0x38 | `int` | `m_nRotation` | rotation |
| +0x3c | `float` | `m_fLifeTime` | lifeTime |
| +0x40 | `float` | `m_fDelayTime` | delayTime |
| +0x44 | `float` | `m_fSpawnTime` | spawnTime |
| +0x48 | `Vector3` | `m_ptDirection` | direction |
| +0x54 | `float` | `m_fDirRotZ` | dirRotZDegree |
| +0x58 | `float` | `m_fVelocity` | vel |
| +0x5c | `float` | `m_fDistance` | distance |
| +0x60 | `float` | `m_fSpeed` | distance / vel |
| +0x64 | `float` | `m_fNonTargetMoveDistance` | nonTargetMoveDistance |
| +0x68 | `float` | `m_fTraceTargetDuration` | traceTargetDuration |
| +0x6c | `float` | `m_fDestroyTime` | destroyTime |
| +0x70 | `Vector3` | `m_ptControl[2]` | controlValue0 /<br>controlValue1 |
| +0x88 | `float` | `m_fControlRate` | controlRate |
| +0x8c | `Vector3` | `m_ptControlEnd` | controlEndOffsetValue |
| +0x98 | `int` | `m_nCatmullRom` | catmullrom |
| +0x9c | `unsigned` | `m_nMoveEndHoldDuration` | moveEndHoldDuration |
| +0xa0 | `int` | `m_nExplosionByDestroy` | explosionByDestroy |
| +0xa4 | `unsigned` | `m_nPiercingAttackInterval` | piercingAttackInterval |
| +0xa8 | `unsigned char` | `m_nPiercingAttackMaxTargetCount` | piercingAttackMaxTargetCount |
| +0xac | `int` | `m_nLookAtType` | lookAtType |
| +0xb0 | `int` | `m_nIgnoreCancelAtSpawnTime` | ignoreCancelAtSpawnTime |
| +0xb4 | `int` | `m_nIgnorePhysxTestInitPosition` | ignorePhysxTestInitPosition |
| +0xb8 | `int` | `m_nTraceTargetOffsetPos` | traceTargetOffsetPos |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMagicData` | `0x141468d80` | `virtual ~CMagicData() =`<br>`default` |

### Vftable `0x142f16db8` · subobject +0x0 · 1 slots

COL `0x14329b028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414694b0` | `CMagicData::~CMagicData` | yes |

Vftable symbol(s): `??_7CMagicData@@6B@`

## CMagicModel

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142f16dd8` · source `src/ms2/client/ms2/magicdata.h:230` · status partial

RTTI `CMagicModel` · TD `0x143a8b1a8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_SocketPtr<CMagic>` | `m_spMagic` |  |
| +0x28 | `Unk_MagicTagPtr` | `m_spA` |  |
| +0x38 | `Unk_MagicTagPtr` | `m_spB` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMagicModel` | `0x141468db0` | `virtual ~CMagicModel() =`<br>`default` |

### Vftable `0x142f16dd8` · subobject +0x0 · 1 slots

COL `0x14329b128` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414694f0` | `CMagicModel::~CMagicModel` | yes |

Vftable symbol(s): `??_7CMagicModel@@6B@`

## CMagicService

**class** · size 0xa0 (scan) · bases `efd::ISystemService`, `TSingleton<CMagicService>` (source) · vftable `0x142f17128` (base subobject) · source `src/ms2/client/ms2/magicdata.h:314` · status partial

RTTI `CMagicService` · TD `0x143a8b280` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`CMagicService>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ATL::CRBMap<unsigned`<br>`long long, Unk_SocketPtr<`<br>`Unk_MagicTag> >` | `m_mapCasts` | cast id -> cast record |
| +0x58 | `ATL::CAtlMap<unsigned`<br>`long long,`<br>`Unk_MagicModelMapPtr>` | `m_mapModels` | caster id -> (cast id -><br>model) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMagicService` | `0x14146b3b0` | `virtual ~CMagicService()` |
| 1 | own | `GetDisplayName` | `0x14146b420` | `virtual const char*`<br>`GetDisplayName() const` |
| 2 | own | `OnPreInit` | `0x14146cee0` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `OnInit` | `0x14146cf00` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 4 | own | `OnTick` | `0x14146cf20` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 5 | own | `OnShutdown` | `0x14146d0b0` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142f17128` · subobject +0x0 · 16 slots

COL `0x14329b2a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14146df70` | `CMagicService::DeleteThis` | - |
| 1 | `0x14146eb00` | `CMagicService::IncRefCount` | - |
| 2 | `0x14146df30` | `CMagicService::DecRefCount` | - |
| 3 | `0x14146e9a0` | `CMagicService::GetRefCount` | - |
| 4 | `0x141472100` | `CMagicService::TypeCast` | - |
| 5 | `0x1414720b0` | `CMagicService::TypeCast` | - |
| 6 | `0x14146e650` | `CMagicService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14146dca0` | `CMagicService::~CMagicService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x14146cee0` | `CMagicService::OnPreInit` | yes |
| 12 | `0x14146cf00` | `CMagicService::OnInit` | yes |
| 13 | `0x14146cf20` | `CMagicService::OnTick` | yes |
| 14 | `0x14146d0b0` | `CMagicService::OnShutdown` | yes |
| 15 | `0x14146b420` | `CMagicService::GetDisplayName` | yes |

### Vftable `0x142f171b0` · subobject +0x18 · 1 slots

COL `0x14329b3b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14146dc10` | `CMagicService::~CMagicService` | yes |

Vftable symbol(s): `??_7CMagicService@@6BISystemService@efd@@@`, `??_7CMagicService@@6B?$TSingleton@VCMagicService@@@@@`

## CMakeupController

**class** · size 0xe0 (pin) · bases `CItemCustomizeController` (source) · vftable `0x142f17e38` · source `src/ms2/client/ms2/makeupcontroller.h:15` · status partial

RTTI `CMakeupController` · TD `0x143a8b6a8` · 1 RTTI vftables, 45 slots · flags: rtti-vftables

> // makeupcontroller.h - CMakeupController (RTTI .?AVCMakeupController@@, 0xe0 bytes): the customize controller of the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CItemCustomizeController` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb8 | `float` | `m_fWheelStep` | wheel step (client<br>config +0x2de8) |
| +0xbc | `float` | `m_fDragScale` | degrees per pixel of<br>the drag (config<br>+0x2e40) |
| +0xc0 | `float` | `m_fDragStartX` | cursor x at the start<br>of drag mode 2 |
| +0xc4 | `float` | `m_fDragStartAngle` | angle (degrees) at the<br>start of drag mode 2 |
| +0xc8 | `Unk_PickMeshPtr` | `m_spFaceMesh` | the "FA_Skin" face mesh |
| +0xd0 | `NiPointer<`<br>`CScaleModifier>` | `m_spScale` |  |
| +0xd8 | `int` | `m_nPresetIndex` | 1 = none |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMakeupController` | `0x1414763d0` | `virtual`<br>`~CMakeupController()` |
| 3 | own | `vfunc_3` | `0x141476430` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1414765f0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141476650` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x141476680` | `virtual void vfunc_6()` |
| 9 | own | `vfunc_9` | `0x141476c40` | `virtual void vfunc_9(`<br>`int nIndex)` |
| 10 | own | `vfunc_10` | `0x141476bf0` | `virtual void vfunc_10(`<br>`float fDegrees)` |
| 13 | own | `vfunc_13` | `0x141476b60` | `virtual void vfunc_13(`<br>`MS2Ptr<CEquipItem>`<br>`spOld)` |
| 14 | own | `vfunc_14` | `0x141476870` | `virtual void vfunc_14(`<br>`float fValue)` |
| 16 | own | `vfunc_16` | `0x1414768d0` | `virtual void vfunc_16(`<br>`)` |
| 17 | own | `vfunc_17` | `0x141476850` | `virtual int vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1414766b0` | `virtual float vfunc_18(`<br>`)` |
| 19 | own | `vfunc_19` | `0x141476790` | `virtual float vfunc_19(`<br>`)` |
| 20 | own | `vfunc_20` | `0x1414767c0` | `virtual float vfunc_20(`<br>`)` |
| 23 | own | `vfunc_23` | `0x141476740` | `virtual const`<br>`Unk_CustomizeRange*`<br>`vfunc_23()` |
| 25 | own | `vfunc_25` | `0x1414767f0` | `virtual void vfunc_25(`<br>`float* pfMin, float*`<br>`pfMax)` |
| 28 | own | `vfunc_28` | `0x141476d50` | `virtual void vfunc_28(`<br>`)` |
| 29 | own | `vfunc_29` | `0x141476d30` | `virtual int vfunc_29()` |
| 30 | own | `vfunc_30` | `0x141476e20` | `virtual void vfunc_30(`<br>`const NiPoint3& kPos)` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(`<br>`const NiPoint3& kHit,`<br>`const NiPoint3& kNormal,`<br>`const NiPoint2& kUV,`<br>`float fValue)` |
| 33 | own | `vfunc_33` | `0x141476f40` | `virtual void vfunc_33(`<br>`)` |
| 34 | own | `vfunc_34` | `0x141477590` | `virtual void vfunc_34(`<br>`const NiPoint3& kPos)` |
| 35 | own | `vfunc_35` | `0x141477640` | `virtual void vfunc_35(`<br>`)` |
| 36 | own | `vfunc_36` | `0x141477720` | `virtual void vfunc_36(`<br>`)` |
| 40 | own | `vfunc_40` | `0x141476e00` | `virtual float vfunc_40(`<br>`)` |
| 42 | own | `vfunc_42` | `0x141477080` | `virtual void vfunc_42(`<br>`float fValue,`<br>`NiFloatsExtraData*`<br>`pExtra)` |
| 43 | own | `vfunc_43` | `0x141477260` | `virtual void vfunc_43(`<br>`float fRadians,`<br>`NiFloatsExtraData*`<br>`pExtra)` |
| 44 | own | `vfunc_44` | `0x1414773d0` | `virtual void vfunc_44(`<br>`float fX, float fY,`<br>`NiFloatsExtraData*`<br>`pExtra)` |

### Vftable `0x142f17e38` · subobject +0x0 · 45 slots

COL `0x14329bb78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141477f70` | `CMakeupController::~CMakeupController` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141477ff0` | `CMakeupController::GetRTTI` | - |
| 3 | `0x141476430` | `CMakeupController::vfunc_3` | yes |
| 4 | `0x1414765f0` | `CMakeupController::vfunc_4` | yes |
| 5 | `0x141476650` | `CMakeupController::vfunc_5` | yes |
| 6 | `0x141476680` | `CMakeupController::vfunc_6` | yes |
| 7 | `0x141411340` | `CItemCustomizeController::vfunc_7` | yes |
| 8 | `0x1414113c0` | `CItemCustomizeController::vfunc_8` | yes |
| 9 | `0x141476c40` | `CMakeupController::vfunc_9` | yes |
| 10 | `0x141476bf0` | `CMakeupController::vfunc_10` | yes |
| 11 | `0x141411450` | `CItemCustomizeController::vfunc_11` | yes |
| 12 | `0x1414114c0` | `CItemCustomizeController::vfunc_12` | yes |
| 13 | `0x141476b60` | `CMakeupController::vfunc_13` | yes |
| 14 | `0x141476870` | `CMakeupController::vfunc_14` | yes |
| 15 | `0x140b02d80` | `CItemCustomizeController::vfunc_15` | - |
| 16 | `0x1414768d0` | `CMakeupController::vfunc_16` | yes |
| 17 | `0x141476850` | `CMakeupController::vfunc_17` | yes |
| 18 | `0x1414766b0` | `CMakeupController::vfunc_18` | yes |
| 19 | `0x141476790` | `CMakeupController::vfunc_19` | yes |
| 20 | `0x1414767c0` | `CMakeupController::vfunc_20` | yes |
| 21 | `0x140b02c40` | `CItemCustomizeController::vfunc_21` | - |
| 22 | `0x140b02c60` | `CItemCustomizeController::vfunc_22` | - |
| 23 | `0x141476740` | `CMakeupController::vfunc_23` | yes |
| 24 | `0x141411680` | `CItemCustomizeController::vfunc_24` | yes |
| 25 | `0x1414767f0` | `CMakeupController::vfunc_25` | yes |
| 26 | `0x140b02d10` | `CItemCustomizeController::vfunc_26` | - |
| 27 | `0x140b02c00` | `CItemCustomizeController::vfunc_27` | - |
| 28 | `0x141476d50` | `CMakeupController::vfunc_28` | yes |
| 29 | `0x141476d30` | `CMakeupController::vfunc_29` | yes |
| 30 | `0x141476e20` | `CMakeupController::vfunc_30` | yes |
| 31 | `0x141413110` | `CItemCustomizeController::vfunc_31` | - |
| 32 | `0x141476ec0` | `CMakeupController::vfunc_32` | yes |
| 33 | `0x141476f40` | `CMakeupController::vfunc_33` | yes |
| 34 | `0x141477590` | `CMakeupController::vfunc_34` | yes |
| 35 | `0x141477640` | `CMakeupController::vfunc_35` | yes |
| 36 | `0x141477720` | `CMakeupController::vfunc_36` | yes |
| 37 | `0x140b02be0` | `CItemCustomizeController::vfunc_37` | - |
| 38 | `0x141411b20` | `CItemCustomizeController::vfunc_38` | yes |
| 39 | `0x141412500` | `CItemCustomizeController::vfunc_39` | yes |
| 40 | `0x141476e00` | `CMakeupController::vfunc_40` | yes |
| 41 | `0x1414126d0` | `CItemCustomizeController::vfunc_41` | yes |
| 42 | `0x141477080` | `CMakeupController::vfunc_42` | yes |
| 43 | `0x141477260` | `CMakeupController::vfunc_43` | yes |
| 44 | `0x1414773d0` | `CMakeupController::vfunc_44` | yes |

Vftable symbol(s): `??_7CMakeupController@@6B@`

## CMapMetaManager

**class** · size 0x48 (pin) · bases `NiRefObject` (source) · vftable `0x142f181a0` · source `src/ms2/client/ms2/mapmetamanager.h:12` · status partial

RTTI `CMapMetaManager` · TD `0x143a8b6d0` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x10 | `egf::EntityID` | `m_entityID` |  |
| +0x18 | `ATL::CRBMap<efd::utf8string, egf::EntityID>` | `m_values` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMapMetaManager` | `0x141478130` | `virtual ~CMapMetaManager(`<br>`)` |
| 2 | own | `GetRTTI` | `0x141478ea0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |

### Vftable `0x142f181a0` · subobject +0x0 · 3 slots

COL `0x14329bc08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141478b80` | `CMapMetaManager::~CMapMetaManager` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141478ea0` | `CMapMetaManager::GetRTTI` | yes |

Vftable symbol(s): `??_7CMapMetaManager@@6B@`

## CMemoryDepletionDlg

**class** · size 0x180 (pin) · bases `CDialogEx` (source) · vftable `0x142e2c7d8` · source `src/ms2/client/ms2/memorydepletiondlg.h:15` · status partial

RTTI `CMemoryDepletionDlg` · TD `0x143a760a8` · 1 RTTI vftables, 101 slots · flags: rtti-vftables

> // memorydepletiondlg.h - the client's memory-depletion and error-notification dialogs. CMemoryDepletionDlg (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDialogEx` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CDialog` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_bHelpOpened` | 0 when closed, 1 once the help page was opened |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMemoryDepletionDlg` | `0x140d53520` | `virtual`<br>`~CMemoryDepletionDlg(`<br>`)` |
| 66 | own | `DoDataExchange` | `0x140d535a0` | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |

### Vftable `0x142e2c7d8` · subobject +0x0 · 101 slots

COL `0x14326ff88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d53490` | `CMemoryDepletionDlg::GetRuntimeClass` | - |
| 1 | `0x140d53950` | `CMemoryDepletionDlg::~CMemoryDepletionDlg` | yes |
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
| 12 | `0x140d53600` | `CMemoryDepletionDlg::GetMessageMap` | - |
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
| 66 | `0x140d535a0` | `CMemoryDepletionDlg::DoDataExchange` | yes |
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

Vftable symbol(s): `??_7CMemoryDepletionDlg@@6B@`

## cMemoryOutputStresm

**class** · size 0x18 (scan) · bases `iOutputStream` (source) · vftable `0x142f49590` · source `src/ms2/client/ms2/pathengine/buildfromphysx.cpp:91` · status partial

RTTI `cMemoryOutputStresm` · TD `0x143a92790` · 1 RTTI vftables, 2 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

> // (The class name is misspelt in the exe's RTTI.)

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `iOutputStream` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<unsigned char>*` | `_buffer` |  |
| - | `size_t` | `_size` |  |

### Vftable `0x142f49590` · subobject +0x0 · 2 slots

COL `0x1432adfa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416461d0` | `cMemoryOutputStresm::~cMemoryOutputStresm` | - |
| 1 | `0x141648fb0` | `cMemoryOutputStresm::put` | - |

Vftable symbol(s): `??_7cMemoryOutputStresm@@6B@`

## CMenteeSearchManager

**class** · size 0x60 (pin) · bases `TSingleton<CMenteeSearchManager>` (source) · vftable `0x142de0998` · source `src/ms2/client/ms2/menteesearch.h:65` · status partial

RTTI `CMenteeSearchManager` · TD `0x143a6e1e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMenteeSearchManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `MS2Ptr<CMenteeSearchParam>` | `m_pParam` |  |
| +0x48 | `MS2Ptr<MenteeSearch::`<br>`ResponseMenteeList>` | `m_pResponse` |  |
| +0x58 | `int` | `m_bNewResponse` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMenteeSearchManager` | `0x140b6e340` | `virtual`<br>`~CMenteeSearchManager(`<br>`)` |

### Vftable `0x142de0998` · subobject +0x0 · 1 slots

COL `0x143261d20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b6fef0` | `CMenteeSearchManager::~CMenteeSearchManager` | yes |

Vftable symbol(s): `??_7CMenteeSearchManager@@6B@`

## CMenteeSearchParam

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142de0968` · source `src/ms2/client/ms2/menteesearch.h:19` · status full

RTTI `CMenteeSearchParam` · TD `0x143a6e150` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_nCharType` | DAT_143ab2830 |
| +0x20 | `__int64` | `m_nAccountId` | DAT_143ab2820 |
| +0x28 | `__int64` | `m_nCharacterId` | DAT_143ab2828 |
| +0x30 | `int` | `m_nOption30` | (0) |
| +0x34 | `int` | `m_nOption34` | (2) |

### Vftable `0x142de0968` · subobject +0x0 · 1 slots

COL `0x143261ba0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b6ff30` | `CMenteeSearchParam::~CMenteeSearchParam` | - |

Vftable symbol(s): `??_7CMenteeSearchParam@@6B@`

## CMenteeSearchWebResult

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142de0978` · source `src/ms2/client/ms2/menteesearch.h:34` · status full

RTTI `CMenteeSearchWebResult` · TD `0x143a6e1b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nResult` | (0 = ok) |
| +0x20 | `CByteBuffer` | `m_buffer` |  |

### Vftable `0x142de0978` · subobject +0x0 · 1 slots

COL `0x143261ca0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b6ff70` | `CMenteeSearchWebResult::`<br>`~CMenteeSearchWebResult` | - |

Vftable symbol(s): `??_7CMenteeSearchWebResult@@6B@`

## CMentoringManager

**class** · size 0x78 (pin) · bases `TSingleton<CMentoringManager>` (source) · vftable `0x142de11b0` · source `src/ms2/client/ms2/mentoringmanager.h:15` · status partial

RTTI `CMentoringManager` · TD `0x143a6e2b0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // mentoringmanager.h - CMentoringManager (RTTI .?AVCMentoringManager@@, 0x78 bytes, TSingleton<CMentoringManager>), the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CMentoringManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_n8` | set by case 11 |
| +0x0c | `int` | `m_nC` | set by case 11 |
| +0x10 | `__int64` | `m_n10` | set by case 11 (a date) |
| +0x18 | `int` | `m_n18` | set by case 10 |
| +0x20 | `__int64` | `m_n20` | set by case 10 (a date) |
| +0x28 | `__int64` | `m_n28` | set by case 12 (a character id) |
| +0x30 | `__int64` | `m_n30` | set by case 12 (a character id) |
| +0x38 | `MentorArray` | `m_mentors` | the waiting mentors |
| +0x58 | `MentorArray` | `m_mentees` | the accepted mentees |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMentoringManager` | `0x140b714b0` | `virtual`<br>`~CMentoringManager()` |

### Vftable `0x142de11b0` · subobject +0x0 · 1 slots

COL `0x143261e18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b734e0` | `CMentoringManager::~CMentoringManager` | yes |

Vftable symbol(s): `??_7CMentoringManager@@6B@`

## CMeratMarketBuy

**class** · size 0x60 (pin) · bases `CPendingBuyBase` (source) · vftable `0x142e2f760` · source `src/ms2/client/ms2/cmeratmarketbuy.h:40` · status partial

RTTI `CPendingBuyBase` · TD `0x143a76130` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

> // cmeratmarketbuy.h - CPendingBuyBase (RTTI .?AVCPendingBuyBase@@, base CPtred; 0x38 bytes) and CMeratMarketBuy (base

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPendingBuyBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `MS2Ptr<`<br>`CMeratMarketPacket::`<br>`BuyPacket>` | `m_spPacket` | the request sent to the<br>server |
| +0x48 | `MS2Ptr<`<br>`ASMeratMarketBuyBillData>` | `m_spBill` | the bill row of a basket<br>purchase |
| +0x58 | `CStringW` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMeratMarketBuy` | `0x140d603c0` | `virtual ~CMeratMarketBuy(`<br>`)` |

### Vftable `0x142e2f760` · subobject +0x0 · 6 slots

COL `0x1432701c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d65fc0` | `CMeratMarketBuy::~CMeratMarketBuy` | yes |
| 1 | `0x140d60f40` | `CMeratMarketBuy::vfunc_1` | - |
| 2 | `0x140d66e40` | `CPendingBuyBase::vfunc_2` | yes |
| 3 | `0x140d611f0` | `CMeratMarketBuy::vfunc_3` | - |
| 4 | `0x140d60460` | `CMeratMarketBuy::vfunc_4` | - |
| 5 | `0x140d61190` | `CMeratMarketBuy::vfunc_5` | - |

Vftable symbol(s): `??_7CMeratMarketBuy@@6B@`

## CMesh

**class** · size 0x30 (pin) · bases `NiRefObject` (source) · vftable `0x142f18240` · source `src/ms2/client/ms2/mesh.h:23` · status partial

RTTI `CMesh` · TD `0x143a8b6f8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `NiMeshPtr` | `m_spMesh` |  |
| +0x18 | `unsigned int` | `m_nMaxVerts` |  |
| +0x1c | `unsigned int` | `m_nMaxTris` |  |
| +0x20 | `bool` | `m_bNormals` |  |
| +0x21 | `bool` | `m_bColors` |  |
| +0x24 | `unsigned int` | `m_nUVSets` |  |
| +0x28 | `unsigned int` | `m_nVerts` | (SetVertexCount) |
| +0x2c | `unsigned int` | `m_nTris` | (SetTriangleCount) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMesh` | `0x14147b330` | `virtual ~CMesh()` |

### Vftable `0x142f18240` · subobject +0x0 · 2 slots

COL `0x14329bc90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14147bad0` | `CMesh::~CMesh` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CMesh@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_14160fb10.cpp:59`

## CMeshUVPicker

**class** · size 0x98 (pin) · bases `NiRefObject` (source) · vftable `0x142f18678` · source `src/ms2/client/ms2/meshuvpicker.h:48` · status partial

RTTI `CMeshUVPicker` · TD `0x143a8b718` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

> // meshuvpicker.h - CMeshUVPicker (RTTI .?AVCMeshUVPicker@@, 0x98 bytes, NiRefObject): finds the texture coordinate under a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned` | `m_10` | format of the read-back<br>surface |
| +0x14 | `bool` | `m_14` | initialised |
| +0x18 | `int` | `m_18` | reset notification index (-1<br>= none) |
| +0x20 | `NiPropertyStatePtr` | `m_20` |  |
| - | `NiMaterialPtr` | `m_28` |  |
| - | `NiMaterialPtr` | `m_30` |  |
| - | `NiRenderTargetGroupPtr` | `m_38` |  |
| - | `NiRenderTargetGroupPtr` | `m_40` |  |
| - | `IDirect3DDevice9*` | `m_48` |  |
| +0x50 | `efd::SmartPointer<`<br>`NiRenderedTexture>` | `m_50[3]` | the three float render<br>targets<br>(efd::SmartPointer<NiRenderedTexture>) |
| +0x68 | `IDirect3DTexture9*` | `m_68[3]` |  |
| +0x80 | `IDirect3DTexture9*` | `m_80[3]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMeshUVPicker` | `0x14147e840` | `virtual ~CMeshUVPicker()` |

### Vftable `0x142f18678` · subobject +0x0 · 2 slots

COL `0x14329bd40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414804a0` | `CMeshUVPicker::~CMeshUVPicker` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CMeshUVPicker@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/itemcustomizecontroller_4.cpp:30`, `src/ms2/client/ms2/uidebuggingdialog.cpp:36`

## CMeterRecordData

**class** · size 0x3e0 (pin) · bases `CPtred` (source) · vftable `0x142eb83f8` · source `src/ms2/client/ms2/dpsmetersystem.h:107` · status full

RTTI `CMeterRecordData` · TD `0x143a83050` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nStartTime` |  |
| +0x1c | `unsigned` | `m_nEndTime` |  |
| +0x20 | `unsigned` | `m_nCombatTime` |  |
| +0x28 | `Aggregation` | `m_attack` |  |
| +0x1c8 | `Aggregation` | `m_defense` |  |
| +0x368 | `CStringW` | `m_strSummary` |  |
| +0x370 | `CStringW` | `m_strCsv` |  |
| +0x378 | `__int64` | `m_nExp` |  |
| +0x380 | `__int64` | `m_nMeso` |  |
| +0x388 | `__int64` | `m_nNaturalSp` |  |
| +0x390 | `__int64` | `m_nNaturalEp` |  |
| +0x398 | `__int64` | `m_nSkillSp` |  |
| +0x3a0 | `__int64` | `m_nHealed` |  |
| +0x3a8 | `__int64` | `m_nHealedEffective` |  |
| +0x3b0 | `__int64` | `m_nSpentSp` |  |
| +0x3b8 | `__int64` | `m_nSpentEp` |  |
| +0x3c0 | `int` | `m_nHealTargets` |  |
| +0x3c8 | `__int64` | `m_nHeal` |  |
| +0x3d0 | `__int64` | `m_nHealEffective` |  |
| +0x3d8 | `int` | `m_nSkillUse` |  |

### Vftable `0x142eb83f8` · subobject +0x0 · 1 slots

COL `0x1432898e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141186740` | `CMeterRecordData::~CMeterRecordData` | - |

Vftable symbol(s): `??_7CMeterRecordData@@6B@`

*Nested types:* `Aggregation`

## CMidiMessage

**class** · size 0x10 (pin) · vftable `0x142e26858` · source `src/ms2/client/ms2/midimessage.h:15` · status full

RTTI `CMidiMessage` · TD `0x143a75698` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_unk8` |  |
| +0x0c | `unsigned int` | `m_msg` | the packed short message |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMidiMessage` | `0x140d75430` | `virtual ~CMidiMessage()` |

### Vftable `0x142e26858` · subobject +0x0 · 1 slots

COL `0x14326edd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d13c00` | `CMidiMessage::~CMidiMessage` | yes |

Vftable symbol(s): `??_7CMidiMessage@@6B@`

## CMidiOutput

**class** · size 0x3e8 (pin) · vftable unknown · source `src/ms2/client/ms2/midimessage.h:87` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_MidiDevice` | `m_device` |  |
| +0x290 | `Unk_MidiTrack` | `m_channelTracks[16]` |  |
| +0x390 | `std::map<int, Unk_MidiTrack>` | `m_tracks` |  |
| +0x3a0 | `std::map<int, bool>` | `m_trackEnabled` |  |
| +0x3b0 | `CLockCriticalSection` | `m_lock` |  |
| +0x3e0 | `UINT` | `m_uTimerId` |  |

## CMinimap

**class** · size 0x98 (pin) · bases `CPtred` (source) · vftable `0x142dc8fa0` · source `src/ms2/client/ms2/fielddatacli.h:19` · status full

RTTI `CMinimap` · TD `0x143a6ad90` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strImageName` | <image name> |
| +0x20 | `CString` | `m_strImageIcon` | <image icon> |
| +0x28 | `Unk_Rect4` | `m_rcImage` | <image left right top bottom> |
| +0x38 | `Unk_Rect4` | `m_rcScreen` | <screen ...> |
| +0x48 | `NiFrustum` | `m_frustum` | <frustum> (ortho flag at +0x60) |
| +0x64 | `NiPoint3` | `m_vecCamPos` | <camera position> |
| +0x70 | `NiPoint3` | `m_vecCamRot` | <camera rotation> |
| +0x7c | `float` | `m_fZoomFactor` | <zoom zoomfactor> |
| +0x80 | `int` | `m_bVisibleMyPC` | <visible mypc> |
| +0x84 | `int` | `m_bVisibleOtherPC` |  |
| +0x88 | `int` | `m_bVisiblePortal` |  |
| +0x8c | `int` | `m_bVisibleNpc` |  |
| +0x90 | `int` | `m_bLimitScale` | <limit scale> |
| - | `int` | `m_pad94` |  |

### Vftable `0x142dc8fa0` · subobject +0x0 · 1 slots

COL `0x143259f50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a56ff0` | `CMinimap::~CMinimap` | - |

Vftable symbol(s): `??_7CMinimap@@6B@`

## CMirrored3DRenderView

**class** · size 0x88 (pin) · bases `Ni3DRenderView` (source) · vftable `0x142f19888` · source `src/ms2/client/ms2/mirrored3drenderview.h:8` · status partial

RTTI `CMirrored3DRenderView` · TD `0x143a8b830` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Ni3DRenderView` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiRenderView` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `NiPoint3` | `m_kPlanePoint` |  |
| +0x7c | `NiPoint3` | `m_kPlaneNormal` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `SetCameraData` | - | `virtual void SetCameraData(const`<br>`NiRect<float>& kViewport)` |

### Vftable `0x142f19888` · subobject +0x0 · 5 slots

COL `0x14329c050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141487350` | `CMirrored3DRenderView::~CMirrored3DRenderView` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141487660` | `CMirrored3DRenderView::GetRTTI` | - |
| 3 | `0x141486e70` | `CMirrored3DRenderView::SetCameraData` | yes |
| 4 | `0x141d54d10` | `Ni3DRenderView::CalculatePVGeometry` | - |

Vftable symbol(s): `??_7CMirrored3DRenderView@@6B@`

## CMorphingAnimation

**class** · size 0x30 (pin) · bases `CTimeBasedAnimation` (source) · vftable `0x142f199a0` · source `src/ms2/client/ms2/morphinganimation.h:39` · status full

RTTI `CMorphingAnimation` · TD `0x143a8b8b8` · 1 RTTI vftables, 5 slots · 5 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CTimeBasedAnimation` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CMorphingAnimationData*` | `m_pData` |  |
| +0x28 | `int` | `m_nFrame` | current frame (0x7fffffff:<br>none yet) |
| +0x2c | `bool` | `m_bRunning` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMorphingAnimation` | `0x141487a90` | `virtual`<br>`~CMorphingAnimation()` |
| 1 | own | `vfunc_1` | `0x141487ac0` | `virtual void vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141487ae0` | `virtual void vfunc_2(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141487b20` | `virtual bool vfunc_3(`<br>`int nTime)` |
| 4 | own | `vfunc_4` | `0x141487bc0` | `virtual int vfunc_4()` |

### Vftable `0x142f199a0` · subobject +0x0 · 5 slots

COL `0x14329c200` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141487e50` | `CMorphingAnimation::~CMorphingAnimation` | yes |
| 1 | `0x141487ac0` | `CMorphingAnimation::vfunc_1` | yes |
| 2 | `0x141487ae0` | `CMorphingAnimation::vfunc_2` | yes |
| 3 | `0x141487b20` | `CMorphingAnimation::vfunc_3` | yes |
| 4 | `0x141487bc0` | `CMorphingAnimation::vfunc_4` | yes |

Vftable symbol(s): `??_7CMorphingAnimation@@6B@`

## CMorphingAnimationData

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142f84808` · source `src/ms2/client/ms2/morphinganimation.h:16` · status partial

RTTI `CMorphingAnimationData` · TD `0x143a97188` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strNodeName` | name of the model node<br>that carries the morph<br>controller |
| +0x20 | `ATL::CAtlArray<int>` | `m_frameTimes` | duration of every frame |
| +0x40 | `int` | `m_nLoopStart` | first frame of the loop<br>(-1: no loop) |
| +0x48 | `ATL::CAtlArray<float>` | `m_weights` | weight of every frame |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMorphingAnimationData` | `0x141851f00` | `virtual`<br>`~CMorphingAnimationData(`<br>`) = default` |

### Vftable `0x142f84808` · subobject +0x0 · 1 slots

COL `0x1432ba198` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141851f50` | `CMorphingAnimationData::`<br>`~CMorphingAnimationData` | yes |

Vftable symbol(s): `??_7CMorphingAnimationData@@6B@`

## CMotionController

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142f19b10` · source `src/ms2/client/ms2/motioncontroller.h:43` · status partial

RTTI `name` · TD `0x143a8b918` · 1 RTTI vftables, 7 slots · flags: offsets-incomplete, rtti-vftables

> // CMotionController (RTTI name) and its four subclasses: the movement helpers of a skill's displacement ("motion")

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x18 | `Vector3` | `m_kMove` |  |
| +0x24 | `Vector3` | `m_kDir` |  |
| +0x30 | `float` | `m_fSpeed` |  |
| +0x34 | `int` | `m_nPad34` |  |
| +0x38 | `int` | `m_nPad38` |  |
| - | `int` | `m_nPad3c` |  |
| +0x40 | `Unk_MotionData*` | `m_pData` |  |
| +0x48 | `PCBase*` | `m_pTarget` |  |
| +0x50 | `int` | `m_nType` |  |
| - | `int` | `m_nPad54` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMotionController` | `0x141487f90` | `virtual`<br>`~CMotionController()` |
| 1 | own | `vfunc_1` | `0x141489970` | `virtual const NiRTTI*`<br>`vfunc_1()` |
| 2 | own | `vfunc_2` | `0x141487fc0` | `virtual int vfunc_2(`<br>`Unk_MotionData* pData,`<br>`PCBase* pTarget)` |
| 3 | own | `vfunc_3` | `0x141488030` | `virtual Vector3`<br>`vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141488060` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141488080` | `virtual bool vfunc_5(`<br>`double fTime)` |
| 6 | own | `vfunc_6` | `0x141488470` | `virtual int vfunc_6()` |

### Vftable `0x142f19b10` · subobject +0x0 · 7 slots

COL `0x14329c2e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141489900` | `CMotionController::~CMotionController` | yes |
| 1 | `0x141489970` | `CMotionController::vfunc_1` | yes |
| 2 | `0x141487fc0` | `CMotionController::vfunc_2` | yes |
| 3 | `0x141488030` | `CMotionController::vfunc_3` | yes |
| 4 | `0x141488060` | `CMotionController::vfunc_4` | yes |
| 5 | `0x141488080` | `CMotionController::vfunc_5` | yes |
| 6 | `0x141488470` | `CMotionController::vfunc_6` | yes |

Vftable symbol(s): `??_7CMotionController@@6B@`

## CMouseInteract

**class** · size 0x18 (scan) · bases `CPtred` (source) · vftable `0x142dcc790` · source `src/ms2/client/ms2/mouseinteract.h:30` · status partial

RTTI `CMouseInteract` · TD `0x143a6b1c0` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

> // are real (RTTI). Vftables: CMouseInteract 0x142dcc790, DynamicModel 0x142dcc7d0, Taxi 0x142dcc810,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseInteract` | `0x140a78fb0` | `virtual ~CMouseInteract(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140a78fe0` | `virtual int vfunc_1(`<br>`Unk_MouseRay* pRay)` |
| 2 | own | `vfunc_2` | `0x140a79000` | `virtual int vfunc_2(`<br>`Unk_MouseRay* pRay)` |
| 3 | own | `vfunc_3` | `0x140a79020` | `virtual int vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140a79030` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140a79080` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x140a7b8a0` | `virtual int vfunc_6()` |

### Vftable `0x142dcc790` · subobject +0x0 · 7 slots

COL `0x14325ab40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a7b6b0` | `CMouseInteract::~CMouseInteract` | yes |
| 1 | `0x140a78fe0` | `CMouseInteract::vfunc_1` | yes |
| 2 | `0x140a79000` | `CMouseInteract::vfunc_2` | yes |
| 3 | `0x140a79020` | `CMouseInteract::vfunc_3` | yes |
| 4 | `0x140a79030` | `CMouseInteract::vfunc_4` | yes |
| 5 | `0x140a79080` | `CMouseInteract::vfunc_5` | yes |
| 6 | `0x140a7b8a0` | `CMouseInteract::vfunc_6` | yes |

Vftable symbol(s): `??_7CMouseInteract@@6B@`

## CMouseInteractDynamicModel

**class** · size 0x30 (scan) · bases `CMouseInteract` (source) · vftable `0x142dcc7d0` · source `src/ms2/client/ms2/mouseinteract.h:86` · status partial

RTTI `CMouseInteractDynamicModel` · TD `0x143a6b1e8` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMouseInteract` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_dwModelKey` |  |
| +0x1c | `float` | `m_fPickSize` |  |
| +0x20 | `int` | `m_nAction` |  |
| +0x28 | `CStringW` | `m_strCursor` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseInteractDynamicModel` | `0x140a7b570` | `virtual`<br>`~CMouseInteractDynamicModel(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x140a7a780` | `virtual int vfunc_1(`<br>`Unk_MouseRay* pRay)` |
| 2 | own | `vfunc_2` | `0x140a7a810` | `virtual int vfunc_2(`<br>`Unk_MouseRay* pRay)` |
| 3 | own | `vfunc_3` | `0x140a7a880` | `virtual int vfunc_3(`<br>`)` |
| 6 | own | `vfunc_6` | `0x140a7b8b0` | `virtual int vfunc_6(`<br>`)` |

### Vftable `0x142dcc7d0` · subobject +0x0 · 7 slots

COL `0x14325abc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a7b6f0` | `CMouseInteractDynamicModel::`<br>`~CMouseInteractDynamicModel` | yes |
| 1 | `0x140a7a780` | `CMouseInteractDynamicModel::vfunc_1` | yes |
| 2 | `0x140a7a810` | `CMouseInteractDynamicModel::vfunc_2` | yes |
| 3 | `0x140a7a880` | `CMouseInteractDynamicModel::vfunc_3` | yes |
| 4 | `0x140a79030` | `CMouseInteract::vfunc_4` | yes |
| 5 | `0x140a79080` | `CMouseInteract::vfunc_5` | yes |
| 6 | `0x140a7b8b0` | `CMouseInteractDynamicModel::vfunc_6` | yes |

Vftable symbol(s): `??_7CMouseInteractDynamicModel@@6B@`

## CMouseInteractNpc

**class** · size 0x20 (scan) · bases `CMouseInteract` (source) · vftable `0x142dd45f8` · source `src/ms2/client/ms2/mouseinteract.h:44` · status partial

RTTI `CMouseInteractNpc` · TD `0x143a6c3d0` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMouseInteract` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nAction` | 6 = hold, 0x14 = talk, 0x1e = none |
| +0x1c | `int` | `m_nNpcId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseInteractNpc` | - | `virtual`<br>`~CMouseInteractNpc() =`<br>`default` |
| 1 | own | `vfunc_1` | `0x140a79090` | `virtual int vfunc_1(`<br>`Unk_MouseRay* pRay)` |
| 2 | own | `vfunc_2` | `0x140a79340` | `virtual int vfunc_2(`<br>`Unk_MouseRay* pRay)` |
| 3 | own | `vfunc_3` | `0x140a79400` | `virtual int vfunc_3()` |
| 5 | own | `vfunc_5` | `0x140a79550` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual int vfunc_6()` |

### Vftable `0x142dd45f8` · subobject +0x0 · 7 slots

COL `0x14325cfb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad4850` | `CMouseInteractNpc::~CMouseInteractNpc` | yes |
| 1 | `0x140a79090` | `CMouseInteractNpc::vfunc_1` | yes |
| 2 | `0x140a79340` | `CMouseInteractNpc::vfunc_2` | yes |
| 3 | `0x140a79400` | `CMouseInteractNpc::vfunc_3` | yes |
| 4 | `0x140a79030` | `CMouseInteract::vfunc_4` | yes |
| 5 | `0x140a79550` | `CMouseInteractNpc::vfunc_5` | yes |
| 6 | `0x140ad4be0` | `CMouseInteractNpc::vfunc_6` | yes |

Vftable symbol(s): `??_7CMouseInteractNpc@@6B@`

## CMouseInteractObject

**class** · size 0x28 (scan) · bases `CMouseInteract` (source) · vftable `0x142dd4678` · source `src/ms2/client/ms2/mouseinteract.h:71` · status partial

RTTI `CMouseInteractObject` · TD `0x143a6c428` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMouseInteract` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nAction` |  |
| +0x20 | `CStringA` | `m_strObjectId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseInteractObject` | - | `virtual`<br>`~CMouseInteractObject(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x140a7a0c0` | `virtual int vfunc_1(`<br>`Unk_MouseRay* pRay)` |
| 2 | own | `vfunc_2` | `0x140a7a250` | `virtual int vfunc_2(`<br>`Unk_MouseRay* pRay)` |
| 3 | own | `vfunc_3` | `0x140a7a3d0` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x140a7a4a0` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual int vfunc_6(`<br>`)` |

### Vftable `0x142dd4678` · subobject +0x0 · 7 slots

COL `0x14325d0c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad4890` | `CMouseInteractObject::~CMouseInteractObject` | yes |
| 1 | `0x140a7a0c0` | `CMouseInteractObject::vfunc_1` | yes |
| 2 | `0x140a7a250` | `CMouseInteractObject::vfunc_2` | yes |
| 3 | `0x140a7a3d0` | `CMouseInteractObject::vfunc_3` | yes |
| 4 | `0x140a79030` | `CMouseInteract::vfunc_4` | yes |
| 5 | `0x140a7a4a0` | `CMouseInteractObject::vfunc_5` | yes |
| 6 | `0x140ad4bf0` | `CMouseInteractObject::vfunc_6` | yes |

Vftable symbol(s): `??_7CMouseInteractObject@@6B@`

## CMouseInteractPortal

**class** · size 0x20 (scan) · bases `CMouseInteract` (source) · vftable `0x142dd4638` · source `src/ms2/client/ms2/mouseinteract.h:58` · status partial

RTTI `CMouseInteractPortal` · TD `0x143a6c3f8` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMouseInteract` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPortalId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseInteractPortal` | - | `virtual`<br>`~CMouseInteractPortal(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x140a79a00` | `virtual int vfunc_1(`<br>`Unk_MouseRay* pRay)` |
| 2 | own | `vfunc_2` | `0x140a79c00` | `virtual int vfunc_2(`<br>`Unk_MouseRay* pRay)` |
| 3 | own | `vfunc_3` | `0x140a79cd0` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x140a79d90` | `virtual void vfunc_5(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual int vfunc_6(`<br>`)` |

### Vftable `0x142dd4638` · subobject +0x0 · 7 slots

COL `0x14325d040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad48d0` | `CMouseInteractPortal::~CMouseInteractPortal` | yes |
| 1 | `0x140a79a00` | `CMouseInteractPortal::vfunc_1` | yes |
| 2 | `0x140a79c00` | `CMouseInteractPortal::vfunc_2` | yes |
| 3 | `0x140a79cd0` | `CMouseInteractPortal::vfunc_3` | yes |
| 4 | `0x140a79030` | `CMouseInteract::vfunc_4` | yes |
| 5 | `0x140a79d90` | `CMouseInteractPortal::vfunc_5` | yes |
| 6 | `0x140ad4c00` | `CMouseInteractPortal::vfunc_6` | yes |

Vftable symbol(s): `??_7CMouseInteractPortal@@6B@`

## CMouseInteractTalkCancel

**class** · size 0x18 (scan) · bases `CMouseInteract` (source) · vftable `0x142dd46b8` · source `src/ms2/client/ms2/mouseinteract.h:118` · status partial

RTTI `CMouseInteractTalkCancel` · TD `0x143a6c458` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMouseInteract` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseInteractTalkCancel` | - | `virtual`<br>`~CMouseInteractTalkCancel(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x140a7abd0` | `virtual int vfunc_1(`<br>`Unk_MouseRay* pRay)` |
| 2 | own | `vfunc_2` | `0x140a7ac80` | `virtual int vfunc_2(`<br>`Unk_MouseRay* pRay)` |
| 3 | own | `vfunc_3` | `0x140a7ad30` | `virtual int vfunc_3(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140a7ad50` | `virtual int vfunc_4(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual int vfunc_6(`<br>`)` |

### Vftable `0x142dd46b8` · subobject +0x0 · 7 slots

COL `0x14325d150` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad4910` | `CMouseInteractTalkCancel::`<br>`~CMouseInteractTalkCancel` | yes |
| 1 | `0x140a7abd0` | `CMouseInteractTalkCancel::vfunc_1` | yes |
| 2 | `0x140a7ac80` | `CMouseInteractTalkCancel::vfunc_2` | yes |
| 3 | `0x140a7ad30` | `CMouseInteractTalkCancel::vfunc_3` | yes |
| 4 | `0x140a7ad50` | `CMouseInteractTalkCancel::vfunc_4` | yes |
| 5 | `0x140a79080` | `CMouseInteract::vfunc_5` | yes |
| 6 | `0x140ad4c10` | `CMouseInteractTalkCancel::vfunc_6` | yes |

Vftable symbol(s): `??_7CMouseInteractTalkCancel@@6B@`

## CMouseInteractTaxi

**class** · size 0x30 (scan) · bases `CMouseInteractDynamicModel` (source) · vftable `0x142dcc810` · source `src/ms2/client/ms2/mouseinteract.h:102` · status partial

RTTI `CMouseInteractTaxi` · TD `0x143a6b220` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMouseInteractDynamicModel` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CMouseInteract` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseInteractTaxi` | `0x140a7b5a0` | `virtual`<br>`~CMouseInteractTaxi()`<br>`= default` |
| 6 | own | `vfunc_6` | `0x140a7b8c0` | `virtual int vfunc_6()` |

### Vftable `0x142dcc810` · subobject +0x0 · 7 slots

COL `0x14325ac48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a7b730` | `CMouseInteractTaxi::~CMouseInteractTaxi` | yes |
| 1 | `0x140a7a780` | `CMouseInteractDynamicModel::vfunc_1` | yes |
| 2 | `0x140a7a810` | `CMouseInteractDynamicModel::vfunc_2` | yes |
| 3 | `0x140a7a880` | `CMouseInteractDynamicModel::vfunc_3` | yes |
| 4 | `0x140a79030` | `CMouseInteract::vfunc_4` | yes |
| 5 | `0x140a79080` | `CMouseInteract::vfunc_5` | yes |
| 6 | `0x140a7b8c0` | `CMouseInteractTaxi::vfunc_6` | yes |

Vftable symbol(s): `??_7CMouseInteractTaxi@@6B@`

## CMouseInteractUgcBanner

**class** · size 0x30 (scan) · bases `CMouseInteractDynamicModel` (source) · vftable `0x142dcc850` · source `src/ms2/client/ms2/mouseinteract.h:110` · status partial

RTTI `CMouseInteractUgcBanner` · TD `0x143a6b250` · 1 RTTI vftables, 7 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMouseInteractDynamicModel` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CMouseInteract` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseInteractUgcBanner` | `0x140a7b5c0` | `virtual`<br>`~CMouseInteractUgcBanner(`<br>`) = default` |
| 6 | own | `vfunc_6` | `0x140a7b8d0` | `virtual int vfunc_6(`<br>`)` |

### Vftable `0x142dcc850` · subobject +0x0 · 7 slots

COL `0x14325acd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a7b770` | `CMouseInteractUgcBanner::`<br>`~CMouseInteractUgcBanner` | yes |
| 1 | `0x140a7a780` | `CMouseInteractDynamicModel::vfunc_1` | yes |
| 2 | `0x140a7a810` | `CMouseInteractDynamicModel::vfunc_2` | yes |
| 3 | `0x140a7a880` | `CMouseInteractDynamicModel::vfunc_3` | yes |
| 4 | `0x140a79030` | `CMouseInteract::vfunc_4` | yes |
| 5 | `0x140a79080` | `CMouseInteract::vfunc_5` | yes |
| 6 | `0x140a7b8d0` | `CMouseInteractUgcBanner::vfunc_6` | yes |

Vftable symbol(s): `??_7CMouseInteractUgcBanner@@6B@`

## CMouseInteractWeaponObject

**class** · size 0x20 (scan) · bases `CMouseInteract` (source) · vftable `0x142dd46f8` · source `src/ms2/client/ms2/mouseinteract.h:129` · status partial

RTTI `CMouseInteractWeaponObject` · TD `0x143a6c488` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMouseInteract` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned long long` | `m_qwObjectId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMouseInteractWeaponObject` | - | `virtual`<br>`~CMouseInteractWeaponObject(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x140a7ad80` | `virtual int vfunc_1(`<br>`Unk_MouseRay* pRay)` |
| 2 | own | `vfunc_2` | `0x140a7ae80` | `virtual int vfunc_2(`<br>`Unk_MouseRay* pRay)` |
| 3 | own | `vfunc_3` | `0x140a7af50` | `virtual int vfunc_3(`<br>`)` |
| 6 | own | `vfunc_6` | - | `virtual int vfunc_6(`<br>`)` |

### Vftable `0x142dd46f8` · subobject +0x0 · 7 slots

COL `0x14325d1d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ad4950` | `CMouseInteractWeaponObject::`<br>`~CMouseInteractWeaponObject` | yes |
| 1 | `0x140a7ad80` | `CMouseInteractWeaponObject::vfunc_1` | yes |
| 2 | `0x140a7ae80` | `CMouseInteractWeaponObject::vfunc_2` | yes |
| 3 | `0x140a7af50` | `CMouseInteractWeaponObject::vfunc_3` | yes |
| 4 | `0x140a79030` | `CMouseInteract::vfunc_4` | yes |
| 5 | `0x140a79080` | `CMouseInteract::vfunc_5` | yes |
| 6 | `0x140ad4c20` | `CMouseInteractWeaponObject::vfunc_6` | yes |

Vftable symbol(s): `??_7CMouseInteractWeaponObject@@6B@`

## CMoveMotionController

**class** · size 0x58 (pin) · bases `CMotionController` (source) · vftable `0x142f732e8` · source `src/ms2/client/ms2/motioncontroller.h:139` · status partial

RTTI `CMoveMotionController` · TD `0x143a963b0` · 1 RTTI vftables, 7 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMotionController` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417f5ef0` | `virtual const NiRTTI* vfunc_1()` |
| 2 | own | `vfunc_2` | `0x1414891c0` | `virtual int vfunc_2(`<br>`Unk_MotionData* pData, PCBase*`<br>`pTarget)` |
| 3 | own | `vfunc_3` | `0x141489200` | `virtual Vector3 vfunc_3()` |
| 4 | own | `vfunc_4` | `0x141489230` | `virtual int vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141489250` | `virtual bool vfunc_5(double fTime)` |

### Vftable `0x142f732e8` · subobject +0x0 · 7 slots

COL `0x1432b7810` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417f5db0` | `CMoveMotionController::~CMoveMotionController` | - |
| 1 | `0x1417f5ef0` | `CMoveMotionController::vfunc_1` | yes |
| 2 | `0x1414891c0` | `CMoveMotionController::vfunc_2` | yes |
| 3 | `0x141489200` | `CMoveMotionController::vfunc_3` | yes |
| 4 | `0x141489230` | `CMoveMotionController::vfunc_4` | yes |
| 5 | `0x141489250` | `CMoveMotionController::vfunc_5` | yes |
| 6 | `0x141488470` | `CMotionController::vfunc_6` | yes |

Vftable symbol(s): `??_7CMoveMotionController@@6B@`

## CMS2ColorProperty

**class** · size unknown · bases `CMFCPropertyGridColorProperty` (source) · vftable unknown · source `src/ms2/client/ms2/toolpropertygrid.h:70` · status partial

flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `FormatProperty` | `0x1418557a0` | `virtual CString`<br>`FormatProperty()` |

## CMS2FileProperty

**class** · size unknown · bases `CMFCPropertyGridFileProperty` (source) · vftable unknown · source `src/ms2/client/ms2/toolpropertygrid.h:76` · status partial

flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `OnClickButton` | `0x141855d20` | `virtual void OnClickButton(`<br>`CPoint point)` |

## CMS2PropertyGridProperty

**class** · size 0x160 (pin) · bases `CMFCPropertyGridProperty` (source) · vftable `0x142f86350` · source `src/ms2/client/ms2/toolpropertygrid.h:17` · status partial

RTTI `names` · TD `0x143a972a0` · 1 RTTI vftables, 50 slots · flags: no-fields, rtti-vftables

> // toolpropertygrid.h - the tool UI's MFC property-grid classes (RTTI names): CMS2PropertyGridProperty (a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CMFCPropertyGridProperty` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMS2PropertyGridProperty` | `0x141856a80` | `virtual`<br>`~CMS2PropertyGridProperty(`<br>`) = default` |
| 1 | own | `FormatProperty` | `0x141855810` | `virtual CString`<br>`FormatProperty()` |

### Vftable `0x142f86350` · subobject +0x0 · 50 slots

COL `0x1432ba6f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748fca` | `FUN_142748fca` | - |
| 1 | `0x141856b30` | `CMS2PropertyGridProperty::`<br>`~CMS2PropertyGridProperty` | yes |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x142748fe2` | `FUN_142748fe2` | - |
| 6 | `0x142748fe8` | `FUN_142748fe8` | - |
| 7 | `0x142748fee` | `FUN_142748fee` | - |
| 8 | `0x142748ff4` | `FUN_142748ff4` | - |
| 9 | `0x142748ffa` | `FUN_142748ffa` | - |
| 10 | `0x142749000` | `FUN_142749000` | - |
| 11 | `0x141855810` | `CMS2PropertyGridProperty::FormatProperty` | yes |
| 12 | `0x14274900c` | `FUN_14274900c` | - |
| 13 | `0x142749012` | `FUN_142749012` | - |
| 14 | `0x142749018` | `FUN_142749018` | - |
| 15 | `0x14274901e` | `FUN_14274901e` | - |
| 16 | `0x142749024` | `FUN_142749024` | - |
| 17 | `0x14274902a` | `FUN_14274902a` | - |
| 18 | `0x142749030` | `FUN_142749030` | - |
| 19 | `0x142749036` | `FUN_142749036` | - |
| 20 | `0x14274903c` | `FUN_14274903c` | - |
| 21 | `0x142749042` | `FUN_142749042` | - |
| 22 | `0x142749048` | `FUN_142749048` | - |
| 23 | `0x14274904e` | `FUN_14274904e` | - |
| 24 | `0x142749054` | `FUN_142749054` | - |
| 25 | `0x14274905a` | `FUN_14274905a` | - |
| 26 | `0x141856d70` | `CMFCPropertyGridProperty::OnClickName` | - |
| 27 | `0x141856dc0` | `CMFCPropertyGridProperty::OnRClickName` | - |
| 28 | `0x141856dd0` | `CMFCPropertyGridProperty::OnRClickValue` | - |
| 29 | `0x141856db0` | `CMFCPropertyGridProperty::OnPosSizeChanged` | - |
| 30 | `0x141856df0` | `CMFCPropertyGridProperty::OnSetSelection` | - |
| 31 | `0x141856da0` | `CMFCPropertyGridProperty::OnKillSelection` | - |
| 32 | `0x142749060` | `FUN_142749060` | - |
| 33 | `0x142749066` | `FUN_142749066` | - |
| 34 | `0x14274906c` | `FUN_14274906c` | - |
| 35 | `0x142749072` | `FUN_142749072` | - |
| 36 | `0x142749078` | `FUN_142749078` | - |
| 37 | `0x141856d90` | `CMFCPropertyGridProperty::OnKillFocus` | - |
| 38 | `0x141856d80` | `CMFCPropertyGridProperty::OnEditKillFocus` | - |
| 39 | `0x14274907e` | `FUN_14274907e` | - |
| 40 | `0x141856d60` | `CMFCPropertyGridProperty::`<br>`IsProcessFirstClick` | - |
| 41 | `0x141856d50` | `CMFCPropertyGridProperty::HasValueField` | - |
| 42 | `0x142749084` | `FUN_142749084` | - |
| 43 | `0x14274908a` | `FUN_14274908a` | - |
| 44 | `0x142749090` | `FUN_142749090` | - |
| 45 | `0x142749096` | `FUN_142749096` | - |
| 46 | `0x141856d40` | `CMFCPropertyGridProperty::GetValue` | - |
| 47 | `0x14274909c` | `FUN_14274909c` | - |
| 48 | `0x1427490a2` | `FUN_1427490a2` | - |
| 49 | `0x1427490a8` | `FUN_1427490a8` | - |

Vftable symbol(s): `??_7CMS2PropertyGridProperty@@6B@`

## CMS2VectorProperty

**class** · size unknown · bases `CMFCPropertyGridProperty` (source) · vftable unknown · source `src/ms2/client/ms2/toolpropertygrid.h:83` · status partial

flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `OnDrawValue` | `0x141855d50` | `virtual void OnDrawValue(`<br>`CDC* pDC, CRect rect)` |
| 1 | own | `OnUpdateValue` | `0x141856580` | `virtual BOOL OnUpdateValue(`<br>`)` |

## CMsgBoxData

**class** · size 0x2a0 (pin) · bases `CPtred` (source) · vftable `0x142fc3de0` · source `src/ms2/client/ms2/uimessageboxdata.h:153` · status partial

RTTI `CMsgBoxData` · TD `0x143a9afc0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // CMsgBoxData (RTTI .?AVCMsgBoxData@@, 0x2a0 bytes, CPtred, one vftable slot): the data record of a message box (type,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `long` | `s_nLastId` | (starts at 1): the box<br>ids |
| +0x18 | `void*` | `m_18` | 0 |
| +0x20 | `int` | `m_nType` |  |
| +0x24 | `int` | `m_24` | 1 |
| +0x28 | `unsigned int` | `m_nId` |  |
| +0x30 | `void*` | `m_30` | 0 |
| +0x38 | `CStringW` | `m_str38` |  |
| +0x40 | `CStringW` | `m_strTitle` | "title" |
| +0x48 | `CStringW` | `m_strMsg` | "msg" |
| +0x50 | `CStringW` | `m_strMsg2` | "msg2" |
| +0x58 | `CStringW` | `m_strExtra` | "extra" |
| +0x60 | `CStringW` | `m_strBtn0` |  |
| +0x68 | `CStringW` | `m_strBtn1` |  |
| +0x70 | `CStringW` | `m_strBtn2` |  |
| +0x78 | `CStringW` | `m_strStrike` |  |
| +0x80 | `MS2Ptr<`<br>`CMsgBoxDataItem>` | `m_spItem` |  |
| +0x90 | `MS2Ptr<`<br>`CMsgBoxDataItem>` | `m_spItem2` |  |
| +0xa0 | `Unk_MsgBoxTimer` | `m_timer` |  |
| +0xf8 | `Unk_MsgBoxBuff` | `m_buff` |  |
| +0x110 | `Unk_MsgBoxInput` | `m_input` |  |
| +0x140 | `Unk_MsgBoxChecks` | `m_checks` |  |
| +0x158 | `Unk_MsgBoxChoices` | `m_choices` |  |
| +0x190 | `Unk_MsgBoxItems` | `m_reqItems` |  |
| +0x1d0 | `int` | `m_nWidth` |  |
| +0x1d4 | `int` | `m_nHeight` |  |
| +0x1d8 | `CStringW` | `m_strCharName` |  |
| +0x1e0 | `CStringW` | `m_strCharDetail` |  |
| +0x1e8 | `CStringW` | `m_strProfile` |  |
| +0x1f0 | `CStringW` | `m_strLinkTitle` |  |
| +0x1f8 | `CString` | `m_strLinkUrl` |  |
| +0x200 | `bool` | `m_bAgreement` |  |
| +0x204 | `int` | `m_nRetraction` |  |
| +0x208 | `unsigned int` | `m_nFlags` |  |
| +0x20c | `bool` | `m_20c` |  |
| +0x20d | `bool` | `m_bModaless` |  |
| +0x20e | `bool` | `m_20e` |  |
| +0x20f | `bool` | `m_20f` |  |
| +0x210 | `CString` | `m_strSound` | sound event name |
| +0x218 | `CStringW` | `m_str218` |  |
| +0x228 | `ATL::CAtlArray<`<br>`CStringW>` | `m_args` |  |
| +0x248 | `Scaleform::GFx::Value` | `m_movie` |  |
| +0x268 | `CString` | `m_strAlign[4]` | left, center, right,<br>justify |
| +0x288 | `int` | `m_nAlign` | 4: none |
| +0x290 | `std::map<CString,`<br>`Scaleform::GFx::`<br>`Value>` | `m_values` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMsgBoxData` | `0x141a01170` | `virtual ~CMsgBoxData()` |

### Vftable `0x142fc3de0` · subobject +0x0 · 1 slots

COL `0x1432c41d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a07ca0` | `CMsgBoxData::~CMsgBoxData` | yes |

Vftable symbol(s): `??_7CMsgBoxData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cinematiccomponent.cpp:156`, `src/ms2/client/ms2/ms2inputservice.cpp:81`, `src/ms2/client/ms2/uiclubdialog.cpp:50`, `src/ms2/client/ms2/uicommon.cpp:189`, `src/ms2/client/ms2/uicutscenecinematic.cpp:99`, `src/ms2/client/ms2/uifittingdolldialog.cpp:125`, `src/ms2/client/ms2/uihomeinfoeditdialog.cpp:44`, `src/ms2/client/ms2/uiitemenchantdialog.cpp:265`, `src/ms2/client/ms2/uiitemenchanttransformdialog.cpp:44`, `src/ms2/client/ms2/uiitemgachaboxdialog.cpp:78`, `src/ms2/client/ms2/uiitemlulluboxdialog.cpp:84`, `src/ms2/client/ms2/uiitempetboxdialog.cpp:62`

## CMsgBoxDataItem

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142fc3df0` · source `src/ms2/client/ms2/uimessageboxdata.h:50` · status partial

RTTI `CMsgBoxDataItem` · TD `0x143a9afe8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nCount` | 1 ("itemCount") |
| +0x1c | `int` | `m_nMax` | 1 |
| +0x20 | `int` | `m_nPrice` | 1 |
| +0x24 | `int` | `m_nUnitCount` | 1 |
| +0x28 | `CStringW` | `m_strName` |  |
| +0x30 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0x40 | `CString` | `m_strBindId` | item slot bind id |
| +0x48 | `int` | `m_48` | 0 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CMsgBoxDataItem` | `0x141a06590` | `virtual ~CMsgBoxDataItem(`<br>`)` |

### Vftable `0x142fc3df0` · subobject +0x0 · 1 slots

COL `0x1432c4250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141a07ce0` | `CMsgBoxDataItem::~CMsgBoxDataItem` | yes |

Vftable symbol(s): `??_7CMsgBoxDataItem@@6B@`

## CMultiServer

**class** · size 0xa8 (pin) · bases `CPtred` (source) · vftable `0x142fe1078` · source `src/ms2/client/ms2/uiserverlistdialog.h:37` · status full

RTTI `CMultiServer` · TD `0x143a9ca68` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVCMultiServer@@ (0xa8 bytes): one login server with its addresses and channels.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x20 | `CStringW` | `m_strName` |  |
| +0x28 | `ATL::CAtlArray<`<br>`CString>` | `m_addresses` | (Add 0x140165270) |
| +0x48 | `ATL::CAtlArray<`<br>`unsigned short>` | `m_ports` | (Add 0x140185440) |
| +0x68 | `int` | `m_nCharacterCount` | "charCnt" |
| +0x6c | `int` | `m_n6c` |  |
| +0x70 | `int` | `m_n70` |  |
| +0x74 | `int` | `m_nTrafficPercent` | "trafficPercent" |
| +0x78 | `ATL::CRBMap<int,`<br>`MS2Ptr<`<br>`CMultiServerChannel>`<br>`>` | `m_channels` | by channel id (SetAt<br>0x141ad7be0) |

### Vftable `0x142fe1078` · subobject +0x0 · 1 slots

COL `0x1432c8418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ad5ef0` | `CMultiServer::~CMultiServer` | - |

Vftable symbol(s): `??_7CMultiServer@@6B@`

## CMultiServerChannel

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142fe1068` · source `src/ms2/client/ms2/uiserverlistdialog.h:23` · status full

RTTI `CMultiServerChannel` · TD `0x143a9ca38` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVCMultiServerChannel@@ (0x28 bytes): one channel of a server; the load fields are filled elsewhere.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | channel id (packet reader 0x141ad1150) |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `int` | `m_n20` |  |

### Vftable `0x142fe1068` · subobject +0x0 · 1 slots

COL `0x1432c8398` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ad5f30` | `CMultiServerChannel::~CMultiServerChannel` | - |

Vftable symbol(s): `??_7CMultiServerChannel@@6B@`

## CNetStreamSound

**class** · size 0x18 (pin) · vftable `0x142f6ba38` · source `src/ms2/client/ms2/soundservice.h:50` · status partial

RTTI `CNetStreamSound` · TD `0x143a95940` · 1 RTTI vftables, 2 slots · flags: assumed-names, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `FMOD::Channel*` | `m_pChannel` |  |
| +0x10 | `unsigned` | `m_uBuffered` | last reported buffer percent |
| +0x14 | `int` | `m_nState` | 0 new, 1 playing, 2 buffering, 3<br>stopped |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNetStreamSound` | `0x1417b4410` | `virtual ~CNetStreamSound(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1417b4b70` | `virtual int vfunc_1(`<br>`CSoundService* pService)` |

### Vftable `0x142f6ba38` · subobject +0x0 · 2 slots

COL `0x1432b5318` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417b49a0` | `CNetStreamSound::~CNetStreamSound` | yes |
| 1 | `0x1417b4b70` | `CNetStreamSound::vfunc_1` | yes |

Vftable symbol(s): `??_7CNetStreamSound@@6B@`

## CNetworkService

**class** · size 0x350 (pin) · bases `efd::ISystemService`, `TSingleton<CNetworkService>` (source) · vftable `0x142f2bed0` (base subobject) · source `src/ms2/client/ms2/networkservice.h:109` · status partial

RTTI `CNetworkService` · TD `0x143a8db40` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // CNetworkService from RTTI; helper and field names inferred from the exe.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`CNetworkService>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `Unk_NetworkLatency` | `m_latency` |  |
| - | `LONG` | `m_pingSequence` |  |
| +0xd0 | `CGameSocket` | `m_socket` |  |
| +0x288 | `CLockCriticalSection` | `m_receiveLock` |  |
| +0x2b8 | `ATL::CAtlList<`<br>`Unk_InPtr>` | `m_received` |  |
| - | `ATL::CAtlList<DWORD>` | `m_receiveTimes` | DWORD: distinct from the<br>packet unit's<br>CAtlList<unsigned> copy<br>(0x140203150) |
| +0x318 | `std::queue<std::pair<`<br>`unsigned,COutPacket*>`<br>`>` | `m_sends` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNetworkService` | - | `virtual ~CNetworkService()` |

### Vftable `0x142f2bed0` · subobject +0x0 · 16 slots

COL `0x1432a1138` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415416b0` | `CNetworkService::DeleteThis` | - |
| 1 | `0x141541cb0` | `CNetworkService::IncRefCount` | - |
| 2 | `0x141541670` | `CNetworkService::DecRefCount` | - |
| 3 | `0x141541bd0` | `CNetworkService::GetRefCount` | - |
| 4 | `0x141543490` | `CNetworkService::TypeCast` | - |
| 5 | `0x141543440` | `CNetworkService::TypeCast` | - |
| 6 | `0x141541960` | `CNetworkService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141541460` | `CNetworkService::~CNetworkService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1415393d0` | `CNetworkService::OnPreInit` | - |
| 12 | `0x141539430` | `CNetworkService::OnInit` | - |
| 13 | `0x141539450` | `CNetworkService::OnTick` | - |
| 14 | `0x141539560` | `CNetworkService::OnShutdown` | - |
| 15 | `0x1415382a0` | `CNetworkService::GetDisplayName` | - |

### Vftable `0x142f2bf58` · subobject +0x18 · 1 slots

COL `0x1432a1248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415413c8` | `CNetworkService::~CNetworkService` | yes |

Vftable symbol(s): `??_7CNetworkService@@6BISystemService@efd@@@`, `??_7CNetworkService@@6B?$TSingleton@VCNetworkService@@@@@`

## CNextCinematicComponent

**class** · size 0x40 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6a90` · source `src/ms2/client/ms2/cinematiccomponent.h:76` · status partial

RTTI `CNextCinematicComponent` · TD `0x143a81f50` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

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
| 0 | own | `~CNextCinematicComponent` | `0x14107e1d0` | `virtual`<br>`~CNextCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x14107e200` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082de0` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x14107e2d0` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6a90` · subobject +0x0 · 6 slots

COL `0x143286a50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082880` | `CNextCinematicComponent::`<br>`~CNextCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x14107e200` | `CNextCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082de0` | `CNextCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x14107e2d0` | `CNextCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CNextCinematicComponent@@6B@`

## CNifAnimationController

**class** · size 0x60 (pin) · bases `NiRefObject` (source) · vftable `0x142f2c048` · source `src/ms2/client/ms2/nifanimationcontroller.h:14` · status partial

RTTI `CNifAnimationController` · TD `0x143a8dba0` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x10 | `NiAVObjectPtr` | `m_10` | nif scene root |
| +0x18 | `NiNodePtr` | `m_18` | "Dummy01" node |
| +0x20 | `Unk_TargetPtr` | `m_20` | first animated target<br>(statecoupleemotion.h) |
| +0x28 | `NiNodePtr` | `m_28` | "Camera01" node |
| +0x30 | `NiCameraPtr` | `m_30` | camera |
| +0x38 | `efd::Point3` | `m_38` | camera translate |
| +0x44 | `efd::Point3` | `m_44` | camera euler angles (degrees) |
| +0x50 | `float` | `m_50` |  |
| +0x54 | `float` | `m_54` | max end time |
| +0x58 | `int` | `m_58` | mode |
| - | `int` | `m_5c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNifAnimationController` | `0x141544750` | `virtual`<br>`~CNifAnimationController(`<br>`)` |
| 1 | own | `GetRTTI` | `0x141545340` | `virtual const NiRTTI*`<br>`GetRTTI() const` |

### Vftable `0x142f2c048` · subobject +0x0 · 3 slots

COL `0x1432a1318` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415452e0` | `CNifAnimationController::`<br>`~CNifAnimationController` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141545340` | `CNifAnimationController::GetRTTI` | yes |

Vftable symbol(s): `??_7CNifAnimationController@@6B@`

## CNifAnimationService

**class** · size 0x60 (pin) · bases `efd::ISystemService`, `TSingleton<CNifAnimationService>` (source) · vftable `0x142f2c258` (base subobject) · source `src/ms2/client/ms2/nifanimationservice.h:116` · status partial

RTTI `name` · TD `0x143a8dbf8` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, rtti-vftables

> // CNifAnimationService (RTTI name): efd system service (class id 0x06100016) that owns one extra Ni3DRenderView (named

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`CNifAnimationService>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `NiPointer<Ni3DRenderView>` | `m_spView` |  |
| +0x30 | `ATL::CRBMap<unsigned __int64,`<br>`NifAnimationInfo*>` | `m_mapInfo` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNifAnimationService` | `0x141545510` | `virtual`<br>`~CNifAnimationService(`<br>`)` |
| 1 | own | `GetDisplayName` | `0x141545580` | `virtual const char*`<br>`GetDisplayName()`<br>`const` |
| 2 | own | `OnPreInit` | `0x141545920` | `virtual efd::`<br>`SyncResult OnPreInit(`<br>`efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `OnInit` | `0x141545950` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 4 | own | `OnTick` | `0x141545b30` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 5 | own | `OnShutdown` | `0x141545ca0` | `virtual efd::`<br>`AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142f2c258` · subobject +0x0 · 16 slots

COL `0x1432a1428` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141546580` | `CNifAnimationService::DeleteThis` | - |
| 1 | `0x141546b60` | `CNifAnimationService::IncRefCount` | - |
| 2 | `0x141546540` | `CNifAnimationService::DecRefCount` | - |
| 3 | `0x141546ae0` | `CNifAnimationService::GetRefCount` | - |
| 4 | `0x1415484d0` | `CNifAnimationService::TypeCast` | - |
| 5 | `0x141548480` | `CNifAnimationService::TypeCast` | - |
| 6 | `0x1415467e0` | `CNifAnimationService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141546440` | `CNifAnimationService::~CNifAnimationService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x141545920` | `CNifAnimationService::OnPreInit` | yes |
| 12 | `0x141545950` | `CNifAnimationService::OnInit` | yes |
| 13 | `0x141545b30` | `CNifAnimationService::OnTick` | yes |
| 14 | `0x141545ca0` | `CNifAnimationService::OnShutdown` | yes |
| 15 | `0x141545580` | `CNifAnimationService::GetDisplayName` | yes |

### Vftable `0x142f2c2e0` · subobject +0x18 · 1 slots

COL `0x1432a1538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415463e8` | `CNifAnimationService::~CNifAnimationService` | yes |

Vftable symbol(s): `??_7CNifAnimationService@@6BISystemService@efd@@@`, `??_7CNifAnimationService@@6B?$TSingleton@VCNifAnimationService@@@@@`

## CNifCubeGuide

**class** · size 0x40 (pin) · bases `CCubeGuideWrapper` (source) · vftable `0x142eabcd8` · source `src/ms2/client/ms2/cubeguide.h:55` · status partial

RTTI `CCubeGuideWrapper` · TD `0x143a82688` · 1 RTTI vftables, 16 slots · flags: offsets-incomplete, rtti-vftables

> // cubeguide.h - cube placement guide wrappers (RTTI CCubeGuideWrapper, CNifCubeGuide, CKfmCubeGuide,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCubeGuideWrapper` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiPointer<NiNode>` | `node` |  |
| +0x20 | `MS2Ptr<CubeItemInfo>` | `item` |  |
| - | `int` | `pendingTexture` |  |
| +0x38 | `CString` | `asset` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNifCubeGuide` | - | `virtual ~CNifCubeGuide()` |

### Vftable `0x142eabcd8` · subobject +0x0 · 16 slots

COL `0x143288098` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410b2320` | `CNifCubeGuide::~CNifCubeGuide` | yes |
| 1 | `0x1410afbc0` | `CNifCubeGuide::vfunc_1` | - |
| 2 | `0x1410afd60` | `CNifCubeGuide::vfunc_2` | - |
| 3 | `0x1410afdb0` | `CNifCubeGuide::vfunc_3` | - |
| 4 | `0x1410afe00` | `CNifCubeGuide::vfunc_4` | - |
| 5 | `0x1410afe40` | `CNifCubeGuide::vfunc_5` | - |
| 6 | `0x1410b0200` | `CNifCubeGuide::vfunc_6` | - |
| 7 | `0x1410b0250` | `CNifCubeGuide::vfunc_7` | - |
| 8 | `0x1410afe90` | `CNifCubeGuide::vfunc_8` | - |
| 9 | `0x1410b0280` | `CNifCubeGuide::vfunc_9` | - |
| 10 | `0x1410b02c0` | `CNifCubeGuide::vfunc_10` | - |
| 11 | `0x1410b0460` | `CNifCubeGuide::vfunc_11` | - |
| 12 | `0x1410b0530` | `CNifCubeGuide::vfunc_12` | - |
| 13 | `0x1410b05a0` | `CNifCubeGuide::vfunc_13` | - |
| 14 | `0x1410b05f0` | `CNifCubeGuide::vfunc_14` | - |
| 15 | `0x1410b0630` | `CNifCubeGuide::vfunc_15` | - |

Vftable symbol(s): `??_7CNifCubeGuide@@6B@`

## CNifEffect

**class** · size 0xd8 (pin) · bases `CEffect` (source) · vftable `0x142f2d078` · source `src/ms2/client/ms2/nifeffectparam.h:131` · status full

RTTI `CNifEffect` · TD `0x143a8dcc0` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: offsets-incomplete, rtti-vftables

> // 0xd8 bytes. vftable 13 slots. dtor 0x141549620, ??_G 0x14154f6f0. RTTI "CNifEffect" 0x143ae1f08.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `bool` | `m_bSplit` | the model was split off<br>a parent (type 1 after<br>the duration) |
| - | `char` | `m_pad_31[7]` |  |
| +0x38 | `NiNodePtr` | `m_spTarget` | the node the effect<br>hangs on |
| +0x40 | `NiAVObjectPtr` | `m_spModel` | the attach model/bone<br>object |
| +0x48 | `NiTransform` | `m_kXform` | local transform (0x34) |
| - | `char` | `m_pad_7c[4]` |  |
| +0x80 | `NiNodePtr` | `m_spSplit` | plain NiNode created for<br>the split |
| +0x88 | `NiNodePtr` | `m_spRoot` | "Effect Root" EffectNode |
| +0x90 | `float` | `m_fFadeStart` |  |
| +0x94 | `float` | `m_fFadeTime` |  |
| +0x98 | `int` | `m_nLodLevel` |  |
| +0x9c | `float` | `m_fStartTime` |  |
| +0xa0 | `ATL::CAtlArray<`<br>`DuplicatedAlphaControllerPtr>` | `m_aAlphaCtrls` |  |
| +0xc0 | `efd::SmartPointer<`<br>`CEffectObject>` | `m_spEffectObject` | kfm effect object |
| +0xc8 | `MS2Ptr<`<br>`CNifEffectParam>` | `m_spParam` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNifEffect` | `0x141549620` | `virtual ~CNifEffect()` |
| 3 | own | `vfunc_3` | `0x1415496f0` | `virtual bool vfunc_3(const`<br>`CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 4 | own | `vfunc_4` | `0x14154acf0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x14154aef0` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x14154af40` | `virtual void vfunc_6(float`<br>`fFadeTime)` |
| 7 | own | `vfunc_7` | `0x14154b080` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x14154b160` | `virtual int vfunc_8(void* p)` |
| 9 | own | `vfunc_9` | `0x14154a7e0` | `virtual bool vfunc_9()` |
| 10 | own | `vfunc_10` | `0x14154b420` | `virtual void vfunc_10(bool`<br>`bVisible)` |
| 11 | own | `vfunc_11` | `0x14154b1b0` | `virtual int vfunc_11()` |
| 12 | own | `vfunc_12` | `0x14154f9d0` | `virtual int vfunc_12()` |

### Vftable `0x142f2d078` · subobject +0x0 · 13 slots

COL `0x1432a16d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14154f6f0` | `CNifEffect::~CNifEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14154f9f0` | `CNifEffect::GetRTTI` | - |
| 3 | `0x1415496f0` | `CNifEffect::vfunc_3` | yes |
| 4 | `0x14154acf0` | `CNifEffect::vfunc_4` | yes |
| 5 | `0x14154aef0` | `CNifEffect::vfunc_5` | yes |
| 6 | `0x14154af40` | `CNifEffect::vfunc_6` | yes |
| 7 | `0x14154b080` | `CNifEffect::vfunc_7` | yes |
| 8 | `0x14154b160` | `CNifEffect::vfunc_8` | yes |
| 9 | `0x14154a7e0` | `CNifEffect::vfunc_9` | yes |
| 10 | `0x14154b420` | `CNifEffect::vfunc_10` | yes |
| 11 | `0x14154b1b0` | `CNifEffect::vfunc_11` | yes |
| 12 | `0x14154f9d0` | `CNifEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CNifEffect@@6B@`

## CNifEffectParam

**class** · size 0xc0 (pin) · bases `CEffectParam` (source) · vftable `0x142f2d030` · source `src/ms2/client/ms2/nifeffectparam.h:61` · status partial

RTTI `CNifEffectParam` · TD `0x143a8dc98` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `CString` | `m_strFilePath` | "filePath" (relative<br>to "Effect") |
| +0x50 | `Vector3` | `m_ptTranslate` | <transform translate> |
| +0x5c | `Vector3` | `m_ptRotation` | <transform rotation><br>(degrees) |
| +0x68 | `float` | `m_fScale` | <transform scale> = 1 |
| +0x6c | `bool` | `m_bApplyNodeTransform` | <attachInfo<br>applyNodeTransform> |
| +0x6d | `bool` | `m_bOnGround` | <attachInfo onGround> |
| +0x6e | `bool` | `m_bUseLighting` | <attachInfo<br>useLighting> = true |
| +0x6f | `bool` | `m_bUseShadow` | <attachInfo useShadow> |
| +0x70 | `int` | `m_nAttachType` | <attachInfo<br>attachType>: 0 none, 1<br>Node, 2 Mesh, 3<br>WeaponL, 4 WeaponR |
| +0x78 | `CString` | `m_strParentNode` | <attachInfo<br>parentNode> |
| +0x80 | `Unk_LightUpdateBits` | `m_bitsUpdate` | <update<br>translate/rotation/scale>,<br>all set by default |
| +0x81 | `Unk_LightUpdateBits` | `m_bitsApply` | <applyNodeTransform<br>...>, set when the<br>element says false |
| +0x84 | `int` | `m_nMyReferCount` | "myReferCount" |
| +0x88 | `int` | `m_nOtherReferCount` | "otherReferCount" |
| +0x90 | `CString` | `m_strLerpType` | <lerp type> ("bird"<br>selects CBirdMovement) |
| +0x98 | `float` | `m_fMaxLength` | <lerp MaxLength> = 500 |
| +0x9c | `float` | `m_fMinLength` | <lerp MinLength> = 1 |
| +0xa0 | `float` | `m_fStep` | <lerp Step> = 0.01 |
| +0xa4 | `float` | `m_fVelocity` | <lerp Velocity> = 300 |
| +0xa8 | `bool` | `m_bNotForceStop` | "notForceStop" |
| +0xa9 | `bool` | `m_bOffFadeOut` | "offFadeOut" |
| +0xac | `float` | `m_fViewDistance` | "viewDistance" = -1 |
| +0xb0 | `bool` | `m_bBipedLoop` | "bipedLoop" |
| +0xb8 | `CString` | `m_strEffectObjectKfm` | "effectObjectKfmName" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNifEffectParam` | `0x14154f1c0` | `virtual ~CNifEffectParam(`<br>`) = default` |
| 1 | own | `vfunc_1` | `0x141548b90` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 2 | own | `vfunc_2` | `0x1415491c0` | `virtual bool vfunc_2()` |
| 3 | own | `vfunc_3` | `0x1415491f0` | `virtual bool vfunc_3()` |
| 4 | own | `vfunc_4` | `0x1415492a0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141549340` | `virtual bool vfunc_5(int`<br>`n)` |
| 6 | own | `vfunc_6` | `0x141549430` | `virtual CEffectPtr`<br>`vfunc_6()` |

### Vftable `0x142f2d030` · subobject +0x0 · 8 slots

COL `0x1432a1648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14154f750` | `CNifEffectParam::~CNifEffectParam` | yes |
| 1 | `0x141548b90` | `CNifEffectParam::vfunc_1` | yes |
| 2 | `0x1415491c0` | `CNifEffectParam::vfunc_2` | yes |
| 3 | `0x1415491f0` | `CNifEffectParam::vfunc_3` | yes |
| 4 | `0x1415492a0` | `CNifEffectParam::vfunc_4` | yes |
| 5 | `0x141549340` | `CNifEffectParam::vfunc_5` | yes |
| 6 | `0x141549430` | `CNifEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CNifEffectParam@@6B@`

## CNifLoadingService

**class** · size 0x108 (pin) · bases `efd::ISystemService`, `TSingleton<CNifLoadingService>` (source) · vftable `0x142f2e1a8` (base subobject) · source `src/ms2/client/ms2/nifeffectparam.h:394` · status partial

RTTI `CNifLoadingService` · TD `0x143a8de18` · 2 RTTI vftables, 17 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // efd system service (class id 0x06100011, RTTI "CNifLoadingService"): caches loaded nifs and textures by path and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`CNifLoadingService>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ATL::CRBMap<CString,`<br>`CCachedNifPtr>` | `m_mapNif` | path -> cached nif |
| +0x58 | `ATL::CRBMap<`<br>`Unk_NifTexKey,`<br>`CCachedTexturePtr>` | `m_mapTex` | (path, prefs) -><br>cached texture |
| +0x88 | `double` | `m_dLifetime` | seconds a skill nif /<br>texture stays cached =<br>120 |
| +0x90 | `double` | `m_dConfigLifetime` | override set by<br>SetLifetime |
| +0x98 | `std::map<CString,`<br>`TiXmlDocument>` | `m_mapWeightDoc` | sibling .xml of each<br>nif |
| +0xa8 | `PoolMap` | `m_mapMyPool` | clone rings of the<br>player's own effects |
| +0xb8 | `PoolMap` | `m_mapOtherPool` | clone rings of other<br>players' effects |
| +0xc8 | `int` | `m_bShutdown` |  |
| +0xcc | `int` | `m_bRefreshTextures` |  |
| +0xd0 | `Unk_IntervalTimer` | `m_kSweepTimer` |  |
| +0xd8 | `Unk_NifCounts` | `m_kNifCount` | per cache class |
| +0xf0 | `Unk_NifCounts` | `m_kTexCount` | per cache class |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNifLoadingService` | `0x141551a10` | `virtual`<br>`~CNifLoadingService()` |
| 1 | own | `GetDisplayName` | `0x141551ac0` | `virtual const char*`<br>`GetDisplayName()`<br>`const` |
| 2 | own | `OnPreInit` | `0x141555ce0` | `virtual efd::`<br>`SyncResult OnPreInit(`<br>`efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `OnInit` | `0x141555d60` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 4 | own | `OnTick` | `0x141555e60` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 5 | own | `OnShutdown` | `0x141555e90` | `virtual efd::`<br>`AsyncResult OnShutdown(`<br>`)` |

### Vftable `0x142f2e1a8` · subobject +0x0 · 16 slots

COL `0x1432a1a50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14155ce90` | `CNifLoadingService::DeleteThis` | - |
| 1 | `0x14155dca0` | `CNifLoadingService::IncRefCount` | - |
| 2 | `0x14155ce50` | `CNifLoadingService::DecRefCount` | - |
| 3 | `0x14155d980` | `CNifLoadingService::GetRefCount` | - |
| 4 | `0x141562e90` | `CNifLoadingService::TypeCast` | - |
| 5 | `0x141562e40` | `CNifLoadingService::TypeCast` | - |
| 6 | `0x14155d5a0` | `CNifLoadingService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14155c900` | `CNifLoadingService::~CNifLoadingService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x141555ce0` | `CNifLoadingService::OnPreInit` | yes |
| 12 | `0x141555d60` | `CNifLoadingService::OnInit` | yes |
| 13 | `0x141555e60` | `CNifLoadingService::OnTick` | yes |
| 14 | `0x141555e90` | `CNifLoadingService::OnShutdown` | yes |
| 15 | `0x141551ac0` | `CNifLoadingService::GetDisplayName` | yes |

### Vftable `0x142f2e230` · subobject +0x18 · 1 slots

COL `0x1432a1b60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14155c5a8` | `CNifLoadingService::~CNifLoadingService` | yes |

Vftable symbol(s): `??_7CNifLoadingService@@6BISystemService@efd@@@`, `??_7CNifLoadingService@@6B?$TSingleton@VCNifLoadingService@@@@@`

*Other unit-local views:* `src/ms2/client/ms2/statecoupleemotion.cpp:64`

## CNifModel

**class** · size 0x128 (pin) · bases `CEquipModel` (source) · vftable `0x142f2e518` · source `src/ms2/client/ms2/nifmodel.h:6` · status partial

RTTI `CNifModel` · TD `0x143a8df48` · 1 RTTI vftables, 33 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEquipModel` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x118 | `int` | `m_i118` | pending flag (set by FUN_141566cb0, cleared by<br>vfunc_19) |
| +0x11c | `int` | `m_i11c` | 1 when the owner's type is 2 (gated by DAT_143ae2b38) |
| +0x120 | `void*` | `m_p120` | the "FA_Skin" child |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 4 | own | `vfunc_4` | `0x141565700` | `virtual int vfunc_4(CString`<br>`strPath)` |
| 5 | own | `vfunc_5` | `0x141565880` | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | `0x1415658a0` | `virtual int vfunc_6()` |
| 7 | own | `vfunc_7` | `0x1415659e0` | `virtual int vfunc_7()` |
| 8 | own | `vfunc_8` | `0x141565ab0` | `virtual int vfunc_8()` |
| 9 | own | `vfunc_9` | `0x141565ac0` | `virtual int vfunc_9()` |
| 10 | own | `vfunc_10` | `0x141565ae0` | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | `0x141565cb0` | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | `0x141565eb0` | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | `0x141566110` | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | `0x1415665d0` | `virtual void* vfunc_14()` |
| 15 | own | `vfunc_15` | `0x1415664f0` | `virtual int vfunc_15()` |
| 16 | own | `vfunc_16` | `0x141566600` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x141566640` | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x141566890` | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1415668a0` | `virtual void vfunc_19(double`<br>`fTime)` |
| 28 | own | `vfunc_28` | `0x141566aa0` | `virtual void vfunc_28(void* pPos,`<br>`void* pMatrix3, float fScale)` |
| 29 | own | `vfunc_29` | `0x1415669c0` | `virtual void vfunc_29(void* pPos,`<br>`void* pRotDeg, float fScale)` |

### Vftable `0x142f2e518` · subobject +0x0 · 33 slots

COL `0x1432a1cb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141566d40` | `CNifModel::~CNifModel` | - |
| 1 | `0x141566d80` | `CNifModel::GetClassDesc` | - |
| 2 | `0x141566e40` | `CNifModel::TypeCast` | - |
| 3 | `0x141566e90` | `CNifModel::TypeCast` | - |
| 4 | `0x141565700` | `CNifModel::vfunc_4` | yes |
| 5 | `0x141565880` | `CNifModel::vfunc_5` | yes |
| 6 | `0x1415658a0` | `CNifModel::vfunc_6` | yes |
| 7 | `0x1415659e0` | `CNifModel::vfunc_7` | yes |
| 8 | `0x141565ab0` | `CNifModel::vfunc_8` | yes |
| 9 | `0x141565ac0` | `CNifModel::vfunc_9` | yes |
| 10 | `0x141565ae0` | `CNifModel::vfunc_10` | yes |
| 11 | `0x141565cb0` | `CNifModel::vfunc_11` | yes |
| 12 | `0x141565eb0` | `CNifModel::vfunc_12` | yes |
| 13 | `0x141566110` | `CNifModel::vfunc_13` | yes |
| 14 | `0x1415665d0` | `CNifModel::vfunc_14` | yes |
| 15 | `0x1415664f0` | `CNifModel::vfunc_15` | yes |
| 16 | `0x141566600` | `CNifModel::vfunc_16` | yes |
| 17 | `0x141566640` | `CNifModel::vfunc_17` | yes |
| 18 | `0x141566890` | `CNifModel::vfunc_18` | yes |
| 19 | `0x1415668a0` | `CNifModel::vfunc_19` | yes |
| 20 | `0x1411fff90` | `CEquipModel::vfunc_20` | yes |
| 21 | `0x1411fffc0` | `CEquipModel::vfunc_21` | yes |
| 22 | `0x1411fffe0` | `CEquipModel::vfunc_22` | yes |
| 23 | `0x141200010` | `CEquipModel::vfunc_23` | yes |
| 24 | `0x141200040` | `CEquipModel::vfunc_24` | yes |
| 25 | `0x141200070` | `CEquipModel::vfunc_25` | yes |
| 26 | `0x1412000a0` | `CEquipModel::vfunc_26` | yes |
| 27 | `0x141200190` | `CEquipModel::vfunc_27` | yes |
| 28 | `0x141566aa0` | `CNifModel::vfunc_28` | yes |
| 29 | `0x1415669c0` | `CNifModel::vfunc_29` | yes |
| 30 | `0x141200210` | `CEquipModel::vfunc_30` | yes |
| 31 | `0x141200b20` | `CEquipModel::vfunc_31` | yes |
| 32 | `0x141201750` | `CEquipModel::vfunc_32` | yes |

Vftable symbol(s): `??_7CNifModel@@6B@`

## CNiStreamLoadThread

**class** · size 0x140 (pin) · bases `CThread`, `TSingleton<CNiStreamLoadThread>` (source) · vftable `0x142f2e140` (base subobject) · source `src/ms2/client/ms2/nifeffectparam.h:202` · status partial

RTTI `CNiStreamLoadThread` · TD `0x143a8dce8` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, rtti-vftables

> // Background nif reader (RTTI "CNiStreamLoadThread", 0x178 bytes). Paths are queued with Enqueue (the worker loads

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`CNiStreamLoadThread>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nPause` |  |
| +0x28 | `HANDLE` | `m_hStop` | event, set to stop the<br>worker |
| +0x30 | `HANDLE` | `m_hWork` | semaphore, one count per<br>queued path |
| +0x38 | `int` | `m_nStop` |  |
| +0x40 | `CLockCriticalSection` | `m_kQueueLock` |  |
| +0x70 | `CLockCriticalSection` | `m_kDoneLock` |  |
| +0xa0 | `void*` | `m_pParam` | worker parameter |
| +0xa8 | `ATL::CRBMap<CString,`<br>`POSITION>` | `m_mapQueued` | path -> position in<br>m_lstQueue |
| +0xd8 | `ATL::CAtlList<CString>` | `m_lstQueue` | paths waiting to be read |
| +0x108 | `ATL::CRBMap<CString,`<br>`NiStream*>` | `m_mapDone` | finished streams |
| +0x138 | `NiPointer<`<br>`NiTexturePalette>` | `m_spPalette` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNiStreamLoadThread` | `0x141550af0` | `virtual`<br>`~CNiStreamLoadThread(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141550cf0` | `virtual unsigned`<br>`vfunc_1(void* pParam,`<br>`Unk_140659080&`<br>`kStartup)` |

### Vftable `0x142f2e140` · subobject +0x0 · 2 slots

COL `0x1432a1760` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14155c8c0` | `CNiStreamLoadThread::~CNiStreamLoadThread` | yes |
| 1 | `0x141550cf0` | `CNiStreamLoadThread::vfunc_1` | yes |

### Vftable `0x142f2e158` · subobject +0x18 · 1 slots

COL `0x1432a1860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14155c59c` | `CNiStreamLoadThread::~CNiStreamLoadThread` | yes |

Vftable symbol(s): `??_7CNiStreamLoadThread@@6BCThread@@@`, `??_7CNiStreamLoadThread@@6B?$TSingleton@VCNiStreamLoadThread@@@@@`

## CNMEventHandler

**class** · size 0x8 (comment) · vftable `0x142f43bc0` · source `src/ms2/client/ms2/nxman.h:14` · status full

RTTI `CNMEventHandler` · TD `0x143a918b0` · 1 RTTI vftables, 42 slots · 3 recovered slots · flags: no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1415cba80` | `virtual void vfunc_0(void* pMsg)` |
| 1 | own | `vfunc_1` | `0x1415cc350` | `virtual void vfunc_1(void* pParam)` |
| 2 | own | `vfunc_2` | `0x1415cc370` | `virtual void vfunc_2(void* pParam)` |

### Vftable `0x142f43bc0` · subobject +0x0 · 42 slots

COL `0x1432abec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415cba80` | `CNMEventHandler::vfunc_0` | yes |
| 1 | `0x1415cc350` | `CNMEventHandler::vfunc_1` | yes |
| 2 | `0x1415cc370` | `CNMEventHandler::vfunc_2` | yes |
| 3 | `0x1415cc390` | `CNMEventHandler::vfunc_3` | - |
| 4 | `0x1415cc3b0` | `CNMEventHandler::vfunc_4` | - |
| 5 | `0x1415cc3d0` | `CNMEventHandler::vfunc_5` | - |
| 6 | `0x1415cc3f0` | `CNMEventHandler::vfunc_6` | - |
| 7 | `0x1415cc410` | `CNMEventHandler::vfunc_7` | - |
| 8 | `0x1415cc430` | `CNMEventHandler::vfunc_8` | - |
| 9 | `0x1415cc450` | `CNMEventHandler::vfunc_9` | - |
| 10 | `0x1415cc470` | `CNMEventHandler::vfunc_10` | - |
| 11 | `0x1415cc490` | `CNMEventHandler::vfunc_11` | - |
| 12 | `0x1415cc4b0` | `CNMEventHandler::vfunc_12` | - |
| 13 | `0x1415cc4d0` | `CNMEventHandler::vfunc_13` | - |
| 14 | `0x1415cc4f0` | `CNMEventHandler::vfunc_14` | - |
| 15 | `0x1415cc510` | `CNMEventHandler::vfunc_15` | - |
| 16 | `0x1415cc530` | `CNMEventHandler::vfunc_16` | - |
| 17 | `0x1415cc550` | `CNMEventHandler::vfunc_17` | - |
| 18 | `0x1415cc570` | `CNMEventHandler::vfunc_18` | - |
| 19 | `0x1415cc590` | `CNMEventHandler::vfunc_19` | - |
| 20 | `0x1415cc5b0` | `CNMEventHandler::vfunc_20` | - |
| 21 | `0x1415cc5d0` | `CNMEventHandler::vfunc_21` | - |
| 22 | `0x1415cc5f0` | `CNMEventHandler::vfunc_22` | - |
| 23 | `0x1415cc610` | `CNMEventHandler::vfunc_23` | - |
| 24 | `0x1415cc630` | `CNMEventHandler::vfunc_24` | - |
| 25 | `0x1415cc650` | `CNMEventHandler::vfunc_25` | - |
| 26 | `0x1415cc670` | `CNMEventHandler::vfunc_26` | - |
| 27 | `0x1415cc690` | `CNMEventHandler::vfunc_27` | - |
| 28 | `0x1415cc6b0` | `CNMEventHandler::vfunc_28` | - |
| 29 | `0x1415cc6d0` | `CNMEventHandler::vfunc_29` | - |
| 30 | `0x1415cc6f0` | `CNMEventHandler::vfunc_30` | - |
| 31 | `0x1415cc710` | `CNMEventHandler::vfunc_31` | - |
| 32 | `0x1415cc730` | `CNMEventHandler::vfunc_32` | - |
| 33 | `0x1415cc750` | `CNMEventHandler::vfunc_33` | - |
| 34 | `0x1415cc770` | `CNMEventHandler::vfunc_34` | - |
| 35 | `0x1415cc790` | `CNMEventHandler::vfunc_35` | - |
| 36 | `0x1415cc7b0` | `CNMEventHandler::vfunc_36` | - |
| 37 | `0x1415cc7d0` | `CNMEventHandler::vfunc_37` | - |
| 38 | `0x1415cc7f0` | `CNMEventHandler::vfunc_38` | - |
| 39 | `0x1415cc810` | `CNMEventHandler::vfunc_39` | - |
| 40 | `0x1415cc830` | `CNMEventHandler::vfunc_40` | - |
| 41 | `0x1415cc850` | `CNMEventHandler::vfunc_41` | - |

Vftable symbol(s): `??_7CNMEventHandler@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1415c44c0.cpp:31`

## CNodeViewerDlg

**class** · size 0x150 (pin) · bases `CDialog` (source) · vftable `0x142e122b8` · source `src/ms2/client/ms2/nodeviewerdlg.h:19` · status partial

RTTI `CNodeViewerDlg` · TD `0x143a73178` · 1 RTTI vftables, 101 slots · flags: rtti-vftables

> // nodeviewerdlg.h - CNodeViewerDlg (RTTI .?AVCNodeViewerDlg@@): the tool dialog (resource 0x9f) that shows the scene-graph

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDialog` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x138 | `CString` | `m_strNode` |  |
| +0x140 | `CString` | `m_strInput` | (DDX edit 0x4e2) |
| +0x148 | `NiNodePtr` | `m_node` | the marker node |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNodeViewerDlg` | `0x140c7ef70` | `virtual ~CNodeViewerDlg(`<br>`)` |
| 66 | own | `DoDataExchange` | - | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |
| 96 | own | `OnInitDialog` | - | `virtual BOOL OnInitDialog(`<br>`)` |

### Vftable `0x142e122b8` · subobject +0x0 · 101 slots

COL `0x14326a2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c7eea0` | `CNodeViewerDlg::GetRuntimeClass` | - |
| 1 | `0x140c7fb70` | `CNodeViewerDlg::~CNodeViewerDlg` | yes |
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
| 12 | `0x140c7f420` | `CNodeViewerDlg::GetMessageMap` | - |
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
| 66 | `0x140c7f440` | `CNodeViewerDlg::DoDataExchange` | yes |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748b4a` | `FUN_142748b4a` | - |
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
| 96 | `0x140c7f490` | `CNodeViewerDlg::OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

Vftable symbol(s): `??_7CNodeViewerDlg@@6B@`

## CNPCRotationOverrider

**class** · size 0x20 (pin) · bases `NiRefObject` (source) · vftable `0x142f43728` · source `src/ms2/client/ms2/npcrotationoverrider.h:9` · status partial

RTTI `CNPCRotationOverrider` · TD `0x143a91860` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // npcrotationoverrider.h - CNPCRotationOverrider (RTTI .?AVCNPCRotationOverrider@@, base NiRefObject, 0x20 bytes): turns

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `float` | `m_fFrom` | the yaw the turn starts at |
| +0x14 | `float` | `m_fTo` | the yaw it ends at |
| +0x18 | `float` | `m_fDuration` | seconds |
| +0x1c | `float` | `m_fElapsed` | seconds |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNPCRotationOverrider` | `0x14160c2f0` | `virtual`<br>`~CNPCRotationOverrider(`<br>`)` |

### Vftable `0x142f43728` · subobject +0x0 · 2 slots

COL `0x1432abdc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14160c670` | `CNPCRotationOverrider::~CNPCRotationOverrider` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7CNPCRotationOverrider@@6B@`

## CNpcShopMeratItemCli

**class** · size 0x48 (pin) · bases `CNpcShopMeratItemBase` (source) · vftable `0x142e36bb8` · source `src/ms2/client/ms2/npcshopproductbase.h:114` · status partial

RTTI `CNpcShopMeratItemCli` · TD `0x143a77c08` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNpcShopMeratItemBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `MS2Ptr<CItem>` | `m_30` |  |
| +0x40 | `int` | `m_40` | product type |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNpcShopMeratItemCli` | `0x140db8980` | `virtual`<br>`~CNpcShopMeratItemCli(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140db8a00` | `virtual void vfunc_2(`<br>`CInPacket* pIn)` |

### Vftable `0x142e36bb8` · subobject +0x0 · 4 slots

COL `0x143273868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db8c00` | `CNpcShopMeratItemCli::~CNpcShopMeratItemCli` | yes |
| 1 | `0x140db89e0` | `CNpcShopMeratItemCli::vfunc_1` | - |
| 2 | `0x140db8a00` | `CNpcShopMeratItemCli::vfunc_2` | yes |
| 3 | `0x1406f2470` | `CNpcShopMeratItemBase::vfunc_3` | yes |

Vftable symbol(s): `??_7CNpcShopMeratItemCli@@6B@`

## CNpcShopProductBase

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142e36b58` · source `src/ms2/client/ms2/npcshopproductbase.h:25` · status partial

RTTI `CNpcShopProductBase` · TD `0x143a77b78` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

> // npcshopproductbase.h - the client NPC shop products (RTTI .?AVCNpcShopProductBase@@ 0x50 bytes, .?AVCNpcShopProductCli@@

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | serial id |
| +0x1c | `int` | `m_1c` | product type |
| +0x20 | `ATL::CAtlArray<CString>` | `m_20` | categories (split from the tag<br>text) |
| +0x40 | `MS2Ptr<CItem>` | `m_40` | the item |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNpcShopProductBase` | `0x140db5cd0` | `virtual`<br>`~CNpcShopProductBase(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140db5f20` | `virtual int vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140db5f40` | `virtual int vfunc_2(`<br>`)` |

### Vftable `0x142e36b58` · subobject +0x0 · 3 slots

COL `0x1432736d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db8c40` | `CNpcShopProductBase::~CNpcShopProductBase` | yes |
| 1 | `0x140db5f20` | `CNpcShopProductBase::vfunc_1` | yes |
| 2 | `0x140db5f40` | `CNpcShopProductBase::vfunc_2` | yes |

Vftable symbol(s): `??_7CNpcShopProductBase@@6B@`

*Other unit-local views:* `src/ms2/placeholder/cnpcshopproductbase.h:6`

## CNpcShopProductCli

**class** · size 0xe8 (pin) · bases `CNpcShopProductBase` (source) · vftable `0x142e36b78` · source `src/ms2/client/ms2/npcshopproductbase.h:48` · status partial

RTTI `CNpcShopProductBase` · TD `0x143a77ba8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

> // npcshopproductbase.h - the client NPC shop products (RTTI .?AVCNpcShopProductBase@@ 0x50 bytes, .?AVCNpcShopProductCli@@

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNpcShopProductBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `int m_50, m_54, m_58, m_5c,`<br>`m_60, m_64, m_68,` | `m_6c` |  |
| +0x70 | `int m_70, m_74, m_78, m_7c,`<br>`m_80, m_84, m_88, m_8c,` | `m_90` |  |
| +0x94 | `int` | `m_94` |  |
| +0x98 | `CString` | `m_98` | the price tag |
| +0xa0 | `__int64` | `m_a0` | sale price |
| +0xa8 | `__int64` | `m_a8` | original price |
| +0xb0 | `CString` | `m_b0` | the category text |
| +0xb8 | `unsigned` | `m_b8` | pack size |
| +0xbc | `int` | `m_bc` |  |
| +0xc0 | `int` | `m_c0` |  |
| +0xc4 | `unsigned char` | `m_c4` |  |
| +0xc8 | `MS2SvrPtr<CNpcShopBuyPeriod>` | `m_c8` | the buy period |
| +0xd8 | `Unk_ShopLifeRef` | `m_d8` | the item life<br>(NpcShopItemLife) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNpcShopProductCli` | `0x140db6120` | `virtual`<br>`~CNpcShopProductCli()` |

### Vftable `0x142e36b78` · subobject +0x0 · 3 slots

COL `0x143273758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db8c80` | `CNpcShopProductCli::~CNpcShopProductCli` | yes |
| 1 | `0x140db8d00` | `CNpcShopProductCli::vfunc_1` | - |
| 2 | `0x140db8d40` | `CNpcShopProductCli::vfunc_2` | - |

Vftable symbol(s): `??_7CNpcShopProductCli@@6B@`

## CNpcShopProductNewCli

**class** · size 0x98 (pin) · bases `CNpcShopProductBase` (source) · vftable `0x142e36b98` · source `src/ms2/client/ms2/npcshopproductbase.h:101` · status full

RTTI `CNpcShopProductNewCli` · TD `0x143a77bd8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNpcShopProductBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `CNpcShopItemNew` | `m_item` |  |

### Vftable `0x142e36b98` · subobject +0x0 · 3 slots

COL `0x1432737e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db8cc0` | `CNpcShopProductNewCli::~CNpcShopProductNewCli` | - |
| 1 | `0x140db8d20` | `CNpcShopProductNewCli::vfunc_1` | - |
| 2 | `0x140db8d60` | `CNpcShopProductNewCli::vfunc_2` | - |

Vftable symbol(s): `??_7CNpcShopProductNewCli@@6B@`

## CNPSMan

**class** · size 0x38 (pin) · bases `TSingleton<CNPSMan>` (source) · vftable `0x142e36e00` · source `src/ms2/client/ms2/npsman.h:24` · status partial

RTTI `CNPSMan` · TD `0x143a77c38` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // npsman.h - CNPSMan (RTTI .?AVCNPSMan@@, 0x38 bytes, base TSingleton<class CNPSMan> at +0): the Nexon NPS survey

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CNPSMan>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `__int64` | `m_hPlayer` |  |
| +0x10 | `int` | `m_nMode` |  |
| +0x18 | `CStringW` | `m_str18` |  |
| +0x20 | `CStringW` | `m_str20` |  |
| +0x28 | `CStringA` | `m_strSurveyUrl` |  |
| +0x30 | `bool` | `m_bArmed` |  |
| +0x31 | `bool` | `m_bShown` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNPSMan` | `0x140db8e30` | `virtual ~CNPSMan()` |

### Vftable `0x142e36e00` · subobject +0x0 · 1 slots

COL `0x1432738f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db9230` | `CNPSMan::~CNPSMan` | yes |

Vftable symbol(s): `??_7CNPSMan@@6B@`

*Other unit-local views:* `src/ms2/placeholder/cnpsman.h:22`

## CNurturingCubeObject

**class** · size 0x1f0 (pin) · bases `CFunctionCubeObject` (source) · vftable `0x142ec5090` (base subobject) · source `src/ms2/client/ms2/functioncubeobject.h:392` · status partial

RTTI `CNurturingCubeObject` · TD `0x143a84748` · 2 RTTI vftables, 22 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CFunctionCubeObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CGlobalKeyTextCallback` | 24 | -1 | 0 | 1 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 24 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `int` | `m_bNear` |  |
| +0xb4 | `int` | `m_bNotice` | a notice may be shown |
| +0xb8 | `__int64` | `m_nTime` | timestamp of the last<br>feeding |
| +0xc0 | `__int64` | `m_nC0` |  |
| - | `char` | `m_pad_c8[8]` |  |
| +0xd0 | `egf::EntityPtr` | `m_entPet` |  |
| +0xd8 | `efd::SmartPointer<`<br>`CubeSpawnObject>` | `m_spPet` |  |
| +0xe0 | `__int64` | `m_nE0` |  |
| +0xe8 | `__int64` | `m_nE8` |  |
| +0xf0 | `unsigned short` | `m_nLevel` |  |
| +0xf2 | `unsigned short` | `m_nMaxLevel` |  |
| +0xf4 | `unsigned` | `m_nF4` |  |
| +0xf8 | `CObjectData::Nurturing` | `m_obj` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNurturingCubeObject` | `0x14122b1f0` | `virtual`<br>`~CNurturingCubeObject(`<br>`)` |
| 1 | own | `vfunc_1` | `0x14122b2e0` | `virtual void vfunc_1(`<br>`Unk_FcMsg* pMsg)` |
| 2 | own | `vfunc_2` | `0x14122b6e0` | `virtual int vfunc_2(`<br>`Unk_Entity* pEntity,`<br>`const Unk_FcRow* pRow,`<br>`int nCubeId, __int64`<br>`nArg, CubeItemInfo*`<br>`pItem)` |
| 3 | own | `vfunc_3` | `0x14122b870` | `virtual void vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x14122b9f0` | `virtual void vfunc_5(`<br>`float fZ)` |
| 6 | own | `vfunc_6` | `0x14122bab0` | `virtual CStringW`<br>`vfunc_6()` |
| 7 | own | `vfunc_7` | `0x14122bbe0` | `virtual CStringW`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | `0x14122bc30` | `virtual void vfunc_8(`<br>`CString str)` |
| 14 | own | `vfunc_14` | `0x14122b530` | `virtual void vfunc_14(`<br>`MS2Ptr<`<br>`Unk_FcStateMsg> sp)` |

### Vftable `0x142ec5090` · subobject +0x0 · 16 slots

COL `0x14328cf88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e280` | `CNurturingCubeObject::~CNurturingCubeObject` | yes |
| 1 | `0x14122b2e0` | `CNurturingCubeObject::vfunc_1` | yes |
| 2 | `0x14122b6e0` | `CNurturingCubeObject::vfunc_2` | yes |
| 3 | `0x14122b870` | `CNurturingCubeObject::vfunc_3` | yes |
| 4 | `0x141226310` | `CFunctionCubeObject::vfunc_4` | yes |
| 5 | `0x14122b9f0` | `CNurturingCubeObject::vfunc_5` | yes |
| 6 | `0x14122bab0` | `CNurturingCubeObject::vfunc_6` | yes |
| 7 | `0x14122bbe0` | `CNurturingCubeObject::vfunc_7` | yes |
| 8 | `0x14122bc30` | `CNurturingCubeObject::vfunc_8` | yes |
| 9 | `0x1412266c0` | `CFunctionCubeObject::vfunc_9` | yes |
| 10 | `0x141226730` | `CFunctionCubeObject::vfunc_10` | yes |
| 11 | `0x141226950` | `CFunctionCubeObject::vfunc_11` | yes |
| 12 | `0x141226a90` | `CFunctionCubeObject::vfunc_12` | yes |
| 13 | `0x14122e7a0` | `CFunctionCubeObject::vfunc_13` | yes |
| 14 | `0x14122b530` | `CNurturingCubeObject::vfunc_14` | yes |
| 15 | `0x141226f30` | `CFunctionCubeObject::vfunc_15` | yes |

### Vftable `0x142ec5118` · subobject +0x18 · 6 slots

COL `0x14328d020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e130` | `CNurturingCubeObject::~CNurturingCubeObject` | yes |
| 1 | `0x140997f20` | `CGlobalKeyTextCallback::AnimActivated` | yes |
| 2 | `0x140997f40` | `CGlobalKeyTextCallback::AnimDeactivated` | yes |
| 3 | `0x140997f60` | `CGlobalKeyTextCallback::AnimCompleted` | yes |
| 4 | `0x140997f80` | `CGlobalKeyTextCallback::TextKeyEvent` | yes |
| 5 | `0x141226d70` | `CFunctionCubeObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CNurturingCubeObject@@6BCPtred@@@`, `??_7CNurturingCubeObject@@6BCGlobalKeyTextCallback@@@`

## CNXMan

**class** · size 0xc8 (pin) · bases `TSingleton<CNXMan>` (source) · vftable `0x142f43e80` · source `src/ms2/client/ms2/nxman.h:32` · status partial

RTTI `CNXMan` · TD `0x143a91908` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CNXMan>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_08` |  |
| +0x0c | `int` | `m_0c` |  |
| +0x10 | `int` | `m_10` |  |
| +0x14 | `int` | `m_nGameCode` |  |
| +0x18 | `CString` | `m_str18` | game-log URL |
| +0x20 | `HWND` | `m_hWnd` |  |
| +0x28 | `CPlatformEventHandler` | `m_eventHandler` |  |
| +0x30 | `int` | `m_30` | connected |
| +0x38 | `CString` | `m_38` |  |
| +0x40 | `CString` | `m_40` |  |
| +0x48 | `CString` | `m_48` |  |
| +0x50 | `CString` | `m_50` |  |
| +0x58 | `CString` | `m_58` |  |
| +0x60 | `std::wstring` | `m_60` |  |
| +0x80 | `CString` | `m_80` |  |
| +0x88 | `int` | `m_88` | last HTTP status |
| +0x90 | `CString` | `m_90` |  |
| +0x98 | `CString` | `m_98` |  |
| +0xa0 | `ATL::CAtlArray<void*>` | `m_a0` |  |
| +0xc0 | `CString` | `m_c0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CNXMan` | - | `virtual ~CNXMan()` |

### Vftable `0x142f43e80` · subobject +0x0 · 1 slots

COL `0x1432abfc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14160f980` | `CNXMan::~CNXMan` | yes |

Vftable symbol(s): `??_7CNXMan@@6B@`

## ColorPerspectiveRenderStep

**class** · size 0xc0 (scan) · bases `ReloadablePostProcess` (source) · vftable `0x142f4fa70` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:228` · status partial

RTTI `ColorPerspectiveRenderStep` · TD `0x143a92f88` · 1 RTTI vftables, 24 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ReloadablePostProcess` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `PostProcessEffect` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0xb8 | `efd::SmartPointer<NiRenderedTexture>` | `m_b8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetRTTI` | `0x14169f850` | `virtual const NiRTTI* GetRTTI()`<br>`const` |
| 15 | own | `vfunc_15` | `0x14169f460` | `virtual bool vfunc_15(unsigned`<br>`int a, void* b)` |
| 23 | own | `vfunc_23` | `0x14169f500` | `virtual bool vfunc_23()` |

### Vftable `0x142f4fa70` · subobject +0x0 · 24 slots

COL `0x1432af1d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14169f780` | `ColorPerspectiveRenderStep::`<br>`~ColorPerspectiveRenderStep` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14169f850` | `ColorPerspectiveRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x141626ab0` | `ReloadablePostProcess::vfunc_13` | yes |
| 14 | `0x141626aa0` | `ReloadablePostProcess::vfunc_14` | yes |
| 15 | `0x14169f460` | `ColorPerspectiveRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x1416a2c60` | `ReloadablePostProcess::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |
| 23 | `0x14169f500` | `ColorPerspectiveRenderStep::vfunc_23` | yes |

Vftable symbol(s): `??_7ColorPerspectiveRenderStep@@6B@`

## ColumnMap

**class** · size unknown · bases `ColumnMapBase` (source) · vftable unknown · source `src/ms2/client/ms2/raindroponcubeemitter.h:46` · status partial

flags: size-unknown, no-fields

## CommonEffectDummy

**class** · size 0x20 (pin) · bases `TSingleton<CommonEffectDummy>`, `CValidData<CommonEffectDummy>` (source) · vftable `0x142dc66e0` (base subobject) · source `src/ms2/client/ms2/commoneffectdummy.h:12` · status full

RTTI `name` · TD `0x143a6aaa0` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // commoneffectdummy.h - CommonEffectDummy (RTTI name): the shared effect dummy table read from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CommonEffectDummy>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`CommonEffectDummy>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `GroupPtr` | `m_pGroup` |  |

### Vftable `0x142dc66e0` · subobject +0x0 · 1 slots

COL `0x143259658` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a40680` | `CommonEffectDummy::~CommonEffectDummy` | - |

### Vftable `0x142dc66f0` · subobject +0x8 · 1 slots

COL `0x1432597a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a405f0` | `CommonEffectDummy::~CommonEffectDummy` | - |

Vftable symbol(s): `??_7CommonEffectDummy@@6B?$TSingleton@VCommonEffectDummy@@@@@`, `??_7CommonEffectDummy@@6B?$CValidData@VCommonEffectDummy@@@@@`

## COrbMovement

**class** · size 0x60 (pin) · bases `INodeMovement` (source) · vftable `0x142f45cf8` · source `src/ms2/client/ms2/orbmovement.h:36` · status partial

RTTI `INodeMovement` · TD `0x143a91c60` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

> // orbmovement.h - the effect node movements (RTTI .?AVINodeMovement@@ 0x60 bytes vftable 0x142f45cd8, COrbMovement,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `INodeMovement` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~COrbMovement` | `0x141625520` | `virtual ~COrbMovement()` |
| 1 | own | `vfunc_1` | `0x141625550` | `virtual INodeMovement*`<br>`vfunc_1() const` |
| 2 | own | `vfunc_2` | `0x1416255c0` | `virtual NiTransform vfunc_2(`<br>`double dTime, const`<br>`NiTransform& kTarget)` |

### Vftable `0x142f45cf8` · subobject +0x0 · 3 slots

COL `0x1432acba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416262b0` | `COrbMovement::~COrbMovement` | yes |
| 1 | `0x141625550` | `COrbMovement::vfunc_1` | yes |
| 2 | `0x1416255c0` | `COrbMovement::vfunc_2` | yes |

Vftable symbol(s): `??_7COrbMovement@@6B@`

## CostumeManager

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142ddae40` · source `src/ms2/client/ms2/costumemanager.h:39` · status partial

RTTI `CostumeManager` · TD `0x143a6cf40` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CostumeManager (RTTI .?AVCostumeManager@@, 0x58 bytes, CPtred-derived, one vftable slot): puts the items of a

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `AvatarPC*` | `m_pOwner` |  |
| +0x20 | `int` | `m_nCostumeId` | the set worn now |
| +0x28 | `ATL::CAtlList<MS2Ptr<CItem> >` | `m_items` | the created items |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CostumeManager` | `0x140b1d320` | `virtual ~CostumeManager(`<br>`)` |

### Vftable `0x142ddae40` · subobject +0x0 · 1 slots

COL `0x14325ed50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b1d9f0` | `CostumeManager::~CostumeManager` | yes |

Vftable symbol(s): `??_7CostumeManager@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

