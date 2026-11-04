# Client gameplay (src/ms2/client/ms2) (C - G)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 113 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CTarget2DCameraMode

**class** · size 0xe0 (pin) · bases `CCameraMode` (source) · vftable `0x142f82360` · source `src/ms2/client/ms2/target2dcameramode.h:22` · status partial

RTTI `CTarget2DCameraMode` · TD `0x143a96fe8` · 1 RTTI vftables, 38 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `Vector3` | `m_78` | target position |
| +0x84 | `float` | `m_84` | zoom speed |
| +0x88 | `int` | `m_88` | zooming |
| +0x8c | `Vector3` | `m_8c` | eye offset |
| +0x98 | `float` | `m_98` | wanted distance |
| +0x9c | `float` | `m_9c` | pose follow speed (from the config) |
| +0xa0 | `float` | `m_a0` | current follow speed |
| +0xa4 | `float` | `m_a4` | follow acceleration |
| +0xa8 | `Unk_Target2DPose` | `m_a8` | shown pose |
| +0xc0 | `Unk_Target2DPose` | `m_c0` | wanted pose |
| +0xd8 | `int` | `m_d8` | shown pose valid |
| +0xdc | `int` | `m_dc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTarget2DCameraMode` | `0x141837b00` | `virtual`<br>`~CTarget2DCameraMode(`<br>`)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`Vector3 pt)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`Vector3 pt)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`int n)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(`<br>`)` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10(`<br>`)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(`<br>`float f, int n)` |
| 22 | own | `vfunc_22` | - | `virtual float`<br>`vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual float`<br>`vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 25 | own | `vfunc_25` | - | `virtual`<br>`Unk_CameraTargetEntity*`<br>`vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual Vector3`<br>`vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual float`<br>`vfunc_27()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29(`<br>`float f1, float f2,`<br>`float f3)` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37(`<br>`)` |

### Vftable `0x142f82360` · subobject +0x0 · 38 slots

COL `0x1432b9c40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141839e70` | `CTarget2DCameraMode::~CTarget2DCameraMode` | yes |
| 1 | `0x141839eb0` | `CTarget2DCameraMode::vfunc_1` | - |
| 2 | `0x141839ec0` | `CTarget2DCameraMode::vfunc_2` | - |
| 3 | `0x141838ee0` | `CTarget2DCameraMode::vfunc_3` | yes |
| 4 | `0x141838f70` | `CTarget2DCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x141838980` | `CTarget2DCameraMode::vfunc_6` | yes |
| 7 | `0x140afd740` | `CCameraMode::vfunc_7` | yes |
| 8 | `0x141837b30` | `CTarget2DCameraMode::vfunc_8` | yes |
| 9 | `0x141838680` | `CTarget2DCameraMode::vfunc_9` | yes |
| 10 | `0x141838df0` | `CTarget2DCameraMode::vfunc_10` | yes |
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
| 21 | `0x141839000` | `CTarget2DCameraMode::vfunc_21` | yes |
| 22 | `0x141838a40` | `CTarget2DCameraMode::vfunc_22` | yes |
| 23 | `0x141838a60` | `CTarget2DCameraMode::vfunc_23` | yes |
| 24 | `0x141838ab0` | `CTarget2DCameraMode::vfunc_24` | yes |
| 25 | `0x141838a80` | `CTarget2DCameraMode::vfunc_25` | yes |
| 26 | `0x141838d70` | `CTarget2DCameraMode::vfunc_26` | yes |
| 27 | `0x141838e40` | `CTarget2DCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x141839980` | `CTarget2DCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x140afe2c0` | `CCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x140afe350` | `CCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140afe360` | `CCameraMode::vfunc_35` | yes |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x1418397f0` | `CTarget2DCameraMode::vfunc_37` | yes |

Vftable symbol(s): `??_7CTarget2DCameraMode@@6B@`

## CTargetCameraMode

**class** · size 0x108 (pin) · bases `CCameraMode` (source) · vftable `0x142f82580` · source `src/ms2/client/ms2/targetcameramode.h:21` · status full

RTTI `CTargetCameraMode` · TD `0x143a6a9b8` · 1 RTTI vftables, 40 slots · 40 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `Vector3` | `m_78` | target position |
| +0x84 | `float` | `m_84` | zoom speed |
| +0x88 | `int` | `m_88` |  |
| +0x8c | `Vector3` | `m_8c` | eye offset |
| +0x98 | `float` | `m_98` | wanted distance |
| - | `float` | `m_9c` |  |
| - | `float` | `m_a0` |  |
| - | `float` | `m_a4` |  |
| - | `float` | `m_a8` |  |
| +0xac | `float` | `m_ac` | (ctor 40) |
| - | `float` | `m_b0` |  |
| - | `float` | `m_b4` |  |
| +0xb8 | `float` | `m_b8` | (ctor 1) |
| - | `int` | `m_bc` |  |
| +0xc0 | `Unk_CameraPose` | `m_c0` | current pose |
| +0xd8 | `Unk_CameraPose` | `m_d8` | target pose |
| - | `int` | `m_f0` |  |
| - | `int` | `m_f4` |  |
| - | `int` | `m_f8` |  |
| - | `int` | `m_fc` |  |
| +0x100 | `float` | `m_100` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTargetCameraMode` | `0x14183a230` | `virtual`<br>`~CTargetCameraMode()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`Vector3 pt)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`Vector3 pt)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`int n)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10(`<br>`)` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(`<br>`float f)` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(`<br>`float fDegree)` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16(`<br>`float f)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(`<br>`float f, int n)` |
| 22 | own | `vfunc_22` | - | `virtual float vfunc_22(`<br>`)` |
| 23 | own | `vfunc_23` | - | `virtual float vfunc_23(`<br>`)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 25 | own | `vfunc_25` | - | `virtual`<br>`Unk_CameraTargetEntity*`<br>`vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual Vector3`<br>`vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual float vfunc_27(`<br>`)` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29(`<br>`float f1, float f2, float`<br>`f3)` |
| 31 | own | `vfunc_31` | - | `virtual BOOL vfunc_31(`<br>`)` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33(`<br>`)` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37(`<br>`)` |
| 38 | own | `vfunc_38` | - | `virtual BOOL vfunc_38(`<br>`Vector3 ptPos, Vector3`<br>`ptRot)` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39(`<br>`double fTime)` |

### Vftable `0x142f82580` · subobject +0x0 · 40 slots

COL `0x1432b9cc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14183e0e0` | `CTargetCameraMode::~CTargetCameraMode` | yes |
| 1 | `0x14183e120` | `CTargetCameraMode::vfunc_1` | - |
| 2 | `0x140a4e620` | `CLocalTargetCameraMode::vfunc_2` | - |
| 3 | `0x14183bcd0` | `CTargetCameraMode::vfunc_3` | yes |
| 4 | `0x14183bd60` | `CTargetCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x14183a260` | `CTargetCameraMode::vfunc_6` | yes |
| 7 | `0x14183a510` | `CTargetCameraMode::vfunc_7` | yes |
| 8 | `0x14183a560` | `CTargetCameraMode::vfunc_8` | yes |
| 9 | `0x14183b270` | `CTargetCameraMode::vfunc_9` | yes |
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
| 24 | `0x14183b630` | `CTargetCameraMode::vfunc_24` | yes |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x14183bc30` | `CTargetCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x14183d970` | `CTargetCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x14183cd00` | `CTargetCameraMode::vfunc_37` | yes |
| 38 | `0x14183cec0` | `CTargetCameraMode::vfunc_38` | yes |
| 39 | `0x14183da00` | `CTargetCameraMode::vfunc_39` | yes |

Vftable symbol(s): `??_7CTargetCameraMode@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_14108e1e0_npcactorandvibrate.cpp:381`

## CTargetLookCenterCameraMode

**class** · size 0x140 (pin) · bases `CTargetCameraMode` (source) · vftable `0x142dc7748` · source `src/ms2/client/ms2/targetlookcentercameramode.h:24` · status full

RTTI `CTargetLookCenterCameraMode` · TD `0x143a6ac68` · 1 RTTI vftables, 40 slots · 40 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CTargetCameraMode` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x108 | `int` | `m_108` | (not written) |
| +0x10c | `float` | `m_10c` | rotation interpolate speed (ctor 100) |
| +0x110 | `bool` | `m_110` | a centre is set |
| +0x114 | `Vector3` | `m_114` | centre |
| +0x120 | `float` | `m_120` | inner radius |
| +0x124 | `float` | `m_124` | outer radius |
| +0x128 | `float` | `m_128` | fixed yaw |
| +0x12c | `bool` | `m_12c` |  |
| +0x12d | `bool` | `m_12d` | use the fixed yaw |
| +0x130 | `unsigned int` | `m_130` | yaw lock start tick |
| +0x134 | `unsigned int` | `m_134` | yaw lock duration (ctor 1500) |
| +0x138 | `float` | `m_138` | (ctor 0.03) |
| +0x13c | `float` | `m_13c` | previous yaw |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTargetLookCenterCameraMode` | `0x140a4c5e0` | `virtual`<br>`~CTargetLookCenterCameraMode(`<br>`)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`Vector3 pt)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`Vector3 pt)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`int n)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(`<br>`)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 31 | own | `vfunc_31` | - | `virtual BOOL vfunc_31(`<br>`)` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39(`<br>`double fTime)` |

### Vftable `0x142dc7748` · subobject +0x0 · 40 slots

COL `0x143259b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a4e5d0` | `CTargetLookCenterCameraMode::`<br>`~CTargetLookCenterCameraMode` | yes |
| 1 | `0x140a4e610` | `CTargetLookCenterCameraMode::vfunc_1` | - |
| 2 | `0x140a4e620` | `CLocalTargetCameraMode::vfunc_2` | - |
| 3 | `0x140a4dfd0` | `CTargetLookCenterCameraMode::vfunc_3` | yes |
| 4 | `0x140a4e050` | `CTargetLookCenterCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x140a4c610` | `CTargetLookCenterCameraMode::vfunc_6` | yes |
| 7 | `0x14183a510` | `CTargetCameraMode::vfunc_7` | yes |
| 8 | `0x140a4c660` | `CTargetLookCenterCameraMode::vfunc_8` | yes |
| 9 | `0x140a4c640` | `CTargetLookCenterCameraMode::vfunc_9` | yes |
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
| 24 | `0x140a4d380` | `CTargetLookCenterCameraMode::vfunc_24` | yes |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x14183bc30` | `CTargetCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x140947930` | `CCameraMode::vfunc_30` | - |
| 31 | `0x140a4d320` | `CTargetLookCenterCameraMode::vfunc_31` | yes |
| 32 | `0x140afe320` | `CCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x14183cd00` | `CTargetCameraMode::vfunc_37` | yes |
| 38 | `0x14183cec0` | `CTargetCameraMode::vfunc_38` | yes |
| 39 | `0x140a4da10` | `CTargetLookCenterCameraMode::vfunc_39` | yes |

Vftable symbol(s): `??_7CTargetLookCenterCameraMode@@6B@`

## CTextureAnimation

**class** · size 0x88 (pin) · bases `CPtred` (source) · vftable `0x142f839a0` · source `src/ms2/client/ms2/textureanimationdata.h:71` · status partial

RTTI `CTextureAnimation` · TD `0x143a970a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // 0x88 bytes, RTTI .?AVCTextureAnimation@@. The player of a CTextureAnimationData on a character (PCBase +0x638).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PCBase*` | `m_pOwner` |  |
| +0x20 | `MS2Ptr<`<br>`CTextureAnimationData>` | `m_spData` |  |
| +0x30 | `std::vector<efd::`<br>`SmartPointer<NiTexture>>` | `m_vecBase` | base texture per frame<br>(lazy) |
| +0x48 | `std::vector<efd::`<br>`SmartPointer<NiTexture>>` | `m_vecMap` | control texture per frame<br>(lazy) |
| +0x60 | `CString` | `m_strDir` | texture directory |
| +0x68 | `int` | `m_nFrame` | shown frame (-1: none) |
| +0x6c | `int` | `m_nState` | 0 idle, 1 loading, 2<br>playing |
| +0x70 | `int` | `m_nTime` | clock (ms) |
| +0x78 | `NiPointer<class`<br>`TextureLayer>` | `m_spLayer` |  |
| +0x80 | `Unk_PickMeshPtr` | `m_spNode` | target node |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTextureAnimation` | `0x1418483e0` | `virtual`<br>`~CTextureAnimation()` |

### Vftable `0x142f839a0` · subobject +0x0 · 1 slots

COL `0x1432b9e78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14184a050` | `CTextureAnimation::~CTextureAnimation` | yes |

Vftable symbol(s): `??_7CTextureAnimation@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:218`

## CTextureAnimationData

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142f83990` · source `src/ms2/client/ms2/textureanimationdata.h:49` · status partial

RTTI `CTextureAnimationData` · TD `0x143a97070` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // 0x48 bytes, RTTI .?AVCTextureAnimationData@@ (one vftable slot: the CPtred destructor).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strTarget` | "target" (node name;<br>default "Scene Root"-style<br>first face part) |
| +0x20 | `int` | `m_nLoopFrame` | frame the animation loops<br>back to (-1: none) |
| +0x28 | `ATL::CAtlArray<`<br>`Unk_TextureFrame>` | `m_arrFrames` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTextureAnimationData` | `0x141849da0` | `virtual`<br>`~CTextureAnimationData(`<br>`) = default` |

### Vftable `0x142f83990` · subobject +0x0 · 1 slots

COL `0x1432b9df8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14184a090` | `CTextureAnimationData::`<br>`~CTextureAnimationData` | yes |

Vftable symbol(s): `??_7CTextureAnimationData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/pcbase.cpp:202`

## CTimeBasedAnimation

**class** · size 0x20 (pin) · bases `CPtred` (source) · vftable `0x142f847a0` · source `src/ms2/client/ms2/timebasedanimation.h:13` · status partial

RTTI `CTimeBasedAnimation` · TD `0x143a8b8e8` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_MorphOwner*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTimeBasedAnimation` | `0x141851a10` | `virtual`<br>`~CTimeBasedAnimation(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`) = 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`) = 0` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3(`<br>`int nTime) = 0` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4(`<br>`) = 0` |

### Vftable `0x142f847a0` · subobject +0x0 · 5 slots

COL `0x1432ba170` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141851a40` | `CTimeBasedAnimation::~CTimeBasedAnimation` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7CTimeBasedAnimation@@6B@`

## CToolBaseDialog

**class** · size 0x138 (pin) · bases `CDialog` (source) · vftable `0x142f84818` · source `src/ms2/client/ms2/toolbasedialog.h:8` · status partial

RTTI `CToolBaseDialog` · TD `0x143a82f40` · 1 RTTI vftables, 101 slots · flags: offsets-incomplete, rtti-vftables

> // toolbasedialog.h - CToolBaseDialog (RTTI .?AVCToolBaseDialog@@): the MFC base of the client's debug tool dialogs

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDialog` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad_134` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CToolBaseDialog` | `0x141852a30` | `virtual`<br>`~CToolBaseDialog()` |
| 69 | own | `PreTranslateMessage` | `0x141852ab0` | `virtual BOOL`<br>`PreTranslateMessage(`<br>`MSG* pMsg)` |
| 91 | own | `Create` | `0x141852a60` | `virtual BOOL Create(`<br>`UINT nIDTemplate, CWnd*`<br>`pParentWnd = NULL)` |
| 96 | own | `OnInitDialog` | `0x141852b10` | `virtual BOOL`<br>`OnInitDialog()` |

### Vftable `0x142f84818` · subobject +0x0 · 101 slots

COL `0x1432ba218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748efe` | `FUN_142748efe` | - |
| 1 | `0x141852bd0` | `CToolBaseDialog::~CToolBaseDialog` | yes |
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
| 12 | `0x141852b80` | `CToolBaseDialog::GetMessageMap` | - |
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
| 96 | `0x141852b10` | `CToolBaseDialog::OnInitDialog` | yes |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

Vftable symbol(s): `??_7CToolBaseDialog@@6B@`

## CToolBlockFileModifyDialog

**class** · size 0x170 (scan) · bases `CDialogEx` (source) · vftable `0x142e19bb8` · source `src/ms2/client/ms2/translateenum.h:11` · status partial

RTTI `CToolBlockFileModifyDialog` · TD `0x143a73f50` · 1 RTTI vftables, 101 slots · flags: no-fields, rtti-vftables

> // translateenum.h - CToolBlockFileModifyDialog (RTTI .?AVCToolBlockFileModifyDialog@@): the tool dialog of resource id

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
| 0 | own | `~CToolBlockFileModifyDialog` | `0x140cbf670` | `virtual`<br>`~CToolBlockFileModifyDialog(`<br>`)` |
| 66 | own | `DoDataExchange` | `0x140cbf6a0` | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |

### Vftable `0x142e19bb8` · subobject +0x0 · 101 slots

COL `0x14326bfb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbf600` | `CToolBlockFileModifyDialog::`<br>`GetRuntimeClass` | - |
| 1 | `0x140cbf7e0` | `CToolBlockFileModifyDialog::`<br>`~CToolBlockFileModifyDialog` | yes |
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
| 12 | `0x140cbf6e0` | `CToolBlockFileModifyDialog::GetMessageMap` | - |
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
| 66 | `0x140cbf6a0` | `CToolBlockFileModifyDialog::`<br>`DoDataExchange` | yes |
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

Vftable symbol(s): `??_7CToolBlockFileModifyDialog@@6B@`

## CToolCameraMode

**class** · size 0x98 (pin) · bases `CCameraMode` (source) · vftable `0x142f84c68` · source `src/ms2/client/ms2/toolcameramode.h:10` · status partial

RTTI `CToolCameraMode` · TD `0x143a971b8` · 1 RTTI vftables, 37 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `Vector3` | `m_78` | move input (x: right, y: forward) |
| +0x84 | `int` | `m_84` | initial target framed |
| +0x88 | `int` | `m_88` | re-frame pending |
| +0x8c | `int` | `m_8c` | vfunc_24's n |
| +0x90 | `int` | `m_90` | world has field property 0xb |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CToolCameraMode` | `0x141852cf0` | `virtual ~CToolCameraMode(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141853a40` | `virtual void vfunc_3(`<br>`Vector3 pt)` |
| 6 | own | `vfunc_6` | `0x141852d20` | `virtual void vfunc_6(int`<br>`n)` |
| 8 | own | `vfunc_8` | `0x1418532e0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x141853780` | `virtual void vfunc_9()` |
| 24 | own | `vfunc_24` | `0x141852ea0` | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |

### Vftable `0x142f84c68` · subobject +0x0 · 37 slots

COL `0x1432ba240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141853b60` | `CToolCameraMode::~CToolCameraMode` | yes |
| 1 | `0x141853ba0` | `CToolCameraMode::vfunc_1` | - |
| 2 | `0x141853bb0` | `CToolCameraMode::vfunc_2` | - |
| 3 | `0x141853a40` | `CToolCameraMode::vfunc_3` | yes |
| 4 | `0x140afd5d0` | `CCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x141852d20` | `CToolCameraMode::vfunc_6` | yes |
| 7 | `0x140afd740` | `CCameraMode::vfunc_7` | yes |
| 8 | `0x1418532e0` | `CToolCameraMode::vfunc_8` | yes |
| 9 | `0x141853780` | `CToolCameraMode::vfunc_9` | yes |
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
| 24 | `0x141852ea0` | `CToolCameraMode::vfunc_24` | yes |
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

Vftable symbol(s): `??_7CToolCameraMode@@6B@`

## CToolColorListBox

**class** · size 0xf8 (pin) · bases `CListBox` (source) · vftable `0x142f85110` · source `src/ms2/client/ms2/toolcolorlistbox.h:23` · status partial

RTTI `CToolColorListBox` · TD `0x143a97200` · 1 RTTI vftables, 98 slots · flags: rtti-vftables

> // toolcolorlistbox.h - CToolColorListBox (RTTI .?AVCToolColorListBox@@): an owner-draw MFC list box of the tool UI whose

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CListBox` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xf0 | `int` | `m_nItemHeight` | 0: measure from the font |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CToolColorListBox` | `0x1418541c0` | `virtual`<br>`~CToolColorListBox()` |
| 1 | own | `DrawItem` | `0x1418546f0` | `virtual void DrawItem(`<br>`LPDRAWITEMSTRUCT`<br>`lpDrawItemStruct)` |
| 2 | own | `MeasureItem` | `0x141854b40` | `virtual void`<br>`MeasureItem(`<br>`LPMEASUREITEMSTRUCT`<br>`lpMeasureItemStruct)` |

### Vftable `0x142f85110` · subobject +0x0 · 98 slots

COL `0x1432ba358` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748f46` | `FUN_142748f46` | - |
| 1 | `0x141854dc0` | `CToolColorListBox::~CToolColorListBox` | yes |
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
| 12 | `0x141854ca0` | `CToolColorListBox::GetMessageMap` | - |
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
| 75 | `0x142748f82` | `FUN_142748f82` | - |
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
| 91 | `0x142748f4c` | `FUN_142748f4c` | - |
| 92 | `0x1418546f0` | `CToolColorListBox::DrawItem` | yes |
| 93 | `0x141854b40` | `CToolColorListBox::MeasureItem` | yes |
| 94 | `0x142748f64` | `FUN_142748f64` | - |
| 95 | `0x142748f6a` | `FUN_142748f6a` | - |
| 96 | `0x142748f70` | `FUN_142748f70` | - |
| 97 | `0x142748f76` | `FUN_142748f76` | - |

Vftable symbol(s): `??_7CToolColorListBox@@6B@`

## CToolProgressDlg

**class** · size 0x218 (pin) · bases `CDialog` (source) · vftable `0x142f85820` · source `src/ms2/client/ms2/toolprogressdlg.h:11` · status partial

RTTI `CToolProgressDlg` · TD `0x143a97250` · 1 RTTI vftables, 101 slots · flags: no-fields, rtti-vftables

> // toolprogressdlg.h - CToolProgressDlg (RTTI .?AVCToolProgressDlg@@): the tool dialog of resource id 0x90 ("progress"),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDialog` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CToolProgressDlg` | `0x1418553e0` | `virtual`<br>`~CToolProgressDlg()` |
| 66 | own | `DoDataExchange` | `0x141855420` | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |

### Vftable `0x142f85820` · subobject +0x0 · 101 slots

COL `0x1432ba480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141855360` | `CToolProgressDlg::GetRuntimeClass` | - |
| 1 | `0x141855590` | `CToolProgressDlg::~CToolProgressDlg` | yes |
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
| 12 | `0x141855480` | `CToolProgressDlg::GetMessageMap` | - |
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
| 66 | `0x141855420` | `CToolProgressDlg::DoDataExchange` | yes |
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
| 96 | `0x142748b2c` | `FUN_142748b2c` | - |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

Vftable symbol(s): `??_7CToolProgressDlg@@6B@`

## CToolSmoothCameraMode

**class** · size 0x168 (pin) · bases `CConsoleCameraMode` (source) · vftable `0x142f868a8` · source `src/ms2/client/ms2/toolsmoothcameramode.h:11` · status full

RTTI `CToolSmoothCameraMode` · TD `0x143a97328` · 1 RTTI vftables, 40 slots · 40 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CConsoleCameraMode` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CTargetCameraMode` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x130 | `Vector3` | `m_130` | move velocity (x: right, y: forward) |
| +0x13c | `Vector3` | `m_13c` | rotate velocity |
| +0x148 | `Vector3` | `m_148` | vertical velocity (z) |
| +0x154 | `float` | `m_154` | key move speed (ctor 50) |
| +0x158 | `float` | `m_158` | key rotation speed (ctor 360) |
| +0x15c | `float` | `m_15c` | mouse rotation speed (ctor 5) |
| +0x160 | `float` | `m_160` | speed multiplier (ctor 1) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CToolSmoothCameraMode` | `0x141856f30` | `virtual`<br>`~CToolSmoothCameraMode(`<br>`)` |
| 6 | own | `vfunc_6` | `0x141857ce0` | `virtual void vfunc_6(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x141857480` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x141856f60` | `virtual void vfunc_9(`<br>`)` |
| 24 | own | `vfunc_24` | `0x1418585d0` | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 30 | own | `vfunc_30` | `0x141858480` | `virtual void vfunc_30(`<br>`)` |
| 31 | own | `vfunc_31` | `0x141858790` | `virtual BOOL vfunc_31(`<br>`)` |
| 39 | own | `vfunc_39` | `0x141857e80` | `virtual void vfunc_39(`<br>`double fTime)` |

### Vftable `0x142f868a8` · subobject +0x0 · 40 slots

COL `0x1432ba720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141858870` | `CToolSmoothCameraMode::`<br>`~CToolSmoothCameraMode` | yes |
| 1 | `0x1418588b0` | `CToolSmoothCameraMode::vfunc_1` | - |
| 2 | `0x141858970` | `CToolSmoothCameraMode::vfunc_2` | - |
| 3 | `0x14183bcd0` | `CTargetCameraMode::vfunc_3` | yes |
| 4 | `0x14183bd60` | `CTargetCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x141857ce0` | `CToolSmoothCameraMode::vfunc_6` | yes |
| 7 | `0x14183a510` | `CTargetCameraMode::vfunc_7` | yes |
| 8 | `0x141857480` | `CToolSmoothCameraMode::vfunc_8` | yes |
| 9 | `0x141856f60` | `CToolSmoothCameraMode::vfunc_9` | yes |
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
| 24 | `0x1418585d0` | `CToolSmoothCameraMode::vfunc_24` | yes |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x14183bc30` | `CTargetCameraMode::vfunc_27` | yes |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x141858480` | `CToolSmoothCameraMode::vfunc_30` | yes |
| 31 | `0x141858790` | `CToolSmoothCameraMode::vfunc_31` | yes |
| 32 | `0x1410a0430` | `CConsoleCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x14183cd00` | `CTargetCameraMode::vfunc_37` | yes |
| 38 | `0x14183cec0` | `CTargetCameraMode::vfunc_38` | yes |
| 39 | `0x141857e80` | `CToolSmoothCameraMode::vfunc_39` | yes |

Vftable symbol(s): `??_7CToolSmoothCameraMode@@6B@`

## CToolTreeNodesDialog

**class** · size 0x228 (pin) · bases `CDialog` (source) · vftable `0x142f86dc0` · source `src/ms2/client/ms2/tooltreenodesdialog.h:36` · status partial

RTTI `CToolTreeNodesDialog` · TD `0x143a97378` · 1 RTTI vftables, 101 slots · flags: rtti-vftables

> // CToolTreeNodesDialog (RTTI .?AVCToolTreeNodesDialog@@, 0x228 bytes = CDialog 0x130 + CTreeCtrl 0xe8 + a callback

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CDialog` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x218 | `Unk_ToolCallback` | `m_callback` |  |
| +0x220 | `Unk_TreeNode*` | `m_pNode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CToolTreeNodesDialog` | `0x141858a70` | `virtual`<br>`~CToolTreeNodesDialog(`<br>`)` |
| 66 | own | `DoDataExchange` | `0x141858ad0` | `virtual void`<br>`DoDataExchange(`<br>`CDataExchange* pDX)` |

### Vftable `0x142f86dc0` · subobject +0x0 · 101 slots

COL `0x1432ba848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418589b0` | `CToolTreeNodesDialog::GetRuntimeClass` | - |
| 1 | `0x141858f70` | `CToolTreeNodesDialog::`<br>`~CToolTreeNodesDialog` | yes |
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
| 12 | `0x141858b30` | `CToolTreeNodesDialog::GetMessageMap` | - |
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
| 66 | `0x141858ad0` | `CToolTreeNodesDialog::DoDataExchange` | yes |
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
| 96 | `0x142748b2c` | `FUN_142748b2c` | - |
| 97 | `0x142748b32` | `FUN_142748b32` | - |
| 98 | `0x142748b38` | `FUN_142748b38` | - |
| 99 | `0x142748b3e` | `FUN_142748b3e` | - |
| 100 | `0x142748b68` | `FUN_142748b68` | - |

Vftable symbol(s): `??_7CToolTreeNodesDialog@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/nodeviewerdlg.h:10`

## CTPSCameraMode

**class** · size 0x148 (pin) · bases `CFPSCameraMode` (source) · vftable `0x142f87370` · source `src/ms2/client/ms2/tpscameramode.h:10` · status partial

RTTI `CTPSCameraMode` · TD `0x143a973a8` · 1 RTTI vftables, 40 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CFPSCameraMode` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `CConsoleCameraMode` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CTargetCameraMode` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CCameraMode` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTPSCameraMode` | `0x14185aa90` | `virtual ~CTPSCameraMode(`<br>`)` |
| 8 | own | `vfunc_8` | `0x14185aac0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 24 | own | `vfunc_24` | `0x14185aaf0` | `virtual void vfunc_24(`<br>`Unk_CameraTargetEntity*`<br>`p, int n)` |
| 31 | own | `vfunc_31` | `0x14185af80` | `virtual BOOL vfunc_31()` |

### Vftable `0x142f87370` · subobject +0x0 · 40 slots

COL `0x1432ba8e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14185afb0` | `CTPSCameraMode::~CTPSCameraMode` | yes |
| 1 | `0x14185aff0` | `CTPSCameraMode::vfunc_1` | - |
| 2 | `0x14185b000` | `CTPSCameraMode::vfunc_2` | - |
| 3 | `0x14183bcd0` | `CTargetCameraMode::vfunc_3` | yes |
| 4 | `0x14183bd60` | `CTargetCameraMode::vfunc_4` | yes |
| 5 | `0x140afd630` | `CCameraMode::vfunc_5` | yes |
| 6 | `0x141221380` | `CFPSCameraMode::vfunc_6` | yes |
| 7 | `0x141221480` | `CFPSCameraMode::vfunc_7` | yes |
| 8 | `0x14185aac0` | `CTPSCameraMode::vfunc_8` | yes |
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
| 24 | `0x14185aaf0` | `CTPSCameraMode::vfunc_24` | yes |
| 25 | `0x14183b600` | `CTargetCameraMode::vfunc_25` | yes |
| 26 | `0x14183b9f0` | `CTargetCameraMode::vfunc_26` | yes |
| 27 | `0x141222170` | `CFPSCameraMode::vfunc_27` | - |
| 28 | `0x140afda60` | `CCameraMode::vfunc_28` | yes |
| 29 | `0x14183cca0` | `CTargetCameraMode::vfunc_29` | yes |
| 30 | `0x1410a0180` | `CConsoleCameraMode::vfunc_30` | yes |
| 31 | `0x14185af80` | `CTPSCameraMode::vfunc_31` | yes |
| 32 | `0x1410a0430` | `CConsoleCameraMode::vfunc_32` | yes |
| 33 | `0x14183be70` | `CTargetCameraMode::vfunc_33` | yes |
| 34 | `0x1409478d0` | `CCameraMode::vfunc_34` | - |
| 35 | `0x140a38d30` | `CTargetCameraMode::vfunc_35` | - |
| 36 | `0x140afe410` | `CCameraMode::vfunc_36` | yes |
| 37 | `0x14183cd00` | `CTargetCameraMode::vfunc_37` | yes |
| 38 | `0x14183cec0` | `CTargetCameraMode::vfunc_38` | yes |
| 39 | `0x1410a0480` | `CConsoleCameraMode::vfunc_39` | yes |

Vftable symbol(s): `??_7CTPSCameraMode@@6B@`

## CTradeManagerEx

**class** · size 0x30 (pin) · bases `TSingleton<CTradeManagerEx>` (source) · vftable `0x142f87b20` · source `src/ms2/client/ms2/trademanagerex.h:29` · status partial

RTTI `CTradeManagerEx` · TD `0x143a973d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CTradeManagerEx>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `bool` | `m_bConfirmed` |  |
| +0x10 | `__int64` | `m_uidPartner` |  |
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `CString` | `m_strChar` |  |
| +0x28 | `__int64` | `m_uidLastSent` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTradeManagerEx` | `0x14185b810` | `virtual ~CTradeManagerEx(`<br>`)` |

### Vftable `0x142f87b20` · subobject +0x0 · 1 slots

COL `0x1432ba980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14185dc00` | `CTradeManagerEx::~CTradeManagerEx` | yes |

Vftable symbol(s): `??_7CTradeManagerEx@@6B@`

## CTriggerService

**class** · size 0xc8 (pin) · bases `efd::ISystemService`, `IWorldServiceCallback`, `TSingleton<CTriggerService>` (source) · vftable `0x142f88808` (base subobject) · source `src/ms2/client/ms2/triggerservice.h:59` · status partial

RTTI `name` · TD `0x143a97478` · 3 RTTI vftables, 25 slots · flags: vtable-base-only, rtti-vftables

> // CTriggerService (RTTI name): efd system service (class id 0x06100015) of the client side of the cube-trigger system.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 24 | -1 | 0 | 0 | 64 | yes |
| 5 | `TSingleton<class`<br>`CTriggerService>` | 32 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `efd::Category` | `m_catGlobal` | the message service's<br>unique category |
| +0x38 | `ATL::CRBMap<int,`<br>`MS2Ptr<TriggerObject>`<br>`>` | `m_mapObjects` | trigger id -> world object |
| +0x68 | `ATL::CRBMap<int,`<br>`Unk_TrigHandle>` | `m_mapHandles` | trigger id -> effect<br>handle |
| +0x98 | `ATL::CAtlList<`<br>`Unk_TrigCamStep>` | `m_listCamera` | queued camera steps |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CTriggerService` | `0x141860f50` | `virtual ~CTriggerService(`<br>`)` |
| 1 | own | `GetDisplayName` | `0x141861000` | `virtual const char*`<br>`GetDisplayName() const` |
| 2 | own | `OnPreInit` | `0x1418610d0` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `vfunc_3` | `0x141861020` | `virtual void vfunc_3(int`<br>`nMap)` |
| 4 | own | `OnInit` | `0x141861110` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 5 | own | `OnTick` | `0x1418613f0` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 6 | own | `OnShutdown` | `0x141861410` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142f88808` · subobject +0x0 · 16 slots

COL `0x1432bac88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141865240` | `CTriggerService::DeleteThis` | - |
| 1 | `0x141865d50` | `CTriggerService::IncRefCount` | - |
| 2 | `0x141865200` | `CTriggerService::DecRefCount` | - |
| 3 | `0x141865830` | `CTriggerService::GetRefCount` | - |
| 4 | `0x141868900` | `CTriggerService::TypeCast` | - |
| 5 | `0x1418688b0` | `CTriggerService::TypeCast` | - |
| 6 | `0x141865620` | `CTriggerService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141865120` | `CTriggerService::~CTriggerService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1418610d0` | `CTriggerService::OnPreInit` | yes |
| 12 | `0x141861110` | `CTriggerService::OnInit` | yes |
| 13 | `0x1418613f0` | `CTriggerService::OnTick` | yes |
| 14 | `0x141861410` | `CTriggerService::OnShutdown` | yes |
| 15 | `0x141861000` | `CTriggerService::GetDisplayName` | yes |

### Vftable `0x142f88890` · subobject +0x18 · 8 slots

COL `0x1432bada0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x140a184d0` | `IWorldServiceCallback::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x141861020` | `CTriggerService::vfunc_3` | yes |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

### Vftable `0x142f888d8` · subobject +0x20 · 1 slots

COL `0x1432badc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141864f10` | `CTriggerService::~CTriggerService` | yes |

Vftable symbol(s): `??_7CTriggerService@@6BISystemService@efd@@@`, `??_7CTriggerService@@6BIWorldServiceCallback@@@`, `??_7CTriggerService@@6B?$TSingleton@VCTriggerService@@@@@`

## CubeHolderManager

**class** · size 0x48 (pin) · bases `TSingleton<CubeHolderManager>` (source) · vftable `0x142eac398` · source `src/ms2/client/ms2/cubemapinformationservice_2.h:5` · status partial

RTTI `CubeHolderManager` · TD `0x143a82708` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CubeHolderManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<UGCCubePalette>` | `palette` |  |
| +0x18 | `CubePtr` | `selected` |  |
| +0x28 | `CubeArray` | `cubes` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CubeHolderManager` | - | `virtual ~CubeHolderManager(`<br>`)` |

### Vftable `0x142eac398` · subobject +0x0 · 1 slots

COL `0x143288230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1410b6600` | `CubeHolderManager::~CubeHolderManager` | yes |

Vftable symbol(s): `??_7CubeHolderManager@@6B@`

## CubeMapInformationService

**class** · size 0x4a8 (pin) · bases `efd::ISystemService`, `TSingleton<CubeMapInformationService>` (source) · vftable `0x142eb3960` (base subobject) · source `src/ms2/client/ms2/cubemapinformationservice_3.h:104` · status partial

RTTI `CubeMapInformationService` · TD `0x143a82a10` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // cubemapinformationservice_3.h - CubeMapInformationService (RTTI) and FittingDollData. The service is an efd system

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`CubeMapInformationService>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `f28` | not touched by the ctor |
| +0x30 | `Unk_CMISTree<256>` | `f30` |  |
| +0x40 | `void*` | `f40` |  |
| +0x48 | `Unk_CMISTree<257>` | `f48` |  |
| +0x58 | `Unk_CMISTree<258>` | `f58` |  |
| +0x68 | `Unk_CMISTree<256>` | `f68` |  |
| +0x78 | `Unk_CMISTree<259>` | `f78` |  |
| +0x88 | `Unk_CMISTree<260>` | `f88` |  |
| +0x98 | `Unk_CMISTree<260>` | `f98` |  |
| +0xa8 | `Unk_CMISTree<259>` | `fa8` |  |
| +0xb8 | `Unk_CMISTree<260>` | `fb8` |  |
| +0xc8 | `Unk_CMISTree<261>` | `fc8` |  |
| +0xd8 | `Unk_CMISTree<262>` | `fd8` |  |
| +0xe8 | `Unk_CMISTree<263>` | `fe8` |  |
| +0xf8 | `Unk_CMISTree<264>` | `ff8` |  |
| +0x108 | `Unk_CMISTree<265>` | `f108` |  |
| +0x118 | `Unk_CMISTree<266>` | `f118` |  |
| +0x128 | `Unk_CMISTree<267>` | `f128` |  |
| +0x138 | `Unk_CMISTree<268>` | `f138` |  |
| +0x148 | `Unk_CMISTree<269>` | `f148` |  |
| +0x158 | `egf::EntityPtr` | `f158` |  |
| +0x160 | `bool` | `f160` | cleared by FUN_1410b76d0 |
| +0x168 | `Timer` | `t168` |  |
| +0x1a0 | `Unk_CMISTree<270>` | `f1a0` |  |
| +0x1b0 | `int` | `f1b0` |  |
| +0x1c0 | `__int64` | `f1c0` |  |
| +0x1c8 | `CStringW` | `s1c8` |  |
| +0x1d0 | `CStringW` | `s1d0` |  |
| +0x1d8 | `int` | `f1d8` |  |
| +0x1e8 | `Unk_CMISTree<271>` | `f1e8` |  |
| +0x1f8 | `Unk_CMISTree<272>` | `f1f8` |  |
| +0x208 | `Unk_PayloadPtr<Unk_CMISObj208>` | `f208` |  |
| +0x218 | `Unk_UGCMapPtr` | `f218` |  |
| +0x228 | `Unk_CMISTree<273>` | `f228` |  |
| +0x238 | `Unk_CMISTree<274>` | `f238` |  |
| +0x248 | `bool` | `f248` |  |
| +0x24c | `int` | `f24c` |  |
| +0x250 | `Timer` | `t250` |  |
| +0x288 | `Unk_CMISTree<275>` | `f288` |  |
| +0x298 | `Unk_CMISTree<276>` | `f298` |  |
| +0x2a8 | `Unk_CMISTree<277>` | `f2a8` |  |
| +0x2b8 | `Unk_CMISTree<278>` | `f2b8` |  |
| +0x2c8 | `Unk_CMISTree<265>` | `f2c8` |  |
| +0x2d8 | `Unk_CMISEntityRef` | `f2d8` |  |
| +0x2e0 | `Unk_CMISTree<265>` | `f2e0` |  |
| +0x2f0 | `int` | `f2f0` |  |
| +0x300 | `Unk_CubePoint` | `p300` |  |
| +0x30c | `Unk_CubePoint` | `p30c` |  |
| +0x318 | `void*` | `f318[3]` |  |
| +0x330 | `int` | `f330` |  |
| +0x338 | `Unk_CMISTree<285>` | `f338` |  |
| +0x348 | `Unk_CMISTree<279>` | `f348` |  |
| +0x358 | `Unk_CMISTree<270>` | `f358` |  |
| +0x368 | `Unk_CMISTree<280>` | `f368` |  |
| +0x378 | `Unk_CMISTree<281>` | `f378` |  |
| +0x388 | `ATL::CAtlArray<`<br>`Unk_CMISElem388*>` | `a388` |  |
| +0x3a8 | `ATL::CAtlArray<`<br>`Unk_CMISElem3a8*>` | `a3a8` |  |
| +0x3c8 | `Unk_CMISTree<282>` | `f3c8` |  |
| +0x3d8 | `int` | `f3d8` |  |
| +0x3dc | `bool` | `f3dc` |  |
| +0x3e0 | `Timer` | `t3e0` |  |
| +0x418 | `Unk_CMISFlags3` | `f418` |  |
| - | `unsigned __int64 f420,` | `f428` |  |
| +0x430 | `Unk_CMISTree<286>` | `f430` |  |
| +0x440 | `Unk_CMISTree<283>` | `f440` |  |
| +0x450 | `int` | `f450` |  |
| +0x458 | `ATL::CAtlArray<`<br>`Unk_CMISElem458*>` | `a458` |  |
| +0x478 | `__int64` | `f478` |  |
| +0x480 | `Unk_PayloadPtr<Unk_CMISObj480>` | `f480` |  |
| +0x490 | `int` | `f490` |  |
| +0x498 | `Unk_CMISTree<284>` | `f498` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CubeMapInformationService` | `0x1410b7240` | `virtual`<br>`~CubeMapInformationService(`<br>`)` |
| 1 | own | `GetDisplayName` | `0x1410b7680` | `virtual const char*`<br>`GetDisplayName()`<br>`const` |
| 2 | own | `OnPreInit` | `0x1410ce800` | `virtual efd::`<br>`SyncResult OnPreInit(`<br>`efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `OnInit` | `0x1410ce850` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 4 | own | `OnTick` | `0x1410ce8a0` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 5 | own | `OnShutdown` | `0x1410cef40` | `virtual efd::`<br>`AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142eb3960` · subobject +0x0 · 16 slots

COL `0x143288900` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14112de30` | `CubeMapInformationService::DeleteThis` | - |
| 1 | `0x14112f070` | `CubeMapInformationService::IncRefCount` | - |
| 2 | `0x14112ddb0` | `CubeMapInformationService::DecRefCount` | - |
| 3 | `0x14112e250` | `CubeMapInformationService::GetRefCount` | - |
| 4 | `0x14112f860` | `CubeMapInformationService::TypeCast` | - |
| 5 | `0x14112f810` | `CubeMapInformationService::TypeCast` | - |
| 6 | `0x14112e060` | `Unk_CMISGlue::Desc0` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14112d5e0` | `FUN_14112d5e0` | - |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1410ce800` | `CubeMapInformationService::OnPreInit` | yes |
| 12 | `0x1410ce850` | `CubeMapInformationService::OnInit` | yes |
| 13 | `0x1410ce8a0` | `CubeMapInformationService::OnTick` | yes |
| 14 | `0x1410cef40` | `CubeMapInformationService::OnShutdown` | yes |
| 15 | `0x1410b7680` | `CubeMapInformationService::GetDisplayName` | yes |

### Vftable `0x142eb39e8` · subobject +0x18 · 1 slots

COL `0x143288a10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14112cdec` | `CubeMapInformationService::`<br>`~CubeMapInformationService` | yes |

Vftable symbol(s): `??_7CubeMapInformationService@@6BISystemService@efd@@@`, `??_7CubeMapInformationService@@6B?$TSingleton@VCubeMapInformationService@@@@@`

*Other unit-local views:* `src/ms2/client/ms2/fishingmanager.cpp:132`, `src/ms2/client/ms2/uihomeinfodialog.cpp:103`, `src/ms2/client/ms2/uihomemenudialog.cpp:78`, `src/ms2/client/ms2/uihousemark.cpp:76`, `src/ms2/client/ms2/uimanufacturedialog.cpp:145`

## CubeSpawnObject

**class** · size 0xdd0 (pin) · bases `PCBase` (source) · vftable `0x142dc7b40` (base subobject) · source `src/ms2/client/ms2/cubespawnobject.h:21` · status full

RTTI `CubeSpawnObject` · TD `0x143a6aca0` · 2 RTTI vftables, 131 slots · 125 recovered slots · flags: vtable-base-only, rtti-vftables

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
| +0xd40 | `unsigned int` | `m_nAnimState` |  |
| +0xd48 | `void*` | `m_pD48` |  |
| +0xd50 | `ATL::CAtlMap<unsigned`<br>`int, CString>` | `m_mapAnim` | state -> animation name |
| +0xd98 | `MS2Ptr<NpcDataCli>` | `m_spNpc` |  |
| +0xda8 | `egf::EntityPtr` | `m_entity` |  |
| +0xdb0 | `MS2Ptr<Unk_HpBarFx>` | `m_spFx` |  |
| +0xdc0 | `int` | `m_nGaugeA` | = 300 |
| +0xdc4 | `int` | `m_nGaugeB` | = 500 |
| +0xdc8 | `CStringW` | `m_strOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CubeSpawnObject` | `0x140a4ebe0` | `virtual ~CubeSpawnObject(`<br>`)` |
| 9 | own | `vfunc_9` | `0x140a4f710` | `virtual void vfunc_9(`<br>`void* p)` |
| 11 | own | `vfunc_11` | `0x140a4fab0` | `virtual int vfunc_11()` |
| 12 | own | `vfunc_12` | `0x140a4f9f0` | `virtual void vfunc_12()` |
| 53 | own | `vfunc_53` | `0x140a4faf0` | `virtual void vfunc_53(`<br>`float f)` |
| 69 | own | `vfunc_69` | `0x140a4eff0` | `virtual int vfunc_69()` |
| 70 | own | `vfunc_70` | `0x140a4f080` | `virtual Unk_PCBaseFxLib*`<br>`vfunc_70()` |
| 85 | own | `vfunc_85` | `0x140a4f0b0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_aa8>`<br>`vfunc_85()` |
| 116 | own | `vfunc_116` | `0x140a4efd0` | `virtual int vfunc_116()` |
| 124 | own | `vfunc_124` | `0x140a4ed00` | `virtual int vfunc_124(`<br>`int nNpcId, egf::`<br>`EntityPtr ent, int`<br>`nGaugeA, int nGaugeB,`<br>`const CStringW& strOwner)` |

### Vftable `0x142dc7b40` · subobject +0x0 · 125 slots

COL `0x143259bf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x140a50110` | `CubeSpawnObject::TypeCast` | - |
| 5 | `0x140a500c0` | `CubeSpawnObject::TypeCast` | - |
| 6 | `0x140a50000` | `CubeSpawnObject::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140a4ff50` | `CubeSpawnObject::~CubeSpawnObject` | yes |
| 9 | `0x140a4f710` | `CubeSpawnObject::vfunc_9` | yes |
| 10 | `0x14166b550` | `PCBase::vfunc_10` | yes |
| 11 | `0x140a4fab0` | `CubeSpawnObject::vfunc_11` | yes |
| 12 | `0x140a4f9f0` | `CubeSpawnObject::vfunc_12` | yes |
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
| 53 | `0x140a4faf0` | `CubeSpawnObject::vfunc_53` | yes |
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
| 69 | `0x140a4eff0` | `CubeSpawnObject::vfunc_69` | yes |
| 70 | `0x140a4f080` | `CubeSpawnObject::vfunc_70` | yes |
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
| 85 | `0x140a4f0b0` | `CubeSpawnObject::vfunc_85` | yes |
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
| 114 | `0x140a4ffb0` | `PCBase::vfunc_114` | - |
| 115 | `0x141675270` | `PCBase::vfunc_115` | yes |
| 116 | `0x140a4efd0` | `CubeSpawnObject::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x1416752f0` | `PCBase::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x141676b90` | `PCBase::vfunc_120` | yes |
| 121 | `0x1416773f0` | `PCBase::vfunc_121` | yes |
| 122 | `0x1416781c0` | `PCBase::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x140a4ed00` | `CubeSpawnObject::vfunc_124` | yes |

### Vftable `0x142dc7f30` · subobject +0x8 · 6 slots

COL `0x143259c98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a4ff40` | `CubeSpawnObject::~CubeSpawnObject` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7CubeSpawnObject@@6BIBase@efd@@@`, `??_7CubeSpawnObject@@6BCallbackObject@NiActorManager@@@`

## CUGCBallObject

**class** · size 0x180 (pin) · bases `GameObject` (source) · vftable `0x142e3dde0` (base subobject) · source `src/ms2/client/ms2/ugcballobject.h:26` · status partial

RTTI `CUGCBallObject` · TD `0x143a78d30` · 2 RTTI vftables, 63 slots · flags: vtable-base-only, rtti-vftables

> // ugcballobject.h - CUGCBallObject (efd RTTI "CUGCBallObject", class id 0x06200073): the kickable ball of the UGC map

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `__int64` | `m_nOwner` | character id of the client<br>that simulates the ball |
| +0x148 | `NxActor*` | `m_pActor` |  |
| +0x150 | `NxMaterial*` | `m_pMaterial` |  |
| +0x158 | `NxVec3` | `m_vVel` | smoothed correction<br>velocity |
| +0x168 | `MS2Ptr<CBoxCollision>` | `m_spBox` | debug box |
| +0x178 | `unsigned int` | `m_nLastSend` | tick of the last state<br>packet |
| +0x17c | `float` | `m_fRadius` | 60..300 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUGCBallObject` | `0x140decf50` | `virtual ~CUGCBallObject(`<br>`)` |
| 11 | own | `vfunc_11` | `0x140dedc00` | `virtual int vfunc_11()` |
| 14 | own | `vfunc_14` | `0x140dedc30` | `virtual void vfunc_14()` |
| 53 | own | `vfunc_53` | `0x140dedc60` | `virtual void vfunc_53(`<br>`float f)` |

### Vftable `0x142e3dde0` · subobject +0x0 · 57 slots

COL `0x143275f80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x140deebf0` | `CUGCBallObject::TypeCast` | - |
| 5 | `0x140deeba0` | `CUGCBallObject::TypeCast` | - |
| 6 | `0x140deea30` | `CUGCBallObject::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140dee990` | `CUGCBallObject::~CUGCBallObject` | yes |
| 9 | `0x14123b8d0` | `GameObject::vfunc_9` | yes |
| 10 | `0x14123b970` | `GameObject::vfunc_10` | yes |
| 11 | `0x140dedc00` | `CUGCBallObject::vfunc_11` | yes |
| 12 | `0x14123b9d0` | `GameObject::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x140dedc30` | `CUGCBallObject::vfunc_14` | yes |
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
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x140dedc60` | `CUGCBallObject::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |

### Vftable `0x142e3dfb0` · subobject +0x8 · 6 slots

COL `0x143276018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dee980` | `CUGCBallObject::~CUGCBallObject` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14123d620` | `GameObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7CUGCBallObject@@6BIBase@efd@@@`, `??_7CUGCBallObject@@6BCallbackObject@NiActorManager@@@`

## CUgcCompress

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/ugcmanager.h:59` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `FILE*` | `m_pOrgFile` |  |
| +0x08 | `FILE*` | `m_pZipFile` |  |
| +0x10 | `int` | `m_bCompress` |  |
| +0x18 | `CStringW` | `m_strOrgFile` |  |
| +0x20 | `CStringW` | `m_strZipFile` |  |
| +0x28 | `BYTE*` | `m_pBuffer` | inflated data (efd allocator) |
| +0x30 | `int` | `m_nBufferSize` |  |
| +0x34 | `int` | `m_nDataSize` |  |

## CUgcDownloadAdBanner

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8b038` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:383` · status partial

RTTI `CUgcDownloadAdBanner` · TD `0x143a97a78` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadAdBanner` | - | `virtual`<br>`~CUgcDownloadAdBanner()` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |

### Vftable `0x142f8b038` · subobject +0x0 · 12 slots

COL `0x1432bbd58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x1418737c0` | `CUgcDownloadAdBanner::AddProxy` | yes |
| 9 | `0x1418737e0` | `CUgcDownloadAdBanner::MakePath` | yes |
| 10 | `0x1418738b0` | `CUgcDownloadAdBanner::ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8b0a0` · subobject +0x8 · 1 slots

COL `0x1432bbde8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877e50` | `CUgcDownloadAdBanner::~CUgcDownloadAdBanner` | yes |

Vftable symbol(s): `??_7CUgcDownloadAdBanner@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadAdBanner@@6BCPtred@@@`

## CUgcDownloadBanner

**class** · size 0x110 (pin) · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8ac78` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:290` · status partial

RTTI `CUgcDownloadBanner` · TD `0x143a978f0` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `MS2Ptr<CUgcBannerPost>` | `m_spPost` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadBanner` | - | `virtual ~CUgcDownloadBanner(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void ProcessResult(`<br>`)` |
| 4 | own | `OnDownloaded` | - | `virtual int OnDownloaded()` |

### Vftable `0x142f8ac78` · subobject +0x0 · 12 slots

COL `0x1432bb798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x141870c90` | `CUgcDownloadBanner::AddProxy` | yes |
| 9 | `0x141870d80` | `CUgcDownloadBanner::MakePath` | yes |
| 10 | `0x141870e80` | `CUgcDownloadBanner::ProcessResult` | yes |
| 11 | `0x1418710e0` | `CUgcDownloadBanner::OnDownloaded` | yes |

### Vftable `0x142f8ace0` · subobject +0x8 · 1 slots

COL `0x1432bb828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877e5c` | `CUgcDownloadBanner::~CUgcDownloadBanner` | yes |

Vftable symbol(s): `??_7CUgcDownloadBanner@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadBanner@@6BCPtred@@@`

## CUgcDownloadBannerAdvertise

**class** · size 0x100 (pin) · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8af48` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:361` · status partial

RTTI `CUgcDownloadBannerAdvertise` · TD `0x143a97a10` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadBannerAdvertise` | - | `virtual`<br>`~CUgcDownloadBannerAdvertise(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |

### Vftable `0x142f8af48` · subobject +0x0 · 12 slots

COL `0x1432bbbe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x141872e50` | `CUgcDownloadBannerAdvertise::AddProxy` | yes |
| 9 | `0x141872e70` | `CUgcDownloadBannerAdvertise::MakePath` | yes |
| 10 | `0x141872f40` | `CUgcDownloadBannerAdvertise::ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8afb0` · subobject +0x8 · 1 slots

COL `0x1432bbc78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877e68` | `CUgcDownloadBannerAdvertise::`<br>`~CUgcDownloadBannerAdvertise` | yes |

Vftable symbol(s): `??_7CUgcDownloadBannerAdvertise@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadBannerAdvertise@@6BCPtred@@@`

## CUgcDownloadBannerRollingImage

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8b0b0` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:393` · status partial

RTTI `CUgcDownloadBannerRollingImage` · TD `0x143a97aa8` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `MS2Ptr<CUgcBannerRollingImageProxy>` | `m_spProxy` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadBannerRollingImage` | - | `virtual`<br>`~CUgcDownloadBannerRollingImage(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |

### Vftable `0x142f8b0b0` · subobject +0x0 · 12 slots

COL `0x1432bbe10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x141873b10` | `CUgcDownloadBannerRollingImage::AddProxy` | yes |
| 9 | `0x141873bf0` | `CUgcDownloadBannerRollingImage::MakePath` | yes |
| 10 | `0x141873cf0` | `CUgcDownloadBannerRollingImage::`<br>`ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8b118` · subobject +0x8 · 1 slots

COL `0x1432bbea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877e74` | `CUgcDownloadBannerRollingImage::`<br>`~CUgcDownloadBannerRollingImage` | yes |

Vftable symbol(s): `??_7CUgcDownloadBannerRollingImage@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadBannerRollingImage@@6BCPtred@@@`

## CUgcDownloadBlueprintIcon

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8b1a0` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:416` · status partial

RTTI `CUgcDownloadBlueprintIcon` · TD `0x143a97b18` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcItemIconPC> >` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadBlueprintIcon` | - | `virtual`<br>`~CUgcDownloadBlueprintIcon(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |

### Vftable `0x142f8b1a0` · subobject +0x0 · 12 slots

COL `0x1432bbf80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x1418745b0` | `CUgcDownloadBlueprintIcon::AddProxy` | yes |
| 9 | `0x1418746a0` | `CUgcDownloadBlueprintIcon::MakePath` | yes |
| 10 | `0x1418747a0` | `CUgcDownloadBlueprintIcon::ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8b208` · subobject +0x8 · 1 slots

COL `0x1432bc010` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877e80` | `CUgcDownloadBlueprintIcon::`<br>`~CUgcDownloadBlueprintIcon` | yes |

Vftable symbol(s): `??_7CUgcDownloadBlueprintIcon@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadBlueprintIcon@@6BCPtred@@@`

## CUgcDownloadBlueprintImage

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8b128` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:404` · status partial

RTTI `CUgcDownloadBlueprintImage` · TD `0x143a97ae0` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcBlueprintImageProxy> >` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadBlueprintImage` | - | `virtual`<br>`~CUgcDownloadBlueprintImage(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |
| 4 | own | `OnDownloaded` | - | `virtual int OnDownloaded(`<br>`)` |

### Vftable `0x142f8b128` · subobject +0x0 · 12 slots

COL `0x1432bbec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x141873f00` | `CUgcDownloadBlueprintImage::AddProxy` | yes |
| 9 | `0x141873ff0` | `CUgcDownloadBlueprintImage::MakePath` | yes |
| 10 | `0x1418740f0` | `CUgcDownloadBlueprintImage::ProcessResult` | yes |
| 11 | `0x1418743d0` | `CUgcDownloadBlueprintImage::OnDownloaded` | yes |

### Vftable `0x142f8b190` · subobject +0x8 · 1 slots

COL `0x1432bbf58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877e8c` | `CUgcDownloadBlueprintImage::`<br>`~CUgcDownloadBlueprintImage` | yes |

Vftable symbol(s): `??_7CUgcDownloadBlueprintImage@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadBlueprintImage@@6BCPtred@@@`

## CUgcDownloadCtrl

**class** · size 0x100 (pin) · bases `XBindStatusCallback`, `CPtred` (source) · vftable `0x142f8aa98` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:197` · status partial

RTTI `CUgcDownloadCtrl` · TD `0x143a97820` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CPtred` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CUgcDownloadParam` | `m_param` |  |
| +0xc8 | `CString` | `m_strUrl` |  |
| +0xd0 | `CString` | `m_strPath` |  |
| +0xd8 | `int` | `m_bComplete` | URLMON reported the end of the<br>data |
| +0xdc | `int` | `m_nResult` | 0 = ok (set by CUgcManager) |
| +0xe0 | `HttpDownloadCallback` | `m_callback` |  |
| +0xf8 | `CWinThread*` | `m_pThread` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadCtrl` | `0x14186f290` | `virtual`<br>`~CUgcDownloadCtrl()` |
| 1 | own | `OnProgress` | - | `virtual HRESULT`<br>`OnProgress(ULONG`<br>`ulProgress, ULONG`<br>`ulProgressMax, ULONG`<br>`ulStatusCode, LPCWSTR`<br>`szStatusText)` |
| 8 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy) = 0` |
| 9 | own | `MakePath` | - | `virtual void MakePath()`<br>`= 0` |
| 10 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult() = 0` |

### Vftable `0x142f8aa98` · subobject +0x0 · 12 slots

COL `0x1432bb440` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8ab00` · subobject +0x8 · 1 slots

COL `0x1432bb4c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877e98` | `CUgcDownloadCtrl::~CUgcDownloadCtrl` | yes |

Vftable symbol(s): `??_7CUgcDownloadCtrl@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadCtrl@@6BCPtred@@@`

## CUgcDownloadCube

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8ab88` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:267` · status partial

RTTI `CUgcDownloadCube` · TD `0x143a97898` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcItemCube> >` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadCube` | - | `virtual ~CUgcDownloadCube()` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void ProcessResult()` |
| 4 | own | `OnDownloaded` | - | `virtual int OnDownloaded()` |

### Vftable `0x142f8ab88` · subobject +0x0 · 12 slots

COL `0x1432bb628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x141870030` | `CUgcDownloadCube::AddProxy` | yes |
| 9 | `0x141870120` | `CUgcDownloadCube::MakePath` | yes |
| 10 | `0x141870220` | `CUgcDownloadCube::ProcessResult` | yes |
| 11 | `0x141870470` | `CUgcDownloadCube::OnDownloaded` | yes |

### Vftable `0x142f8abf0` · subobject +0x8 · 1 slots

COL `0x1432bb6b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877ea4` | `CUgcDownloadCube::~CUgcDownloadCube` | yes |

Vftable symbol(s): `??_7CUgcDownloadCube@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadCube@@6BCPtred@@@`

## CUgcDownloadEquip

**class** · size 0x130 (pin) · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8ab10` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:254` · status partial

RTTI `names` · TD `0x143a97870` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, rtti-vftables

> // The subclasses (RTTI names). A list subclass keeps every proxy that asked for the URL.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcItemPC> >` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadEquip` | - | `virtual ~CUgcDownloadEquip(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void ProcessResult(`<br>`)` |
| 4 | own | `OnDownloaded` | - | `virtual int OnDownloaded()` |

### Vftable `0x142f8ab10` · subobject +0x0 · 12 slots

COL `0x1432bb570` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x14186fa90` | `CUgcDownloadEquip::AddProxy` | yes |
| 9 | `0x14186fb80` | `CUgcDownloadEquip::MakePath` | yes |
| 10 | `0x14186fc80` | `CUgcDownloadEquip::ProcessResult` | yes |
| 11 | `0x14186fe50` | `CUgcDownloadEquip::OnDownloaded` | yes |

### Vftable `0x142f8ab78` · subobject +0x8 · 1 slots

COL `0x1432bb600` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877ebc` | `CUgcDownloadEquip::~CUgcDownloadEquip` | yes |

Vftable symbol(s): `??_7CUgcDownloadEquip@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadEquip@@6BCPtred@@@`

## CUgcDownloadGuildMark

**class** · size 0x138 (pin) · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8ade0` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:325` · status partial

RTTI `CUgcDownloadGuildMark` · TD `0x143a97988` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcGuildMarkProxy> >` | `m_list` |  |
| +0x130 | `int` | `m_130` | (only cleared) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadGuildMark` | - | `virtual`<br>`~CUgcDownloadGuildMark(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |

### Vftable `0x142f8ade0` · subobject +0x0 · 12 slots

COL `0x1432bb9c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x141871ee0` | `CUgcDownloadGuildMark::AddProxy` | yes |
| 9 | `0x141871fc0` | `CUgcDownloadGuildMark::MakePath` | yes |
| 10 | `0x1418720c0` | `CUgcDownloadGuildMark::ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8ae48` · subobject +0x8 · 1 slots

COL `0x1432bba50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877ec8` | `CUgcDownloadGuildMark::`<br>`~CUgcDownloadGuildMark` | yes |

Vftable symbol(s): `??_7CUgcDownloadGuildMark@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadGuildMark@@6BCPtred@@@`

## CUgcDownloadGuildPoster

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8ae58` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:338` · status partial

RTTI `CUgcDownloadGuildPoster` · TD `0x143a979b8` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `MS2Ptr<CUgcGuildPosterProxy>` | `m_spPoster` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadGuildPoster` | - | `virtual`<br>`~CUgcDownloadGuildPoster(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |

### Vftable `0x142f8ae58` · subobject +0x0 · 12 slots

COL `0x1432bba78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x141872550` | `CUgcDownloadGuildPoster::AddProxy` | yes |
| 9 | `0x141872630` | `CUgcDownloadGuildPoster::MakePath` | yes |
| 10 | `0x141872730` | `CUgcDownloadGuildPoster::ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8aec0` · subobject +0x8 · 1 slots

COL `0x1432bbb08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877ed4` | `CUgcDownloadGuildPoster::`<br>`~CUgcDownloadGuildPoster` | yes |

Vftable symbol(s): `??_7CUgcDownloadGuildPoster@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadGuildPoster@@6BCPtred@@@`

## CUgcDownloadItemIcon

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8ac00` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:279` · status partial

RTTI `CUgcDownloadItemIcon` · TD `0x143a978c0` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcItemIconPC> >` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadItemIcon` | - | `virtual`<br>`~CUgcDownloadItemIcon()` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |

### Vftable `0x142f8ac00` · subobject +0x0 · 12 slots

COL `0x1432bb6e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x141870650` | `CUgcDownloadItemIcon::AddProxy` | yes |
| 9 | `0x141870740` | `CUgcDownloadItemIcon::MakePath` | yes |
| 10 | `0x141870840` | `CUgcDownloadItemIcon::ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8ac68` · subobject +0x8 · 1 slots

COL `0x1432bb770` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877ee0` | `CUgcDownloadItemIcon::~CUgcDownloadItemIcon` | yes |

Vftable symbol(s): `??_7CUgcDownloadItemIcon@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadItemIcon@@6BCPtred@@@`

## CUgcDownloadParam

**class** · size 0xa8 (pin) · bases `CPtred` (source) · vftable `0x142f8aa88` · source `src/ms2/client/ms2/ugcmanager.h:179` · status partial

RTTI `CUgcDownloadParam` · TD `0x143a97848` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | the content kind (1 equip, 2 cube, 3<br>banner, ...) |
| +0x20 | `CUgcUserProxy` | `m_user` |  |
| +0x60 | `CUgcUploadProxy` | `m_upload` |  |
| +0x98 | `CString` | `m_strUrl` |  |
| +0xa0 | `int` | `m_bLocal` | the file is already on disk: load it,<br>no download |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadParam` | `0x14186ef80` | `virtual`<br>`~CUgcDownloadParam()` |

### Vftable `0x142f8aa88` · subobject +0x0 · 1 slots

COL `0x1432bb4f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141878520` | `CUgcDownloadParam::~CUgcDownloadParam` | yes |

Vftable symbol(s): `??_7CUgcDownloadParam@@6B@`

## CUgcDownloadProfile

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8acf0` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:303` · status partial

RTTI `CUgcDownloadProfile` · TD `0x143a97920` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcUserProxy> >` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadProfile` | - | `virtual`<br>`~CUgcDownloadProfile()` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void ProcessResult(`<br>`)` |

### Vftable `0x142f8acf0` · subobject +0x0 · 12 slots

COL `0x1432bb850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x1418712c0` | `CUgcDownloadProfile::AddProxy` | yes |
| 9 | `0x1418713a0` | `CUgcDownloadProfile::MakePath` | yes |
| 10 | `0x1418714a0` | `CUgcDownloadProfile::ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8ad58` · subobject +0x8 · 1 slots

COL `0x1432bb8e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877eec` | `CUgcDownloadProfile::~CUgcDownloadProfile` | yes |

Vftable symbol(s): `??_7CUgcDownloadProfile@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadProfile@@6BCPtred@@@`

## CUgcDownloadRidee

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8aed0` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:349` · status partial

RTTI `CUgcDownloadRidee` · TD `0x143a979e8` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcItemRidee> >` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadRidee` | - | `virtual ~CUgcDownloadRidee(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void ProcessResult(`<br>`)` |
| 4 | own | `OnDownloaded` | - | `virtual int OnDownloaded()` |

### Vftable `0x142f8aed0` · subobject +0x0 · 12 slots

COL `0x1432bbb30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x1418728d0` | `CUgcDownloadRidee::AddProxy` | yes |
| 9 | `0x1418729c0` | `CUgcDownloadRidee::MakePath` | yes |
| 10 | `0x141872ac0` | `CUgcDownloadRidee::ProcessResult` | yes |
| 11 | `0x141872cc0` | `CUgcDownloadRidee::OnDownloaded` | yes |

### Vftable `0x142f8af38` · subobject +0x8 · 1 slots

COL `0x1432bbbc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877ef8` | `CUgcDownloadRidee::~CUgcDownloadRidee` | yes |

Vftable symbol(s): `??_7CUgcDownloadRidee@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadRidee@@6BCPtred@@@`

## CUgcDownloadShopBanner

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8afc0` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:372` · status partial

RTTI `CUgcDownloadShopBanner` · TD `0x143a97a48` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcShopBannerProxy> >` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadShopBanner` | - | `virtual`<br>`~CUgcDownloadShopBanner(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |

### Vftable `0x142f8afc0` · subobject +0x0 · 12 slots

COL `0x1432bbca0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x1418730c0` | `CUgcDownloadShopBanner::AddProxy` | yes |
| 9 | `0x1418731a0` | `CUgcDownloadShopBanner::MakePath` | yes |
| 10 | `0x141873270` | `CUgcDownloadShopBanner::ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8b028` · subobject +0x8 · 1 slots

COL `0x1432bbd30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877f04` | `CUgcDownloadShopBanner::`<br>`~CUgcDownloadShopBanner` | yes |

Vftable symbol(s): `??_7CUgcDownloadShopBanner@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadShopBanner@@6BCPtred@@@`

## CUgcDownloadWeddingProfile

**class** · size unknown · bases `CUgcDownloadCtrl` (source) · vftable `0x142f8ad68` (base subobject) · source `src/ms2/client/ms2/ugcmanager.h:314` · status partial

RTTI `CUgcDownloadWeddingProfile` · TD `0x143a97950` · 2 RTTI vftables, 13 slots · flags: vtable-base-only, size-unknown, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CUgcDownloadCtrl` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `XBindStatusCallback` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x100 | `CAtlList<MS2Ptr<CUgcUserProxy> >` | `m_list` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcDownloadWeddingProfile` | - | `virtual`<br>`~CUgcDownloadWeddingProfile(`<br>`)` |
| 1 | own | `AddProxy` | - | `virtual void AddProxy(`<br>`IUgcProxy* pProxy)` |
| 2 | own | `MakePath` | - | `virtual void MakePath()` |
| 3 | own | `ProcessResult` | - | `virtual void`<br>`ProcessResult()` |

### Vftable `0x142f8ad68` · subobject +0x0 · 12 slots

COL `0x1432bb908` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187ca30` | `XBindStatusCallback::OnStartBinding` | - |
| 1 | `0x14187c9b0` | `XBindStatusCallback::GetPriority` | - |
| 2 | `0x14187c9e0` | `XBindStatusCallback::OnLowResource` | - |
| 3 | `0x14186f740` | `CUgcDownloadCtrl::OnProgress` | yes |
| 4 | `0x14187ca50` | `XBindStatusCallback::OnStopBinding` | - |
| 5 | `0x14187c990` | `XBindStatusCallback::GetBindInfo` | - |
| 6 | `0x14187c9c0` | `XBindStatusCallback::OnDataAvailable` | - |
| 7 | `0x14187c9f0` | `XBindStatusCallback::OnObjectAvailable` | - |
| 8 | `0x141871a80` | `CUgcDownloadWeddingProfile::AddProxy` | yes |
| 9 | `0x141871b60` | `CUgcDownloadWeddingProfile::MakePath` | yes |
| 10 | `0x141871c60` | `CUgcDownloadWeddingProfile::ProcessResult` | yes |
| 11 | `0x1418786e0` | `CUgcDownloadCtrl::OnDownloaded` | - |

### Vftable `0x142f8add0` · subobject +0x8 · 1 slots

COL `0x1432bb998` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141877f10` | `CUgcDownloadWeddingProfile::`<br>`~CUgcDownloadWeddingProfile` | yes |

Vftable symbol(s): `??_7CUgcDownloadWeddingProfile@@6BXBindStatusCallback@@@`, `??_7CUgcDownloadWeddingProfile@@6BCPtred@@@`

## CUgcHttpClient

**class** · size 0x30de0 (pin) · vftable `0x142e3ebd0` · source `src/ms2/client/ms2/ugchttpclient.h:14` · status partial

RTTI `CUgcHttpClient` · TD `0x143a78db0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `void*` | `m_hInternet` | InternetOpenA handle |
| +0x10 | `void*` | `m_hConnect` | InternetConnectA handle |
| +0x18 | `void*` | `m_hRequest` | HttpOpenRequestA handle |
| +0x20 | `int` | `m_nResult` | the last request's byte count |
| +0x24 | `char` | `m_szBody[100000]` | the response body |
| +0x186c4 | `char` | `m_szHeader[100044]` | the response header block |
| +0x30d90 | `CByteBuffer` | `m_buffer` | the request payload |
| +0x30dd0 | `int` | `m_nStatus` | the HTTP status |
| +0x30dd8 | `CString` | `m_strError` | the last error text |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcHttpClient` | `0x140dfa200` | `virtual ~CUgcHttpClient(`<br>`)` |

### Vftable `0x142e3ebd0` · subobject +0x0 · 1 slots

COL `0x143276140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dfbff0` | `CUgcHttpClient::~CUgcHttpClient` | yes |

Vftable symbol(s): `??_7CUgcHttpClient@@6B@`

## CUgcImageConverter

**class** · size 0x38 (pin) · vftable unknown · source `src/ms2/client/ms2/ugcmanager.h:88` · status full

flags: assumed-names

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strSrcFile` |  |
| +0x08 | `CStringW` | `m_strDstFile` |  |
| +0x10 | `int` | `m_nState` | 1 once a destination is chosen |
| +0x18 | `IDirect3DTexture9*` | `m_pSrcTexture` |  |
| +0x20 | `IDirect3DTexture9*` | `m_pDstTexture` |  |
| +0x28 | `int` | `m_nWidth` |  |
| +0x2c | `int` | `m_nHeight` |  |
| +0x30 | `int` | `m_nDepth` |  |
| +0x34 | `int` | `m_nMipLevels` |  |

## CUGCMapItem

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142e3ee30` · source `src/ms2/client/ms2/ugcmapitem.h:17` · status full

RTTI `CUGCMapItem` · TD `0x143a78dd8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_nItemId` |  |
| +0x20 | `__int64` | `m_nUid` |  |
| +0x28 | `__int64` | `m_nCount` |  |
| +0x30 | `MS2Ptr<CUgcItemLook>` | `m_spLook` |  |

### Vftable `0x142e3ee30` · subobject +0x0 · 1 slots

COL `0x1432761b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dfd410` | `CUGCMapItem::~CUGCMapItem` | - |

Vftable symbol(s): `??_7CUGCMapItem@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:9356`

## CUgcSignCinematicComponent

**class** · size 0x38 (scan) · bases `CCinematicComponent` (source) · vftable `0x142ea6d38` · source `src/ms2/client/ms2/cinematiccomponent.h:191` · status partial

RTTI `CUgcSignCinematicComponent` · TD `0x143a821c0` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCinematicComponent` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcSignCinematicComponent` | `0x141080940` | `virtual`<br>`~CUgcSignCinematicComponent(`<br>`)` |
| 2 | own | `vfunc_2` | `0x141080970` | `virtual int vfunc_2(`<br>`int nMsg)` |
| 3 | own | `vfunc_3` | `0x141082eb0` | `virtual int vfunc_3(`<br>`)` |
| 5 | own | `vfunc_5` | `0x141080c20` | `virtual void vfunc_5(`<br>`ASObj& obj)` |

### Vftable `0x142ea6d38` · subobject +0x0 · 6 slots

COL `0x1432870c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141082bc0` | `CUgcSignCinematicComponent::`<br>`~CUgcSignCinematicComponent` | yes |
| 1 | `0x141083070` | `CCinematicComponent::vfunc_1` | yes |
| 2 | `0x141080970` | `CUgcSignCinematicComponent::vfunc_2` | yes |
| 3 | `0x141082eb0` | `CUgcSignCinematicComponent::vfunc_3` | yes |
| 4 | `0x1410830c0` | `CCinematicComponent::vfunc_4` | yes |
| 5 | `0x141080c20` | `CUgcSignCinematicComponent::vfunc_5` | yes |

Vftable symbol(s): `??_7CUgcSignCinematicComponent@@6B@`

## CUIService

**class** · size 0x270 (scan) · bases `efd::ISystemService`, `TSingleton<CUIService>` (source) · vftable `0x142fe2580` (base subobject) · source `src/ms2/client/ms2/uiservice.h:112` · status partial

RTTI `name` · TD `0x143a9cbd0` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // uiservice.h - CUIService (RTTI name, efd system service class id 0x06100004, display name "CUIService"): the client's

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`CUIService>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `void*` | `m_pEntitySvc28` | (OnInit:<br>FUN_14168ab40(service<br>manager)) |
| +0x30 | `void*` | `m_pWorldSvc30` | (OnInit:<br>FUN_1411d15b0(service<br>manager)) |
| +0x38 | `Unk_UisPtr8` | `m_x38` | ctor 0x1416ae2a0, dtor<br>0x1416aecf0 |
| +0x40 | `ATL::CAtlMap<`<br>`eUIClassID, MS2Ptr<`<br>`UIObject> >` | `m_mapA` | ctor 0x141aed9e0, clear<br>0x141af0f00, dtor<br>0x141aee190 |
| +0x88 | `ATL::CAtlMap<`<br>`eUIClassID, MS2Ptr<`<br>`UIDialog> >` | `m_mapDlg` | class id -> dialog, ctor<br>0x141aed8f0, clear<br>0x141af0df0 |
| +0xd0 | `ATL::CAtlMap<`<br>`CStringA, MS2Ptr<`<br>`UIObject>, ATL::`<br>`CStringElementTraitsI<`<br>`CStringA> >` | `m_mapC` | name -> dialog, ctor<br>0x141aed800, clear<br>0x141af0ce0 |
| +0x118 | `int` | `m_nMode` | initial 0x3ed |
| +0x11c | `int` | `m_n11c` |  |
| +0x120 | `bool` | `m_b120` |  |
| - | `char` | `m_pad_121[3]` |  |
| +0x124 | `int` | `m_n124` |  |
| +0x128 | `int` | `m_n128` |  |
| +0x12c | `int` | `m_n12c` |  |
| +0x130 | `int` | `m_n130` |  |
| +0x134 | `int` | `m_nCursor` | 0..3 |
| +0x138 | `Unk_UisMap` | `m_mapOpen` | scene id -> 0/1<br>(CAtlMap<int,int>; ctor<br>0x140163400) |
| +0x180 | `Unk_UisMap` | `m_mapOpen2` |  |
| +0x1c8 | `Unk_UisList` | `m_listOpen` | CAtlList<int>, ctor<br>0x141926ff0 |
| +0x1f8 | `Unk_UisList` | `m_listClose` |  |
| +0x228 | `Unk_UisLogger` | `m_log` | GFxLogger |
| +0x238 | `CStringA` | `m_strTable` |  |
| +0x240 | `CCacheData` | `m_cache` |  |
| +0x268 | `NiPointer<`<br>`NiDebugVisualizationClick>` | `m_spDebugClick` | NiPointer glue<br>0x141aedd80 /<br>0x141aee240 /<br>0x141aee3b0 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUIService` | `0x141ad91c0` | `virtual ~CUIService()` |
| 1 | own | `GetDisplayName` | `0x141ad9330` | `virtual const char*`<br>`GetDisplayName() const` |
| 2 | own | `OnPreInit` | `0x141adea90` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `OnInit` | `0x141adeb70` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 4 | own | `OnTick` | `0x141adecf0` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 5 | own | `OnShutdown` | `0x141adeff0` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142fe2580` · subobject +0x0 · 16 slots

COL `0x1432c8768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aeebe0` | `CUIService::DeleteThis` | - |
| 1 | `0x141aef7c0` | `CUIService::IncRefCount` | - |
| 2 | `0x141aeeba0` | `CUIService::DecRefCount` | - |
| 3 | `0x141aef6b0` | `CUIService::GetRefCount` | - |
| 4 | `0x141af1b60` | `CUIService::TypeCast` | - |
| 5 | `0x141af1b10` | `CUIService::TypeCast` | - |
| 6 | `0x141aef320` | `CUIService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141aee7b0` | `CUIService::~CUIService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x141adea90` | `CUIService::OnPreInit` | yes |
| 12 | `0x141adeb70` | `CUIService::OnInit` | yes |
| 13 | `0x141adecf0` | `CUIService::OnTick` | yes |
| 14 | `0x141adeff0` | `CUIService::OnShutdown` | yes |
| 15 | `0x141ad9330` | `CUIService::GetDisplayName` | yes |

### Vftable `0x142fe2608` · subobject +0x18 · 1 slots

COL `0x1432c8828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aee598` | `CUIService::~CUIService` | yes |

Vftable symbol(s): `??_7CUIService@@6BISystemService@efd@@@`, `??_7CUIService@@6B?$TSingleton@VCUIService@@@@@`

## CUploadFile

**class** · size 0x58 (pin) · bases `CPtred` (source) · vftable `0x142f8dd48` · source `src/ms2/client/ms2/ugcmanager.h:27` · status full

RTTI `CUploadFile` · TD `0x143a97df8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // A local image file offered for upload (0x58, vftable 0x142f8dd48; ugcmanager.cpp#4). Name from RTTI.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strName` | file name with extension |
| +0x20 | `CStringW` | `m_strPath` | full path |
| +0x28 | `__int64` | `m_tWrite` |  |
| +0x30 | `__int64` | `m_tCreate` |  |
| +0x38 | `CStringW` | `m_strTitle` | file name without extension |
| +0x40 | `CStringW` | `m_strExt` | extension with the dot |
| +0x48 | `CStringW` | `m_strThumbDir` |  |
| +0x50 | `CStringW` | `m_strThumbPath` |  |

### Vftable `0x142f8dd48` · subobject +0x0 · 1 slots

COL `0x1432bc2e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418947d0` | `CUploadFile::~CUploadFile` | - |

Vftable symbol(s): `??_7CUploadFile@@6B@`

## CUserCommandCli

**class** · size 0x120 (pin) · bases `TSingleton<CUserCommandCli>` (source) · vftable `0x142efb0a0` · source `src/ms2/client/ms2/usercommandcli.h:25` · status partial

RTTI `CUserCommandCli` · TD `0x143a884d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CUserCommandCli: RTTI; method names inferred except FUN_ addresses.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CUserCommandCli>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x98 | `ATL::CAtlMap<CStringW,`<br>`MS2Ptr<TUserCommandInfo>`<br>`,ATL::`<br>`CStringElementTraitsI<`<br>`CStringW>>` | `aliases` | case-insensitive (GetNode<br>0x141371c80) |
| +0xe0 | `ATL::CRBMap<int,MS2Ptr<`<br>`TUserCommandInfo>>` | `ordered` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUserCommandCli` | - | `virtual ~CUserCommandCli()` |

### Vftable `0x142efb0a0` · subobject +0x0 · 1 slots

COL `0x143293e78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141371490` | `CUserCommandCli::~CUserCommandCli` | yes |

Vftable symbol(s): `??_7CUserCommandCli@@6B@`

## CUserReportData

**class** · size 0x118 (pin) · bases `CPtred` (source) · vftable `0x142e0fff8` · source `src/ms2/client/ms2/ms2clientplatformbase.h:26` · status partial

RTTI `CUserReportData` · TD `0x143a72f40` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_ReportId` | `m_id` |  |
| - | `int` | `m_n28` |  |
| +0x2c | `int` | `m_nType` |  |
| +0x30 | `CStringW` | `m_strTitle` |  |
| - | `CStringW` | `m_str38` |  |
| - | `__int64` | `m_n40` |  |
| - | `__int64` | `m_n48` |  |
| - | `CStringA` | `m_str50` |  |
| - | `int` | `m_n58` |  |
| - | `__int64` | `m_n60` |  |
| - | `__int64` | `m_n68` |  |
| - | `int` | `m_n70` |  |
| - | `int` | `m_n74` |  |
| - | `CStringW` | `m_str78` |  |
| - | `CStringW` | `m_str80` |  |
| - | `__int64` | `m_n88` |  |
| +0x90 | `int` | `m_n90` | (4 bytes, as SetField90 0x141a89850<br>stores) |
| - | `CStringW` | `m_str98` |  |
| - | `__int64` | `m_na0` |  |
| - | `__int64` | `m_na8` |  |
| - | `CStringW` | `m_strb0` |  |
| - | `CStringW` | `m_strb8` |  |
| - | `__int64` | `m_nc0` |  |
| - | `CStringA` | `m_strc8` |  |
| - | `CStringW` | `m_strd0` |  |
| - | `__int64` | `m_nd8` |  |
| - | `__int64` | `m_ne0` |  |
| - | `__int64` | `m_ne8` |  |
| - | `int` | `m_nf0` |  |
| - | `__int64` | `m_nf8` |  |
| - | `CStringW` | `m_str100` |  |
| - | `CStringA` | `m_str108` |  |
| - | `int` | `m_n110` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUserReportData` | `0x140c75120` | `virtual ~CUserReportData(`<br>`)` |

### Vftable `0x142e0fff8` · subobject +0x0 · 1 slots

COL `0x143269e20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c773c0` | `CUserReportData::~CUserReportData` | yes |

Vftable symbol(s): `??_7CUserReportData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uicommon.cpp:285`, `src/ms2/client/ms2/uirealestatedialog.cpp:57`

## Customize

**class** · size 0x88 (pin) · bases `CPtred`, `UIItemEventListener` (source) · vftable `0x142e1daa8` (base subobject) · source `src/ms2/client/ms2/customize.h:25` · status partial

RTTI `Customize` · TD `0x143a74220` · 2 RTTI vftables, 36 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // customize.h - Customize (RTTI .?AVCustomize@@, 0x88 bytes, ctor 0x140cd1570, dtor 0x140cd16e0): the controller of the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `UIItemEventListener` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nObjectId` |  |
| +0x28 | `MS2Ptr<Equipment>` | `m_spEquipment` |  |
| +0x38 | `IItemCustomizeEventListener*` | `m_pListener` |  |
| +0x40 | `ATL::CAtlList<`<br>`Unk_InventoryEquipSlot>` | `m_lstHiddenSlots` | slots with the<br>"Customize" tag |
| +0x70 | `bool` | `m_bPreview` |  |
| +0x74 | `int` | `m_nPalette` |  |
| +0x78 | `MS2Ptr<`<br>`BeautyShopContext>` | `m_spContext` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Customize` | `0x140cd16e0` | `virtual ~Customize()` |
| 21 | own | `vfunc_21` | `0x140cd3ae0` | `virtual void vfunc_21(void* p)` |
| 22 | own | `vfunc_22` | `0x140cd3ba0` | `virtual void vfunc_22(void* p)` |
| 24 | own | `vfunc_24` | `0x140cd3c60` | `virtual void vfunc_24(void* p)` |
| 25 | own | `vfunc_25` | `0x140cd3d40` | `virtual void vfunc_25(void* p)` |

### Vftable `0x142e1daa8` · subobject +0x0 · 1 slots

COL `0x14326c890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cd53a0` | `Customize::~Customize` | yes |

### Vftable `0x142e1dab8` · subobject +0x18 · 35 slots

COL `0x14326c940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cd5290` | `Customize::~Customize` | yes |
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
| 21 | `0x140cd3ae0` | `Customize::vfunc_21` | yes |
| 22 | `0x140cd3ba0` | `Customize::vfunc_22` | yes |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x140cd3c60` | `Customize::vfunc_24` | yes |
| 25 | `0x140cd3d40` | `Customize::vfunc_25` | yes |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

Vftable symbol(s): `??_7Customize@@6BCPtred@@@`, `??_7Customize@@6BUIItemEventListener@@@`

*Nested types:* `BeautyShopContext`, `EditItems`, `CloneItems`, `Equipment`

## CustomizedTextureGeneratorMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d1c30` · source `src/ms2/client/ms2/material/ms2materials.h:262` · status partial

RTTI `CustomizedTextureGeneratorMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GenerateVertexShadeTree` | - | `virtual bool`<br>`GenerateVertexShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 1 | own | `GeneratePixelShadeTree` | - | `virtual bool`<br>`GeneratePixelShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 2 | own | `HandleApplyFog` | - | `virtual bool`<br>`HandleApplyFog(Context&`<br>`kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkUnfoggedColor,`<br>`NiMaterialResource*&`<br>`pkFogOutput)` |

Vftable symbol(s): `??_7CustomizedTextureGeneratorMaterial@@6B@`

## CVibrateCameraEffect

**class** · size 0x58 (pin) · bases `CCameraEffect` (source) · vftable `0x142dd5d00` · source `src/ms2/client/ms2/camera.h:93` · status partial

RTTI `CVibrateCameraEffect` · TD `0x143a6c7b0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCameraEffect` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `float` | `m_fFrequency` |  |
| +0x2c | `float` | `m_fAmplitude` |  |
| +0x30 | `float` | `m_fMinScale` |  |
| +0x38 | `double` | `m_fFadeStart` |  |
| +0x40 | `Vector3` | `m_ptDir` |  |
| +0x4c | `int` | `m_bNegative` |  |
| +0x50 | `int` | `m_bVertical` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CVibrateCameraEffect` | `0x140ae9520` | `virtual`<br>`~CVibrateCameraEffect(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140ae9550` | `virtual bool vfunc_1(`<br>`double fTime, Vector3&`<br>`ptLook, Vector3&`<br>`ptUp)` |

### Vftable `0x142dd5d00` · subobject +0x0 · 2 slots

COL `0x14325dbd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae9860` | `CVibrateCameraEffect::~CVibrateCameraEffect` | yes |
| 1 | `0x140ae9550` | `CVibrateCameraEffect::vfunc_1` | yes |

Vftable symbol(s): `??_7CVibrateCameraEffect@@6B@`

## CVibrateEffect

**class** · size 0x30 (pin) · bases `CEffect` (source) · vftable `0x142ff4098` · source `src/ms2/client/ms2/vibrateeffectparam.h:30` · status partial

RTTI `CVibrateEffect` · TD `0x143a9e2e0` · 1 RTTI vftables, 13 slots · flags: no-fields, rtti-vftables

> // ms_RTTI 0x143af7710 (GetRTTI 0x141b72f50).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CVibrateEffect` | `0x141b728e0` | `virtual ~CVibrateEffect(`<br>`)` |
| 3 | own | `vfunc_3` | `0x141b72bd0` | `virtual bool vfunc_3(`<br>`const CEffectParam* pParam,`<br>`Unk_EffectTarget* pTarget)` |
| 7 | own | `vfunc_7` | `0x141b72e70` | `virtual void vfunc_7()` |
| 9 | own | `vfunc_9` | `0x141b72e00` | `virtual bool vfunc_9()` |
| 12 | own | `vfunc_12` | `0x141b72f40` | `virtual int vfunc_12()` |

### Vftable `0x142ff4098` · subobject +0x0 · 13 slots

COL `0x1432caf90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b72ea0` | `CVibrateEffect::~CVibrateEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141b72f50` | `CVibrateEffect::GetRTTI` | - |
| 3 | `0x141b72bd0` | `CVibrateEffect::vfunc_3` | yes |
| 4 | `0x14119f190` | `CEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x141b72e70` | `CVibrateEffect::vfunc_7` | yes |
| 8 | `0x14119f220` | `CEffect::vfunc_8` | yes |
| 9 | `0x141b72e00` | `CVibrateEffect::vfunc_9` | yes |
| 10 | `0x14119f2f0` | `CEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x141b72f40` | `CVibrateEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7CVibrateEffect@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_14011f750_mixedheaderstatics.cpp:27`

## CVibrateEffectParam

**class** · size 0x58 (pin) · bases `CEffectParam` (source) · vftable `0x142ff4050` · source `src/ms2/client/ms2/vibrateeffectparam.h:8` · status full

RTTI `CVibrateEffectParam` · TD `0x143a9e2b0` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `float` | `m_fFreq` | "freq" |
| +0x4c | `float` | `m_fAmp` | "amp" |
| +0x50 | `float` | `m_fDamping` | "damping" = 1 |
| +0x54 | `float` | `m_fDampingTime` | "dampingTime" = 0 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141b72690` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 2 | own | `vfunc_2` | `0x141b72730` | `virtual bool vfunc_2()` |
| 6 | own | `vfunc_6` | `0x141b727b0` | `virtual CEffectPtr vfunc_6()` |
| 7 | own | `vfunc_7` | `0x141b72850` | `virtual bool vfunc_7(`<br>`Unk_EffectTarget* p)` |

### Vftable `0x142ff4050` · subobject +0x0 · 8 slots

COL `0x1432caf08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b72f00` | `CVibrateEffectParam::~CVibrateEffectParam` | - |
| 1 | `0x141b72690` | `CVibrateEffectParam::vfunc_1` | yes |
| 2 | `0x141b72730` | `CVibrateEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x141b727b0` | `CVibrateEffectParam::vfunc_6` | yes |
| 7 | `0x141b72850` | `CVibrateEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7CVibrateEffectParam@@6B@`

## CWarehouseItem

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142da71c8` · source `src/ms2/client/ms2/warehouseitem.h:16` · status full

RTTI `CWarehouseItem` · TD `0x143a67820` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CItem>` | `m_spItem` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CWarehouseItem` | `0x1408fb930` | `virtual ~CWarehouseItem(`<br>`)` |

### Vftable `0x142da71c8` · subobject +0x0 · 1 slots

COL `0x143251738` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408fc7b0` | `CWarehouseItem::~CWarehouseItem` | yes |

Vftable symbol(s): `??_7CWarehouseItem@@6B@`

## CWarehouseItemTable

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/warehouseitem.h:31` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `ATL::CRBMap<unsigned __int64, MS2Ptr<`<br>`CWarehouseItem> >` | `m_items` |  |

## CWarFogEffect

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142ff44f0` · source `src/ms2/client/ms2/warfogeffect.h:55` · status full

RTTI `CWarFogEffect` · TD `0x143a9e338` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `NiPointer<CMesh>` | `m_spMesh` |  |
| +0x20 | `float` | `m_fRadius` | (ctor -1) |
| +0x24 | `bool` | `m_bFlag24` | (ctor true) |
| +0x28 | `float` | `m_fAlpha` | (ctor 0.45) |
| +0x2c | `bool` | `m_bFlag2c` |  |
| +0x30 | `float` | `m_fZ` | smoothed centre height |
| +0x34 | `unsigned int` | `m_nTick` | last refit tick |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CWarFogEffect` | `0x141b73360` | `virtual ~CWarFogEffect()` |

### Vftable `0x142ff44f0` · subobject +0x0 · 1 slots

COL `0x1432cb0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b744a0` | `CWarFogEffect::~CWarFogEffect` | yes |

Vftable symbol(s): `??_7CWarFogEffect@@6B@`

## CWeaponAction

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142ff4700` · source `src/ms2/client/ms2/weaponactiontable.h:14` · status full

RTTI `CWeaponAction` · TD `0x143a9e390` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nRightHand` | "rh" |
| +0x1c | `int` | `m_nLeftHand` | "lh" |
| +0x20 | `int` | `m_nNormalAttack` | "normalAttack" |
| +0x28 | `CString` | `m_strPrefix` | "actionprefix" |

### Vftable `0x142ff4700` · subobject +0x0 · 1 slots

COL `0x1432cb168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b75280` | `CWeaponAction::~CWeaponAction` | - |

Vftable symbol(s): `??_7CWeaponAction@@6B@`

## CWeaponActionTable

**class** · size 0x8 (pin) · bases `CValidData<CWeaponActionTable>` (source) · vftable `0x142ff4730` · source `src/ms2/client/ms2/weaponactiontable.h:42` · status partial

RTTI `name` · TD `0x143a9e360` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // weaponactiontable.h - CWeaponActionTable (RTTI name): the weapon action tables read from Table/weaponAction.xml. A

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CValidData<class`<br>`CWeaponActionTable>` | 0 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| static | `ActionList` | `s_actions` |  |
| static | `AllowMap` | `s_allows` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CWeaponActionTable` | `0x141b746c0` | `virtual`<br>`~CWeaponActionTable()` |

### Vftable `0x142ff4730` · subobject +0x0 · 1 slots

COL `0x1432cb268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b752c0` | `CWeaponActionTable::~CWeaponActionTable` | yes |

Vftable symbol(s): `??_7CWeaponActionTable@@6B@`

## CWeaponAllow

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142ff4710` · source `src/ms2/client/ms2/weaponactiontable.h:29` · status full

RTTI `CWeaponAllow` · TD `0x143a9e3b8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<int>` | `m_leftHands` | "lh" (comma separated) |

### Vftable `0x142ff4710` · subobject +0x0 · 1 slots

COL `0x1432cb1e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b75300` | `CWeaponAllow::~CWeaponAllow` | - |

Vftable symbol(s): `??_7CWeaponAllow@@6B@`

## CWindowService

**class** · size 0xd8 (pin) · bases `efd::Win32PlatformService`, `TSingleton<CWindowService>` (source) · vftable `0x142ff7eb8` (base subobject) · source `src/ms2/client/ms2/windowservice.h:21` · status partial

RTTI `name` · TD `0x143a9ea28` · 2 RTTI vftables, 19 slots · flags: vtable-base-only, rtti-vftables

> // CWindowService (RTTI name): the game's Win32 window service. It derives from the engine's efd::Win32PlatformService and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::`<br>`Win32PlatformService` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `TSingleton<class`<br>`CWindowService>` | 184 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc0 | `CMenu` | `m_menu` |  |
| +0xd0 | `bool` | `m_bMaximize` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CWindowService` | `0x141b90d90` | `virtual ~CWindowService(`<br>`)` |
| 1 | own | `OnTick` | `0x141b93470` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 2 | own | `InitInstance` | `0x141b934f0` | `virtual BOOL InitInstance(`<br>`HINSTANCE hInstance, int`<br>`nCmdShow)` |
| 3 | own | `RegisterClass` | `0x141b93740` | `virtual ATOM RegisterClass(`<br>`HINSTANCE hInstance)` |

### Vftable `0x142ff7eb8` · subobject +0x0 · 18 slots

COL `0x1432cc178` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b93df0` | `efd::Win32PlatformService::DeleteThis` | - |
| 1 | `0x141b93ed0` | `efd::Win32PlatformService::IncRefCount` | - |
| 2 | `0x141b93db0` | `efd::Win32PlatformService::DecRefCount` | - |
| 3 | `0x141b93e70` | `efd::Win32PlatformService::GetRefCount` | - |
| 4 | `0x141b93f80` | `efd::Win32PlatformService::TypeCast` | - |
| 5 | `0x141b93f30` | `efd::Win32PlatformService::TypeCast` | - |
| 6 | `0x141b93e40` | `efd::Win32PlatformService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141b93d50` | `CWindowService::~CWindowService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x14209c830` | `efd::Win32PlatformService::OnPreInit` | - |
| 12 | `0x14209cf40` | `efd::ISystemService::OnInit` | - |
| 13 | `0x141b93470` | `CWindowService::OnTick` | yes |
| 14 | `0x14209cf80` | `efd::ISystemService::OnShutdown` | - |
| 15 | `0x14209c700` | `efd::Win32PlatformService::GetDisplayName` | - |
| 16 | `0x141b934f0` | `CWindowService::InitInstance` | yes |
| 17 | `0x141b93740` | `CWindowService::RegisterClassA` | yes |

### Vftable `0x142ff7f50` · subobject +0xb8 · 1 slots

COL `0x1432cc2a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b93ca0` | `CWindowService::~CWindowService` | yes |

Vftable symbol(s): `??_7CWindowService@@6BWin32PlatformService@efd@@@`, `??_7CWindowService@@6B?$TSingleton@VCWindowService@@@@@`

## CWireframeManager

**class** · size 0x48 (pin) · bases `NiRefObject` (source) · vftable `0x142ff7ff0` · source `src/ms2/client/ms2/wireframemanager.h:35` · status partial

RTTI `CWireframeManager` · TD `0x143a9ea80` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

> // wireframemanager.h - CWireframeManager (RTTI .?AVCWireframeManager@@, 0x48 bytes, NiRefObject): the world service's

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `ATL::CAtlList<egf::EntityPtr,`<br>`Unk_WfEntTraits>` | `m_entities` | (block size 10) |
| +0x40 | `bool` | `m_bWireframe` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CWireframeManager` | `0x141b94030` | `virtual`<br>`~CWireframeManager()` |
| 2 | own | `vfunc_2` | `0x141b947e0` | `virtual const void*`<br>`vfunc_2()` |

### Vftable `0x142ff7ff0` · subobject +0x0 · 3 slots

COL `0x1432cc2d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b944d0` | `CWireframeManager::~CWireframeManager` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141b947e0` | `CWireframeManager::vfunc_2` | yes |

Vftable symbol(s): `??_7CWireframeManager@@6B@`

## CZlibPacket

**class** · size 0xa8 (pin) · bases `CPtred` (source) · vftable `0x142f5f9e8` · source `src/ms2/client/ms2/scenestategame.cpp:10982` · status full

RTTI `CZlibPacket` · TD `0x143a94ac0` · 1 RTTI vftables, 1 slots · flags: unit-local-view, rtti-vftables

> // The compressed sub packet (efd RTTI "CZlibPacket"; ctor 0x141746040, vftable 0x142f5f9e8).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_CompressedStream` | `m_stream` |  |
| +0xa0 | `bool` | `m_bDirty` |  |

### Vftable `0x142f5f9e8` · subobject +0x0 · 1 slots

COL `0x1432b2c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141747750` | `CZlibPacket::~CZlibPacket` | - |

Vftable symbol(s): `??_7CZlibPacket@@6B@`

## DecoEditService

**class** · size 0xb8 (pin) · bases `efd::ISystemService`, `IWorldServiceCallback`, `TSingleton<DecoEditService>` (source) · vftable `0x142eb4e58` (base subobject) · source `src/ms2/client/ms2/decoeditservice.h:133` · status partial

RTTI `name` · TD `0x143a82e48` · 3 RTTI vftables, 25 slots · flags: vtable-base-only, rtti-vftables

> // decoeditservice.h - DecoEditService (RTTI name): efd system service (class id 0x06100014) behind the housing "deco"

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 24 | -1 | 0 | 0 | 64 | yes |
| 5 | `TSingleton<class`<br>`DecoEditService>` | 32 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x2c | `int` | `m_nBrush` | selected brush (0 paint, 1<br>noise) |
| +0x30 | `MS2Ptr<DecoLayer>` | `m_spLayer` | selected layer |
| +0x40 | `ATL::CRBMap<CString,`<br>`MS2Ptr<DecoLayer> >` | `m_mapLayers` | name -> layer |
| +0x70 | `ATL::CAtlMap<int,`<br>`MS2Ptr<EditBrush>,`<br>`Unk_BrushKeyTraits>` | `m_mapBrushes` | brush id -> brush |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DecoEditService` | `0x14116f7b0` | `virtual ~DecoEditService(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141170970` | `virtual void vfunc_1(int`<br>`nMap)` |
| 2 | own | `GetDisplayName` | `0x14116f850` | `virtual const char*`<br>`GetDisplayName() const` |
| 3 | own | `OnInit` | `0x141170590` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 4 | own | `vfunc_4` | `0x1411709a0` | `virtual void vfunc_4(int`<br>`nMap)` |
| 5 | own | `OnTick` | `0x141170730` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 6 | own | `OnShutdown` | `0x141170930` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142eb4e58` · subobject +0x0 · 16 slots

COL `0x143289188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411713a0` | `DecoEditService::DeleteThis` | - |
| 1 | `0x141171ab0` | `DecoEditService::IncRefCount` | - |
| 2 | `0x141171360` | `DecoEditService::DecRefCount` | - |
| 3 | `0x141171880` | `DecoEditService::GetRefCount` | - |
| 4 | `0x141173a90` | `DecoEditService::TypeCast` | - |
| 5 | `0x141173a40` | `DecoEditService::TypeCast` | - |
| 6 | `0x141171710` | `DecoEditService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141171180` | `DecoEditService::~DecoEditService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x14209cf60` | `efd::ISystemService::OnPreInit` | - |
| 12 | `0x141170590` | `DecoEditService::OnInit` | yes |
| 13 | `0x141170730` | `DecoEditService::OnTick` | yes |
| 14 | `0x141170930` | `DecoEditService::OnShutdown` | yes |
| 15 | `0x14116f850` | `DecoEditService::GetDisplayName` | yes |

### Vftable `0x142eb4ee0` · subobject +0x18 · 8 slots

COL `0x1432892c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x141170970` | `DecoEditService::vfunc_1` | yes |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x1411709a0` | `DecoEditService::vfunc_4` | yes |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

### Vftable `0x142eb4f28` · subobject +0x20 · 1 slots

COL `0x1432892f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411710b0` | `DecoEditService::~DecoEditService` | yes |

Vftable symbol(s): `??_7DecoEditService@@6BISystemService@efd@@@`, `??_7DecoEditService@@6BIWorldServiceCallback@@@`, `??_7DecoEditService@@6B?$TSingleton@VDecoEditService@@@@@`

## DecoItem

**class** · size 0x168 (pin) · bases `GameObject` (source) · vftable `0x142eb5268` (base subobject) · source `src/ms2/client/ms2/decoeditservice.h:46` · status partial

RTTI `name` · TD `0x143a82ea8` · 2 RTTI vftables, 63 slots · flags: vtable-base-only, rtti-vftables

> // DecoItem (RTTI name, class id 0x06200014) is the GameObject that shows one asset (a .nif scene graph or a .kfm

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `bool` | `m_bKfm` | the asset is a .kfm |
| +0x148 | `ATL::CAtlArray<NiTransform>` | `m_aXf` | the instance transforms |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DecoItem` | `0x141174060` | `virtual ~DecoItem()` |
| 9 | own | `vfunc_9` | `0x141174d50` | `virtual void vfunc_9(void* p)` |
| 10 | own | `vfunc_10` | `0x141174e40` | `virtual int vfunc_10()` |
| 11 | own | `vfunc_11` | `0x141174f10` | `virtual int vfunc_11()` |
| 12 | own | `vfunc_12` | `0x141175030` | `virtual void vfunc_12()` |
| 14 | own | `vfunc_14` | `0x141175050` | `virtual void vfunc_14()` |
| 53 | own | `vfunc_53` | `0x141174550` | `virtual void vfunc_53(float f)` |

### Vftable `0x142eb5268` · subobject +0x0 · 57 slots

COL `0x143289340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1411767f0` | `DecoItem::TypeCast` | - |
| 5 | `0x1411767a0` | `DecoItem::TypeCast` | - |
| 6 | `0x141175c20` | `DecoItem::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141175530` | `DecoItem::~DecoItem` | yes |
| 9 | `0x141174d50` | `DecoItem::vfunc_9` | yes |
| 10 | `0x141174e40` | `DecoItem::vfunc_10` | yes |
| 11 | `0x141174f10` | `DecoItem::vfunc_11` | yes |
| 12 | `0x141175030` | `DecoItem::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x141175050` | `DecoItem::vfunc_14` | yes |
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
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x141174550` | `DecoItem::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |

### Vftable `0x142eb5438` · subobject +0x8 · 6 slots

COL `0x1432893d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141175520` | `DecoItem::~DecoItem` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14123d620` | `GameObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7DecoItem@@6BIBase@efd@@@`, `??_7DecoItem@@6BCallbackObject@NiActorManager@@@`

## DecoLayer

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142eb5628` · source `src/ms2/client/ms2/decoeditservice.h:90` · status partial

RTTI `DecoLayer` · TD `0x143a82ec8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strName` |  |
| +0x20 | `CString` | `m_strAsset` |  |
| +0x28 | `ATL::CAtlArray<efd::SmartPointer<`<br>`DecoItem> >` | `m_aItems` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DecoLayer` | `0x1411769f0` | `virtual ~DecoLayer()` |

### Vftable `0x142eb5628` · subobject +0x0 · 1 slots

COL `0x143289400` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141177930` | `DecoLayer::~DecoLayer` | yes |

Vftable symbol(s): `??_7DecoLayer@@6B@`

## DelegateImplBase

**class** · size unknown · vftable `0x142d585b0` · source `src/ms2/client/ms2/alphaanimation.h:21` · status partial

RTTI `DelegateImplBase` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DelegateImplBase` | - | `virtual ~DelegateImplBase()` |
| 1 | own | `vfunc_1` | - | `virtual DelegateImplBase*`<br>`vfunc_1() const = 0` |
| 2 | own | `vfunc_2` | - | `virtual R vfunc_2() = 0` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3(const`<br>`DelegateImplBase* p) const = 0` |

Vftable symbol(s): `??_7DelegateImplBase@?$Delegate@$$A6A_NHAEBVCMsgBoxData@@@Z@@6B@`, `??_7DelegateImplBase@?$Delegate@$$A6AXAEBUParams@FunctionHandler@GFx@Scaleform@@@Z@@6B@`, `??_7DelegateImplBase@?$Delegate@$$A6AXPEAVNotifyObject@@@Z@@6B@`, `??_7DelegateImplBase@?$Delegate@$$A6A_NPEAVValue@GFx@Scaleform@@AEAVASData@@V?$MS2Ptr@VTMarketBillDataParam@@@@@Z@@6B@`, `??_7DelegateImplBase@?$Delegate@$$A6A_NV?$MS2Ptr@VTMarketBillDataParam@@@@AEBV?$CAtlMap@W4ePayType@@_JV?$CElementTraits@W4ePayType@@@ATL@@V?$CElementTraits@_J@3@@ATL@@AEBV?$CStringT@_WV?$StrTraitMFC_DLL@_WV?$ChTraitsCRT@_W@ATL@@@@@3@2@Z@@6B@`, `??_7DelegateImplBase@?$Delegate@$$A6A_NV?$MS2Ptr@VTMarketBillDataParam@@@@AEBV?$CAtlMap@W4ePayType@@_JV?$CElementTraits@W4ePayType@@@ATL@@V?$CElementTraits@_J@3@@ATL@@@Z@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/tmarketbilldataparam.h:34`, `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:5250`, `src/ms2/placeholder/delegate.h:20`, `src/ms2/placeholder/delegate.h:95`, `src/ms2/placeholder/delegate.h:166`, `src/ms2/placeholder/delegate.h:232`

## DepthOfFieldRenderStep

**class** · size 0xc0 (scan) · bases `PostProcessEffect` (source) · vftable `0x142f4fcd8` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:242` · status partial

RTTI `DepthOfFieldRenderStep` · TD `0x143a92fc0` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PostProcessEffect` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| - | `efd::SmartPointer<NiRenderedTexture>` | `m_a0` |  |
| - | `efd::SmartPointer<NiRenderedTexture>` | `m_a8` |  |
| - | `efd::SmartPointer<NiRenderedTexture>` | `m_b0` |  |
| +0xb8 | `efd::SmartPointer<NiRenderedTexture>` | `m_b8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DepthOfFieldRenderStep` | `0x14169fe10` | `virtual`<br>`~DepthOfFieldRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416a0a00` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416a0a20` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416a0a10` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x14169fe90` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |
| 16 | own | `vfunc_16` | `0x1416a0930` | `virtual void vfunc_16(`<br>`)` |

### Vftable `0x142f4fcd8` · subobject +0x0 · 23 slots

COL `0x1432af280` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a09a0` | `DepthOfFieldRenderStep::`<br>`~DepthOfFieldRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a0a00` | `DepthOfFieldRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::`<br>`SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::`<br>`GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x1416a0a20` | `DepthOfFieldRenderStep::vfunc_13` | yes |
| 14 | `0x1416a0a10` | `DepthOfFieldRenderStep::vfunc_14` | yes |
| 15 | `0x14169fe90` | `DepthOfFieldRenderStep::vfunc_15` | yes |
| 16 | `0x1416a0930` | `DepthOfFieldRenderStep::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7DepthOfFieldRenderStep@@6B@`

## DetachAllPropertiesFunctor

**class** · size 0x8 (pin) · bases `efd::MemObject` (RTTI) · vftable `0x142ebd388` · source `src/ms2/client/ms2/entityinstancing.h:33` · status full

RTTI `DetachAllPropertiesFunctor` · TD `0x143a83b38` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ebd388` · subobject +0x0 · 1 slots

COL `0x14328b088` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c98b0` | `DetachAllPropertiesFunctor::vfunc_0` | - |

Vftable symbol(s): `??_7DetachAllPropertiesFunctor@@6B@`

## DisplaySlot

**class** · size 0xa8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142dc8128` (base subobject) · source `src/ms2/client/ms2/displayslot.h:15` · status partial

RTTI `id` · TD `0x143a6acc8` · 2 RTTI vftables, 27 slots · flags: vtable-base-only, rtti-vftables

> // 0xa8 bytes, RTTI id 0x06200087, ITooltip @+0x78.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0xa0 | `int` | `m_nSlotType` | item type the slot accepts (0 = any) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140a50710` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~DisplaySlot` | `0x140a50ba0` | `virtual ~DisplaySlot() =`<br>`default` |
| 8 | own | `vfunc_8` | `0x140a507f0` | `virtual int vfunc_8(void* p)` |
| 14 | own | `vfunc_14` | `0x140a50670` | `virtual int vfunc_14()` |
| 18 | own | `vfunc_18` | `0x140a504e0` | `virtual int vfunc_18(void* p)` |

### Vftable `0x142dc8128` · subobject +0x0 · 26 slots

COL `0x143259cc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a50bd0` | `DisplaySlot::~DisplaySlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a50c30` | `DisplaySlot::GetClassDesc` | - |
| 3 | `0x140a50ca0` | `DisplaySlot::TypeCast` | - |
| 4 | `0x140a50cf0` | `DisplaySlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140a507f0` | `DisplaySlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x140a50670` | `DisplaySlot::vfunc_14` | yes |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x140a504e0` | `DisplaySlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140a7bd20` | `MS2DragSlot::vfunc_25` | yes |

### Vftable `0x142dc8200` · subobject +0x78 · 1 slots

COL `0x143259d68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a50710` | `DisplaySlot::vfunc_0` | yes |

Vftable symbol(s): `??_7DisplaySlot@@6BBindData@NotifyContext@@@`, `??_7DisplaySlot@@6BITooltip@@@`

## DropList

**class** · size unknown · bases `DropListBase` (source) · vftable unknown · source `src/ms2/client/ms2/raindroponcubeemitter.h:38` · status partial

flags: size-unknown, no-fields

## DungeonMissionCli

**class** · size 0x28 (pin) · bases `ClassObject` (source) · vftable `0x142ddba90` · source `src/ms2/client/ms2/dungeonmissioncli.h:15` · status partial

RTTI `DungeonMissionCli` · TD `0x143a6cf68` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `DungeonMissionData*` | `m_data` | (not ref counted) |
| +0x20 | `short` | `m_score` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140b1df30` | `virtual void vfunc_2(CInputStream&`<br>`in)` |
| 3 | own | `vfunc_3` | `0x140b1df60` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140b1df70` | `virtual CStringW vfunc_4()` |

### Vftable `0x142ddba90` · subobject +0x0 · 5 slots

COL `0x14325edd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b20150` | `DungeonMissionCli::~DungeonMissionCli` | - |
| 1 | `0x1401f8450` | `ClassObject::GetTypeName` | yes |
| 2 | `0x140b1df30` | `DungeonMissionCli::vfunc_2` | yes |
| 3 | `0x140b1df60` | `DungeonMissionCli::vfunc_3` | yes |
| 4 | `0x140b1df70` | `DungeonMissionCli::vfunc_4` | yes |

Vftable symbol(s): `??_7DungeonMissionCli@@6B@`

## DungeonMissionEvent

**class** · size 0x30 (pin) · bases `DungeonMissionCli` (source) · vftable `0x142ddbb20` · source `src/ms2/client/ms2/dungeonmissioncli.h:66` · status partial

RTTI `DungeonMissionEvent` · TD `0x143a6cff8` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionCli` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `short` | `m_count` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140b1e490` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140b1e520` | `virtual void vfunc_2(`<br>`CInputStream& in)` |
| 4 | own | `vfunc_4` | `0x140b1e560` | `virtual CStringW vfunc_4()` |

### Vftable `0x142ddbb20` · subobject +0x0 · 5 slots

COL `0x14325ef78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b20290` | `DungeonMissionEvent::~DungeonMissionEvent` | - |
| 1 | `0x140b1e490` | `DungeonMissionEvent::GetTypeName` | yes |
| 2 | `0x140b1e520` | `DungeonMissionEvent::vfunc_2` | yes |
| 3 | `0x140b1df60` | `DungeonMissionCli::vfunc_3` | yes |
| 4 | `0x140b1e560` | `DungeonMissionEvent::vfunc_4` | yes |

Vftable symbol(s): `??_7DungeonMissionEvent@@6B@`

## DungeonMissionLimitUserCount

**class** · size 0x28 (pin) · bases `DungeonMissionCli` (source) · vftable `0x142ddbaf0` · source `src/ms2/client/ms2/dungeonmissioncli.h:55` · status partial

RTTI `DungeonMissionLimitUserCount` · TD `0x143a6cfc0` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionCli` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140b1e3a0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142ddbaf0` · subobject +0x0 · 5 slots

COL `0x14325eee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b203d0` | `DungeonMissionLimitUserCount::`<br>`~DungeonMissionLimitUserCount` | - |
| 1 | `0x140b1e3a0` | `DungeonMissionLimitUserCount::GetTypeName` | yes |
| 2 | `0x140b1df30` | `DungeonMissionCli::vfunc_2` | yes |
| 3 | `0x140b1df60` | `DungeonMissionCli::vfunc_3` | yes |
| 4 | `0x140b1df70` | `DungeonMissionCli::vfunc_4` | yes |

Vftable symbol(s): `??_7DungeonMissionLimitUserCount@@6B@`

## DungeonMissionPlayTime

**class** · size 0x38 (pin) · bases `DungeonMissionCli` (source) · vftable `0x142ddbac0` · source `src/ms2/client/ms2/dungeonmissioncli.h:39` · status partial

RTTI `DungeonMissionPlayTime` · TD `0x143a6cf90` · 1 RTTI vftables, 5 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionCli` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `__int64` | `m_time1` |  |
| +0x30 | `__int64` | `m_time2` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140b1e240` | `virtual CStringW GetTypeName(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140b1e2e0` | `virtual void vfunc_2(`<br>`CInputStream& in)` |

### Vftable `0x142ddbac0` · subobject +0x0 · 5 slots

COL `0x14325ee58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b20410` | `DungeonMissionPlayTime::`<br>`~DungeonMissionPlayTime` | - |
| 1 | `0x140b1e240` | `DungeonMissionPlayTime::GetTypeName` | yes |
| 2 | `0x140b1e2e0` | `DungeonMissionPlayTime::vfunc_2` | yes |
| 3 | `0x140b1df60` | `DungeonMissionCli::vfunc_3` | yes |
| 4 | `0x140b1df70` | `DungeonMissionCli::vfunc_4` | yes |

Vftable symbol(s): `??_7DungeonMissionPlayTime@@6B@`

## DungeonRecordCli

**class** · size 0x88 (pin) · bases `DungeonRecord` (source) · vftable `0x142ddcf78` · source `src/ms2/client/ms2/dungeonrecordcli.h:19` · status full

RTTI `DungeonRecordCli` · TD `0x143a6d2e8` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

> // RTTI DungeonRecordCli, 0x88 bytes (no members of its own).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonRecord` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddcf78` · subobject +0x0 · 1 slots

COL `0x14325f7c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b24830` | `DungeonRecordCli::~DungeonRecordCli` | - |

Vftable symbol(s): `??_7DungeonRecordCli@@6B@`

## DungeonRecordManagerCli

**class** · size 0xa8 (pin) · bases `CPtred` (source) · vftable `0x142ddcf88` · source `src/ms2/client/ms2/dungeonrecordcli.h:45` · status full

RTTI `DungeonRecordManagerCli` · TD `0x143a6d310` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI DungeonRecordManagerCli, 0xa8 bytes.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CRBMap<unsigned,`<br>`DungeonRecordCliPtr>` | `m_records` | room id -> record |
| +0x48 | `ATL::CAtlMap<unsigned,`<br>`DungeonRankRewardPtr>` | `m_rewards` | rank -> reward |
| +0x90 | `unsigned __int64` | `m_90` | boost expiry |
| +0x98 | `__int64` | `m_98` | boost owner |
| +0xa0 | `float` | `m_a0` |  |
| +0xa4 | `float` | `m_a4` |  |

### Vftable `0x142ddcf88` · subobject +0x0 · 1 slots

COL `0x14325f848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b24870` | `DungeonRecordManagerCli::`<br>`~DungeonRecordManagerCli` | - |

Vftable symbol(s): `??_7DungeonRecordManagerCli@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:916`, `src/ms2/client/ms2/uidungeonsearchdialog.cpp:150`

## DungeonRewardPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonpopuprewarddialog.h:10` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unused` |  |
| - | `T*` | `m_p` |  |

## DuplicatedAlphaController

**class** · size 0x58 (pin) · bases `NiAlphaController` (source) · vftable `0x142f2cea0` · source `src/ms2/client/ms2/nifeffectparam.h:42` · status partial

RTTI `DuplicatedAlphaController` · TD `0x143a8dc68` · 1 RTTI vftables, 49 slots · flags: offsets-incomplete, rtti-vftables

> // 0x? slots with Update replaced; dtor 0x14154f230, ??_G 0x14154f790, GetRTTI 0x14154fa00, RTTI "DuplicatedAlphaController"

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiAlphaController` | 0 | -1 | 0 | 7 | 64 | yes |
| 2 | `NiFloatInterpController` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `NiSingleInterpController` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `NiInterpController` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `NiTimeController` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 7 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 8 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `float` | `m_fScale` | multiplies the interpolated alpha |
| - | `char` | `m_pad_54[4]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DuplicatedAlphaController` | `0x14154f230` | `virtual`<br>`~DuplicatedAlphaController(`<br>`) = default` |
| 1 | own | `Update` | `0x141548880` | `virtual void Update(`<br>`float fTime)` |

### Vftable `0x142f2cea0` · subobject +0x0 · 49 slots

COL `0x1432a1588` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14154f790` | `DuplicatedAlphaController::`<br>`~DuplicatedAlphaController` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14154fa00` | `DuplicatedAlphaController::GetRTTI` | - |
| 3 | `0x141c30130` | `NiAlphaController::CreateClone` | - |
| 4 | `0x141c30330` | `NiAlphaController::LoadBinary` | - |
| 5 | `0x141c30320` | `NiAlphaController::LinkObject` | - |
| 6 | `0x141c30340` | `NiAlphaController::RegisterStreamables` | - |
| 7 | `0x141c30350` | `NiAlphaController::SaveBinary` | - |
| 8 | `0x141c30310` | `NiAlphaController::IsEqual` | - |
| 9 | `0x141c30290` | `NiAlphaController::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141c2fbe0` | `NiSingleInterpController::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x141d24a30` | `NiTimeController::Start` | - |
| 19 | `0x141d24c50` | `NiTimeController::Stop` | - |
| 20 | `0x141548880` | `DuplicatedAlphaController::Update` | yes |
| 21 | `0x141d249b0` | `NiTimeController::SetTarget` | - |
| 22 | `0x14098e000` | `NiTimeController::IsTransformController` | - |
| 23 | `0x141d23d60` | `NiTimeController::ComputeScaledTime` | - |
| 24 | `0x141d247b0` | `NiTimeController::OnPreDisplay` | - |
| 25 | `0x14098dff0` | `NiTimeController::IsStreamable` | - |
| 26 | `0x141d24850` | `NiTimeController::ResetModifierData` | - |
| 27 | `0x141c2fd30` | `NiSingleInterpController::`<br>`TargetIsRequiredType` | - |
| 28 | `0x141c2fa50` | `NiSingleInterpController::`<br>`GetInterpolatorCount` | - |
| 29 | `0x141c2fa60` | `NiSingleInterpController::GetInterpolatorID` | - |
| 30 | `0x141c2fa70` | `NiSingleInterpController::`<br>`GetInterpolatorIndex` | - |
| 31 | `0x141c2fa40` | `NiSingleInterpController::GetInterpolator` | - |
| 32 | `0x141c2fce0` | `NiSingleInterpController::SetInterpolator` | - |
| 33 | `0x141c2fc70` | `NiSingleInterpController::ResetTimeExtrema` | - |
| 34 | `0x141c2f520` | `NiInterpController::GetCtlrID` | - |
| 35 | `0x141c2f8f0` | `NiInterpController::UpdateValue` | - |
| 36 | `0x141c2f8d0` | `NiInterpController::UpdateValue` | - |
| 37 | `0x141c2f8c0` | `NiInterpController::UpdateValue` | - |
| 38 | `0x141c2f8b0` | `NiInterpController::UpdateValue` | - |
| 39 | `0x141c30440` | `NiAlphaController::UpdateValue` | - |
| 40 | `0x141c2f900` | `NiInterpController::UpdateValue` | - |
| 41 | `0x141c2fe80` | `NiFloatInterpController::`<br>`CreatePoseEvaluator` | - |
| 42 | `0x141c2fee0` | `NiFloatInterpController::`<br>`CreatePoseInterpolator` | - |
| 43 | `0x141c2fff0` | `NiFloatInterpController::`<br>`SynchronizePoseInterpolator` | - |
| 44 | `0x141c2fe00` | `NiFloatInterpController::`<br>`CreateBlendInterpolator` | - |
| 45 | `0x141c2faf0` | `NiSingleInterpController::`<br>`GuaranteeTimeRange` | - |
| 46 | `0x141c2ff90` | `NiFloatInterpController::`<br>`InterpolatorIsCorrectType` | - |
| 47 | `0x141c302d0` | `NiAlphaController::InterpTargetIsCorrectType` | - |
| 48 | `0x141c30280` | `NiAlphaController::GetTargetFloatValue` | - |

Vftable symbol(s): `??_7DuplicatedAlphaController@@6B@`

## DynamicInstancing

**class** · size 0xd8 (pin) · bases `MeshInstancing` (source) · vftable `0x142eb8f78` · source `src/ms2/client/ms2/dynamicinstancing.h:6` · status partial

RTTI `DynamicInstancing` · TD `0x143a83178` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MeshInstancing` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~DynamicInstancing` | `0x1411942e0` | `virtual`<br>`~DynamicInstancing()` |

### Vftable `0x142eb8f78` · subobject +0x0 · 2 slots

COL `0x143289c90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141196720` | `DynamicInstancing::~DynamicInstancing` | yes |
| 1 | `0x14147c600` | `MeshInstancing::vfunc_1` | yes |

Vftable symbol(s): `??_7DynamicInstancing@@6B@`

## EffectDataManager

**class** · size 0x68 (pin) · bases `TSingleton<EffectDataManager>` (source) · vftable `0x142eba108` · source `src/ms2/client/ms2/effectservice.h:78` · status full

RTTI `EffectDataManager` · TD `0x143a832b0` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`EffectDataManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |
| +0x38 | `ATL::CRBMap<CString, CEffectDataPtr>` | `m_map` | path -> data |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EffectDataManager` | `0x14119f820` | `virtual`<br>`~EffectDataManager()` |

### Vftable `0x142eba108` · subobject +0x0 · 1 slots

COL `0x14328a138` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411a1e70` | `EffectDataManager::~EffectDataManager` | yes |

Vftable symbol(s): `??_7EffectDataManager@@6B@`

## EffectDummyGroup

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142dc84a0` · source `src/ms2/client/ms2/effectdummy.h:107` · status full

RTTI `names` · TD `0x143a6ad18` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // effectdummy.h - CEffectDummy / EffectDummyGroup (RTTI names): one <dummy> row and the <group> that owns them,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::vector<DummyPtr>` | `m_dummies` |  |

### Vftable `0x142dc84a0` · subobject +0x0 · 1 slots

COL `0x143259e10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a52640` | `EffectDummyGroup::~EffectDummyGroup` | - |

Vftable symbol(s): `??_7EffectDummyGroup@@6B@`

## EffectNode

**class** · size 0x190 (pin) · bases `LightUnaffectedNode` (source) · vftable `0x142eba238` · source `src/ms2/client/ms2/effectservice.h:116` · status partial

RTTI `name` · TD `0x143a83310` · 1 RTTI vftables, 42 slots · flags: offsets-incomplete, rtti-vftables

> // EffectNode (RTTI name; 400 bytes, vftable 0x142eba238, ms_RTTI 0x143ad1588): the root node of a runtime effect.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `LightUnaffectedNode` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `NiNode` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `NiAVObject` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NiObjectNET` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x138 | `NiAVObject*` | `m_pTarget` |  |
| +0x140 | `int` | `m_bApplyWorldTransform` | keep only the parent<br>position |
| +0x144 | `int` | `m_bApplyLocalScale` | keep the parent scale |
| +0x148 | `int` | `m_bOnGround` |  |
| +0x14c | `NiPoint3` | `m_kTranslate` |  |
| +0x158 | `NiMatrix3` | `m_kRotate` |  |
| +0x17c | `int` | `m_unk_17c` | 1, 2 when made from a<br>dummy |
| +0x180 | `MS2Ptr<`<br>`INodeMovement>` | `m_spMovement` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EffectNode` | `0x1411a36b0` | `virtual ~EffectNode()` |
| 2 | own | `GetRTTI` | `0x1411a3fc0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 3 | own | `CreateClone` | `0x1411a32c0` | `virtual NiObject*`<br>`CreateClone(`<br>`NiCloningProcess&`<br>`kCloning)` |
| 32 | own | `UpdateWorldData` | `0x1411a3720` | `virtual void`<br>`UpdateWorldData()` |

### Vftable `0x142eba238` · subobject +0x0 · 42 slots

COL `0x14328a230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411a3f40` | `EffectNode::~EffectNode` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1411a3fc0` | `EffectNode::GetRTTI` | yes |
| 3 | `0x1411a32c0` | `EffectNode::CreateClone` | yes |
| 4 | `0x141d1aeb0` | `NiNode::LoadBinary` | - |
| 5 | `0x141d1ad80` | `NiNode::LinkObject` | - |
| 6 | `0x141d1b710` | `NiNode::RegisterStreamables` | - |
| 7 | `0x141d1b9f0` | `NiNode::SaveBinary` | - |
| 8 | `0x141d1abe0` | `NiNode::IsEqual` | - |
| 9 | `0x141d1aa90` | `NiNode::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d1b080` | `NiNode::ProcessClone` | - |
| 12 | `0x141d183b0` | `NiObjectNET::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x141d1c1e0` | `NiNode::UpdateControllers` | - |
| 19 | `0x141d1c550` | `NiNode::UpdateNodeBound` | - |
| 20 | `0x141d1a8e0` | `NiNode::GetObjectByName` | - |
| 21 | `0x141d1a960` | `NiNode::GetObjectByNameExcluding` | - |
| 22 | `0x141d1aa00` | `NiNode::GetObjectsByType` | - |
| 23 | `0x141d1bdb0` | `NiNode::SetSelectiveUpdateFlags` | - |
| 24 | `0x141d16150` | `NiAVObject::UpdateDownwardPass` | - |
| 25 | `0x141d1c2b0` | `NiNode::UpdateDownwardPass` | - |
| 26 | `0x141d165b0` | `NiAVObject::UpdateSelectedDownwardPass` | - |
| 27 | `0x141d1c900` | `NiNode::UpdateSelectedDownwardPass` | - |
| 28 | `0x141d16460` | `NiAVObject::UpdateRigidDownwardPass` | - |
| 29 | `0x141d1c840` | `NiNode::UpdateRigidDownwardPass` | - |
| 30 | `0x141d1c6b0` | `NiNode::UpdatePropertiesDownward` | - |
| 31 | `0x14144e210` | `LightUnaffectedNode::UpdateEffectsDownward` | yes |
| 32 | `0x1411a3720` | `EffectNode::UpdateWorldData` | yes |
| 33 | `0x141d1ca50` | `NiNode::UpdateWorldBound` | - |
| 34 | `0x141d1b010` | `NiNode::OnVisible` | - |
| 35 | `0x141d1b240` | `NiNode::PurgeRendererData` | - |
| 36 | `0x141d19de0` | `NiNode::AttachChild` | - |
| 37 | `0x141d1a590` | `NiNode::DetachChild` | - |
| 38 | `0x141d1a6b0` | `NiNode::DetachChildAt` | - |
| 39 | `0x141d1bbb0` | `NiNode::SetAt` | - |
| 40 | `0x141d1abb0` | `NiNode::GrowChildArray` | - |
| 41 | `0x141d1ca20` | `NiNode::UpdateUpwardPass` | - |

Vftable symbol(s): `??_7EffectNode@@6B@`

## EffectSkipMgr

**class** · size 0x290 (pin) · bases `TSingleton<EffectSkipMgr>`, `CValidData<EffectSkipMgr>` (source) · vftable `0x142ebc258` (base subobject) · source `src/ms2/client/ms2/effectskipmgr.h:42` · status full

RTTI `name` · TD `0x143a83988` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // effectskipmgr.h - EffectSkipMgr (RTTI name): decides which spawned effects may be skipped (distance and per-name

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`EffectSkipMgr>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`EffectSkipMgr>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `Unk_SkipRow` | `m_rows[0x17]` |  |
| +0x238 | `CCacheData` | `m_cache` |  |
| +0x260 | `CountMap` | `m_mapLimit` | per-name limit |
| +0x270 | `CountMap` | `m_mapCount` | per-name live count |
| +0x280 | `int` | `m_nMaxCount` |  |
| +0x284 | `int` | `m_nBaseFrame` |  |
| +0x288 | `bool` | `m_bSuspended` |  |

### Vftable `0x142ebc258` · subobject +0x0 · 1 slots

COL `0x14328aaf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411bb5d0` | `EffectSkipMgr::~EffectSkipMgr` | - |

### Vftable `0x142ebc268` · subobject +0x8 · 1 slots

COL `0x14328ac40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411bb4f8` | `EffectSkipMgr::~EffectSkipMgr` | - |

Vftable symbol(s): `??_7EffectSkipMgr@@6B?$TSingleton@VEffectSkipMgr@@@@@`, `??_7EffectSkipMgr@@6B?$CValidData@VEffectSkipMgr@@@@@`

## ELSAccess

**struct** · size unknown · bases `egf::EntityLoaderService` (source) · vftable unknown · source `src/ms2/client/ms2/ms2entityloaderservice.cpp:61` · status partial

flags: unit-local-view, size-unknown

## EnchantScrollSlot

**class** · size 0xa8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142e1dd70` (base subobject) · source `src/ms2/client/ms2/enchantscrollslot.h:15` · status full

RTTI `EnchantScrollSlot` · TD `0x143a74338` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `unsigned __int64` | `m_nOwner` | ctor argument (sent in the request<br>packet) |
| +0x98 | `MS2Ptr<CItem>` | `m_spItem` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140cd7830` | `virtual int vfunc_0(`<br>`void* p)` |
| 1 | own | `~EnchantScrollSlot` | `0x140cd7b40` | `virtual`<br>`~EnchantScrollSlot() =`<br>`default` |
| 8 | own | `vfunc_8` | `0x140cd7950` | `virtual int vfunc_8(`<br>`void* p)` |
| 14 | own | `vfunc_14` | `0x140cd7760` | `virtual int vfunc_14()` |
| 17 | own | `vfunc_17` | `0x140cd7580` | `virtual int vfunc_17()` |
| 18 | own | `vfunc_18` | `0x140cd75f0` | `virtual int vfunc_18(`<br>`void* p)` |
| 25 | own | `vfunc_25` | `0x140cd7790` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142e1dd70` · subobject +0x0 · 26 slots

COL `0x14326cb68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cd7b70` | `EnchantScrollSlot::~EnchantScrollSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140cd7bd0` | `EnchantScrollSlot::GetClassDesc` | - |
| 3 | `0x140cd7c40` | `EnchantScrollSlot::TypeCast` | - |
| 4 | `0x140cd7c90` | `EnchantScrollSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140cd7950` | `EnchantScrollSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x140cd7760` | `EnchantScrollSlot::vfunc_14` | yes |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x140cd7580` | `EnchantScrollSlot::vfunc_17` | yes |
| 18 | `0x140cd75f0` | `EnchantScrollSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140cd7790` | `EnchantScrollSlot::vfunc_25` | yes |

### Vftable `0x142e1de48` · subobject +0x78 · 1 slots

COL `0x14326cc10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cd7830` | `EnchantScrollSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7EnchantScrollSlot@@6BBindData@NotifyContext@@@`, `??_7EnchantScrollSlot@@6BITooltip@@@`

## EngineLog

**class** · size 0x8 (pin) · bases `TSingleton<EngineLog>` (source) · vftable `0x142f1e388` · source `src/ms2/client/ms2/ms2.h:127` · status partial

RTTI `name` · TD `0x143a8bb28` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

> // Win32 message loop that ticks the service manager until the window closes. EngineLog (RTTI name) is the rotating

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`EngineLog>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EngineLog` | `0x1414921b0` | `virtual ~EngineLog()` |

### Vftable `0x142f1e388` · subobject +0x0 · 1 slots

COL `0x14329c7a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498a20` | `EngineLog::~EngineLog` | yes |

Vftable symbol(s): `??_7EngineLog@@6B@`

## EntityHelper::SceneGraphMeshFunctor

**class** · size unknown · namespace `EntityHelper` · vftable unknown · source `src/ms2/client/ms2/entityinstancing.h:7` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::vector<T*>&` | `meshes` |  |

## EntityInstancing

**class** · size 0xe8 (pin) · bases `MeshInstancing` (source) · vftable `0x142ebd370` · source `src/ms2/client/ms2/entityinstancing.h:42` · status partial

RTTI `EntityInstancing` · TD `0x143a828d0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MeshInstancing` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd8 | `std::list<egf::EntityID>` | `hidden` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EntityInstancing` | - | `virtual ~EntityInstancing()` |

### Vftable `0x142ebd370` · subobject +0x0 · 2 slots

COL `0x14328b008` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c98d0` | `EntityInstancing::~EntityInstancing` | yes |
| 1 | `0x1411c5840` | `EntityInstancing::vfunc_1` | - |

Vftable symbol(s): `??_7EntityInstancing@@6B@`

## EntityWorldManager

**class** · size 0x118 (pin) · bases `efd::ISystemService`, `IWorldServiceCallback`, `TSingleton<EntityWorldManager>` (source) · vftable `0x142ebe0f8` (base subobject) · source `src/ms2/client/ms2/entityworldmanager.h:72` · status partial

RTTI `bases` · TD `0x143a83ce0` · 3 RTTI vftables, 25 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // EntityWorldManager: RTTI bases +0/+0x18/+0x20; deleting destructor allocates 0x118.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `IWorldServiceCallback` | 24 | -1 | 0 | 0 | 64 | yes |
| 5 | `TSingleton<class`<br>`EntityWorldManager>` | 32 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x2c | `unsigned` | `currentMap` |  |
| +0x30 | `std::map<unsigned,`<br>`Unk_EntityWorldRecord>` | `worlds` |  |
| +0x40 | `egf::BlockIdentification` | `currentBlock` |  |
| - | `unsigned` | `unknown78` |  |
| +0x7c | `bool` | `loaded` |  |
| +0x80 | `double` | `lastLoadTime` |  |
| +0x88 | `efd::SmartPointer<efd:`<br>`:MessageService>` | `messages` |  |
| - | `efd::SmartPointer<egf:`<br>`:EntityManager>` | `entities` |  |
| +0x98 | `efd::SmartPointer<`<br>`MS2EntityLoaderService>` | `loader` |  |
| - | `efd::SmartPointer<ecr:`<br>`:SceneGraphService>` | `sceneGraphs` |  |
| - | `efd::SmartPointer<egf:`<br>`:FlatModelManager>` | `models` |  |
| +0xb0 | `std::map<unsigned,`<br>`std::set<unsigned>>` | `mapGroups` | set<unsigned>:<br>FUN_1411d0a60 calls the<br>less<unsigned> insert<br>0x1403455f0 |
| - | `unsigned __int64` | `unknownC0` |  |
| +0xc8 | `std::list<efd::`<br>`AssetID>` | `unusedAssets` |  |
| - | `efd::SmartPointer<`<br>`Unk_PhysXSceneView>` | `scenes` |  |
| - | `efd::SmartPointer<`<br>`ecrPhysX::PropService>` | `props` |  |
| - | `efd::SmartPointer<egf:`<br>`:Scheduler>` | `scheduler` |  |
| - | `efd::SmartPointer<ecr:`<br>`:RenderService>` | `renderer` |  |
| - | `efd::SmartPointer<ecr:`<br>`:ShaderService>` | `shaders` |  |
| - | `efd::SmartPointer<ecr:`<br>`:LightService>` | `lights` |  |
| - | `efd::SmartPointer<`<br>`egmAnimation::`<br>`AnimationService>` | `animation` |  |
| +0x110 | `efd::SmartPointer<efd:`<br>`:ServiceManager>` | `services` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EntityWorldManager` | - | `virtual ~EntityWorldManager(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(int)` |
| 2 | own | `OnPreInit` | - | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(int)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(int)` |
| 5 | own | `OnInit` | - | `virtual efd::AsyncResult`<br>`OnInit()` |
| 6 | own | `OnTick` | - | `virtual efd::AsyncResult`<br>`OnTick()` |
| 7 | own | `OnShutdown` | - | `virtual efd::AsyncResult`<br>`OnShutdown()` |
| 8 | own | `GetDisplayName` | - | `virtual const char*`<br>`GetDisplayName() const` |

### Vftable `0x142ebe0f8` · subobject +0x0 · 16 slots

COL `0x14328b3c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411d7e00` | `EntityWorldManager::DeleteThis` | - |
| 1 | `0x1411d84b0` | `EntityWorldManager::IncRefCount` | - |
| 2 | `0x1411d7dc0` | `EntityWorldManager::DecRefCount` | - |
| 3 | `0x1411d8050` | `EntityWorldManager::GetRefCount` | - |
| 4 | `0x1411d8fa0` | `EntityWorldManager::TypeCast` | - |
| 5 | `0x1411d8f50` | `EntityWorldManager::TypeCast` | - |
| 6 | `0x1411d7fe0` | `EntityWorldManager::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1411d7b50` | `EntityWorldManager::~EntityWorldManager` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1411d0410` | `EntityWorldManager::OnPreInit` | yes |
| 12 | `0x1411d0480` | `EntityWorldManager::OnInit` | yes |
| 13 | `0x1411d08e0` | `EntityWorldManager::OnTick` | yes |
| 14 | `0x1411d0900` | `EntityWorldManager::OnShutdown` | yes |
| 15 | `0x1411d0a40` | `EntityWorldManager::GetDisplayName` | yes |

### Vftable `0x142ebe180` · subobject +0x18 · 8 slots

COL `0x14328b4e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x1411d02c0` | `EntityWorldManager::vfunc_1` | yes |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x1411d0300` | `EntityWorldManager::vfunc_3` | yes |
| 4 | `0x1411d0400` | `EntityWorldManager::vfunc_4` | yes |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

### Vftable `0x142ebe1c8` · subobject +0x20 · 1 slots

COL `0x14328b508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411d78bc` | `EntityWorldManager::~EntityWorldManager` | yes |

Vftable symbol(s): `??_7EntityWorldManager@@6BISystemService@efd@@@`, `??_7EntityWorldManager@@6BIWorldServiceCallback@@@`, `??_7EntityWorldManager@@6B?$TSingleton@VEntityWorldManager@@@@@`

## Equipment::SetEffectInfo

**class** · size 0x40 (pin) · bases `CPtred` (source) · namespace `Equipment` · vftable `0x142ec0278` · source `src/ms2/client/ms2/equipment.h:71` · status full

RTTI `SetEffectInfo` · TD `0x143a84198` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // Equipment::SetEffectInfo (RTTI, 0x40), ReplaceObject (RTTI, 0x28) and NotifyChangeActiveMyCodiTab (RTTI, 0x20).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strName` | the effect name |
| +0x20 | `int` | `m_nEffect` | the applied effect handle |
| +0x24 | `int` | `m_nGroup` |  |
| +0x28 | `std::vector<__int64>` | `m_uids` | the uids of the set pieces |

### Vftable `0x142ec0278` · subobject +0x0 · 1 slots

COL `0x14328ba08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411f8720` | `SetEffectInfo::Equipment::~Equipment` | - |

Vftable symbol(s): `??_7SetEffectInfo@Equipment@@6B@`

## EquipModelNullApplier

**class** · size 0x18 (pin) · bases `IEquipModelForceApplier` (source) · vftable `0x142ec1270` · source `src/ms2/client/ms2/equipmodelforceapplier.h:26` · status partial

RTTI `EquipModelNullApplier` · TD `0x143a84270` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IEquipModelForceApplier` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EquipModelNullApplier` | `0x141209860` | `virtual`<br>`~EquipModelNullApplier(`<br>`)` |
| 1 | own | `OnTick` | `0x141209890` | `virtual void OnTick(`<br>`double fDeltaTime)` |

### Vftable `0x142ec1270` · subobject +0x0 · 3 slots

COL `0x14328be30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14120a750` | `EquipModelNullApplier::`<br>`~EquipModelNullApplier` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141209890` | `EquipModelNullApplier::OnTick` | yes |

Vftable symbol(s): `??_7EquipModelNullApplier@@6B@`

## EquipModelWindApplier

**class** · size 0x20 (pin) · bases `IEquipModelForceApplier` (source) · vftable `0x142ec1290` · source `src/ms2/client/ms2/equipmodelforceapplier.h:37` · status partial

RTTI `EquipModelWindApplier` · TD `0x143a842a0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IEquipModelForceApplier` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `float` | `m_fElapsed` | time inside the current gust |
| +0x1c | `float` | `m_fPeriod` | gust length (re-rolled when elapsed) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EquipModelWindApplier` | `0x141209910` | `virtual`<br>`~EquipModelWindApplier(`<br>`)` |
| 1 | own | `OnTick` | `0x141209940` | `virtual void OnTick(`<br>`double fDeltaTime)` |

### Vftable `0x142ec1290` · subobject +0x0 · 3 slots

COL `0x14328bec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14120a7b0` | `EquipModelWindApplier::`<br>`~EquipModelWindApplier` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141209940` | `EquipModelWindApplier::OnTick` | yes |

Vftable symbol(s): `??_7EquipModelWindApplier@@6B@`

## EquipSlot

**class** · size 0xb0 (pin) · bases `MS2DragSlot` (source) · vftable `0x142e19920` (base subobject) · source `src/ms2/client/ms2/equipslot.h:20` · status full

RTTI `EquipSlot` · TD `0x143a842d0` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `MS2Ptr<PCInfo>` | `m_spPC` |  |
| +0xa0 | `int` | `m_nKind` |  |
| +0xa4 | `int` | `m_nUnkA4` |  |
| +0xa8 | `int` | `m_nSlot` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14120c8c0` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~EquipSlot` | `0x14120d5e0` | `virtual ~EquipSlot() = default` |
| 8 | own | `vfunc_8` | `0x14120cae0` | `virtual int vfunc_8(void* p)` |
| 9 | own | `vfunc_9` | `0x14120cd40` | `virtual void vfunc_9()` |
| 13 | own | `vfunc_13` | `0x14120c1b0` | `virtual int vfunc_13()` |
| 14 | own | `vfunc_14` | `0x14120c1c0` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x14120c240` | `virtual int vfunc_15()` |
| 17 | own | `vfunc_17` | `0x14120c2f0` | `virtual int vfunc_17()` |
| 18 | own | `vfunc_18` | `0x14120c320` | `virtual int vfunc_18(void* p)` |
| 20 | own | `vfunc_20` | `0x14120c5e0` | `virtual int vfunc_20()` |
| 21 | own | `vfunc_21` | `0x14120c750` | `virtual int vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14120d1b0` | `virtual CStringW vfunc_22()` |
| 25 | own | `vfunc_25` | `0x14120ce00` | `virtual MS2Ptr<CItem> vfunc_25(`<br>`)` |

### Vftable `0x142ec1568` · subobject +0x0 · 26 slots

COL `0x14328bf50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14120d650` | `EquipSlot::~EquipSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14120d6b0` | `EquipSlot::GetClassDesc` | - |
| 3 | `0x14120d720` | `EquipSlot::TypeCast` | - |
| 4 | `0x14120d770` | `EquipSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x14120cae0` | `EquipSlot::vfunc_8` | yes |
| 9 | `0x14120cd40` | `EquipSlot::vfunc_9` | yes |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x14120c1b0` | `EquipSlot::vfunc_13` | yes |
| 14 | `0x14120c1c0` | `EquipSlot::vfunc_14` | yes |
| 15 | `0x14120c240` | `EquipSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x14120c2f0` | `EquipSlot::vfunc_17` | yes |
| 18 | `0x14120c320` | `EquipSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x14120c5e0` | `EquipSlot::vfunc_20` | yes |
| 21 | `0x14120c750` | `EquipSlot::vfunc_21` | yes |
| 22 | `0x14120d1b0` | `EquipSlot::vfunc_22` | yes |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x14120ce00` | `EquipSlot::vfunc_25` | yes |

### Vftable `0x142ec1640` · subobject +0x78 · 1 slots

COL `0x14328bff8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14120c8c0` | `EquipSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7EquipSlot@TabContentsPetInfo@@6BBindData@NotifyContext@@@`, `??_7EquipSlot@TabContentsPetInfo@@6BITooltip@@@`, `??_7EquipSlot@@6BBindData@NotifyContext@@@`, `??_7EquipSlot@@6BITooltip@@@`

## EquipSlotBag

**class** · size 0xe8 (pin) · bases `DragSlotBag` (source) · vftable `0x142e19a08` · source `src/ms2/client/ms2/equipslot.h:63` · status full

RTTI `EquipSlotBag` · TD `0x143a842f0` · 1 RTTI vftables, 17 slots · 16 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `MS2Ptr<PCInfo>` | `m_spPC` |  |
| +0x98 | `int` | `m_nKind` |  |
| +0x9c | `int` | `m_nUnk9C` |  |
| +0xa0 | `ATL::CAtlMap<int,`<br>`Unk_InventoryEquipSlot>` | `m_mapSlot` | slot index -> equip<br>position |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EquipSlotBag` | `0x14120de20` | `virtual ~EquipSlotBag()` |
| 15 | own | `vfunc_15` | `0x14120de80` | `virtual CString vfunc_15(`<br>`int nIndex)` |
| 16 | own | `vfunc_16` | `0x14120df40` | `virtual DragSlot* vfunc_16(`<br>`int nIndex)` |

### Vftable `0x142ec1798` · subobject +0x0 · 17 slots

COL `0x14328c020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14120e770` | `EquipSlotBag::~EquipSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14120e9d0` | `EquipSlotBag::GetClassDesc` | - |
| 3 | `0x14120f640` | `EquipSlotBag::TypeCast` | - |
| 4 | `0x14120f690` | `EquipSlotBag::TypeCast` | - |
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
| 15 | `0x14120de80` | `EquipSlotBag::vfunc_15` | yes |
| 16 | `0x14120df40` | `EquipSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7EquipSlotBag@TabContentsPetInfo@@6B@`, `??_7EquipSlotBag@@6B@`

## EventIconInfo

**class** · size 0x40 (scan) · bases `CPtred` (source) · vftable `0x142e20e08` · source `src/ms2/client/ms2/gameeventcli.h:20` · status full

RTTI `EventIconInfo` · TD `0x143a74e20` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nFieldId` | "fieldID" |
| +0x20 | `CStringW` | `m_strIconFrame` | "iconFrame" |
| +0x28 | `CStringW` | `m_strEventStr` | "eventStr" |
| +0x30 | `int` | `m_nOffsetX` | "offsetX" |
| +0x34 | `int` | `m_nOffsetY` | "offsetY" |
| +0x38 | `float` | `m_fScale` | "scale" |

### Vftable `0x142e20e08` · subobject +0x0 · 1 slots

COL `0x14326db80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9ab0` | `EventIconInfo::~EventIconInfo` | - |

Vftable symbol(s): `??_7EventIconInfo@@6B@`

## FadeInOutRenderStep

**class** · size 0xa0 (scan) · bases `PostProcessEffect` (source) · vftable `0x142f4fe78` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:261` · status partial

RTTI `FadeInOutRenderStep` · TD `0x143a92ff0` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PostProcessEffect` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| static | `float` | `ms_fAlpha` |  |
| static | `unsigned int` | `ms_uiStartTime` |  |
| static | `int` | `ms_iState` | (0 fading in, 1 fading out, 2<br>idle) |
| static | `int` | `ms_iFadeOutTime` | (initialised from DAT_1439f823c) |
| static | `int` | `ms_iFadeInTime` | (initialised from DAT_1439f8240) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FadeInOutRenderStep` | `0x1416a0ab0` | `virtual`<br>`~FadeInOutRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416a0fe0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416a1000` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416a0ff0` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416a0b20` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |

### Vftable `0x142f4fe78` · subobject +0x0 · 23 slots

COL `0x1432af328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a0e80` | `FadeInOutRenderStep::~FadeInOutRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a0fe0` | `FadeInOutRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::`<br>`SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::`<br>`GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x1416a1000` | `FadeInOutRenderStep::vfunc_13` | yes |
| 14 | `0x1416a0ff0` | `FadeInOutRenderStep::vfunc_14` | yes |
| 15 | `0x1416a0b20` | `FadeInOutRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7FadeInOutRenderStep@@6B@`

## FadeInRenderStep

**class** · size 0xa0 (scan) · bases `PostProcessEffect` (source) · vftable `0x142f4ffd0` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:279` · status partial

RTTI `FadeInRenderStep` · TD `0x143a93020` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PostProcessEffect` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| static | `float` | `ms_fAlpha` |  |
| static | `unsigned int` | `ms_uiStartTime` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FadeInRenderStep` | `0x1416a1090` | `virtual`<br>`~FadeInRenderStep()` |
| 1 | own | `GetRTTI` | `0x1416a1380` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416a13a0` | `virtual bool vfunc_13()` |
| 14 | own | `vfunc_14` | `0x1416a1390` | `virtual bool vfunc_14()` |
| 15 | own | `vfunc_15` | `0x1416a10c0` | `virtual bool vfunc_15(`<br>`unsigned int a, void* b)` |

### Vftable `0x142f4ffd0` · subobject +0x0 · 23 slots

COL `0x1432af3d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a1320` | `FadeInRenderStep::~FadeInRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a1380` | `FadeInRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::`<br>`SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::`<br>`GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x1416a13a0` | `FadeInRenderStep::vfunc_13` | yes |
| 14 | `0x1416a1390` | `FadeInRenderStep::vfunc_14` | yes |
| 15 | `0x1416a10c0` | `FadeInRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7FadeInRenderStep@@6B@`

## FieldGameScoreBoardCli

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uishadowexpeditionbossbar.h:35` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nMode` |  |
| +0x08 | `UIScoreDialog*` | `m_pDlg` |  |

## FieldPropertyAmbientLightCli

**class** · size 0x38 (pin) · bases `FieldPropertyAmbientLight` (source) · vftable `0x142ddd2b0` · source `src/ms2/client/ms2/fieldpropertycli.h:24` · status partial

RTTI `FieldPropertyAmbientLightCli` · TD `0x143a6d470` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyAmbientLight` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x2c | `bool` | `m_bCached` |  |
| +0x30 | `float` | `m_fCached` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |

### Vftable `0x142ddd2b0` · subobject +0x0 · 6 slots

COL `0x14325fc28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b28320` | `FieldPropertyAmbientLightCli::`<br>`~FieldPropertyAmbientLightCli` | - |
| 1 | `0x140381600` | `FieldPropertyAmbientLight::vfunc_1` | yes |
| 2 | `0x140381670` | `FieldPropertyAmbientLight::vfunc_2` | yes |
| 3 | `0x1403816f0` | `FieldPropertyAmbientLight::vfunc_3` | yes |
| 4 | `0x140b27930` | `FieldPropertyAmbientLightCli::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyAmbientLightCli@@6B@`

## FieldPropertyDirectionalLightCli

**class** · size 0x40 (pin) · bases `FieldPropertyDirectionalLight` (source) · vftable `0x142ddd2e8` · source `src/ms2/client/ms2/fieldpropertycli.h:33` · status partial

RTTI `FieldPropertyDirectionalLightCli` · TD `0x143a6d4a8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyDirectionalLight` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x34 | `bool` | `m_bCached` |  |
| +0x38 | `float` | `m_fCached` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |

### Vftable `0x142ddd2e8` · subobject +0x0 · 6 slots

COL `0x14325fcb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b28360` | `FieldPropertyDirectionalLightCli::`<br>`~FieldPropertyDirectionalLightCli` | - |
| 1 | `0x140381860` | `FieldPropertyDirectionalLight::vfunc_1` | yes |
| 2 | `0x1403818e0` | `FieldPropertyDirectionalLight::vfunc_2` | yes |
| 3 | `0x140381970` | `FieldPropertyDirectionalLight::vfunc_3` | yes |
| 4 | `0x140b27ac0` | `FieldPropertyDirectionalLightCli::vfunc_4` | yes |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

Vftable symbol(s): `??_7FieldPropertyDirectionalLightCli@@6B@`

## FishingAction

**class** · size 0x18 (pin) · bases `ActionKeyObject` (source) · vftable `0x142dae7f0` · source `src/ms2/client/ms2/actionkeyobject.h:105` · status full

RTTI `FishingAction` · TD `0x143a680c8` · 1 RTTI vftables, 13 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dae7f0` · subobject +0x0 · 13 slots

COL `0x143252e90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140953c60` | `FishingAction::~FishingAction` | - |
| 1 | `0x14095cf80` | `FishingAction::vfunc_1` | - |
| 2 | `0x14095cfb0` | `FishingAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095cfe0` | `FishingAction::vfunc_5` | - |
| 6 | `0x14095d000` | `FishingAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7FishingAction@@6B@`

## FittingDollAction

**class** · size 0x28 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0798` · source `src/ms2/client/ms2/actionkeyobject.h:321` · status full

RTTI `FittingDollAction` · TD `0x143a684b8` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x20 | `egf::EntityID` | `m_id` |  |

### Vftable `0x142db0798` · subobject +0x0 · 13 slots

COL `0x143253518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966080` | `FittingDollAction::~FittingDollAction` | - |
| 1 | `0x14095b7d0` | `FittingDollAction::vfunc_1` | - |
| 2 | `0x14095b940` | `FittingDollAction::vfunc_2` | - |
| 3 | `0x14095bc10` | `FittingDollAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095ba40` | `FittingDollAction::vfunc_5` | - |
| 6 | `0x14095ba60` | `FittingDollAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x14095bbf0` | `FittingDollAction::vfunc_10` | - |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7FittingDollAction@@6B@`

## FittingDollData

**class** · size 0x70 (pin) · bases `CPtred` (source) · vftable `0x142eb3930` · source `src/ms2/client/ms2/cubemapinformationservice_3.h:28` · status partial

RTTI `name` · TD `0x143a829c0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RTTI name; layout from 1410b68a0, storage size 0x70.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `kind` |  |
| +0x20 | `unsigned __int64` | `instanceId` |  |
| - | `int` | `field28` |  |
| +0x2c | `efd::Point3` | `position` |  |
| +0x38 | `efd::Point3` | `rotation` |  |
| +0x50 | `ATL::CAtlArray<MS2Ptr<CItem>>` | `items` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FittingDollData` | - | `virtual ~FittingDollData()` |

### Vftable `0x142eb3930` · subobject +0x0 · 1 slots

COL `0x143288800` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14112d6a0` | `FUN_14112d6a0` | - |

Vftable symbol(s): `??_7FittingDollData@@6B@`

## FittingDollSlot

**class** · size 0xa8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142ec3330` (base subobject) · source `src/ms2/client/ms2/fittingdollslot.h:21` · status full

RTTI `FittingDollSlot` · TD `0x143a844d0` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `int` | `m_nPcId` | object id of the player |
| - | `int` | `m_pad_94` |  |
| +0x98 | `unsigned __int64` | `m_nDollId` | entity id of the doll |
| +0xa0 | `Unk_InventoryEquipSlot` | `m_nSlot` | equip position |
| - | `int` | `m_pad_a4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14121d610` | `virtual int vfunc_0(`<br>`void* p)` |
| 1 | own | `~FittingDollSlot` | `0x14121e4e0` | `virtual ~FittingDollSlot(`<br>`) = default` |
| 8 | own | `vfunc_8` | `0x14121d810` | `virtual int vfunc_8(`<br>`void* p)` |
| 9 | own | `vfunc_9` | `0x14121dc90` | `virtual void vfunc_9()` |
| 13 | own | `vfunc_13` | `0x14121d1c0` | `virtual int vfunc_13()` |
| 14 | own | `vfunc_14` | `0x14121d1d0` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x14121d1f0` | `virtual int vfunc_15()` |
| 18 | own | `vfunc_18` | `0x14121d280` | `virtual int vfunc_18(`<br>`void* p)` |
| 20 | own | `vfunc_20` | `0x14121d330` | `virtual int vfunc_20()` |
| 21 | own | `vfunc_21` | `0x14121d4a0` | `virtual int vfunc_21()` |
| 25 | own | `vfunc_25` | `0x14121db80` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142ec3330` · subobject +0x0 · 26 slots

COL `0x14328c530` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121e500` | `FittingDollSlot::~FittingDollSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14121e560` | `FittingDollSlot::GetClassDesc` | - |
| 3 | `0x14121e5d0` | `FittingDollSlot::TypeCast` | - |
| 4 | `0x14121e620` | `FittingDollSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x14121d810` | `FittingDollSlot::vfunc_8` | yes |
| 9 | `0x14121dc90` | `FittingDollSlot::vfunc_9` | yes |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x14121d1c0` | `FittingDollSlot::vfunc_13` | yes |
| 14 | `0x14121d1d0` | `FittingDollSlot::vfunc_14` | yes |
| 15 | `0x14121d1f0` | `FittingDollSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x14121d280` | `FittingDollSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x14121d330` | `FittingDollSlot::vfunc_20` | yes |
| 21 | `0x14121d4a0` | `FittingDollSlot::vfunc_21` | yes |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x14121db80` | `FittingDollSlot::vfunc_25` | yes |

### Vftable `0x142ec3408` · subobject +0x78 · 1 slots

COL `0x14328c5d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121d610` | `FittingDollSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7FittingDollSlot@@6BBindData@NotifyContext@@@`, `??_7FittingDollSlot@@6BITooltip@@@`

## FittingDollSlotBag

**class** · size 0xe0 (pin) · bases `DragSlotBag` (source) · vftable `0x142ec3550` · source `src/ms2/client/ms2/fittingdollslot.h:60` · status full

RTTI `FittingDollSlotBag` · TD `0x143a844f8` · 1 RTTI vftables, 17 slots · 17 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `ATL::CAtlMap<int,`<br>`Unk_InventoryEquipSlot>` | `m_mapSlot` | slot index -> equip<br>position |
| +0xd0 | `int` | `m_nPcId` |  |
| - | `int` | `m_pad_d4` |  |
| +0xd8 | `unsigned __int64` | `m_nDollId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FittingDollSlotBag` | `0x14121ec70` | `virtual`<br>`~FittingDollSlotBag()` |
| 15 | own | `vfunc_15` | `0x14121ecb0` | `virtual CString`<br>`vfunc_15(int nIndex)` |
| 16 | own | `vfunc_16` | `0x14121ed70` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)` |

### Vftable `0x142ec3550` · subobject +0x0 · 17 slots

COL `0x14328c600` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121efa0` | `FittingDollSlotBag::~FittingDollSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14121f000` | `FittingDollSlotBag::GetClassDesc` | - |
| 3 | `0x14121f070` | `FittingDollSlotBag::TypeCast` | - |
| 4 | `0x14121f0c0` | `FittingDollSlotBag::TypeCast` | - |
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
| 15 | `0x14121ecb0` | `FittingDollSlotBag::vfunc_15` | yes |
| 16 | `0x14121ed70` | `FittingDollSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7FittingDollSlotBag@@6B@`

## fmt::Unk_MpArgType

**struct** · size unknown · namespace `fmt` · vftable unknown · source `src/ms2/client/ms2/uimainplayerinfo.cpp:341` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ULongLong` | `type` |  |

## FunctionCubeAction

**class** · size 0x30 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0728` · source `src/ms2/client/ms2/actionkeyobject.h:301` · status full

RTTI `FunctionCubeAction` · TD `0x143a68488` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_str18` |  |
| +0x20 | `int` | `m_n20` |  |
| +0x28 | `egf::EntityID` | `m_id` |  |

### Vftable `0x142db0728` · subobject +0x0 · 13 slots

COL `0x143253490` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409660c0` | `FunctionCubeAction::~FunctionCubeAction` | - |
| 1 | `0x14095ae90` | `FunctionCubeAction::vfunc_1` | - |
| 2 | `0x14095b280` | `FunctionCubeAction::vfunc_2` | - |
| 3 | `0x14095b6b0` | `FunctionCubeAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095b470` | `FunctionCubeAction::vfunc_5` | - |
| 6 | `0x14095b490` | `FunctionCubeAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x14095b590` | `FunctionCubeAction::vfunc_8` | - |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x14095b690` | `FunctionCubeAction::vfunc_10` | - |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7FunctionCubeAction@@6B@`

## FunctionCubeData

**class** · size 0x138 (pin) · bases `CPtred` (source) · vftable `0x142ec4d50` · source `src/ms2/client/ms2/functioncubeobject.h:64` · status full

RTTI `FunctionCubeData` · TD `0x143a84838` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nCubeId` |  |
| +0x1c | `int` | `m_bBuff` | "Buy"-like flag (1 for kind<br>3/9 with sub 1) |
| +0x20 | `int` | `m_bLike` |  |
| +0x24 | `int` | `m_nKind` |  |
| +0x28 | `int` | `m_nSubKind` |  |
| +0x2c | `int` | `m_nSub` |  |
| +0x30 | `int` | `m_nEffect` |  |
| +0x34 | `int` | `m_n34` |  |
| +0x38 | `Unk_FcStrListList` | `m_anims` | per-state animation name<br>lists (6 states) |
| +0x58 | `Unk_FcStrList` | `m_sounds` | per-state sound names (6<br>states) |
| +0x78 | `int` | `m_aAnim[3]` |  |
| +0x84 | `int` | `m_n84` |  |
| +0x88 | `CString` | `m_strModel` |  |
| +0x90 | `int` | `m_n90` |  |
| +0x98 | `CString` | `m_strStr98` |  |
| +0xa0 | `Vector3` | `m_vA0` |  |
| +0xac | `Vector3` | `m_vAC` |  |
| +0xb8 | `CString` | `m_strB8` |  |
| +0xc0 | `CString` | `m_strC0` |  |
| +0xc8 | `CString` | `m_strC8` |  |
| +0xd0 | `CObjectData::`<br>`AdditionalEffect` | `m_opt` |  |
| +0xe8 | `int` | `m_nE8` |  |
| +0xec | `int` | `m_nEC` |  |
| +0xf0 | `int` | `m_nF0` |  |
| +0xf4 | `int` | `m_nF4` |  |
| +0xf8 | `int` | `m_nF8` |  |
| +0xfc | `int` | `m_nFC` |  |
| +0x100 | `int` | `m_n100` |  |
| +0x104 | `int` | `m_n104` |  |
| +0x108 | `CString` | `m_str108` |  |
| +0x110 | `int` | `m_n110` |  |
| +0x118 | `Unk_FcSkillText` | `m_skill` |  |
| +0x130 | `Unk_FcNotice` | `m_notice` |  |

### Vftable `0x142ec4d50` · subobject +0x0 · 1 slots

COL `0x14328cc00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14122e2c0` | `FunctionCubeData::~FunctionCubeData` | - |

Vftable symbol(s): `??_7FunctionCubeData@@6B@`

## FusionSlotBag

**class** · size 0xb0 (pin) · bases `DragSlotBag` (source) · vftable `0x142ec5bb8` · source `src/ms2/client/ms2/fusionslotbag.h:16` · status full

RTTI `FusionSlotBag` · TD `0x143a84c58` · 1 RTTI vftables, 17 slots · 16 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `int` | `m_nType` | ctor argument (0 in the<br>creator) |
| - | `int` | `m_pad_8c` |  |
| +0x90 | `ATL::CAtlArray<unsigned`<br>`__int64>` | `m_uids` | uids of the items shown |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FusionSlotBag` | `0x14123a270` | `virtual ~FusionSlotBag()` |
| 15 | own | `vfunc_15` | `0x14123a2b0` | `virtual CString vfunc_15(`<br>`int nIndex)` |
| 16 | own | `vfunc_16` | `0x14123a300` | `virtual DragSlot* vfunc_16(`<br>`int nIndex)` |

### Vftable `0x142ec5bb8` · subobject +0x0 · 17 slots

COL `0x14328d3b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14123adb0` | `FusionSlotBag::~FusionSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14123ae10` | `FusionSlotBag::GetClassDesc` | - |
| 3 | `0x14123ae80` | `FusionSlotBag::TypeCast` | - |
| 4 | `0x14123aed0` | `FusionSlotBag::TypeCast` | - |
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
| 15 | `0x14123a2b0` | `FusionSlotBag::vfunc_15` | yes |
| 16 | `0x14123a300` | `FusionSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7FusionSlotBag@@6B@`

## GameEventAttendGiftCli

**class** · size 0x128 (scan) · bases `GameEventAttendGift` (source) · vftable `0x142e208b8` · source `src/ms2/client/ms2/gameeventcli.h:88` · status partial

RTTI `GameEventAttendGiftCli` · TD `0x143a74b00` · 1 RTTI vftables, 11 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventAttendGift` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |

### Vftable `0x142e208b8` · subobject +0x0 · 11 slots

COL `0x14326d218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9af0` | `GameEventAttendGiftCli::`<br>`~GameEventAttendGiftCli` | - |
| 1 | `0x140ce32b0` | `GameEventAttendGiftCli::GetTypeName` | yes |
| 2 | `0x1403fb5e0` | `GameEventAttendGift::vfunc_2` | yes |
| 3 | `0x1403fb5f0` | `GameEventAttendGift::vfunc_3` | yes |
| 4 | `0x1403fb770` | `GameEventAttendGift::vfunc_4` | yes |
| 5 | `0x140ce3300` | `GameEventAttendGiftCli::OnStart` | yes |
| 6 | `0x140ce33c0` | `GameEventAttendGiftCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |
| 10 | `0x140ce3480` | `GameEventAttendGiftCli::vfunc_10` | yes |

Vftable symbol(s): `??_7GameEventAttendGiftCli@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiattendgiftdialog.cpp:107`

## GameEventBurningLevelupCli

**class** · size 0xe0 (scan) · bases `GameEventBurningLevelup` (source) · vftable `0x142e20d40` · source `src/ms2/client/ms2/gameeventcli.h:249` · status partial

RTTI `GameEventBurningLevelupCli` · TD `0x143a74d88` · 1 RTTI vftables, 11 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventBurningLevelup` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName(`<br>`)` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 10 | own | `vfunc_10` | `0x140ce65f0` | `virtual void vfunc_10(`<br>`NotifyObject*)` |

### Vftable `0x142e20d40` · subobject +0x0 · 11 slots

COL `0x14326d9d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9b30` | `GameEventBurningLevelupCli::`<br>`~GameEventBurningLevelupCli` | - |
| 1 | `0x140ce6180` | `GameEventBurningLevelupCli::GetTypeName` | yes |
| 2 | `0x1403d1ad0` | `GameEventBurningLevelup::vfunc_2` | yes |
| 3 | `0x1403d27b0` | `GameEventBurningLevelup::vfunc_3` | yes |
| 4 | `0x1403d2800` | `GameEventBurningLevelup::vfunc_4` | yes |
| 5 | `0x140ce61d0` | `GameEventBurningLevelupCli::OnStart` | yes |
| 6 | `0x140ce6360` | `GameEventBurningLevelupCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |
| 10 | `0x140ce65f0` | `GameEventBurningLevelupCli::vfunc_10` | yes |

Vftable symbol(s): `??_7GameEventBurningLevelupCli@@6B@`

## GameEventCashAttendCli

**class** · size 0xf0 (scan) · bases `GameEventCashAttend` (source) · vftable `0x142e20918` · source `src/ms2/client/ms2/gameeventcli.h:119` · status partial

RTTI `GameEventCashAttendCli` · TD `0x143a74b30` · 1 RTTI vftables, 11 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventCashAttend` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |

### Vftable `0x142e20918` · subobject +0x0 · 11 slots

COL `0x14326d2b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9b70` | `GameEventCashAttendCli::`<br>`~GameEventCashAttendCli` | - |
| 1 | `0x140ce3bd0` | `GameEventCashAttendCli::GetTypeName` | yes |
| 2 | `0x1403fbb00` | `GameEventCashAttend::vfunc_2` | yes |
| 3 | `0x1403fbbd0` | `GameEventCashAttend::vfunc_3` | yes |
| 4 | `0x1403fbc70` | `GameEventCashAttend::vfunc_4` | yes |
| 5 | `0x140ce3c20` | `GameEventCashAttendCli::OnStart` | yes |
| 6 | `0x140ce3c90` | `GameEventCashAttendCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |
| 10 | `0x140ce3d00` | `GameEventCashAttendCli::vfunc_10` | yes |

Vftable symbol(s): `??_7GameEventCashAttendCli@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uicashattenddialog.cpp:174`

## GameEventCoupleDanceCli

**class** · size 0xe0 (scan) · bases `GameEventCoupleDance` (source) · vftable `0x142e20c90` · source `src/ms2/client/ms2/gameeventcli.h:229` · status partial

RTTI `GameEventCoupleDanceCli` · TD `0x143a74d20` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventCoupleDance` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20c90` · subobject +0x0 · 10 slots

COL `0x14326d8a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9bb0` | `GameEventCoupleDanceCli::`<br>`~GameEventCoupleDanceCli` | - |
| 1 | `0x140ce5b00` | `GameEventCoupleDanceCli::GetTypeName` | yes |
| 2 | `0x1403d3170` | `GameEventCoupleDance::vfunc_2` | yes |
| 3 | `0x1403d34d0` | `GameEventCoupleDance::vfunc_3` | yes |
| 4 | `0x1403d3520` | `GameEventCoupleDance::vfunc_4` | yes |
| 5 | `0x140ce5b50` | `GameEventCoupleDanceCli::OnStart` | yes |
| 6 | `0x140ce5ca0` | `GameEventCoupleDanceCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventCoupleDanceCli@@6B@`

## GameEventCustomTriggerStringCli

**class** · size 0x100 (scan) · bases `GameEventCustomTriggerString` (source) · vftable `0x142e20ce8` · source `src/ms2/client/ms2/gameeventcli.h:238` · status partial

RTTI `GameEventCustomTriggerStringCli` · TD `0x143a74d50` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventCustomTriggerString` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20ce8` · subobject +0x0 · 10 slots

COL `0x14326d938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9bf0` | `GameEventCustomTriggerStringCli::`<br>`~GameEventCustomTriggerStringCli` | - |
| 1 | `0x140ce5f30` | `GameEventCustomTriggerStringCli::`<br>`GetTypeName` | yes |
| 2 | `0x1403d01c0` | `GameEventCustomTriggerString::vfunc_2` | yes |
| 3 | `0x1403d0360` | `GameEventCustomTriggerString::vfunc_3` | yes |
| 4 | `0x1403d03a0` | `GameEventCustomTriggerString::vfunc_4` | yes |
| 5 | `0x140ce5f80` | `GameEventCustomTriggerStringCli::OnStart` | yes |
| 6 | `0x140ce6080` | `GameEventCustomTriggerStringCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventCustomTriggerStringCli@@6B@`

## GameEventDTRewardCli

**class** · size 0xf0 (scan) · bases `GameEventDTReward` (source) · vftable `0x142e207b0` · source `src/ms2/client/ms2/gameeventcli.h:60` · status partial

RTTI `GameEventDTRewardCli` · TD `0x143a74a58` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventDTReward` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e207b0` · subobject +0x0 · 10 slots

COL `0x14326d050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9c30` | `GameEventDTRewardCli::~GameEventDTRewardCli` | - |
| 1 | `0x140ce2d90` | `GameEventDTRewardCli::GetTypeName` | yes |
| 2 | `0x14041b280` | `GameEventDTReward::vfunc_2` | yes |
| 3 | `0x14041b3c0` | `GameEventDTReward::vfunc_3` | yes |
| 4 | `0x14041b490` | `GameEventDTReward::vfunc_4` | yes |
| 5 | `0x140ce2de0` | `GameEventDTRewardCli::OnStart` | yes |
| 6 | `0x140ce2f30` | `GameEventDTRewardCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDTRewardCli@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

