# Client gameplay (src/ms2/client/ms2) (M - P)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 135 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## MonochromeEffectParam

**class** · size 0x68 (pin) · bases `CPostEffectParam` (source) · vftable `0x142f198d8` · source `src/ms2/client/ms2/monochromeeffectparam.h:8` · status partial

RTTI `MonochromeEffectParam` · TD `0x143a8b860` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPostEffectParam` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `float` | `m_fSaturationMin` | "saturationMin" |
| +0x64 | `float` | `m_fSaturationMax` | "saturationMax" = 1 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141487730` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142f198d8` · subobject +0x0 · 8 slots

COL `0x14329c0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414879d0` | `MonochromeEffectParam::~MonochromeEffectParam` | - |
| 1 | `0x141487730` | `MonochromeEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x140dbce60` | `CPostEffectParam::vfunc_6` | yes |
| 7 | `0x140dbcf00` | `CPostEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7MonochromeEffectParam@@6B@`

## MonochromeRenderStep

**class** · size 0xa0 (scan) · bases `PostProcessEffect` (source) · vftable `0x142f50448` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:323` · status partial

RTTI `MonochromeRenderStep` · TD `0x143a930a8` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MonochromeRenderStep` | `0x1416a1cd0` | `virtual`<br>`~MonochromeRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416a1f00` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416a1f20` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416a1f10` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416a1d20` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |

### Vftable `0x142f50448` · subobject +0x0 · 23 slots

COL `0x1432af5c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a1ea0` | `MonochromeRenderStep::~MonochromeRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a1f00` | `MonochromeRenderStep::GetRTTI` | yes |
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
| 13 | `0x1416a1f20` | `MonochromeRenderStep::vfunc_13` | yes |
| 14 | `0x1416a1f10` | `MonochromeRenderStep::vfunc_14` | yes |
| 15 | `0x1416a1d20` | `MonochromeRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7MonochromeRenderStep@@6B@`

## MotionBlurRenderStep

**class** · size 0xa0 (scan) · bases `PostProcessEffect` (source) · vftable `0x142f505d0` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:335` · status partial

RTTI `MotionBlurRenderStep` · TD `0x143a930d8` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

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
| static | `NiTexturingProperty*` | `ms_pkTexProp` | (the screen quad's texturing<br>property) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MotionBlurRenderStep` | `0x1416a1fb0` | `virtual`<br>`~MotionBlurRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416a23e0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416a2430` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416a2420` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416a1fe0` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |

### Vftable `0x142f505d0` · subobject +0x0 · 23 slots

COL `0x1432af670` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a2380` | `MotionBlurRenderStep::~MotionBlurRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a23e0` | `MotionBlurRenderStep::GetRTTI` | yes |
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
| 13 | `0x1416a2430` | `MotionBlurRenderStep::vfunc_13` | yes |
| 14 | `0x1416a2420` | `MotionBlurRenderStep::vfunc_14` | yes |
| 15 | `0x1416a1fe0` | `MotionBlurRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7MotionBlurRenderStep@@6B@`

## MRTShaderPickerMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d25f0` · source `src/ms2/client/ms2/material/ms2materials.h:304` · status partial

RTTI `MRTShaderPickerMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GenerateVertexShadeTree` | - | `virtual bool`<br>`GenerateVertexShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 1 | own | `GeneratePixelShadeTree` | - | `virtual bool`<br>`GeneratePixelShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 2 | own | `SetupTransformPipeline` | - | `virtual bool`<br>`SetupTransformPipeline(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkOutProjPos,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertexDesc, bool`<br>`bForceWorldView, bool`<br>`bForceViewPos,` |
| 3 | own | `HandleVertexUVSets` | - | `virtual bool`<br>`HandleVertexUVSets(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResou` |
| 4 | own | `HandlePixelInputs` | - | `virtual bool`<br>`HandlePixelInputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixelDesc,`<br>`NiMaterialResource*&`<br>`pkPixelWorldPos,`<br>`NiMaterialResource*&`<br>`pkPixelWorldNorm, NiMate` |
| 5 | own | `HandleMRTOutputs` | - | `virtual bool`<br>`HandleMRTOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource**`<br>`apkUVSets)` |
| 6 | own | `ConvertUVColorToFloat4` | - | `virtual bool`<br>`ConvertUVColorToFloat4(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkInput,`<br>`NiMaterialResource*&`<br>`pkOutput)` |
| 7 | own | `ConvertFloat2ToFloat4` | - | `virtual bool`<br>`ConvertFloat2ToFloat4(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkInput,`<br>`NiMaterialResource*&`<br>`pkOutput)` |
| 8 | own | `ConvertFloat3ToFloat4` | - | `virtual bool`<br>`ConvertFloat3ToFloat4(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkInput,`<br>`NiMaterialResource*&`<br>`pkOutput)` |

Vftable symbol(s): `??_7MRTShaderPickerMaterial@@6B@`

## MS2

**class** · size 0xa8 (pin) · bases `efd::ISystemService`, `TSingleton<MS2>` (source) · vftable `0x142f1e0a0` (base subobject) · source `src/ms2/client/ms2/ms2.h:32` · status partial

RTTI `name` · TD `0x143a8ba70` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, rtti-vftables

> // MS2 (RTTI name, efd system service, class id 0x06100001, display name "MapleStory2") owns the efd::ServiceManager:

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`MS2>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `efd::SmartPointer<`<br>`efd::ServiceManager>` | `m_spServiceManager` |  |
| +0x30 | `efd::SmartPointer<`<br>`efd::FileDestination>` | `m_spFileDest` | "MapleStory2_<pid>.log" |
| +0x38 | `efd::SmartPointer<`<br>`efd::`<br>`DebugOutDestination>` | `m_spDebugOutDest` |  |
| +0x40 | `efdPhysX::`<br>`PhysXSDKManager*` | `m_pPhysXManager` |  |
| +0x48 | `MS2PhysXAllocator*` | `m_pPhysXAllocator` |  |
| +0x50 | `CPhysXError*` | `m_pPhysXOutput` |  |
| +0x58 | `int` | `m_bQuit` |  |
| +0x60 | `efd::utf8string` | `m_strLogFile` |  |
| +0x80 | `efd::SmartPointer<`<br>`NiMaterial>` | `m_spDirShadowMaterial` | the shadow write<br>materials |
| +0x88 | `efd::SmartPointer<`<br>`NiMaterial>` | `m_spPointShadowMaterial` |  |
| +0x90 | `efd::SmartPointer<`<br>`NiMaterial>` | `m_spSpotShadowMaterial` |  |
| +0x98 | `CMS2DefaultSurfaceCreator*` | `m_pSurfaceCreator` |  |
| +0xa0 | `unsigned int` | `m_uiLastTickTime` |  |
| +0xa4 | `int` | `m_bCrashOnShutdown` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2` | `0x141489c40` | `virtual ~MS2()` |
| 1 | own | `GetDisplayName` | `0x14148ed20` | `virtual const char*`<br>`GetDisplayName() const` |
| 2 | own | `GetClassID` | `0x14148ed40` | `virtual efd::ClassID`<br>`GetClassID() const` |
| 3 | own | `OnPreInit` | `0x14148ed60` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pDependencyRegistrar)` |
| 4 | own | `OnInit` | `0x14148ee00` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 5 | own | `OnTick` | `0x14148f180` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 6 | own | `OnShutdown` | `0x14148f1c0` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142f1e0a0` · subobject +0x0 · 16 slots

COL `0x14329c4e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14149fd80` | `MS2::DeleteThis` | - |
| 1 | `0x1414a59d0` | `MS2::IncRefCount` | - |
| 2 | `0x14149fc90` | `MS2::DecRefCount` | - |
| 3 | `0x1414a5920` | `MS2::GetRefCount` | - |
| 4 | `0x1414a69c0` | `MS2::TypeCast` | - |
| 5 | `0x1414a6970` | `MS2::TypeCast` | - |
| 6 | `0x1414a5640` | `MS2::GetClassDesc` | - |
| 7 | `0x14148ed40` | `MS2::GetClassID` | yes |
| 8 | `0x141498a60` | `MS2::~MS2` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x14148ed60` | `MS2::OnPreInit` | yes |
| 12 | `0x14148ee00` | `MS2::OnInit` | yes |
| 13 | `0x14148f180` | `MS2::OnTick` | yes |
| 14 | `0x14148f1c0` | `MS2::OnShutdown` | yes |
| 15 | `0x14148ed20` | `MS2::GetDisplayName` | yes |

### Vftable `0x142f1e128` · subobject +0x18 · 1 slots

COL `0x14329c5f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498354` | `MS2::~MS2` | yes |

Vftable symbol(s): `??_7MS2@@6BISystemService@efd@@@`, `??_7MS2@@6B?$TSingleton@VMS2@@@@@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:255`, `src/ms2/unnamed/unit_1414a1c30.cpp:1826`

## MS2ActorManager

**class** · size 0x158 (pin) · bases `NiActorManager` (source) · vftable `0x142e32278` (base subobject) · source `src/ms2/client/ms2/ms2actormanager.h:29` · status full

RTTI `MS2ActorManager` · TD `0x143a76e80` · 3 RTTI vftables, 10 slots · 6 recovered slots · flags: vtable-base-only, no-fields, rtti-vftables

> // - vftable 0x142e32278 (RTTI MS2ActorManager), 6 slots: 0 ??_G 0x140d83f60 (dtor 0x140d81400, frees 0x158),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiActorManager` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `NiSequenceData::`<br>`ActivationCallback` | 16 | -1 | 0 | 0 | 64 | - |
| 5 | `NiControllerSequence::`<br>`TextKeyCallback` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2ActorManager` | `0x140d81400` | `virtual`<br>`~MS2ActorManager()` |
| 3 | own | `Clone` | `0x140d81930` | `virtual NiActorManager*`<br>`Clone(NiCloningProcess*`<br>`pkCloningProcess =`<br>`NULL)` |
| 5 | own | `CloneOnlyAnimation` | `0x140d81d00` | `virtual NiActorManager*`<br>`CloneOnlyAnimation(`<br>`NiAVObject* pkAVObject,`<br>`bool`<br>`bCumulativeAnimation)` |

### Vftable `0x142e32278` · subobject +0x0 · 6 slots

COL `0x1432713e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83f60` | `MS2ActorManager::~MS2ActorManager` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140d850f0` | `MS2ActorManager::GetRTTI` | - |
| 3 | `0x140d81930` | `MS2ActorManager::Clone` | yes |
| 4 | `0x141c45340` | `NiActorManager::Update` | - |
| 5 | `0x140d81d00` | `MS2ActorManager::CloneOnlyAnimation` | yes |

### Vftable `0x142e322b0` · subobject +0x10 · 2 slots

COL `0x143271598` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d8397c` | `MS2ActorManager::~MS2ActorManager` | yes |
| 1 | `0x141c3e780` | `NiActorManager::ActivationChanged` | - |

### Vftable `0x142e322c8` · subobject +0x18 · 2 slots

COL `0x1432715c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83988` | `MS2ActorManager::~MS2ActorManager` | yes |
| 1 | `0x141c44bd0` | `NiActorManager::TextKeyEvent` | - |

Vftable symbol(s): `??_7MS2ActorManager@@6BNiRefObject@@@`, `??_7MS2ActorManager@@6BActivationCallback@NiSequenceData@@@`, `??_7MS2ActorManager@@6BTextKeyCallback@NiControllerSequence@@@`

*Other unit-local views:* `src/ms2/client/ms2/kfmmodel.cpp:76`

## MS2ActorUpdater

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142f1e838` · source `src/ms2/client/ms2/ms2actorupdater.h:10` · status partial

RTTI `MS2ActorUpdater` · TD `0x143a8c0e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CMeshUpdateGate*` | `m_pGate` |  |
| +0x20 | `egf::EntityID` | `m_kId` |  |
| +0x28 | `float` | `m_fDistA` |  |
| +0x2c | `float` | `m_fDistB` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2ActorUpdater` | `0x1414a8380` | `virtual ~MS2ActorUpdater(`<br>`)` |

### Vftable `0x142f1e838` · subobject +0x0 · 1 slots

COL `0x14329d6a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414a8710` | `MS2ActorUpdater::~MS2ActorUpdater` | yes |

Vftable symbol(s): `??_7MS2ActorUpdater@@6B@`

## MS2AfterImageRenderListProcessor

**class** · size 0xe8 (pin) · bases `MS2RenderListProcessor` (source) · vftable `0x142f22eb0` · source `src/ms2/client/ms2/ms2afterimagerenderlistprocessor.h:7` · status partial

RTTI `of` · TD `0x143a8cbd8` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

> // ms2afterimagerenderlistprocessor.h - MS2AfterImageRenderListProcessor (0xe8 bytes, vftable 0x142f22eb0, no RTTI of its

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2RenderListProcessor` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `NiShaderSortProcessor` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `NiAlphaSortProcessor` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NiBackToFrontSortProcessor` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `PreRenderProcessList` | `0x1414decd0` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142f22eb0` · subobject +0x0 · 6 slots

COL `0x14329f0d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414e5cd0` | `MS2AfterImageRenderListProcessor::`<br>`~MS2AfterImageRenderListProcessor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1414e6700` | `MS2RenderListProcessor::GetRTTI` | - |
| 3 | `0x1414decd0` | `MS2AfterImageRenderListProcessor::`<br>`PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d2b140` | `NiShaderSortProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2AfterImageRenderListProcessor@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/afterimageitem.h:115`

## MS2AnimationService

**class** · size 0x138 (pin) · bases `egmAnimation::AnimationService` (source) · vftable `0x142f1eee8` (base subobject) · source `src/ms2/client/ms2/ms2animationservice.h:13` · status partial

RTTI `MS2AnimationService` · TD `0x143a8c140` · 2 RTTI vftables, 30 slots · flags: vtable-base-only, no-fields, rtti-vftables

> // ms2animationservice.h - MS2AnimationService (RTTI .?AVMS2AnimationService@@): the game's subclass of the engine's

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egmAnimation::`<br>`AnimationService` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 66 | - |
| 5 | `egf::`<br>`IPropertyCallback` | 32 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 40 | -1 | 0 | 0 | 66 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2AnimationService` | `0x1414a87c0` | `virtual`<br>`~MS2AnimationService(`<br>`)` |
| 1 | own | `OnInit` | `0x1414a8850` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 2 | own | `OnTick` | `0x1414a8880` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 3 | own | `OnShutdown` | `0x1414a8910` | `virtual efd::`<br>`AsyncResult`<br>`OnShutdown()` |
| 4 | own | `OnAssetLoadFailure` | `0x1414a8f00` | `virtual void`<br>`OnAssetLoadFailure(`<br>`AssetDataPtr`<br>`spAssetData)` |

### Vftable `0x142f1eee8` · subobject +0x0 · 28 slots

COL `0x14329d778` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414ac570` | `egmAnimation::AnimationService::DeleteThis` | - |
| 1 | `0x1414ac940` | `egmAnimation::AnimationService::`<br>`IncRefCount` | - |
| 2 | `0x1414ac490` | `egmAnimation::AnimationService::`<br>`DecRefCount` | - |
| 3 | `0x1414ac8d0` | `egmAnimation::AnimationService::`<br>`GetRefCount` | - |
| 4 | `0x1414ad610` | `egmAnimation::AnimationService::TypeCast` | - |
| 5 | `0x1414ad5c0` | `egmAnimation::AnimationService::TypeCast` | - |
| 6 | `0x1414ac860` | `egmAnimation::AnimationService::`<br>`GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1414ac330` | `MS2AnimationService::~MS2AnimationService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x14227e270` | `egmAnimation::AnimationService::OnPreInit` | - |
| 12 | `0x1414a8850` | `MS2AnimationService::OnInit` | yes |
| 13 | `0x1414a8880` | `MS2AnimationService::OnTick` | yes |
| 14 | `0x1414a8910` | `MS2AnimationService::OnShutdown` | yes |
| 15 | `0x14227c280` | `egmAnimation::AnimationService::`<br>`GetDisplayName` | - |
| 16 | `0x142279d20` | `egmAnimation::AnimationService::`<br>`ActivateLayeredSequenceById` | - |
| 17 | `0x14227bc90` | `egmAnimation::AnimationService::`<br>`DeactivateLayeredSequenceById` | - |
| 18 | `0x14227d900` | `egmAnimation::AnimationService::`<br>`ListenForTextKeyEvents` | - |
| 19 | `0x142279f80` | `egmAnimation::AnimationService::`<br>`AddEntityWithActorModel` | - |
| 20 | `0x14227f190` | `egmAnimation::AnimationService::`<br>`RemoveEntityWithActorModel` | - |
| 21 | `0x14227be40` | `egmAnimation::AnimationService::`<br>`EntityEnterWorld` | - |
| 22 | `0x14227beb0` | `egmAnimation::AnimationService::`<br>`EntityExitWorld` | - |
| 23 | `0x1414a8f00` | `MS2AnimationService::OnAssetLoadFailure` | yes |
| 24 | `0x142280340` | `egmAnimation::AnimationService::`<br>`UpdateDiscoveredEntity` | - |
| 25 | `0x14227fd50` | `egmAnimation::AnimationService::`<br>`SubscribeToMessages` | - |
| 26 | `0x14227df20` | `egmAnimation::AnimationService::`<br>`OnActorAdded` | - |
| 27 | `0x14227e000` | `egmAnimation::AnimationService::`<br>`OnActorRemoved` | - |

### Vftable `0x142f1efd0` · subobject +0x20 · 2 slots

COL `0x14329d898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14227e550` | `egmAnimation::AnimationService::`<br>`OnPropertyUpdate` | - |
| 1 | `0x1414ac238` | `MS2AnimationService::~MS2AnimationService` | yes |

Vftable symbol(s): `??_7MS2AnimationService@@6BISystemService@efd@@@`, `??_7MS2AnimationService@@6BIPropertyCallback@egf@@@`

## MS2CameraService

**class** · size 0xa0 (pin) · bases `ecr::CameraService`, `egf::IPropertyCallback` (source) · vftable `0x142f1f210` · source `src/ms2/client/ms2/ms2cameraservice.h:14` · status partial

RTTI `MS2CameraService` · TD `0x143a8c200` · 3 RTTI vftables, 29 slots · flags: rtti-vftables

> // ms2cameraservice.h - MS2CameraService (RTTI .?AVMS2CameraService@@): the game's subclass of the engine's ecr::CameraService.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::CameraService` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 66 | - |
| 5 | `ecr::`<br>`IRenderServiceDelegate` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `egf::`<br>`IPropertyCallback` | 104 | -1 | 0 | 1 | 64 | yes |
| 7 | `efd::MemObject` | 112 | -1 | 0 | 0 | 66 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x70 | `ATL::CRBMap<egf::`<br>`EntityID, int>` | `m_dirty` | , entities whose camera needs<br>refreshing |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2CameraService` | `0x1414af3a0` | `virtual`<br>`~MS2CameraService()` |
| 1 | own | `OnPreInit` | `0x1414af410` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pDependencyRegistrar)` |
| 2 | own | `OnTick` | `0x1414af4d0` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 3 | own | `OnPropertyUpdate` | `0x1414af5e0` | `virtual void`<br>`OnPropertyUpdate(const`<br>`efd::ClassID& callerID,`<br>`egf::Entity* pEntity,`<br>`const egf::PropertyID&`<br>`propertyID, const egf::`<br>`IProperty* pProperty,`<br>`const efd::UInt32 tags)` |

### Vftable `0x142f1f128` · subobject +0x0 · 17 slots

COL `0x14329da10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414afd80` | `ecr::CameraService::DeleteThis` | - |
| 1 | `0x1414b0070` | `ecr::CameraService::IncRefCount` | - |
| 2 | `0x1414afcf0` | `ecr::CameraService::DecRefCount` | - |
| 3 | `0x1414b0030` | `ecr::CameraService::GetRefCount` | - |
| 4 | `0x1414b0d80` | `ecr::CameraService::TypeCast` | - |
| 5 | `0x1414b0d30` | `ecr::CameraService::TypeCast` | - |
| 6 | `0x1414aff60` | `ecr::CameraService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1414afc60` | `MS2CameraService::~MS2CameraService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1414af410` | `MS2CameraService::OnPreInit` | yes |
| 12 | `0x14200b430` | `ecr::CameraService::OnInit` | - |
| 13 | `0x1414af4d0` | `MS2CameraService::OnTick` | yes |
| 14 | `0x14200b6a0` | `ecr::CameraService::OnShutdown` | - |
| 15 | `0x14200aba0` | `ecr::CameraService::GetDisplayName` | - |
| 16 | `0x14200a850` | `ecr::CameraService::CreateCamera` | - |

### Vftable `0x142f1f1b8` · subobject +0x18 · 10 slots

COL `0x14329dba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414afba4` | `MS2CameraService::~MS2CameraService` | yes |
| 1 | `0x14200e3b0` | `ecr::IRenderServiceDelegate::OnSurfaceAdded` | - |
| 2 | `0x14200e3e0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRecreated` | - |
| 3 | `0x14200b790` | `ecr::CameraService::OnSurfaceRemoved` | - |
| 4 | `0x14200e3d0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfacePreDraw` | - |
| 5 | `0x14200e3c0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfacePostDraw` | - |
| 6 | `0x14200e3a0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceActiveChanged` | - |
| 7 | `0x14200e370` | `ecr::IRenderServiceDelegate::`<br>`OnRenderServiceShutdown` | - |
| 8 | `0x14200e380` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityAdded` | - |
| 9 | `0x14200e390` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityRemoved` | - |

### Vftable `0x142f1f210` · subobject +0x68 · 2 slots

COL `0x14329dbd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414af5e0` | `MS2CameraService::OnPropertyUpdate` | yes |
| 1 | `0x1414afbb0` | `MS2CameraService::~MS2CameraService` | yes |

Vftable symbol(s): `??_7MS2CameraService@@6B@`, `??_7MS2CameraService@@6BISystemService@efd@@@`, `??_7MS2CameraService@@6BIRenderServiceDelegate@ecr@@@`

## MS2CharacterDepthMaterial

**class** · size unknown · bases `MS2DepthMaterial` (source) · vftable `0x1431d3838` · source `src/ms2/client/ms2/material/ms2materials.h:581` · status partial

RTTI `MS2CharacterDepthMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `AttachDepthNode` | - | `virtual NiMaterialNodePtr`<br>`AttachDepthNode(const`<br>`NiFixedString& kNodeName,`<br>`Context& kContext,`<br>`NiMaterialResource* pkOpacity,`<br>`NiMaterialResource* pkInput)` |

Vftable symbol(s): `??_7MS2CharacterDepthMaterial@@6B@`

## MS2DecorationMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d48e0` · source `src/ms2/client/ms2/material/ms2materials.h:504` · status partial

RTTI `MS2DecorationMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `SetupPackingRequirements` | - | `virtual bool`<br>`SetupPackingRequirements(`<br>`NiShader* pkShader,`<br>`NiMaterialDescriptor*`<br>`pkMaterialDescriptor,`<br>`RenderPassDescriptor*`<br>`pkRenderPasses, unsigned`<br>`int uiCount)` |
| 1 | own | `HandlePositionFragment` | - | `virtual bool`<br>`HandlePositionFragment(`<br>`Context& kContext,`<br>`TransformType eTransType,`<br>`NiMaterialResource*&`<br>`pkVertWorldPos,`<br>`NiMaterialResource*&`<br>`pkWorldMatrix)` |

Vftable symbol(s): `??_7MS2DecorationMaterial@@6B@`

## MS2DefaultShimmerValueMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d3ca8` · source `src/ms2/client/ms2/material/ms2materials.h:435` · status partial

RTTI `MS2DefaultShimmerValueMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GenerateVertexShadeTree` | - | `virtual bool`<br>`GenerateVertexShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 1 | own | `GeneratePixelShadeTree` | - | `virtual bool`<br>`GeneratePixelShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 2 | own | `GenerateShaderDescArray` | - | `virtual ReturnCode`<br>`GenerateShaderDescArray(`<br>`NiMaterialDescriptor*`<br>`pkMaterialDescriptor,`<br>`RenderPassDescriptor*`<br>`pkRenderPasses, unsigned`<br>`int uiMaxCount, unsigned`<br>`int& uiCountAdded)` |
| 3 | own | `HandleVertexUVSets` | - | `virtual bool`<br>`HandleVertexUVSets(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResou` |
| 4 | own | `HandleFinalVertexOutputs` | - | `virtual bool`<br>`HandleFinalVertexOutputs(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal, NiMateria` |
| 5 | own | `HandleMS2FinalPixelOutputs` | - | `virtual bool`<br>`HandleMS2FinalPixelOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector, NiMater` |

Vftable symbol(s): `??_7MS2DefaultShimmerValueMaterial@@6B@`

## MS2DefaultTexturePalette

**class** · size 0x10 (pin) · bases `NiTexturePalette` (source) · vftable `0x142f26550` · source `src/ms2/client/ms2/ms2scenegraphservice.h:19` · status partial

RTTI `MS2DefaultTexturePalette` · TD `0x143a8d1a8` · 1 RTTI vftables, 4 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTexturePalette` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTexture` | `0x1414f0c00` | `virtual NiTexture* GetTexture(`<br>`const char* pcPath, NiTexture*`<br>`pkSelf) const` |
| 1 | own | `SetTexture` | `0x1414f0ca0` | `virtual void SetTexture(const`<br>`char* pcPath, NiTexture* pkTex)` |

### Vftable `0x142f26550` · subobject +0x0 · 4 slots

COL `0x14329faf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414fc600` | `MS2DefaultTexturePalette::`<br>`~MS2DefaultTexturePalette` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1414f0c00` | `MS2DefaultTexturePalette::GetTexture` | yes |
| 3 | `0x1414f0ca0` | `MS2DefaultTexturePalette::SetTexture` | yes |

Vftable symbol(s): `??_7MS2DefaultTexturePalette@@6B@`

## MS2DepthMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d3448` · source `src/ms2/client/ms2/material/ms2materials.h:392` · status partial

RTTI `MS2DepthMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GenerateShaderDescArray` | - | `virtual ReturnCode`<br>`GenerateShaderDescArray(`<br>`NiMaterialDescriptor*`<br>`pkMaterialDescriptor,`<br>`RenderPassDescriptor*`<br>`pkRenderPasses, unsigned`<br>`int uiMaxCount, unsigned`<br>`int& uiCountAdded)` |
| 1 | own | `HandleViewProjectionFragment` | - | `virtual bool`<br>`HandleViewProjectionFragment(`<br>`Context& kContext, bool`<br>`bForceViewPos,`<br>`NiMaterialResource*`<br>`pkVertWorldPos,`<br>`NiMaterialResource*&`<br>`pkVertOutProjectedPos,`<br>`NiMaterialResource*` |
| 2 | own | `HandleFinalVertexOutputs` | - | `virtual bool`<br>`HandleFinalVertexOutputs(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal, NiMateria` |
| 3 | own | `HandlePixelInputs` | - | `virtual bool`<br>`HandlePixelInputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixelDesc,`<br>`NiMaterialResource*&`<br>`pkPixelWorldPos,`<br>`NiMaterialResource*&`<br>`pkPixelWorldNorm, NiMate` |
| 4 | own | `HandleNormalMap` | - | `virtual bool`<br>`HandleNormalMap(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkUVSet, NormalMapType`<br>`eType,`<br>`NiMaterialResource*&`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkWorldBinormal,`<br>`NiMateria` |
| 5 | own | `HandleEnvMap` | - | `virtual bool`<br>`HandleEnvMap(Context&`<br>`kContext,`<br>`NiStandardMaterial::`<br>`TexEffectType eTexEffect,`<br>`NiMaterialResource*`<br>`pkUVResource,`<br>`NiMaterialResource*&`<br>`pkDiffuseAccum,`<br>`NiMaterialResource` |
| 6 | own | `HandleMS2FinalPixelOutputs` | - | `virtual bool`<br>`HandleMS2FinalPixelOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector, NiMater` |
| 7 | own | `AttachDepthNode` | - | `virtual NiMaterialNodePtr`<br>`AttachDepthNode(const`<br>`NiFixedString&`<br>`kNodeName, Context&`<br>`kContext,`<br>`NiMaterialResource*`<br>`pkOpacity,`<br>`NiMaterialResource*`<br>`pkInput)` |

Vftable symbol(s): `??_7MS2DepthMaterial@@6B@`

## MS2DirectionalShadowWriteMaterial

**class** · size unknown · bases `NiDirectionalShadowWriteMaterial` (source) · vftable `0x1431d1200` · source `src/ms2/client/ms2/material/ms2materials.h:190` · status partial

RTTI `MS2DirectionalShadowWriteMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `HandlePositionFragment` | - | `virtual bool`<br>`HandlePositionFragment(`<br>`Context& kContext,`<br>`TransformType eTransType,`<br>`NiMaterialResource*&`<br>`pkVertWorldPos,`<br>`NiMaterialResource*&`<br>`pkWorldMatrix)` |

Vftable symbol(s): `??_7MS2DirectionalShadowWriteMaterial@@6B@`

## MS2DragSlot

**class** · size 0x90 (pin) · bases `DragSlot` (source) · vftable `0x142dcc930` (base subobject) · source `src/ms2/client/ms2/ms2dragslot.h:20` · status full

RTTI `MS2DragSlot` · TD `0x143a6a850` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `bool` | `m_bEnabled` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2DragSlot` | `0x140a7bb90` | `virtual ~MS2DragSlot()` |
| 16 | own | `vfunc_16` | `0x140a7bbd0` | `virtual int vfunc_16()` |
| 19 | own | `vfunc_19` | `0x140a7bcc0` | `virtual int vfunc_19()` |
| 25 | own | `vfunc_25` | `0x140a7bd20` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142dcc930` · subobject +0x0 · 26 slots

COL `0x14325ad68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a7bda0` | `MS2DragSlot::~MS2DragSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a7be00` | `MS2DragSlot::GetClassDesc` | - |
| 3 | `0x140a7be10` | `MS2DragSlot::TypeCast` | - |
| 4 | `0x140a7be60` | `MS2DragSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x1422cc530` | `DragSlot::vfunc_14` | - |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x1422cc5f0` | `DragSlot::vfunc_18` | - |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140a7bd20` | `MS2DragSlot::vfunc_25` | yes |

### Vftable `0x142dcca08` · subobject +0x78 · 1 slots

COL `0x14325ad90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422cc690` | `DragSlot::vfunc_0` | - |

Vftable symbol(s): `??_7MS2DragSlot@@6BBindData@NotifyContext@@@`, `??_7MS2DragSlot@@6BITooltip@@@`

## MS2DumpExceptionInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/minidump.cpp:55` · status partial

flags: unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `DWORD` | `nThreadId` |  |
| +0x04 | `void*` | `pExceptionPointers` | PEXCEPTION_POINTERS |
| +0x0c | `BOOL` | `bClientPointers` |  |

## MS2DumpUserStream

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/minidump.cpp:61` · status partial

flags: unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `DWORD` | `nType` | MiniDumpSystemInfoStream (7) /<br>MiniDumpWriteFullMemoryStream (0xb) |
| +0x04 | `DWORD` | `nBufferSize` |  |
| +0x08 | `void*` | `pBuffer` |  |

## MS2DumpUserStreamInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/minidump.cpp:67` · status partial

flags: unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `DWORD` | `nNumberOfStreams` |  |
| +0x04 | `MS2DumpUserStream*` | `pStreams` |  |

## MS2EntityLoaderService

**class** · size 0xd0 (pin) · bases `egf::EntityLoaderService` (source) · vftable `0x142f1f858` · source `src/ms2/client/ms2/ms2entityloaderservice.h:8` · status partial

RTTI `MS2EntityLoaderService` · TD `0x143a8c2b8` · 1 RTTI vftables, 17 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egf::`<br>`EntityLoaderService` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `efd::`<br>`IMessageHelperSystemService` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc8 | `bool` | `m_bLoading` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2EntityLoaderService` | `0x1414b3f20` | `virtual`<br>`~MS2EntityLoaderService(`<br>`)` |
| 1 | own | `OnTick` | `0x1414b41a0` | `virtual efd::`<br>`AsyncResult OnTick()` |

### Vftable `0x142f1f858` · subobject +0x0 · 17 slots

COL `0x14329dcf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414b45c0` | `egf::EntityLoaderService::DeleteThis` | - |
| 1 | `0x1414b4660` | `egf::EntityLoaderService::IncRefCount` | - |
| 2 | `0x1414b4580` | `egf::EntityLoaderService::DecRefCount` | - |
| 3 | `0x1414b4640` | `egf::EntityLoaderService::GetRefCount` | - |
| 4 | `0x1414b46d0` | `egf::EntityLoaderService::TypeCast` | - |
| 5 | `0x1414b4680` | `egf::EntityLoaderService::TypeCast` | - |
| 6 | `0x1414b4610` | `egf::EntityLoaderService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1414b4520` | `MS2EntityLoaderService::`<br>`~MS2EntityLoaderService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x142163c70` | `egf::EntityLoaderService::OnPreInit` | - |
| 12 | `0x142163a00` | `egf::EntityLoaderService::OnInit` | - |
| 13 | `0x1414b41a0` | `MS2EntityLoaderService::OnTick` | yes |
| 14 | `0x142163cd0` | `egf::EntityLoaderService::OnShutdown` | - |
| 15 | `0x142162250` | `egf::EntityLoaderService::GetDisplayName` | - |
| 16 | `0x142164fd0` | `egf::EntityLoaderService::ReloadWorld` | - |

Vftable symbol(s): `??_7MS2EntityLoaderService@@6B@`

## MS2EntityManagerService

**class** · size 0x1b0 (pin) · bases `egf::EntityManager` (source) · vftable `0x142f1ff60` · source `src/ms2/client/ms2/ms2entitymanagerservice.h:5` · status partial

RTTI `MS2EntityManagerService` · TD `0x143a8c350` · 1 RTTI vftables, 28 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egf::EntityManager` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2EntityManagerService` | - | `virtual`<br>`~MS2EntityManagerService(`<br>`)` |
| 1 | own | `SendEntityUpdateNotification` | - | `virtual void`<br>`SendEntityUpdateNotification(`<br>`egf::Entity*)` |

### Vftable `0x142f1ff60` · subobject +0x0 · 28 slots

COL `0x14329de68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414b90a0` | `egf::EntityManager::DeleteThis` | - |
| 1 | `0x1414b9170` | `egf::EntityManager::IncRefCount` | - |
| 2 | `0x1414b9030` | `egf::EntityManager::DecRefCount` | - |
| 3 | `0x1414b9150` | `egf::EntityManager::GetRefCount` | - |
| 4 | `0x1414b9380` | `egf::EntityManager::TypeCast` | - |
| 5 | `0x1414b9330` | `egf::EntityManager::TypeCast` | - |
| 6 | `0x1414b9140` | `egf::EntityManager::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1414b8f30` | `MS2EntityManagerService::`<br>`~MS2EntityManagerService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1421588c0` | `egf::EntityManager::OnPreInit` | - |
| 12 | `0x142158700` | `egf::EntityManager::OnInit` | - |
| 13 | `0x142159360` | `egf::EntityManager::OnTick` | - |
| 14 | `0x1421590c0` | `egf::EntityManager::OnShutdown` | - |
| 15 | `0x142156c00` | `egf::EntityManager::GetDisplayName` | - |
| 16 | `0x1421557f0` | `egf::EntityManager::AddEntity` | - |
| 17 | `0x142159790` | `egf::EntityManager::RemoveEntity` | - |
| 18 | `0x1421567d0` | `egf::EntityManager::DestroyEntity` | - |
| 19 | `0x142156830` | `egf::EntityManager::DestroyEntity` | - |
| 20 | `0x142158490` | `egf::EntityManager::OnEntityBeginLifecycle` | - |
| 21 | `0x1421584a0` | `egf::EntityManager::OnEntityEndLifecycle` | - |
| 22 | `0x142159f90` | `egf::EntityManager::`<br>`SendEntityCreationNotification` | - |
| 23 | `0x14215a040` | `egf::EntityManager::`<br>`SendEntityEnterWorldNotification` | - |
| 24 | `0x1414b5430` | `MS2EntityManagerService::`<br>`SendEntityUpdateNotification` | yes |
| 25 | `0x14215a0f0` | `egf::EntityManager::`<br>`SendEntityExitWorldNotification` | - |
| 26 | `0x14215a1a0` | `egf::EntityManager::`<br>`SendEntityRemovalNotification` | - |
| 27 | `0x142158130` | `egf::EntityManager::IsEntityPreloadRequested` | - |

Vftable symbol(s): `??_7MS2EntityManagerService@@6B@`

## MS2FlatModelManager

**class** · size 0x208 (pin) · bases `egf::FlatModelManager` (source) · vftable `0x142e32510` · source `src/ms2/client/ms2/ms2flatmodelmanager.h:9` · status partial

RTTI `MS2FlatModelManager` · TD `0x143a76f38` · 1 RTTI vftables, 21 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egf::FlatModelManager` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2FlatModelManager` | `0x140d865a0` | `virtual`<br>`~MS2FlatModelManager(`<br>`)` |
| 1 | own | `OnInit` | `0x140d865d0` | `virtual efd::`<br>`AsyncResult OnInit()` |

### Vftable `0x142e32510` · subobject +0x0 · 21 slots

COL `0x143271648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d87130` | `egf::FlatModelManager::DeleteThis` | - |
| 1 | `0x140d87430` | `egf::FlatModelManager::IncRefCount` | - |
| 2 | `0x140d870f0` | `egf::FlatModelManager::DecRefCount` | - |
| 3 | `0x140d87410` | `egf::FlatModelManager::GetRefCount` | - |
| 4 | `0x140d87670` | `egf::FlatModelManager::TypeCast` | - |
| 5 | `0x140d87620` | `egf::FlatModelManager::TypeCast` | - |
| 6 | `0x140d87260` | `egf::FlatModelManager::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140d87010` | `MS2FlatModelManager::~MS2FlatModelManager` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x14213b4a0` | `egf::FlatModelManager::OnPreInit` | - |
| 12 | `0x140d865d0` | `MS2FlatModelManager::OnInit` | yes |
| 13 | `0x14213b880` | `egf::FlatModelManager::OnTick` | - |
| 14 | `0x14213b770` | `egf::FlatModelManager::OnShutdown` | - |
| 15 | `0x140d87270` | `egf::FlatModelManager::GetDisplayName` | - |
| 16 | `0x14213b940` | `egf::FlatModelManager::ParseModelFile` | - |
| 17 | `0x14213b890` | `egf::FlatModelManager::ParseModel` | - |
| 18 | `0x14213b150` | `egf::FlatModelManager::LoadModelFile` | - |
| 19 | `0x14213b0b0` | `egf::FlatModelManager::LoadModel` | - |
| 20 | `0x142138cf0` | `egf::FlatModelManager::FindOrLoadModel` | - |

Vftable symbol(s): `??_7MS2FlatModelManager@@6B@`

## MS2ForceColorMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d54e8` · source `src/ms2/client/ms2/material/ms2materials.h:554` · status partial

RTTI `MS2ForceColorMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `HandleMS2FinalPixelOutputs` | - | `virtual bool`<br>`HandleMS2FinalPixelOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector, NiMater` |

Vftable symbol(s): `??_7MS2ForceColorMaterial@@6B@`

## MS2FragmentShader

**class** · size 0xd8 (pin) · bases `NiDX9FragmentShader` (source) · vftable `0x142e326f8` · source `src/ms2/client/ms2/ms2fragmentshader.h:10` · status partial

RTTI `MS2FragmentShader` · TD `0x143a77010` · 1 RTTI vftables, 39 slots · flags: no-fields, rtti-vftables

> // ms2fragmentshader.h - MS2FragmentShader (RTTI .?AVMS2FragmentShader@@): the game's NiDX9FragmentShader subclass (0xd8

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiDX9FragmentShader` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiD3DShader` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiD3DShaderInterface` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiShader` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2FragmentShader` | `0x140d878f0` | `virtual`<br>`~MS2FragmentShader()` |
| 6 | own | `PreProcessPipeline` | `0x140d88560` | `virtual unsigned int`<br>`PreProcessPipeline(`<br>`const`<br>`NiRenderCallContext&`<br>`kRCC)` |
| 7 | own | `UpdatePipeline` | `0x140d88660` | `virtual unsigned int`<br>`UpdatePipeline(const`<br>`NiRenderCallContext&`<br>`kRCC)` |
| 8 | own | `FirstPass` | `0x140d88180` | `virtual unsigned int`<br>`FirstPass()` |
| 9 | own | `SetupRenderingPass` | `0x140d882d0` | `virtual unsigned int`<br>`SetupRenderingPass(`<br>`const`<br>`NiRenderCallContext&`<br>`kRCC)` |
| 10 | own | `SetupTransformations` | `0x140d88330` | `virtual unsigned int`<br>`SetupTransformations(`<br>`const`<br>`NiRenderCallContext&`<br>`kRCC)` |
| 11 | own | `SetupShaderPrograms` | `0x140d88390` | `virtual unsigned int`<br>`SetupShaderPrograms(`<br>`const`<br>`NiRenderCallContext&`<br>`kRCC)` |
| 15 | own | `NextPass` | `0x140d881e0` | `virtual unsigned int`<br>`NextPass()` |
| 27 | own | `Do_RenderMeshes` | `0x140d87920` | `virtual void`<br>`Do_RenderMeshes(`<br>`NiVisibleArray*`<br>`pkVisibleArray)` |
| 38 | own | `PrepareTextureStage` | `0x140d88750` | `virtual void`<br>`PrepareTextureStage(`<br>`NiD3DTextureStage*`<br>`pkStage, const`<br>`NiRenderCallContext&`<br>`kRCC)` |

### Vftable `0x142e326f8` · subobject +0x0 · 39 slots

COL `0x143271880` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d89390` | `MS2FragmentShader::~MS2FragmentShader` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140d89b30` | `MS2FragmentShader::GetRTTI` | - |
| 3 | `0x140d8a170` | `NiD3DShader::IsInitialized` | - |
| 4 | `0x1427e08b0` | `NiD3DShader::Initialize` | - |
| 5 | `0x1427e1bd0` | `NiD3DShader::SetupGeometry` | - |
| 6 | `0x140d88560` | `MS2FragmentShader::PreProcessPipeline` | yes |
| 7 | `0x140d88660` | `MS2FragmentShader::UpdatePipeline` | yes |
| 8 | `0x140d88180` | `MS2FragmentShader::FirstPass` | yes |
| 9 | `0x140d882d0` | `MS2FragmentShader::SetupRenderingPass` | yes |
| 10 | `0x140d88330` | `MS2FragmentShader::SetupTransformations` | yes |
| 11 | `0x140d88390` | `MS2FragmentShader::SetupShaderPrograms` | yes |
| 12 | `0x1427e18a0` | `NiD3DShader::PreRenderSubmesh` | - |
| 13 | `0x1427e1750` | `NiD3DShader::PostRenderSubmesh` | - |
| 14 | `0x141d4d4c0` | `NiShader::PostRender` | - |
| 15 | `0x140d881e0` | `MS2FragmentShader::NextPass` | yes |
| 16 | `0x1427e1730` | `NiD3DShader::PostProcessPipeline` | - |
| 17 | `0x1427e2d50` | `NiDX9FragmentShader::`<br>`IsGenericallyConfigurable` | - |
| 18 | `0x1427e2640` | `NiDX9FragmentShader::AppendRenderPass` | - |
| 19 | `0x1427e31b0` | `NiDX9FragmentShader::SetAlphaOverride` | - |
| 20 | `0x140d8a500` | `NiD3DShader::SetUsesNiRenderState` | - |
| 21 | `0x1427e32f0` | `NiDX9FragmentShader::SetGPUProgram` | - |
| 22 | `0x1427e2af0` | `NiDX9FragmentShader::CreateShaderConstantMap` | - |
| 23 | `0x1427e2770` | `NiDX9FragmentShader::AppendTextureSampler` | - |
| 24 | `0x1427e2d20` | `NiDX9FragmentShader::GetShaderInstanceDesc` | - |
| 25 | `0x1427db700` | `NiD3DShaderInterface::`<br>`ReferenceVertexDeclarationCache` | - |
| 26 | `0x1427db710` | `NiD3DShaderInterface::`<br>`ReleaseVertexDeclarationCache` | - |
| 27 | `0x140d87920` | `MS2FragmentShader::Do_RenderMeshes` | yes |
| 28 | `0x1427db5d0` | `NiD3DShaderInterface::HandleLostDevice` | - |
| 29 | `0x1427db5e0` | `NiD3DShaderInterface::HandleResetDevice` | - |
| 30 | `0x1427e2c30` | `NiDX9FragmentShader::DestroyRendererData` | - |
| 31 | `0x1427e31a0` | `NiDX9FragmentShader::RecreateRendererData` | - |
| 32 | `0x1427e0830` | `NiD3DShader::GetVSPresentAllPasses` | - |
| 33 | `0x1427e0870` | `NiD3DShader::GetVSPresentAnyPass` | - |
| 34 | `0x1427e07b0` | `NiD3DShader::GetPSPresentAllPasses` | - |
| 35 | `0x1427e07f0` | `NiD3DShader::GetPSPresentAnyPass` | - |
| 36 | `0x1427e1ae0` | `NiD3DShader::ResetPasses` | - |
| 37 | `0x1427e2d30` | `NiDX9FragmentShader::Initialize` | - |
| 38 | `0x140d88750` | `MS2FragmentShader::PrepareTextureStage` | yes |

Vftable symbol(s): `??_7MS2FragmentShader@@6B@`

## MS2FragmentShaderHookAccess

**struct** · size unknown · bases `MS2FragmentShader` (source) · vftable unknown · source `src/ms2/client/ms2/ms2fragmentshader.cpp:57` · status partial

flags: unit-local-view, size-unknown

## MS2GlassMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d44c8` · source `src/ms2/client/ms2/material/ms2materials.h:486` · status partial

RTTI `MS2GlassMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `HandleMS2FinalPixelOutputs` | - | `virtual bool`<br>`HandleMS2FinalPixelOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector, NiMater` |
| 1 | own | `HandleDiffuseOnlyAlpha` | - | `virtual bool`<br>`HandleDiffuseOnlyAlpha(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkDiffuseAccum,`<br>`NiMaterialResource*`<br>`pkSpecularAccum, NiMater` |

Vftable symbol(s): `??_7MS2GlassMaterial@@6B@`

## MS2GlowMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d4cf0` · source `src/ms2/client/ms2/material/ms2materials.h:520` · status partial

RTTI `MS2GlowMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GeneratePixelShadeTree` | - | `virtual bool`<br>`GeneratePixelShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 1 | own | `GenerateShaderDescArray` | - | `virtual ReturnCode`<br>`GenerateShaderDescArray(`<br>`NiMaterialDescriptor*`<br>`pkMaterialDescriptor,`<br>`RenderPassDescriptor*`<br>`pkRenderPasses, unsigned`<br>`int uiMaxCount, unsigned`<br>`int& uiCountAdded)` |

Vftable symbol(s): `??_7MS2GlowMaterial@@6B@`

## MS2InputService

**class** · size 0x150 (pin) · bases `ecrInput::InputService`, `TSingleton<MS2InputService>` (source) · vftable `0x142e32c70` (base subobject) · source `src/ms2/client/ms2/ms2inputservice.h:35` · status partial

RTTI `MS2InputService` · TD `0x143a77100` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecrInput::`<br>`InputService` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `TSingleton<class`<br>`MS2InputService>` | 232 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xf0 | `NiPointer<`<br>`NiInputKeyboard>` | `m_spKeyboard` |  |
| +0xf8 | `NiPointer<`<br>`NiInputMouse>` | `m_spMouse` |  |
| +0x100 | `NiPointer<`<br>`NiInputGamePad>` | `m_spGamePad` | the active gamepad |
| +0x108 | `NiPointer<`<br>`NiInputXInputGamePad>` | `m_spXInputPad` |  |
| +0x110 | `NiPointer<`<br>`NiInputDI8GamePad>` | `m_spDI8Pad` |  |
| +0x118 | `int` | `m_nPadEnabled` |  |
| +0x11c | `Unk_PadKind` | `m_nPadKind` | 0 none, 1 XInput, 2<br>DirectInput (dual) |
| +0x120 | `int` | `m_nRumbling` |  |
| +0x124 | `int` | `m_nCursorMode` |  |
| +0x128 | `int` | `m_nLeftDown` |  |
| +0x12c | `int` | `m_nRightDown` |  |
| +0x130 | `int` | `m_nHeldKey` |  |
| +0x138 | `double` | `m_dRumbleStart` |  |
| +0x140 | `double` | `m_dRumbleEnd` |  |
| +0x148 | `int` | `m_nRumbleActive` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2InputService` | `0x140d8a6c0` | `virtual ~MS2InputService(`<br>`)` |
| 1 | own | `OnInit` | `0x140d8a780` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 2 | own | `OnTick` | `0x140d8a880` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 3 | own | `OnShutdown` | `0x140d8aba0` | `virtual efd::AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142e32c70` · subobject +0x0 · 16 slots

COL `0x1432719a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d8ed10` | `ecrInput::InputService::DeleteThis` | - |
| 1 | `0x140d8f090` | `ecrInput::InputService::IncRefCount` | - |
| 2 | `0x140d8ecd0` | `ecrInput::InputService::DecRefCount` | - |
| 3 | `0x140d8f050` | `ecrInput::InputService::GetRefCount` | - |
| 4 | `0x140d8f440` | `ecrInput::InputService::TypeCast` | - |
| 5 | `0x140d8f3f0` | `ecrInput::InputService::TypeCast` | - |
| 6 | `0x140d8edf0` | `ecrInput::InputService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140d8ea90` | `MS2InputService::~MS2InputService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x14203c7a0` | `ecrInput::InputService::OnPreInit` | - |
| 12 | `0x140d8a780` | `MS2InputService::OnInit` | yes |
| 13 | `0x140d8a880` | `MS2InputService::OnTick` | yes |
| 14 | `0x140d8aba0` | `MS2InputService::OnShutdown` | yes |
| 15 | `0x14203b590` | `ecrInput::InputService::GetDisplayName` | - |

### Vftable `0x142e32cf8` · subobject +0xe8 · 1 slots

COL `0x143271b20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d8ea00` | `MS2InputService::~MS2InputService` | yes |

Vftable symbol(s): `??_7MS2InputService@@6BInputService@ecrInput@@@`, `??_7MS2InputService@@6B?$TSingleton@VMS2InputService@@@@@`

## MS2KFMCache

**class** · size 0xe8 (pin) · bases `egmAnimation::KFMCache` (source) · vftable `0x142f1efe8` (base subobject) · source `src/ms2/client/ms2/ms2kfmfactory.h:24` · status partial

RTTI `MS2KFMCache` · TD `0x143a8c1a8` · 2 RTTI vftables, 16 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egmAnimation::`<br>`KFMCache` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `efd::`<br>`AssetChangeHandler` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Init` | - | `virtual void Init(efd::MessageService*,`<br>`efd::AssetLocatorService*,efd::`<br>`AssetFactoryManager*)` |

### Vftable `0x142f1efe8` · subobject +0x0 · 14 slots

COL `0x14329d8c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414ac660` | `MS2KFMCache::DeleteThis` | - |
| 1 | `0x1414ac9c0` | `MS2KFMCache::IncRefCount` | - |
| 2 | `0x1414ac530` | `MS2KFMCache::DecRefCount` | - |
| 3 | `0x1414ac8f0` | `MS2KFMCache::GetRefCount` | - |
| 4 | `0x1414ad6b0` | `MS2KFMCache::TypeCast` | - |
| 5 | `0x1414ad660` | `MS2KFMCache::TypeCast` | - |
| 6 | `0x1414ac870` | `MS2KFMCache::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1414ac390` | `MS2KFMCache::~MS2KFMCache` | - |
| 9 | `0x140d8f690` | `MS2KFMCache::Init` | yes |
| 10 | `0x14226e520` | `egmAnimation::KFMCache::CacheKFM` | - |
| 11 | `0x142272020` | `egmAnimation::KFMCache::UnCacheKFM` | - |
| 12 | `0x142270ac0` | `egmAnimation::KFMCache::ReloadKFM` | - |
| 13 | `0x142270e90` | `egmAnimation::KFMCache::ReplaceKFM` | - |

### Vftable `0x142f1f060` · subobject +0x8 · 2 slots

COL `0x14329d9e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414ac244` | `MS2KFMCache::~MS2KFMCache` | - |
| 1 | `0x14226ee40` | `egmAnimation::KFMCache::HandleAssetChange` | - |

Vftable symbol(s): `??_7MS2KFMCache@@6BIBase@efd@@@`, `??_7MS2KFMCache@@6BAssetChangeHandler@efd@@@`

## MS2KFMFactory

**class** · size 0x78 (pin) · bases `egmAnimation::KFMFactory` (source) · vftable `0x142e332a0` · source `src/ms2/client/ms2/ms2kfmfactory.h:5` · status partial

RTTI `MS2KFMFactory` · TD `0x143a77190` · 1 RTTI vftables, 13 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egmAnimation::`<br>`KFMFactory` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `efd::BaseAssetFactory` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `efd::IAssetFactory` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2KFMFactory` | - | `virtual ~MS2KFMFactory()` |
| 1 | own | `LoadAsset` | - | `virtual LoadStatus LoadAsset(`<br>`efd::AssetFactoryManager*,`<br>`const efd::AssetLoadRequest*,`<br>`efd::AssetLoadResponsePtr&)` |

### Vftable `0x142e332a0` · subobject +0x0 · 13 slots

COL `0x143271bf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d94240` | `MS2KFMFactory::DeleteThis` | - |
| 1 | `0x140d943b0` | `MS2KFMFactory::IncRefCount` | - |
| 2 | `0x140d941c0` | `MS2KFMFactory::DecRefCount` | - |
| 3 | `0x140d94340` | `MS2KFMFactory::GetRefCount` | - |
| 4 | `0x140d946e0` | `MS2KFMFactory::TypeCast` | - |
| 5 | `0x140d94690` | `MS2KFMFactory::TypeCast` | - |
| 6 | `0x140d942f0` | `MS2KFMFactory::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140d94100` | `MS2KFMFactory::~MS2KFMFactory` | yes |
| 9 | `0x140d8fbc0` | `MS2KFMFactory::LoadAsset` | yes |
| 10 | `0x142274320` | `egmAnimation::KFMFactory::GetThreadSafety` | - |
| 11 | `0x1420aeaa0` | `efd::IAssetFactory::HandleAssetLocate` | - |
| 12 | `0x142275040` | `egmAnimation::KFMFactory::Shutdown` | - |

Vftable symbol(s): `??_7MS2KFMFactory@@6B@`

*Nested types:* `ResponseData`

## MS2LightService

**class** · size 0x188 (pin) · bases `ecr::LightService`, `egf::IPropertyCallback`, `IWorldServiceCallback`, `TSingleton<MS2LightService>` (source) · vftable `0x142f213b0` (base subobject) · source `src/ms2/client/ms2/ms2lightservice.h:34` · status partial

RTTI `MS2LightService` · TD `0x143a8c490` · 5 RTTI vftables, 47 slots · flags: assumed-names, vtable-base-only, rtti-vftables

> // ms2lightservice.h - MS2LightService (RTTI .?AVMS2LightService@@): the game's subclass of the engine's ecr::LightService.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::LightService` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 66 | - |
| 5 | `ecr::`<br>`IRenderServiceDelegate` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `egf::`<br>`IPropertyCallback` | 328 | -1 | 0 | 1 | 64 | yes |
| 7 | `efd::MemObject` | 336 | -1 | 0 | 0 | 66 | - |
| 8 | `IWorldServiceCallback` | 336 | -1 | 0 | 0 | 64 | yes |
| 9 | `TSingleton<class`<br>`MS2LightService>` | 344 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x160 | `std::map<egf::`<br>`EntityID, bool>` | `m_lightShadow` | light entity -> its own<br>"shadow" value<br>(std::allocator: exe<br>max_size = SIZE_MAX /<br>0x30) |
| +0x170 | `efd::map<egf::`<br>`EntityPtr, float>` | `m_lightIntensity` | light entity -> its base<br>intensity |
| +0x180 | `bool` | `m_bSortedRelight` | relight everything along<br>the default axis |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1414c00f0` | `virtual void vfunc_0(int`<br>`nMap)` |
| 1 | own | `vfunc_1` | `0x1414c0400` | `virtual void vfunc_1(int`<br>`nMap)` |
| 2 | own | `~MS2LightService` | `0x1414bfd40` | `virtual ~MS2LightService(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1414c0120` | `virtual void vfunc_3(int`<br>`nMap)` |
| 4 | own | `OnPreInit` | `0x1414bfe10` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pDependencyRegistrar)` |
| 5 | own | `vfunc_5` | `0x1414c0440` | `virtual void vfunc_5(int`<br>`nMap)` |
| 6 | own | `OnInit` | `0x1414bfe80` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 7 | own | `OnTick` | `0x1414bfee0` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 8 | own | `OnPropertyUpdate` | `0x1414c0000` | `virtual void`<br>`OnPropertyUpdate(const`<br>`efd::ClassID& callerID,`<br>`egf::Entity* pEntity,`<br>`const egf::PropertyID&`<br>`propertyID, const egf::`<br>`IProperty* pProperty,`<br>`const efd::UInt32 tags)` |

### Vftable `0x142f213b0` · subobject +0x0 · 26 slots

COL `0x14329e250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414c90e0` | `ecr::LightService::DeleteThis` | - |
| 1 | `0x1414c9820` | `ecr::LightService::IncRefCount` | - |
| 2 | `0x1414c90a0` | `ecr::LightService::DecRefCount` | - |
| 3 | `0x1414c93a0` | `ecr::LightService::GetRefCount` | - |
| 4 | `0x1414c9c60` | `ecr::LightService::TypeCast` | - |
| 5 | `0x1414c9c10` | `ecr::LightService::TypeCast` | - |
| 6 | `0x1414c9240` | `ecr::LightService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1414c9040` | `MS2LightService::~MS2LightService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1414bfe10` | `MS2LightService::OnPreInit` | yes |
| 12 | `0x1414bfe80` | `MS2LightService::OnInit` | yes |
| 13 | `0x1414bfee0` | `MS2LightService::OnTick` | yes |
| 14 | `0x142029220` | `ecr::LightService::OnShutdown` | - |
| 15 | `0x1420279d0` | `ecr::LightService::GetDisplayName` | - |
| 16 | `0x142029670` | `ecr::LightService::RelightScene` | - |
| 17 | `0x1414c9bc0` | `ecr::LightService::SetUsePrecomputedLighting` | - |
| 18 | `0x1414c93c0` | `ecr::LightService::GetUsePrecomputedLighting` | - |
| 19 | `0x142027870` | `ecr::LightService::EntityChanged` | - |
| 20 | `0x142027090` | `ecr::LightService::CreateLight` | - |
| 21 | `0x14202aae0` | `ecr::LightService::UpdateLightProperties` | - |
| 22 | `0x14202b2b0` | `ecr::LightService::UpdateShadowCaster` | - |
| 23 | `0x14202a690` | `ecr::LightService::SubscribeToMessages` | - |
| 24 | `0x1420279e0` | `ecr::LightService::`<br>`GetLightPriorityForReceiver` | - |
| 25 | `0x1420288c0` | `ecr::LightService::LightEntityChanged` | - |

### Vftable `0x142f21488` · subobject +0x18 · 10 slots

COL `0x14329e470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414c8e10` | `MS2LightService::~MS2LightService` | yes |
| 1 | `0x1420294b0` | `ecr::LightService::OnSurfaceAdded` | - |
| 2 | `0x14200e3e0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRecreated` | - |
| 3 | `0x14200e3f0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRemoved` | - |
| 4 | `0x14200e3d0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfacePreDraw` | - |
| 5 | `0x14200e3c0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfacePostDraw` | - |
| 6 | `0x14200e3a0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceActiveChanged` | - |
| 7 | `0x14200e370` | `ecr::IRenderServiceDelegate::`<br>`OnRenderServiceShutdown` | - |
| 8 | `0x142028cf0` | `ecr::LightService::OnRenderedEntityAdded` | - |
| 9 | `0x142028f80` | `ecr::LightService::OnRenderedEntityRemoved` | - |

### Vftable `0x142f214e0` · subobject +0x148 · 2 slots

COL `0x14329e498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414c0000` | `MS2LightService::OnPropertyUpdate` | yes |
| 1 | `0x1414c8df8` | `MS2LightService::~MS2LightService` | yes |

### Vftable `0x142f214f8` · subobject +0x150 · 8 slots

COL `0x14329e4c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414c00f0` | `MS2LightService::vfunc_0` | yes |
| 1 | `0x1414c0400` | `MS2LightService::vfunc_1` | yes |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x1414c0120` | `MS2LightService::vfunc_3` | yes |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x1414c0440` | `MS2LightService::vfunc_5` | yes |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

### Vftable `0x142f21540` · subobject +0x158 · 1 slots

COL `0x14329e4e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414c8e04` | `MS2LightService::~MS2LightService` | yes |

Vftable symbol(s): `??_7MS2LightService@@6BISystemService@efd@@@`, `??_7MS2LightService@@6BIRenderServiceDelegate@ecr@@@`, `??_7MS2LightService@@6BIPropertyCallback@egf@@@`, `??_7MS2LightService@@6BIWorldServiceCallback@@@`, `??_7MS2LightService@@6B?$TSingleton@VMS2LightService@@@@@`

## MS2MaterialLibrary

**class** · size unknown · bases `NiMaterialLibrary` (source) · vftable `0x1431d0c38` · source `src/ms2/client/ms2/material/ms2materiallibrary.h:10` · status partial

RTTI `MS2MaterialLibrary` · flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `NiShaderDesc*` | `m_apkDescs[MATERIAL_COUNT]` |  |
| +0x108 | `NiTFixedStringMap<`<br>`NiMaterialPtr>` | `m_kMaterials` |  |
| static | `MS2MaterialLibrary*` | `ms_pkThis` |  |
| static | `unsigned int` | `ms_uiCurrentDesc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2MaterialLibrary` | - | `virtual ~MS2MaterialLibrary(`<br>`)` |
| 1 | own | `GetMaterial` | - | `virtual NiMaterial*`<br>`GetMaterial(const`<br>`NiFixedString& kName)` |
| 2 | own | `GetMaterialName` | - | `virtual const char*`<br>`GetMaterialName(unsigned`<br>`int ui)` |
| 3 | own | `GetMaterialCount` | - | `virtual unsigned int`<br>`GetMaterialCount() const` |
| 4 | own | `GetFirstMaterialDesc` | - | `virtual NiShaderDesc*`<br>`GetFirstMaterialDesc()` |
| 5 | own | `GetNextMaterialDesc` | - | `virtual NiShaderDesc*`<br>`GetNextMaterialDesc()` |

Vftable symbol(s): `??_7MS2MaterialLibrary@@6B@`

## MS2MaterialNodeLibrary

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/material/ms2materialnodelibrary.h:8` · status stub

flags: size-unknown, no-fields

## MS2MaterialSwapProcessor

**class** · size 0x108 (pin) · bases `MS2RenderListProcessor` (source) · vftable `0x142f21870` · source `src/ms2/client/ms2/ms2materialswapprocessor.h:40` · status partial

RTTI `MS2MaterialSwapProcessor` · TD `0x143a8c8b8` · 1 RTTI vftables, 6 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2RenderListProcessor` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `NiShaderSortProcessor` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `NiAlphaSortProcessor` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NiBackToFrontSortProcessor` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0xe8 | `std::vector<NiPointer<MaterialSwapper>`<br>`>` | `m_swappers` |  |
| +0x100 | `int` | `m_nUseMS2List` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetRTTI` | `0x1414d19a0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 1 | own | `PreRenderProcessList` | `0x1414cfc00` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142f21870` · subobject +0x0 · 6 slots

COL `0x14329e978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d1720` | `MS2MaterialSwapProcessor::`<br>`~MS2MaterialSwapProcessor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1414d19a0` | `MS2MaterialSwapProcessor::GetRTTI` | yes |
| 3 | `0x1414cfc00` | `MS2MaterialSwapProcessor::`<br>`PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d2b140` | `NiShaderSortProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2MaterialSwapProcessor@@6B@`

## MS2MeshCullingProcess

**class** · size 0xc8 (pin) · bases `NiCullingProcess` (source) · vftable `0x142e333f8` · source `src/ms2/client/ms2/ms2meshcullingprocess.h:6` · status partial

RTTI `MS2MeshCullingProcess` · TD `0x143a772e8` · 1 RTTI vftables, 9 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiCullingProcess` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0xc0 | `bool` | `m_ownsWorkflow` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2MeshCullingProcess` | `0x140d96100` | `virtual`<br>`~MS2MeshCullingProcess(`<br>`)` |
| 1 | own | `GetRTTI` | `0x140d966a0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 2 | own | `Process` | `0x140d963d0` | `virtual void Process(`<br>`const NiCamera*`<br>`pkCamera, NiAVObject*`<br>`pkScene,`<br>`NiVisibleArray*`<br>`pkVisibleSet)` |
| 3 | own | `Process` | `0x140d96410` | `virtual void Process(`<br>`const NiCamera*`<br>`pkCamera,`<br>`NiTPointerList<`<br>`NiAVObject*>*`<br>`pkSceneList,`<br>`NiVisibleArray*`<br>`pkVisibleSet)` |
| 4 | own | `PreProcess` | `0x140d96540` | `virtual void`<br>`PreProcess()` |
| 5 | own | `PostProcess` | `0x140d96550` | `virtual void`<br>`PostProcess()` |

### Vftable `0x142e333f8` · subobject +0x0 · 9 slots

COL `0x143271f28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d965c0` | `MS2MeshCullingProcess::~MS2MeshCullingProcess` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140d966a0` | `MS2MeshCullingProcess::GetRTTI` | yes |
| 3 | `0x141d53f30` | `NiCullingProcess::Process` | - |
| 4 | `0x140d96410` | `MS2MeshCullingProcess::Process` | yes |
| 5 | `0x140d963d0` | `MS2MeshCullingProcess::Process` | yes |
| 6 | `0x140d96540` | `MS2MeshCullingProcess::PreProcess` | yes |
| 7 | `0x140d96550` | `MS2MeshCullingProcess::PostProcess` | yes |
| 8 | `0x140d96620` | `NiCullingProcess::AppendVirtual` | - |

Vftable symbol(s): `??_7MS2MeshCullingProcess@@6B@`

## MS2MessageService

**class** · size 0x198 (pin) · bases `efd::MessageService` (source) · vftable `0x142e33748` (base subobject) · source `src/ms2/client/ms2/ms2messageservice.h:9` · status partial

RTTI `MS2MessageService` · TD `0x143a773c0` · 3 RTTI vftables, 43 slots · flags: vtable-base-only, no-fields, rtti-vftables

> // ms2messageservice.h - MS2MessageService (RTTI .?AVMS2MessageService@@): the game's subclass of efd::MessageService (size 0x198,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MessageService` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 66 | - |
| 5 | `efd::INetCallback` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `efd::GenericFactory<`<br>`class efd::`<br>`SmartPointer<class`<br>`efd::IMessage>,`<br>`unsigned int>` | 32 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 40 | -1 | 0 | 0 | 66 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2MessageService` | `0x140d96710` | `virtual`<br>`~MS2MessageService()` |

### Vftable `0x142e33748` · subobject +0x0 · 37 slots

COL `0x1432720c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d993c0` | `efd::MessageService::DeleteThis` | - |
| 1 | `0x140d99440` | `efd::MessageService::IncRefCount` | - |
| 2 | `0x140d99380` | `efd::MessageService::DecRefCount` | - |
| 3 | `0x140d99420` | `efd::MessageService::GetRefCount` | - |
| 4 | `0x140d994f0` | `efd::MessageService::TypeCast` | - |
| 5 | `0x140d994a0` | `efd::MessageService::TypeCast` | - |
| 6 | `0x140d99410` | `efd::MessageService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140d991f0` | `MS2MessageService::~MS2MessageService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1420aa220` | `efd::MessageService::OnPreInit` | - |
| 12 | `0x1420aa120` | `efd::MessageService::OnInit` | - |
| 13 | `0x1420aa3a0` | `efd::MessageService::OnTick` | - |
| 14 | `0x1420aa240` | `efd::MessageService::OnShutdown` | - |
| 15 | `0x1420a8ad0` | `efd::MessageService::GetDisplayName` | - |
| 16 | `0x1420aaf00` | `efd::MessageService::Send` | - |
| 17 | `0x1420aafe0` | `efd::MessageService::SendImmediate` | - |
| 18 | `0x1420aba90` | `efd::MessageService::SendLocal` | - |
| 19 | `0x1420abd90` | `efd::MessageService::SendLocalDelayed` | - |
| 20 | `0x1420a8910` | `efd::MessageService::BeginCategoryProduction` | - |
| 21 | `0x1420a8ab0` | `efd::MessageService::EndCategoryProduction` | - |
| 22 | `0x1420ac0c0` | `efd::MessageService::SendRemote` | - |
| 23 | `0x1420ac230` | `efd::MessageService::SendRemote` | - |
| 24 | `0x1420aa800` | `efd::MessageService::ProducerSend` | - |
| 25 | `0x1420aa8e0` | `efd::MessageService::ProducerSendRemote` | - |
| 26 | `0x1420a8c80` | `efd::MessageService::GetNetID` | - |
| 27 | `0x1420a8f60` | `efd::MessageService::GetVirtualProcessID` | - |
| 28 | `0x1420ac690` | `efd::MessageService::Subscribe` | - |
| 29 | `0x1420acb40` | `efd::MessageService::Unsubscribe` | - |
| 30 | `0x1420ac420` | `efd::MessageService::SetOfflineMode` | - |
| 31 | `0x1420ac440` | `efd::MessageService::SetSendRemote` | - |
| 32 | `0x1420a8ca0` | `efd::MessageService::GetSendRemote` | - |
| 33 | `0x1420ac3a0` | `efd::MessageService::SetNetService` | - |
| 34 | `0x1420ac950` | `efd::MessageService::SubscribeUnsubscribe` | - |
| 35 | `0x1420aa070` | `efd::MessageService::NetSubscribeUnsubscribe` | - |
| 36 | `0x1420aa3e0` | `efd::MessageService::ProcessMessages` | - |

### Vftable `0x142e33878` · subobject +0x18 · 2 slots

COL `0x143272290` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d99178` | `MS2MessageService::~MS2MessageService` | yes |
| 1 | `0x1420a8f70` | `efd::MessageService::HandleNetMessage` | - |

### Vftable `0x142e33890` · subobject +0x20 · 4 slots

COL `0x1432722b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d99184` | `MS2MessageService::~MS2MessageService` | yes |
| 1 | `0x140d99290` | `GenericFactory::CreateObject` | - |
| 2 | `0x140d99460` | `GenericFactory::RegisterFactoryMethod` | - |
| 3 | `0x140d99540` | `GenericFactory::UnregisterFactoryMethod` | - |

Vftable symbol(s): `??_7MS2MessageService@@6BISystemService@efd@@@`, `??_7MS2MessageService@@6BINetCallback@efd@@@`, `??_7MS2MessageService@@6B?$GenericFactory@V?$SmartPointer@VIMessage@efd@@@efd@@I@efd@@@`

## MS2MotionBlurMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d2aa0` · source `src/ms2/client/ms2/material/ms2materials.h:340` · status partial

RTTI `MS2MotionBlurMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `HandlePositionFragment` | - | `virtual bool`<br>`HandlePositionFragment(`<br>`Context& kContext,`<br>`TransformType eTransType,`<br>`NiMaterialResource*&`<br>`pkVertWorldPos,`<br>`NiMaterialResource*&`<br>`pkWorldMatrix)` |
| 1 | own | `HandleFinalVertexOutputs` | - | `virtual bool`<br>`HandleFinalVertexOutputs(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal, NiMateria` |
| 2 | own | `HandleVertexLightingAndMaterials` | - | `virtual bool`<br>`HandleVertexLightingAndMaterials(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertexDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal,` |
| 3 | own | `HandleMS2FinalPixelOutputs` | - | `virtual bool`<br>`HandleMS2FinalPixelOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector, NiMater` |

Vftable symbol(s): `??_7MS2MotionBlurMaterial@@6B@`

## MS2NiInputSystemAccess

**struct** · size unknown · bases `NiInputSystem` (source) · vftable unknown · source `src/ms2/client/ms2/ms2inputservice.cpp:93` · status partial

flags: unit-local-view, size-unknown

## MS2OuterGlowCharacterMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d2fa8` · source `src/ms2/client/ms2/material/ms2materials.h:363` · status partial

RTTI `MS2OuterGlowCharacterMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GeneratePixelShadeTree` | - | `virtual bool`<br>`GeneratePixelShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 1 | own | `GenerateShaderDescArray` | - | `virtual ReturnCode`<br>`GenerateShaderDescArray(`<br>`NiMaterialDescriptor*`<br>`pkMaterialDescriptor,`<br>`RenderPassDescriptor*`<br>`pkRenderPasses, unsigned`<br>`int uiMaxCount, unsigned`<br>`int& uiCountAdded)` |
| 2 | own | `HandlePositionFragment` | - | `virtual bool`<br>`HandlePositionFragment(`<br>`Context& kContext,`<br>`TransformType eTransType,`<br>`NiMaterialResource*&`<br>`pkVertWorldPos,`<br>`NiMaterialResource*&`<br>`pkWorldMatrix)` |
| 3 | own | `SetupTransformPipeline` | - | `virtual bool`<br>`SetupTransformPipeline(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkOutProjPos,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertexDesc, bool`<br>`bForceWorldView, bool`<br>`bForceViewPos,` |
| 4 | own | `HandleMS2FinalPixelOutputs` | - | `virtual bool`<br>`HandleMS2FinalPixelOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector, NiMater` |
| 5 | own | `HandleOuterViewProjection` | - | `virtual bool`<br>`HandleOuterViewProjection(`<br>`Context& kContext, bool`<br>`bForceViewPos,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*&`<br>`pkProjectedPos` |

Vftable symbol(s): `??_7MS2OuterGlowCharacterMaterial@@6B@`

## MS2OuterGlowMaterialSwapProcessor

**class** · size 0xf0 (scan) · bases `MS2RenderListProcessor` (source) · vftable `0x142db5b10` · source `src/ms2/client/ms2/ms2outerglowmaterialswapprocessor.h:10` · status partial

RTTI `MS2OuterGlowMaterialSwapProcessor` · TD `0x143a69370` · 1 RTTI vftables, 6 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2RenderListProcessor` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `NiShaderSortProcessor` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `NiAlphaSortProcessor` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NiBackToFrontSortProcessor` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0xe8 | `NiMaterialPtr` | `m_spGlowMaterial` | the material the glowing objects<br>are drawn with |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetRTTI` | `0x1409a8c70` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 1 | own | `PreRenderProcessList` | `0x1414d2460` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142db5b10` · subobject +0x0 · 6 slots

COL `0x143255d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409a86b0` | `MS2OuterGlowMaterialSwapProcessor::`<br>`~MS2OuterGlowMaterialSwapProcessor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1409a8c70` | `MS2OuterGlowMaterialSwapProcessor::GetRTTI` | yes |
| 3 | `0x1414d2460` | `MS2OuterGlowMaterialSwapProcessor::`<br>`PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d2b140` | `NiShaderSortProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2OuterGlowMaterialSwapProcessor@@6B@`

## MS2OutlinePreProcessor

**class** · size 0xc0 (pin) · bases `NiShaderSortProcessor` (source) · vftable `0x142f21b60` · source `src/ms2/client/ms2/ms2outlinepreprocessor.h:10` · status partial

RTTI `MS2OutlinePreProcessor` · TD `0x143a8c8e8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiShaderSortProcessor` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiAlphaSortProcessor` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiBackToFrontSortProcessor` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `efd::SmartPointer<`<br>`NiMaterial>` | `m_spOutlineMaterial` |  |
| +0xb8 | `int` | `m_nOutlined` | count of objects in<br>the last re-sorted<br>list |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `PreRenderProcessList` | `0x1414d3360` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142f21b60` · subobject +0x0 · 6 slots

COL `0x14329ea58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d3cf0` | `MS2OutlinePreProcessor::`<br>`~MS2OutlinePreProcessor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1414d4100` | `MS2OutlinePreProcessor::GetRTTI` | - |
| 3 | `0x1414d3360` | `MS2OutlinePreProcessor::PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d2b140` | `NiShaderSortProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2OutlinePreProcessor@@6B@`

## MS2OverdrawProcessor

**class** · size 0x100 (pin) · bases `MS2RenderListProcessor` (source) · vftable `0x142f21db8` · source `src/ms2/client/ms2/ms2overdrawprocessor.h:11` · status partial

RTTI `MS2OverdrawProcessor` · TD `0x143a8c918` · 1 RTTI vftables, 6 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2RenderListProcessor` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `NiShaderSortProcessor` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `NiAlphaSortProcessor` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NiBackToFrontSortProcessor` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0xe8 | `NiMaterialPtr` | `m_spOverdrawMaterial` |  |
| +0xf0 | `NiZBufferPropertyPtr` | `m_spZBuffer` |  |
| +0xf8 | `NiAlphaPropertyPtr` | `m_spAlpha` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetRTTI` | `0x1414d6400` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 1 | own | `PreRenderProcessList` | `0x1414d5070` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142f21db8` · subobject +0x0 · 6 slots

COL `0x14329eb00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d6360` | `MS2OverdrawProcessor::~MS2OverdrawProcessor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1414d6400` | `MS2OverdrawProcessor::GetRTTI` | yes |
| 3 | `0x1414d5070` | `MS2OverdrawProcessor::PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d2b140` | `NiShaderSortProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2OverdrawProcessor@@6B@`

## MS2PhysXAllocator

**class** · size 0x8 (pin) · bases `NxUserAllocator`, `efd::MemObject` (source) · vftable `0x142f21f00` · source `src/ms2/client/ms2/ms2physxallocator.h:10` · status partial

RTTI `MS2PhysXAllocator` · TD `0x143a8c970` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

> // MS2PhysXAllocator (RTTI .?AVMS2PhysXAllocator@@): the game's NxUserAllocator that forwards to the CRT heap. Header name

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxUserAllocator` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2PhysXAllocator` | - | `virtual ~MS2PhysXAllocator(`<br>`)` |
| 1 | own | `mallocDEBUG` | - | `virtual void* mallocDEBUG(`<br>`size_t size, const char*`<br>`fileName, int line)` |
| 2 | own | `mallocDEBUG` | - | `virtual void* mallocDEBUG(`<br>`size_t size, const char*`<br>`fileName, int line, const`<br>`char* className, NxMemoryType`<br>`type)` |
| 3 | own | `malloc` | - | `virtual void* malloc(size_t`<br>`size)` |
| 4 | own | `malloc` | - | `virtual void* malloc(size_t`<br>`size, NxMemoryType type)` |
| 5 | own | `realloc` | - | `virtual void* realloc(void*`<br>`memory, size_t size)` |
| 6 | own | `free` | - | `virtual void free(void*`<br>`memory)` |

### Vftable `0x142f21f00` · subobject +0x0 · 8 slots

COL `0x14329ec28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d6d80` | `MS2PhysXAllocator::mallocDEBUG` | yes |
| 1 | `0x1414d6d30` | `MS2PhysXAllocator::mallocDEBUG` | yes |
| 2 | `0x1414d6ce0` | `MS2PhysXAllocator::malloc` | yes |
| 3 | `0x1414d6c90` | `MS2PhysXAllocator::malloc` | yes |
| 4 | `0x1414d6dd0` | `MS2PhysXAllocator::realloc` | yes |
| 5 | `0x1414d6e20` | `MS2PhysXAllocator::free` | yes |
| 6 | `0x1414d6f20` | `NxUserAllocator::checkDEBUG` | - |
| 7 | `0x1414d6e80` | `MS2PhysXAllocator::~MS2PhysXAllocator` | yes |

Vftable symbol(s): `??_7MS2PhysXAllocator@@6B@`

## MS2PickService

**class** · size 0x88 (pin) · bases `ecr::PickService`, `IWorldServiceCallback` (source) · vftable `0x142f1e398` (base subobject) · source `src/ms2/client/ms2/ms2pickservice.h:11` · status partial

RTTI `MS2PickService` · TD `0x143a8bb78` · 2 RTTI vftables, 28 slots · flags: vtable-base-only, no-fields, rtti-vftables

> // ms2pickservice.h - MS2PickService (RTTI .?AVMS2PickService@@): the game's subclass of the engine's ecr::PickService.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::PickService` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `IWorldServiceCallback` | 128 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `OnPreInit` | `0x1414ee750` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pDependencyRegistrar)` |
| 1 | own | `OnInit` | `0x1414ee7b0` | `virtual efd::AsyncResult OnInit(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1414ee810` | `virtual void vfunc_3(int)` |

### Vftable `0x142f1e398` · subobject +0x0 · 20 slots

COL `0x14329c898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14149fdd0` | `ecr::PickService::DeleteThis` | - |
| 1 | `0x1414a59f0` | `ecr::PickService::IncRefCount` | - |
| 2 | `0x14149fcd0` | `ecr::PickService::DecRefCount` | - |
| 3 | `0x1414a5940` | `ecr::PickService::GetRefCount` | - |
| 4 | `0x1414a6a60` | `ecr::PickService::TypeCast` | - |
| 5 | `0x1414a6a10` | `ecr::PickService::TypeCast` | - |
| 6 | `0x1414a5650` | `ecr::PickService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141498ac0` | `MS2PickService::~MS2PickService` | - |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1414ee750` | `MS2PickService::OnPreInit` | yes |
| 12 | `0x1414ee7b0` | `MS2PickService::OnInit` | yes |
| 13 | `0x14209cf90` | `efd::ISystemService::OnTick` | - |
| 14 | `0x142022dc0` | `ecr::PickService::OnShutdown` | - |
| 15 | `0x142022c20` | `ecr::PickService::GetDisplayName` | - |
| 16 | `0x142022ee0` | `ecr::PickService::PerformPick` | - |
| 17 | `0x142022eb0` | `ecr::PickService::PerformPick` | - |
| 18 | `0x142023060` | `ecr::PickService::PerformPick` | - |
| 19 | `0x142022e80` | `ecr::PickService::PerformPick` | - |

### Vftable `0x142f1e440` · subobject +0x80 · 8 slots

COL `0x14329c9c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x140a184d0` | `IWorldServiceCallback::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x1414ee810` | `MS2PickService::vfunc_3` | yes |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7MS2PickService@@6BPickService@ecr@@@`, `??_7MS2PickService@@6BIWorldServiceCallback@@@`

## MS2PNGReader

**class** · size 0xe0 (pin) · bases `NiImageReader` (source) · vftable `0x142e33998` · source `src/ms2/client/ms2/ms2pngreader.cpp:80` · status partial

RTTI `MS2PNGReader` · TD `0x143a77440` · 1 RTTI vftables, 4 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiImageReader` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `NiPixelFormat` | `m_kFormat` |  |
| +0x80 | `MS2PngRowFn` | `m_pfnConvert` | the row converter<br>(full-size member<br>pointer) |
| +0x90 | `unsigned char` | `m_aucSignature[8]` |  |
| +0x98 | `char` | `m_acChunkType[8]` |  |
| +0xa0 | `unsigned char*` | `m_pucRow` | the libpng row being<br>converted |
| +0xa8 | `NiPalette::`<br>`PaletteEntry*` | `m_pkPalette` |  |
| +0xb4 | `unsigned int` | `m_uiChunkType` |  |
| +0xb8 | `unsigned int` | `m_uiB8` |  |
| +0xbc | `unsigned int` | `m_uiBufferSize` | raw row buffer bytes |
| +0xc0 | `unsigned int` | `m_uiPaletteCapacity` |  |
| +0xc4 | `unsigned short` | `m_usIndexBias` |  |
| +0xc6 | `unsigned short` | `m_usNumPalette` |  |
| +0xc8 | `unsigned short` | `m_usC8` |  |
| +0xca | `unsigned short` | `m_usCa` |  |
| +0xcc | `unsigned short` | `m_usWidth` |  |
| +0xce | `unsigned short` | `m_usHeight` |  |
| +0xd0 | `unsigned char` | `m_ucBitsPerPixel` |  |
| +0xd1 | `unsigned char` | `m_ucD1` |  |
| +0xd2 | `unsigned char` | `m_ucRawBits` |  |
| +0xd3 | `unsigned char` | `m_ucConverterKind` |  |
| +0xd4 | `unsigned char` | `m_ucD4` |  |
| +0xd5 | `unsigned char` | `m_ucColorType` |  |
| +0xd6 | `bool` | `m_bHasAlpha` |  |
| +0xd7 | `unsigned char` | `m_bPalettized` |  |
| +0xd8 | `unsigned char` | `m_bFlipVertical` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2PNGReader` | `0x140d9ad40` | `virtual ~MS2PNGReader()` |
| 1 | own | `CanReadFile` | `0x140d9adc0` | `virtual bool CanReadFile(`<br>`const char* pcFileExtension)`<br>`const` |
| 2 | own | `ReadFile` | `0x140d9ae00` | `virtual NiPixelData*`<br>`ReadFile(efd::File& kIst,`<br>`NiPixelData* pkOptDest)` |
| 3 | own | `ReadHeader` | `0x140d9aec0` | `virtual bool ReadHeader(`<br>`efd::File& kIst, unsigned`<br>`int& uiWidth, unsigned int&`<br>`uiHeight, NiPixelFormat&`<br>`kFormat, bool& bMipmap,`<br>`unsigned int& uiFaces)` |

### Vftable `0x142e33998` · subobject +0x0 · 4 slots

COL `0x143272360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d9d150` | `MS2PNGReader::~MS2PNGReader` | yes |
| 1 | `0x140d9adc0` | `MS2PNGReader::CanReadFile` | yes |
| 2 | `0x140d9ae00` | `MS2PNGReader::ReadFile` | yes |
| 3 | `0x140d9aec0` | `MS2PNGReader::ReadHeader` | yes |

Vftable symbol(s): `??_7MS2PNGReader@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ms2renderservice.cpp:87`, `src/ms2/client/ms2/textureutil.cpp:1252`

## MS2PointShadowWriteMaterial

**class** · size unknown · bases `NiPointShadowWriteMaterial` (source) · vftable `0x1431d1558` · source `src/ms2/client/ms2/material/ms2materials.h:204` · status partial

RTTI `MS2PointShadowWriteMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `HandlePositionFragment` | - | `virtual bool`<br>`HandlePositionFragment(`<br>`Context& kContext,`<br>`TransformType eTransType,`<br>`NiMaterialResource*&`<br>`pkVertWorldPos,`<br>`NiMaterialResource*&`<br>`pkWorldMatrix)` |

Vftable symbol(s): `??_7MS2PointShadowWriteMaterial@@6B@`

## MS2PropService

**class** · size 0x88 (pin) · bases `ecrPhysX::PropService`, `egf::IPropertyCallback` (source) · vftable `0x142f22228` (base subobject) · source `src/ms2/client/ms2/ms2propservice.h:12` · status partial

RTTI `MS2PropService` · TD `0x143a8c998` · 2 RTTI vftables, 23 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecrPhysX::`<br>`PropService` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 66 | - |
| 5 | `egf::`<br>`IPropertyCallback` | 128 | -1 | 0 | 1 | 64 | yes |
| 6 | `efd::MemObject` | 136 | -1 | 0 | 0 | 66 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassInfo` | `ms_ClassInfo` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2PropService` | - | `virtual ~MS2PropService(`<br>`)` |
| 1 | own | `OnPreInit` | - | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*)` |
| 2 | own | `OnInit` | - | `virtual efd::AsyncResult`<br>`OnInit()` |
| 3 | own | `OnPropertyUpdate` | - | `virtual void`<br>`OnPropertyUpdate(const`<br>`efd::ClassID&, egf::`<br>`Entity*, const egf::`<br>`PropertyID&, const egf::`<br>`IProperty*, efd::UInt32)` |
| 4 | own | `AddPhysXPropToPropData` | - | `virtual bool`<br>`AddPhysXPropToPropData(`<br>`egf::Entity*, PropData*)` |
| 5 | own | `RemovePropFromScene` | - | `virtual bool`<br>`RemovePropFromScene(`<br>`PropData*)` |

### Vftable `0x142f22228` · subobject +0x0 · 21 slots

COL `0x14329ecb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d9bb0` | `MS2PropService::DeleteThis` | - |
| 1 | `0x1414d9de0` | `MS2PropService::IncRefCount` | - |
| 2 | `0x1414d9b70` | `MS2PropService::DecRefCount` | - |
| 3 | `0x1414d9cc0` | `MS2PropService::GetRefCount` | - |
| 4 | `0x1414da160` | `MS2PropService::TypeCast` | - |
| 5 | `0x1414da110` | `MS2PropService::TypeCast` | - |
| 6 | `0x1414d9ca0` | `MS2PropService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1414d9b10` | `MS2PropService::~MS2PropService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1414d7060` | `MS2PropService::OnPreInit` | yes |
| 12 | `0x1414d70d0` | `MS2PropService::OnInit` | yes |
| 13 | `0x142063820` | `ecrPhysX::PropService::OnTick` | - |
| 14 | `0x1420633c0` | `ecrPhysX::PropService::OnShutdown` | - |
| 15 | `0x1420611c0` | `ecrPhysX::PropService::GetDisplayName` | - |
| 16 | `0x142065340` | `ecrPhysX::PropService::UpdateSources` | - |
| 17 | `0x142064fc0` | `ecrPhysX::PropService::UpdateDestinations` | - |
| 18 | `0x1414d7a40` | `MS2PropService::AddPhysXPropToPropData` | yes |
| 19 | `0x14205fd50` | `ecrPhysX::PropService::AddPropToScene` | - |
| 20 | `0x1414d7b00` | `MS2PropService::RemovePropFromScene` | yes |

### Vftable `0x142f222d8` · subobject +0x80 · 2 slots

COL `0x14329ee10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d70f0` | `MS2PropService::OnPropertyUpdate` | yes |
| 1 | `0x1414d9ab8` | `MS2PropService::~MS2PropService` | yes |

Vftable symbol(s): `??_7MS2PropService@@6BPropService@ecrPhysX@@@`, `??_7MS2PropService@@6BIPropertyCallback@egf@@@`

## MS2RenderContext

**class** · size 0xa0 (pin) · bases `ecr::RenderContext` (source) · vftable `0x142f22518` · source `src/ms2/client/ms2/ms2rendercontext.h:42` · status partial

RTTI `MS2RenderContext` · TD `0x143a73888` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

> // ms2rendercontext.h - MS2RenderContext (RTTI .?AVMS2RenderContext@@): the game's subclass of the engine's ecr::RenderContext.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::RenderContext` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `int` | `m_bRecode` |  |
| +0x80 | `Unk_SharedMemory*` | `m_pInfoMemory` |  |
| +0x88 | `Unk_SharedMemory*` | `m_pFrameMemory` |  |
| +0x90 | `int` | `m_nSerial` |  |
| +0x98 | `IDirect3DSurface9*` | `m_pCopySurface` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2RenderContext` | `0x1414dac50` | `virtual`<br>`~MS2RenderContext()` |
| 1 | own | `Draw` | `0x1414daca0` | `virtual void Draw(efd::`<br>`Float32 currentTime)` |

### Vftable `0x142f22518` · subobject +0x0 · 6 slots

COL `0x14329ee38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414dbb80` | `MS2RenderContext::~MS2RenderContext` | yes |
| 1 | `0x1414daca0` | `MS2RenderContext::Draw` | yes |
| 2 | `0x142024860` | `ecr::RenderContext::AddRenderedEntity` | - |
| 3 | `0x142024f30` | `ecr::RenderContext::RemoveRenderedEntity` | - |
| 4 | `0x142024870` | `ecr::RenderContext::AddRenderedObject` | - |
| 5 | `0x142024f40` | `ecr::RenderContext::RemoveRenderedObject` | - |

Vftable symbol(s): `??_7MS2RenderContext@@6B@`

## MS2RenderListProcessor

**class** · size 0xe8 (pin) · bases `NiShaderSortProcessor` (source) · vftable `0x142f22e78` · source `src/ms2/client/ms2/ms2renderlistprocessor.h:30` · status partial

RTTI `MS2RenderListProcessor` · TD `0x143a693a8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiShaderSortProcessor` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiAlphaSortProcessor` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiBackToFrontSortProcessor` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `AlphaComponent**` | `m_ppkSortedAlpha` | NiAlloc'd,<br>m_uiAllocatedAlpha<br>entries |
| +0xb8 | `AlphaObject*` | `m_pkAlphaObjects` | NiNew[]<br>m_uiAllocatedAlpha |
| +0xc0 | `std::list<`<br>`AlphaObject>` | `m_kExtraAlphaObjects` | alpha objects with an<br>explicit sort mode |
| +0xd0 | `unsigned int` | `m_uiAllocatedAlpha` |  |
| +0xd8 | `NiMaterialPtr` | `m_spMaterial` |  |
| +0xe0 | `bool` | `m_bOutlineColor` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2RenderListProcessor` | `0x1414dc020` | `virtual`<br>`~MS2RenderListProcessor(`<br>`)` |
| 1 | own | `PreRenderProcessList` | `0x1414dc0d0` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142f22e78` · subobject +0x0 · 6 slots

COL `0x14329f0a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414e5d30` | `MS2RenderListProcessor::`<br>`~MS2RenderListProcessor` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1414e6700` | `MS2RenderListProcessor::GetRTTI` | - |
| 3 | `0x1414dc0d0` | `MS2RenderListProcessor::PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d2b140` | `NiShaderSortProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2RenderListProcessor@@6B@`

## MS2RenderService

**class** · size 0xa0 (pin) · bases `ecr::RenderService` (source) · vftable `0x142f253c8` · source `src/ms2/client/ms2/ms2renderservice.h:26` · status partial

RTTI `MS2RenderService` · TD `0x143a8d060` · 1 RTTI vftables, 25 slots · flags: rtti-vftables

> // ms2renderservice.h - MS2RenderService (RTTI .?AVMS2RenderService@@): the game's subclass of the engine's ecr::RenderService,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::RenderService` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `CRenderCallback` | `m_renderCallback` |  |
| +0x80 | `bool` | `m_bValidateFrames` |  |
| +0x88 | `NiDX9RendererDesc*` | `m_pRendererDesc` |  |
| +0x90 | `ecr::RenderContext*` | `m_pCurrentContext` | context being drawn by<br>OnTick |
| +0x98 | `unsigned int` | `m_uiCurrentIndex` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2RenderService` | `0x1414ea6d0` | `virtual`<br>`~MS2RenderService()` |
| 1 | own | `OnPreInit` | `0x1414ea710` | `virtual efd::`<br>`SyncResult OnPreInit(`<br>`efd::`<br>`IDependencyRegistrar*`<br>`pDependencyRegistrar)` |
| 2 | own | `OnInit` | `0x1414ed3a0` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 3 | own | `OnTick` | `0x1414ee2b0` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 4 | own | `OnShutdown` | `0x1414ee3b0` | `virtual efd::`<br>`AsyncResult`<br>`OnShutdown()` |
| 5 | own | `AddRenderedEntity` | `0x1414eca50` | `virtual void`<br>`AddRenderedEntity(`<br>`egf::Entity* pEntity,`<br>`NiAVObject* pAVObject)` |
| 6 | own | `RemoveRenderedEntity` | `0x1414eca90` | `virtual void`<br>`RemoveRenderedEntity(`<br>`egf::Entity* pEntity,`<br>`NiAVObject* pAVObject)` |
| 7 | own | `CreateRendererSized` | `0x1414ecf80` | `virtual bool`<br>`CreateRendererSized(`<br>`bool bFullscreen, int`<br>`width, int height)` |

### Vftable `0x142f253c8` · subobject +0x0 · 25 slots

COL `0x14329f7a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414f0360` | `ecr::RenderService::DeleteThis` | - |
| 1 | `0x1414f05f0` | `ecr::RenderService::IncRefCount` | - |
| 2 | `0x1414f02e0` | `ecr::RenderService::DecRefCount` | - |
| 3 | `0x1414f04b0` | `ecr::RenderService::GetRefCount` | - |
| 4 | `0x1414f0b40` | `ecr::RenderService::TypeCast` | - |
| 5 | `0x1414f0af0` | `ecr::RenderService::TypeCast` | - |
| 6 | `0x1414f0460` | `ecr::RenderService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1414efff0` | `MS2RenderService::~MS2RenderService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1414ea710` | `MS2RenderService::OnPreInit` | yes |
| 12 | `0x1414ed3a0` | `MS2RenderService::OnInit` | yes |
| 13 | `0x1414ee2b0` | `MS2RenderService::OnTick` | yes |
| 14 | `0x1414ee3b0` | `MS2RenderService::OnShutdown` | yes |
| 15 | `0x142019a50` | `ecr::RenderService::GetDisplayName` | - |
| 16 | `0x14202cad0` | `ecr::RenderService::CreateRenderSurface` | - |
| 17 | `0x14202cf60` | `ecr::RenderService::DestroyRenderSurface` | - |
| 18 | `0x14202d150` | `ecr::RenderService::RecreateRenderSurface` | - |
| 19 | `0x1414eca50` | `MS2RenderService::AddRenderedEntity` | yes |
| 20 | `0x1414eca90` | `MS2RenderService::RemoveRenderedEntity` | yes |
| 21 | `0x1420199d0` | `ecr::RenderService::AddRenderedObject` | - |
| 22 | `0x14201a3b0` | `ecr::RenderService::RemoveRenderedObject` | - |
| 23 | `0x14202cc40` | `ecr::RenderService::CreateRenderer` | - |
| 24 | `0x1414ecf80` | `MS2RenderService::CreateRendererSized` | yes |

Vftable symbol(s): `??_7MS2RenderService@@6B@`

## MS2RenderView

**class** · size 0x70 (pin) · bases `Ni3DRenderView` (source) · vftable `0x142e33f10` · source `src/ms2/client/ms2/ms2renderview.h:7` · status partial

RTTI `MS2RenderView` · TD `0x143a77658` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Ni3DRenderView` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiRenderView` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2RenderView` | - | `virtual ~MS2RenderView(`<br>`)` |
| 1 | own | `CalculatePVGeometry` | `0x140d9dc30` | `virtual void`<br>`CalculatePVGeometry()` |

### Vftable `0x142e33f10` · subobject +0x0 · 5 slots

COL `0x143272810` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d9e2b0` | `MS2RenderView::~MS2RenderView` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140d9e460` | `MS2RenderView::GetRTTI` | - |
| 3 | `0x141d54e20` | `Ni3DRenderView::SetCameraData` | - |
| 4 | `0x140d9dc30` | `MS2RenderView::CalculatePVGeometry` | yes |

Vftable symbol(s): `??_7MS2RenderView@@6B@`

## MS2RenderViewRenderListProcessor

**class** · size 0xe8 (pin) · bases `MS2RenderListProcessor` (source) · vftable `0x142fdaf68` · source `src/ms2/client/ms2/ms2renderlistprocessor.h:78` · status partial

RTTI `MS2RenderViewRenderListProcessor` · TD `0x143a9c3b8` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2RenderListProcessor` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `NiShaderSortProcessor` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `NiAlphaSortProcessor` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NiBackToFrontSortProcessor` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `PreRenderProcessList` | `0x1414ddce0` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142fdaf68` · subobject +0x0 · 6 slots

COL `0x1432c7118` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ab8490` | `MS2RenderViewRenderListProcessor::`<br>`~MS2RenderViewRenderListProcessor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1414e6700` | `MS2RenderListProcessor::GetRTTI` | - |
| 3 | `0x1414ddce0` | `MS2RenderViewRenderListProcessor::`<br>`PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d2b140` | `NiShaderSortProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2RenderViewRenderListProcessor@@6B@`

## MS2SceneGraphService

**class** · size 0x240 (pin) · bases `ecr::SceneGraphService`, `TSingleton<MS2SceneGraphService>` (source) · vftable `0x142f26750` · source `src/ms2/client/ms2/ms2scenegraphservice.h:41` · status partial

RTTI `MS2SceneGraphService` · TD `0x143a8d1d8` · 3 RTTI vftables, 56 slots · flags: rtti-vftables

> // ms2scenegraphservice.h - MS2SceneGraphService (RTTI .?AVMS2SceneGraphService@@): the game's subclass of the engine's

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ecr::`<br>`SceneGraphService` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 66 | - |
| 5 | `egf::`<br>`IPropertyCallback` | 32 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 40 | -1 | 0 | 0 | 66 | - |
| 7 | `TSingleton<class`<br>`MS2SceneGraphService>` | 320 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x148 | `bool` | `m_bPauseUpdate` |  |
| +0x150 | `std::set<`<br>`NiAVObject*, LessAV>` | `m_alwaysUpdated` | scene graphs forced<br>into bucket 1<br>(std::allocator) |
| +0x160 | `efd::vector<`<br>`SceneGraphData*>` | `m_buckets[kBucketCount]` |  |
| +0x1f0 | `ATL::CAtlMap<efd::`<br>`UInt64, int>` | `m_bucketOverrides` | entity id -> bucket |
| +0x238 | `efd::UInt32` | `m_uiThreadCount` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2SceneGraphService` | `0x1414f0e40` | `virtual`<br>`~MS2SceneGraphService(`<br>`)` |
| 1 | own | `OnInit` | `0x1414f0f20` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 2 | own | `OnTick` | `0x1414f1090` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 3 | own | `OnShutdown` | `0x1414f10e0` | `virtual efd::`<br>`AsyncResult`<br>`OnShutdown()` |
| 4 | own | `OnAssetLoadFailure` | `0x1414f1290` | `virtual void`<br>`OnAssetLoadFailure(`<br>`AssetDataPtr`<br>`spAssetData)` |
| 5 | own | `UpdateDynamicEntities` | `0x1414f12f0` | `virtual void`<br>`UpdateDynamicEntities(`<br>`bool advanceUpdateTime`<br>`= true, bool`<br>`performUpdate = true,`<br>`bool performUpdateOnce`<br>`= true)` |
| 6 | own | `AddToUpdate` | `0x1414f19b0` | `virtual void`<br>`AddToUpdate(`<br>`SceneGraphData*`<br>`pData)` |
| 7 | own | `RemoveFromUpdate` | `0x1414f1c10` | `virtual void`<br>`RemoveFromUpdate(`<br>`SceneGraphData*`<br>`pData)` |
| 8 | own | `OnSceneGraphAdded` | `0x1414f32c0` | `virtual void`<br>`OnSceneGraphAdded(`<br>`egf::Entity* pEntity,`<br>`NiAVObject*`<br>`pSceneGraph)` |
| 9 | own | `OnSceneGraphRemoved` | `0x1414f3300` | `virtual void`<br>`OnSceneGraphRemoved(`<br>`egf::Entity* pEntity,`<br>`NiAVObject*`<br>`pSceneGraph)` |
| 10 | own | `RemoveSceneGraph` | `0x1414f3340` | `virtual void`<br>`RemoveSceneGraph(`<br>`egf::Entity* pEntity,`<br>`efd::Bool forceRemoval`<br>`= false)` |
| 11 | own | `EntityEnterWorld` | `0x1414f3460` | `virtual void`<br>`EntityEnterWorld(`<br>`SceneGraphData*`<br>`pSceneGraphData)` |
| 12 | own | `EntityExitWorld` | `0x1414f3580` | `virtual void`<br>`EntityExitWorld(`<br>`SceneGraphData*`<br>`pSceneGraphData)` |

### Vftable `0x142f26588` · subobject +0x0 · 53 slots

COL `0x14329fb80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414fcb60` | `ecr::SceneGraphService::DeleteThis` | - |
| 1 | `0x1414fd710` | `ecr::SceneGraphService::IncRefCount` | - |
| 2 | `0x1414fc9e0` | `ecr::SceneGraphService::DecRefCount` | - |
| 3 | `0x1414fd150` | `ecr::SceneGraphService::GetRefCount` | - |
| 4 | `0x1414fe700` | `ecr::SceneGraphService::TypeCast` | - |
| 5 | `0x1414fe6b0` | `ecr::SceneGraphService::TypeCast` | - |
| 6 | `0x1414fcee0` | `ecr::SceneGraphService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1414fc660` | `MS2SceneGraphService::~MS2SceneGraphService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x142001060` | `ecr::SceneGraphService::OnPreInit` | - |
| 12 | `0x1414f0f20` | `MS2SceneGraphService::OnInit` | yes |
| 13 | `0x1414f1090` | `MS2SceneGraphService::OnTick` | yes |
| 14 | `0x1414f10e0` | `MS2SceneGraphService::OnShutdown` | yes |
| 15 | `0x141ffeb50` | `ecr::SceneGraphService::GetDisplayName` | - |
| 16 | `0x141ffcd80` | `ecr::SceneGraphService::`<br>`CreateSceneGraphAssetID` | - |
| 17 | `0x141ffc8e0` | `ecr::SceneGraphService::`<br>`CreateExternalSceneGraph` | - |
| 18 | `0x142006010` | `ecr::SceneGraphService::`<br>`UpdateDiscoveredEntity` | - |
| 19 | `0x142002ea0` | `ecr::SceneGraphService::RecreateSceneGraph` | - |
| 20 | `0x1414f3340` | `MS2SceneGraphService::RemoveSceneGraph` | yes |
| 21 | `0x142003130` | `ecr::SceneGraphService::ReloadAsset` | - |
| 22 | `0x141ffe630` | `ecr::SceneGraphService::`<br>`ForEachEntitySceneGraph` | - |
| 23 | `0x141ffc430` | `ecr::SceneGraphService::`<br>`CreateAttachedSceneGraphs` | - |
| 24 | `0x141ffadf0` | `ecr::SceneGraphService::AttachSceneGraph` | - |
| 25 | `0x141ffd890` | `ecr::SceneGraphService::DetachSceneGraph` | - |
| 26 | `0x141ffa580` | `ecr::SceneGraphService::`<br>`AddEntityWithMeshModel` | - |
| 27 | `0x1420039e0` | `ecr::SceneGraphService::`<br>`RemoveEntityWithMeshModel` | - |
| 28 | `0x142004b60` | `ecr::SceneGraphService::SubscribeToMessages` | - |
| 29 | `0x1414f12f0` | `MS2SceneGraphService::UpdateDynamicEntities` | yes |
| 30 | `0x1414f3460` | `MS2SceneGraphService::EntityEnterWorld` | yes |
| 31 | `0x1414f3580` | `MS2SceneGraphService::EntityExitWorld` | yes |
| 32 | `0x142002250` | `ecr::SceneGraphService::PlaceableFeedback` | - |
| 33 | `0x1414f19b0` | `MS2SceneGraphService::AddToUpdate` | yes |
| 34 | `0x1414f1c10` | `MS2SceneGraphService::RemoveFromUpdate` | yes |
| 35 | `0x1414f1290` | `MS2SceneGraphService::OnAssetLoadFailure` | yes |
| 36 | `0x142002c50` | `ecr::SceneGraphService::`<br>`ProcessSceneGraphCacheReload` | - |
| 37 | `0x141ffac00` | `ecr::SceneGraphService::AttachAllSceneGraphs` | - |
| 38 | `0x141ffd7e0` | `ecr::SceneGraphService::DetachAllSceneGraphs` | - |
| 39 | `0x142003330` | `ecr::SceneGraphService::`<br>`RemoveAllAttachmentData` | - |
| 40 | `0x142003470` | `ecr::SceneGraphService::RemoveAttachmentData` | - |
| 41 | `0x142005de0` | `ecr::SceneGraphService::`<br>`UpdateDirtyProperties` | - |
| 42 | `0x1420064c0` | `ecr::SceneGraphService::`<br>`UpdateNonVolatileProperties` | - |
| 43 | `0x1420066b0` | `ecr::SceneGraphService::`<br>`UpdateVolatileProperties` | - |
| 44 | `0x142005490` | `ecr::SceneGraphService::`<br>`UpdateAttachedProperty` | - |
| 45 | `0x142005940` | `ecr::SceneGraphService::`<br>`UpdateAttachmentPropertyData` | - |
| 46 | `0x142001790` | `ecr::SceneGraphService::OnSceneGraphAdded` | - |
| 47 | `0x1414f32c0` | `MS2SceneGraphService::OnSceneGraphAdded` | yes |
| 48 | `0x142001930` | `ecr::SceneGraphService::OnSceneGraphRemoved` | - |
| 49 | `0x1414f3300` | `MS2SceneGraphService::OnSceneGraphRemoved` | yes |
| 50 | `0x142001ad0` | `ecr::SceneGraphService::OnSceneGraphsUpdated` | - |
| 51 | `0x142000db0` | `ecr::SceneGraphService::OnAttachmentMade` | - |
| 52 | `0x142000cd0` | `ecr::SceneGraphService::OnAttachmentBroken` | - |

### Vftable `0x142f26738` · subobject +0x20 · 2 slots

COL `0x14329fd20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142001400` | `ecr::SceneGraphService::OnPropertyUpdate` | - |
| 1 | `0x1414fc308` | `MS2SceneGraphService::~MS2SceneGraphService` | yes |

### Vftable `0x142f26750` · subobject +0x140 · 1 slots

COL `0x14329fd48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414fc2fc` | `MS2SceneGraphService::~MS2SceneGraphService` | yes |

Vftable symbol(s): `??_7MS2SceneGraphService@@6B@`, `??_7MS2SceneGraphService@@6BISystemService@efd@@@`, `??_7MS2SceneGraphService@@6BIPropertyCallback@egf@@@`

*Nested types:* `LessAV`

## MS2SceneService

**class** · size 0xa0 (pin) · bases `egfPhysX::SceneService`, `IWorldServiceCallback` (source) · vftable `0x142f26d80` (base subobject) · source `src/ms2/client/ms2/ms2sceneservice.h:14` · status partial

RTTI `MS2SceneService` · TD `0x143a8d4a0` · 2 RTTI vftables, 30 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egfPhysX::`<br>`SceneService` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `IWorldServiceCallback` | 96 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x68 | `efd::`<br>`StepHighPrecisionClock` | `m_clock` |  |
| +0x80 | `egfPhysX::`<br>`PhysXSceneData*` | `m_pScenes[2]` | (default scene, item<br>scene) |
| +0x90 | `float` | `m_simulateTotal` |  |
| +0x98 | `unsigned __int64` | `m_simulateCount` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2SceneService` | `0x141503470` | `virtual ~MS2SceneService(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141504280` | `virtual void vfunc_1(`<br>`int)` |
| 2 | own | `OnInit` | `0x1415034c0` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 3 | own | `vfunc_3` | `0x1415041b0` | `virtual void vfunc_3(`<br>`int)` |
| 4 | own | `Simulate` | `0x141503540` | `virtual void Simulate(`<br>`const efd::Bool forceSim)` |
| 5 | own | `OnShutdown` | `0x1415035e0` | `virtual efd::AsyncResult`<br>`OnShutdown()` |
| 6 | own | `AddScene` | `0x141503600` | `virtual efd::Bool`<br>`AddScene(const efd::`<br>`utf8string& sceneName,`<br>`egfPhysX::PhysXSceneData*`<br>`pSceneData)` |
| 7 | own | `RemoveScene` | `0x141503a70` | `virtual efd::Bool`<br>`RemoveScene(const efd::`<br>`utf8string& sceneName)` |

### Vftable `0x142f26d80` · subobject +0x0 · 22 slots

COL `0x1432a01f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141506cb0` | `egfPhysX::SceneService::DeleteThis` | - |
| 1 | `0x141506e10` | `egfPhysX::SceneService::IncRefCount` | - |
| 2 | `0x141506c70` | `egfPhysX::SceneService::DecRefCount` | - |
| 3 | `0x141506d80` | `egfPhysX::SceneService::GetRefCount` | - |
| 4 | `0x141506f90` | `egfPhysX::SceneService::TypeCast` | - |
| 5 | `0x141506f40` | `egfPhysX::SceneService::TypeCast` | - |
| 6 | `0x141506d20` | `egfPhysX::SceneService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141506b90` | `MS2SceneService::~MS2SceneService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x142262160` | `egfPhysX::SceneService::OnPreInit` | - |
| 12 | `0x1415034c0` | `MS2SceneService::OnInit` | yes |
| 13 | `0x142262820` | `egfPhysX::SceneService::OnTick` | - |
| 14 | `0x1415035e0` | `MS2SceneService::OnShutdown` | yes |
| 15 | `0x142261dd0` | `egfPhysX::SceneService::GetDisplayName` | - |
| 16 | `0x141503540` | `MS2SceneService::Simulate` | yes |
| 17 | `0x142261b00` | `egfPhysX::SceneService::FetchResults` | - |
| 18 | `0x141503600` | `MS2SceneService::AddScene` | yes |
| 19 | `0x141503a70` | `MS2SceneService::RemoveScene` | yes |
| 20 | `0x141506d50` | `egfPhysX::SceneService::`<br>`GetProcessorAffinity` | - |
| 21 | `0x1422619a0` | `egfPhysX::SceneService::DoStartSimulating` | - |

### Vftable `0x142f26e38` · subobject +0x60 · 8 slots

COL `0x1432a0328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x141504280` | `MS2SceneService::vfunc_1` | yes |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x1415041b0` | `MS2SceneService::vfunc_3` | yes |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7MS2SceneService@@6BSceneService@egfPhysX@@@`, `??_7MS2SceneService@@6BIWorldServiceCallback@@@`

## MS2SearchTexturePath

**class** · size 0x338 (pin) · bases `NiTextureSearchPath` (source) · vftable `0x142f26f28` · source `src/ms2/client/ms2/ms2searchtexturepath.h:40` · status partial

RTTI `name` · TD `0x143a8d4f8` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

> // MS2SearchTexturePath (RTTI name): texture search path that asks the resource manager first.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2SearchPath` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiSearchPath` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x330 | `bool` | `m_bQueried` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2SearchTexturePath` | `0x141508030` | `virtual`<br>`~MS2SearchTexturePath(`<br>`)` |
| 1 | own | `Reset` | `0x1415080d0` | `virtual void Reset()` |
| 2 | own | `GetNextSearchPath` | `0x141508100` | `virtual bool`<br>`GetNextSearchPath(`<br>`char* pcPath, unsigned`<br>`int uiStringLen)` |

### Vftable `0x142f26f28` · subobject +0x0 · 3 slots

COL `0x1432a0350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415081c0` | `MS2SearchTexturePath::~MS2SearchTexturePath` | yes |
| 1 | `0x1415080d0` | `MS2SearchTexturePath::Reset` | yes |
| 2 | `0x141508100` | `MS2SearchTexturePath::GetNextSearchPath` | yes |

Vftable symbol(s): `??_7MS2SearchTexturePath@@6B@`

## MS2ShadowClickGenerator

**class** · size 0x148 (pin) · bases `NiDefaultShadowClickGenerator` (source) · vftable `0x142f270f8` · source `src/ms2/client/ms2/ms2shadowclickgenerator.h:59` · status partial

RTTI `MS2ShadowClickGenerator` · TD `0x143a8d5f8` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiDefaultShadowClickGenerator` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiShadowClickGenerator` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `NiFrustumPlanes` | `m_kCullPlanes` |  |
| +0x118 | `MS2CasterList` | `m_kCasterList` | (CAtlList<NiAVObject*>, block<br>size 10) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `HandleSpotLight` | `0x1415084c0` | `virtual bool`<br>`HandleSpotLight(`<br>`NiShadowGenerator*`<br>`pkGenerator,`<br>`NiSpotLight*`<br>`pkSpotLight, bool`<br>`bRegenerateViews,`<br>`bool bUpdateShadowMaps)` |
| 1 | own | `HandlePointLight` | `0x141508bd0` | `virtual bool`<br>`HandlePointLight(`<br>`NiShadowGenerator*`<br>`pkGenerator,`<br>`NiPointLight*`<br>`pkPointLight, bool`<br>`bRegenerateViews,`<br>`bool bUpdateShadowMaps)` |
| 2 | own | `HandleDirectionalLight` | `0x1415095b0` | `virtual bool`<br>`HandleDirectionalLight(`<br>`NiShadowGenerator*`<br>`pkGenerator,`<br>`NiDirectionalLight*`<br>`pkDirLight, bool`<br>`bRegenerateViews,`<br>`bool bUpdateShadowMaps)` |

### Vftable `0x142f270f8` · subobject +0x0 · 13 slots

COL `0x1432a04f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14150a5f0` | `MS2ShadowClickGenerator::`<br>`~MS2ShadowClickGenerator` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14150ab00` | `MS2ShadowClickGenerator::GetRTTI` | - |
| 3 | `0x141d709c0` | `NiDefaultShadowClickGenerator::`<br>`GenerateRenderClicks` | - |
| 4 | `0x141d72590` | `NiDefaultShadowClickGenerator::`<br>`ReorganizeActiveShadowGenerators` | - |
| 5 | `0x141d72480` | `NiDefaultShadowClickGenerator::`<br>`PrepareSpotLightShadowGenerator` | - |
| 6 | `0x141d72420` | `NiDefaultShadowClickGenerator::`<br>`PreparePointLightShadowGenerator` | - |
| 7 | `0x141d723c0` | `NiDefaultShadowClickGenerator::`<br>`PrepareDirectionalLightShadowGenerator` | - |
| 8 | `0x1415084c0` | `MS2ShadowClickGenerator::HandleSpotLight` | yes |
| 9 | `0x141508bd0` | `MS2ShadowClickGenerator::HandlePointLight` | yes |
| 10 | `0x1415095b0` | `MS2ShadowClickGenerator::`<br>`HandleDirectionalLight` | yes |
| 11 | `0x141d721f0` | `NiDefaultShadowClickGenerator::`<br>`ObtainAndAssignShadowMap` | - |
| 12 | `0x141d71f90` | `NiDefaultShadowClickGenerator::`<br>`ObtainAndAssignShadowCubeMap` | - |

Vftable symbol(s): `??_7MS2ShadowClickGenerator@@6B@`

## MS2ShadowClickValidator

**class** · size 0x38 (pin) · bases `NiTerrainShadowClickValidator` (source) · vftable `0x142f271e0` · source `src/ms2/client/ms2/ms2shadowclickgenerator.h:46` · status partial

RTTI `MS2ShadowClickValidator` · TD `0x143a8d6f8` · 1 RTTI vftables, 4 slots · flags: no-fields, rtti-vftables

> // main camera's planes (member +0xb0). MS2ShadowClickValidator is NiTerrainShadowClickValidator with its own RTTI;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTerrainShadowClickValidator` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `NiShadowClickValidator` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `NiRenderClickValidator` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `ValidateClick` | `0x14150adb0` | `virtual bool ValidateClick(`<br>`NiRenderClick* pkRenderClick,`<br>`unsigned int uiFrameID)` |

### Vftable `0x142f271e0` · subobject +0x0 · 4 slots

COL `0x1432a0758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14150b270` | `MS2ShadowClickValidator::`<br>`~MS2ShadowClickValidator` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14150b450` | `MS2ShadowClickValidator::GetRTTI` | - |
| 3 | `0x14150adb0` | `MS2ShadowClickValidator::ValidateClick` | yes |

Vftable symbol(s): `??_7MS2ShadowClickValidator@@6B@`

## MS2ShadowVisitor

**class** · size 0x8 (pin) · bases `NiDefaultShadowVisitor` (source) · vftable `0x142f272a8` · source `src/ms2/client/ms2/ms2shadowclickgenerator.h:23` · status partial

RTTI `MS2ShadowVisitor` · TD `0x143a8d5d0` · 1 RTTI vftables, 5 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiDefaultShadowVisitor` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiShadowVisitor` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2ShadowVisitor` | `0x14150b5d0` | `virtual`<br>`~MS2ShadowVisitor()` |
| 1 | own | `PopulateCasterList` | `0x14150b600` | `virtual void`<br>`PopulateCasterList(`<br>`NiShadowGenerator*`<br>`pkGenerator,`<br>`NiAVObjectRawList&`<br>`kCasterList, bool`<br>`bIncludeAppCulled =`<br>`false)` |
| 2 | own | `ShouldProcessNodeChildren` | `0x14150bfb0` | `virtual bool`<br>`ShouldProcessNodeChildren(`<br>`NiNode* pkNode)` |

### Vftable `0x142f272a8` · subobject +0x0 · 5 slots

COL `0x1432a0900` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14150c220` | `MS2ShadowVisitor::GetRTTI` | - |
| 1 | `0x14150c040` | `MS2ShadowVisitor::~MS2ShadowVisitor` | yes |
| 2 | `0x14150b600` | `MS2ShadowVisitor::PopulateCasterList` | yes |
| 3 | `0x141d736d0` | `NiShadowVisitor::PopulateReceiverList` | - |
| 4 | `0x14150bfb0` | `MS2ShadowVisitor::ShouldProcessNodeChildren` | yes |

Vftable symbol(s): `??_7MS2ShadowVisitor@@6B@`

## MS2ShimmerMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d40a0` · source `src/ms2/client/ms2/material/ms2materials.h:458` · status partial

RTTI `MS2ShimmerMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GenerateShaderDescArray` | - | `virtual ReturnCode`<br>`GenerateShaderDescArray(`<br>`NiMaterialDescriptor*`<br>`pkMaterialDescriptor,`<br>`RenderPassDescriptor*`<br>`pkRenderPasses, unsigned`<br>`int uiMaxCount, unsigned`<br>`int& uiCountAdded)` |
| 1 | own | `HandleFinalVertexOutputs` | - | `virtual bool`<br>`HandleFinalVertexOutputs(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal, NiMateria` |
| 2 | own | `HandlePreLightTextureApplication` | - | `virtual bool`<br>`HandlePreLightTextureApplication(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixelDesc,`<br>`NiMaterialResource*&`<br>`pkWorldPos,`<br>`NiMaterialResource*&`<br>`pkWorldNormal,` |

Vftable symbol(s): `??_7MS2ShimmerMaterial@@6B@`

## MS2SpotShadowWriteMaterial

**class** · size unknown · bases `NiSpotShadowWriteMaterial` (source) · vftable `0x1431d18b0` · source `src/ms2/client/ms2/material/ms2materials.h:218` · status partial

RTTI `MS2SpotShadowWriteMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `HandlePositionFragment` | - | `virtual bool`<br>`HandlePositionFragment(`<br>`Context& kContext,`<br>`TransformType eTransType,`<br>`NiMaterialResource*&`<br>`pkVertWorldPos,`<br>`NiMaterialResource*&`<br>`pkWorldMatrix)` |

Vftable symbol(s): `??_7MS2SpotShadowWriteMaterial@@6B@`

## MS2StandardMaterial

**class** · size unknown · bases `NiStandardMaterial` (source) · vftable `0x1431c5b30` · source `src/ms2/client/ms2/material/ms2materials.h:17` · status partial

RTTI `MS2StandardMaterial` · flags: size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x540 | `int` | `m_eMaterialType` | GetMaterialType |
| +0x544 | `bool` | `m_bCharacterLighting` | character, skin or<br>hair |
| +0x545 | `bool` | `m_bAlphaBoost` | MS2AlphaBoostMaterial |
| +0x546 | `bool` | `m_bChaos` | MS2Chaos*Material |
| +0x548 | `NiMaterialResource*` | `m_pkDetailOpacity` | detail map alpha,<br>multiplied into the<br>opacity |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `SetupPackingRequirements` | - | `virtual bool`<br>`SetupPackingRequirements(`<br>`NiShader* pkShader,`<br>`NiMaterialDescriptor*`<br>`pkMaterialDescriptor,`<br>`RenderPassDescriptor*`<br>`pkRenderPasses, unsigned`<br>`int uiCount)` |
| 1 | own | `GenerateDescriptor` | - | `virtual bool`<br>`GenerateDescriptor(`<br>`const NiRenderObject*`<br>`pkGeometry, const`<br>`NiPropertyState*`<br>`pkState, const`<br>`NiDynamicEffectState*`<br>`pkEffects,`<br>`NiMaterialDescriptor&`<br>`kMaterialDesc)` |
| 2 | own | `GeneratePixelShadeTree` | - | `virtual bool`<br>`GeneratePixelShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 3 | own | `GenerateShaderDescArray` | - | `virtual ReturnCode`<br>`GenerateShaderDescArray(`<br>`NiMaterialDescriptor*`<br>`pkMaterialDescriptor,`<br>`RenderPassDescriptor*`<br>`pkRenderPasses, unsigned`<br>`int uiMaxCount, unsigned`<br>`int& uiCountAdded)` |
| 4 | own | `HandlePositionFragment` | - | `virtual bool`<br>`HandlePositionFragment(`<br>`Context& kContext,`<br>`TransformType eTransType,`<br>`NiMaterialResource*&`<br>`pkVertWorldPos,`<br>`NiMaterialResource*&`<br>`pkWorldMatrix)` |
| 5 | own | `HandleCalculateFog` | - | `virtual bool`<br>`HandleCalculateFog(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkViewPos, Fog eFogType)` |
| 6 | own | `HandleFinalVertexOutputs` | - | `virtual bool`<br>`HandleFinalVertexOutputs(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal, NiMateria` |
| 7 | own | `HandleVertexLightingAndMaterials` | - | `virtual bool`<br>`HandleVertexLightingAndMaterials(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertexDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal,` |
| 8 | own | `HandlePixelUVSets` | - | `virtual bool`<br>`HandlePixelUVSets(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixelDesc,`<br>`NiMaterialResource**`<br>`ppkUVSets, unsigned int`<br>`uiMaxUVIndex, unsigned`<br>`int& uiNumStand` |
| 9 | own | `HandleDetailMap` | - | `virtual bool`<br>`HandleDetailMap(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkUVSet,`<br>`NiMaterialResource*&`<br>`pkDiffuseColorRes,`<br>`NiMaterialResource*&`<br>`pkSpecularTexAccum)` |
| 10 | own | `HandleCustomMaps` | - | `virtual bool`<br>`HandleCustomMaps(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc, unsigned int&`<br>`uiWhichTexture,`<br>`NiMaterialResource**`<br>`apkUVSets, unsigned int`<br>`uiNumStanda` |
| 11 | own | `HandleEnvMap` | - | `virtual bool`<br>`HandleEnvMap(Context&`<br>`kContext,`<br>`NiStandardMaterial::`<br>`TexEffectType eTexEffect,`<br>`NiMaterialResource*`<br>`pkUVResource,`<br>`NiMaterialResource*&`<br>`pkDiffuseAccum,`<br>`NiMaterialResource` |
| 12 | own | `HandleLighting` | - | `virtual bool`<br>`HandleLighting(Context&`<br>`kContext, NiUInt32`<br>`uiShadowAtlasCells,`<br>`NiUInt32`<br>`uiPSSMWhichLight, bool`<br>`bSliceTransitions, bool`<br>`bSpecular, unsigned int`<br>`uiNumPoint, unsigned int` |
| 13 | own | `HandleMS2Lighting` | - | `virtual bool`<br>`HandleMS2Lighting(`<br>`Context& kContext,`<br>`NiUInt32`<br>`uiShadowAtlasCells,`<br>`NiUInt32`<br>`uiPSSMWhichLight, bool`<br>`bSliceTransitions, bool`<br>`bSpecular, unsigned int`<br>`uiNumPoint, unsigned` |
| 14 | own | `AddLightObject` | - | `virtual bool`<br>`AddLightObject(Context&`<br>`kContext,`<br>`NiShaderConstantMap::`<br>`ObjectMappings eMapping,`<br>`LightType eType, unsigned`<br>`int uiObjectIndex,`<br>`NiMaterialResource*`<br>`pkShadow, NiMaterialRe` |
| 15 | own | `Float4ToFloat3` | - | `virtual bool`<br>`Float4ToFloat3(Context&`<br>`kContext,`<br>`NiMaterialResource*`<br>`pkInput,`<br>`NiMaterialResource*&`<br>`pkOutput)` |
| 16 | own | `HandleMS2Light` | - | `virtual bool`<br>`HandleMS2Light(Context&`<br>`kContext, unsigned int`<br>`uiLight, LightType`<br>`eType, unsigned int`<br>`uiLightByType,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNorm, N` |
| 17 | own | `HandleColorOverride` | - | `virtual bool`<br>`HandleColorOverride(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource**`<br>`apkUVSets,`<br>`NiMaterialResource*&`<br>`pkDiffuseTexAccum)` |
| 18 | own | `ColorOverride` | - | `virtual bool`<br>`ColorOverride(Context&`<br>`kContext,`<br>`NiMaterialResource*`<br>`pkDiffuseTexAccum,`<br>`NiMaterialResource*`<br>`pkControl,`<br>`NiMaterialResource*`<br>`pkColor0,`<br>`NiMaterialResource*`<br>`pkColor1, NiMa` |
| 19 | own | `DecalColorOverride` | - | `virtual bool`<br>`DecalColorOverride(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkDiffuseTexAccum,`<br>`NiMaterialResource*`<br>`pkControl,`<br>`NiMaterialResource*`<br>`pkColor0,`<br>`NiMaterialResource*`<br>`pkColor1,` |
| 20 | own | `InsertTextureSample` | - | `virtual bool`<br>`InsertTextureSample(`<br>`Context& kContext,`<br>`TextureMap eMap,`<br>`NiMaterialResource*`<br>`pkUV, NiMaterialResource*&`<br>`pkResult)` |
| 21 | own | `TransformTexCoord` | - | `virtual bool`<br>`TransformTexCoord(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkUV, NiMaterialResource*`<br>`pkTransform,`<br>`NiMaterialResource*&`<br>`pkResult)` |
| 22 | own | `AlphaBlendColors` | - | `virtual bool`<br>`AlphaBlendColors(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkColor1,`<br>`NiMaterialResource*`<br>`pkColor2,`<br>`NiMaterialResource*`<br>`pkAlpha,`<br>`NiMaterialResource*&`<br>`pkResult)` |
| 23 | own | `HandleColorBoost` | - | `virtual bool`<br>`HandleColorBoost(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*&`<br>`pkDiffuseAccum)` |
| 24 | own | `HandleMS2VertexUVSets` | - | `virtual bool`<br>`HandleMS2VertexUVSets(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialRe` |
| 25 | own | `HandleMS2TextureEffectUVSets` | - | `virtual bool`<br>`HandleMS2TextureEffectUVSets(`<br>`Context& kContext,`<br>`NiMaterialResource**`<br>`apkOutputUVResources,`<br>`size_t stOutputUVMax,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource* pk` |
| 26 | own | `HandleMS2TextureEffectUVSetGen` | - | `virtual bool`<br>`HandleMS2TextureEffectUVSetGen(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNorm,`<br>`NiMaterialResource*`<br>`pkWorldReflection,`<br>`NiShaderAttri` |
| 27 | own | `HandleMS2PostLightTextureA`<br>`pplication` | - | `virtual bool`<br>`HandleMS2PostLightTextureA`<br>`pplication(Context&`<br>`kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*&`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVect` |
| 28 | own | `HandleGlowModifier` | - | `virtual bool`<br>`HandleGlowModifier(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkUVSet,`<br>`NiMaterialResource*&`<br>`pkDiffuseAccum,`<br>`NiMaterialResource*&`<br>`pkSpecularAccum)` |
| 29 | own | `HandleMS2FinalPixelOutputs` | - | `virtual bool`<br>`HandleMS2FinalPixelOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector, NiMater` |
| 30 | own | `HandleChaosRim` | - | `virtual bool`<br>`HandleChaosRim(Context&`<br>`kContext,`<br>`NiMaterialResource*&`<br>`pkColor,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector)` |

Vftable symbol(s): `??_7MS2StandardMaterial@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/bgtransparencymgr.cpp:159`, `src/ms2/client/ms2/charactermeshmerger.cpp:671`, `src/ms2/client/ms2/cubemotionmanager.cpp:87`, `src/ms2/client/ms2/uiugccubepalettedialog.cpp:415`, `src/ms2/client/ms2/util.cpp:120`

## MS2SvrPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectdummy.h:52` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| +0x08 | `CEffectDummy*` | `m_p` |  |

*Other unit-local views:* `src/ms2/placeholder/ms2svrptr.h:14`

## MS2TextureDensityMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d5100` · source `src/ms2/client/ms2/material/ms2materials.h:539` · status partial

RTTI `MS2TextureDensityMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GeneratePixelShadeTree` | - | `virtual bool`<br>`GeneratePixelShadeTree(`<br>`Context& kContext,`<br>`NiGPUProgramDescriptor*`<br>`pkDesc)` |
| 1 | own | `HandleMS2FinalPixelOutputs` | - | `virtual bool`<br>`HandleMS2FinalPixelOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector, NiMater` |

Vftable symbol(s): `??_7MS2TextureDensityMaterial@@6B@`

## MS2TextureDensityProcessor

**class** · size 0xd0 (pin) · bases `NiShaderSortProcessor` (source) · vftable `0x142f27920` · source `src/ms2/client/ms2/ms2texturedensityprocessor.h:32` · status partial

RTTI `MS2TextureDensityProcessor` · TD `0x143a8d758` · 1 RTTI vftables, 6 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiShaderSortProcessor` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiAlphaSortProcessor` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiBackToFrontSortProcessor` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0xb0 | `Unk_DensityTextureMap` | `m_textures` |  |
| +0xc0 | `NiMaterialPtr` | `m_spMaterial` |  |
| +0xc8 | `int` | `m_nMode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetRTTI` | `0x1415120e0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 1 | own | `PreRenderProcessList` | `0x14150cdb0` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142f27920` · subobject +0x0 · 6 slots

COL `0x1432a0990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141511ff0` | `MS2TextureDensityProcessor::`<br>`~MS2TextureDensityProcessor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1415120e0` | `MS2TextureDensityProcessor::GetRTTI` | yes |
| 3 | `0x14150cdb0` | `MS2TextureDensityProcessor::`<br>`PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d2b140` | `NiShaderSortProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2TextureDensityProcessor@@6B@`

## MS2UIMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431d58c0` · source `src/ms2/client/ms2/material/ms2materials.h:568` · status partial

RTTI `MS2UIMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `HandleApplyFog` | - | `virtual bool HandleApplyFog(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc, NiMaterialResource*`<br>`pkUnfoggedColor,`<br>`NiMaterialResource*& pkFogOutput)` |

Vftable symbol(s): `??_7MS2UIMaterial@@6B@`

## MS2UIMaterialNodeLibrary

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/material/ms2materialnodelibrary.h:15` · status stub

flags: size-unknown, no-fields

## MS2VisualTrackerManager

**class** · size 0x328 (pin) · bases `egmVisualTracker::VisualTrackerService`, `TSingleton<MS2VisualTrackerManager>` (source) · vftable `0x142f28408` · source `src/ms2/client/ms2/ms2visualtrackermanager.h:22` · status partial

RTTI `MS2VisualTrackerManager` · TD `0x143a8d790` · 3 RTTI vftables, 29 slots · flags: rtti-vftables

> // ms2visualtrackermanager.h - MS2VisualTrackerManager (RTTI .?AVMS2VisualTrackerManager@@): the game's subclass of the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egmVisualTracker::`<br>`VisualTrackerService` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `ecr::`<br>`IRenderServiceDelegate` | 24 | -1 | 0 | 0 | 64 | - |
| 6 | `TSingleton<class`<br>`MS2VisualTrackerManager>` | 136 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `int` | `m_nPage` | selected page (0 =<br>hidden) |
| +0x94 | `unsigned` | `m_idDebugStringPage` |  |
| +0x98 | `unsigned` | `m_idSystemPage` |  |
| +0x9c | `unsigned` | `m_idDebuggingPage` |  |
| +0xa0 | `unsigned` | `m_idPhysXPage` |  |
| +0xa4 | `float` | `m_fGpuMemoryMB` | graphed as "GPU<br>Memory(MB)" |
| +0xa8 | `VisualTracker*` | `m_pPerformanceChart` |  |
| +0xb0 | `VisualTracker*` | `m_pTimeChart` |  |
| +0xb8 | `VisualTracker*` | `m_pPacketChart` |  |
| +0xc0 | `CDrawDebugStringPtr` | `m_spFps` |  |
| +0xc8 | `CDrawDebugStringPtr` | `m_spFrameTime` |  |
| +0xd0 | `CDrawDebugStringPtr` | `m_spVisObjects` |  |
| +0xd8 | `CDrawDebugStringPtr` | `m_spInstancingGroup` |  |
| +0xe0 | `CDrawDebugStringPtr` | `m_spInstancingGrid` |  |
| +0xe8 | `CDrawDebugStringPtr` | `m_spEffectCount` |  |
| +0xf0 | `CDrawDebugStringPtr` | `m_spInfiniteEffectCount` |  |
| +0xf8 | `CDrawDebugStringPtr` | `m_spActorCount` |  |
| +0x100 | `CDrawDebugStringPtr` | `m_spAssetCount` |  |
| +0x108 | `CDrawDebugStringPtr` | `m_spKfmCacheCount` |  |
| +0x110 | `CDrawDebugStringPtr` | `m_spNifCount` |  |
| +0x118 | `CDrawDebugStringPtr` | `m_spTextureCount` |  |
| +0x120 | `CDrawDebugStringPtr` | `m_spNpcCount` |  |
| +0x128 | `CDrawDebugStringPtr` | `m_spLoadedMap` |  |
| +0x130 | `CDrawDebugStringPtr` | `m_spVertices` |  |
| +0x138 | `CDrawDebugStringPtr` | `m_spTriangles` |  |
| +0x140 | `CDrawDebugStringPtr` | `m_spBlockEntityCount` |  |
| +0x148 | `CDrawDebugStringPtr` | `m_spGameObjectEntityCount` |  |
| +0x150 | `CDrawDebugStringPtr` | `m_spPageFile` |  |
| +0x158 | `CDrawDebugStringPtr` | `m_spSmallObject` |  |
| +0x160 | `CDrawDebugStringPtr` | `m_spGfxSysAlloc` |  |
| +0x168 | `CDrawDebugStringPtr` | `m_spPrivateUsage` |  |
| +0x170 | `CDrawDebugStringPtr` | `m_spEntityCount` |  |
| +0x178 | `CDrawDebugStringPtr` | `m_spSceneGraphCacheCount` |  |
| +0x180 | `CDrawDebugStringPtr` | `m_spUseInstancing` |  |
| +0x188 | `CDrawDebugStringPtr` | `m_spPos` |  |
| +0x190 | `CDrawDebugStringPtr` | `m_spSpeed` |  |
| +0x198 | `CDrawDebugStringPtr` | `m_spAnim` |  |
| +0x1a0 | `CDrawDebugStringPtr` | `m_spEffectOid` |  |
| +0x1a8 | `CDrawDebugStringPtr` | `m_spOsName` |  |
| +0x1b0 | `CDrawDebugStringPtr` | `m_spMemory` |  |
| +0x1b8 | `CDrawDebugStringPtr` | `m_spCpuName` |  |
| +0x1c0 | `CDrawDebugStringPtr` | `m_spGpuName` |  |
| +0x1c8 | `CDrawDebugStringPtr` | `m_spGpuCore` |  |
| +0x1d0 | `CDrawDebugStringPtr` | `m_spGpuMemory` |  |
| +0x1d8 | `CDrawDebugStringPtr` | `m_spGpuAllocMemory` |  |
| +0x1e0 | `CDrawDebugStringPtr` | `m_spNifNotCache` |  |
| +0x1e8 | `CDrawDebugStringPtr` | `m_spNifForceKeep` |  |
| +0x1f0 | `CDrawDebugStringPtr` | `m_spNifMySkill` |  |
| +0x1f8 | `CDrawDebugStringPtr` | `m_spNifOtherSkill` |  |
| +0x200 | `CDrawDebugStringPtr` | `m_spNifNpc` |  |
| +0x208 | `CDrawDebugStringPtr` | `m_spNifDependTime` |  |
| +0x210 | `CDrawDebugStringPtr` | `m_spTexNotCache` |  |
| +0x218 | `CDrawDebugStringPtr` | `m_spTexForceKeep` |  |
| +0x220 | `CDrawDebugStringPtr` | `m_spTexMySkill` |  |
| +0x228 | `CDrawDebugStringPtr` | `m_spTexOtherSkill` |  |
| +0x230 | `CDrawDebugStringPtr` | `m_spTexNpc` |  |
| +0x238 | `CDrawDebugStringPtr` | `m_spTexDependTime` |  |
| +0x240 | `CDrawDebugStringPtr` | `m_spPhysXMem` |  |
| +0x248 | `CDrawDebugStringPtr` | `m_spPx0AwakeGroups` |  |
| +0x250 | `CDrawDebugStringPtr` | `m_spPx0Actors` | (never updated: OnTick<br>writes scene 0's<br>actors to<br>m_spPx1Actors) |
| +0x258 | `CDrawDebugStringPtr` | `m_spPx0DynamicActors` |  |
| +0x260 | `CDrawDebugStringPtr` | `m_spPx0DynamicShapes` |  |
| +0x268 | `CDrawDebugStringPtr` | `m_spPx0Joints` |  |
| +0x270 | `CDrawDebugStringPtr` | `m_spPx0Contacts` |  |
| +0x278 | `CDrawDebugStringPtr` | `m_spPx0Pairs` |  |
| +0x280 | `CDrawDebugStringPtr` | `m_spPx0AxisConstraints` |  |
| +0x288 | `CDrawDebugStringPtr` | `m_spPx0SolverBodies` |  |
| +0x290 | `CDrawDebugStringPtr` | `m_spPx0StaticShapes` |  |
| +0x298 | `CDrawDebugStringPtr` | `m_spPx1AwakeGroups` |  |
| +0x2a0 | `CDrawDebugStringPtr` | `m_spPx1Actors` |  |
| +0x2a8 | `CDrawDebugStringPtr` | `m_spPx1DynamicActors` |  |
| +0x2b0 | `CDrawDebugStringPtr` | `m_spPx1DynamicShapes` |  |
| +0x2b8 | `CDrawDebugStringPtr` | `m_spPx1Joints` |  |
| +0x2c0 | `CDrawDebugStringPtr` | `m_spPx1Contacts` |  |
| +0x2c8 | `CDrawDebugStringPtr` | `m_spPx1Pairs` |  |
| +0x2d0 | `CDrawDebugStringPtr` | `m_spPx1AxisConstraints` |  |
| +0x2d8 | `CDrawDebugStringPtr` | `m_spPx1SolverBodies` |  |
| +0x2e0 | `CDrawDebugStringPtr` | `m_spPx1StaticShapes` |  |
| +0x2e8 | `CDrawDebugStringPtr` | `m_spSortLabel[7]` | one line per sort<br>category |
| +0x320 | `CDrawDebugStringPtr` | `m_spFlatModelCount` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2VisualTrackerManager` | `0x141515e80` | `virtual`<br>`~MS2VisualTrackerManager(`<br>`)` |
| 1 | own | `OnInit` | `0x141516490` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 2 | own | `OnTick` | `0x141516580` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 3 | own | `ToggleShowTrackers` | `0x141517ea0` | `virtual void`<br>`ToggleShowTrackers()` |
| 4 | own | `OnShutdown` | `0x141517f40` | `virtual efd::`<br>`AsyncResult`<br>`OnShutdown()` |
| 5 | own | `CreateVisualTrackers` | `0x141518590` | `virtual bool`<br>`CreateVisualTrackers(`<br>`)` |

### Vftable `0x142f28318` · subobject +0x0 · 18 slots

COL `0x1432a0a38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14151e690` | `egmVisualTracker::VisualTrackerService::`<br>`DeleteThis` | - |
| 1 | `0x14151e910` | `egmVisualTracker::VisualTrackerService::`<br>`IncRefCount` | - |
| 2 | `0x14151e650` | `egmVisualTracker::VisualTrackerService::`<br>`DecRefCount` | - |
| 3 | `0x14151e8a0` | `egmVisualTracker::VisualTrackerService::`<br>`GetRefCount` | - |
| 4 | `0x14151eac0` | `egmVisualTracker::VisualTrackerService::`<br>`TypeCast` | - |
| 5 | `0x14151ea70` | `egmVisualTracker::VisualTrackerService::`<br>`TypeCast` | - |
| 6 | `0x14151e7b0` | `egmVisualTracker::VisualTrackerService::`<br>`GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14151e490` | `MS2VisualTrackerManager::`<br>`~MS2VisualTrackerManager` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1422a7bb0` | `egmVisualTracker::VisualTrackerService::`<br>`OnPreInit` | - |
| 12 | `0x141516490` | `MS2VisualTrackerManager::OnInit` | yes |
| 13 | `0x141516580` | `MS2VisualTrackerManager::OnTick` | yes |
| 14 | `0x141517f40` | `MS2VisualTrackerManager::OnShutdown` | yes |
| 15 | `0x1422a6d80` | `egmVisualTracker::VisualTrackerService::`<br>`GetDisplayName` | - |
| 16 | `0x141517ea0` | `MS2VisualTrackerManager::ToggleShowTrackers` | yes |
| 17 | `0x141518590` | `MS2VisualTrackerManager::`<br>`CreateVisualTrackers` | yes |

### Vftable `0x142f283b0` · subobject +0x18 · 10 slots

COL `0x1432a0bc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14151e230` | `MS2VisualTrackerManager::`<br>`~MS2VisualTrackerManager` | yes |
| 1 | `0x14200e3b0` | `ecr::IRenderServiceDelegate::OnSurfaceAdded` | - |
| 2 | `0x14200e3e0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceRecreated` | - |
| 3 | `0x1422a7d00` | `egmVisualTracker::VisualTrackerService::`<br>`OnSurfaceRemoved` | - |
| 4 | `0x14200e3d0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfacePreDraw` | - |
| 5 | `0x14200e3c0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfacePostDraw` | - |
| 6 | `0x14200e3a0` | `ecr::IRenderServiceDelegate::`<br>`OnSurfaceActiveChanged` | - |
| 7 | `0x1422a7bf0` | `egmVisualTracker::VisualTrackerService::`<br>`OnRenderServiceShutdown` | - |
| 8 | `0x14200e380` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityAdded` | - |
| 9 | `0x14200e390` | `ecr::IRenderServiceDelegate::`<br>`OnRenderedEntityRemoved` | - |

### Vftable `0x142f28408` · subobject +0x88 · 1 slots

COL `0x1432a0bf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14151e23c` | `MS2VisualTrackerManager::`<br>`~MS2VisualTrackerManager` | yes |

Vftable symbol(s): `??_7MS2VisualTrackerManager@@6B@`, `??_7MS2VisualTrackerManager@@6BISystemService@efd@@@`, `??_7MS2VisualTrackerManager@@6BIRenderServiceDelegate@ecr@@@`

## MultiSceneUpdater

**class** · size 0x20 (pin) · bases `TSingleton<MultiSceneUpdater>` (source) · vftable `0x142e340e8` · source `src/ms2/client/ms2/multisceneupdater.h:37` · status partial

RTTI `MultiSceneUpdater` · TD `0x143a77700` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // multisceneupdater.h - MultiSceneUpdater (RTTI .?AVMultiSceneUpdater@@): a pool of worker threads that each run an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`MultiSceneUpdater>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `float` | `s_fTime` |  |
| static | `SceneUpdateCallback` | `s_pfnCallback` |  |
| static | `void*` | `s_pCallbackContext` |  |
| +0x08 | `UpdateSceneTProc*` | `m_pProcs` | , array of m_nThreads<br>(count stored in front) |
| +0x10 | `efd::LoopedThread**` | `m_ppThreads` |  |
| +0x18 | `unsigned int` | `m_nThreads` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MultiSceneUpdater` | `0x140d9e770` | `virtual`<br>`~MultiSceneUpdater()` |

### Vftable `0x142e340e8` · subobject +0x0 · 1 slots

COL `0x143272a18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d9edd0` | `MultiSceneUpdater::~MultiSceneUpdater` | yes |

Vftable symbol(s): `??_7MultiSceneUpdater@@6B@`

## MusicData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundeventmgr.h:182` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nId` |  |
| - | `unsigned` | `m_nPriority` |  |

## MyPC

**class** · size 0x1808 (pin) · bases `PC`, `IMessageListener` (source) · vftable `0x142f2a460` · source `src/ms2/client/ms2/mypc.h:103` · status partial

RTTI `MyPC` · TD `0x143a8da10` · 3 RTTI vftables, 154 slots · flags: offsets-incomplete, rtti-vftables

> // mypc.h - MyPC (efd RTTI "MyPC", class id 0x06200004): the local player's character actor. Derives PC and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PC` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `PCBase` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `IMessageListener` | 4832 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x12e8 | `StateLocalController` | `m_kStateCtl` |  |
| +0x1338 | `Unk_MyPCActionKeys` | `m_kActionKeys` |  |
| +0x13d8 | `CSkillSystem` | `m_kSkillSystem` |  |
| +0x15c8 | `CGetExp*` | `m_pGetExp` | (created on the first<br>exp gain) |
| +0x15d0 | `int` | `m_n15d0` | = 0x7fffffff |
| +0x15d4 | `bool` | `m_b15d4` |  |
| +0x15d5 | `bool` | `m_b15d5` | (set by vfunc_110) |
| +0x15d6 | `bool` | `m_b15d6` |  |
| +0x15d8 | `int` | `m_n15d8` | (vfunc_22: not at the<br>origin) |
| - | `int` | `m_n15dc` |  |
| +0x15e0 | `int` | `m_n15e0` |  |
| +0x15e4 | `int` | `m_n15e4` |  |
| +0x15e8 | `int` | `m_bMapDirty` | (set when a counted<br>entry changes) |
| +0x15ec | `int` | `m_n15ec` |  |
| +0x15f0 | `int` | `m_n15f0` |  |
| +0x15f8 | `std::set<unsigned>` | `m_set15f8` |  |
| +0x1608 | `MS2Ptr<`<br>`Unk_PCBaseComp_b18>` | `m_sp1608` |  |
| +0x1618 | `MS2Ptr<`<br>`UserUGCMapInfo>` | `m_sp1618` |  |
| +0x1628 | `MS2Ptr<`<br>`CHomePrivilege>` | `m_spHomePrivilege` |  |
| +0x1638 | `PCBase*` | `m_pObserved` | the observed actor |
| +0x1640 | `int` | `m_n1640` |  |
| +0x1644 | `int` | `m_n1644` |  |
| +0x1648 | `__int64` | `m_n1648` |  |
| +0x1650 | `ATL::CAtlList<`<br>`__int64>` | `m_list1650` |  |
| +0x1680 | `ATL::CAtlList<`<br>`__int64>` | `m_list1680` |  |
| +0x16b0 | `ATL::CAtlMap<`<br>`Unk_MyPCLapenSlot,`<br>`unsigned int>` | `m_map16b0` | slot -> item id |
| +0x16f8 | `ATL::CAtlMap<`<br>`unsigned int, unsigned`<br>`int>` | `m_map16f8` | item id -> equipped<br>count |
| +0x1740 | `ATL::CAtlMap<`<br>`unsigned int, unsigned`<br>`short>` | `m_map1740` | item group -> highest<br>grade |
| +0x1788 | `Unk_CloneTimer` | `m_timer1788` |  |
| +0x1790 | `Vector3` | `m_pos1790` |  |
| +0x179c | `int` | `m_n179c` |  |
| +0x17a0 | `Unk_MyPCPortalMove` | `m_kPortalMove` |  |
| +0x17c0 | `ATL::CAtlMap<`<br>`Unk_MyPCLapenSlot,`<br>`DWORD>` | `m_map17c0` | slot -> tick of the<br>last change |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MyPC` | `0x141520ab0` | `virtual ~MyPC()` |
| 1 | own | `OnMessage` | `0x141520cc0` | `virtual int OnMessage(`<br>`UISwfEntity* pSender, UIMsg*`<br>`pMsg)` |
| 10 | own | `vfunc_10` | `0x141521430` | `virtual int vfunc_10()` |
| 12 | own | `vfunc_12` | `0x141521560` | `virtual void vfunc_12()` |
| 14 | own | `vfunc_14` | `0x141521630` | `virtual void vfunc_14()` |
| 22 | own | `vfunc_22` | `0x1415213b0` | `virtual void vfunc_22(efd::`<br>`Point3 kPos)` |
| 47 | own | `vfunc_47` | `0x141531410` | `virtual void vfunc_47(bool b)` |
| 49 | own | `vfunc_49` | `0x141531310` | `virtual void vfunc_49()` |
| 53 | own | `vfunc_53` | `0x141530950` | `virtual void vfunc_53(float f)` |
| 55 | own | `vfunc_55` | `0x141531450` | `virtual bool vfunc_55(float a,`<br>`float b)` |
| 56 | own | `vfunc_56` | `0x141531430` | `virtual bool vfunc_56(float f)` |
| 58 | own | `vfunc_58` | `0x141522cc0` | `virtual int vfunc_58()` |
| 59 | own | `vfunc_59` | `0x141522c60` | `virtual void vfunc_59(int`<br>`nState, StateData* pData, int`<br>`nSub, int bForce)` |
| 63 | own | `vfunc_63` | `0x141521670` | `virtual int vfunc_63()` |
| 66 | own | `vfunc_66` | `0x1415216c0` | `virtual void vfunc_66(int n)` |
| 67 | own | `vfunc_67` | `0x141522ce0` | `virtual void vfunc_67(efd::`<br>`Point3* pDir, efd::Point3*`<br>`pSide)` |
| 80 | own | `vfunc_80` | `0x141523390` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a58> vfunc_80()` |
| 81 | own | `vfunc_81` | `0x141523480` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a68> vfunc_81()` |
| 83 | own | `vfunc_83` | `0x141523570` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a88> vfunc_83()` |
| 86 | own | `vfunc_86` | `0x141523630` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_ab8> vfunc_86()` |
| 88 | own | `vfunc_88` | `0x141523670` | `virtual UISwfEntity* vfunc_88()` |
| 90 | own | `vfunc_90` | `0x141521760` | `virtual void vfunc_90(void* p)` |
| 91 | own | `vfunc_91` | `0x1415219a0` | `virtual void vfunc_91(void* p)` |
| 94 | own | `vfunc_94` | `0x141523010` | `virtual void vfunc_94(int n)` |
| 102 | own | `vfunc_102` | `0x141521fc0` | `virtual bool vfunc_102(MS2Ptr<`<br>`CSkillRecord> skill)` |
| 104 | own | `vfunc_104` | `0x1415219d0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_b18> vfunc_104(`<br>`bool a, bool b, bool c)` |
| 108 | own | `vfunc_108` | `0x141521650` | `virtual int vfunc_108()` |
| 110 | own | `vfunc_110` | `0x1415216a0` | `virtual void vfunc_110()` |
| 112 | own | `vfunc_112` | `0x1415231f0` | `virtual void vfunc_112(void* p,`<br>`int n)` |
| 113 | own | `vfunc_113` | `0x1415232d0` | `virtual void vfunc_113(void* p)` |
| 120 | own | `vfunc_120` | `0x14152c460` | `virtual void vfunc_120(MS2Ptr<`<br>`RideOnAction> spAction)` |
| 121 | own | `vfunc_121` | `0x14152c670` | `virtual void vfunc_121(MS2Ptr<`<br>`RideOffAction> spAction)` |
| 125 | own | `vfunc_125` | `0x141522d40` | `virtual void vfunc_125(MS2Ptr<`<br>`Unk_PCArg125> p)` |
| 127 | own | `vfunc_127` | `0x141522eb0` | `virtual void vfunc_127(CItem*`<br>`pItem, int n)` |
| 128 | own | `vfunc_128` | `0x141522f60` | `virtual void vfunc_128(CItem*`<br>`pItem, int n)` |
| 134 | own | `vfunc_134` | `0x141523ae0` | `virtual CStringW vfunc_134()` |
| 135 | own | `vfunc_135` | `0x1415238d0` | `virtual void vfunc_135(int a,`<br>`int b, void* p)` |
| 137 | own | `vfunc_137` | `0x141523720` | `virtual int vfunc_137()` |
| 144 | own | `vfunc_144` | `0x1415313f0` | `virtual void vfunc_144()` |
| 146 | own | `vfunc_146` | `0x141523b70` | `virtual bool vfunc_146()` |

### Vftable `0x142f29f88` · subobject +0x0 · 147 slots

COL `0x1432a0ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x141536af0` | `MyPC::TypeCast` | - |
| 5 | `0x141536aa0` | `MyPC::TypeCast` | - |
| 6 | `0x141533e60` | `MyPC::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141533430` | `MyPC::~MyPC` | yes |
| 9 | `0x141651300` | `PC::vfunc_9` | yes |
| 10 | `0x141521430` | `MyPC::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x141521560` | `MyPC::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x141521630` | `MyPC::vfunc_14` | yes |
| 15 | `0x141651d00` | `PC::vfunc_15` | yes |
| 16 | `0x141651d40` | `PC::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x1415213b0` | `MyPC::vfunc_22` | yes |
| 23 | `0x14165c320` | `PC::vfunc_23` | yes |
| 24 | `0x141536690` | `MyPC::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14166bd70` | `PCBase::vfunc_26` | yes |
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
| 47 | `0x141531410` | `MyPC::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x141531310` | `MyPC::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x141651d80` | `PC::vfunc_52` | yes |
| 53 | `0x141530950` | `MyPC::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x141531450` | `MyPC::vfunc_55` | yes |
| 56 | `0x141531430` | `MyPC::vfunc_56` | yes |
| 57 | `0x141653ce0` | `PC::vfunc_57` | yes |
| 58 | `0x141522cc0` | `MyPC::vfunc_58` | yes |
| 59 | `0x141522c60` | `MyPC::vfunc_59` | yes |
| 60 | `0x141658a30` | `PC::vfunc_60` | yes |
| 61 | `0x141658b80` | `PC::vfunc_61` | yes |
| 62 | `0x141658c40` | `PC::vfunc_62` | yes |
| 63 | `0x141521670` | `MyPC::vfunc_63` | yes |
| 64 | `0x141654840` | `PC::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x1415216c0` | `MyPC::vfunc_66` | yes |
| 67 | `0x141522ce0` | `MyPC::vfunc_67` | yes |
| 68 | `0x14166e100` | `PCBase::vfunc_68` | yes |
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
| 80 | `0x141523390` | `MyPC::vfunc_80` | yes |
| 81 | `0x141523480` | `MyPC::vfunc_81` | yes |
| 82 | `0x141657100` | `PC::vfunc_82` | yes |
| 83 | `0x141523570` | `MyPC::vfunc_83` | yes |
| 84 | `0x1416572b0` | `PC::vfunc_84` | yes |
| 85 | `0x1416573b0` | `PC::vfunc_85` | yes |
| 86 | `0x141523630` | `MyPC::vfunc_86` | yes |
| 87 | `0x1416575b0` | `PC::vfunc_87` | yes |
| 88 | `0x141523670` | `MyPC::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141521760` | `MyPC::vfunc_90` | yes |
| 91 | `0x1415219a0` | `MyPC::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141523010` | `MyPC::vfunc_94` | yes |
| 95 | `0x14165e4a0` | `PC::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141654850` | `PC::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141521fc0` | `MyPC::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1415219d0` | `MyPC::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x14165f720` | `PC::vfunc_107` | yes |
| 108 | `0x141521650` | `MyPC::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x1415216a0` | `MyPC::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x1415231f0` | `MyPC::vfunc_112` | yes |
| 113 | `0x1415232d0` | `MyPC::vfunc_113` | yes |
| 114 | `0x14165c4e0` | `PC::vfunc_114` | yes |
| 115 | `0x14165e500` | `PC::vfunc_115` | yes |
| 116 | `0x14165ebe0` | `PC::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x141655a30` | `PC::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x14152c460` | `MyPC::vfunc_120` | yes |
| 121 | `0x14152c670` | `MyPC::vfunc_121` | yes |
| 122 | `0x14165f5d0` | `PC::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x141653840` | `PC::vfunc_124` | yes |
| 125 | `0x141522d40` | `MyPC::vfunc_125` | yes |
| 126 | `0x141655230` | `PC::vfunc_126` | yes |
| 127 | `0x141522eb0` | `MyPC::vfunc_127` | yes |
| 128 | `0x141522f60` | `MyPC::vfunc_128` | yes |
| 129 | `0x141656ba0` | `PC::vfunc_129` | yes |
| 130 | `0x141656c00` | `PC::vfunc_130` | yes |
| 131 | `0x141657820` | `PC::vfunc_131` | yes |
| 132 | `0x141657e20` | `PC::vfunc_132` | yes |
| 133 | `0x141657dc0` | `PC::vfunc_133` | yes |
| 134 | `0x141523ae0` | `MyPC::vfunc_134` | yes |
| 135 | `0x1415238d0` | `MyPC::vfunc_135` | yes |
| 136 | `0x14165c240` | `PC::vfunc_136` | yes |
| 137 | `0x141523720` | `MyPC::vfunc_137` | yes |
| 138 | `0x14165f050` | `PC::vfunc_138` | yes |
| 139 | `0x14165efa0` | `PC::vfunc_139` | yes |
| 140 | `0x1416600c0` | `PC::vfunc_140` | yes |
| 141 | `0x141660100` | `PC::vfunc_141` | yes |
| 142 | `0x141660740` | `PC::vfunc_142` | yes |
| 143 | `0x141660920` | `PC::vfunc_143` | yes |
| 144 | `0x1415313f0` | `MyPC::vfunc_144` | yes |
| 145 | `0x141661be0` | `PC::vfunc_145` | yes |
| 146 | `0x141523b70` | `MyPC::vfunc_146` | yes |

### Vftable `0x142f2a428` · subobject +0x8 · 6 slots

COL `0x1432a0fc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415333dc` | `MyPC::~MyPC` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

### Vftable `0x142f2a460` · subobject +0x12e0 · 1 slots

COL `0x1432a0ff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141520cc0` | `MyPC::OnMessage` | yes |

Vftable symbol(s): `??_7MyPC@@6B@`, `??_7MyPC@@6BIBase@efd@@@`, `??_7MyPC@@6BCallbackObject@NiActorManager@@@`

*Other unit-local views:* `src/ms2/client/ms2/uiquestnavigation.cpp:39`, `src/ms2/client/ms2/uirevivaldialog.cpp:54`, `src/ms2/placeholder/mypc.h:22`

## NiDX9Renderer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundservice.cpp:92` · status partial

TD `0x143a77490` · flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const class NiRTTI` | `ms_RTTI` | C3: was DAT_143d6eb58 |

*Other unit-local views:* `src/ms2/client/ms2/uiloadingprogress.cpp:43`, `src/ms2/unnamed/unit_141448b90.cpp:42`

## NiDX9RendererStatics

**struct** · size unknown · bases `NiDX9Renderer` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:217` · status partial

flags: unit-local-view, size-unknown

## NifAnimationInfo

**class** · size 0x80 (pin) · bases `NiRefObject` (source) · vftable `0x142f2c308` · source `src/ms2/client/ms2/nifanimationservice.h:31` · status full

RTTI `NifAnimationInfo` · TD `0x143a8dbd0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `float` | `m_fStartTime` | (lowest controller begin<br>key time) |
| +0x14 | `float` | `m_fEndTime` | (highest controller end<br>key time) |
| +0x18 | `Timer` | `m_timer` |  |
| +0x50 | `NiNodePtr` | `m_spClone` |  |
| +0x58 | `NiNodePtr` | `m_spOriginal` |  |
| +0x60 | `ATL::CAtlArray<`<br>`NiAVObjectPtr>` | `m_aChildren` |  |

### Vftable `0x142f2c308` · subobject +0x0 · 2 slots

COL `0x1432a13a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415464e0` | `NifAnimationInfo::~NifAnimationInfo` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7NifAnimationInfo@@6B@`

## NiFogPropertyStatics

**struct** · size unknown · bases `NiFogProperty` (source) · vftable unknown · source `src/ms2/client/ms2/applyeffect.cpp:559` · status partial

flags: unit-local-view, size-unknown

## NiNode

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/tooltreenodesdialog.cpp:23` · status partial

TD `0x143a68b20` · flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141753550.cpp:54`, `src/ms2/unnamed/unit_141851fd0.cpp:36`

## NiPhysXD6JointDesc

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ponytailphysxhelper.cpp:146` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

## NiRendererStatics

**struct** · size unknown · bases `NiRenderer` (source) · vftable unknown · source `src/ms2/client/ms2/alphacomponent.cpp:73` · status partial

flags: unit-local-view, size-unknown

## NiShadowManagerStatics

**struct** · size unknown · bases `NiShadowManager` (source) · vftable unknown · source `src/ms2/client/ms2/ms2renderservice.cpp:252` · status partial

flags: unit-local-view, size-unknown

## NiTextureSearchPath

**class** · size 0x330 (pin) · bases `efd::MemObject` (source) · vftable unknown · source `src/ms2/client/ms2/ms2searchtexturepath.h:18` · status partial

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `unsigned int` | `m_uiNextPath` |  |
| +0x0c | `char` | `m_acFilePath[260]` |  |
| +0x110 | `char` | `m_acReferencePath[260]` |  |
| - | `int` | `m_pad_214` |  |
| - | `void*` | `m_pad_218[35]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NiTextureSearchPath` | - | `virtual`<br>`~NiTextureSearchPath()` |
| 1 | own | `Reset` | - | `virtual void Reset()` |
| 2 | own | `GetNextSearchPath` | - | `virtual bool`<br>`GetNextSearchPath(char*`<br>`pcPath, unsigned int`<br>`uiStringLen)` |

## NiTexturingProperty

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2materialswapprocessor.cpp:37` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `class` | `Map` |  |

## NotifyActiveMyCodiTab

**class** · size 0x28 (pin) · bases `NotifyObject` (source) · vftable `0x142f5fb88` · source `src/ms2/client/ms2/scenestategame.cpp:8589` · status partial

RTTI `NotifyActiveMyCodiTab` · TD `0x143a94db0` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nStart` |  |
| +0x20 | `__int64` | `m_nEnd` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyActiveMyCodiTab` | - | `virtual`<br>`~NotifyActiveMyCodiTab(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x140db4cd0` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142f5fb88` · subobject +0x0 · 2 slots

COL `0x1432b3288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141747810` | `NotifyActiveMyCodiTab::~NotifyActiveMyCodiTab` | yes |
| 1 | `0x140db4cd0` | `NotifyActiveMyCodiTab::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyActiveMyCodiTab@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:113`

## NotifyAddInteract

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e36280` · source `src/ms2/client/ms2/notifychangebuff.h:71` · status partial

RTTI `NotifyAddInteract` · TD `0x143a77a00` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `void*` | `m_pObj` | the field object |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db49b0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e36280` · subobject +0x0 · 2 slots

COL `0x1432731c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db5830` | `NotifyAddInteract::~NotifyAddInteract` | - |
| 1 | `0x140db49b0` | `NotifyAddInteract::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyAddInteract@@6B@`

## NotifyAddLiftable

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e36298` · source `src/ms2/client/ms2/notifychangebuff.h:81` · status partial

RTTI `NotifyAddLiftable` · TD `0x143a77a28` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `void*` | `m_pObj` | the field object |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4a60` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e36298` · subobject +0x0 · 2 slots

COL `0x143273258` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db5870` | `NotifyAddLiftable::~NotifyAddLiftable` | - |
| 1 | `0x140db4a60` | `NotifyAddLiftable::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyAddLiftable@@6B@`

## NotifyAddNpc

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e36250` · source `src/ms2/client/ms2/notifychangebuff.h:51` · status partial

RTTI `NotifyAddNpc` · TD `0x143a779b0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<Unk_SSGNpc>` | `m_spNpc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4810` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e36250` · subobject +0x0 · 2 slots

COL `0x1432730a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db58b0` | `NotifyAddNpc::~NotifyAddNpc` | - |
| 1 | `0x140db4810` | `NotifyAddNpc::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyAddNpc@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:3521`

## NotifyAddPortal

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e362b0` · source `src/ms2/client/ms2/notifychangebuff.h:91` · status partial

RTTI `NotifyAddPortal` · TD `0x143a77a50` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `void*` | `m_pObj` | the field object |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4b10` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e362b0` · subobject +0x0 · 2 slots

COL `0x1432732e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db58f0` | `NotifyAddPortal::~NotifyAddPortal` | - |
| 1 | `0x140db4b10` | `NotifyAddPortal::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyAddPortal@@6B@`

## NotifyBlindTarget

**class** · size 0x30 (pin) · bases `NotifyObject` (source) · vftable `0x142e69198` · source `src/ms2/client/ms2/uitencentuserreportdialog.cpp:138` · status partial

RTTI `NotifyBlindTarget` · TD `0x143a6f1e0` · 1 RTTI vftables, 2 slots · flags: unit-local-view, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_kind` |  |
| - | `Unk_ReportTarget` | `m_target` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyBlindTarget` | - | `virtual`<br>`~NotifyBlindTarget() =`<br>`default` |
| 1 | own | `GetTypeName` | `0x140db54c0` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142e69198` · subobject +0x0 · 2 slots

COL `0x14327d3c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ede740` | `NotifyBlindTarget::~NotifyBlindTarget` | yes |
| 1 | `0x140db54c0` | `NotifyBlindTarget::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyBlindTarget@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:184`, `src/ms2/client/ms2/uireportdialog.cpp:49`

## NotifyChangeBuff

**class** · size 0x38 (pin) · bases `NotifyObject` (source) · vftable `0x142e36238` · source `src/ms2/client/ms2/notifychangebuff.h:36` · status partial

RTTI `NotifyChangeBuff` · TD `0x143a74360` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` |  |
| +0x1c | `unsigned short` | `m_nSubId` |  |
| +0x20 | `int` | `m_bAdded` |  |
| +0x28 | `MS2Ptr<AdditionalCli>` | `m_spCli` | the buff record |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db46d0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e36238` · subobject +0x0 · 2 slots

COL `0x143273018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db5930` | `NotifyChangeBuff::~NotifyChangeBuff` | - |
| 1 | `0x140db46d0` | `NotifyChangeBuff::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeBuff@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:7575`

## NotifyChangeEnableFeature

**class** · size unknown · bases `NotifyObject` (source) · vftable unknown · source `src/ms2/client/ms2/notifychangebuff.h:200` · status partial

flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |

## NotifyChangeEquipment

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e362f8` · source `src/ms2/client/ms2/notifychangebuff.h:128` · status partial

RTTI `NotifyChangeEquipment` · TD `0x143a77ac8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PCBase*` | `m_pc` | the player the change applies to |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4ea0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e362f8` · subobject +0x0 · 2 slots

COL `0x143273498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db5970` | `NotifyChangeEquipment::~NotifyChangeEquipment` | - |
| 1 | `0x140db4ea0` | `NotifyChangeEquipment::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeEquipment@@6B@`

*Other unit-local views:* `src/ms2/placeholder/notifychange.h:18`

## NotifyChangeGameOptionInput

**class** · size 0x20 (scan) · bases `NotifyObject` (source) · vftable `0x142ec88f0` · source `src/ms2/client/ms2/notifychangebuff.h:189` · status partial

RTTI `NotifyChangeGameOptionInput` · TD `0x143a84f18` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nOption` | the option tab id (9..13) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db5580` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142ec88f0` · subobject +0x0 · 2 slots

COL `0x14328db18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141254150` | `NotifyChangeGameOptionInput::`<br>`~NotifyChangeGameOptionInput` | - |
| 1 | `0x140db5580` | `NotifyChangeGameOptionInput::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeGameOptionInput@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_14134fc90.cpp:82`

## NotifyChangeJob

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e362e0` · source `src/ms2/client/ms2/notifychangebuff.h:118` · status partial

RTTI `NotifyChangeJob` · TD `0x143a77aa0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PCBase*` | `m_pc` | the player the change applies to |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4df0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e362e0` · subobject +0x0 · 2 slots

COL `0x143273408` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db59b0` | `NotifyChangeJob::~NotifyChangeJob` | - |
| 1 | `0x140db4df0` | `NotifyChangeJob::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeJob@@6B@`

*Other unit-local views:* `src/ms2/placeholder/notifychange.h:9`

## NotifyChangeLevel

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e36310` · source `src/ms2/client/ms2/notifychangebuff.h:138` · status partial

RTTI `NotifyChangeLevel` · TD `0x143a77af8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PCBase*` | `m_pc` | the player the change applies to |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4f50` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e36310` · subobject +0x0 · 2 slots

COL `0x143273528` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db59f0` | `NotifyChangeLevel::~NotifyChangeLevel` | - |
| 1 | `0x140db4f50` | `NotifyChangeLevel::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeLevel@@6B@`

*Other unit-local views:* `src/ms2/placeholder/notifychange.h:28`

## NotifyChangeMyJob

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142f5fb40` · source `src/ms2/client/ms2/scenestategame.cpp:7436` · status partial

RTTI `NotifyChangeMyJob` · TD `0x143a94d88` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MyPC*` | `m_pMyPC` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyChangeMyJob` | - | `virtual`<br>`~NotifyChangeMyJob() =`<br>`default` |
| 1 | own | `GetTypeName` | `0x140db4370` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142f5fb40` · subobject +0x0 · 2 slots

COL `0x1432b30d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141747850` | `NotifyChangeMyJob::~NotifyChangeMyJob` | yes |
| 1 | `0x140db4370` | `NotifyChangeMyJob::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeMyJob@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:297`

## NotifyChangeMyLevel

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142f5fb58` · source `src/ms2/client/ms2/scenestategame.cpp:9494` · status partial

RTTI `NotifyChangeMyLevel` · TD `0x143a74530` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned short` | `m_nLevel` |  |
| +0x1a | `unsigned short` | `m_nOldLevel` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyChangeMyLevel` | - | `virtual`<br>`~NotifyChangeMyLevel(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x140db43d0` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142f5fb58` · subobject +0x0 · 2 slots

COL `0x1432b3168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141747890` | `NotifyChangeMyLevel::~NotifyChangeMyLevel` | yes |
| 1 | `0x140db43d0` | `NotifyChangeMyLevel::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeMyLevel@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/gameeventcli.cpp:1129`, `src/ms2/client/ms2/uicharacterabilitydialog.cpp:109`, `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:298`

## NotifyChangeMyPC

**class** · size 0x18 (pin) · bases `NotifyObject` (source) · vftable `0x142fe1348` · source `src/ms2/client/ms2/uiserverlistdialog.cpp:203` · status partial

RTTI `NotifyChangeMyPC` · TD `0x143a9ca90` · 1 RTTI vftables, 2 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db45b0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142fe1348` · subobject +0x0 · 2 slots

COL `0x1432c8560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ad5ff0` | `NotifyChangeMyPC::~NotifyChangeMyPC` | - |
| 1 | `0x140db45b0` | `NotifyChangeMyPC::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeMyPC@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:302`

## NotifyChangePcRidee

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e36340` · source `src/ms2/client/ms2/notifychangebuff.h:160` · status partial

RTTI `NotifyChangePcRidee` · TD `0x143a77b48` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PCBase*` | `m_pc` | the player the change applies to |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db5110` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e36340` · subobject +0x0 · 2 slots

COL `0x143273648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db5a30` | `NotifyChangePcRidee::~NotifyChangePcRidee` | - |
| 1 | `0x140db5110` | `NotifyChangePcRidee::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangePcRidee@@6B@`

*Other unit-local views:* `src/ms2/placeholder/notifychange.h:46`

## NotifyChangeTitle

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e36328` · source `src/ms2/client/ms2/notifychangebuff.h:148` · status partial

RTTI `NotifyChangeTitle` · TD `0x143a77b20` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PCBase*` | `m_pc` | the player the change applies to |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db5000` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e36328` · subobject +0x0 · 2 slots

COL `0x1432735b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db5a70` | `NotifyChangeTitle::~NotifyChangeTitle` | - |
| 1 | `0x140db5000` | `NotifyChangeTitle::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeTitle@@6B@`

*Other unit-local views:* `src/ms2/placeholder/notifychange.h:37`

## NotifyChangeUIBuildingCount

**class** · size 0x20 (scan) · bases `NotifyObject` (source) · vftable `0x142eb3a28` · source `src/ms2/client/ms2/cubemapinformationservice_tail15.cpp:345` · status partial

RTTI `NotifyChangeUIBuildingCount` · TD `0x143a82ab0` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nBuilding` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyChangeUIBuildingCount` | `0x141125fa0` | `virtual`<br>`~NotifyChangeUIBuildingCount(`<br>`) = default` |
| 1 | own | `GetTypeName` | `0x140db55e0` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142eb3a28` · subobject +0x0 · 2 slots

COL `0x143288ae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14112d740` | `FUN_14112d740` | - |
| 1 | `0x140db55e0` | `NotifyChangeUIBuildingCount::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeUIBuildingCount@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2386`, `src/ms2/client/ms2/notifychangebuff.h:198`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:262`, `src/ms2/unnamed/unit_14134fc90.cpp:87`

## NotifyChatEmoticonSelected

**class** · size 0x28 (pin) · bases `NotifyObject` (source) · vftable `0x142df32d0` · source `src/ms2/client/ms2/uichatemoticondialog.h:42` · status partial

RTTI `NotifyChatEmoticonSelected` · TD `0x143a70018` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // Also defined here: UIChatEmoticonInfo (RTTI, 0x20) and NotifyChatEmoticonSelected (RTTI, 0x28).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strTarget` |  |
| +0x20 | `int` | `m_nEmoticonId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140db5520` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142df32d0` · subobject +0x0 · 2 slots

COL `0x143265018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bd5ae0` | `NotifyChatEmoticonSelected::`<br>`~NotifyChatEmoticonSelected` | - |
| 1 | `0x140db5520` | `NotifyChatEmoticonSelected::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChatEmoticonSelected@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:186`

## NotifyClearAchieve

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142dac118` · source `src/ms2/client/ms2/achievemanager.h:77` · status partial

RTTI `NotifyClearAchieve` · TD `0x143a67d68` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db50b0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142dac118` · subobject +0x0 · 2 slots

COL `0x1432524c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140939550` | `NotifyClearAchieve::~NotifyClearAchieve` | - |
| 1 | `0x140db50b0` | `NotifyClearAchieve::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyClearAchieve@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:158`

## NotifyCompleteMyPC

**class** · size 0x18 (scan) · bases `NotifyObject` (source) · vftable `0x142f2a478` · source `src/ms2/client/ms2/mypc.h:74` · status partial

RTTI `NotifyCompleteMyPC` · TD `0x143a8da30` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4550` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142f2a478` · subobject +0x0 · 2 slots

COL `0x1432a1018` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141533490` | `NotifyCompleteMyPC::~NotifyCompleteMyPC` | - |
| 1 | `0x140db4550` | `NotifyCompleteMyPC::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyCompleteMyPC@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:289`

## NotifyCutSceneCinematicSkip

**class** · size 0x18 (pin) · bases `NotifyObject` (source) · vftable `0x142f9df48` · source `src/ms2/client/ms2/uicutscenecinematic.h:144` · status partial

RTTI `NotifyCutSceneCinematicSkip` · TD `0x143a98d68` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4490` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142f9df48` · subobject +0x0 · 2 slots

COL `0x1432bed80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14190c590` | `NotifyCutSceneCinematicSkip::`<br>`~NotifyCutSceneCinematicSkip` | - |
| 1 | `0x140db4490` | `NotifyCutSceneCinematicSkip::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyCutSceneCinematicSkip@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:300`

## NotifyDamagedMyPC

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e362c8` · source `src/ms2/client/ms2/notifychangebuff.h:101` · status partial

RTTI `NotifyDamagedMyPC` · TD `0x143a77a78` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_MDamage*` | `m_pDamage` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4bc0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e362c8` · subobject +0x0 · 2 slots

COL `0x143273378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db5ab0` | `NotifyDamagedMyPC::~NotifyDamagedMyPC` | - |
| 1 | `0x140db4bc0` | `NotifyDamagedMyPC::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyDamagedMyPC@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:787`, `src/ms2/client/ms2/uimasterydialog.cpp:215`

## NotifyDebugState

**class** · size 0x18 (pin) · bases `NotifyObject` (source) · vftable `0x142e346a8` · source `src/ms2/client/ms2/notifydebugstate.cpp:48` · status partial

RTTI `NotifyDebugState` · TD `0x143a77810` · 1 RTTI vftables, 2 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |

### Vftable `0x142e346a8` · subobject +0x0 · 2 slots

COL `0x143272b90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140da2630` | `NotifyDebugState::~NotifyDebugState` | - |
| 1 | `0x140db4d90` | `NotifyDebugState::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyDebugState@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:116`

## NotifyDungeonEnterState

**class** · size 0x18 (pin) · bases `NotifyObject` (source) · vftable `0x142e346c0` · source `src/ms2/client/ms2/notifydebugstate.cpp:56` · status partial

RTTI `NotifyDungeonEnterState` · TD `0x143a77838` · 1 RTTI vftables, 2 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |

### Vftable `0x142e346c0` · subobject +0x0 · 2 slots

COL `0x143272c20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140da2670` | `NotifyDungeonEnterState::`<br>`~NotifyDungeonEnterState` | - |
| 1 | `0x140db53a0` | `NotifyDungeonEnterState::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyDungeonEnterState@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:180`

## NotifyFadeInComplete

**class** · size 0x18 (scan) · bases `NotifyObject` (source) · vftable `0x142fdeea0` · source `src/ms2/client/ms2/notifychangebuff.h:49` · status partial

RTTI `NotifyFadeInComplete` · TD `0x143a9c7a8` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |

### Vftable `0x142fdeea0` · subobject +0x0 · 2 slots

COL `0x1432c7b78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141accad0` | `NotifyFadeInComplete::~NotifyFadeInComplete` | - |
| 1 | `0x140db47b0` | `NotifyFadeInComplete::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyFadeInComplete@@6B@`

## NotifyKillPlayer

**class** · size 0x28 (pin) · bases `NotifyObject` (source) · vftable `0x142f5fba0` · source `src/ms2/client/ms2/scenestategame.cpp:806` · status partial

RTTI `NotifyKillPlayer` · TD `0x143a94de0` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strKiller` |  |
| +0x20 | `CStringW` | `m_strVictim` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyKillPlayer` | - | `virtual`<br>`~NotifyKillPlayer() =`<br>`default` |
| 1 | own | `GetTypeName` | `0x140db5220` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142f5fba0` · subobject +0x0 · 2 slots

COL `0x1432b3318` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141747910` | `NotifyKillPlayer::~NotifyKillPlayer` | yes |
| 1 | `0x140db5220` | `NotifyKillPlayer::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyKillPlayer@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:172`

## NotifyLearnEmotion

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142f5fb28` · source `src/ms2/client/ms2/scenestategame.cpp:2522` · status partial

RTTI `NotifyLearnEmotion` · TD `0x143a94d58` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyLearnEmotion` | - | `virtual`<br>`~NotifyLearnEmotion()`<br>`= default` |
| 1 | own | `GetTypeName` | `0x140db4190` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142f5fb28` · subobject +0x0 · 2 slots

COL `0x1432b3048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141747950` | `NotifyLearnEmotion::~NotifyLearnEmotion` | yes |
| 1 | `0x140db4190` | `NotifyLearnEmotion::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyLearnEmotion@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:293`

## NotifyOpenDialogByScene

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142fe2628` · source `src/ms2/client/ms2/uiservice.cpp:701` · status partial

RTTI `NotifyOpenDialogByScene` · TD `0x143a9cbf8` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nScene` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db51c0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142fe2628` · subobject +0x0 · 2 slots

COL `0x1432c8850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aee810` | `NotifyOpenDialogByScene::`<br>`~NotifyOpenDialogByScene` | - |
| 1 | `0x140db51c0` | `NotifyOpenDialogByScene::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyOpenDialogByScene@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:170`

## NotifyPcBang

**class** · size 0x18 (pin) · bases `NotifyObject` (source) · vftable `0x142eebd58` · source `src/ms2/client/ms2/uipcbangdialog.h:31` · status partial

RTTI `NotifyPcBang` · TD `0x143a87a58` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `GetTypeName` | `0x140db41f0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142eebd58` · subobject +0x0 · 2 slots

COL `0x143292130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413294c0` | `NotifyPcBang::~NotifyPcBang` | - |
| 1 | `0x140db41f0` | `NotifyPcBang::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyPcBang@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:294`

## NotifyRemoveNpc

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142e36268` · source `src/ms2/client/ms2/notifychangebuff.h:61` · status partial

RTTI `NotifyRemoveNpc` · TD `0x143a779d8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<Unk_SSGNpc>` | `m_spNpc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db48e0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e36268` · subobject +0x0 · 2 slots

COL `0x143273138` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140db5af0` | `NotifyRemoveNpc::~NotifyRemoveNpc` | - |
| 1 | `0x140db48e0` | `NotifyRemoveNpc::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyRemoveNpc@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:796`, `src/ms2/unnamed/unit_140b0f4c0_petactor.cpp:177`

## NotifySurvivalGameFinish

**class** · size unknown · bases `NotifyObject` (source) · vftable unknown · source `src/ms2/client/ms2/notifychangebuff.h:178` · status partial

flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |

## NotifySurvivalGameStart

**class** · size unknown · bases `NotifyObject` (source) · vftable unknown · source `src/ms2/client/ms2/notifychangebuff.h:176` · status partial

flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |

## NotifySurvivalState

**class** · size 0x18 (pin) · bases `NotifyObject` (source) · vftable `0x142f48110` · source `src/ms2/client/ms2/partymanager.cpp:328` · status partial

RTTI `NotifySurvivalState` · TD `0x143a92510` · 1 RTTI vftables, 2 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifySurvivalState` | - | `virtual`<br>`~NotifySurvivalState() =`<br>`default` |
| 1 | own | `GetTypeName` | - | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142f48110` · subobject +0x0 · 2 slots

COL `0x1432ad7b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141634960` | `NotifySurvivalState::~NotifySurvivalState` | yes |
| 1 | `0x140db5280` | `NotifySurvivalState::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifySurvivalState@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/notifychangebuff.h:174`

## NotifyUgcDownloadComplete

**class** · size 0x38 (pin) · bases `NotifyObject` (source) · vftable `0x142f8b250` · source `src/ms2/client/ms2/ugcmanager.h:428` · status partial

RTTI `NotifyUgcDownloadComplete` · TD `0x143a86958` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` |  |
| +0x20 | `CString` | `m_strUrl` |  |
| +0x28 | `CString` | `m_strPath` |  |
| +0x30 | `__int64` | `m_uid` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4250` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142f8b250` · subobject +0x0 · 2 slots

COL `0x1432bc188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418786a0` | `NotifyUgcDownloadComplete::`<br>`~NotifyUgcDownloadComplete` | - |
| 1 | `0x140db4250` | `NotifyUgcDownloadComplete::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyUgcDownloadComplete@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:292`

## NotifyUseSKill

**class** · size 0x20 (scan) · bases `NotifyObject` (source) · vftable `0x142f2a490` · source `src/ms2/client/ms2/mypc.h:84` · status partial

RTTI `NotifyUseSKill` · TD `0x143a8da60` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nSkillId` |  |
| +0x1c | `short` | `m_nLevel` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4670` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142f2a490` · subobject +0x0 · 2 slots

COL `0x1432a10a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1415334d0` | `NotifyUseSKill::~NotifyUseSKill` | - |
| 1 | `0x140db4670` | `NotifyUseSKill::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyUseSKill@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:291`

## NpcDataCli

**class** · size 0x5a8 (pin) · bases `CNpcData` (source) · vftable `0x142dcd2f8` · source `src/ms2/client/ms2/npcdatacli.h:15` · status partial

RTTI `NpcDataCli` · TD `0x143a6b2d8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CNpcData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CObjectCount<class`<br>`CNpcData>` | 24 | -1 | 0 | 0 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x520 | `CStringA` | `m_strIcon` | iconName |
| +0x528 | `CStringA` | `m_strMinimapIcon` | minimapIconName |
| +0x530 | `CStringA` | `m_strShopIcon` | shopIconName |
| +0x538 | `CStringA` | `m_strSoundStart` | npcSoundStart |
| +0x540 | `CStringA` | `m_strSoundEnd` | npcSoundEnd |
| +0x548 | `CStringA` | `m_strSoundDead` | npcSoundDead |
| +0x550 | `CStringA` | `m_strRegenEffect` |  |
| +0x558 | `CStringA` | `m_strDeadEffect` |  |
| +0x560 | `CStringA` | `m_strDamageEffect` |  |
| +0x568 | `CStringA` | `m_strCreateEffect` |  |
| +0x570 | `CStringA` | `m_strKeepEffect` |  |
| +0x578 | `CStringA` | `m_strIllust` |  |
| +0x580 | `bool` | `m_bHpBar` |  |
| +0x581 | `bool` | `m_bAttackDamage` |  |
| +0x582 | `bool` | `m_bNametag` |  |
| +0x588 | `std::vector<CEffectDummy>` | `m_effectDummies` |  |
| +0x5a0 | `int` | `m_nGender` | (3 = unspecified) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NpcDataCli` | `0x140a7c020` | `virtual ~NpcDataCli()` |
| 1 | own | `LoadXml` | `0x140a7c420` | `virtual bool LoadXml(`<br>`Unk_140165cf0* pElem)` |

### Vftable `0x142dcd2f8` · subobject +0x0 · 2 slots

COL `0x14325aec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a81680` | `NpcDataCli::~NpcDataCli` | yes |
| 1 | `0x140a7c420` | `NpcDataCli::LoadXml` | yes |

Vftable symbol(s): `??_7NpcDataCli@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/magicdata.cpp:805`, `src/ms2/client/ms2/reactor.cpp:173`, `src/ms2/client/ms2/statetalk.cpp:63`, `src/ms2/client/ms2/uiitembillboarddialog.cpp:174`

## NpcDataTableCli

**class** · size 0x160 (pin) · bases `CNpcDataTable`, `TSingleton<NpcDataTableCli>` (source) · vftable `0x142dcd320` · source `src/ms2/client/ms2/npcdatacli.h:50` · status partial

RTTI `NpcDataTableCli` · TD `0x143a6b300` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NpcDataTable` | 8 | -1 | 0 | 0 | 64 | - |
| 2 | `TSingleton<class`<br>`NpcDataTableCli>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x120 | `std::unordered_map<unsigned, MS2Ptr<`<br>`NpcDataCli> >` | `m_mapNpc` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NpcDataTableCli` | `0x140a80ae0` | `virtual ~NpcDataTableCli(`<br>`) = default` |

### Vftable `0x142dcd320` · subobject +0x0 · 1 slots

COL `0x14325af50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a816c0` | `NpcDataTableCli::~NpcDataTableCli` | yes |

Vftable symbol(s): `??_7NpcDataTableCli@@6B@`

## NpcShopTabInfo

**class** · size 0x50 (pin) · bases `ShopTabInfo` (source) · vftable `0x142ef1510` · source `src/ms2/client/ms2/shoptabinfo.h:40` · status full

RTTI `NpcShopTabInfo` · TD `0x143a87de0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // A tab of an NPC shop with the products listed under it (RTTI NpcShopTabInfo, 0x50).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ShopTabInfo` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `ATL::CAtlArray<MS2Ptr<CNpcShopProductBase>`<br>`>` | `m_products` |  |

### Vftable `0x142ef1510` · subobject +0x0 · 2 slots

COL `0x143292e68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14134b000` | `NpcShopTabInfo::~NpcShopTabInfo` | - |
| 1 | `0x14134c020` | `NpcShopTabInfo::vfunc_1` | - |

Vftable symbol(s): `??_7NpcShopTabInfo@@6B@`

## NurturingCubeAction

**class** · size 0x38 (pin) · bases `FunctionCubeAction` (source) · vftable `0x142db0ab8` · source `src/ms2/client/ms2/actionkeyobject.h:438` · status full

RTTI `NurturingCubeAction` · TD `0x143a685e0` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctionCubeAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_n30` |  |

### Vftable `0x142db0ab8` · subobject +0x0 · 13 slots

COL `0x1432538e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409662c0` | `NurturingCubeAction::~NurturingCubeAction` | - |
| 1 | `0x14095e4d0` | `NurturingCubeAction::vfunc_1` | - |
| 2 | `0x14095e830` | `NurturingCubeAction::vfunc_2` | - |
| 3 | `0x14095eac0` | `NurturingCubeAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095e850` | `NurturingCubeAction::vfunc_5` | - |
| 6 | `0x14095e870` | `NurturingCubeAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x14095ea60` | `NurturingCubeAction::vfunc_8` | - |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x14095eab0` | `NurturingCubeAction::vfunc_10` | - |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7NurturingCubeAction@@6B@`

## NvidiaGPU

**class** · size 0xb0 (pin) · bases `GPUBass` (source) · vftable `0x142f43770` · source `src/ms2/client/ms2/gpumanager.h:92` · status partial

RTTI `name` · TD `0x143a91890` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

> // Vendor helper interface (RTTI name GPUBass; base of NvidiaGPU / ATiGPU, ?\atigpu.cpp). The no-GPU default bodies return 0.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GPUBass` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `Unk_NvQueryInterface` | `m_pfnQueryInterface` | nvapi_QueryInterface |
| +0x10 | `Unk_NvInit` | `m_pfn10` | initialize |
| +0x18 | `Unk_NvGetName` | `m_pfn18` |  |
| +0x20 | `void*` | `m_pfn20` |  |
| +0x28 | `Unk_NvEnumGpu` | `m_pfn28` | enumerate GPU i |
| +0x30 | `Unk_NvEnumDisplays` | `m_pfn30` |  |
| +0x38 | `void*` | `m_pfn38` |  |
| +0x40 | `void*` | `m_pfn40` |  |
| +0x48 | `Unk_NvQuery` | `m_pfn48` |  |
| +0x50 | `Unk_NvQuery` | `m_pfn50` |  |
| +0x58 | `Unk_NvQuery` | `m_pfn58` |  |
| +0x60 | `void*` | `m_pfn60` |  |
| +0x68 | `void*` | `m_pfn68` |  |
| +0x70 | `Unk_NvQuery` | `m_pfn70` |  |
| +0x78 | `void*` | `m_pfn78` |  |
| +0x80 | `void*` | `m_pfn80` |  |
| +0x88 | `void*` | `m_pfn88` |  |
| +0x90 | `int` | `m_nGpus` |  |
| +0x98 | `Unk_NvGpu*` | `m_pGpus` |  |
| +0xa0 | `HMODULE` | `m_hModule` |  |
| +0xa8 | `int` | `m_nA8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NvidiaGPU` | `0x14160c740` | `virtual ~NvidiaGPU()` |
| 1 | own | `vfunc_1` | `0x14160c770` | `virtual int vfunc_1() override` |
| 2 | own | `vfunc_2` | `0x14160ca80` | `virtual void vfunc_2() override` |
| 3 | own | `vfunc_3` | `0x14160cb10` | `virtual int vfunc_3(int* a,`<br>`int* b) override` |
| 4 | own | `vfunc_4` | `0x14160d3f0` | `virtual unsigned __int64`<br>`vfunc_4() override` |
| 5 | own | `vfunc_5` | `0x14160cc20` | `virtual int vfunc_5(unsigned`<br>`__int64* a, unsigned __int64*`<br>`b) override` |

### Vftable `0x142f43770` · subobject +0x0 · 6 slots

COL `0x1432abe48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14160d3b0` | `NvidiaGPU::~NvidiaGPU` | yes |
| 1 | `0x14160c770` | `NvidiaGPU::vfunc_1` | yes |
| 2 | `0x14160ca80` | `NvidiaGPU::vfunc_2` | yes |
| 3 | `0x14160cb10` | `NvidiaGPU::vfunc_3` | yes |
| 4 | `0x14160d3f0` | `NvidiaGPU::vfunc_4` | yes |
| 5 | `0x14160cc20` | `NvidiaGPU::vfunc_5` | yes |

Vftable symbol(s): `??_7NvidiaGPU@@6B@`

## OuterBlurRenderStep

**class** · size 0xa0 (scan) · bases `PostProcessEffect` (source) · vftable `0x142f50710` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:349` · status partial

RTTI `OuterBlurRenderStep` · TD `0x143a93108` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~OuterBlurRenderStep` | `0x1416a24c0` | `virtual`<br>`~OuterBlurRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416a2560` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416a2580` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416a2570` | `virtual bool vfunc_14(`<br>`)` |

### Vftable `0x142f50710` · subobject +0x0 · 23 slots

COL `0x1432af718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a2500` | `OuterBlurRenderStep::~OuterBlurRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a2560` | `OuterBlurRenderStep::GetRTTI` | yes |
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
| 13 | `0x1416a2580` | `OuterBlurRenderStep::vfunc_13` | yes |
| 14 | `0x1416a2570` | `OuterBlurRenderStep::vfunc_14` | yes |
| 15 | `0x1416a2990` | `PostProcessEffect::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7OuterBlurRenderStep@@6B@`

## OutlineMaterial

**class** · size unknown · bases `MS2StandardMaterial` (source) · vftable `0x1431c6458` · source `src/ms2/client/ms2/material/ms2materials.h:164` · status partial

RTTI `OutlineMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `SetupTransformPipeline` | - | `virtual bool`<br>`SetupTransformPipeline(`<br>`Context& kContext,`<br>`NiMaterialResource*`<br>`pkOutProjPos,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertexDesc, bool`<br>`bForceWorldView, bool`<br>`bForceViewPos,` |
| 1 | own | `HandleMS2FinalPixelOutputs` | - | `virtual bool`<br>`HandleMS2FinalPixelOutputs(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixDesc,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*`<br>`pkViewVector, NiMater` |
| 2 | own | `HandleOutlineViewProjection` | - | `virtual bool`<br>`HandleOutlineViewProjection(`<br>`Context& kContext, bool`<br>`bForceViewPos,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal,`<br>`NiMaterialResource*&`<br>`pkProjectedP` |

Vftable symbol(s): `??_7OutlineMaterial@@6B@`

## OutlineRenderStep

**class** · size 0xc8 (pin) · bases `ReloadablePostProcess` (source) · vftable `0x142f45e50` · source `src/ms2/client/ms2/postprocessing/outlinerenderstep.h:13` · status partial

RTTI `name` · TD `0x143a91cb0` · 1 RTTI vftables, 24 slots · flags: offsets-incomplete, rtti-vftables

> // OutlineRenderStep (RTTI name): outline post-process step. 0xc8 bytes, 24 vftable slots.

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
| - | `efd::SmartPointer<NiRenderedTexture>` | `m_b8` |  |
| - | `efd::SmartPointer<NiRenderedTexture>` | `m_c0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetRTTI` | `0x141626a90` | `virtual const NiRTTI* GetRTTI()`<br>`const` |
| 15 | own | `vfunc_15` | `0x1416264b0` | `virtual bool vfunc_15(unsigned`<br>`int a, void* b)` |
| 16 | own | `vfunc_16` | `0x141626970` | `virtual void vfunc_16()` |
| 23 | own | `vfunc_23` | `0x141626650` | `virtual bool vfunc_23()` |

### Vftable `0x142f45e50` · subobject +0x0 · 24 slots

COL `0x1432accb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141626a30` | `OutlineRenderStep::~OutlineRenderStep` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141626a90` | `OutlineRenderStep::GetRTTI` | yes |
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
| 15 | `0x1416264b0` | `OutlineRenderStep::vfunc_15` | yes |
| 16 | `0x141626970` | `OutlineRenderStep::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x1416a2c60` | `ReloadablePostProcess::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |
| 23 | `0x141626650` | `OutlineRenderStep::vfunc_23` | yes |

Vftable symbol(s): `??_7OutlineRenderStep@@6B@`

## OverdrawRenderStep

**class** · size 0xb8 (scan) · bases `ReloadablePostProcess` (source) · vftable `0x142f508a0` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:360` · status partial

RTTI `OverdrawRenderStep` · TD `0x143a93138` · 1 RTTI vftables, 24 slots · flags: offsets-incomplete, rtti-vftables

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetRTTI` | `0x1416a2870` | `virtual const NiRTTI* GetRTTI()`<br>`const` |
| 15 | own | `vfunc_15` | `0x1416a2640` | `virtual bool vfunc_15(unsigned`<br>`int a, void* b)` |
| 23 | own | `vfunc_23` | `0x1416a2690` | `virtual bool vfunc_23()` |

### Vftable `0x142f508a0` · subobject +0x0 · 24 slots

COL `0x1432af7c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a2810` | `OverdrawRenderStep::~OverdrawRenderStep` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a2870` | `OverdrawRenderStep::GetRTTI` | yes |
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
| 15 | `0x1416a2640` | `OverdrawRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x1416a2c60` | `ReloadablePostProcess::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |
| 23 | `0x1416a2690` | `OverdrawRenderStep::vfunc_23` | yes |

Vftable symbol(s): `??_7OverdrawRenderStep@@6B@`

## ParamVaule

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundeventmgr.h:188` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_fValue` |  |
| - | `unsigned` | `m_nPriority` |  |

## PartyVoteKickUserCli

**class** · size 0x78 (pin) · bases `PartyVoteCli` (source) · vftable `0x142dcdda0` · source `src/ms2/client/ms2/partyvotecli.h:10` · status partial

RTTI `PartyVoteKickUserCli` · TD `0x143a6b8c8` · 1 RTTI vftables, 8 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PartyVoteCli` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `target` |  |
| +0x68 | `CStringW` | `name` |  |
| - | `unsigned char` | `reason` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PartyVoteKickUserCli` | - | `virtual`<br>`~PartyVoteKickUserCli()`<br>`= default` |

### Vftable `0x142dcdda0` · subobject +0x0 · 8 slots

COL `0x14325b560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a8abd0` | `PartyVoteKickUserCli::~PartyVoteKickUserCli` | yes |
| 1 | `0x140a89820` | `PartyVoteKickUserCli::vfunc_1` | - |
| 2 | `0x140a898b0` | `PartyVoteKickUserCli::vfunc_2` | - |
| 3 | `0x140a89430` | `PartyVoteCli::vfunc_3` | yes |
| 4 | `0x140a89a00` | `PartyVoteKickUserCli::vfunc_4` | - |
| 5 | `0x140a89ae0` | `PartyVoteKickUserCli::vfunc_5` | - |
| 6 | `0x140a894a0` | `PartyVoteCli::vfunc_6` | yes |
| 7 | `0x140a89700` | `PartyVoteCli::vfunc_7` | yes |

Vftable symbol(s): `??_7PartyVoteKickUserCli@@6B@`

## PartyVoteReadyCli

**class** · size 0x60 (pin) · bases `PartyVoteCli` (source) · vftable `0x142dcdde8` · source `src/ms2/client/ms2/partyvotecli.h:25` · status partial

RTTI `PartyVoteReadyCli` · TD `0x143a6b8f8` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PartyVoteCli` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PartyVoteReadyCli` | - | `virtual ~PartyVoteReadyCli(`<br>`) = default` |

### Vftable `0x142dcdde8` · subobject +0x0 · 8 slots

COL `0x14325b5e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a8ac10` | `PartyVoteReadyCli::~PartyVoteReadyCli` | yes |
| 1 | `0x140a89380` | `PartyVoteCli::vfunc_1` | yes |
| 2 | `0x140a89b30` | `PartyVoteReadyCli::vfunc_2` | - |
| 3 | `0x140a89f70` | `PartyVoteReadyCli::vfunc_3` | - |
| 4 | `0x140a89440` | `PartyVoteCli::vfunc_4` | yes |
| 5 | `0x140a89490` | `PartyVoteCli::vfunc_5` | yes |
| 6 | `0x140a8a040` | `PartyVoteReadyCli::vfunc_6` | - |
| 7 | `0x140a8a100` | `PartyVoteReadyCli::vfunc_7` | - |

Vftable symbol(s): `??_7PartyVoteReadyCli@@6B@`

## PaybackManagerClient

**class** · size 0x28 (pin) · bases `TSingleton<PaybackManagerClient>` (source) · vftable `0x142dce438` · source `src/ms2/client/ms2/paybackmanagerclient.h:16` · status full

RTTI `PaybackManagerClient` · TD `0x143a6b978` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // paybackmanagerclient.h - PaybackManagerClient (RTTI .?AVPaybackManagerClient@@, base TSingleton<PaybackManagerClient>; 0x28

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`PaybackManagerClient>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nLevel` | the adventure level of the payback |
| +0x0c | `unsigned` | `m_nMerat` | the merat earned so far |
| +0x10 | `ProductVector` | `m_products` | sorted by start date |

### Vftable `0x142dce438` · subobject +0x0 · 1 slots

COL `0x14325b6f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a8e460` | `PaybackManagerClient::~PaybackManagerClient` | - |

Vftable symbol(s): `??_7PaybackManagerClient@@6B@`

*Other unit-local views:* `src/ms2/placeholder/paybackmanagerclient.h:10`

## PCActionDataTable

**class** · size 0x60 (pin) · bases `TSingleton<PCActionDataTable>`, `DataTable<PCActionGroup>` (source) · vftable `0x142dae568` (base subobject) · source `src/ms2/client/ms2/actioncontainer.h:95` · status partial

RTTI `PCActionDataTable` · TD `0x143a67fb8` · 2 RTTI vftables, 4 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`PCActionDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `DataTable<class`<br>`PCActionGroup>` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `std::map<unsigned, MS2Ptr<`<br>`PCActionGroup> >` | `m_groups` | the custom groups by id |
| +0x50 | `MS2Ptr<PCActionGroup>` | `m_spDefault` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PCActionDataTable` | - | `virtual`<br>`~PCActionDataTable() =`<br>`default` |
| 1 | own | `Add` | `0x1409492b0` | `virtual void Add(`<br>`MS2Ptr<PCActionGroup>`<br>`spRow)` |
| 2 | own | `Loaded` | `0x1409493a0` | `virtual void Loaded()` |
| 3 | own | `Create` | `0x1409493b0` | `virtual MS2Ptr<`<br>`PCActionGroup> Create(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142dae568` · subobject +0x0 · 1 slots

COL `0x143252be8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14094e6c0` | `PCActionDataTable::~PCActionDataTable` | yes |

### Vftable `0x142dae578` · subobject +0x8 · 3 slots

COL `0x143252d38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409492b0` | `PCActionDataTable::Add` | yes |
| 1 | `0x1409493a0` | `PCActionDataTable::Loaded` | yes |
| 2 | `0x1409493b0` | `PCActionDataTable::Create` | yes |

Vftable symbol(s): `??_7PCActionDataTable@@6B?$TSingleton@VPCActionDataTable@@@@@`, `??_7PCActionDataTable@@6B?$DataTable@VPCActionGroup@@@@@`

## PCActionGroup

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142dae460` · source `src/ms2/client/ms2/actioncontainer.h:45` · status partial

RTTI `PCActionList` · TD `0x143a67f08` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

> // RTTI .?AVPCActionList@@ (0x30 bytes), .?AVPCActionGroup@@ (abstract, 0x18), .?AVPCActionGroupDefault@@ (0x30),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Id` | - | `virtual int Id() = 0` |
| 2 | own | `LoadXml` | - | `virtual void LoadXml(Unk_140165cf0*`<br>`pNode) = 0` |
| 3 | own | `Count` | - | `virtual unsigned __int64 Count(int`<br>`nType) const = 0` |
| 4 | own | `RandomIndex` | - | `virtual int RandomIndex(int nType)`<br>`const = 0` |
| 5 | own | `RandomName` | - | `virtual CStringA RandomName(int`<br>`nType) const = 0` |
| 6 | own | `Name` | - | `virtual CStringA Name(int nType,`<br>`unsigned nIndex) const = 0` |
| 7 | own | `Values` | - | `virtual std::vector<CStringA>&`<br>`Values(int nType) const = 0` |

### Vftable `0x142dae460` · subobject +0x0 · 8 slots

COL `0x1432529d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14094e700` | `PCActionGroup::~PCActionGroup` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7PCActionGroup@@6B@`

## PCActionGroupCustom

**class** · size 0x38 (pin) · bases `PCActionGroup` (source) · vftable `0x142dae4f0` · source `src/ms2/client/ms2/actioncontainer.h:76` · status partial

RTTI `PCActionGroupCustom` · TD `0x143a67f88` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PCActionGroup` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nId` | groupID |
| +0x20 | `std::map<int, MS2Ptr<`<br>`PCActionList> >` | `m_lists` | the overridden types |
| +0x30 | `PCActionGroup*` | `m_pFallback` | the default group |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Id` | - | `virtual int Id()` |
| 1 | own | `LoadXml` | - | `virtual void LoadXml(Unk_140165cf0*`<br>`pNode)` |
| 2 | own | `Count` | - | `virtual unsigned __int64 Count(int`<br>`nType) const` |
| 3 | own | `RandomIndex` | - | `virtual int RandomIndex(int nType)`<br>`const` |
| 4 | own | `RandomName` | - | `virtual CStringA RandomName(int`<br>`nType) const` |
| 5 | own | `Name` | - | `virtual CStringA Name(int nType,`<br>`unsigned nIndex) const` |
| 6 | own | `Values` | - | `virtual std::vector<CStringA>&`<br>`Values(int nType) const` |

### Vftable `0x142dae4f0` · subobject +0x0 · 8 slots

COL `0x143252b60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14094e740` | `PCActionGroupCustom::~PCActionGroupCustom` | - |
| 1 | `0x140948b60` | `PCActionGroupCustom::Id` | yes |
| 2 | `0x140948b80` | `PCActionGroupCustom::LoadXml` | yes |
| 3 | `0x140948cc0` | `PCActionGroupCustom::Count` | yes |
| 4 | `0x140948d90` | `PCActionGroupCustom::RandomIndex` | yes |
| 5 | `0x140948e60` | `PCActionGroupCustom::RandomName` | yes |
| 6 | `0x140948f90` | `PCActionGroupCustom::Name` | yes |
| 7 | `0x1409490d0` | `PCActionGroupCustom::Values` | yes |

Vftable symbol(s): `??_7PCActionGroupCustom@@6B@`

## PCActionGroupDefault

**class** · size 0x30 (pin) · bases `PCActionGroup` (source) · vftable `0x142dae4a8` · source `src/ms2/client/ms2/actioncontainer.h:59` · status partial

RTTI `PCActionList` · TD `0x143a67f58` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // RTTI .?AVPCActionList@@ (0x30 bytes), .?AVPCActionGroup@@ (abstract, 0x18), .?AVPCActionGroupDefault@@ (0x30),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PCActionGroup` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::vector<MS2Ptr<`<br>`PCActionList> >` | `m_lists` | indexed by action type |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Id` | - | `virtual int Id()` |
| 1 | own | `LoadXml` | - | `virtual void LoadXml(Unk_140165cf0*`<br>`pNode)` |
| 2 | own | `Count` | - | `virtual unsigned __int64 Count(int`<br>`nType) const` |
| 3 | own | `RandomIndex` | - | `virtual int RandomIndex(int nType)`<br>`const` |
| 4 | own | `RandomName` | - | `virtual CStringA RandomName(int`<br>`nType) const` |
| 5 | own | `Name` | - | `virtual CStringA Name(int nType,`<br>`unsigned nIndex) const` |
| 6 | own | `Values` | - | `virtual std::vector<CStringA>&`<br>`Values(int nType) const` |

### Vftable `0x142dae4a8` · subobject +0x0 · 8 slots

COL `0x143252ad8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14094e780` | `PCActionGroupDefault::~PCActionGroupDefault` | - |
| 1 | `0x1409486e0` | `PCActionGroupDefault::Id` | yes |
| 2 | `0x1409486f0` | `PCActionGroupDefault::LoadXml` | yes |
| 3 | `0x140948860` | `PCActionGroupDefault::Count` | yes |
| 4 | `0x1409488d0` | `PCActionGroupDefault::RandomIndex` | yes |
| 5 | `0x140948940` | `PCActionGroupDefault::RandomName` | yes |
| 6 | `0x1409489f0` | `PCActionGroupDefault::Name` | yes |
| 7 | `0x140948ab0` | `PCActionGroupDefault::Values` | yes |

Vftable symbol(s): `??_7PCActionGroupDefault@@6B@`

## PCActionList

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142dae450` · source `src/ms2/client/ms2/actioncontainer.h:29` · status full

RTTI `PCActionList` · TD `0x143a67f30` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI .?AVPCActionList@@ (0x30 bytes), .?AVPCActionGroup@@ (abstract, 0x18), .?AVPCActionGroupDefault@@ (0x30),

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::vector<CStringA>` | `m_names` |  |

### Vftable `0x142dae450` · subobject +0x0 · 1 slots

COL `0x143252a58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14094e7c0` | `PCActionList::~PCActionList` | - |

Vftable symbol(s): `??_7PCActionList@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

