# SDK / third-party (RTTI only) (N - S)

[Class Atlas](Class-Atlas) · [Class Atlas - sdk](Class-Atlas---sdk) · 184 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## NiKFMTool

**class** · size 0x80 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142e320e0` · source - (RTTI only) · status rtti-only

RTTI `NiKFMTool` · TD `0x143a76650` · 1 RTTI vftables, 2 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e320e0` · subobject +0x0 · 2 slots

COL `0x143270bb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d84020` | `NiKFMTool::~NiKFMTool` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

## NiMaterialSwapProcessor

**class** · size 0x20 (scan) · bases `NiRenderListProcessor`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f51fb8` · source - (RTTI only) · status rtti-only

RTTI `NiMaterialSwapProcessor` · TD `0x143a93190` · 1 RTTI vftables, 6 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f51fb8` · subobject +0x0 · 6 slots

COL `0x1432af960` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b0210` | `NiMaterialSwapProcessor::`<br>`~NiMaterialSwapProcessor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416b0e50` | `NiMaterialSwapProcessor::GetRTTI` | - |
| 3 | `0x141d73a60` | `NiMaterialSwapProcessor::`<br>`PreRenderProcessList` | - |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d282b0` | `NiRenderListProcessor::ReleaseCaches` | - |

## NiMeshCullingProcess

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiMeshCullingProcess` · TD `0x143a95228` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiMeshUpdateProcess

**class** · size 0x28 (scan) · bases `NiUpdateProcess`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f62f48` · source - (RTTI only) · status rtti-only

RTTI `NiMeshUpdateProcess` · TD `0x143a95410` · 1 RTTI vftables, 5 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiUpdateProcess` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f62f48` · subobject +0x0 · 5 slots

COL `0x1432b45e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14176f970` | `NiMeshUpdateProcess::~NiMeshUpdateProcess` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14176fa30` | `NiMeshUpdateProcess::GetRTTI` | - |
| 3 | `0x141e2edd0` | `NiMeshUpdateProcess::PreUpdate` | - |
| 4 | `0x141e2edb0` | `NiMeshUpdateProcess::PostUpdate` | - |

## NiObject

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiObject` · TD `0x143a68a58` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiObjectNET

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiObjectNET` · TD `0x143a68a30` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiPSEmitter

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiPSEmitter` · TD `0x143a947f8` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiPSVolumeEmitter

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiPSVolumeEmitter` · TD `0x143a947d0` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiRefObject

**class** · size 0x10 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142db3f08` · source - (RTTI only) · status rtti-only

RTTI `NiRefObject` · TD `0x143a689e0` · 1 RTTI vftables, 2 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db3f08` · subobject +0x0 · 2 slots

COL `0x143254da0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098d5e0` | `NiRefObject::~NiRefObject` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

## NiRenderClick

**class** · size 0x78 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f17918` · source - (RTTI only) · status rtti-only

RTTI `NiRenderClick` · TD `0x143a8b3a0` · 1 RTTI vftables, 8 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f17918` · subobject +0x0 · 8 slots

COL `0x14329b558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141475480` | `NiRenderClick::~NiRenderClick` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141475d30` | `NiRenderClick::GetRTTI` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x141d62570` | `NiRenderClick::ReleaseCaches` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiRenderClickValidator

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiRenderClickValidator` · TD `0x143a8d660` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiRenderer

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiRenderer` · TD `0x143a774b8` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiRenderer::CallbackObject

**class** · size 0x8 (scan) · bases `efd::MemObject` (RTTI) · namespace `NiRenderer` · vftable `0x142f252a8` · source - (RTTI only) · status rtti-only

RTTI `NiRenderer::CallbackObject` · TD `0x143a8cd00` · 1 RTTI vftables, 4 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f252a8` · subobject +0x0 · 4 slots

COL `0x14329f2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414eff90` | `CallbackObject::NiRenderer::~NiRenderer` | - |
| 1 | `0x141d27990` | `NiRenderer::CallbackObject::Message` | - |
| 2 | `0x141d280f0` | `NiRenderer::CallbackObject::Warning` | - |
| 3 | `0x141d26fd0` | `NiRenderer::CallbackObject::Error` | - |

## NiRenderListProcessor

**class** · size 0x10 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f51f80` · source - (RTTI only) · status rtti-only

RTTI `NiRenderListProcessor` · TD `0x143a69240` · 1 RTTI vftables, 6 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f51f80` · subobject +0x0 · 6 slots

COL `0x1432af938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b0270` | `FUN_1416b0270` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416b0e60` | `NiRenderListProcessor::GetRTTI` | - |
| 3 | `0x141d28240` | `NiRenderListProcessor::PreRenderProcessList` | - |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d282b0` | `NiRenderListProcessor::ReleaseCaches` | - |

## NiRenderStep

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiRenderStep` · TD `0x143a73380` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiRenderView

**class** · size 0x38 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142e33e50` · source - (RTTI only) · status rtti-only

RTTI `NiRenderView` · TD `0x143a77608` · 1 RTTI vftables, 5 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e33e50` · subobject +0x0 · 5 slots

COL `0x1432726a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d9e370` | `NiRenderView::~NiRenderView` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140d9e480` | `NiRenderView::GetRTTI` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiSearchPath

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiSearchPath` · TD `0x143a8d550` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiSequenceData::ActivationCallback

**class** · size unknown · namespace `NiSequenceData` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiSequenceData::ActivationCallback` · TD `0x143a76ed0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiShader

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiShader` · TD `0x143a76ff0` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiShaderSortProcessor

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiShaderSortProcessor` · TD `0x143a693d8` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiShadowClickGenerator

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiShadowClickGenerator` · TD `0x143a8d578` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiShadowClickValidator

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiShadowClickValidator` · TD `0x143a8d6c8` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiShadowCubeMap

**class** · size 0x50 (scan) · bases `NiShadowMap`, `efd::MemObject` (RTTI) · vftable `0x142f7de68` · source - (RTTI only) · status rtti-only

RTTI `NiShadowCubeMap` · TD `0x143a96878` · 1 RTTI vftables, 2 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiShadowMap` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f7de68` · subobject +0x0 · 2 slots

COL `0x1432b87f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418071b0` | `NiShadowCubeMap::GetRTTI` | - |
| 1 | `0x1418068f0` | `NiShadowCubeMap::~NiShadowCubeMap` | - |

## NiShadowMap

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f7de50` · source - (RTTI only) · status rtti-only

RTTI `NiShadowMap` · TD `0x143a96850` · 1 RTTI vftables, 2 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f7de50` · subobject +0x0 · 2 slots

COL `0x1432b8778` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418071c0` | `NiShadowMap::GetRTTI` | - |
| 1 | `0x141806950` | `NiShadowMap::~NiShadowMap` | - |

## NiShadowVisitor

**class** · size 0x8 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f27248` · source - (RTTI only) · status rtti-only

RTTI `NiShadowVisitor` · TD `0x143a8d5a8` · 1 RTTI vftables, 5 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f27248` · subobject +0x0 · 5 slots

COL `0x1432a07f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14150c240` | `NiShadowVisitor::GetRTTI` | - |
| 1 | `0x14150c100` | `NiShadowVisitor::~NiShadowVisitor` | - |
| 2 | `0x141d73550` | `NiShadowVisitor::PopulateCasterList` | - |
| 3 | `0x141d736d0` | `NiShadowVisitor::PopulateReceiverList` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiSingleInterpController

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiSingleInterpController` · TD `0x143a68f20` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiStencilProperty

**class** · size 0x40 (scan) · bases `NiProperty`, `NiObjectNET`, `NiObject`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142dc2830` · source - (RTTI only) · status rtti-only

RTTI `NiStencilProperty` · TD `0x143a6a348` · 1 RTTI vftables, 20 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiProperty` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `NiObjectNET` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dc2830` · subobject +0x0 · 20 slots

COL `0x1432583d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a0ad10` | `NiStencilProperty::~NiStencilProperty` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a0b030` | `NiStencilProperty::GetRTTI` | - |
| 3 | `0x141d2d950` | `NiStencilProperty::CreateClone` | - |
| 4 | `0x141d2e1a0` | `NiStencilProperty::LoadBinary` | - |
| 5 | `0x141d2e190` | `NiStencilProperty::LinkObject` | - |
| 6 | `0x141d2e450` | `NiStencilProperty::RegisterStreamables` | - |
| 7 | `0x141d2e460` | `NiStencilProperty::SaveBinary` | - |
| 8 | `0x141d2e140` | `NiStencilProperty::IsEqual` | - |
| 9 | `0x141d2dd30` | `NiStencilProperty::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d184e0` | `NiObjectNET::ProcessClone` | - |
| 12 | `0x141d183b0` | `NiObjectNET::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x140a0b720` | `NiStencilProperty::Type` | - |
| 19 | `0x141d18d90` | `NiProperty::Update` | - |

## NiTArray<class NiDX9AdapterDesc const *, class NiTMallocInterface<class NiDX9AdapterDesc const *>>

**class** · size 0x18 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f25350` · source - (RTTI only) · status rtti-only

RTTI `NiTArray<class NiDX9AdapterDesc const *, class NiTMallocInterface<class NiDX9AdapterDesc const *>>` · TD `0x143a8cdc0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f25350` · subobject +0x0 · 1 slots

COL `0x14329f4a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efbd0` | `NiTArray::~NiTArray` | - |

## NiTArray<class NiDX9AdapterDesc::ModeDesc const *, class NiTMallocInterface<class NiDX9AdapterDesc::ModeDesc const *>>

**class** · size 0x18 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f25360` · source - (RTTI only) · status rtti-only

RTTI `NiTArray<class NiDX9AdapterDesc::ModeDesc const *, class NiTMallocInterface<class NiDX9AdapterDesc::ModeDesc const *>>` · TD `0x143a8ce30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f25360` · subobject +0x0 · 1 slots

COL `0x14329f520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efb70` | `NiTArray::~NiTArray` | - |

## NiTArray<class NiFixedString, class NiTNewInterface<class NiFixedString>>

**class** · size 0x18 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f252d0` · source - (RTTI only) · status rtti-only

RTTI `NiTArray<class NiFixedString, class NiTNewInterface<class NiFixedString>>` · TD `0x143a8cd30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f252d0` · subobject +0x0 · 1 slots

COL `0x14329f348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efc30` | `NiTArray::~NiTArray` | - |

## NiTArray<enum NiDX9Renderer::DepthStencilFormat, class NiTMallocInterface<enum NiDX9Renderer::DepthStencilFormat>>

**class** · size 0x18 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f25390` · source - (RTTI only) · status rtti-only

RTTI `NiTArray<enum NiDX9Renderer::DepthStencilFormat, class NiTMallocInterface<enum NiDX9Renderer::DepthStencilFormat>>` · TD `0x143a8cfb0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f25390` · subobject +0x0 · 1 slots

COL `0x14329f6a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efc90` | `NiTArray::~NiTArray` | - |

## NiTArray<enum NiDX9Renderer::FrameBufferFormat, class NiTMallocInterface<enum NiDX9Renderer::FrameBufferFormat>>

**class** · size 0x18 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f25380` · source - (RTTI only) · status rtti-only

RTTI `NiTArray<enum NiDX9Renderer::FrameBufferFormat, class NiTMallocInterface<enum NiDX9Renderer::FrameBufferFormat>>` · TD `0x143a8cf30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f25380` · subobject +0x0 · 1 slots

COL `0x14329f620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efcf0` | `NiTArray::~NiTArray` | - |

## NiTArray<enum NiDX9Renderer::FramebufferMode, class NiTMallocInterface<enum NiDX9Renderer::FramebufferMode>>

**class** · size 0x18 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f25370` · source - (RTTI only) · status rtti-only

RTTI `NiTArray<enum NiDX9Renderer::FramebufferMode, class NiTMallocInterface<enum NiDX9Renderer::FramebufferMode>>` · TD `0x143a8ceb0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f25370` · subobject +0x0 · 1 slots

COL `0x14329f5a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efd50` | `NiTArray::~NiTArray` | - |

## NiTerrainCullingProcess

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiTerrainCullingProcess` · TD `0x143a951f8` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiTerrainShadowClickValidator

**class** · size 0x38 (scan) · bases `NiShadowClickValidator`, `NiRenderClickValidator`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f271b8` · source - (RTTI only) · status rtti-only

RTTI `NiTerrainShadowClickValidator` · TD `0x143a8d690` · 1 RTTI vftables, 4 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiShadowClickValidator` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `NiRenderClickValidator` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f271b8` · subobject +0x0 · 4 slots

COL `0x1432a0658` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14150b2d0` | `NiTerrainShadowClickValidator::`<br>`~NiTerrainShadowClickValidator` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14150b460` | `NiTerrainShadowClickValidator::GetRTTI` | - |
| 3 | `0x141f44c50` | `NiTerrainShadowClickValidator::`<br>`ValidateClick` | - |

## NiTextKeyMatch

**class** · size 0x20 (scan) · bases `NiObject`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f6caa8` · source - (RTTI only) · status rtti-only

RTTI `NiTextKeyMatch` · TD `0x143a95a40` · 1 RTTI vftables, 19 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f6caa8` · subobject +0x0 · 19 slots

COL `0x1432b5678` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c07e0` | `NiTextKeyMatch::~NiTextKeyMatch` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1417c0a20` | `NiTextKeyMatch::GetRTTI` | - |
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
| 18 | `0x1417c0a40` | `NiTextKeyMatch::IsKeyMatch` | - |

## NiTexturePalette

**class** · size 0x10 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f26428` · source - (RTTI only) · status rtti-only

RTTI `NiTexturePalette` · TD `0x143a8d118` · 1 RTTI vftables, 4 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f26428` · subobject +0x0 · 4 slots

COL `0x14329f930` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414fc6c0` | `NiTexturePalette::~NiTexturePalette` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTexturingProperty::Map

**class** · size unknown · namespace `NiTexturingProperty` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiTexturingProperty::Map` · TD `0x143a733a8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiTexturingProperty::ShaderMap

**class** · size 0x28 (scan) · bases `NiTexturingProperty::Map`, `efd::MemObject` (RTTI) · namespace `NiTexturingProperty` · vftable `0x142e14468` · source - (RTTI only) · status rtti-only

RTTI `NiTexturingProperty::ShaderMap` · TD `0x143a733d8` · 1 RTTI vftables, 4 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTexturingProperty:`<br>`:Map` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e14468` · subobject +0x0 · 4 slots

COL `0x14326a618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c8f700` | `ShaderMap::NiTexturingProperty::`<br>`~NiTexturingProperty` | - |
| 1 | `0x141d201c0` | `NiTexturingProperty::ShaderMap::LoadBinary` | - |
| 2 | `0x141d20720` | `NiTexturingProperty::ShaderMap::SaveBinary` | - |
| 3 | `0x140c8f7e0` | `NiTexturingProperty::ShaderMap::GetClassID` | - |

## NiTimeController

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiTimeController` · TD `0x143a68dc0` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiTList<int>

**class** · size 0x20 (scan) · bases `NiTPointerListBase<class DFALL<int>, int>`, `NiTListBase<class DFALL<int>, int>`, `efd::MemObject` (RTTI) · vftable `0x142f520e0` · source - (RTTI only) · status rtti-only

RTTI `NiTList<int>` · TD `0x143a93268` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTPointerListBase<`<br>`class DFALL<int>,`<br>`int>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiTListBase<class`<br>`DFALL<int>, int>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f520e0` · subobject +0x0 · 3 slots

COL `0x1432afc20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416aff70` | `NiTList::~NiTList` | - |
| 1 | `0x1416b1d50` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x1416b0770` | `NiTPointerListBase::DeleteItem` | - |

## NiTListBase<class DFALL<int>, int>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f520a0` · source - (RTTI only) · status rtti-only

RTTI `NiTListBase<class DFALL<int>, int>` · TD `0x143a932d0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f520a0` · subobject +0x0 · 3 slots

COL `0x1432afd90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416affd0` | `NiTListBase::~NiTListBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiAVObject>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142e33e80` · source - (RTTI only) · status rtti-only

RTTI `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiAVObject>>` · TD `0x143a775a0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e33e80` · subobject +0x0 · 3 slots

COL `0x1432727e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d9e190` | `NiTListBase::~NiTListBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderClick>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f17960` · source - (RTTI only) · status rtti-only

RTTI `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderClick>>` · TD `0x143a8b440` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f17960` · subobject +0x0 · 3 slots

COL `0x14329b6c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141475140` | `NiTListBase::~NiTListBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderView>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f17a30` · source - (RTTI only) · status rtti-only

RTTI `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderView>>` · TD `0x143a8b590` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f17a30` · subobject +0x0 · 3 slots

COL `0x14329b8e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414751a0` | `NiTListBase::~NiTListBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTListBase<class NiTPointerAllocator<unsigned __int64>, class NiAVObject *>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f252f0` · source - (RTTI only) · status rtti-only

RTTI `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class NiAVObject *>` · TD `0x143a8ccb0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f252f0` · subobject +0x0 · 3 slots

COL `0x14329f3f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efdb0` | `NiTListBase::~NiTListBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTMapBase<class NiTPointerAllocator<unsigned __int64>, char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142e320f8` · source - (RTTI only) · status rtti-only

RTTI `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>` · TD `0x143a76a50` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e320f8` · subobject +0x0 · 5 slots

COL `0x143271118` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83ba0` | `NiTMapBase::~NiTMapBase` | - |
| 1 | `0x140d860d0` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d84610` | `NiTMapBase::ClearValue` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiDynamicEffectState *, class NiShaderSortProcessor::PerEffectBucket *, class NiTMapHashFunctor<class NiDynamicEffectState *>, class NiTMapEqualsFunctor<class NiDynamicEffectState *>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f22e18` · source - (RTTI only) · status rtti-only

RTTI `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiDynamicEffectState *, class NiShaderSortProcessor::PerEffectBucket *, class NiTMapHashFunctor<class NiDynamicEffectState *>, class NiTMapEqualsFunctor<class NiDynamicEffectState *>>` · TD `0x143a8caf0` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f22e18` · subobject +0x0 · 5 slots

COL `0x14329f080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414e5b90` | `NiTMapBase::~NiTMapBase` | - |
| 1 | `0x1414e7260` | `NiTMapBase::SetValue` | - |
| 2 | `0x1414e5e80` | `NiTMapBase::ClearValue` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiObject *, bool, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142e32218` · source - (RTTI only) · status rtti-only

RTTI `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiObject *, bool, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>` · TD `0x143a76d70` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e32218` · subobject +0x0 · 5 slots

COL `0x143271328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83b40` | `NiTMapBase::~NiTMapBase` | - |
| 1 | `0x140d860a0` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d84600` | `NiTMapBase::ClearValue` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiObject *, class NiObject *, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142e321b8` · source - (RTTI only) · status rtti-only

RTTI `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiObject *, class NiObject *, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>` · TD `0x143a76c40` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e321b8` · subobject +0x0 · 5 slots

COL `0x143271300` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83ae0` | `NiTMapBase::~NiTMapBase` | - |
| 1 | `0x140d86060` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d845f0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiRenderObject *, class NiMaterial const *, class NiTMapHashFunctor<class NiRenderObject *>, class NiTMapEqualsFunctor<class NiRenderObject *>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142f218a8` · source - (RTTI only) · status rtti-only

RTTI `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiRenderObject *, class NiMaterial const *, class NiTMapHashFunctor<class NiRenderObject *>, class NiTMapEqualsFunctor<class NiRenderObject *>>` · TD `0x143a8c7d0` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f218a8` · subobject +0x0 · 5 slots

COL `0x14329ea30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d1600` | `NiTMapBase::~NiTMapBase` | - |
| 1 | `0x1414d1c10` | `NiTMapBase::SetValue` | - |
| 2 | `0x1414d17e0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTMapBase<class NiTPointerAllocator<unsigned __int64>, unsigned int, class NiKFMTool::Sequence *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142e32020` · source - (RTTI only) · status rtti-only

RTTI `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, unsigned int, class NiKFMTool::Sequence *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>` · TD `0x143a76800` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e32020` · subobject +0x0 · 5 slots

COL `0x143270e28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d839c0` | `NiTMapBase::~NiTMapBase` | - |
| 1 | `0x140d85fd0` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d845c0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTMapBase<class NiTPointerAllocator<unsigned __int64>, unsigned int, class NiKFMTool::SequenceGroup *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142e32080` · source - (RTTI only) · status rtti-only

RTTI `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, unsigned int, class NiKFMTool::SequenceGroup *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>` · TD `0x143a76910` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e32080` · subobject +0x0 · 5 slots

COL `0x143270f30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83a20` | `NiTMapBase::~NiTMapBase` | - |
| 1 | `0x140d86000` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d845d0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTMapBase<class NiTPointerAllocator<unsigned __int64>, unsigned int, class NiKFMTool::Transition *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>

**class** · size 0x20 (scan) · bases `efd::MemObject` (RTTI) · vftable `0x142e31fc0` · source - (RTTI only) · status rtti-only

RTTI `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, unsigned int, class NiKFMTool::Transition *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>` · TD `0x143a766f0` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e31fc0` · subobject +0x0 · 5 slots

COL `0x143270d20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83a80` | `NiTMapBase::~NiTMapBase` | - |
| 1 | `0x140d86030` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d845e0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiTObjectArray<class NiFixedString>

**class** · size 0x18 (scan) · bases `NiTArray<class NiFixedString, class NiTNewInterface<class NiFixedString>>`, `efd::MemObject` (RTTI) · vftable `0x142f252e0` · source - (RTTI only) · status rtti-only

RTTI `NiTObjectArray<class NiFixedString>` · TD `0x143a8cd88` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTArray<class`<br>`NiFixedString, class`<br>`NiTNewInterface<`<br>`class NiFixedString>`<br>`>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f252e0` · subobject +0x0 · 1 slots

COL `0x14329f418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efe10` | `NiTObjectArray::~NiTObjectArray` | - |

## NiTPointerList<class efd::SmartPointer<class NiAVObject>>

**class** · size 0x20 (scan) · bases `NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiAVObject>>`, `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiAVObject>>`, `efd::MemObject` (RTTI) · vftable `0x142e33ec0` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerList<class efd::SmartPointer<class NiAVObject>>` · TD `0x143a774e0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTPointerListBase<`<br>`class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class efd::`<br>`SmartPointer<class`<br>`NiAVObject>>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiTListBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class efd::`<br>`SmartPointer<class`<br>`NiAVObject>>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e33ec0` · subobject +0x0 · 3 slots

COL `0x143272560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d9e1f0` | `NiTPointerList::~NiTPointerList` | - |
| 1 | `0x140d9e490` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x140d9e3d0` | `NiTPointerListBase::DeleteItem` | - |

## NiTPointerList<class efd::SmartPointer<class NiRenderClick>>

**class** · size 0x20 (scan) · bases `NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderClick>>`, `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderClick>>`, `efd::MemObject` (RTTI) · vftable `0x142f179a0` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerList<class efd::SmartPointer<class NiRenderClick>>` · TD `0x143a8b630` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTPointerListBase<`<br>`class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class efd::`<br>`SmartPointer<class`<br>`NiRenderClick>>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiTListBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class efd::`<br>`SmartPointer<class`<br>`NiRenderClick>>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f179a0` · subobject +0x0 · 3 slots

COL `0x14329b988` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141475200` | `NiTPointerList::~NiTPointerList` | - |
| 1 | `0x141475dd0` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x141475a70` | `NiTPointerListBase::DeleteItem` | - |

## NiTPointerList<class efd::SmartPointer<class NiRenderView>>

**class** · size 0x20 (scan) · bases `NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderView>>`, `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderView>>`, `efd::MemObject` (RTTI) · vftable `0x142f17a70` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerList<class efd::SmartPointer<class NiRenderView>>` · TD `0x143a8b4d0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTPointerListBase<`<br>`class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class efd::`<br>`SmartPointer<class`<br>`NiRenderView>>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiTListBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class efd::`<br>`SmartPointer<class`<br>`NiRenderView>>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f17a70` · subobject +0x0 · 3 slots

COL `0x14329b778` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141475260` | `NiTPointerList::~NiTPointerList` | - |
| 1 | `0x141475df0` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x141475ab0` | `NiTPointerListBase::DeleteItem` | - |

## NiTPointerList<class NiAVObject *>

**class** · size 0x20 (scan) · bases `NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class NiAVObject *>`, `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class NiAVObject *>`, `efd::MemObject` (RTTI) · vftable `0x142f25330` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerList<class NiAVObject *>` · TD `0x143a8cc10` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTPointerListBase<`<br>`class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class NiAVObject *>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiTListBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class NiAVObject *>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f25330` · subobject +0x0 · 3 slots

COL `0x14329f180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efe70` | `NiTPointerList::~NiTPointerList` | - |
| 1 | `0x1414f0630` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x1414f0320` | `NiTPointerListBase::DeleteItem` | - |

## NiTPointerListBase<class DFALL<int>, int>

**class** · size 0x20 (scan) · bases `NiTListBase<class DFALL<int>, int>`, `efd::MemObject` (RTTI) · vftable `0x142f520c0` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerListBase<class DFALL<int>, int>` · TD `0x143a93290` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTListBase<class`<br>`DFALL<int>, int>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f520c0` · subobject +0x0 · 3 slots

COL `0x1432afd68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b0030` | `NiTPointerListBase::~NiTPointerListBase` | - |
| 1 | `0x1416b1d50` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x1416b0770` | `NiTPointerListBase::DeleteItem` | - |

## NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiAVObject>>

**class** · size 0x20 (scan) · bases `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiAVObject>>`, `efd::MemObject` (RTTI) · vftable `0x142e33ea0` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiAVObject>>` · TD `0x143a77530` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTListBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class efd::`<br>`SmartPointer<class`<br>`NiAVObject>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e33ea0` · subobject +0x0 · 3 slots

COL `0x1432727c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d9e250` | `NiTPointerListBase::~NiTPointerListBase` | - |
| 1 | `0x140d9e490` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x140d9e3d0` | `NiTPointerListBase::DeleteItem` | - |

## NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderClick>>

**class** · size 0x20 (scan) · bases `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderClick>>`, `efd::MemObject` (RTTI) · vftable `0x142f17980` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderClick>>` · TD `0x143a8b3d0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTListBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class efd::`<br>`SmartPointer<class`<br>`NiRenderClick>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f17980` · subobject +0x0 · 3 slots

COL `0x14329b5e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414752c0` | `NiTPointerListBase::~NiTPointerListBase` | - |
| 1 | `0x141475dd0` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x141475a70` | `NiTPointerListBase::DeleteItem` | - |

## NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderView>>

**class** · size 0x20 (scan) · bases `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderView>>`, `efd::MemObject` (RTTI) · vftable `0x142f17a50` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class efd::SmartPointer<class NiRenderView>>` · TD `0x143a8b520` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTListBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class efd::`<br>`SmartPointer<class`<br>`NiRenderView>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f17a50` · subobject +0x0 · 3 slots

COL `0x14329b8c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141475320` | `NiTPointerListBase::~NiTPointerListBase` | - |
| 1 | `0x141475df0` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x141475ab0` | `NiTPointerListBase::DeleteItem` | - |

## NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class NiAVObject *>

**class** · size 0x20 (scan) · bases `NiTListBase<class NiTPointerAllocator<unsigned __int64>, class NiAVObject *>`, `efd::MemObject` (RTTI) · vftable `0x142f25310` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerListBase<class NiTPointerAllocator<unsigned __int64>, class NiAVObject *>` · TD `0x143a8cc50` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTListBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class NiAVObject *>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f25310` · subobject +0x0 · 3 slots

COL `0x14329f3c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414efed0` | `NiTPointerListBase::~NiTPointerListBase` | - |
| 1 | `0x1414f0630` | `NiTPointerListBase::NewItem` | - |
| 2 | `0x1414f0320` | `NiTPointerListBase::DeleteItem` | - |

## NiTPointerMap<char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>

**class** · size 0x20 (scan) · bases `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>`, `efd::MemObject` (RTTI) · vftable `0x142e32128` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerMap<char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>` · TD `0x143a769e0` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`char const *, class`<br>`NiSequenceData *,`<br>`class`<br>`NiStringHashFunctor,`<br>`class`<br>`NiStringEqualsFunctor>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e32128` · subobject +0x0 · 5 slots

COL `0x143270fa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83de0` | `NiTPointerMap::~NiTPointerMap` | - |
| 1 | `0x140d860d0` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d84610` | `NiTMapBase::ClearValue` | - |
| 3 | `0x140d853a0` | `NiTPointerMap::NewItem` | - |
| 4 | `0x140d84a00` | `NiTPointerMap::DeleteItem` | - |

## NiTPointerMap<class NiDynamicEffectState *, class NiShaderSortProcessor::PerEffectBucket *, class NiTMapHashFunctor<class NiDynamicEffectState *>, class NiTMapEqualsFunctor<class NiDynamicEffectState *>>

**class** · size 0x20 (scan) · bases `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiDynamicEffectState *, class NiShaderSortProcessor::PerEffectBucket *, class NiTMapHashFunctor<class NiDynamicEffectState *>, class NiTMapEqualsFunctor<class NiDynamicEffectState *>>`, `efd::MemObject` (RTTI) · vftable `0x142f22e48` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerMap<class NiDynamicEffectState *, class NiShaderSortProcessor::PerEffectBucket *, class NiTMapHashFunctor<class NiDynamicEffectState *>, class NiTMapEqualsFunctor<class NiDynamicEffectState *>>` · TD `0x143a8ca20` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class`<br>`NiDynamicEffectState`<br>`*, class`<br>`NiShaderSortProcessor:`<br>`:PerEffectBucket *,`<br>`class`<br>`NiTMapHashFunctor<`<br>`class`<br>`NiDynamicEffectState`<br>`*>, class`<br>`NiTMapEqualsFunctor<`<br>`class`<br>`NiDynamicEffectState`<br>`*>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f22e48` · subobject +0x0 · 5 slots

COL `0x14329efa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414e5bf0` | `NiTPointerMap::~NiTPointerMap` | - |
| 1 | `0x1414e7260` | `NiTMapBase::SetValue` | - |
| 2 | `0x1414e5e80` | `NiTMapBase::ClearValue` | - |
| 3 | `0x1414e68a0` | `NiTPointerMap::NewItem` | - |
| 4 | `0x1414e5ef0` | `NiTPointerMap::DeleteItem` | - |

## NiTPointerMap<class NiObject *, bool, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>

**class** · size 0x20 (scan) · bases `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiObject *, bool, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>`, `efd::MemObject` (RTTI) · vftable `0x142e32248` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerMap<class NiObject *, bool, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>` · TD `0x143a76ce0` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class NiObject *,`<br>`bool, class`<br>`NiTMapHashFunctor<`<br>`class NiObject *>,`<br>`class`<br>`NiTMapEqualsFunctor<`<br>`class NiObject *>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e32248` · subobject +0x0 · 5 slots

COL `0x143271220` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83d80` | `NiTPointerMap::~NiTPointerMap` | - |
| 1 | `0x140d860a0` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d84600` | `NiTMapBase::ClearValue` | - |
| 3 | `0x140d85380` | `NiTPointerMap::NewItem` | - |
| 4 | `0x140d849c0` | `NiTPointerMap::DeleteItem` | - |

## NiTPointerMap<class NiObject *, class NiObject *, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>

**class** · size 0x20 (scan) · bases `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiObject *, class NiObject *, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>`, `efd::MemObject` (RTTI) · vftable `0x142e321e8` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerMap<class NiObject *, class NiObject *, class NiTMapHashFunctor<class NiObject *>, class NiTMapEqualsFunctor<class NiObject *>>` · TD `0x143a76bb0` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class NiObject *,`<br>`class NiObject *,`<br>`class`<br>`NiTMapHashFunctor<`<br>`class NiObject *>,`<br>`class`<br>`NiTMapEqualsFunctor<`<br>`class NiObject *>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e321e8` · subobject +0x0 · 5 slots

COL `0x143271140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83d20` | `NiTPointerMap::~NiTPointerMap` | - |
| 1 | `0x140d86060` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d845f0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x140d85360` | `NiTPointerMap::NewItem` | - |
| 4 | `0x140d84980` | `NiTPointerMap::DeleteItem` | - |

## NiTPointerMap<class NiRenderObject *, class NiMaterial const *, class NiTMapHashFunctor<class NiRenderObject *>, class NiTMapEqualsFunctor<class NiRenderObject *>>

**class** · size 0x20 (scan) · bases `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, class NiRenderObject *, class NiMaterial const *, class NiTMapHashFunctor<class NiRenderObject *>, class NiTMapEqualsFunctor<class NiRenderObject *>>`, `efd::MemObject` (RTTI) · vftable `0x142f218d8` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerMap<class NiRenderObject *, class NiMaterial const *, class NiTMapHashFunctor<class NiRenderObject *>, class NiTMapEqualsFunctor<class NiRenderObject *>>` · TD `0x143a8c720` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`class NiRenderObject`<br>`*, class NiMaterial`<br>`const *, class`<br>`NiTMapHashFunctor<`<br>`class NiRenderObject`<br>`*>, class`<br>`NiTMapEqualsFunctor<`<br>`class NiRenderObject`<br>`*>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f218d8` · subobject +0x0 · 5 slots

COL `0x14329e810` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d1660` | `NiTPointerMap::~NiTPointerMap` | - |
| 1 | `0x1414d1c10` | `NiTMapBase::SetValue` | - |
| 2 | `0x1414d17e0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x1414d1a20` | `NiTPointerMap::NewItem` | - |
| 4 | `0x1414d17f0` | `NiTPointerMap::DeleteItem` | - |

## NiTPointerMap<unsigned int, class NiKFMTool::Sequence *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>

**class** · size 0x20 (scan) · bases `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, unsigned int, class NiKFMTool::Sequence *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>`, `efd::MemObject` (RTTI) · vftable `0x142e32050` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerMap<unsigned int, class NiKFMTool::Sequence *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>` · TD `0x143a76780` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`unsigned int, class`<br>`NiKFMTool::Sequence`<br>`*, class`<br>`NiTMapHashFunctor<`<br>`unsigned int>, class`<br>`NiTMapEqualsFunctor<`<br>`unsigned int>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e32050` · subobject +0x0 · 5 slots

COL `0x143270d48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83c00` | `NiTPointerMap::~NiTPointerMap` | - |
| 1 | `0x140d85fd0` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d845c0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x140d85300` | `NiTPointerMap::NewItem` | - |
| 4 | `0x140d848c0` | `NiTPointerMap::DeleteItem` | - |

## NiTPointerMap<unsigned int, class NiKFMTool::SequenceGroup *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>

**class** · size 0x20 (scan) · bases `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, unsigned int, class NiKFMTool::SequenceGroup *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>`, `efd::MemObject` (RTTI) · vftable `0x142e320b0` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerMap<unsigned int, class NiKFMTool::SequenceGroup *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>` · TD `0x143a76890` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`unsigned int, class`<br>`NiKFMTool::`<br>`SequenceGroup *,`<br>`class`<br>`NiTMapHashFunctor<`<br>`unsigned int>, class`<br>`NiTMapEqualsFunctor<`<br>`unsigned int>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e320b0` · subobject +0x0 · 5 slots

COL `0x143270e50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83c60` | `NiTPointerMap::~NiTPointerMap` | - |
| 1 | `0x140d86000` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d845d0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x140d85320` | `NiTPointerMap::NewItem` | - |
| 4 | `0x140d84900` | `NiTPointerMap::DeleteItem` | - |

## NiTPointerMap<unsigned int, class NiKFMTool::Transition *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>

**class** · size 0x20 (scan) · bases `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, unsigned int, class NiKFMTool::Transition *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>`, `efd::MemObject` (RTTI) · vftable `0x142e31ff0` · source - (RTTI only) · status rtti-only

RTTI `NiTPointerMap<unsigned int, class NiKFMTool::Transition *, class NiTMapHashFunctor<unsigned int>, class NiTMapEqualsFunctor<unsigned int>>` · TD `0x143a76670` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`unsigned int, class`<br>`NiKFMTool::`<br>`Transition *, class`<br>`NiTMapHashFunctor<`<br>`unsigned int>, class`<br>`NiTMapEqualsFunctor<`<br>`unsigned int>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e31ff0` · subobject +0x0 · 5 slots

COL `0x143270c40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83cc0` | `NiTPointerMap::~NiTPointerMap` | - |
| 1 | `0x140d86030` | `NiTMapBase::SetValue` | - |
| 2 | `0x140d845e0` | `NiTMapBase::ClearValue` | - |
| 3 | `0x140d85340` | `NiTPointerMap::NewItem` | - |
| 4 | `0x140d84940` | `NiTPointerMap::DeleteItem` | - |

## NiTransformInterpolator

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiTransformInterpolator` · TD `0x143a6a778` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiTStringPointerMap<class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>

**class** · size 0x28 (scan) · bases `NiTStringTemplateMap<class NiTPointerMap<char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>`, `NiTPointerMap<char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>`, `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>`, `efd::MemObject` (RTTI) · vftable `0x142e32188` · source - (RTTI only) · status rtti-only

RTTI `NiTStringPointerMap<class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>` · TD `0x143a76e10` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTStringTemplateMap<`<br>`class NiTPointerMap<`<br>`char const *, class`<br>`NiSequenceData *,`<br>`class`<br>`NiStringHashFunctor,`<br>`class`<br>`NiStringEqualsFunctor>`<br>`, class NiSequenceData`<br>`*, class`<br>`NiStringHashFunctor,`<br>`class`<br>`NiStringEqualsFunctor>` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `NiTPointerMap<char`<br>`const *, class`<br>`NiSequenceData *,`<br>`class`<br>`NiStringHashFunctor,`<br>`class`<br>`NiStringEqualsFunctor>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`char const *, class`<br>`NiSequenceData *,`<br>`class`<br>`NiStringHashFunctor,`<br>`class`<br>`NiStringEqualsFunctor>` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e32188` · subobject +0x0 · 5 slots

COL `0x143271350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83e40` | `NiTStringPointerMap::~NiTStringPointerMap` | - |
| 1 | `0x140d86110` | `NiTStringTemplateMap::SetValue` | - |
| 2 | `0x140d84620` | `NiTStringTemplateMap::ClearValue` | - |
| 3 | `0x140d853a0` | `NiTPointerMap::NewItem` | - |
| 4 | `0x140d84a00` | `NiTPointerMap::DeleteItem` | - |

## NiTStringTemplateMap<class NiTPointerMap<char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>

**class** · size 0x28 (scan) · bases `NiTPointerMap<char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>`, `NiTMapBase<class NiTPointerAllocator<unsigned __int64>, char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>`, `efd::MemObject` (RTTI) · vftable `0x142e32158` · source - (RTTI only) · status rtti-only

RTTI `NiTStringTemplateMap<class NiTPointerMap<char const *, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>, class NiSequenceData *, class NiStringHashFunctor, class NiStringEqualsFunctor>` · TD `0x143a76ae0` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTPointerMap<char`<br>`const *, class`<br>`NiSequenceData *,`<br>`class`<br>`NiStringHashFunctor,`<br>`class`<br>`NiStringEqualsFunctor>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiTMapBase<class`<br>`NiTPointerAllocator<`<br>`unsigned __int64>,`<br>`char const *, class`<br>`NiSequenceData *,`<br>`class`<br>`NiStringHashFunctor,`<br>`class`<br>`NiStringEqualsFunctor>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e32158` · subobject +0x0 · 5 slots

COL `0x143271088` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d83ea0` | `NiTStringTemplateMap::~NiTStringTemplateMap` | - |
| 1 | `0x140d86110` | `NiTStringTemplateMap::SetValue` | - |
| 2 | `0x140d84620` | `NiTStringTemplateMap::ClearValue` | - |
| 3 | `0x140d853a0` | `NiTPointerMap::NewItem` | - |
| 4 | `0x140d84a00` | `NiTPointerMap::DeleteItem` | - |

## NiUpdateProcess

**class** · size 0x20 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f62f18` · source - (RTTI only) · status rtti-only

RTTI `NiUpdateProcess` · TD `0x143a95440` · 1 RTTI vftables, 5 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f62f18` · subobject +0x0 · 5 slots

COL `0x1432b46d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14176f9d0` | `NiUpdateProcess::~NiUpdateProcess` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14176fa40` | `NiUpdateProcess::GetRTTI` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiVertexColorProperty

**class** · size 0x38 (scan) · bases `NiProperty`, `NiObjectNET`, `NiObject`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142db2650` · source - (RTTI only) · status rtti-only

RTTI `NiVertexColorProperty` · TD `0x143a68aa0` · 1 RTTI vftables, 20 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiProperty` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `NiObjectNET` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db2650` · subobject +0x0 · 20 slots

COL `0x143254408` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140980040` | `NiVertexColorProperty::`<br>`~NiVertexColorProperty` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1409803d0` | `NiVertexColorProperty::GetRTTI` | - |
| 3 | `0x141d22770` | `NiVertexColorProperty::CreateClone` | - |
| 4 | `0x141d22b90` | `NiVertexColorProperty::LoadBinary` | - |
| 5 | `0x141d22b80` | `NiVertexColorProperty::LinkObject` | - |
| 6 | `0x141d22c80` | `NiVertexColorProperty::RegisterStreamables` | - |
| 7 | `0x141d22c90` | `NiVertexColorProperty::SaveBinary` | - |
| 8 | `0x141d22b30` | `NiVertexColorProperty::IsEqual` | - |
| 9 | `0x141d22a00` | `NiVertexColorProperty::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d184e0` | `NiObjectNET::ProcessClone` | - |
| 12 | `0x141d183b0` | `NiObjectNET::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x140981140` | `NiVertexColorProperty::Type` | - |
| 19 | `0x141d18d90` | `NiProperty::Update` | - |

## NiViewRenderClick

**class** · size 0xd0 (scan) · bases `NiRenderClick`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f17a90` · source - (RTTI only) · status rtti-only

RTTI `NiViewRenderClick` · TD `0x143a8b4a8` · 1 RTTI vftables, 8 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRenderClick` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f17a90` · subobject +0x0 · 8 slots

COL `0x14329b6e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414754e0` | `NiViewRenderClick::~NiViewRenderClick` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141475d40` | `NiViewRenderClick::GetRTTI` | - |
| 3 | `0x141d2b3e0` | `NiViewRenderClick::GetNumObjectsDrawn` | - |
| 4 | `0x141d2b3d0` | `NiViewRenderClick::GetCullTime` | - |
| 5 | `0x141d2b3f0` | `NiViewRenderClick::GetRenderTime` | - |
| 6 | `0x141d2b600` | `NiViewRenderClick::ReleaseCaches` | - |
| 7 | `0x141d2b400` | `NiViewRenderClick::PerformRendering` | - |

## NiVisualTracker::GraphCallbackObject

**class** · size 0x8 (scan) · bases `efd::MemObject` (RTTI) · namespace `NiVisualTracker` · vftable `0x142f20080` · source - (RTTI only) · status rtti-only

RTTI `NiVisualTracker::GraphCallbackObject` · TD `0x143a8c3a8` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f20080` · subobject +0x0 · 3 slots

COL `0x14329df68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414bc620` | `GraphCallbackObject::NiVisualTracker::`<br>`~NiVisualTracker` | - |
| 1 | `0x1414bc680` | `NiVisualTracker::GraphCallbackObject::`<br>`TakeSample` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## NiVisualTrackerBase

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `NiVisualTrackerBase` · TD `0x143a83100` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NiWireframeProperty

**class** · size 0x38 (scan) · bases `NiProperty`, `NiObjectNET`, `NiObject`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142dc28d8` · source - (RTTI only) · status rtti-only

RTTI `NiWireframeProperty` · TD `0x143a6a370` · 1 RTTI vftables, 20 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiProperty` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `NiObjectNET` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dc28d8` · subobject +0x0 · 20 slots

COL `0x143258478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a0ad70` | `NiWireframeProperty::~NiWireframeProperty` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a0b040` | `NiWireframeProperty::GetRTTI` | - |
| 3 | `0x141d2e640` | `NiWireframeProperty::CreateClone` | - |
| 4 | `0x141d2e860` | `NiWireframeProperty::LoadBinary` | - |
| 5 | `0x141d2e850` | `NiWireframeProperty::LinkObject` | - |
| 6 | `0x141d2e8b0` | `NiWireframeProperty::RegisterStreamables` | - |
| 7 | `0x141d2e8c0` | `NiWireframeProperty::SaveBinary` | - |
| 8 | `0x141d2e810` | `NiWireframeProperty::IsEqual` | - |
| 9 | `0x141d2e7a0` | `NiWireframeProperty::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d184e0` | `NiObjectNET::ProcessClone` | - |
| 12 | `0x141d183b0` | `NiObjectNET::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x140a0b730` | `NiWireframeProperty::Type` | - |
| 19 | `0x141d18d90` | `NiProperty::Update` | - |

## NiZBufferProperty

**class** · size 0x38 (scan) · bases `NiProperty`, `NiObjectNET`, `NiObject`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142db26f8` · source - (RTTI only) · status rtti-only

RTTI `NiZBufferProperty` · TD `0x143a68ad0` · 1 RTTI vftables, 20 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiProperty` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `NiObjectNET` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db26f8` · subobject +0x0 · 20 slots

COL `0x1432544a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409800a0` | `NiZBufferProperty::~NiZBufferProperty` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1409803e0` | `NiZBufferProperty::GetRTTI` | - |
| 3 | `0x141d22ea0` | `NiZBufferProperty::CreateClone` | - |
| 4 | `0x141d231d0` | `NiZBufferProperty::LoadBinary` | - |
| 5 | `0x141d231c0` | `NiZBufferProperty::LinkObject` | - |
| 6 | `0x141d23280` | `NiZBufferProperty::RegisterStreamables` | - |
| 7 | `0x141d23290` | `NiZBufferProperty::SaveBinary` | - |
| 8 | `0x141d23150` | `NiZBufferProperty::IsEqual` | - |
| 9 | `0x141d23000` | `NiZBufferProperty::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d184e0` | `NiObjectNET::ProcessClone` | - |
| 12 | `0x141d183b0` | `NiObjectNET::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x140981150` | `NiZBufferProperty::Type` | - |
| 19 | `0x141d18d90` | `NiProperty::Update` | - |

## NxBoxShapeDesc

**class** · size 0x98 (scan) · bases `NxShapeDesc` (RTTI) · vftable `0x142dd53f0` · source - (RTTI only) · status rtti-only

RTTI `NxBoxShapeDesc` · TD `0x143a6c630` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxShapeDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dd53f0` · subobject +0x0 · 3 slots

COL `0x14325d698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae19f0` | `NxBoxShapeDesc::~NxBoxShapeDesc` | - |
| 1 | `0x140ae2ad0` | `NxBoxShapeDesc::setToDefault` | - |
| 2 | `0x140ae26d0` | `NxBoxShapeDesc::isValid` | - |

## NxCapsuleControllerDesc

**class** · size 0x60 (scan) · bases `NxControllerDesc` (RTTI) · vftable `0x142ec6430` · source - (RTTI only) · status rtti-only

RTTI `NxCapsuleControllerDesc` · TD `0x143a84ca8` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxControllerDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ec6430` · subobject +0x0 · 3 slots

COL `0x14328d618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412414b0` | `NxCapsuleControllerDesc::`<br>`~NxCapsuleControllerDesc` | - |
| 1 | `0x141241700` | `NxCapsuleControllerDesc::setToDefault` | - |
| 2 | `0x141241680` | `NxCapsuleControllerDesc::isValid` | - |

## NxCapsuleShapeDesc

**class** · size 0x98 (scan) · bases `NxShapeDesc` (RTTI) · vftable `0x142f49360` · source - (RTTI only) · status rtti-only

RTTI `NxCapsuleShapeDesc` · TD `0x143a925b8` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxShapeDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f49360` · subobject +0x0 · 3 slots

COL `0x1432ada38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141645f90` | `NxCapsuleShapeDesc::~NxCapsuleShapeDesc` | - |
| 1 | `0x141649190` | `NxCapsuleShapeDesc::setToDefault` | - |
| 2 | `0x141648b10` | `NxCapsuleShapeDesc::isValid` | - |

## NxControllerDesc

**class** · size 0x50 (scan) · vftable `0x142ec6410` · source - (RTTI only) · status rtti-only

RTTI `NxControllerDesc` · TD `0x143a84c80` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

### Vftable `0x142ec6410` · subobject +0x0 · 3 slots

COL `0x14328d5a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412414f0` | `NxControllerDesc::~NxControllerDesc` | - |
| 1 | `0x141241740` | `NxControllerDesc::setToDefault` | - |
| 2 | `0x1412416c0` | `NxControllerDesc::isValid` | - |

## NxConvexShapeDesc

**class** · size 0x98 (scan) · bases `NxShapeDesc` (RTTI) · vftable `0x142f493c0` · source - (RTTI only) · status rtti-only

RTTI `NxConvexShapeDesc` · TD `0x143a92640` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxShapeDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f493c0` · subobject +0x0 · 3 slots

COL `0x1432adbb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141645fd0` | `NxConvexShapeDesc::~NxConvexShapeDesc` | - |
| 1 | `0x1416491f0` | `NxConvexShapeDesc::setToDefault` | - |
| 2 | `0x141648b50` | `NxConvexShapeDesc::isValid` | - |

## NxD6JointDesc

**class** · size 0x1a0 (scan) · bases `NxJointDesc` (RTTI) · vftable `0x142f13490` · source - (RTTI only) · status rtti-only

RTTI `NxD6JointDesc` · TD `0x143a8ad38` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxJointDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f13490` · subobject +0x0 · 3 slots

COL `0x14329a3c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141442710` | `NxD6JointDesc::~NxD6JointDesc` | - |
| 1 | `0x1414432a0` | `NxD6JointDesc::setToDefault` | - |
| 2 | `0x141443220` | `NxD6JointDesc::isValid` | - |

## NxHeightFieldShapeDesc

**class** · size 0xa8 (scan) · bases `NxShapeDesc` (RTTI) · vftable `0x142f493e0` · source - (RTTI only) · status rtti-only

RTTI `NxHeightFieldShapeDesc` · TD `0x143a92668` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxShapeDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f493e0` · subobject +0x0 · 3 slots

COL `0x1432adc38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141646010` | `NxHeightFieldShapeDesc::`<br>`~NxHeightFieldShapeDesc` | - |
| 1 | `0x141649230` | `NxHeightFieldShapeDesc::setToDefault` | - |
| 2 | `0x141648b90` | `NxHeightFieldShapeDesc::isValid` | - |

## NxJointDesc

**class** · size 0x90 (scan) · vftable `0x142f13470` · source - (RTTI only) · status rtti-only

RTTI `NxJointDesc` · TD `0x143a8ad10` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

### Vftable `0x142f13470` · subobject +0x0 · 3 slots

COL `0x14329a350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141442750` | `NxJointDesc::~NxJointDesc` | - |
| 1 | `0x1414433e0` | `NxJointDesc::setToDefault` | - |
| 2 | `0x141443260` | `NxJointDesc::isValid` | - |

## NxPlaneShapeDesc

**class** · size 0x98 (scan) · bases `NxShapeDesc` (RTTI) · vftable `0x142f49380` · source - (RTTI only) · status rtti-only

RTTI `NxPlaneShapeDesc` · TD `0x143a925e8` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxShapeDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f49380` · subobject +0x0 · 3 slots

COL `0x1432adab8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141646050` | `NxPlaneShapeDesc::~NxPlaneShapeDesc` | - |
| 1 | `0x1416492d0` | `NxPlaneShapeDesc::setToDefault` | - |
| 2 | `0x141648bd0` | `NxPlaneShapeDesc::isValid` | - |

## NxShapeDesc

**class** · size 0x88 (scan) · vftable `0x142dd53d0` · source - (RTTI only) · status rtti-only

RTTI `NxShapeDesc` · TD `0x143a6c608` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

### Vftable `0x142dd53d0` · subobject +0x0 · 3 slots

COL `0x14325d620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae1a30` | `NxShapeDesc::~NxShapeDesc` | - |
| 1 | `0x140ae2b00` | `NxShapeDesc::setToDefault` | - |
| 2 | `0x140ae2710` | `NxShapeDesc::isValid` | - |

## NxSphereShapeDesc

**class** · size 0x90 (scan) · bases `NxShapeDesc` (RTTI) · vftable `0x142e3ddc0` · source - (RTTI only) · status rtti-only

RTTI `NxSphereShapeDesc` · TD `0x143a78d08` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxShapeDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e3ddc0` · subobject +0x0 · 3 slots

COL `0x143275f00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dee9f0` | `NxSphereShapeDesc::~NxSphereShapeDesc` | - |
| 1 | `0x140deef20` | `NxSphereShapeDesc::setToDefault` | - |
| 2 | `0x140deedf0` | `NxSphereShapeDesc::isValid` | - |

## NxTireFunctionDesc

**class** · size 0x20 (scan) · vftable `0x142f49400` · source - (RTTI only) · status rtti-only

RTTI `NxTireFunctionDesc` · TD `0x143a92698` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

### Vftable `0x142f49400` · subobject +0x0 · 3 slots

COL `0x1432adcb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141646090` | `NxTireFunctionDesc::~NxTireFunctionDesc` | - |
| 1 | `0x1416495f0` | `NxTireFunctionDesc::setToDefault` | - |
| 2 | `0x141648c50` | `NxTireFunctionDesc::isValid` | - |

## NxTriangleMeshShapeDesc

**class** · size 0x98 (scan) · bases `NxShapeDesc` (RTTI) · vftable `0x142f493a0` · source - (RTTI only) · status rtti-only

RTTI `NxTriangleMeshShapeDesc` · TD `0x143a92610` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxShapeDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f493a0` · subobject +0x0 · 3 slots

COL `0x1432adb38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416460d0` | `NxTriangleMeshShapeDesc::`<br>`~NxTriangleMeshShapeDesc` | - |
| 1 | `0x1416496c0` | `NxTriangleMeshShapeDesc::setToDefault` | - |
| 2 | `0x141648c90` | `NxTriangleMeshShapeDesc::isValid` | - |

## NxUserAllocator

**class** · size 0x8 (scan) · vftable `0x142f21eb8` · source - (RTTI only) · status rtti-only

RTTI `NxUserAllocator` · TD `0x143a8c948` · 1 RTTI vftables, 8 slots · flags: rtti-only, sdk, size-scan

### Vftable `0x142f21eb8` · subobject +0x0 · 8 slots

COL `0x14329ebb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d6f60` | `NxUserAllocator::mallocDEBUG` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x1414d6f30` | `NxUserAllocator::malloc` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x1414d6f20` | `NxUserAllocator::checkDEBUG` | - |
| 7 | `0x1414d6ee0` | `NxUserAllocator::~NxUserAllocator` | - |

## NxUserControllerHitReport

**class** · size 0x8 (scan) · vftable `0x142e23d20` · source - (RTTI only) · status rtti-only

RTTI `NxUserControllerHitReport` · TD `0x143a753d8` · 1 RTTI vftables, 3 slots · flags: rtti-only, sdk, size-scan

### Vftable `0x142e23d20` · subobject +0x0 · 3 slots

COL `0x14326e7b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x140cfb1a0` | `NxUserControllerHitReport::`<br>`~NxUserControllerHitReport` | - |

## NxUserOutputStream

**class** · size 0x8 (scan) · vftable `0x142f4d1b0` · source - (RTTI only) · status rtti-only

RTTI `NxUserOutputStream` · TD `0x143a928d0` · 1 RTTI vftables, 4 slots · flags: rtti-only, sdk, size-scan

### Vftable `0x142f4d1b0` · subobject +0x0 · 4 slots

COL `0x1432ae330` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x141689140` | `NxUserOutputStream::~NxUserOutputStream` | - |

## NxUserRaycastReport

**class** · size 0x8 (scan) · vftable `0x142f4d540` · source - (RTTI only) · status rtti-only

RTTI `NxUserRaycastReport` · TD `0x143a92928` · 1 RTTI vftables, 2 slots · flags: rtti-only, sdk, size-scan

### Vftable `0x142f4d540` · subobject +0x0 · 2 slots

COL `0x1432ae428` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14168b0b0` | `NxUserRaycastReport::~NxUserRaycastReport` | - |

## NxWheelShapeDesc

**class** · size 0x100 (scan) · bases `NxShapeDesc` (RTTI) · vftable `0x142f49420` · source - (RTTI only) · status rtti-only

RTTI `NxWheelShapeDesc` · TD `0x143a926c8` · 1 RTTI vftables, 4 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxShapeDesc` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f49420` · subobject +0x0 · 4 slots

COL `0x1432add30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141646110` | `NxWheelShapeDesc::~NxWheelShapeDesc` | - |
| 1 | `0x140ae2b00` | `NxShapeDesc::setToDefault` | - |
| 2 | `0x141648cd0` | `NxWheelShapeDesc::isValid` | - |
| 3 | `0x141649710` | `NxWheelShapeDesc::setToDefault` | - |

## Scaleform::AcquireInterface

**class** · size 0x8 (scan) · namespace `Scaleform` · vftable `0x142f7df58` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::AcquireInterface` · TD `0x143a969c8` · 1 RTTI vftables, 5 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x142f7df58` · subobject +0x0 · 5 slots

COL `0x1432b8b10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141805b40` | `AcquireInterface::Scaleform::~Scaleform` | - |
| 1 | `0x142583960` | `Scaleform::AcquireInterface::CanAcquire` | - |
| 2 | `0x142584370` | `Scaleform::AcquireInterface::TryAcquire` | - |
| 3 | `0x1425844d0` | `Scaleform::AcquireInterface::`<br>`TryAcquireCommit` | - |
| 4 | `0x142584480` | `Scaleform::AcquireInterface::`<br>`TryAcquireCancel` | - |

## Scaleform::DefaultAcquireInterface

**class** · size 0x8 (scan) · bases `Scaleform::AcquireInterface` (RTTI) · namespace `Scaleform` · vftable `0x142f7df88` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::DefaultAcquireInterface` · TD `0x143a96a00` · 1 RTTI vftables, 5 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`AcquireInterface` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f7df88` · subobject +0x0 · 5 slots

COL `0x1432b8b88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141805ff0` | `DefaultAcquireInterface::Scaleform::`<br>`~Scaleform` | - |
| 1 | `0x142583960` | `Scaleform::AcquireInterface::CanAcquire` | - |
| 2 | `0x142584370` | `Scaleform::AcquireInterface::TryAcquire` | - |
| 3 | `0x1425844d0` | `Scaleform::AcquireInterface::`<br>`TryAcquireCommit` | - |
| 4 | `0x142584480` | `Scaleform::AcquireInterface::`<br>`TryAcquireCancel` | - |

## Scaleform::File

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBase<class Scaleform::File, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore`, `Scaleform::FileConstants` (RTTI) · namespace `Scaleform` · vftable `0x142f46550` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::File` · TD `0x143a91d08` · 1 RTTI vftables, 20 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::File, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `Scaleform::`<br>`FileConstants` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f46550` · subobject +0x0 · 20 slots

COL `0x1432acdf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141629780` | `File::Scaleform::~Scaleform` | - |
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
| 16 | `0x141629d80` | `Scaleform::File::SeekToBegin` | - |
| 17 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::FileConstants

**class** · size unknown · namespace `Scaleform` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `Scaleform::FileConstants` · TD `0x143a91d78` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## Scaleform::GFx::ActionControl

**class** · size 0x20 (scan) · bases `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x14310aa38` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::ActionControl` · TD `0x143a9fc08` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14310aa38` · subobject +0x0 · 1 slots

COL `0x1432ce6a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422bf3d0` | `ActionControl::GFx::Scaleform::`<br>`~Scaleform` | - |

## Scaleform::GFx::ExternalInterface

**class** · size 0x18 (scan) · bases `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x14310aa48` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::ExternalInterface` · TD `0x143a9fbd0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14310aa48` · subobject +0x0 · 2 slots

COL `0x1432ce608` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422bf430` | `ExternalInterface::GFx::Scaleform::`<br>`~Scaleform` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::GFx::FileOpener

**class** · size 0x18 (scan) · bases `Scaleform::GFx::FileOpenerBase`, `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x143109458` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::FileOpener` · TD `0x143a9f880` · 1 RTTI vftables, 4 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`FileOpenerBase` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109458` · subobject +0x0 · 4 slots

COL `0x1432cdd48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4c40` | `FileOpener::GFx::Scaleform::~Scaleform` | - |
| 1 | `0x14258d150` | `Scaleform::GFx::FileOpener::OpenFile` | - |
| 2 | `0x14258d0c0` | `Scaleform::GFx::FileOpener::`<br>`GetFileModifyTime` | - |
| 3 | `0x14258d210` | `Scaleform::GFx::FileOpener::OpenFileEx` | - |

## Scaleform::GFx::FileOpenerBase

**class** · size 0x18 (scan) · bases `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x143109430` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::FileOpenerBase` · TD `0x143a9f848` · 1 RTTI vftables, 4 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109430` · subobject +0x0 · 4 slots

COL `0x1432cdca8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4ca0` | `FileOpenerBase::GFx::Scaleform::`<br>`~Scaleform` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::GFx::FunctionHandler

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBase<class Scaleform::GFx::FunctionHandler, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x14310b4e0` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::FunctionHandler` · TD `0x143a9fd48` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`FunctionHandler, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14310b4e0` · subobject +0x0 · 2 slots

COL `0x1432ce8e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c4580` | `FunctionHandler::GFx::Scaleform::`<br>`~Scaleform` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::GFx::ImageCreator

**class** · size unknown · namespace `Scaleform::GFx` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::ImageCreator` · TD `0x143aa05f8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## Scaleform::GFx::ImageFileHandlerRegistry

**class** · size 0x38 (scan) · bases `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore`, `Scaleform::Render::ImageFileHandlerRegistry` (RTTI) · namespace `Scaleform::GFx` · vftable `0x1431094e8` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::ImageFileHandlerRegistry` · TD `0x143a9f790` · 2 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `Scaleform::Render:`<br>`:`<br>`ImageFileHandlerRegistry` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431094e8` · subobject +0x0 · 1 slots

COL `0x1432cda70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4dc0` | `ImageFileHandlerRegistry::GFx::Scaleform:`<br>`:~Scaleform` | - |

### Vftable `0x1431094f8` · subobject +0x18 · 2 slots

COL `0x1432cdb90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b49e0` | `ImageFileHandlerRegistry::GFx::Scaleform:`<br>`:~Scaleform` | - |
| 1 | `0x1425913c0` | `Scaleform::Render::`<br>`ImageFileHandlerRegistry::ReadImage` | - |

## Scaleform::GFx::ParseControl

**class** · size 0x20 (scan) · bases `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x143109480` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::ParseControl` · TD `0x143a9f8b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109480` · subobject +0x0 · 1 slots

COL `0x1432cddf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4ec0` | `ParseControl::GFx::Scaleform::~Scaleform` | - |

## Scaleform::GFx::State

**class** · size 0x18 (scan) · bases `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x143109420` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::State` · TD `0x143a9f680` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109420` · subobject +0x0 · 1 slots

COL `0x1432cdc58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b5020` | `State::GFx::Scaleform::~Scaleform` | - |

## Scaleform::GFx::TextClipboard

**class** · size unknown · namespace `Scaleform::GFx` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::TextClipboard` · TD `0x143a9fab0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## Scaleform::GFx::Translator

**class** · size 0x20 (scan) · bases `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x14311aef8` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::Translator` · TD `0x143aa08c0` · 1 RTTI vftables, 4 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311aef8` · subobject +0x0 · 4 slots

COL `0x1432d1a20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422fc700` | `Translator::GFx::Scaleform::~Scaleform` | - |
| 1 | `0x1422fce40` | `FontTranslator::GetCaps` | - |
| 2 | `0x1422fe430` | `Scaleform::GFx::Translator::Translate` | - |
| 3 | `0x1425ab880` | `Scaleform::GFx::Translator::`<br>`OnWordWrapping` | - |

## Scaleform::GFx::Value::ObjectInterface::ArrVisitor

**class** · size 0x8 (scan) · namespace `Scaleform::GFx::Value::ObjectInterface` · vftable `0x143117768` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::Value::ObjectInterface::ArrVisitor` · TD `0x143aa0680` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x143117768` · subobject +0x0 · 2 slots

COL `0x1432d1230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f21e0` | `ArrVisitor::ObjectInterface::Value::GFx:`<br>`:Scaleform::~Scaleform` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::GFx::Value::ObjectInterface::ObjVisitor

**class** · size 0x8 (scan) · namespace `Scaleform::GFx::Value::ObjectInterface` · vftable `0x143117748` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::Value::ObjectInterface::ObjVisitor` · TD `0x143aa0630` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x143117748` · subobject +0x0 · 3 slots

COL `0x1432d11b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422f2300` | `ObjVisitor::ObjectInterface::Value::GFx:`<br>`:Scaleform::~Scaleform` | - |
| 1 | `0x1422f2430` | `Scaleform::GFx::Value::ObjectInterface:`<br>`:ObjVisitor::IncludeAS3PublicMembers` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::GFx::Video::MS2VideoSoundDX8

**class** · size 0x190b8 (scan) · bases `Scaleform::GFx::Video::VideoSoundStream`, `Scaleform::GFx::Video::VideoSound`, `Scaleform::RefCountBaseNTS<class Scaleform::GFx::Video::VideoSound, 6>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 6>`, `Scaleform::RefCountNTSImpl`, `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform::GFx::Video` · vftable `0x14311b1e8` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::Video::MS2VideoSoundDX8` · TD `0x143aa0b58` · 1 RTTI vftables, 13 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`Video::`<br>`VideoSoundStream` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `Scaleform::GFx::`<br>`Video::VideoSound` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseNTS<`<br>`class Scaleform::`<br>`GFx::Video::`<br>`VideoSound, 6>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountNTSImpl, 6>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountNTSImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b1e8` · subobject +0x0 · 13 slots

COL `0x1432d1fb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423001b0` | `MS2VideoSoundDX8::Video::GFx::Scaleform:`<br>`:~Scaleform` | - |
| 1 | `0x1422febf0` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:CreateOutput` | - |
| 2 | `0x1422ff0d0` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:DestroyOutput` | - |
| 3 | `0x142300680` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:GetPCMFormat` | - |
| 4 | `0x1422ff1d0` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:Start` | - |
| 5 | `0x1422ff260` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:Stop` | - |
| 6 | `0x1422ff2d0` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:Pause` | - |
| 7 | `0x1423006c0` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:GetStatus` | - |
| 8 | `0x1422ff350` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:GetTime` | - |
| 9 | `0x140002b00` | `Scaleform::GFx::Video::VideoSoundStream:`<br>`:GetSoundChannel` | - |
| 10 | `0x142300840` | `Scaleform::GFx::Video::VideoSoundStream:`<br>`:SetSpatialInfo` | - |
| 11 | `0x1422ff3c0` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:SetVolume` | - |
| 12 | `0x1423006d0` | `Scaleform::GFx::Video::MS2VideoSoundDX8:`<br>`:GetVolume` | - |

## Scaleform::GFx::Video::MS2VideoSoundSystemDX8

**class** · size 0x20 (scan) · bases `Scaleform::GFx::Video::VideoSoundSystem`, `Scaleform::RefCountBaseNTS<class Scaleform::GFx::Video::VideoSoundSystem, 6>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 6>`, `Scaleform::RefCountNTSImpl`, `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform::GFx::Video` · vftable `0x14311b1c8` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::Video::MS2VideoSoundSystemDX8` · TD `0x143aa0b10` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`Video::`<br>`VideoSoundSystem` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBaseNTS<`<br>`class Scaleform::`<br>`GFx::Video::`<br>`VideoSoundSystem, 6>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountNTSImpl, 6>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountNTSImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b1c8` · subobject +0x0 · 3 slots

COL `0x1432d1f18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142300210` | `MS2VideoSoundSystemDX8::Video::GFx::`<br>`Scaleform::~Scaleform` | - |
| 1 | `0x1422fe920` | `Scaleform::GFx::Video::`<br>`MS2VideoSoundSystemDX8::Create` | yes |
| 2 | `0x142300850` | `Scaleform::GFx::Video::VideoSoundSystem:`<br>`:Update` | - |

## Scaleform::GFx::Video::VideoSound

**class** · size unknown · namespace `Scaleform::GFx::Video` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::Video::VideoSound` · TD `0x143aa09d8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## Scaleform::GFx::Video::VideoSoundStream

**class** · size unknown · namespace `Scaleform::GFx::Video` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::Video::VideoSoundStream` · TD `0x143aa0b98` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## Scaleform::GFx::Video::VideoSoundSystem

**class** · size 0x18 (scan) · bases `Scaleform::RefCountBaseNTS<class Scaleform::GFx::Video::VideoSoundSystem, 6>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 6>`, `Scaleform::RefCountNTSImpl`, `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform::GFx::Video` · vftable `0x14311b1a8` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::Video::VideoSoundSystem` · TD `0x143aa0a68` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBaseNTS<`<br>`class Scaleform::`<br>`GFx::Video::`<br>`VideoSoundSystem, 6>` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountNTSImpl, 6>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountNTSImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b1a8` · subobject +0x0 · 3 slots

COL `0x1432d1df0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423002d0` | `VideoSoundSystem::Video::GFx::Scaleform:`<br>`:~Scaleform` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x142300850` | `Scaleform::GFx::Video::VideoSoundSystem:`<br>`:Update` | - |

## Scaleform::GFx::XML::Parser

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBaseNTS<class Scaleform::GFx::XML::Parser, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 2>`, `Scaleform::RefCountNTSImpl`, `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform::GFx::XML` · vftable `0x143109520` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::XML::Parser` · TD `0x143a9f918` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBaseNTS<`<br>`class Scaleform::`<br>`GFx::XML::Parser,`<br>`2>` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountNTSImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountNTSImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109520` · subobject +0x0 · 3 slots

COL `0x1432cdf60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4f20` | `Parser::XML::GFx::Scaleform::~Scaleform` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::GFx::XML::ParserExpat

**class** · size 0x10 (scan) · bases `Scaleform::GFx::XML::Parser`, `Scaleform::RefCountBaseNTS<class Scaleform::GFx::XML::Parser, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 2>`, `Scaleform::RefCountNTSImpl`, `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform::GFx::XML` · vftable `0x143109580` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::XML::ParserExpat` · TD `0x143a9f9a8` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`XML::Parser` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBaseNTS<`<br>`class Scaleform::`<br>`GFx::XML::Parser,`<br>`2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountNTSImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountNTSImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109580` · subobject +0x0 · 3 slots

COL `0x1432ce060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4f80` | `ParserExpat::XML::GFx::Scaleform::`<br>`~Scaleform` | - |
| 1 | `0x1423b1920` | `Scaleform::GFx::XML::ParserExpat::`<br>`ParseFile` | - |
| 2 | `0x1423b1b60` | `Scaleform::GFx::XML::ParserExpat::`<br>`ParseString` | - |

## Scaleform::GFx::XML::Support

**class** · size 0x20 (scan) · bases `Scaleform::GFx::XML::SupportBase`, `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx::XML` · vftable `0x143109560` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::XML::Support` · TD `0x143a9f9e0` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`XML::SupportBase` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109560` · subobject +0x0 · 3 slots

COL `0x1432ce128` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b5080` | `Support::XML::GFx::Scaleform::`<br>`~Scaleform` | - |
| 1 | `0x14259d950` | `Scaleform::GFx::XML::Support::ParseFile` | - |
| 2 | `0x14259d960` | `Scaleform::GFx::XML::Support::`<br>`ParseString` | - |

## Scaleform::GFx::XML::SupportBase

**class** · size 0x18 (scan) · bases `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx::XML` · vftable `0x143109540` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::XML::SupportBase` · TD `0x143a9f810` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109540` · subobject +0x0 · 3 slots

COL `0x1432cdbb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b50e0` | `SupportBase::XML::GFx::Scaleform::`<br>`~Scaleform` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::GFx::ZlibSupport

**class** · size 0x18 (scan) · bases `Scaleform::GFx::ZlibSupportBase`, `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x1431094b0` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::ZlibSupport` · TD `0x143a9f8e8` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`ZlibSupportBase` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431094b0` · subobject +0x0 · 3 slots

COL `0x1432cde90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b5140` | `ZlibSupport::GFx::Scaleform::~Scaleform` | - |
| 1 | `0x14258f1a0` | `Scaleform::GFx::ZlibSupport::`<br>`CreateZlibFile` | - |
| 2 | `0x14258f1f0` | `Scaleform::GFx::ZlibSupport::`<br>`InflateWrapper` | - |

## Scaleform::GFx::ZlibSupportBase

**class** · size 0x18 (scan) · bases `Scaleform::GFx::State`, `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform::GFx` · vftable `0x143109490` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::GFx::ZlibSupportBase` · TD `0x143a9f758` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109490` · subobject +0x0 · 3 slots

COL `0x1432cd9d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b51a0` | `ZlibSupportBase::GFx::Scaleform::`<br>`~Scaleform` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::Log

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBase<class Scaleform::Log, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform` · vftable `0x142dc9d88` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::Log` · TD `0x143a6af60` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::Log, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dc9d88` · subobject +0x0 · 2 slots

COL `0x14325a4c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5c420` | `Unk_GfxLogBase::~Unk_GfxLogBase` | - |
| 1 | `0x14257e0c0` | `Scaleform::Log::LogMessageVarg` | - |

## Scaleform::MemoryFile

**class** · size 0x30 (scan) · bases `Scaleform::File`, `Scaleform::RefCountBase<class Scaleform::File, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore`, `Scaleform::FileConstants` (RTTI) · namespace `Scaleform` · vftable `0x142f465f8` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::MemoryFile` · TD `0x143a91da8` · 1 RTTI vftables, 20 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::File` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::File, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `Scaleform::`<br>`FileConstants` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f465f8` · subobject +0x0 · 20 slots

COL `0x1432acf98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141629840` | `MemoryFile::Scaleform::~Scaleform` | - |
| 1 | `0x141629ae0` | `Scaleform::MemoryFile::GetFilePath` | - |
| 2 | `0x141629b10` | `Scaleform::MemoryFile::IsValid` | - |
| 3 | `0x141629b20` | `Scaleform::MemoryFile::IsWritable` | - |
| 4 | `0x141629f60` | `Scaleform::MemoryFile::Tell` | - |
| 5 | `0x141629b80` | `Scaleform::MemoryFile::LTell` | - |
| 6 | `0x141629b00` | `Scaleform::MemoryFile::GetLength` | - |
| 7 | `0x141629b30` | `Scaleform::MemoryFile::LGetLength` | - |
| 8 | `0x141629ad0` | `Scaleform::MemoryFile::GetErrorCode` | - |
| 9 | `0x141629f90` | `Scaleform::MemoryFile::Write` | - |
| 10 | `0x141629b90` | `Scaleform::MemoryFile::Read` | - |
| 11 | `0x141629f10` | `Scaleform::MemoryFile::SkipBytes` | - |
| 12 | `0x141629930` | `Scaleform::MemoryFile::BytesAvailable` | - |
| 13 | `0x141629ac0` | `Scaleform::MemoryFile::Flush` | - |
| 14 | `0x141629d00` | `Scaleform::MemoryFile::Seek` | - |
| 15 | `0x141629b40` | `Scaleform::MemoryFile::LSeek` | - |
| 16 | `0x141629d80` | `Scaleform::File::SeekToBegin` | - |
| 17 | `0x141629950` | `Scaleform::MemoryFile::ChangeSize` | - |
| 18 | `0x1416299b0` | `Scaleform::MemoryFile::CopyFromStream` | - |
| 19 | `0x141629970` | `Scaleform::MemoryFile::Close` | - |

## Scaleform::RefCountBase<class FontConfig, 2>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform` · vftable `0x14311af48` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBase<class FontConfig, 2>` · TD `0x143aa0940` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311af48` · subobject +0x0 · 1 slots

COL `0x1432d1c68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422fc5a0` | `RefCountBase::~RefCountBase` | - |

## Scaleform::RefCountBase<class Scaleform::File, 2>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform` · vftable `0x142f46540` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBase<class Scaleform::File, 2>` · TD `0x143a91d30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f46540` · subobject +0x0 · 1 slots

COL `0x1432acf70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141629720` | `RefCountBase::~RefCountBase` | - |

## Scaleform::RefCountBase<class Scaleform::GFx::FunctionHandler, 2>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform` · vftable `0x14310b4d0` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBase<class Scaleform::GFx::FunctionHandler, 2>` · TD `0x143a9fd80` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14310b4d0` · subobject +0x0 · 1 slots

COL `0x1432ce9e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c4480` | `RefCountBase::~RefCountBase` | - |

## Scaleform::RefCountBase<class Scaleform::GFx::State, 2>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform` · vftable `0x143109410` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBase<class Scaleform::GFx::State, 2>` · TD `0x143a9f6b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109410` · subobject +0x0 · 1 slots

COL `0x1432cdc80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4aa0` | `RefCountBase::~RefCountBase` | - |

## Scaleform::RefCountBase<class Scaleform::Log, 2>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform` · vftable `0x142dc9d78` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBase<class Scaleform::Log, 2>` · TD `0x143a6af90` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dc9d78` · subobject +0x0 · 1 slots

COL `0x14325a5c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5c300` | `Unk_RefCountBase::~Unk_RefCountBase` | - |

## Scaleform::RefCountBaseNTS<class Scaleform::GFx::Video::VideoSound, 6>

**class** · size unknown · namespace `Scaleform` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBaseNTS<class Scaleform::GFx::Video::VideoSound, 6>` · TD `0x143aa0a10` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## Scaleform::RefCountBaseNTS<class Scaleform::GFx::Video::VideoSoundSystem, 6>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 6>`, `Scaleform::RefCountNTSImpl`, `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform` · vftable `0x14311b198` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBaseNTS<class Scaleform::GFx::Video::VideoSoundSystem, 6>` · TD `0x143aa0ab0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountNTSImpl, 6>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountNTSImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b198` · subobject +0x0 · 1 slots

COL `0x1432d1ef0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423000f0` | `RefCountBaseNTS::~RefCountBaseNTS` | - |

## Scaleform::RefCountBaseNTS<class Scaleform::GFx::XML::Parser, 2>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 2>`, `Scaleform::RefCountNTSImpl`, `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform` · vftable `0x143109510` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBaseNTS<class Scaleform::GFx::XML::Parser, 2>` · TD `0x143a9f950` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountNTSImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountNTSImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109510` · subobject +0x0 · 1 slots

COL `0x1432ce100` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4b00` | `RefCountBaseNTS::~RefCountBaseNTS` | - |

## Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform` · vftable `0x142dc9d68` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>` · TD `0x143a6aea0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dc9d68` · subobject +0x0 · 1 slots

COL `0x14325a498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5c360` | `Unk_RefCountBaseStatImpl::`<br>`~Unk_RefCountBaseStatImpl` | - |

## Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 2>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountNTSImpl`, `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform` · vftable `0x143109400` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 2>` · TD `0x143a9f700` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountNTSImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143109400` · subobject +0x0 · 1 slots

COL `0x1432cd948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4b60` | `RefCountBaseStatImpl::~RefCountBaseStatImpl` | - |

## Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 6>

**class** · size 0x10 (scan) · bases `Scaleform::RefCountNTSImpl`, `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform` · vftable `0x14311b188` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountNTSImpl, 6>` · TD `0x143aa0980` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountNTSImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b188` · subobject +0x0 · 1 slots

COL `0x1432d1c90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142300150` | `RefCountBaseStatImpl::~RefCountBaseStatImpl` | - |

## Scaleform::RefCountImpl

**class** · size 0x10 (scan) · bases `Scaleform::RefCountImplCore` (RTTI) · namespace `Scaleform` · vftable `0x142dc9d58` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountImpl` · TD `0x143a6aef8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dc9d58` · subobject +0x0 · 1 slots

COL `0x14325a448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5c480` | `Unk_RefCountImpl::~Unk_RefCountImpl` | - |

## Scaleform::RefCountImplCore

**class** · size 0x10 (scan) · namespace `Scaleform` · vftable `0x142dc9d48` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountImplCore` · TD `0x143a6af28` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x142dc9d48` · subobject +0x0 · 1 slots

COL `0x14325a470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5c250` | `RefCountImplCore::Scaleform::~Scaleform` | - |

## Scaleform::RefCountNTSImpl

**class** · size 0x10 (scan) · bases `Scaleform::RefCountNTSImplCore` (RTTI) · namespace `Scaleform` · vftable `0x1431093f0` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountNTSImpl` · TD `0x143a9f618` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountNTSImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431093f0` · subobject +0x0 · 1 slots

COL `0x1432cd778` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4fe0` | `RefCountNTSImpl::Scaleform::~Scaleform` | - |

## Scaleform::RefCountNTSImplCore

**class** · size 0x10 (scan) · namespace `Scaleform` · vftable `0x1431093e0` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::RefCountNTSImplCore` · TD `0x143a9f648` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x1431093e0` · subobject +0x0 · 1 slots

COL `0x1432cd848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b49f0` | `RefCountNTSImplCore::Scaleform::~Scaleform` | - |

## Scaleform::Render::ImageFileHandlerRegistry

**class** · size 0x20 (scan) · namespace `Scaleform::Render` · vftable `0x1431094d0` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::Render::ImageFileHandlerRegistry` · TD `0x143a9f7d0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x1431094d0` · subobject +0x0 · 2 slots

COL `0x1432cdf38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4e20` | `ImageFileHandlerRegistry::Render::`<br>`Scaleform::~Scaleform` | - |
| 1 | `0x1425913c0` | `Scaleform::Render::`<br>`ImageFileHandlerRegistry::ReadImage` | - |

## Scaleform::SysAlloc

**class** · size 0x8 (scan) · bases `Scaleform::SysAllocBase` (RTTI) · namespace `Scaleform` · vftable `0x142f7deb0` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::SysAlloc` · TD `0x143a968f8` · 1 RTTI vftables, 6 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`SysAllocBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f7deb0` · subobject +0x0 · 6 slots

COL `0x1432b8978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418069b0` | `SysAlloc::Scaleform::~Scaleform` | - |
| 1 | `0x1425899d0` | `Scaleform::SysAlloc::initHeapEngine` | - |
| 2 | `0x142589b30` | `Scaleform::SysAlloc::shutdownHeapEngine` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::SysAllocBase

**class** · size 0x8 (scan) · namespace `Scaleform` · vftable `0x142f7de90` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::SysAllocBase` · TD `0x143a968c8` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x142f7de90` · subobject +0x0 · 3 slots

COL `0x1432b8900` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418069f0` | `SysAllocBase::Scaleform::~Scaleform` | - |
| 1 | `0x141808580` | `Scaleform::SysAllocBase::initHeapEngine` | - |
| 2 | `0x1418085f0` | `Scaleform::SysAllocBase::shutdownHeapEngine` | - |

## Scaleform::SysAllocBase_SingletonSupport<class Scaleform::SysAllocMalloc, class Scaleform::SysAlloc>

**class** · size 0x10 (scan) · bases `Scaleform::SysAlloc`, `Scaleform::SysAllocBase` (RTTI) · namespace `Scaleform` · vftable `0x142f7dee8` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::SysAllocBase_SingletonSupport<class Scaleform::SysAllocMalloc, class Scaleform::SysAlloc>` · TD `0x143a96960` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::SysAlloc` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `Scaleform::`<br>`SysAllocBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f7dee8` · subobject +0x0 · 6 slots

COL `0x1432b8ae8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141806830` | `SysAllocBase_SingletonSupport::`<br>`~SysAllocBase_SingletonSupport` | - |
| 1 | `0x1425899d0` | `Scaleform::SysAlloc::initHeapEngine` | - |
| 2 | `0x141808590` | `SysAllocBase_SingletonSupport::`<br>`shutdownHeapEngine` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## Scaleform::SysAllocMalloc

**class** · size 0x10 (scan) · bases `Scaleform::SysAllocBase_SingletonSupport<class Scaleform::SysAllocMalloc, class Scaleform::SysAlloc>`, `Scaleform::SysAlloc`, `Scaleform::SysAllocBase` (RTTI) · namespace `Scaleform` · vftable `0x142f7df20` · source - (RTTI only) · status rtti-only

RTTI `Scaleform::SysAllocMalloc` · TD `0x143a96928` · 1 RTTI vftables, 6 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`SysAllocBase_SingletonSupport<`<br>`class Scaleform::`<br>`SysAllocMalloc,`<br>`class Scaleform::`<br>`SysAlloc>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Scaleform::SysAlloc` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `Scaleform::`<br>`SysAllocBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f7df20` · subobject +0x0 · 6 slots

COL `0x1432b89f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141806a30` | `SysAllocMalloc::Scaleform::~Scaleform` | - |
| 1 | `0x1425899d0` | `Scaleform::SysAlloc::initHeapEngine` | - |
| 2 | `0x141808590` | `SysAllocBase_SingletonSupport::`<br>`shutdownHeapEngine` | - |
| 3 | `0x141806af0` | `Scaleform::SysAllocMalloc::Alloc` | - |
| 4 | `0x141807170` | `Scaleform::SysAllocMalloc::Free` | - |
| 5 | `0x141807690` | `Scaleform::SysAllocMalloc::Realloc` | - |

## std::_Func_base<void, class ItemOptionValue *>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::_Func_base<void, class ItemOptionValue *>` · TD `0x143a86668` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::_Func_base<void, class ItemOptionValueRandom *>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::_Func_base<void, class ItemOptionValueRandom *>` · TD `0x143a86620` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::_Func_base<void, struct std::pair<enum eSpecialAbility, class TPtr<class BaseOption>> const &>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::_Func_base<void, struct std::pair<enum eSpecialAbility, class TPtr<class BaseOption>> const &>` · TD `0x143a63ea0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::_Func_base<void, struct std::pair<enum eStat, class TPtr<class BaseOption>> const &>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::_Func_base<void, struct std::pair<enum eStat, class TPtr<class BaseOption>> const &>` · TD `0x143a63e40` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::_Func_impl_no_alloc<class <lambda_03eb0072f39f8872e6b55dea2f74cf9e>, void, struct std::pair<enum eStat, class TPtr<class BaseOption>> const &>

**class** · size 0x20 (scan) · bases `std::_Func_base<void, struct std::pair<enum eStat, class TPtr<class BaseOption>> const &>` (RTTI) · namespace `std` · vftable `0x142dbf450` · source - (RTTI only) · status rtti-only

RTTI `std::_Func_impl_no_alloc<class <lambda_03eb0072f39f8872e6b55dea2f74cf9e>, void, struct std::pair<enum eStat, class TPtr<class BaseOption>> const &>` · TD `0x143a69c60` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::_Func_base<`<br>`void, struct std::`<br>`pair<enum eStat,`<br>`class TPtr<class`<br>`BaseOption>> const`<br>`&>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dbf450` · subobject +0x0 · 6 slots

COL `0x143257248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409ef180` | `FUN_1409ef180` | - |
| 1 | `0x1409ef4a0` | `FUN_1409ef4a0` | - |
| 2 | `0x1409ef260` | `FUN_1409ef260` | - |
| 3 | `0x1409ef8c0` | `FUN_1409ef8c0` | - |
| 4 | `0x1409ef1e0` | `FUN_1409ef1e0` | - |
| 5 | `0x1409ef340` | `FUN_1409ef340` | - |

## std::_Func_impl_no_alloc<class <lambda_0fca27616fd65d0cfbb38fe0b0ba4dfb>, void, struct std::pair<enum eSpecialAbility, class TPtr<class BaseOption>> const &>

**class** · size 0x10 (scan) · bases `std::_Func_base<void, struct std::pair<enum eSpecialAbility, class TPtr<class BaseOption>> const &>` (RTTI) · namespace `std` · vftable `0x142d8d488` · source - (RTTI only) · status rtti-only

RTTI `std::_Func_impl_no_alloc<class <lambda_0fca27616fd65d0cfbb38fe0b0ba4dfb>, void, struct std::pair<enum eSpecialAbility, class TPtr<class BaseOption>> const &>` · TD `0x143a63fa0` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::_Func_base<`<br>`void, struct std::`<br>`pair<enum`<br>`eSpecialAbility,`<br>`class TPtr<class`<br>`BaseOption>> const`<br>`&>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8d488` · subobject +0x0 · 6 slots

COL `0x14324a800` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407b82c0` | `FUN_1407b82c0` | - |
| 1 | `0x1407ba510` | `FUN_1407ba510` | - |
| 2 | `0x1407b84d0` | `FUN_1407b84d0` | - |
| 3 | `0x1407badb0` | `FUN_1407badb0` | - |
| 4 | `0x1407b8320` | `FUN_1407b8320` | - |
| 5 | `0x1407b99c0` | `FUN_1407b99c0` | - |

## std::_Func_impl_no_alloc<class <lambda_58d375a7489c579c0c230e89898827dc>, void, struct std::pair<enum eStat, class TPtr<class BaseOption>> const &>

**class** · size 0x10 (scan) · bases `std::_Func_base<void, struct std::pair<enum eStat, class TPtr<class BaseOption>> const &>` (RTTI) · namespace `std` · vftable `0x142d8d450` · source - (RTTI only) · status rtti-only

RTTI `std::_Func_impl_no_alloc<class <lambda_58d375a7489c579c0c230e89898827dc>, void, struct std::pair<enum eStat, class TPtr<class BaseOption>> const &>` · TD `0x143a63f10` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::_Func_base<`<br>`void, struct std::`<br>`pair<enum eStat,`<br>`class TPtr<class`<br>`BaseOption>> const`<br>`&>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8d450` · subobject +0x0 · 6 slots

COL `0x14324a780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407b82f0` | `FUN_1407b82f0` | - |
| 1 | `0x1407ba560` | `FUN_1407ba560` | - |
| 2 | `0x1407b8500` | `FUN_1407b8500` | - |
| 3 | `0x1407badc0` | `FUN_1407badc0` | - |
| 4 | `0x1407b8360` | `FUN_1407b8360` | - |
| 5 | `0x1407b99e0` | `FUN_1407b99e0` | - |

## std::_Func_impl_no_alloc<class <lambda_5a0c34716cb65c2d6eab20bbf1f1dbd2>, void, struct std::pair<enum eSpecialAbility, class TPtr<class BaseOption>> const &>

**class** · size 0x28 (scan) · bases `std::_Func_base<void, struct std::pair<enum eSpecialAbility, class TPtr<class BaseOption>> const &>` (RTTI) · namespace `std` · vftable `0x142dbf488` · source - (RTTI only) · status rtti-only

RTTI `std::_Func_impl_no_alloc<class <lambda_5a0c34716cb65c2d6eab20bbf1f1dbd2>, void, struct std::pair<enum eSpecialAbility, class TPtr<class BaseOption>> const &>` · TD `0x143a69cf0` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::_Func_base<`<br>`void, struct std::`<br>`pair<enum`<br>`eSpecialAbility,`<br>`class TPtr<class`<br>`BaseOption>> const`<br>`&>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dbf488` · subobject +0x0 · 6 slots

COL `0x1432572c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409ef1b0` | `FUN_1409ef1b0` | - |
| 1 | `0x1409ef4f0` | `FUN_1409ef4f0` | - |
| 2 | `0x1409ef290` | `FUN_1409ef290` | - |
| 3 | `0x1409ef8d0` | `FUN_1409ef8d0` | - |
| 4 | `0x1409ef220` | `FUN_1409ef220` | - |
| 5 | `0x1409ef360` | `FUN_1409ef360` | - |

## std::_Func_impl_no_alloc<class <lambda_75546efc8d004833fa2224d1c13300a1>, void, class ItemOptionValueRandom *>

**class** · size 0x18 (scan) · bases `std::_Func_base<void, class ItemOptionValueRandom *>` (RTTI) · namespace `std` · vftable `0x142edfe18` · source - (RTTI only) · status rtti-only

RTTI `std::_Func_impl_no_alloc<class <lambda_75546efc8d004833fa2224d1c13300a1>, void, class ItemOptionValueRandom *>` · TD `0x143a866b0` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::_Func_base<`<br>`void, class`<br>`ItemOptionValueRandom`<br>`*>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142edfe18` · subobject +0x0 · 6 slots

COL `0x143290950` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412d5630` | `FUN_1412d5630` | - |
| 1 | `0x1412d57d0` | `FUN_1412d57d0` | - |
| 2 | `0x1412d5710` | `FUN_1412d5710` | - |
| 3 | `0x1412d5870` | `FUN_1412d5870` | - |
| 4 | `0x1412d5690` | `FUN_1412d5690` | - |
| 5 | `0x1412d5770` | `FUN_1412d5770` | - |

## std::_Func_impl_no_alloc<class <lambda_de27fbd2143ea5628303206743bf349a>, void, class ItemOptionValue *>

**class** · size 0x18 (scan) · bases `std::_Func_base<void, class ItemOptionValue *>` (RTTI) · namespace `std` · vftable `0x142edfe50` · source - (RTTI only) · status rtti-only

RTTI `std::_Func_impl_no_alloc<class <lambda_de27fbd2143ea5628303206743bf349a>, void, class ItemOptionValue *>` · TD `0x143a86730` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::_Func_base<`<br>`void, class`<br>`ItemOptionValue *>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142edfe50` · subobject +0x0 · 6 slots

COL `0x1432909d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412d5660` | `FUN_1412d5660` | - |
| 1 | `0x1412d5820` | `FUN_1412d5820` | - |
| 2 | `0x1412d5740` | `FUN_1412d5740` | - |
| 3 | `0x1412d5880` | `FUN_1412d5880` | - |
| 4 | `0x1412d56d0` | `FUN_1412d56d0` | - |
| 5 | `0x1412d5790` | `FUN_1412d5790` | - |

## std::_Iosb<int>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::_Iosb<int>` · TD `0x143a53c58` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::bad_alloc

**class** · size 0x18 (scan) · bases `std::exception` (RTTI) · namespace `std` · vftable `0x142d24a18` · source - (RTTI only) · status rtti-only

RTTI `std::bad_alloc` · TD `0x143a56698` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d24a18` · subobject +0x0 · 2 slots

COL `0x14322b878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302a00` | `bad_alloc::std::~std` | - |
| 1 | `0x1402e0ff0` | `std::exception::what` | - |

## std::bad_cast

**class** · size 0x18 (scan) · bases `std::exception` (RTTI) · namespace `std` · vftable `0x14312d7f0` · source - (RTTI only) · status rtti-only

RTTI `std::bad_cast` · TD `0x143aa79a8` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312d7f0` · subobject +0x0 · 2 slots

COL `0x1432db918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14235d650` | `FUN_14235d650` | - |
| 1 | `0x1402e0ff0` | `std::exception::what` | - |

## std::basic_ios<char, struct std::char_traits<char>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_ios<char, struct std::char_traits<char>>` · TD `0x143a5dc68` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_ios<wchar_t, struct std::char_traits<wchar_t>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_ios<wchar_t, struct std::char_traits<wchar_t>>` · TD `0x143a53bf0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_iostream<char, struct std::char_traits<char>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_iostream<char, struct std::char_traits<char>>` · TD `0x143a65e10` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_iostream<wchar_t, struct std::char_traits<wchar_t>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_iostream<wchar_t, struct std::char_traits<wchar_t>>` · TD `0x143a6e880` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_istream<char, struct std::char_traits<char>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_istream<char, struct std::char_traits<char>>` · TD `0x143a65e60` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_istream<wchar_t, struct std::char_traits<wchar_t>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_istream<wchar_t, struct std::char_traits<wchar_t>>` · TD `0x143a6e8d0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_ostream<char, struct std::char_traits<char>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_ostream<char, struct std::char_traits<char>>` · TD `0x143a5dc20` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_ostream<wchar_t, struct std::char_traits<wchar_t>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_ostream<wchar_t, struct std::char_traits<wchar_t>>` · TD `0x143a53ba0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_ostringstream<char, struct std::char_traits<char>, class std::allocator<char>>

**class** · size unknown · bases `std::basic_ostream<char, struct std::char_traits<char>>`, `std::basic_ios<char, struct std::char_traits<char>>`, `std::ios_base`, `std::_Iosb<int>` (RTTI) · namespace `std` · vftable `0x142d60470` · source - (RTTI only) · status rtti-only

RTTI `std::basic_ostringstream<char, struct std::char_traits<char>, class std::allocator<char>>` · TD `0x143a5dbc0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::basic_ostream<`<br>`char, struct std::`<br>`char_traits<char>>` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `std::basic_ios<`<br>`char, struct std::`<br>`char_traits<char>>` | 0 | 0 | 4 | 2 | 80 | - |
| 3 | `std::ios_base` | 0 | 0 | 4 | 1 | 64 | - |
| 4 | `std::_Iosb<int>` | 8 | 0 | 4 | 0 | 64 | - |

### Vftable `0x142d60470` · subobject +0x88 · 1 slots

COL `0x14323c490` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14058f138` | `basic_ostringstream::~basic_ostringstream` | - |

## std::basic_ostringstream<wchar_t, struct std::char_traits<wchar_t>, class std::allocator<wchar_t>>

**class** · size unknown · bases `std::basic_ostream<wchar_t, struct std::char_traits<wchar_t>>`, `std::basic_ios<wchar_t, struct std::char_traits<wchar_t>>`, `std::ios_base`, `std::_Iosb<int>` (RTTI) · namespace `std` · vftable `0x142ceab70` · source - (RTTI only) · status rtti-only

RTTI `std::basic_ostringstream<wchar_t, struct std::char_traits<wchar_t>, class std::allocator<wchar_t>>` · TD `0x143a53b40` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::basic_ostream<`<br>`wchar_t, struct std:`<br>`:char_traits<`<br>`wchar_t>>` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `std::basic_ios<`<br>`wchar_t, struct std:`<br>`:char_traits<`<br>`wchar_t>>` | 0 | 0 | 4 | 2 | 80 | - |
| 3 | `std::ios_base` | 0 | 0 | 4 | 1 | 64 | - |
| 4 | `std::_Iosb<int>` | 8 | 0 | 4 | 0 | 64 | - |

### Vftable `0x142ceab70` · subobject +0x88 · 1 slots

COL `0x1432254a0` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140185188` | `basic_ostringstream::~basic_ostringstream` | - |

## std::basic_streambuf<char, struct std::char_traits<char>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_streambuf<char, struct std::char_traits<char>>` · TD `0x143a5db70` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_streambuf<wchar_t, struct std::char_traits<wchar_t>>

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::basic_streambuf<wchar_t, struct std::char_traits<wchar_t>>` · TD `0x143a53af0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::basic_stringbuf<char, struct std::char_traits<char>, class std::allocator<char>>

**class** · size 0x78 (scan) · bases `std::basic_streambuf<char, struct std::char_traits<char>>` (RTTI) · namespace `std` · vftable `0x142d603f0` · source - (RTTI only) · status rtti-only

RTTI `std::basic_stringbuf<char, struct std::char_traits<char>, class std::allocator<char>>` · TD `0x143a5db10` · 1 RTTI vftables, 15 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::`<br>`basic_streambuf<`<br>`char, struct std::`<br>`char_traits<char>>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d603f0` · subobject +0x0 · 15 slots

COL `0x14323c3c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14058f230` | `basic_stringbuf::~basic_stringbuf` | - |
| 1 | `0x14274cea1` | `FUN_14274cea1` | - |
| 2 | `0x14274cea7` | `FUN_14274cea7` | - |
| 3 | `0x140590690` | `basic_stringbuf::overflow` | - |
| 4 | `0x140590970` | `basic_stringbuf::pbackfail` | - |
| 5 | `0x14274ceb9` | `FUN_14274ceb9` | - |
| 6 | `0x140591100` | `basic_stringbuf::underflow` | - |
| 7 | `0x14274cec5` | `FUN_14274cec5` | - |
| 8 | `0x14274cecb` | `FUN_14274cecb` | - |
| 9 | `0x14274ced1` | `FUN_14274ced1` | - |
| 10 | `0x140590a90` | `basic_stringbuf::seekoff` | - |
| 11 | `0x140590d40` | `basic_stringbuf::seekpos` | - |
| 12 | `0x14274ceb3` | `FUN_14274ceb3` | - |
| 13 | `0x14274cebf` | `FUN_14274cebf` | - |
| 14 | `0x14274cead` | `FUN_14274cead` | - |

## std::basic_stringbuf<wchar_t, struct std::char_traits<wchar_t>, class std::allocator<wchar_t>>

**class** · size 0x78 (scan) · bases `std::basic_streambuf<wchar_t, struct std::char_traits<wchar_t>>` (RTTI) · namespace `std` · vftable `0x142ceaaf0` · source - (RTTI only) · status rtti-only

RTTI `std::basic_stringbuf<wchar_t, struct std::char_traits<wchar_t>, class std::allocator<wchar_t>>` · TD `0x143a53a90` · 1 RTTI vftables, 15 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::`<br>`basic_streambuf<`<br>`wchar_t, struct std:`<br>`:char_traits<`<br>`wchar_t>>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ceaaf0` · subobject +0x0 · 15 slots

COL `0x1432253d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401852c0` | `basic_stringbuf::~basic_stringbuf` | - |
| 1 | `0x14274cded` | `FUN_14274cded` | - |
| 2 | `0x14274cdf3` | `FUN_14274cdf3` | - |
| 3 | `0x140190680` | `basic_stringbuf::overflow` | - |
| 4 | `0x140190920` | `basic_stringbuf::pbackfail` | - |
| 5 | `0x14274ce05` | `FUN_14274ce05` | - |
| 6 | `0x140191430` | `basic_stringbuf::underflow` | - |
| 7 | `0x14274ce11` | `FUN_14274ce11` | - |
| 8 | `0x14274ce17` | `FUN_14274ce17` | - |
| 9 | `0x14274ce1d` | `FUN_14274ce1d` | - |
| 10 | `0x140190b90` | `basic_stringbuf::seekoff` | - |
| 11 | `0x140190e40` | `basic_stringbuf::seekpos` | - |
| 12 | `0x14274cdff` | `FUN_14274cdff` | - |
| 13 | `0x14274ce0b` | `FUN_14274ce0b` | - |
| 14 | `0x14274cdf9` | `FUN_14274cdf9` | - |

## std::basic_stringstream<char, struct std::char_traits<char>, class std::allocator<char>>

**class** · size unknown · bases `std::basic_iostream<char, struct std::char_traits<char>>`, `std::basic_istream<char, struct std::char_traits<char>>`, `std::basic_ios<char, struct std::char_traits<char>>`, `std::ios_base`, `std::_Iosb<int>`, `std::basic_ostream<char, struct std::char_traits<char>>`, `std::basic_ios<char, struct std::char_traits<char>>`, `std::ios_base`, `std::_Iosb<int>` (RTTI) · namespace `std` · vftable `0x142d98aa0` · source - (RTTI only) · status rtti-only

RTTI `std::basic_stringstream<char, struct std::char_traits<char>, class std::allocator<char>>` · TD `0x143a65db0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::basic_iostream<`<br>`char, struct std::`<br>`char_traits<char>>` | 0 | -1 | 0 | 8 | 64 | - |
| 2 | `std::basic_istream<`<br>`char, struct std::`<br>`char_traits<char>>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `std::basic_ios<`<br>`char, struct std::`<br>`char_traits<char>>` | 0 | 0 | 4 | 2 | 80 | - |
| 4 | `std::ios_base` | 0 | 0 | 4 | 1 | 64 | - |
| 5 | `std::_Iosb<int>` | 8 | 0 | 4 | 0 | 64 | - |
| 6 | `std::basic_ostream<`<br>`char, struct std::`<br>`char_traits<char>>` | 16 | -1 | 0 | 3 | 64 | - |
| 7 | `std::basic_ios<`<br>`char, struct std::`<br>`char_traits<char>>` | 0 | 0 | 4 | 2 | 80 | - |
| 8 | `std::ios_base` | 0 | 0 | 4 | 1 | 64 | - |
| 9 | `std::_Iosb<int>` | 8 | 0 | 4 | 0 | 64 | - |

### Vftable `0x142d98aa0` · subobject +0x98 · 1 slots

COL `0x14324d070` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408413a8` | `basic_stringstream::~basic_stringstream` | - |

## std::basic_stringstream<wchar_t, struct std::char_traits<wchar_t>, class std::allocator<wchar_t>>

**class** · size unknown · bases `std::basic_iostream<wchar_t, struct std::char_traits<wchar_t>>`, `std::basic_istream<wchar_t, struct std::char_traits<wchar_t>>`, `std::basic_ios<wchar_t, struct std::char_traits<wchar_t>>`, `std::ios_base`, `std::_Iosb<int>`, `std::basic_ostream<wchar_t, struct std::char_traits<wchar_t>>`, `std::basic_ios<wchar_t, struct std::char_traits<wchar_t>>`, `std::ios_base`, `std::_Iosb<int>` (RTTI) · namespace `std` · vftable `0x142de8210` · source - (RTTI only) · status rtti-only

RTTI `std::basic_stringstream<wchar_t, struct std::char_traits<wchar_t>, class std::allocator<wchar_t>>` · TD `0x143a6e820` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::basic_iostream<`<br>`wchar_t, struct std:`<br>`:char_traits<`<br>`wchar_t>>` | 0 | -1 | 0 | 8 | 64 | - |
| 2 | `std::basic_istream<`<br>`wchar_t, struct std:`<br>`:char_traits<`<br>`wchar_t>>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `std::basic_ios<`<br>`wchar_t, struct std:`<br>`:char_traits<`<br>`wchar_t>>` | 0 | 0 | 4 | 2 | 80 | - |
| 4 | `std::ios_base` | 0 | 0 | 4 | 1 | 64 | - |
| 5 | `std::_Iosb<int>` | 8 | 0 | 4 | 0 | 64 | - |
| 6 | `std::basic_ostream<`<br>`wchar_t, struct std:`<br>`:char_traits<`<br>`wchar_t>>` | 16 | -1 | 0 | 3 | 64 | - |
| 7 | `std::basic_ios<`<br>`wchar_t, struct std:`<br>`:char_traits<`<br>`wchar_t>>` | 0 | 0 | 4 | 2 | 80 | - |
| 8 | `std::ios_base` | 0 | 0 | 4 | 1 | 64 | - |
| 9 | `std::_Iosb<int>` | 8 | 0 | 4 | 0 | 64 | - |

### Vftable `0x142de8210` · subobject +0x98 · 1 slots

COL `0x1432629d8` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b91218` | `basic_stringstream::~basic_stringstream` | - |

## std::exception

**class** · size 0x18 (scan) · namespace `std` · vftable `0x142d216d8` · source - (RTTI only) · status rtti-only

RTTI `std::exception` · TD `0x143a565a8` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x142d216d8` · subobject +0x0 · 2 slots

COL `0x14322b4c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402d9050` | `FUN_1402d9050` | - |
| 1 | `0x1402e0ff0` | `std::exception::what` | - |

## std::invalid_argument

**class** · size 0x18 (scan) · bases `std::logic_error`, `std::exception` (RTTI) · namespace `std` · vftable `0x142dcd2e0` · source - (RTTI only) · status rtti-only

RTTI `std::invalid_argument` · TD `0x143a6b280` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::logic_error` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dcd2e0` · subobject +0x0 · 2 slots

COL `0x14325ae38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a81700` | `invalid_argument::std::~std` | - |
| 1 | `0x1402e0ff0` | `std::exception::what` | - |

## std::ios_base

**class** · size unknown · namespace `std` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `std::ios_base` · TD `0x143a53c30` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## std::logic_error

**class** · size 0x18 (scan) · bases `std::exception` (RTTI) · namespace `std` · vftable `0x142dcd2c8` · source - (RTTI only) · status rtti-only

RTTI `std::logic_error` · TD `0x143a6b2b0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dcd2c8` · subobject +0x0 · 2 slots

COL `0x14325adb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a81740` | `logic_error::std::~std` | - |
| 1 | `0x1402e0ff0` | `std::exception::what` | - |

## std::runtime_error

**class** · size 0x18 (scan) · bases `std::exception` (RTTI) · namespace `std` · vftable `0x142d21708` · source - (RTTI only) · status rtti-only

RTTI `std::runtime_error` · TD `0x143a547d0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d21708` · subobject +0x0 · 2 slots

COL `0x14322b538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402d9090` | `FUN_1402d9090` | - |
| 1 | `0x1402e0ff0` | `std::exception::what` | - |

---
[Class Atlas](Class-Atlas) · [Class Atlas - sdk](Class-Atlas---sdk)

