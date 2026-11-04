# RTTI only (game types with no source view) (D - T)

[Class Atlas](Class-Atlas) · [Class Atlas - rtti-only](Class-Atlas---rtti-only) · 316 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## DungeonMissionUseSp

**class** · size 0x30 (scan) · bases `DungeonMissionEvent`, `DungeonMissionCli`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142ddbc40` · source - (RTTI only) · status rtti-only

RTTI `DungeonMissionUseSp` · TD `0x143a6d128` · 1 RTTI vftables, 5 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DungeonMissionEvent` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `DungeonMissionCli` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddbc40` · subobject +0x0 · 5 slots

COL `0x14325f300` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b20550` | `DungeonMissionUseSp::~DungeonMissionUseSp` | - |
| 1 | `0x140b1ecc0` | `DungeonMissionUseSp::GetTypeName` | - |
| 2 | `0x140b1e520` | `DungeonMissionEvent::vfunc_2` | yes |
| 3 | `0x140b1df60` | `DungeonMissionCli::vfunc_3` | yes |
| 4 | `0x140b1e560` | `DungeonMissionEvent::vfunc_4` | yes |

## EntityHelper::SceneGraphMeshFunctor<class NiMesh>

**class** · size unknown · bases `efd::MemObject` (RTTI) · namespace `EntityHelper` · vftable `0x142ebd398` · source - (RTTI only) · status rtti-only

RTTI `EntityHelper::SceneGraphMeshFunctor<class NiMesh>` · TD `0x143a83b70` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ebd398` · subobject +0x0 · 1 slots

COL `0x14328b108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c9790` | `SceneGraphMeshFunctor::vfunc_0` | - |

## EntityHelper::SceneGraphMeshFunctor<class NiMeshHWInstance>

**class** · size unknown · bases `efd::MemObject` (RTTI) · namespace `EntityHelper` · vftable `0x142ebd3a8` · source - (RTTI only) · status rtti-only

RTTI `EntityHelper::SceneGraphMeshFunctor<class NiMeshHWInstance>` · TD `0x143a83bc0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ebd3a8` · subobject +0x0 · 1 slots

COL `0x14328b188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c9820` | `SceneGraphMeshFunctor::vfunc_0` | - |

## FieldPropertyEnableLocalCameraCli

**class** · size 0x20 (scan) · bases `FieldPropertyEnableLocalCamera`, `FieldProperty`, `CPtred` (RTTI) · vftable `0x142ddd320` · source - (RTTI only) · status rtti-only

RTTI `FieldPropertyEnableLocalCameraCli` · TD `0x143a6d4e0` · 1 RTTI vftables, 6 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyEnableLocalCamera` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddd320` · subobject +0x0 · 6 slots

COL `0x14325fd48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b283a0` | `FieldPropertyEnableLocalCameraCli::`<br>`~FieldPropertyEnableLocalCameraCli` | - |
| 1 | `0x140381a60` | `FieldPropertyEnableLocalCamera::vfunc_1` | yes |
| 2 | `0x140381aa0` | `FieldPropertyEnableLocalCamera::vfunc_2` | yes |
| 3 | `0x140381af0` | `FieldPropertyEnableLocalCamera::vfunc_3` | yes |
| 4 | `0x140b27ca0` | `FieldPropertyEnableLocalCameraCli::vfunc_4` | - |
| 5 | `0x140b27cd0` | `FieldPropertyEnableLocalCameraCli::vfunc_5` | - |

## FieldPropertyGravityCli

**class** · size 0x20 (scan) · bases `FieldPropertyGravity`, `FieldProperty`, `CPtred` (RTTI) · vftable `0x142ddd160` · source - (RTTI only) · status rtti-only

RTTI `FieldPropertyGravityCli` · TD `0x143a6d340` · 1 RTTI vftables, 6 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyGravity` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddd160` · subobject +0x0 · 6 slots

COL `0x14325f8c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b283e0` | `FieldPropertyGravityCli::`<br>`~FieldPropertyGravityCli` | - |
| 1 | `0x140380970` | `FieldPropertyGravity::vfunc_1` | yes |
| 2 | `0x1403809b0` | `FieldPropertyGravity::vfunc_2` | yes |
| 3 | `0x140380a00` | `FieldPropertyGravity::vfunc_3` | yes |
| 4 | `0x140b27660` | `FieldPropertyGravityCli::vfunc_4` | - |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

## FieldPropertyHideMyPCCli

**class** · size 0x18 (scan) · bases `FieldPropertyHideMyPC`, `FieldProperty`, `CPtred` (RTTI) · vftable `0x142ddd1d0` · source - (RTTI only) · status rtti-only

RTTI `FieldPropertyHideMyPCCli` · TD `0x143a6d3a8` · 1 RTTI vftables, 6 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyHideMyPC` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddd1d0` · subobject +0x0 · 6 slots

COL `0x14325f9e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b28420` | `FieldPropertyHideMyPCCli::`<br>`~FieldPropertyHideMyPCCli` | - |
| 1 | `0x140380be0` | `FieldPropertyHideMyPC::vfunc_1` | yes |
| 2 | `0x140380c10` | `FieldPropertyHideMyPC::vfunc_2` | yes |
| 3 | `0x140380c40` | `FieldPropertyHideMyPC::vfunc_3` | yes |
| 4 | `0x140b27700` | `FieldPropertyHideMyPCCli::vfunc_4` | - |
| 5 | `0x140b27790` | `FieldPropertyHideMyPCCli::vfunc_5` | - |

## FieldPropertyLockMyPCCli

**class** · size 0x18 (scan) · bases `FieldPropertyLockMyPC`, `FieldProperty`, `CPtred` (RTTI) · vftable `0x142ddd208` · source - (RTTI only) · status rtti-only

RTTI `FieldPropertyLockMyPCCli` · TD `0x143a6d3d8` · 1 RTTI vftables, 6 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyLockMyPC` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddd208` · subobject +0x0 · 6 slots

COL `0x14325fa78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b28460` | `FieldPropertyLockMyPCCli::`<br>`~FieldPropertyLockMyPCCli` | - |
| 1 | `0x140380ca0` | `FieldPropertyLockMyPC::vfunc_1` | yes |
| 2 | `0x140380cd0` | `FieldPropertyLockMyPC::vfunc_2` | yes |
| 3 | `0x140380d00` | `FieldPropertyLockMyPC::vfunc_3` | yes |
| 4 | `0x140b27820` | `FieldPropertyLockMyPCCli::vfunc_4` | - |
| 5 | `0x140b27860` | `FieldPropertyLockMyPCCli::vfunc_5` | - |

## FieldPropertyMusicConcertCli

**class** · size 0x28 (scan) · bases `FieldPropertyMusicConcert`, `FieldProperty`, `CPtred` (RTTI) · vftable `0x142ddd198` · source - (RTTI only) · status rtti-only

RTTI `FieldPropertyMusicConcertCli` · TD `0x143a6d370` · 1 RTTI vftables, 6 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyMusicConcert` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddd198` · subobject +0x0 · 6 slots

COL `0x14325f958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b284a0` | `FieldPropertyMusicConcertCli::`<br>`~FieldPropertyMusicConcertCli` | - |
| 1 | `0x140380ad0` | `FieldPropertyMusicConcert::vfunc_1` | yes |
| 2 | `0x140380b20` | `FieldPropertyMusicConcert::vfunc_2` | yes |
| 3 | `0x140380b80` | `FieldPropertyMusicConcert::vfunc_3` | yes |
| 4 | `0x140b27690` | `FieldPropertyMusicConcertCli::vfunc_4` | - |
| 5 | `0x140b276d0` | `FieldPropertyMusicConcertCli::vfunc_5` | - |

## FieldPropertyPhotoStudioCli

**class** · size 0x20 (scan) · bases `FieldPropertyPhotoStudio`, `FieldProperty`, `CPtred` (RTTI) · vftable `0x142ddd358` · source - (RTTI only) · status rtti-only

RTTI `FieldPropertyPhotoStudioCli` · TD `0x143a6d518` · 1 RTTI vftables, 6 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyPhotoStudio` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddd358` · subobject +0x0 · 6 slots

COL `0x14325fdd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b284e0` | `FieldPropertyPhotoStudioCli::`<br>`~FieldPropertyPhotoStudioCli` | - |
| 1 | `0x140381ba0` | `FieldPropertyPhotoStudio::vfunc_1` | yes |
| 2 | `0x140381be0` | `FieldPropertyPhotoStudio::vfunc_2` | yes |
| 3 | `0x140381c30` | `FieldPropertyPhotoStudio::vfunc_3` | yes |
| 4 | `0x140b27d00` | `FieldPropertyPhotoStudioCli::vfunc_4` | - |
| 5 | `0x140b27d30` | `FieldPropertyPhotoStudioCli::vfunc_5` | - |

## FieldPropertyUserTagSymbolCli

**class** · size 0x28 (scan) · bases `FieldPropertyUserTagSymbol`, `FieldProperty`, `CPtred` (RTTI) · vftable `0x142ddd240` · source - (RTTI only) · status rtti-only

RTTI `FieldPropertyUserTagSymbolCli` · TD `0x143a6d408` · 1 RTTI vftables, 6 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyUserTagSymbol` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddd240` · subobject +0x0 · 6 slots

COL `0x14325fb08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b28520` | `FieldPropertyUserTagSymbolCli::`<br>`~FieldPropertyUserTagSymbolCli` | - |
| 1 | `0x140380e10` | `FieldPropertyUserTagSymbol::vfunc_1` | yes |
| 2 | `0x140380e70` | `FieldPropertyUserTagSymbol::vfunc_2` | yes |
| 3 | `0x140380ed0` | `FieldPropertyUserTagSymbol::vfunc_3` | yes |
| 4 | `0x140b278a0` | `FieldPropertyUserTagSymbolCli::vfunc_4` | - |
| 5 | `0x1403808d0` | `FieldProperty::vfunc_5` | yes |

## FieldPropertyWeatherCli

**class** · size 0x20 (scan) · bases `FieldPropertyWeather`, `FieldProperty`, `CPtred` (RTTI) · vftable `0x142ddd278` · source - (RTTI only) · status rtti-only

RTTI `FieldPropertyWeatherCli` · TD `0x143a6d440` · 1 RTTI vftables, 6 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FieldPropertyWeather` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `FieldProperty` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddd278` · subobject +0x0 · 6 slots

COL `0x14325fb98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b28560` | `FieldPropertyWeatherCli::`<br>`~FieldPropertyWeatherCli` | - |
| 1 | `0x140381420` | `FieldPropertyWeather::vfunc_1` | yes |
| 2 | `0x140381470` | `FieldPropertyWeather::vfunc_2` | yes |
| 3 | `0x1403814d0` | `FieldPropertyWeather::vfunc_3` | yes |
| 4 | `0x140b278d0` | `FieldPropertyWeatherCli::vfunc_4` | - |
| 5 | `0x140b27900` | `FieldPropertyWeatherCli::vfunc_5` | - |

## FunctorHandler<class TFunctor<bool, class ParamList<class TiXmlDocument &, class EmptyParam>>, bool (__cdecl *)(class TiXmlDocument &)>

**class** · size 0x10 (scan) · bases `FunctorImpl<bool, class ParamList<class TiXmlDocument &, class EmptyParam>>`, `FunctorImplBase<bool>` (RTTI) · vftable `0x142f46850` · source - (RTTI only) · status rtti-only

RTTI `FunctorHandler<class TFunctor<bool, class ParamList<class TiXmlDocument &, class EmptyParam>>, bool (__cdecl *)(class TiXmlDocument &)>` · TD `0x143a92110` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<bool,`<br>`class ParamList<`<br>`class TiXmlDocument`<br>`&, class EmptyParam>`<br>`>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`bool>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f46850` · subobject +0x0 · 3 slots

COL `0x1432ad520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416295a0` | `FunctorHandler::~FunctorHandler` | yes |
| 1 | `0x141629a70` | `FunctorHandler::Clone` | - |
| 2 | `0x141629500` | `FunctorHandler::Invoke` | - |

## FunctorHandler<class TFunctor<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<bool, class EmptyParam>>>, class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> (__cdecl *)(class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, bool)>

**class** · size 0x10 (scan) · bases `FunctorImpl<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<bool, class EmptyParam>>>`, `FunctorImplBase<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>` (RTTI) · vftable `0x142f46890` · source - (RTTI only) · status rtti-only

RTTI `FunctorHandler<class TFunctor<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<bool, class EmptyParam>>>, class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> (__cdecl *)(class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, bool)>` · TD `0x143a922c0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<class`<br>`ATL::CStringT<`<br>`char, class`<br>`StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`>, class ParamList<`<br>`class ATL::CStringT<`<br>`char, class`<br>`StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`>, class ParamList<`<br>`bool, class`<br>`EmptyParam>>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`class ATL::CStringT<`<br>`char, class`<br>`StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`>>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f46890` · subobject +0x0 · 3 slots

COL `0x1432ad630` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141629560` | `FunctorHandler::~FunctorHandler` | yes |
| 1 | `0x141629a20` | `FunctorHandler::Clone` | - |
| 2 | `0x141629440` | `FunctorHandler::Invoke` | - |

## FunctorHandler<class TFunctor<class Scaleform::Render::Image *, class ParamList<class GFxImageLoader::Protocol const &, class ParamList<class Scaleform::Render::TextureManager *, class EmptyParam>>>, class Scaleform::Render::Image * (__cdecl *)(class GFxImageLoader::Protocol const &, class Scaleform::Render::TextureManager *)>

**class** · size 0x10 (scan) · bases `FunctorImpl<class Scaleform::Render::Image *, class ParamList<class GFxImageLoader::Protocol const &, class ParamList<class Scaleform::Render::TextureManager *, class EmptyParam>>>`, `FunctorImplBase<class Scaleform::Render::Image *>` (RTTI) · vftable `0x142f1e6c0` · source - (RTTI only) · status rtti-only

RTTI `FunctorHandler<class TFunctor<class Scaleform::Render::Image *, class ParamList<class GFxImageLoader::Protocol const &, class ParamList<class Scaleform::Render::TextureManager *, class EmptyParam>>>, class Scaleform::Render::Image * (__cdecl *)(class GFxImageLoader::Protocol const &, class Scaleform::Render::TextureManager *)>` · TD `0x143a8bfd0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImpl<class`<br>`Scaleform::Render:`<br>`:Image *, class`<br>`ParamList<class`<br>`GFxImageLoader::`<br>`Protocol const &,`<br>`class ParamList<`<br>`class Scaleform::`<br>`Render::`<br>`TextureManager *,`<br>`class EmptyParam>>>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `FunctorImplBase<`<br>`class Scaleform::`<br>`Render::Image *>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f1e6c0` · subobject +0x0 · 3 slots

COL `0x14329d620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414984a0` | `FunctorHandler::~FunctorHandler` | yes |
| 1 | `0x1414a54f0` | `FunctorHandler::Clone` | - |
| 2 | `0x1414981e0` | `FunctorHandler::Invoke` | - |

## FunctorImpl<bool, class ParamList<class TiXmlDocument &, class EmptyParam>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<bool>` (RTTI) · vftable `0x142f466b8` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<bool, class ParamList<class TiXmlDocument &, class EmptyParam>>` · TD `0x143a91e80` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`bool>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f466b8` · subobject +0x0 · 3 slots

COL `0x1432ad130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141629660` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<bool, class ParamList<struct HWND__*, class EmptyParam>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<bool>` (RTTI) · vftable `0x142fe2550` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<bool, class ParamList<struct HWND__*, class EmptyParam>>` · TD `0x143a9cb80` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`bool>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fe2550` · subobject +0x0 · 3 slots

COL `0x1432c86e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aee670` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<bool, class EmptyParam>>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>` (RTTI) · vftable `0x142f466f0` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<bool, class EmptyParam>>>` · TD `0x143a91ee0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`class ATL::CStringT<`<br>`char, class`<br>`StrTraitMFC_DLL<`<br>`char, class ATL::`<br>`ChTraitsCRT<char>>`<br>`>>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f466f0` · subobject +0x0 · 3 slots

COL `0x1432ad1b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416295e0` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<class Scaleform::Render::Image *, class ParamList<class GFxImageLoader::Protocol const &, class ParamList<class Scaleform::Render::TextureManager *, class EmptyParam>>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<class Scaleform::Render::Image *>` (RTTI) · vftable `0x142f1e070` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<class Scaleform::Render::Image *, class ParamList<class GFxImageLoader::Protocol const &, class ParamList<class Scaleform::Render::TextureManager *, class EmptyParam>>>` · TD `0x143a8b9c0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`class Scaleform::`<br>`Render::Image *>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f1e070` · subobject +0x0 · 3 slots

COL `0x14329c460` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414984e0` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<int, class EmptyParam>

**class** · size 0x8 (scan) · bases `FunctorImplBase<int>` (RTTI) · vftable `0x142e23ba8` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<int, class EmptyParam>` · TD `0x143a74f98` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e23ba8` · subobject +0x0 · 3 slots

COL `0x14326e188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf9830` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<unsigned int, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class EmptyParam>>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<unsigned int>` (RTTI) · vftable `0x142ebb888` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<unsigned int, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>> const &, class EmptyParam>>>` · TD `0x143a83440` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`unsigned int>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ebb888` · subobject +0x0 · 3 slots

COL `0x14328a518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411b0f50` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<unsigned long, class ParamList<unsigned long, class ParamList<unsigned char *, class ParamList<unsigned long, class ParamList<unsigned char **, class ParamList<unsigned long, class EmptyParam>>>>>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<unsigned long>` (RTTI) · vftable `0x142d339d8` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<unsigned long, class ParamList<unsigned long, class ParamList<unsigned char *, class ParamList<unsigned long, class ParamList<unsigned char **, class ParamList<unsigned long, class EmptyParam>>>>>>` · TD `0x143a59440` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`unsigned long>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d339d8` · subobject +0x0 · 3 slots

COL `0x143231d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a88b0` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<void, class EmptyParam>

**class** · size 0x8 (scan) · bases `FunctorImplBase<void>` (RTTI) · vftable `0x142dbfbc0` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<void, class EmptyParam>` · TD `0x143a69e88` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dbfbc0` · subobject +0x0 · 3 slots

COL `0x143257688` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2210` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class EmptyParam>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<void>` (RTTI) · vftable `0x142e12268` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class EmptyParam>>` · TD `0x143a730f0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e12268` · subobject +0x0 · 3 slots

COL `0x14326a248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c7fb30` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<struct _FILETIME, class EmptyParam>>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<void>` (RTTI) · vftable `0x142f46830` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<void, class ParamList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ParamList<struct _FILETIME, class EmptyParam>>>` · TD `0x143a92070` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f46830` · subobject +0x0 · 3 slots

COL `0x1432ad4a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141629620` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<void, class ParamList<int, class EmptyParam>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<void>` (RTTI) · vftable `0x142fe03a0` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<void, class ParamList<int, class EmptyParam>>` · TD `0x143a9c890` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fe03a0` · subobject +0x0 · 3 slots

COL `0x1432c8108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141ad02a0` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImpl<void, class ParamList<void *, class EmptyParam>>

**class** · size 0x8 (scan) · bases `FunctorImplBase<void>` (RTTI) · vftable `0x142ec2400` · source - (RTTI only) · status rtti-only

RTTI `FunctorImpl<void, class ParamList<void *, class EmptyParam>>` · TD `0x143a84380` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctorImplBase<`<br>`void>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ec2400` · subobject +0x0 · 3 slots

COL `0x14328c208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141215120` | `FunctorImpl::~FunctorImpl` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImplBase<bool>

**class** · size 0x8 (scan) · vftable `0x142f466a0` · source - (RTTI only) · status rtti-only

RTTI `FunctorImplBase<bool>` · TD `0x143a91dd8` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f466a0` · subobject +0x0 · 2 slots

COL `0x1432ad040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416296e0` | `FunctorImplBase::~FunctorImplBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImplBase<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>

**class** · size 0x8 (scan) · vftable `0x142f466d8` · source - (RTTI only) · status rtti-only

RTTI `FunctorImplBase<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>` · TD `0x143a91e10` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f466d8` · subobject +0x0 · 2 slots

COL `0x1432ad0b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416296a0` | `FunctorImplBase::~FunctorImplBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImplBase<class Scaleform::Render::Image *>

**class** · size 0x8 (scan) · vftable `0x142f1e058` · source - (RTTI only) · status rtti-only

RTTI `FunctorImplBase<class Scaleform::Render::Image *>` · TD `0x143a8b970` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f1e058` · subobject +0x0 · 2 slots

COL `0x14329c3e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498520` | `FunctorImplBase::~FunctorImplBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImplBase<int>

**class** · size 0x8 (scan) · vftable `0x142e23b90` · source - (RTTI only) · status rtti-only

RTTI `FunctorImplBase<int>` · TD `0x143a74fd0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e23b90` · subobject +0x0 · 2 slots

COL `0x14326e258` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf9870` | `FunctorImplBase::~FunctorImplBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImplBase<unsigned int>

**class** · size 0x8 (scan) · vftable `0x142ebb870` · source - (RTTI only) · status rtti-only

RTTI `FunctorImplBase<unsigned int>` · TD `0x143a83368` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ebb870` · subobject +0x0 · 2 slots

COL `0x14328a360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411b0f90` | `FunctorImplBase::~FunctorImplBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImplBase<unsigned long>

**class** · size 0x8 (scan) · vftable `0x142d339c0` · source - (RTTI only) · status rtti-only

RTTI `FunctorImplBase<unsigned long>` · TD `0x143a594d0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d339c0` · subobject +0x0 · 2 slots

COL `0x143231dd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a88f0` | `FunctorImplBase::~FunctorImplBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## FunctorImplBase<void>

**class** · size 0x8 (scan) · vftable `0x142dbfba8` · source - (RTTI only) · status rtti-only

RTTI `FunctorImplBase<void>` · TD `0x143a69ec0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dbfba8` · subobject +0x0 · 2 slots

COL `0x143257758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2250` | `FunctorImplBase::~FunctorImplBase` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## GalleryContext::Card

**class** · size 0x20 (scan) · bases `CPtred` (RTTI) · namespace `GalleryContext` · vftable `0x142d41528` · source - (RTTI only) · status rtti-only

RTTI `GalleryContext::Card` · TD `0x143a5b3f8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d41528` · subobject +0x0 · 1 slots

COL `0x143236ba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403e99d0` | `Card::GalleryContext::~GalleryContext` | - |

## GameEventShutdownDesignersMarket

**class** · size 0xf8 (scan) · bases `GameEventShutdownNoParam`, `GameEvent`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142d45500` · source - (RTTI only) · status rtti-only

RTTI `GameEventShutdownDesignersMarket` · TD `0x143a5bc70` · 1 RTTI vftables, 10 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdownNoParam` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d45500` · subobject +0x0 · 10 slots

COL `0x143238180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e630` | `GameEventShutdownDesignersMarket::`<br>`~GameEventShutdownDesignersMarket` | - |
| 1 | `0x14041db10` | `GameEventShutdownDesignersMarket::`<br>`GetTypeName` | - |
| 2 | `0x14041d780` | `GameEventShutdownNoParam::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d790` | `GameEventShutdownNoParam::OnStart` | yes |
| 6 | `0x14041d7d0` | `GameEventShutdownNoParam::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

## GameEventShutdownEnchantScroll

**class** · size 0xf8 (scan) · bases `GameEventShutdown`, `GameEvent`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142d456b8` · source - (RTTI only) · status rtti-only

RTTI `GameEventShutdownEnchantScroll` · TD `0x143a5bd78` · 1 RTTI vftables, 10 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdown` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d456b8` · subobject +0x0 · 10 slots

COL `0x143238478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e6b0` | `GameEventShutdownEnchantScroll::`<br>`~GameEventShutdownEnchantScroll` | - |
| 1 | `0x14041dfc0` | `GameEventShutdownEnchantScroll::GetTypeName` | - |
| 2 | `0x14041d540` | `GameEventShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

## GameEventShutdownItemSocketTarget

**class** · size 0xf8 (scan) · bases `GameEventShutdown`, `GameEvent`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142d45710` · source - (RTTI only) · status rtti-only

RTTI `GameEventShutdownItemSocketTarget` · TD `0x143a5bdb0` · 1 RTTI vftables, 10 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdown` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d45710` · subobject +0x0 · 10 slots

COL `0x143238510` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e6f0` | `GameEventShutdownItemSocketTarget::`<br>`~GameEventShutdownItemSocketTarget` | - |
| 1 | `0x14041e0b0` | `GameEventShutdownItemSocketTarget::`<br>`GetTypeName` | - |
| 2 | `0x14041d540` | `GameEventShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

## GameEventShutdownItemSocketTargetGemStone

**class** · size 0xf8 (scan) · bases `GameEventShutdown`, `GameEvent`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142d45768` · source - (RTTI only) · status rtti-only

RTTI `GameEventShutdownItemSocketTargetGemStone` · TD `0x143a5bdf0` · 1 RTTI vftables, 10 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdown` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d45768` · subobject +0x0 · 10 slots

COL `0x1432385a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e730` | `GameEventShutdownItemSocketTargetGemStone:`<br>`:~GameEventShutdownItemSocketTargetGemStone` | - |
| 1 | `0x14041e1a0` | `GameEventShutdownItemSocketTargetGemStone:`<br>`:GetTypeName` | - |
| 2 | `0x14041d540` | `GameEventShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

## GameEventShutdownMastery

**class** · size 0xf8 (scan) · bases `GameEventShutdown`, `GameEvent`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142d45608` · source - (RTTI only) · status rtti-only

RTTI `GameEventShutdownMastery` · TD `0x143a5bd10` · 1 RTTI vftables, 10 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdown` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d45608` · subobject +0x0 · 10 slots

COL `0x143238348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e770` | `GameEventShutdownMastery::`<br>`~GameEventShutdownMastery` | - |
| 1 | `0x14041dde0` | `GameEventShutdownMastery::GetTypeName` | - |
| 2 | `0x14041d540` | `GameEventShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

## GameEventShutdownMasteryReward

**class** · size 0xf8 (scan) · bases `GameEventShutdown`, `GameEvent`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142d45660` · source - (RTTI only) · status rtti-only

RTTI `GameEventShutdownMasteryReward` · TD `0x143a5bd40` · 1 RTTI vftables, 10 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdown` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d45660` · subobject +0x0 · 10 slots

COL `0x1432383e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e7b0` | `GameEventShutdownMasteryReward::`<br>`~GameEventShutdownMasteryReward` | - |
| 1 | `0x14041ded0` | `GameEventShutdownMasteryReward::GetTypeName` | - |
| 2 | `0x14041d540` | `GameEventShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

## GameEventShutdownMusicScoreMarket

**class** · size 0xf8 (scan) · bases `GameEventShutdownNoParam`, `GameEvent`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142d45558` · source - (RTTI only) · status rtti-only

RTTI `GameEventShutdownMusicScoreMarket` · TD `0x143a5bca8` · 1 RTTI vftables, 10 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdownNoParam` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d45558` · subobject +0x0 · 10 slots

COL `0x143238218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e7f0` | `GameEventShutdownMusicScoreMarket::`<br>`~GameEventShutdownMusicScoreMarket` | - |
| 1 | `0x14041dc00` | `GameEventShutdownMusicScoreMarket::`<br>`GetTypeName` | - |
| 2 | `0x14041d780` | `GameEventShutdownNoParam::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d790` | `GameEventShutdownNoParam::OnStart` | yes |
| 6 | `0x14041d7d0` | `GameEventShutdownNoParam::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

## GameEventShutdownNpcTalk

**class** · size 0xf8 (scan) · bases `GameEventShutdown`, `GameEvent`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142d455b0` · source - (RTTI only) · status rtti-only

RTTI `GameEventShutdownNpcTalk` · TD `0x143a5bce0` · 1 RTTI vftables, 10 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdown` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d455b0` · subobject +0x0 · 10 slots

COL `0x1432382b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e870` | `GameEventShutdownNpcTalk::`<br>`~GameEventShutdownNpcTalk` | - |
| 1 | `0x14041dcf0` | `GameEventShutdownNpcTalk::GetTypeName` | - |
| 2 | `0x14041d540` | `GameEventShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

## GameEventShutdownShop

**class** · size 0xf8 (scan) · bases `GameEventShutdown`, `GameEvent`, `ClassObject`, `CPtred` (RTTI) · vftable `0x142d45450` · source - (RTTI only) · status rtti-only

RTTI `GameEventShutdownShop` · TD `0x143a5bc08` · 1 RTTI vftables, 10 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventShutdown` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d45450` · subobject +0x0 · 10 slots

COL `0x143238050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14041e8b0` | `GameEventShutdownShop::`<br>`~GameEventShutdownShop` | - |
| 1 | `0x14041d870` | `GameEventShutdownShop::GetTypeName` | - |
| 2 | `0x14041d540` | `GameEventShutdown::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x1402e21d0` | `GameEvent::vfunc_4` | yes |
| 5 | `0x14041d580` | `GameEventShutdown::OnStart` | yes |
| 6 | `0x14041d610` | `GameEventShutdown::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

## GameRanking::Arcade

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf2a8` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::Arcade` · TD `0x143a6dc98` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf2a8` · subobject +0x0 · 7 slots

COL `0x1432610b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b44df0` | `Arcade::GameRanking::~GameRanking` | - |
| 1 | `0x140b3ab90` | `GameRanking::Arcade::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b3af20` | `GameRanking::Arcade::Search` | - |
| 5 | `0x140b3ad70` | `GameRanking::Arcade::GetPage` | - |
| 6 | `0x140b3b0f0` | `GameRanking::Arcade::Merge` | - |

## GameRanking::BossColosseum

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf468` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::BossColosseum` · TD `0x143a6de10` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf468` · subobject +0x0 · 7 slots

COL `0x143261470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b44e70` | `BossColosseum::GameRanking::~GameRanking` | - |
| 1 | `0x140b3d3f0` | `GameRanking::BossColosseum::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b3d780` | `GameRanking::BossColosseum::Search` | - |
| 5 | `0x140b3d5d0` | `GameRanking::BossColosseum::GetPage` | - |
| 6 | `0x140b3d950` | `GameRanking::BossColosseum::Merge` | - |

## GameRanking::BossDamageAmount

**class** · size 0x58 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf368` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::BossDamageAmount` · TD `0x143a6dd38` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf368` · subobject +0x0 · 7 slots

COL `0x143261250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b44ef0` | `BossDamageAmount::GameRanking::`<br>`~GameRanking` | - |
| 1 | `0x140b3bdd0` | `GameRanking::BossDamageAmount::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b493b0` | `GameRanking::IResponse::Search` | - |
| 5 | `0x140b3bf70` | `GameRanking::BossDamageAmount::GetPage` | - |
| 6 | `0x140b45f70` | `GameRanking::IResponse::Merge` | - |

## GameRanking::BossDamageCount

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf2e8` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::BossDamageCount` · TD `0x143a6dcc8` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf2e8` · subobject +0x0 · 7 slots

COL `0x143261140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b44f70` | `BossDamageCount::GameRanking::~GameRanking` | - |
| 1 | `0x140b3b2f0` | `GameRanking::BossDamageCount::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b3b680` | `GameRanking::BossDamageCount::Search` | - |
| 5 | `0x140b3b4d0` | `GameRanking::BossDamageCount::GetPage` | - |
| 6 | `0x140b3b850` | `GameRanking::BossDamageCount::Merge` | - |

## GameRanking::BossDamageDate

**class** · size 0x58 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf328` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::BossDamageDate` · TD `0x143a6dd00` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf328` · subobject +0x0 · 7 slots

COL `0x1432611c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b44ff0` | `BossDamageDate::GameRanking::~GameRanking` | - |
| 1 | `0x140b3ba30` | `GameRanking::BossDamageDate::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b493b0` | `GameRanking::IResponse::Search` | - |
| 5 | `0x140b3bbd0` | `GameRanking::BossDamageDate::GetPage` | - |
| 6 | `0x140b45f70` | `GameRanking::IResponse::Merge` | - |

## GameRanking::BossKillCount

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf228` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::BossKillCount` · TD `0x143a6dc30` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf228` · subobject +0x0 · 7 slots

COL `0x143260fa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45070` | `BossKillCount::GameRanking::~GameRanking` | - |
| 1 | `0x140b3a090` | `GameRanking::BossKillCount::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b3a420` | `GameRanking::BossKillCount::Search` | - |
| 5 | `0x140b3a270` | `GameRanking::BossKillCount::GetPage` | - |
| 6 | `0x140b3a5f0` | `GameRanking::BossKillCount::Merge` | - |

## GameRanking::BossKillRecord

**class** · size 0x58 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf268` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::BossKillRecord` · TD `0x143a6dc60` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf268` · subobject +0x0 · 7 slots

COL `0x143261030` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45130` | `BossKillRecord::GameRanking::~GameRanking` | - |
| 1 | `0x140b3a7d0` | `GameRanking::BossKillRecord::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b493b0` | `GameRanking::IResponse::Search` | - |
| 5 | `0x140b3a970` | `GameRanking::BossKillRecord::GetPage` | - |
| 6 | `0x140b45f70` | `GameRanking::IResponse::Merge` | - |

## GameRanking::BossRumbleCount

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf3a8` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::BossRumbleCount` · TD `0x143a6dd70` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf3a8` · subobject +0x0 · 7 slots

COL `0x1432612d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b451b0` | `BossRumbleCount::GameRanking::~GameRanking` | - |
| 1 | `0x140b3c190` | `GameRanking::BossRumbleCount::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b3c520` | `GameRanking::BossRumbleCount::Search` | - |
| 5 | `0x140b3c370` | `GameRanking::BossRumbleCount::GetPage` | - |
| 6 | `0x140b3c6f0` | `GameRanking::BossRumbleCount::Merge` | - |

## GameRanking::BossRumbleRecord

**class** · size 0x58 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf3e8` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::BossRumbleRecord` · TD `0x143a6dda8` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf3e8` · subobject +0x0 · 7 slots

COL `0x143261360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45230` | `BossRumbleRecord::GameRanking::`<br>`~GameRanking` | - |
| 1 | `0x140b3c8d0` | `GameRanking::BossRumbleRecord::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b493b0` | `GameRanking::IResponse::Search` | - |
| 5 | `0x140b3ca70` | `GameRanking::BossRumbleRecord::GetPage` | - |
| 6 | `0x140b45f70` | `GameRanking::IResponse::Merge` | - |

## GameRanking::DarkStream

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf128` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::DarkStream` · TD `0x143a6db68` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf128` · subobject +0x0 · 7 slots

COL `0x143260d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45a70` | `DarkStream::GameRanking::~GameRanking` | - |
| 1 | `0x140b38310` | `GameRanking::DarkStream::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b386a0` | `GameRanking::DarkStream::Search` | - |
| 5 | `0x140b384f0` | `GameRanking::DarkStream::GetPage` | - |
| 6 | `0x140b38870` | `GameRanking::DarkStream::Merge` | - |

## GameRanking::GuildPvp

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf1a8` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::GuildPvp` · TD `0x143a6dbc8` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf1a8` · subobject +0x0 · 7 slots

COL `0x143260e98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45af0` | `GuildPvp::GameRanking::~GameRanking` | - |
| 1 | `0x140b391d0` | `GameRanking::GuildPvp::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b39560` | `GameRanking::GuildPvp::Search` | - |
| 5 | `0x140b393b0` | `GameRanking::GuildPvp::GetPage` | - |
| 6 | `0x140b39730` | `GameRanking::GuildPvp::Merge` | - |

## GameRanking::GuildTrophy

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf0a8` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::GuildTrophy` · TD `0x143a6db08` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf0a8` · subobject +0x0 · 7 slots

COL `0x143260c78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45b70` | `GuildTrophy::GameRanking::~GameRanking` | - |
| 1 | `0x140b374a0` | `GameRanking::GuildTrophy::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b37820` | `GameRanking::GuildTrophy::Search` | - |
| 5 | `0x140b37670` | `GameRanking::GuildTrophy::GetPage` | - |
| 6 | `0x140b379e0` | `GameRanking::GuildTrophy::Merge` | - |

## GameRanking::UgcMapCommendation

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf1e8` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::UgcMapCommendation` · TD `0x143a6dbf8` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf1e8` · subobject +0x0 · 7 slots

COL `0x143260f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45d70` | `UgcMapCommendation::GameRanking::`<br>`~GameRanking` | - |
| 1 | `0x140b39930` | `GameRanking::UgcMapCommendation::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b39cc0` | `GameRanking::UgcMapCommendation::Search` | - |
| 5 | `0x140b39b10` | `GameRanking::UgcMapCommendation::GetPage` | - |
| 6 | `0x140b39e90` | `GameRanking::UgcMapCommendation::Merge` | - |

## GameRanking::UserPvp

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf168` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::UserPvp` · TD `0x143a6db98` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf168` · subobject +0x0 · 7 slots

COL `0x143260e10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45df0` | `UserPvp::GameRanking::~GameRanking` | - |
| 1 | `0x140b38a70` | `GameRanking::UserPvp::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b38e00` | `GameRanking::UserPvp::Search` | - |
| 5 | `0x140b38c50` | `GameRanking::UserPvp::GetPage` | - |
| 6 | `0x140b38fd0` | `GameRanking::UserPvp::Merge` | - |

## GameRanking::UserTrophy

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf0e8` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::UserTrophy` · TD `0x143a6db38` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf0e8` · subobject +0x0 · 7 slots

COL `0x143260d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45e70` | `UserTrophy::GameRanking::~GameRanking` | - |
| 1 | `0x140b37bb0` | `GameRanking::UserTrophy::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b37f40` | `GameRanking::UserTrophy::Search` | - |
| 5 | `0x140b37d90` | `GameRanking::UserTrophy::GetPage` | - |
| 6 | `0x140b38110` | `GameRanking::UserTrophy::Merge` | - |

## GameRanking::WorldChampion

**class** · size 0x88 (scan) · bases `GameRanking::IResponse`, `CPtred` (RTTI) · namespace `GameRanking` · vftable `0x142ddf428` · source - (RTTI only) · status rtti-only

RTTI `GameRanking::WorldChampion` · TD `0x143a6dde0` · 1 RTTI vftables, 7 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddf428` · subobject +0x0 · 7 slots

COL `0x1432613e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45ef0` | `WorldChampion::GameRanking::~GameRanking` | - |
| 1 | `0x140b3cc90` | `GameRanking::WorldChampion::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b3d020` | `GameRanking::WorldChampion::Search` | - |
| 5 | `0x140b3ce70` | `GameRanking::WorldChampion::GetPage` | - |
| 6 | `0x140b3d1f0` | `GameRanking::WorldChampion::Merge` | - |

## IBindStatusCallback

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `IBindStatusCallback` · TD `0x143a97790` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## iErrorHandler

**class** · size 0x8 (scan) · vftable `0x142f49460` · source - (RTTI only) · status rtti-only

RTTI `iErrorHandler` · TD `0x143a92718` · 1 RTTI vftables, 2 slots · flags: rtti-only, size-scan

### Vftable `0x142f49460` · subobject +0x0 · 2 slots

COL `0x1432ade28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141646210` | `iErrorHandler::~iErrorHandler` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## iOutputStream

**class** · size 0x8 (scan) · vftable `0x142f49448` · source - (RTTI only) · status rtti-only

RTTI `iOutputStream` · TD `0x143a926f0` · 1 RTTI vftables, 2 slots · flags: rtti-only, size-scan

### Vftable `0x142f49448` · subobject +0x0 · 2 slots

COL `0x1432addb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141646250` | `iOutputStream::~iOutputStream` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## ItemInfoSlot::CreateParam

**class** · size 0x58 (scan) · bases `CPtred` (RTTI) · namespace `ItemInfoSlot` · vftable `0x142f0fe98` · source - (RTTI only) · status rtti-only

RTTI `ItemInfoSlot::CreateParam` · TD `0x143a8a600` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f0fe98` · subobject +0x0 · 1 slots

COL `0x143299558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141416ae0` | `CreateParam::ItemInfoSlot::~ItemInfoSlot` | - |

## ItemSlotBag::CreateParam

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · namespace `ItemSlotBag` · vftable `0x142f10ea8` · source - (RTTI only) · status rtti-only

RTTI `ItemSlotBag::CreateParam` · TD `0x143a8a9f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f10ea8` · subobject +0x0 · 1 slots

COL `0x143299dc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141420530` | `CreateParam::ItemSlotBag::~ItemSlotBag` | - |

## ItemSocketSystemPageBase::SaleParam

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `ItemSocketSystemPageBase` · vftable `0x142e84b60` · source - (RTTI only) · status rtti-only

RTTI `ItemSocketSystemPageBase::SaleParam` · TD `0x143a7f230` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e84b60` · subobject +0x0 · 1 slots

COL `0x1432815c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f7b810` | `SaleParam::ItemSocketSystemPageBase::`<br>`~ItemSocketSystemPageBase` | - |

## ITooltip

**class** · size unknown · vftable `0x14310c8f8` · source - (RTTI only) · status rtti-only

RTTI `ITooltip` · TD `0x143a6a8c8` · 1 RTTI vftables, 1 slots · flags: rtti-only

### Vftable `0x14310c8f8` · subobject +0x0 · 1 slots

COL `0x1432ceda0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## IUnknown

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `IUnknown` · TD `0x143a97770` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## LongTermAttendGiftContext::Reward

**class** · size 0x80 (scan) · bases `CPtred` (RTTI) · namespace `LongTermAttendGiftContext` · vftable `0x142d41610` · source - (RTTI only) · status rtti-only

RTTI `LongTermAttendGiftContext::Reward` · TD `0x143a5b4e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d41610` · subobject +0x0 · 1 slots

COL `0x143236e28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb690` | `Reward::LongTermAttendGiftContext::`<br>`~LongTermAttendGiftContext` | - |

## MS2KFMFactory::ResponseData

**class** · size 0x48 (scan) · bases `egmAnimation::KFMFactory::ResponseData`, `efd::IAssetResponseData`, `efd::IBase`, `efd::MemObject` (RTTI) · namespace `MS2KFMFactory` · vftable `0x142e33248` · source - (RTTI only) · status rtti-only

RTTI `MS2KFMFactory::ResponseData` · TD `0x143a77240` · 1 RTTI vftables, 10 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egmAnimation::`<br>`KFMFactory::`<br>`ResponseData` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `efd::`<br>`IAssetResponseData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e33248` · subobject +0x0 · 10 slots

COL `0x143271dc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d94290` | `MS2KFMFactory::ResponseData::DeleteThis` | - |
| 1 | `0x140d943d0` | `MS2KFMFactory::ResponseData::IncRefCount` | - |
| 2 | `0x140d94200` | `MS2KFMFactory::ResponseData::DecRefCount` | - |
| 3 | `0x140d94360` | `MS2KFMFactory::ResponseData::GetRefCount` | - |
| 4 | `0x140d94780` | `MS2KFMFactory::ResponseData::TypeCast` | - |
| 5 | `0x140d94730` | `MS2KFMFactory::ResponseData::TypeCast` | - |
| 6 | `0x140d94300` | `MS2KFMFactory::ResponseData::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x140d94160` | `ResponseData::MS2KFMFactory::`<br>`~MS2KFMFactory` | - |
| 9 | `0x140d900c0` | `MS2KFMFactory::ResponseData::LoadKFMTool` | - |

## MS2Renderer

**class** · size 0x1080 (scan) · bases `NiDX9Renderer`, `NiRenderer`, `NiObject`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142e33a20` · source - (RTTI only) · status rtti-only

RTTI `MS2Renderer` · TD `0x143a77468` · 1 RTTI vftables, 101 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiDX9Renderer` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `NiRenderer` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e33a20` · subobject +0x0 · 101 slots

COL `0x1432723e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d9d5c0` | `MS2Renderer::~MS2Renderer` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140d9d890` | `MS2Renderer::GetRTTI` | - |
| 3 | `0x141d16f20` | `NiObject::CreateClone` | - |
| 4 | `0x141d171c0` | `NiObject::LoadBinary` | - |
| 5 | `0x141d171b0` | `NiObject::LinkObject` | - |
| 6 | `0x141d17310` | `NiObject::RegisterStreamables` | - |
| 7 | `0x141d17320` | `NiObject::SaveBinary` | - |
| 8 | `0x141d17150` | `NiObject::IsEqual` | - |
| 9 | `0x141d27870` | `NiRenderer::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x1427cf830` | `NiDX9Renderer::GetDriverInfo` | - |
| 19 | `0x140d9d7e0` | `MS2Renderer::GetFlags` | - |
| 20 | `0x1427cfc30` | `NiDX9Renderer::GetRendererID` | - |
| 21 | `0x140d9da50` | `MS2Renderer::SetDepthClear` | - |
| 22 | `0x140d9d7a0` | `MS2Renderer::GetDepthClear` | - |
| 23 | `0x140d9d990` | `MS2Renderer::SetBackgroundColor` | - |
| 24 | `0x140d9d8f0` | `MS2Renderer::SetBackgroundColor` | - |
| 25 | `0x140d9d6b0` | `MS2Renderer::GetBackgroundColor` | - |
| 26 | `0x140d9db80` | `MS2Renderer::SetStencilClear` | - |
| 27 | `0x140d9d8a0` | `MS2Renderer::GetStencilClear` | - |
| 28 | `0x1427d66b0` | `NiDX9Renderer::ValidateRenderTargetGroup` | - |
| 29 | `0x1427d2260` | `NiDX9Renderer::IsDepthBufferCompatible` | - |
| 30 | `0x1427cf780` | `NiDX9Renderer::GetDefaultRenderTargetGroup` | - |
| 31 | `0x140d9d780` | `MS2Renderer::GetCurrentRenderTargetGroup` | - |
| 32 | `0x1427cf760` | `NiDX9Renderer::GetDefaultDepthStencilBuffer` | - |
| 33 | `0x1427cf740` | `NiDX9Renderer::GetDefaultBackBuffer` | - |
| 34 | `0x1427ce710` | `NiDX9Renderer::FindClosestPixelFormat` | - |
| 35 | `0x1427ce560` | `NiDX9Renderer::`<br>`FindClosestDepthStencilFormat` | - |
| 36 | `0x141d27100` | `NiRenderer::FindClosestDepthStencilFormat` | - |
| 37 | `0x1427cfaa0` | `NiDX9Renderer::`<br>`GetMaxBuffersPerRenderTargetGroup` | - |
| 38 | `0x1427cfa80` | `NiDX9Renderer::`<br>`GetIndependentBufferBitDepths` | - |
| 39 | `0x1427d6660` | `NiDX9Renderer::`<br>`UseLegacyPipelineAsDefaultMaterial` | - |
| 40 | `0x141d265b0` | `NiRenderer::ApplyDefaultMaterial` | - |
| 41 | `0x1427d2d00` | `NiDX9Renderer::PrecacheTexture` | - |
| 42 | `0x1427d5c50` | `NiDX9Renderer::SetMipmapSkipLevel` | - |
| 43 | `0x1427cfab0` | `NiDX9Renderer::GetMipmapSkipLevel` | - |
| 44 | `0x1427d2b80` | `NiDX9Renderer::PrecacheMesh` | - |
| 45 | `0x1427d2c80` | `NiDX9Renderer::PrecacheShader` | - |
| 46 | `0x1427d2930` | `NiDX9Renderer::PerformPrecache` | - |
| 47 | `0x1427d2ed0` | `NiDX9Renderer::PurgeMaterial` | - |
| 48 | `0x1427d2e60` | `NiDX9Renderer::PurgeEffect` | - |
| 49 | `0x1427d2f50` | `NiDX9Renderer::PurgeTexture` | - |
| 50 | `0x1427d2e00` | `NiDX9Renderer::PurgeAllTextures` | - |
| 51 | `0x1427d6210` | `NiDX9Renderer::TakeScreenShot` | - |
| 52 | `0x1427d53e0` | `NiDX9Renderer::SaveScreenShot` | - |
| 53 | `0x1427ce330` | `NiDX9Renderer::FastCopy` | - |
| 54 | `0x1427cb3a0` | `NiDX9Renderer::Copy` | - |
| 55 | `0x141d26cb0` | `NiRenderer::`<br>`CreateCompatibleDepthStencilBuffer` | - |
| 56 | `0x140d9d830` | `MS2Renderer::GetLeftRightSwap` | - |
| 57 | `0x140d9daf0` | `MS2Renderer::SetLeftRightSwap` | - |
| 58 | `0x140d9d870` | `MS2Renderer::GetMaxFogValue` | - |
| 59 | `0x140d9db20` | `MS2Renderer::SetMaxFogValue` | - |
| 60 | `0x1427d5c20` | `NiDX9Renderer::SetMaxAnisotropy` | - |
| 61 | `0x140d9d7c0` | `MS2Renderer::GetErrorShader` | - |
| 62 | `0x140d9da70` | `MS2Renderer::SetErrorShader` | - |
| 63 | `0x1427d30d0` | `NiDX9Renderer::PushProfileMarker` | - |
| 64 | `0x1427d2b60` | `NiDX9Renderer::PopProfileMarker` | - |
| 65 | `0x1427cc8f0` | `NiDX9Renderer::`<br>`CreateWindowRenderTargetGroup` | - |
| 66 | `0x1427d4740` | `NiDX9Renderer::`<br>`RecreateWindowRenderTargetGroup` | - |
| 67 | `0x1427d4c20` | `NiDX9Renderer::`<br>`ReleaseWindowRenderTargetGroup` | - |
| 68 | `0x1427d0280` | `NiDX9Renderer::GetWindowRenderTargetGroup` | - |
| 69 | `0x140d9d8c0` | `MS2Renderer::PreloadTexture` | - |
| 70 | `0x1427cc5f0` | `NiDX9Renderer::`<br>`CreateSourceTextureRendererData` | - |
| 71 | `0x1427cc490` | `NiDX9Renderer::`<br>`CreateRenderedTextureRendererData` | - |
| 72 | `0x1427cc4f0` | `NiDX9Renderer::`<br>`CreateSourceCubeMapRendererData` | - |
| 73 | `0x1427cc430` | `NiDX9Renderer::`<br>`CreateRenderedCubeMapRendererData` | - |
| 74 | `0x1427cb8e0` | `NiDX9Renderer::`<br>`CreateDynamicTextureRendererData` | - |
| 75 | `0x1427cb9f0` | `NiDX9Renderer::CreatePaletteRendererData` | - |
| 76 | `0x1427cb730` | `NiDX9Renderer::`<br>`CreateDepthStencilRendererData` | - |
| 77 | `0x141d26d20` | `NiRenderer::`<br>`CreateResolvableDepthStencilBuffer` | - |
| 78 | `0x1427d2350` | `NiDX9Renderer::LockDynamicTexture` | - |
| 79 | `0x1427d6500` | `NiDX9Renderer::UnLockDynamicTexture` | - |
| 80 | `0x140d9d4c0` | `MS2Renderer::GetFragmentShader` | - |
| 81 | `0x1427d5960` | `NiDX9Renderer::SetDefaultProgramCache` | - |
| 82 | `0x141d27f60` | `NiRenderer::SetDefaultProgramCache` | - |
| 83 | `0x1427d0050` | `NiDX9Renderer::GetShadowWriteShader` | - |
| 84 | `0x140d9db60` | `MS2Renderer::SetRenderShadowCasterBackfaces` | - |
| 85 | `0x141d27ff0` | `NiRenderer::SetRenderShadowTechnique` | - |
| 86 | `0x140d9d690` | `MS2Renderer::Do_LockRenderer` | - |
| 87 | `0x140d9d6a0` | `MS2Renderer::Do_UnlockRenderer` | - |
| 88 | `0x1427ccd50` | `NiDX9Renderer::Do_BeginFrame` | - |
| 89 | `0x1427cd550` | `NiDX9Renderer::Do_EndFrame` | - |
| 90 | `0x1427cd450` | `NiDX9Renderer::Do_DisplayFrame` | - |
| 91 | `0x1427cd230` | `NiDX9Renderer::Do_ClearBuffer` | - |
| 92 | `0x1427cd920` | `NiDX9Renderer::Do_SetCameraData` | - |
| 93 | `0x1427cdea0` | `NiDX9Renderer::Do_SetScreenSpaceCameraData` | - |
| 94 | `0x1427cd780` | `NiDX9Renderer::Do_GetCameraData` | - |
| 95 | `0x1427ccf90` | `NiDX9Renderer::`<br>`Do_BeginUsingRenderTargetGroup` | - |
| 96 | `0x1427cd5a0` | `NiDX9Renderer::Do_EndUsingRenderTargetGroup` | - |
| 97 | `0x140d9d3e0` | `MS2Renderer::Do_RenderMesh` | - |
| 98 | `0x1427d5200` | `NiDX9Renderer::RemoveRenderedCubeMapData` | - |
| 99 | `0x1427d52c0` | `NiDX9Renderer::RemoveRenderedTextureData` | - |
| 100 | `0x1427d5140` | `NiDX9Renderer::RemoveDynamicTextureData` | - |

## MS2SearchPath

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `MS2SearchPath` · TD `0x143a8d528` · flags: rtti-only, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## NotifyBinding

**class** · size 0x48 (scan) · bases `NotifyHandler`, `Scaleform::GFx::FunctionHandler`, `Scaleform::RefCountBase<class Scaleform::GFx::FunctionHandler, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · vftable `0x14311b378` · source - (RTTI only) · status rtti-only

RTTI `NotifyBinding` · TD `0x143aa0c00` · 1 RTTI vftables, 2 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyHandler` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `Scaleform::GFx::`<br>`FunctionHandler` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`FunctionHandler, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b378` · subobject +0x0 · 2 slots

COL `0x1432d2178` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142301470` | `NotifyBinding::~NotifyBinding` | - |
| 1 | `0x142300a00` | `NotifyHandler::Call` | - |

## NotifyContext

**class** · size 0x10 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x1431095a0` · source - (RTTI only) · status rtti-only

RTTI `NotifyContext` · TD `0x143a9fa60` · 1 RTTI vftables, 2 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431095a0` · subobject +0x0 · 2 slots

COL `0x1432ce1d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4e60` | `Unk_NotifyContext::~Unk_NotifyContext` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

## NotifyContext::BindData

**class** · size 0x78 (scan) · bases `NiRefObject`, `efd::MemObject` (RTTI) · namespace `NotifyContext` · vftable `0x14310c898` · source - (RTTI only) · status rtti-only

RTTI `NotifyContext::BindData` · TD `0x143a6a898` · 1 RTTI vftables, 10 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14310c898` · subobject +0x0 · 10 slots

COL `0x1432ced78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422c9a80` | `BindData::NotifyContext::~NotifyContext` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1422c9f20` | `NotifyContext::BindData::GetClassDesc` | - |
| 3 | `0x1422cc220` | `NotifyContext::BindData::TypeCast` | - |
| 4 | `0x1422cc270` | `NotifyContext::BindData::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |

## NotifyDragSlot

**class** · size 0x48 (scan) · bases `NotifyHandler`, `Scaleform::GFx::FunctionHandler`, `Scaleform::RefCountBase<class Scaleform::GFx::FunctionHandler, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · vftable `0x14311b578` · source - (RTTI only) · status rtti-only

RTTI `NotifyDragSlot` · TD `0x143aa0c28` · 1 RTTI vftables, 2 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyHandler` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `Scaleform::GFx::`<br>`FunctionHandler` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`FunctionHandler, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b578` · subobject +0x0 · 2 slots

COL `0x1432d2220` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142302d90` | `NotifyDragSlot::~NotifyDragSlot` | - |
| 1 | `0x142300a00` | `NotifyHandler::Call` | - |

## NotifyHandler

**class** · size 0x48 (scan) · bases `Scaleform::GFx::FunctionHandler`, `Scaleform::RefCountBase<class Scaleform::GFx::FunctionHandler, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · vftable `0x14311b2b8` · source - (RTTI only) · status rtti-only

RTTI `NotifyHandler` · TD `0x143aa0bd8` · 1 RTTI vftables, 2 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`FunctionHandler` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`FunctionHandler, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b2b8` · subobject +0x0 · 2 slots

COL `0x1432d20d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142300be0` | `NotifyHandler::~NotifyHandler` | - |
| 1 | `0x142300a00` | `NotifyHandler::Call` | - |

## NotifySwfEntity

**class** · size 0x48 (scan) · bases `NotifyHandler`, `Scaleform::GFx::FunctionHandler`, `Scaleform::RefCountBase<class Scaleform::GFx::FunctionHandler, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · vftable `0x14311b628` · source - (RTTI only) · status rtti-only

RTTI `NotifySwfEntity` · TD `0x143aa0c50` · 1 RTTI vftables, 2 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyHandler` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `Scaleform::GFx::`<br>`FunctionHandler` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`FunctionHandler, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b628` · subobject +0x0 · 2 slots

COL `0x1432d22c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423033e0` | `NotifySwfEntity::~NotifySwfEntity` | - |
| 1 | `0x142300a00` | `NotifyHandler::Call` | - |

## PackFileHeader<class CPackFileHeaderVer1>

**class** · size 0x40 (scan) · bases `CPackFileHeaderVerBase`, `CPackFileHeaderVer1` (RTTI) · vftable `0x142d79050` · source - (RTTI only) · status rtti-only

RTTI `PackFileHeader<class CPackFileHeaderVer1>` · TD `0x143a61818` · 2 RTTI vftables, 16 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPackFileHeaderVerBase` | 0 | -1 | 0 | 0 | 64 | - |
| 2 | `CPackFileHeaderVer1` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d79050` · subobject +0x0 · 15 slots

COL `0x1432449c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7420` | `PackFileHeader::~PackFileHeader` | - |
| 1 | `0x1406b7a60` | `PackFileHeader::GetHeaderSize` | - |
| 2 | `0x1406b7970` | `PackFileHeader::GetHeaderData` | - |
| 3 | `0x1406b7b10` | `PackFileHeader::GetIndex` | - |
| 4 | `0x1406b7a00` | `PackFileHeader::GetEncodeFlags` | - |
| 5 | `0x1406b79d0` | `PackFileHeader::GetOffset` | - |
| 6 | `0x1406b78e0` | `PackFileHeader::GetEncodedSize` | - |
| 7 | `0x1406b7880` | `PackFileHeader::GetCompressedSize` | - |
| 8 | `0x1406b7b70` | `PackFileHeader::GetSize` | - |
| 9 | `0x1406b8050` | `PackFileHeader::SetIndex` | - |
| 10 | `0x1406b7fd0` | `PackFileHeader::SetEncodeFlags` | - |
| 11 | `0x1406b7f70` | `PackFileHeader::SetOffset` | - |
| 12 | `0x1406b7d90` | `PackFileHeader::SetEncodedSize` | - |
| 13 | `0x1406b7cd0` | `PackFileHeader::SetCompressedSize` | - |
| 14 | `0x1406b8110` | `PackFileHeader::SetSize` | - |

### Vftable `0x142d790d0` · subobject +0x8 · 1 slots

COL `0x143244a78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b73d4` | `PackFileHeader::~PackFileHeader` | - |

## PackFileHeader<class CPackFileHeaderVer2>

**class** · size 0x38 (scan) · bases `CPackFileHeaderVerBase`, `CPackFileHeaderVer2` (RTTI) · vftable `0x142d79188` · source - (RTTI only) · status rtti-only

RTTI `PackFileHeader<class CPackFileHeaderVer2>` · TD `0x143a61898` · 2 RTTI vftables, 16 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPackFileHeaderVerBase` | 0 | -1 | 0 | 0 | 64 | - |
| 2 | `CPackFileHeaderVer2` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d79188` · subobject +0x0 · 15 slots

COL `0x143244b78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7460` | `PackFileHeader::~PackFileHeader` | - |
| 1 | `0x1406b7a70` | `PackFileHeader::GetHeaderSize` | - |
| 2 | `0x1406b7980` | `PackFileHeader::GetHeaderData` | - |
| 3 | `0x1406b7b20` | `PackFileHeader::GetIndex` | - |
| 4 | `0x1406b7a20` | `PackFileHeader::GetEncodeFlags` | - |
| 5 | `0x1406b79e0` | `PackFileHeader::GetOffset` | - |
| 6 | `0x1406b78f0` | `PackFileHeader::GetEncodedSize` | - |
| 7 | `0x1406b7890` | `PackFileHeader::GetCompressedSize` | - |
| 8 | `0x1406b7b80` | `PackFileHeader::GetSize` | - |
| 9 | `0x1406b8070` | `PackFileHeader::SetIndex` | - |
| 10 | `0x1406b7ff0` | `PackFileHeader::SetEncodeFlags` | - |
| 11 | `0x1406b7f90` | `PackFileHeader::SetOffset` | - |
| 12 | `0x1406b7db0` | `PackFileHeader::SetEncodedSize` | - |
| 13 | `0x1406b7cf0` | `PackFileHeader::SetCompressedSize` | - |
| 14 | `0x1406b8130` | `PackFileHeader::SetSize` | - |

### Vftable `0x142d79208` · subobject +0x8 · 1 slots

COL `0x143244c28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b73e0` | `PackFileHeader::~PackFileHeader` | - |

## PackFileHeader<class CPackFileHeaderVer3>

**class** · size 0x38 (scan) · bases `CPackFileHeaderVerBase`, `CPackFileHeaderVer3` (RTTI) · vftable `0x142d792c0` · source - (RTTI only) · status rtti-only

RTTI `PackFileHeader<class CPackFileHeaderVer3>` · TD `0x143a61918` · 2 RTTI vftables, 18 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPackFileHeaderVerBase` | 0 | -1 | 0 | 0 | 64 | - |
| 2 | `CPackFileHeaderVer3` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d792c0` · subobject +0x0 · 15 slots

COL `0x143244d28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b74a0` | `PackFileHeader::~PackFileHeader` | - |
| 1 | `0x1406b7a80` | `PackFileHeader::GetHeaderSize` | - |
| 2 | `0x1406b7990` | `PackFileHeader::GetHeaderData` | - |
| 3 | `0x1406b7b30` | `PackFileHeader::GetIndex` | - |
| 4 | `0x1406b7a40` | `PackFileHeader::GetEncodeFlags` | - |
| 5 | `0x1406b79f0` | `PackFileHeader::GetOffset` | - |
| 6 | `0x1406b7900` | `PackFileHeader::GetEncodedSize` | - |
| 7 | `0x1406b78a0` | `PackFileHeader::GetCompressedSize` | - |
| 8 | `0x1406b7b90` | `PackFileHeader::GetSize` | - |
| 9 | `0x1406b8090` | `PackFileHeader::SetIndex` | - |
| 10 | `0x1406b8010` | `PackFileHeader::SetEncodeFlags` | - |
| 11 | `0x1406b7fb0` | `PackFileHeader::SetOffset` | - |
| 12 | `0x1406b7dd0` | `PackFileHeader::SetEncodedSize` | - |
| 13 | `0x1406b7d10` | `PackFileHeader::SetCompressedSize` | - |
| 14 | `0x1406b8150` | `PackFileHeader::SetSize` | - |

### Vftable `0x142d79340` · subobject +0x8 · 3 slots

COL `0x143244dd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b73ec` | `PackFileHeader::~PackFileHeader` | - |
| 1 | `0x1406b7ad0` | `CPackFileHeaderVer3::GetExtra` | - |
| 2 | `0x1406b8030` | `CPackFileHeaderVer3::SetExtra` | - |

## PackFileStream<class CPackStreamVer1>

**class** · size 0x58 (scan) · bases `CPackStreamVerBase`, `CPackStreamVer1` (RTTI) · vftable `0x142d78fa8` · source - (RTTI only) · status rtti-only

RTTI `PackFileStream<class CPackStreamVer1>` · TD `0x143a617d8` · 2 RTTI vftables, 19 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPackStreamVerBase` | 0 | -1 | 0 | 0 | 64 | - |
| 2 | `CPackStreamVer1` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d78fa8` · subobject +0x0 · 18 slots

COL `0x1432448f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b74e0` | `PackFileStream::~PackFileStream` | - |
| 1 | `0x1406b7a90` | `PackFileStream::GetHeaderSize` | - |
| 2 | `0x1406b7ae0` | `PackFileStream::GetHeaderData` | - |
| 3 | `0x1406b7820` | `PackFileStream::GetTableCompressedSize` | - |
| 4 | `0x1406b78b0` | `PackFileStream::GetTableEncodedSize` | - |
| 5 | `0x1406b7b40` | `PackFileStream::GetListSize` | - |
| 6 | `0x1406b7850` | `PackFileStream::GetListCompressedSize` | - |
| 7 | `0x1406b7910` | `PackFileStream::GetListEncodedSize` | - |
| 8 | `0x1406b7940` | `PackFileStream::GetFileCount` | - |
| 9 | `0x1406b79a0` | `PackFileStream::GetTableSize` | - |
| 10 | `0x1406b7f10` | `PackFileStream::SetMagic` | - |
| 11 | `0x1406b7c10` | `PackFileStream::SetTableCompressedSize` | - |
| 12 | `0x1406b7d30` | `PackFileStream::SetTableEncodedSize` | - |
| 13 | `0x1406b80b0` | `PackFileStream::SetListSize` | - |
| 14 | `0x1406b7c70` | `PackFileStream::SetListCompressedSize` | - |
| 15 | `0x1406b7df0` | `PackFileStream::SetListEncodedSize` | - |
| 16 | `0x1406b7e50` | `PackFileStream::SetFileCount` | - |
| 17 | `0x1406b7eb0` | `PackFileStream::SetTableSize` | - |

### Vftable `0x142d79040` · subobject +0x10 · 1 slots

COL `0x1432449a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b73f8` | `PackFileStream::~PackFileStream` | - |

## PackFileStream<class CPackStreamVer2>

**class** · size 0x50 (scan) · bases `CPackStreamVerBase`, `CPackStreamVer2` (RTTI) · vftable `0x142d790e0` · source - (RTTI only) · status rtti-only

RTTI `PackFileStream<class CPackStreamVer2>` · TD `0x143a61858` · 2 RTTI vftables, 19 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPackStreamVerBase` | 0 | -1 | 0 | 0 | 64 | - |
| 2 | `CPackStreamVer2` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d790e0` · subobject +0x0 · 18 slots

COL `0x143244aa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7520` | `PackFileStream::~PackFileStream` | - |
| 1 | `0x1406b7aa0` | `PackFileStream::GetHeaderSize` | - |
| 2 | `0x1406b7af0` | `PackFileStream::GetHeaderData` | - |
| 3 | `0x1406b7830` | `PackFileStream::GetTableCompressedSize` | - |
| 4 | `0x1406b78c0` | `PackFileStream::GetTableEncodedSize` | - |
| 5 | `0x1406b7b50` | `PackFileStream::GetListSize` | - |
| 6 | `0x1406b7860` | `PackFileStream::GetListCompressedSize` | - |
| 7 | `0x1406b7920` | `PackFileStream::GetListEncodedSize` | - |
| 8 | `0x1406b7950` | `PackFileStream::GetFileCount` | - |
| 9 | `0x1406b79b0` | `PackFileStream::GetTableSize` | - |
| 10 | `0x1406b7f30` | `PackFileStream::SetMagic` | - |
| 11 | `0x1406b7c30` | `PackFileStream::SetTableCompressedSize` | - |
| 12 | `0x1406b7d50` | `PackFileStream::SetTableEncodedSize` | - |
| 13 | `0x1406b80d0` | `PackFileStream::SetListSize` | - |
| 14 | `0x1406b7c90` | `PackFileStream::SetListCompressedSize` | - |
| 15 | `0x1406b7e10` | `PackFileStream::SetListEncodedSize` | - |
| 16 | `0x1406b7e70` | `PackFileStream::SetFileCount` | - |
| 17 | `0x1406b7ed0` | `PackFileStream::SetTableSize` | - |

### Vftable `0x142d79178` · subobject +0x10 · 1 slots

COL `0x143244b50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7404` | `PackFileStream::~PackFileStream` | - |

## PackFileStream<class CPackStreamVer3>

**class** · size 0x50 (scan) · bases `CPackStreamVerBase`, `CPackStreamVer3` (RTTI) · vftable `0x142d79218` · source - (RTTI only) · status rtti-only

RTTI `PackFileStream<class CPackStreamVer3>` · TD `0x143a618d8` · 2 RTTI vftables, 19 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPackStreamVerBase` | 0 | -1 | 0 | 0 | 64 | - |
| 2 | `CPackStreamVer3` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d79218` · subobject +0x0 · 18 slots

COL `0x143244c50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7560` | `PackFileStream::~PackFileStream` | - |
| 1 | `0x1406b7ab0` | `PackFileStream::GetHeaderSize` | - |
| 2 | `0x1406b7b00` | `PackFileStream::GetHeaderData` | - |
| 3 | `0x1406b7840` | `PackFileStream::GetTableCompressedSize` | - |
| 4 | `0x1406b78d0` | `PackFileStream::GetTableEncodedSize` | - |
| 5 | `0x1406b7b60` | `PackFileStream::GetListSize` | - |
| 6 | `0x1406b7870` | `PackFileStream::GetListCompressedSize` | - |
| 7 | `0x1406b7930` | `PackFileStream::GetListEncodedSize` | - |
| 8 | `0x1406b7960` | `PackFileStream::GetFileCount` | - |
| 9 | `0x1406b79c0` | `PackFileStream::GetTableSize` | - |
| 10 | `0x1406b7f50` | `PackFileStream::SetMagic` | - |
| 11 | `0x1406b7c50` | `PackFileStream::SetTableCompressedSize` | - |
| 12 | `0x1406b7d70` | `PackFileStream::SetTableEncodedSize` | - |
| 13 | `0x1406b80f0` | `PackFileStream::SetListSize` | - |
| 14 | `0x1406b7cb0` | `PackFileStream::SetListCompressedSize` | - |
| 15 | `0x1406b7e30` | `PackFileStream::SetListEncodedSize` | - |
| 16 | `0x1406b7e90` | `PackFileStream::SetFileCount` | - |
| 17 | `0x1406b7ef0` | `PackFileStream::SetTableSize` | - |

### Vftable `0x142d792b0` · subobject +0x10 · 1 slots

COL `0x143244d00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406b7410` | `PackFileStream::~PackFileStream` | - |

## Probability::LogContext::TrialResult

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · namespace `Probability::LogContext` · vftable `0x142d84728` · source - (RTTI only) · status rtti-only

RTTI `Probability::LogContext::TrialResult` · TD `0x143a62710` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d84728` · subobject +0x0 · 1 slots

COL `0x1432474c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407432b0` | `TrialResult::LogContext::Probability::`<br>`~Probability` | - |

## RpsContext::RewardData

**class** · size 0x40 (scan) · bases `CPtred` (RTTI) · namespace `RpsContext` · vftable `0x142d41580` · source - (RTTI only) · status rtti-only

RTTI `RpsContext::RewardData` · TD `0x143a5b458` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d41580` · subobject +0x0 · 1 slots

COL `0x143236ca8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb710` | `RewardData::RpsContext::~RpsContext` | - |

## SeparateNode

**class** · size 0x138 (scan) · bases `NiNode`, `NiAVObject`, `NiObjectNET`, `NiObject`, `NiRefObject`, `efd::MemObject` (RTTI) · vftable `0x142f60d20` · source - (RTTI only) · status rtti-only

RTTI `SeparateNode` · TD `0x143a950d0` · 1 RTTI vftables, 42 slots · flags: rtti-only, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiNode` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `NiAVObject` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiObjectNET` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f60d20` · subobject +0x0 · 42 slots

COL `0x1432b3b30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141751660` | `Unk_SeparateNode::~Unk_SeparateNode` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1417516c0` | `Unk_SeparateNode::GetRTTI` | - |
| 3 | `0x141751290` | `Unk_SeparateNode::CreateClone` | - |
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
| 31 | `0x141d1c3f0` | `NiNode::UpdateEffectsDownward` | - |
| 32 | `0x1417514f0` | `Unk_SeparateNode::UpdateWorldData` | - |
| 33 | `0x141d1ca50` | `NiNode::UpdateWorldBound` | - |
| 34 | `0x141d1b010` | `NiNode::OnVisible` | - |
| 35 | `0x141d1b240` | `NiNode::PurgeRendererData` | - |
| 36 | `0x141d19de0` | `NiNode::AttachChild` | - |
| 37 | `0x141d1a590` | `NiNode::DetachChild` | - |
| 38 | `0x141d1a6b0` | `NiNode::DetachChildAt` | - |
| 39 | `0x141d1bbb0` | `NiNode::SetAt` | - |
| 40 | `0x141d1abb0` | `NiNode::GrowChildArray` | - |
| 41 | `0x141d1ca20` | `NiNode::UpdateUpwardPass` | - |

## ServiceUpdate<class CEffectService>

**class** · size 0x8 (scan) · bases `NiVisualTracker::GraphCallbackObject`, `efd::MemObject` (RTTI) · vftable `0x142f28438` · source - (RTTI only) · status rtti-only

RTTI `ServiceUpdate<class CEffectService>` · TD `0x143a8d878` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiVisualTracker::`<br>`GraphCallbackObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f28438` · subobject +0x0 · 3 slots

COL `0x1432a0cc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14151e270` | `ServiceUpdate::~ServiceUpdate` | - |
| 1 | `0x1414bc680` | `NiVisualTracker::GraphCallbackObject::`<br>`TakeSample` | - |
| 2 | `0x14151e930` | `ServiceUpdate::TakeSample` | - |

## ServiceUpdate<class ecrPhysX::PropService>

**class** · size 0x8 (scan) · bases `NiVisualTracker::GraphCallbackObject`, `efd::MemObject` (RTTI) · vftable `0x142f28478` · source - (RTTI only) · status rtti-only

RTTI `ServiceUpdate<class ecrPhysX::PropService>` · TD `0x143a8d8e8` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiVisualTracker::`<br>`GraphCallbackObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f28478` · subobject +0x0 · 3 slots

COL `0x1432a0dd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14151e330` | `ServiceUpdate::~ServiceUpdate` | - |
| 1 | `0x1414bc680` | `NiVisualTracker::GraphCallbackObject::`<br>`TakeSample` | - |
| 2 | `0x14151e9b0` | `ServiceUpdate::TakeSample` | - |

## ServiceUpdate<class egfPhysX::SceneService>

**class** · size 0x8 (scan) · bases `NiVisualTracker::GraphCallbackObject`, `efd::MemObject` (RTTI) · vftable `0x142f28498` · source - (RTTI only) · status rtti-only

RTTI `ServiceUpdate<class egfPhysX::SceneService>` · TD `0x143a8d928` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiVisualTracker::`<br>`GraphCallbackObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f28498` · subobject +0x0 · 3 slots

COL `0x1432a0e60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14151e390` | `ServiceUpdate::~ServiceUpdate` | - |
| 1 | `0x1414bc680` | `NiVisualTracker::GraphCallbackObject::`<br>`TakeSample` | - |
| 2 | `0x14151e9f0` | `ServiceUpdate::TakeSample` | - |

## ServiceUpdate<class GFxService>

**class** · size 0x8 (scan) · bases `NiVisualTracker::GraphCallbackObject`, `efd::MemObject` (RTTI) · vftable `0x142f28458` · source - (RTTI only) · status rtti-only

RTTI `ServiceUpdate<class GFxService>` · TD `0x143a8d8b0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiVisualTracker::`<br>`GraphCallbackObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f28458` · subobject +0x0 · 3 slots

COL `0x1432a0d50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14151e2d0` | `ServiceUpdate::~ServiceUpdate` | - |
| 1 | `0x1414bc680` | `NiVisualTracker::GraphCallbackObject::`<br>`TakeSample` | - |
| 2 | `0x14151e970` | `ServiceUpdate::TakeSample` | - |

## ServiceUpdate<class WorldService>

**class** · size 0x8 (scan) · bases `NiVisualTracker::GraphCallbackObject`, `efd::MemObject` (RTTI) · vftable `0x142f28418` · source - (RTTI only) · status rtti-only

RTTI `ServiceUpdate<class WorldService>` · TD `0x143a8d840` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiVisualTracker::`<br>`GraphCallbackObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f28418` · subobject +0x0 · 3 slots

COL `0x1432a0c40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14151e3f0` | `ServiceUpdate::~ServiceUpdate` | - |
| 1 | `0x1414bc680` | `NiVisualTracker::GraphCallbackObject::`<br>`TakeSample` | - |
| 2 | `0x14151ea30` | `ServiceUpdate::TakeSample` | - |

## SingletonClass<class GFxManager>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `SingletonClass<class GFxManager>` · TD `0x143a9fb10` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## SingletonClass<class GFxSceneService>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `SingletonClass<class GFxSceneService>` · TD `0x143a9fb90` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## SingletonClass<class GFxService>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `SingletonClass<class GFxService>` · TD `0x143aa04f8` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## SingletonClass<class UIAlignWidgetManager>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `SingletonClass<class UIAlignWidgetManager>` · TD `0x143aa0400` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## SingletonClass<class UISwfEntityManager>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `SingletonClass<class UISwfEntityManager>` · TD `0x143aa0050` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## SingletonClass<class UniqueSwfIDCreator>

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `SingletonClass<class UniqueSwfIDCreator>` · TD `0x143aa0858` · flags: rtti-only, template-instantiation, source-template, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## SnowmanContext::Snowman

**class** · size 0x68 (scan) · bases `CPtred` (RTTI) · namespace `SnowmanContext` · vftable `0x142d41548` · source - (RTTI only) · status rtti-only

RTTI `SnowmanContext::Snowman` · TD `0x143a5b428` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d41548` · subobject +0x0 · 1 slots

COL `0x143236c28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb850` | `Snowman::SnowmanContext::~SnowmanContext` | - |

## StampEventContext::Reward

**class** · size 0x80 (scan) · bases `CPtred` (RTTI) · namespace `StampEventContext` · vftable `0x142d414e8` · source - (RTTI only) · status rtti-only

RTTI `StampEventContext::Reward` · TD `0x143a5b390` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d414e8` · subobject +0x0 · 1 slots

COL `0x143236aa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb6d0` | `Reward::StampEventContext::`<br>`~StampEventContext` | - |

## StampEventContext::Stamp

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `StampEventContext` · vftable `0x142d414d8` · source - (RTTI only) · status rtti-only

RTTI `StampEventContext::Stamp` · TD `0x143a5b360` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d414d8` · subobject +0x0 · 1 slots

COL `0x143236a28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb8d0` | `Stamp::StampEventContext::`<br>`~StampEventContext` | - |

## StringXmlProc<enum IndividualArenaStringId>

**class** · size 0x40 (scan) · bases `StringXmlProcBase`, `CPtred` (RTTI) · vftable `0x142d99ce8` · source - (RTTI only) · status rtti-only

RTTI `StringXmlProc<enum IndividualArenaStringId>` · TD `0x143a65f70` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StringXmlProcBase` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d99ce8` · subobject +0x0 · 1 slots

COL `0x14324d450` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140850230` | `StringXmlProc::~StringXmlProc` | yes |

## StringXmlProc<enum PVPStringId>

**class** · size 0x40 (scan) · bases `StringXmlProcBase`, `CPtred` (RTTI) · vftable `0x142d99cd8` · source - (RTTI only) · status rtti-only

RTTI `StringXmlProc<enum PVPStringId>` · TD `0x143a65f30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StringXmlProcBase` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d99cd8` · subobject +0x0 · 1 slots

COL `0x14324d3c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140850270` | `StringXmlProc::~StringXmlProc` | yes |

## TabContentsPetInfo::EquipSlot

**class** · size 0x98 (scan) · bases `MS2DragSlot`, `DragSlot`, `NotifyContext::BindData`, `NiRefObject`, `efd::MemObject`, `ITooltip` (RTTI) · namespace `TabContentsPetInfo` · vftable `0x142e19920` · source - (RTTI only) · status rtti-only

RTTI `TabContentsPetInfo::EquipSlot` · TD `0x143a73ee0` · 2 RTTI vftables, 27 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e19920` · subobject +0x0 · 26 slots

COL `0x14326bdd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbe9a0` | `EquipSlot::TabContentsPetInfo::`<br>`~TabContentsPetInfo` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140cbeda0` | `TabContentsPetInfo::EquipSlot::`<br>`GetClassDesc` | - |
| 3 | `0x140cbf250` | `TabContentsPetInfo::EquipSlot::TypeCast` | - |
| 4 | `0x140cbf2a0` | `TabContentsPetInfo::EquipSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140cbc960` | `TabContentsPetInfo::EquipSlot::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x140cbc520` | `TabContentsPetInfo::EquipSlot::vfunc_13` | - |
| 14 | `0x140cbc5f0` | `TabContentsPetInfo::EquipSlot::vfunc_14` | - |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x140cbc6c0` | `TabContentsPetInfo::EquipSlot::vfunc_18` | - |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140cbcab0` | `TabContentsPetInfo::EquipSlot::vfunc_25` | - |

### Vftable `0x142e199f8` · subobject +0x78 · 1 slots

COL `0x14326be78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbc7d0` | `TabContentsPetInfo::EquipSlot::vfunc_0` | - |

## TabContentsPetInfo::EquipSlotBag

**class** · size 0x90 (scan) · bases `DragSlotBag`, `NotifyContext::BindData`, `NiRefObject`, `efd::MemObject` (RTTI) · namespace `TabContentsPetInfo` · vftable `0x142e19a08` · source - (RTTI only) · status rtti-only

RTTI `TabContentsPetInfo::EquipSlotBag` · TD `0x143a73f18` · 1 RTTI vftables, 17 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e19a08` · subobject +0x0 · 17 slots

COL `0x14326bea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbea00` | `EquipSlotBag::TabContentsPetInfo::`<br>`~TabContentsPetInfo` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140cbedb0` | `TabContentsPetInfo::EquipSlotBag::`<br>`GetClassDesc` | - |
| 3 | `0x140cbf2f0` | `TabContentsPetInfo::EquipSlotBag::`<br>`TypeCast` | - |
| 4 | `0x140cbf340` | `TabContentsPetInfo::EquipSlotBag::`<br>`TypeCast` | - |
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
| 15 | `0x140cbcd20` | `TabContentsPetInfo::EquipSlotBag::`<br>`vfunc_15` | - |
| 16 | `0x140cbcde0` | `TabContentsPetInfo::EquipSlotBag::`<br>`vfunc_16` | - |

## TCircleList<class efd::SmartPointer<class NiAVObject>>

**class** · size 0x38 (scan) · vftable `0x142f2e270` · source - (RTTI only) · status rtti-only

RTTI `TCircleList<class efd::SmartPointer<class NiAVObject>>` · TD `0x143a8de90` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f2e270` · subobject +0x0 · 2 slots

COL `0x1432a1bb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14155c720` | `TCircleList::~TCircleList` | - |
| 1 | `0x14155cd00` | `TCircleList::vfunc_1` | - |

## TExpInterpolator<class CameraData>

**class** · size 0x78 (scan) · bases `TInterpolator<class CameraData>` (RTTI) · vftable `0x142ec38e8` · source - (RTTI only) · status rtti-only

RTTI `TExpInterpolator<class CameraData>` · TD `0x143a84600` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TInterpolator<class`<br>`CameraData>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ec38e8` · subobject +0x0 · 4 slots

COL `0x14328c898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121ff90` | `TExpInterpolator::~TExpInterpolator` | yes |
| 1 | `0x1412201b0` | `TExpInterpolator::vfunc_1` | yes |
| 2 | `0x141220290` | `TExpInterpolator::vfunc_2` | yes |
| 3 | `0x141220150` | `TInterpolator::vfunc_3` | yes |

## TimeRunEventContext::QuestContext

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · namespace `TimeRunEventContext` · vftable `0x142d41518` · source - (RTTI only) · status rtti-only

RTTI `TimeRunEventContext::QuestContext` · TD `0x143a5b3c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d41518` · subobject +0x0 · 1 slots

COL `0x143236b28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403eb610` | `QuestContext::TimeRunEventContext::`<br>`~TimeRunEventContext` | - |

## TInterpolator<class CameraData>

**class** · size 0x70 (scan) · vftable `0x142ec3870` · source - (RTTI only) · status rtti-only

RTTI `TInterpolator<class CameraData>` · TD `0x143a84550` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ec3870` · subobject +0x0 · 4 slots

COL `0x14328c720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121ffd0` | `TInterpolator::~TInterpolator` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x141220150` | `TInterpolator::vfunc_3` | yes |

## TInterpolator<float>

**class** · size 0x28 (scan) · vftable `0x142db42f8` · source - (RTTI only) · status rtti-only

RTTI `TInterpolator<float>` · TD `0x143a68fd0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142db42f8` · subobject +0x0 · 4 slots

COL `0x143255580` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098d280` | `TInterpolator::~TInterpolator` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14098d9d0` | `TInterpolator::Finish` | - |

## TLinearInterpolator<class CameraData>

**class** · size 0x78 (scan) · bases `TInterpolator<class CameraData>` (RTTI) · vftable `0x142ec3898` · source - (RTTI only) · status rtti-only

RTTI `TLinearInterpolator<class CameraData>` · TD `0x143a84588` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TInterpolator<class`<br>`CameraData>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ec3898` · subobject +0x0 · 4 slots

COL `0x14328c798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141220010` | `TLinearInterpolator::~TLinearInterpolator` | yes |
| 1 | `0x1412201d0` | `TLinearInterpolator::vfunc_1` | yes |
| 2 | `0x141220440` | `TLinearInterpolator::vfunc_2` | yes |
| 3 | `0x141220150` | `TInterpolator::vfunc_3` | yes |

## TLinearInterpolator<float>

**class** · size 0x30 (scan) · bases `TInterpolator<float>` (RTTI) · vftable `0x142db4320` · source - (RTTI only) · status rtti-only

RTTI `TLinearInterpolator<float>` · TD `0x143a68fa0` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TInterpolator<`<br>`float>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db4320` · subobject +0x0 · 4 slots

COL `0x143255420` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14098d2c0` | `TLinearInterpolator::~TLinearInterpolator` | yes |
| 1 | `0x14098dee0` | `TLinearInterpolator::Reset` | - |
| 2 | `0x14098ea40` | `TLinearInterpolator::Get` | - |
| 3 | `0x14098d9d0` | `TInterpolator::Finish` | - |

## TLogInterpolator<class CameraData>

**class** · size 0x78 (scan) · bases `TInterpolator<class CameraData>` (RTTI) · vftable `0x142ec38c0` · source - (RTTI only) · status rtti-only

RTTI `TLogInterpolator<class CameraData>` · TD `0x143a845c8` · 1 RTTI vftables, 4 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TInterpolator<class`<br>`CameraData>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ec38c0` · subobject +0x0 · 4 slots

COL `0x14328c818` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141220050` | `TLogInterpolator::~TLogInterpolator` | yes |
| 1 | `0x1412201f0` | `TLogInterpolator::vfunc_1` | yes |
| 2 | `0x1412205d0` | `TLogInterpolator::vfunc_2` | yes |
| 3 | `0x141220150` | `TInterpolator::vfunc_3` | yes |

## TPtredDummy<class ATL::CAtlArray<__int64, class ATL::CElementTraits<__int64>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d7e788` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<__int64, class ATL::CElementTraits<__int64>>>` · TD `0x143a61e20` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d7e788` · subobject +0x0 · 1 slots

COL `0x143245a60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f0c80` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CElementTraits<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142f69240` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CElementTraits<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>` · TD `0x143a95870` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f69240` · subobject +0x0 · 1 slots

COL `0x1432b5298` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417a34e0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>, class ATL::CElementTraits<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d12a18` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>, class ATL::CElementTraits<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>>>>` · TD `0x143a55250` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d12a18` · subobject +0x0 · 1 slots

COL `0x143228d48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14025d370` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class ASItemSlot>, class ATL::CElementTraits<class TPtr<class ASItemSlot>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142dee6b0` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class ASItemSlot>, class ATL::CElementTraits<class TPtr<class ASItemSlot>>>>` · TD `0x143a6f0b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dee6b0` · subobject +0x0 · 1 slots

COL `0x143263ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140bb6350` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class CAutoActionPricePackage>, class ATL::CElementTraits<class TPtr<class CAutoActionPricePackage>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d95220` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class CAutoActionPricePackage>, class ATL::CElementTraits<class TPtr<class CAutoActionPricePackage>>>>` · TD `0x143a65860` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d95220` · subobject +0x0 · 1 slots

COL `0x14324c5d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140812710` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class CFieldBannerData>, class ATL::CElementTraits<class TPtr<class CFieldBannerData>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142ced0f0` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class CFieldBannerData>, class ATL::CElementTraits<class TPtr<class CFieldBannerData>>>>` · TD `0x143a54170` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ced0f0` · subobject +0x0 · 1 slots

COL `0x143226418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b8140` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class CItemData>, class ATL::CElementTraits<class TPtr<class CItemData>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d7e768` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class CItemData>, class ATL::CElementTraits<class TPtr<class CItemData>>>>` · TD `0x143a61e80` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d7e768` · subobject +0x0 · 1 slots

COL `0x143245ae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f0c00` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class CItemLoadInfo>, class ATL::CElementTraits<class TPtr<class CItemLoadInfo>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142e2aba0` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class CItemLoadInfo>, class ATL::CElementTraits<class TPtr<class CItemLoadInfo>>>>` · TD `0x143a75ae0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e2aba0` · subobject +0x0 · 1 slots

COL `0x14326f318` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d38530` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class CMagicData>, class ATL::CElementTraits<class TPtr<class CMagicData>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142f16df8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class CMagicData>, class ATL::CElementTraits<class TPtr<class CMagicData>>>>` · TD `0x143a8b200` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f16df8` · subobject +0x0 · 1 slots

COL `0x14329b228` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414693b0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class CMeratMarketProduct>, class ATL::CElementTraits<class TPtr<class CMeratMarketProduct>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142e2f808` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class CMeratMarketProduct>, class ATL::CElementTraits<class TPtr<class CMeratMarketProduct>>>>` · TD `0x143a76400` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e2f808` · subobject +0x0 · 1 slots

COL `0x1432703c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d65e80` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class CNpcShopMeratItemSvr>, class ATL::CElementTraits<class TPtr<class CNpcShopMeratItemSvr>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d7e778` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class CNpcShopMeratItemSvr>, class ATL::CElementTraits<class TPtr<class CNpcShopMeratItemSvr>>>>` · TD `0x143a61d80` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d7e778` · subobject +0x0 · 1 slots

COL `0x1432459e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406f0c40` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class CTalkScript>, class ATL::CElementTraits<class TPtr<class CTalkScript>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d9aa68` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class CTalkScript>, class ATL::CElementTraits<class TPtr<class CTalkScript>>>>` · TD `0x143a66190` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d9aa68` · subobject +0x0 · 1 slots

COL `0x14324da00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14085a700` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class ItemColorEx>, class ATL::CElementTraits<class TPtr<class ItemColorEx>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d5f538` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class ItemColorEx>, class ATL::CElementTraits<class TPtr<class ItemColorEx>>>>` · TD `0x143a5d3f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d5f538` · subobject +0x0 · 1 slots

COL `0x14323bc98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056ed00` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<class UISkillBookTreeDialog::AutoDistribute>, class ATL::CElementTraits<class TPtr<class UISkillBookTreeDialog::AutoDistribute>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142e66dc0` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<class UISkillBookTreeDialog::AutoDistribute>, class ATL::CElementTraits<class TPtr<class UISkillBookTreeDialog::AutoDistribute>>>>` · TD `0x143a7c780` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e66dc0` · subobject +0x0 · 1 slots

COL `0x14327cec0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ed3e70` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<struct CBlackMarketTable::StatInfo>, class ATL::CElementTraits<class TPtr<struct CBlackMarketTable::StatInfo>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142cedf20` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<struct CBlackMarketTable::StatInfo>, class ATL::CElementTraits<class TPtr<struct CBlackMarketTable::StatInfo>>>>` · TD `0x143a54580` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142cedf20` · subobject +0x0 · 1 slots

COL `0x143226ae8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5ce0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<struct CGameRankingData>, class ATL::CElementTraits<class TPtr<struct CGameRankingData>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142e6d4e8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<struct CGameRankingData>, class ATL::CElementTraits<class TPtr<struct CGameRankingData>>>>` · TD `0x143a7ce80` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e6d4e8` · subobject +0x0 · 1 slots

COL `0x14327df00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140efd200` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<struct DefaultItemData>, class ATL::CElementTraits<class TPtr<struct DefaultItemData>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d5fd18` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<struct DefaultItemData>, class ATL::CElementTraits<class TPtr<struct DefaultItemData>>>>` · TD `0x143a5da30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d5fd18` · subobject +0x0 · 1 slots

COL `0x14323c2c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140587670` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<struct GameRankingTabData>, class ATL::CElementTraits<class TPtr<struct GameRankingTabData>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142e49a78` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<struct GameRankingTabData>, class ATL::CElementTraits<class TPtr<struct GameRankingTabData>>>>` · TD `0x143a79e00` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e49a78` · subobject +0x0 · 1 slots

COL `0x143277830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e36fa0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<struct RecipeLevel>, class ATL::CElementTraits<class TPtr<struct RecipeLevel>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d75e78` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<struct RecipeLevel>, class ATL::CElementTraits<class TPtr<struct RecipeLevel>>>>` · TD `0x143a610c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d75e78` · subobject +0x0 · 1 slots

COL `0x1432436c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689e60` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<struct UGCCubeCategoryTable::MenuInfo>, class ATL::CElementTraits<class TPtr<struct UGCCubeCategoryTable::MenuInfo>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d9e6c8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<struct UGCCubeCategoryTable::MenuInfo>, class ATL::CElementTraits<class TPtr<struct UGCCubeCategoryTable::MenuInfo>>>>` · TD `0x143a66850` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d9e6c8` · subobject +0x0 · 1 slots

COL `0x14324eb98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408891a0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<struct UGCCubeCategoryTable::SortInfo>, class ATL::CElementTraits<class TPtr<struct UGCCubeCategoryTable::SortInfo>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d9e6b8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<struct UGCCubeCategoryTable::SortInfo>, class ATL::CElementTraits<class TPtr<struct UGCCubeCategoryTable::SortInfo>>>>` · TD `0x143a66900` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d9e6b8` · subobject +0x0 · 1 slots

COL `0x14324ec18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408891e0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<class TPtr<struct UGCCubeCategoryTable::TabInfo>, class ATL::CElementTraits<class TPtr<struct UGCCubeCategoryTable::TabInfo>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d9e6d8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<class TPtr<struct UGCCubeCategoryTable::TabInfo>, class ATL::CElementTraits<class TPtr<struct UGCCubeCategoryTable::TabInfo>>>>` · TD `0x143a669b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d9e6d8` · subobject +0x0 · 1 slots

COL `0x14324ec98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140889220` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<double, class ATL::CElementTraits<double>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d75ea8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<double, class ATL::CElementTraits<double>>>` · TD `0x143a60ff0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d75ea8` · subobject +0x0 · 1 slots

COL `0x143243540` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689e20` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<int, class ATL::CElementTraits<int>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d44270` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<int, class ATL::CElementTraits<int>>>` · TD `0x143a5b960` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d44270` · subobject +0x0 · 1 slots

COL `0x1432379d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411940` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<struct ItemEntity, class ATL::CElementTraits<struct ItemEntity>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d44260` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<struct ItemEntity, class ATL::CElementTraits<struct ItemEntity>>>` · TD `0x143a5b9c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d44260` · subobject +0x0 · 1 slots

COL `0x143237a50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140411980` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<struct std::pair<int, int>, class ATL::CElementTraits<struct std::pair<int, int>>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142d71788` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<struct std::pair<int, int>, class ATL::CElementTraits<struct std::pair<int, int>>>>` · TD `0x143a60950` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d71788` · subobject +0x0 · 1 slots

COL `0x1432422f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14066da20` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlArray<unsigned int, class ATL::CElementTraits<unsigned int>>>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142cedf10` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlArray<unsigned int, class ATL::CElementTraits<unsigned int>>>` · TD `0x143a54620` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142cedf10` · subobject +0x0 · 1 slots

COL `0x143226b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5ca0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CElementTraits<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d691e8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CElementTraits<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>` · TD `0x143a5f070` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d691e8` · subobject +0x0 · 1 slots

COL `0x14323f8c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607c70` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<class efd::SmartPointer<class egf::Entity>, class ATL::CElementTraits<class efd::SmartPointer<class egf::Entity>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142fff040` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<class efd::SmartPointer<class egf::Entity>, class ATL::CElementTraits<class efd::SmartPointer<class egf::Entity>>>>` · TD `0x143a9f480` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fff040` · subobject +0x0 · 1 slots

COL `0x1432cd5e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bf9e50` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<class TPtr<class CKeySettingParam>, class ATL::CElementTraits<class TPtr<class CKeySettingParam>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142f12e20` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<class TPtr<class CKeySettingParam>, class ATL::CElementTraits<class TPtr<class CKeySettingParam>>>>` · TD `0x143a8ac80` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f12e20` · subobject +0x0 · 1 slots

COL `0x14329a2d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141436080` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<class TPtr<class CUserLimitHistory>, class ATL::CElementTraits<class TPtr<class CUserLimitHistory>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d15c08` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<class TPtr<class CUserLimitHistory>, class ATL::CElementTraits<class TPtr<class CUserLimitHistory>>>>` · TD `0x143a55840` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d15c08` · subobject +0x0 · 1 slots

COL `0x143229c48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027f970` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<class TPtr<struct CBlackMarketTable::TabInfo>, class ATL::CElementTraits<class TPtr<struct CBlackMarketTable::TabInfo>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142cedf30` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<class TPtr<struct CBlackMarketTable::TabInfo>, class ATL::CElementTraits<class TPtr<struct CBlackMarketTable::TabInfo>>>>` · TD `0x143a544e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142cedf30` · subobject +0x0 · 1 slots

COL `0x143226a68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5d20` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<class TPtr<struct CCompactControlSkill>, class ATL::CElementTraits<class TPtr<struct CCompactControlSkill>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142e38f08` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<class TPtr<struct CCompactControlSkill>, class ATL::CElementTraits<class TPtr<struct CCompactControlSkill>>>>` · TD `0x143a78070` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e38f08` · subobject +0x0 · 1 slots

COL `0x143274530` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dcb9f0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<class TPtr<struct CShopCategoryTable::TabInfo>, class ATL::CElementTraits<class TPtr<struct CShopCategoryTable::TabInfo>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d8e780` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<class TPtr<struct CShopCategoryTable::TabInfo>, class ATL::CElementTraits<class TPtr<struct CShopCategoryTable::TabInfo>>>>` · TD `0x143a64220` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8e780` · subobject +0x0 · 1 slots

COL `0x14324add0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407cc450` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<enum eSpecialAbility, class ATL::CElementTraits<enum eSpecialAbility>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d96808` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<enum eSpecialAbility, class ATL::CElementTraits<enum eSpecialAbility>>>` · TD `0x143a65a10` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d96808` · subobject +0x0 · 1 slots

COL `0x14324c8d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140822310` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<struct `anonymous namespace'::_NpcInfo, class ATL::CElementTraits<struct `anonymous namespace'::_NpcInfo>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142f82290` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<struct `anonymous namespace'::_NpcInfo, class ATL::CElementTraits<struct `anonymous namespace'::_NpcInfo>>>` · TD `0x143a96ee0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f82290` · subobject +0x0 · 1 slots

COL `0x1432b9b40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141830950` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<struct `anonymous namespace'::PortalInfo, class ATL::CElementTraits<struct `anonymous namespace'::PortalInfo>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142f82280` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<struct `anonymous namespace'::PortalInfo, class ATL::CElementTraits<struct `anonymous namespace'::PortalInfo>>>` · TD `0x143a96f60` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f82280` · subobject +0x0 · 1 slots

COL `0x1432b9bc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141830910` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<unsigned __int64, class ATL::CElementTraits<unsigned __int64>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d8d440` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<unsigned __int64, class ATL::CElementTraits<unsigned __int64>>>` · TD `0x143a63de0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8d440` · subobject +0x0 · 1 slots

COL `0x14324a660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407b6e50` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlList<unsigned int, class ATL::CElementTraits<unsigned int>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d49320` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlList<unsigned int, class ATL::CElementTraits<unsigned int>>>` · TD `0x143a5c090` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d49320` · subobject +0x0 · 1 slots

COL `0x143238b70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14044a600` | `FUN_14044a600` | - |

## TPtredDummy<class ATL::CAtlMap<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CStringElementTraitsI<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CDefaultCharTraits<char>>, class ATL::CElementTraits<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · vftable `0x142d19338` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlMap<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CStringElementTraitsI<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>, class ATL::CDefaultCharTraits<char>>, class ATL::CElementTraits<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>` · TD `0x143a55a00` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d19338` · subobject +0x0 · 1 slots

COL `0x143229f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402a5cc0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlMap<int, bool, class ATL::CElementTraits<int>, class ATL::CElementTraits<bool>>>

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · vftable `0x142fd8658` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlMap<int, bool, class ATL::CElementTraits<int>, class ATL::CElementTraits<bool>>>` · TD `0x143a9c0d0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fd8658` · subobject +0x0 · 1 slots

COL `0x1432c69c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aa3ea0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlMap<int, class TPtr<class ATL::CAtlArray<int, class ATL::CElementTraits<int>>>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class ATL::CAtlArray<int, class ATL::CElementTraits<int>>>>>>

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · vftable `0x142fd8648` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlMap<int, class TPtr<class ATL::CAtlArray<int, class ATL::CElementTraits<int>>>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class ATL::CAtlArray<int, class ATL::CElementTraits<int>>>>>>` · TD `0x143a9bff0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142fd8648` · subobject +0x0 · 1 slots

COL `0x1432c6948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141aa3e60` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlMap<int, class TPtr<class CQuestNavigationMap::TraceTarget>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CQuestNavigationMap::TraceTarget>>>>

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · vftable `0x142e14e98` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlMap<int, class TPtr<class CQuestNavigationMap::TraceTarget>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CQuestNavigationMap::TraceTarget>>>>` · TD `0x143a73680` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e14e98` · subobject +0x0 · 1 slots

COL `0x14326ace0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c948e0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlMap<int, class TPtr<class CTalkScript>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CTalkScript>>>>

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · vftable `0x142d9aa58` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlMap<int, class TPtr<class CTalkScript>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CTalkScript>>>>` · TD `0x143a66210` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d9aa58` · subobject +0x0 · 1 slots

COL `0x14324da80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14085a740` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlMap<int, class TPtr<class ItemColorEx>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class ItemColorEx>>>>

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · vftable `0x142d5f528` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlMap<int, class TPtr<class ItemColorEx>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class ItemColorEx>>>>` · TD `0x143a5d470` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d5f528` · subobject +0x0 · 1 slots

COL `0x14323bd18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056ed40` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlMap<unsigned int, class TPtr<struct QuestMask>, class ATL::CElementTraits<unsigned int>, class ATL::CElementTraits<class TPtr<struct QuestMask>>>>

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · vftable `0x142d87ae8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlMap<unsigned int, class TPtr<struct QuestMask>, class ATL::CElementTraits<unsigned int>, class ATL::CElementTraits<class TPtr<struct QuestMask>>>>` · TD `0x143a62960` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d87ae8` · subobject +0x0 · 1 slots

COL `0x143247b08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140765d10` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CAtlMap<unsigned short, unsigned int, class ATL::CElementTraits<unsigned short>, class ATL::CElementTraits<unsigned int>>>

**class** · size 0x60 (scan) · bases `CPtred` (RTTI) · vftable `0x142d644f8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CAtlMap<unsigned short, unsigned int, class ATL::CElementTraits<unsigned short>, class ATL::CElementTraits<unsigned int>>>` · TD `0x143a5e7a0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d644f8` · subobject +0x0 · 1 slots

COL `0x14323e7c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b7190` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<int, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d8bc38` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<int, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>>>>` · TD `0x143a636c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8bc38` · subobject +0x0 · 1 slots

COL `0x143249f68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140797db0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<int, class TPtr<class AScript>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class AScript>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142ea2488` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<int, class TPtr<class AScript>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class AScript>>>>` · TD `0x143a81b10` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ea2488` · subobject +0x0 · 1 slots

COL `0x143285f30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14103c220` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<int, class TPtr<class CAddressData>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CAddressData>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142db1d60` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<int, class TPtr<class CAddressData>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CAddressData>>>>` · TD `0x143a68920` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db1d60` · subobject +0x0 · 1 slots

COL `0x1432540b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14097a230` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<int, class TPtr<class CFieldSpawnTag>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CFieldSpawnTag>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d2ef98` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<int, class TPtr<class CFieldSpawnTag>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CFieldSpawnTag>>>>` · TD `0x143a578f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d2ef98` · subobject +0x0 · 1 slots

COL `0x14322e420` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140377990` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<int, class TPtr<class CSeasonData>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CSeasonData>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d8bc28` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<int, class TPtr<class CSeasonData>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CSeasonData>>>>` · TD `0x143a637b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8bc28` · subobject +0x0 · 1 slots

COL `0x143249fe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140797df0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<int, class TPtr<class CSeasonReward>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CSeasonReward>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d8bc18` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<int, class TPtr<class CSeasonReward>, class ATL::CElementTraits<int>, class ATL::CElementTraits<class TPtr<class CSeasonReward>>>>` · TD `0x143a63850` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8bc18` · subobject +0x0 · 1 slots

COL `0x14324a068` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140797e30` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<int, int, class ATL::CElementTraits<int>, class ATL::CElementTraits<int>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d4dee8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<int, int, class ATL::CElementTraits<int>, class ATL::CElementTraits<int>>>` · TD `0x143a5c330` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d4dee8` · subobject +0x0 · 1 slots

COL `0x143239060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14049f030` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<unsigned __int64, class TPtr<class CClubCli>, class ATL::CElementTraits<unsigned __int64>, class ATL::CElementTraits<class TPtr<class CClubCli>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142ddad60` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<unsigned __int64, class TPtr<class CClubCli>, class ATL::CElementTraits<unsigned __int64>, class ATL::CElementTraits<class TPtr<class CClubCli>>>>` · TD `0x143a6ceb0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddad60` · subobject +0x0 · 1 slots

COL `0x14325ec50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b19f10` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<unsigned __int64, class TPtr<class CMagicModel>, class ATL::CElementTraits<unsigned __int64>, class ATL::CElementTraits<class TPtr<class CMagicModel>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142f171d0` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<unsigned __int64, class TPtr<class CMagicModel>, class ATL::CElementTraits<unsigned __int64>, class ATL::CElementTraits<class TPtr<class CMagicModel>>>>` · TD `0x143a8b2e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f171d0` · subobject +0x0 · 1 slots

COL `0x14329b408` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14146dc20` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<unsigned __int64, struct ReserveBannerInfo, class ATL::CElementTraits<unsigned __int64>, class ATL::CElementTraits<struct ReserveBannerInfo>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142f8ddc8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<unsigned __int64, struct ReserveBannerInfo, class ATL::CElementTraits<unsigned __int64>, class ATL::CElementTraits<struct ReserveBannerInfo>>>` · TD `0x143a97e80` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f8ddc8` · subobject +0x0 · 1 slots

COL `0x1432bc4d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141894550` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMap<unsigned int, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>, class ATL::CElementTraits<unsigned int>, class ATL::CElementTraits<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142ced960` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMap<unsigned int, class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>, class ATL::CElementTraits<unsigned int>, class ATL::CElementTraits<class ATL::CStringT<wchar_t, class StrTraitMFC_DLL<wchar_t, class ATL::ChTraitsCRT<wchar_t>>>>>>` · TD `0x143a542f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ced960` · subobject +0x0 · 1 slots

COL `0x143226698` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c01f0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMultiMap<enum CubeFilterType, class TPtr<class SaleCube>, class ATL::CElementTraits<enum CubeFilterType>, class ATL::CElementTraits<class TPtr<class SaleCube>>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d4ded8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMultiMap<enum CubeFilterType, class TPtr<class SaleCube>, class ATL::CElementTraits<enum CubeFilterType>, class ATL::CElementTraits<class TPtr<class SaleCube>>>>` · TD `0x143a5c270` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d4ded8` · subobject +0x0 · 1 slots

COL `0x143238fe0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14049f070` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class ATL::CRBMultiMap<enum eJobCode, unsigned int, class ATL::CElementTraits<enum eJobCode>, class ATL::CElementTraits<unsigned int>>>

**class** · size 0x48 (scan) · bases `CPtred` (RTTI) · vftable `0x142d94bf0` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class ATL::CRBMultiMap<enum eJobCode, unsigned int, class ATL::CElementTraits<enum eJobCode>, class ATL::CElementTraits<unsigned int>>>` · TD `0x143a656b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d94bf0` · subobject +0x0 · 1 slots

COL `0x14324c208` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14080d020` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class CInPacket>

**class** · size 0x68 (scan) · bases `CPtred` (RTTI) · vftable `0x142ecd300` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class CInPacket>` · TD `0x143a851b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ecd300` · subobject +0x0 · 1 slots

COL `0x14328e138` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412691f0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class COutPacket>

**class** · size 0x50 (scan) · bases `CPtred` (RTTI) · vftable `0x142cf2970` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class COutPacket>` · TD `0x143a54e28` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142cf2970` · subobject +0x0 · 1 slots

COL `0x1432280e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14020a7f0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class CWinHttpClient>

**class** · size 0x228 (scan) · bases `CPtred` (RTTI) · vftable `0x142d55260` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class CWinHttpClient>` · TD `0x143a5cb38` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d55260` · subobject +0x0 · 1 slots

COL `0x14323a7a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140518120` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class std::list<class TPtr<class CMeratMarketProduct>, class std::allocator<class TPtr<class CMeratMarketProduct>>>>

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · vftable `0x142e2f7f8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class std::list<class TPtr<class CMeratMarketProduct>, class std::allocator<class TPtr<class CMeratMarketProduct>>>>` · TD `0x143a76370` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142e2f7f8` · subobject +0x0 · 1 slots

COL `0x143270348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d65ec0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class std::map<struct std::pair<unsigned int, enum eSetItemLayer::T>, class TPtr<class ATL::CAtlList<unsigned __int64, class ATL::CElementTraits<unsigned __int64>>>, struct std::less<struct std::pair<unsigned int, enum eSetItemLayer::T>>, class std::allocator<struct std::pair<struct std::pair<unsigned int, enum eSetItemLayer::T> const, class TPtr<class ATL::CAtlList<unsigned __int64, class ATL::CElementTraits<unsigned __int64>>>>>>>

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · vftable `0x142d8d430` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class std::map<struct std::pair<unsigned int, enum eSetItemLayer::T>, class TPtr<class ATL::CAtlList<unsigned __int64, class ATL::CElementTraits<unsigned __int64>>>, struct std::less<struct std::pair<unsigned int, enum eSetItemLayer::T>>, class std::allocator<struct std::pair<struct std::pair<unsigned int, enum eSetItemLayer::T> const, class TPtr<class ATL::CAtlList<unsigned __int64, class ATL::CElementTraits<unsigned __int64>>>>>>>` · TD `0x143a63ad0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8d430` · subobject +0x0 · 1 slots

COL `0x14324a4e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407b6ed0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class std::map<struct std::pair<unsigned int, enum eSetItemLayer::T>, class TPtr<class CSetItemProxy>, struct std::less<struct std::pair<unsigned int, enum eSetItemLayer::T>>, class std::allocator<struct std::pair<struct std::pair<unsigned int, enum eSetItemLayer::T> const, class TPtr<class CSetItemProxy>>>>>

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · vftable `0x142d8d410` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class std::map<struct std::pair<unsigned int, enum eSetItemLayer::T>, class TPtr<class CSetItemProxy>, struct std::less<struct std::pair<unsigned int, enum eSetItemLayer::T>>, class std::allocator<struct std::pair<struct std::pair<unsigned int, enum eSetItemLayer::T> const, class TPtr<class CSetItemProxy>>>>>` · TD `0x143a63ce0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8d410` · subobject +0x0 · 1 slots

COL `0x14324a5e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407b6f10` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class std::map<struct std::pair<unsigned int, enum eSetItemLayer::T>, int, struct std::less<struct std::pair<unsigned int, enum eSetItemLayer::T>>, class std::allocator<struct std::pair<struct std::pair<unsigned int, enum eSetItemLayer::T> const, int>>>>

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · vftable `0x142d8d420` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class std::map<struct std::pair<unsigned int, enum eSetItemLayer::T>, int, struct std::less<struct std::pair<unsigned int, enum eSetItemLayer::T>>, class std::allocator<struct std::pair<struct std::pair<unsigned int, enum eSetItemLayer::T> const, int>>>>` · TD `0x143a63c10` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8d420` · subobject +0x0 · 1 slots

COL `0x14324a560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407b6e90` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<class std::set<unsigned int, struct std::less<unsigned int>, class std::allocator<unsigned int>>>

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · vftable `0x142d290b8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<class std::set<unsigned int, struct std::less<unsigned int>, class std::allocator<unsigned int>>>` · TD `0x143a57310` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d290b8` · subobject +0x0 · 1 slots

COL `0x14322d360` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140347fc0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct CGameRankingData>

**class** · size 0x320 (scan) · bases `CPtred` (RTTI) · vftable `0x142ddd9d0` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct CGameRankingData>` · TD `0x143a6d5e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ddd9d0` · subobject +0x0 · 1 slots

COL `0x14325ff60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b2e330` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct ChangeJobData>

**class** · size 0x98 (scan) · bases `CPtred` (RTTI) · vftable `0x142cef2c8` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct ChangeJobData>` · TD `0x143a549a8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142cef2c8` · subobject +0x0 · 1 slots

COL `0x1432274b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d75e0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct GameDictionaryData>

**class** · size 0x30 (scan) · bases `CPtred` (RTTI) · vftable `0x142d34b88` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct GameDictionaryData>` · TD `0x143a59bc8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d34b88` · subobject +0x0 · 1 slots

COL `0x143232710` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b89e0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct MaidDesc>

**class** · size 0x98 (scan) · bases `CPtred` (RTTI) · vftable `0x142d75350` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct MaidDesc>` · TD `0x143a60d60` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d75350` · subobject +0x0 · 1 slots

COL `0x143242e68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681230` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct MaidInfo>

**class** · size 0x30 (scan) · bases `CPtred` (RTTI) · vftable `0x142d75360` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct MaidInfo>` · TD `0x143a60d30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d75360` · subobject +0x0 · 1 slots

COL `0x143242de8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681270` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct MaidIngredient>

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · vftable `0x142d75e98` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct MaidIngredient>` · TD `0x143a61048` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d75e98` · subobject +0x0 · 1 slots

COL `0x1432435c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689da0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct MaidManufactureMsg>

**class** · size 0x58 (scan) · bases `CPtred` (RTTI) · vftable `0x142d75340` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct MaidManufactureMsg>` · TD `0x143a60d90` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d75340` · subobject +0x0 · 1 slots

COL `0x143242ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406812b0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct RecipeLevel>

**class** · size 0x20 (scan) · bases `CPtred` (RTTI) · vftable `0x142d75e88` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct RecipeLevel>` · TD `0x143a61080` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d75e88` · subobject +0x0 · 1 slots

COL `0x143243640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689de0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct RideeData::Rider>

**class** · size 0x88 (scan) · bases `CPtred` (RTTI) · vftable `0x142d8a958` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct RideeData::Rider>` · TD `0x143a63358` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d8a958` · subobject +0x0 · 1 slots

COL `0x1432495e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407898b0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct SpecialNPCInfo>

**class** · size 0x38 (scan) · bases `CPtred` (RTTI) · vftable `0x142f5fbe0` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct SpecialNPCInfo>` · TD `0x143a94e08` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f5fbe0` · subobject +0x0 · 1 slots

COL `0x1432b33a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417475b0` | `TPtredDummy::~TPtredDummy` | - |

## TPtredDummy<struct UICommunityPopup::PopupText>

**class** · size 0x28 (scan) · bases `CPtred` (RTTI) · vftable `0x142df6560` · source - (RTTI only) · status rtti-only

RTTI `TPtredDummy<struct UICommunityPopup::PopupText>` · TD `0x143a70670` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142df6560` · subobject +0x0 · 1 slots

COL `0x1432659a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140beb600` | `TPtredDummy::~TPtredDummy` | - |

## TSingleton<class AnimationCallbackManager>

**class** · size 0x8 (scan) · vftable `0x142db4fa8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class AnimationCallbackManager>` · TD `0x143a69178` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142db4fa8` · subobject +0x0 · 1 slots

COL `0x143255978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14099c5e0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class ApplyEffect>

**class** · size 0x8 (scan) · vftable `0x142db5b60` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class ApplyEffect>` · TD `0x143a69460` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142db5b60` · subobject +0x0 · 1 slots

COL `0x143256040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409a8530` | `TSingleton::~TSingleton` | yes |

## TSingleton<class AttendGiftDataTable>

**class** · size 0x8 (scan) · vftable `0x142cec8b8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class AttendGiftDataTable>` · TD `0x143a53ff0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cec8b8` · subobject +0x0 · 1 slots

COL `0x143225fd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b1580` | `TSingleton::~TSingleton` | yes |

## TSingleton<class BGTransparencyMgr>

**class** · size 0x8 (scan) · vftable `0x142dc3ad8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class BGTransparencyMgr>` · TD `0x143a6a4f8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dc3ad8` · subobject +0x0 · 1 slots

COL `0x1432589e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a17780` | `TSingleton::~TSingleton` | yes |

## TSingleton<class BlindManager>

**class** · size 0x8 (scan) · vftable `0x142dc4918` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class BlindManager>` · TD `0x143a6a6b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dc4918` · subobject +0x0 · 1 slots

COL `0x143258dc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a28420` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CAchieveManager>

**class** · size 0x8 (scan) · vftable `0x142dac0e0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CAchieveManager>` · TD `0x143a67d30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dac0e0` · subobject +0x0 · 1 slots

COL `0x143252498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140939490` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CAdBannerManagerCli>

**class** · size 0x8 (scan) · vftable `0x142db0da0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CAdBannerManagerCli>` · TD `0x143a68718` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142db0da0` · subobject +0x0 · 1 slots

COL `0x143253d68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14096ba30` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CAdventureLevelTable>

**class** · size 0x8 (scan) · vftable `0x142ceb9b8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CAdventureLevelTable>` · TD `0x143a53e70` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ceb9b8` · subobject +0x0 · 1 slots

COL `0x143225cb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14019d3f0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CAdventureLevelTableHelper>

**class** · size 0x8 (scan) · vftable `0x142ceae70` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CAdventureLevelTableHelper>` · TD `0x143a53dc0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ceae70` · subobject +0x0 · 1 slots

COL `0x143225a98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401957e0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CAfterImageEffectManager>

**class** · size 0x8 (scan) · vftable `0x142db2ce8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CAfterImageEffectManager>` · TD `0x143a68c08` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142db2ce8` · subobject +0x0 · 1 slots

COL `0x143254918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140984f90` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CameraMgr>

**class** · size 0x8 (scan) · vftable `0x142dd6970` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CameraMgr>` · TD `0x143a6c860` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dd6970` · subobject +0x0 · 1 slots

COL `0x14325dd28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140af7aa0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CAntiHackManager>

**class** · size 0x8 (scan) · vftable `0x142db5528` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CAntiHackManager>` · TD `0x143a69208` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142db5528` · subobject +0x0 · 1 slots

COL `0x143255af0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409a3640` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CArcadeDataTable>

**class** · size 0x8 (scan) · vftable `0x142f1e568` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CArcadeDataTable>` · TD `0x143a8bdd8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f1e568` · subobject +0x0 · 1 slots

COL `0x14329d1b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414985c0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CAsyncImageLoader>

**class** · size 0x8 (scan) · vftable `0x142dc9be0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CAsyncImageLoader>` · TD `0x143a6ae30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dc9be0` · subobject +0x0 · 1 slots

COL `0x14325a290` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5adf0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CAutoFindTaxiStation>

**class** · size 0x8 (scan) · vftable `0x142dbfb88` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CAutoFindTaxiStation>` · TD `0x143a69e48` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dbfb88` · subobject +0x0 · 1 slots

COL `0x143257660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2290` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CBankTable>

**class** · size 0x8 (scan) · vftable `0x142cecda0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CBankTable>` · TD `0x143a540a0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cecda0` · subobject +0x0 · 1 slots

COL `0x143226278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401b5300` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CBattleRecordManager>

**class** · size 0x8 (scan) · vftable `0x142dc2180` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CBattleRecordManager>` · TD `0x143a6a2e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dc2180` · subobject +0x0 · 1 slots

COL `0x143258310` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a05c50` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CBigDataLogSystem>

**class** · size 0x8 (scan) · vftable `0x142dc3dc8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CBigDataLogSystem>` · TD `0x143a6a5c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dc3dc8` · subobject +0x0 · 1 slots

COL `0x143258bd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a201c0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CBlackMarketMan>

**class** · size 0x8 (scan) · vftable `0x142dc4498` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CBlackMarketMan>` · TD `0x143a6a650` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dc4498` · subobject +0x0 · 1 slots

COL `0x143258cc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a23660` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CBlackMarketTable>

**class** · size 0x8 (scan) · vftable `0x142cedea0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CBlackMarketTable>` · TD `0x143a54400` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cedea0` · subobject +0x0 · 1 slots

COL `0x143226918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401c5d60` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CBlockManager>

**class** · size 0x8 (scan) · vftable `0x142dc4fe8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CBlockManager>` · TD `0x143a6a710` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dc4fe8` · subobject +0x0 · 1 slots

COL `0x143258eb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a31960` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CBuddyManager>

**class** · size 0x8 (scan) · vftable `0x142dd59c0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CBuddyManager>` · TD `0x143a6c730` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dd59c0` · subobject +0x0 · 1 slots

COL `0x14325d970` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ae6020` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CBufferCryptManager>

**class** · size 0x8 (scan) · vftable `0x142cee4f0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CBufferCryptManager>` · TD `0x143a54760` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cee4f0` · subobject +0x0 · 1 slots

COL `0x143226ee0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401cdf90` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CCashCallManager>

**class** · size 0x8 (scan) · vftable `0x142dd75e0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CCashCallManager>` · TD `0x143a6ca40` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dd75e0` · subobject +0x0 · 1 slots

COL `0x14325e268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b04780` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CCashMarketMan>

**class** · size 0x8 (scan) · vftable `0x142dd8980` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CCashMarketMan>` · TD `0x143a6cc68` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142dd8980` · subobject +0x0 · 1 slots

COL `0x14325e6a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b0a3a0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CChangeJobTable>

**class** · size 0x8 (scan) · vftable `0x142cef2a8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CChangeJobTable>` · TD `0x143a54970` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cef2a8` · subobject +0x0 · 1 slots

COL `0x143227490` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d7620` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CChapterBookTable>

**class** · size 0x8 (scan) · vftable `0x142cef900` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CChapterBookTable>` · TD `0x143a54a78` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cef900` · subobject +0x0 · 1 slots

COL `0x1432277d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401dc570` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CCharacterAbilityManager>

**class** · size 0x8 (scan) · vftable `0x142e74df8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CCharacterAbilityManager>` · TD `0x143a7dd88` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e74df8` · subobject +0x0 · 1 slots

COL `0x14327f348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f2cd30` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CCharacterAbilityTable>

**class** · size 0x8 (scan) · vftable `0x142cefe00` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CCharacterAbilityTable>` · TD `0x143a54b38` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cefe00` · subobject +0x0 · 1 slots

COL `0x143227a78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401e1410` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CChatEmoticonTable>

**class** · size 0x8 (scan) · vftable `0x142cf1308` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CChatEmoticonTable>` · TD `0x143a54ca0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cf1308` · subobject +0x0 · 1 slots

COL `0x143227e40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401f1cb0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CClientPlatformNexonKorea>

**class** · size 0x8 (scan) · vftable `0x142e10a90` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CClientPlatformNexonKorea>` · TD `0x143a72ff0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e10a90` · subobject +0x0 · 1 slots

COL `0x14326a0c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c79ce0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CClientPlatformTencent>

**class** · size 0x8 (scan) · vftable `0x142e11e70` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CClientPlatformTencent>` · TD `0x143a730a8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e11e70` · subobject +0x0 · 1 slots

COL `0x14326a220` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c7ea60` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CClubClientManager>

**class** · size 0x8 (scan) · vftable `0x142ddad18` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CClubClientManager>` · TD `0x143a6ce70` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ddad18` · subobject +0x0 · 1 slots

COL `0x14325ec28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b19f50` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CClubDataTable>

**class** · size 0x8 (scan) · vftable `0x142cf39b0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CClubDataTable>` · TD `0x143a55080` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142cf39b0` · subobject +0x0 · 1 slots

COL `0x143228828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402126e0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CContentShutdownManager>

**class** · size 0x8 (scan) · vftable `0x142e1c7c8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CContentShutdownManager>` · TD `0x143a74160` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e1c7c8` · subobject +0x0 · 1 slots

COL `0x14326c770` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cca7c0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CContinentRegionTable>

**class** · size 0x8 (scan) · vftable `0x142d203a8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CContinentRegionTable>` · TD `0x143a56410` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d203a8` · subobject +0x0 · 1 slots

COL `0x14322b1a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c5a50` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CCoupleEmotionTable>

**class** · size 0x8 (scan) · vftable `0x142d20b38` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CCoupleEmotionTable>` · TD `0x143a56528` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d20b38` · subobject +0x0 · 1 slots

COL `0x14322b470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402c9200` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CCubeMotionManager>

**class** · size 0x8 (scan) · vftable `0x142eb40a0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CCubeMotionManager>` · TD `0x143a82cf0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142eb40a0` · subobject +0x0 · 1 slots

COL `0x143288e58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14115ec60` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CCustomizedTextureManager>

**class** · size 0x8 (scan) · vftable `0x142ea5e00` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CCustomizedTextureManager>` · TD `0x143a81df0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ea5e00` · subobject +0x0 · 1 slots

COL `0x143286900` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14106a600` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CDebugHelper>

**class** · size 0x8 (scan) · vftable `0x142eb4730` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CDebugHelper>` · TD `0x143a82d88` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142eb4730` · subobject +0x0 · 1 slots

COL `0x143288fd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14116d040` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CDirWatcher>

**class** · size 0x8 (scan) · vftable `0x142ceee58` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CDirWatcher>` · TD `0x143a54868` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ceee58` · subobject +0x0 · 1 slots

COL `0x1432270c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1401d2cd0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CDPSDialog>

**class** · size 0x8 (scan) · vftable `0x142eb5710` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CDPSDialog>` · TD `0x143a82f68` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142eb5710` · subobject +0x0 · 1 slots

COL `0x1432896c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141178b30` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CDPSMeterSystem>

**class** · size 0x8 (scan) · vftable `0x142eb8408` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CDPSMeterSystem>` · TD `0x143a830a0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142eb8408` · subobject +0x0 · 1 slots

COL `0x143289a38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141186640` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CDynamicBanWordManager>

**class** · size 0x8 (scan) · vftable `0x142d29578` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CDynamicBanWordManager>` · TD `0x143a573e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d29578` · subobject +0x0 · 1 slots

COL `0x14322d5b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14034aef0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CEffectService>

**class** · size 0x8 (scan) · vftable `0x142ebb8a8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CEffectService>` · TD `0x143a83540` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ebb8a8` · subobject +0x0 · 1 slots

COL `0x14328a700` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411b1270` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CEmotionManager>

**class** · size 0x8 (scan) · vftable `0x142ebce90` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CEmotionManager>` · TD `0x143a83ac8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ebce90` · subobject +0x0 · 1 slots

COL `0x14328afb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411c0290` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CEnchantScrollTable>

**class** · size 0x8 (scan) · vftable `0x142d29b58` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CEnchantScrollTable>` · TD `0x143a574b8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d29b58` · subobject +0x0 · 1 slots

COL `0x14322d7a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14034ef40` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CExpTable>

**class** · size 0x8 (scan) · vftable `0x142d2a550` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CExpTable>` · TD `0x143a57518` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d2a550` · subobject +0x0 · 1 slots

COL `0x14322d948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140356b80` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFameTable>

**class** · size 0x8 (scan) · vftable `0x142d2b6b0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFameTable>` · TD `0x143a576b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d2b6b0` · subobject +0x0 · 1 slots

COL `0x14322de90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14035f0b0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFeatureManager>

**class** · size 0x8 (scan) · vftable `0x142d2e278` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFeatureManager>` · TD `0x143a57758` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d2e278` · subobject +0x0 · 1 slots

COL `0x14322df58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14036f310` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFieldMaidManager>

**class** · size 0x8 (scan) · vftable `0x142ecfae8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFieldMaidManager>` · TD `0x143a85368` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ecfae8` · subobject +0x0 · 1 slots

COL `0x14328e620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14127f390` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFieldMetaTable>

**class** · size 0x8 (scan) · vftable `0x142d7f1f0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFieldMetaTable>` · TD `0x143a61fc8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d7f1f0` · subobject +0x0 · 1 slots

COL `0x143245ea8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406ff8e0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFieldMissionTable>

**class** · size 0x8 (scan) · vftable `0x142d2f360` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFieldMissionTable>` · TD `0x143a579f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d2f360` · subobject +0x0 · 1 slots

COL `0x14322e5f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14037ee60` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFileLogger>

**class** · size 0x8 (scan) · vftable `0x142d315a0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFileLogger>` · TD `0x143a58808` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d315a0` · subobject +0x0 · 1 slots

COL `0x143230378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140394a90` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFilePreload>

**class** · size 0x8 (scan) · vftable `0x142ec23f0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFilePreload>` · TD `0x143a84340` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ec23f0` · subobject +0x0 · 1 slots

COL `0x14328c1e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141215160` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFileSearcher>

**class** · size 0x8 (scan) · vftable `0x142ec28d8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFileSearcher>` · TD `0x143a84470` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ec28d8` · subobject +0x0 · 1 slots

COL `0x14328c438` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121a700` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFileSystem>

**class** · size 0x8 (scan) · vftable `0x142d32e48` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFileSystem>` · TD `0x143a58840` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d32e48` · subobject +0x0 · 1 slots

COL `0x1432303a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8970` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFishingManager>

**class** · size 0x8 (scan) · vftable `0x142e1eb18` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFishingManager>` · TD `0x143a744f8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e1eb18` · subobject +0x0 · 1 slots

COL `0x14326cde0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cdfa70` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFishingTable>

**class** · size 0x8 (scan) · vftable `0x142d346f0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFishingTable>` · TD `0x143a59ae8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d346f0` · subobject +0x0 · 1 slots

COL `0x1432325c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b3d00` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CFunctionCubeService>

**class** · size 0x8 (scan) · vftable `0x142ec58a0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CFunctionCubeService>` · TD `0x143a848f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ec58a0` · subobject +0x0 · 1 slots

COL `0x14328d180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141235620` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGameEventValueManager>

**class** · size 0x8 (scan) · vftable `0x142d499c0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGameEventValueManager>` · TD `0x143a5c150` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d499c0` · subobject +0x0 · 1 slots

COL `0x143238d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14046ede0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGameMenuTable>

**class** · size 0x8 (scan) · vftable `0x142e23bd8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGameMenuTable>` · TD `0x143a75028` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e23bd8` · subobject +0x0 · 1 slots

COL `0x14326e350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cf98b0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGameOption>

**class** · size 0x8 (scan) · vftable `0x142ec7090` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGameOption>` · TD `0x143a84d00` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ec7090` · subobject +0x0 · 1 slots

COL `0x14328d768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1412459d0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGameRankingCli>

**class** · size 0x8 (scan) · vftable `0x142ddd9b0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGameRankingCli>` · TD `0x143a6d5a8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142ddd9b0` · subobject +0x0 · 1 slots

COL `0x14325ff38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b2e370` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGameRule>

**class** · size 0x8 (scan) · vftable `0x142d4deb8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGameRule>` · TD `0x143a5c240` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d4deb8` · subobject +0x0 · 1 slots

COL `0x143238fb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14049f0b0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGFxLanguage>

**class** · size 0x8 (scan) · vftable `0x142f804b0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGFxLanguage>` · TD `0x143a96d70` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f804b0` · subobject +0x0 · 1 slots

COL `0x1432b96a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418172f0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGloabalFactor>

**class** · size 0x8 (scan) · vftable `0x142d4e4b8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGloabalFactor>` · TD `0x143a5c3b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d4e4b8` · subobject +0x0 · 1 slots

COL `0x143239258` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404c3e10` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGraphicOptionTable>

**class** · size 0x8 (scan) · vftable `0x142efb5a0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGraphicOptionTable>` · TD `0x143a885e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142efb5a0` · subobject +0x0 · 1 slots

COL `0x1432941b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141376b60` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGroundEffectDataManager>

**class** · size 0x8 (scan) · vftable `0x142efb900` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGroundEffectDataManager>` · TD `0x143a886d0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142efb900` · subobject +0x0 · 1 slots

COL `0x143294430` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413787b0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGroupChatManager>

**class** · size 0x8 (scan) · vftable `0x142efc3f8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGroupChatManager>` · TD `0x143a88788` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142efc3f8` · subobject +0x0 · 1 slots

COL `0x143294628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141381290` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGuideManager>

**class** · size 0x8 (scan) · vftable `0x142f00c80` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGuideManager>` · TD `0x143a88e18` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f00c80` · subobject +0x0 · 1 slots

COL `0x1432956b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141399400` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGuildManager>

**class** · size 0x8 (scan) · vftable `0x142f0a5c8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGuildManager>` · TD `0x143a89ff8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f0a5c8` · subobject +0x0 · 1 slots

COL `0x1432983c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413cd6e0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CGuildXmlData>

**class** · size 0x8 (scan) · vftable `0x142d52a38` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CGuildXmlData>` · TD `0x143a5c758` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d52a38` · subobject +0x0 · 1 slots

COL `0x143239d18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1404f2650` | `Unk_Sdd_2650` | - |

## TSingleton<class CIgnoreFile>

**class** · size 0x8 (scan) · vftable `0x142d532e8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CIgnoreFile>` · TD `0x143a5ca68` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d532e8` · subobject +0x0 · 1 slots

COL `0x14323a4c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14050fbf0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CIndividualArenaDataTable>

**class** · size 0x8 (scan) · vftable `0x142d55ba8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CIndividualArenaDataTable>` · TD `0x143a5cbd0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d55ba8` · subobject +0x0 · 1 slots

COL `0x14323aa20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14051b080` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CInputKeyHandler>

**class** · size 0x8 (scan) · vftable `0x142eb4848` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CInputKeyHandler>` · TD `0x143a82de8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142eb4848` · subobject +0x0 · 1 slots

COL `0x1432890d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14116df50` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CInstrumentDataTable>

**class** · size 0x8 (scan) · vftable `0x142d83448` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CInstrumentDataTable>` · TD `0x143a624e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d83448` · subobject +0x0 · 1 slots

COL `0x143246f58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14072d640` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CInstrumentManager>

**class** · size 0x8 (scan) · vftable `0x142e26868` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CInstrumentManager>` · TD `0x143a75720` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e26868` · subobject +0x0 · 1 slots

COL `0x14326f020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d13b40` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemBreakIngredientTable>

**class** · size 0x8 (scan) · vftable `0x142d57b88` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemBreakIngredientTable>` · TD `0x143a5cda0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d57b88` · subobject +0x0 · 1 slots

COL `0x14323ae98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14052f120` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemBreakManager>

**class** · size 0x8 (scan) · vftable `0x142d58590` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemBreakManager>` · TD `0x143a5d000` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d58590` · subobject +0x0 · 1 slots

COL `0x14323b090` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140535070` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemChangeBeautyTable>

**class** · size 0x8 (scan) · vftable `0x142d58c90` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemChangeBeautyTable>` · TD `0x143a5d150` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d58c90` · subobject +0x0 · 1 slots

COL `0x14323b5f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14053a2f0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemDataTable>

**class** · size 0x8 (scan) · vftable `0x142d5f4c0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemDataTable>` · TD `0x143a5d508` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d5f4c0` · subobject +0x0 · 1 slots

COL `0x14323bf70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056ed80` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemEnchantLimitTable>

**class** · size 0x8 (scan) · vftable `0x142d603a0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemEnchantLimitTable>` · TD `0x143a5dca8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d603a0` · subobject +0x0 · 1 slots

COL `0x14323c790` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14058f190` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemEnchantTransformTable>

**class** · size 0x8 (scan) · vftable `0x142d60998` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemEnchantTransformTable>` · TD `0x143a5ddd0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d60998` · subobject +0x0 · 1 slots

COL `0x14323ca58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405930f0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemEnchantUtil>

**class** · size 0x8 (scan) · vftable `0x142d609d8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemEnchantUtil>` · TD `0x143a5de90` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d609d8` · subobject +0x0 · 1 slots

COL `0x14323cb78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140594fb0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemExchangeScrollTable>

**class** · size 0x8 (scan) · vftable `0x142d60dc8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemExchangeScrollTable>` · TD `0x143a5df20` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d60dc8` · subobject +0x0 · 1 slots

COL `0x14323cd98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140595de0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemExtractionTable>

**class** · size 0x8 (scan) · vftable `0x142d61058` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemExtractionTable>` · TD `0x143a5e000` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d61058` · subobject +0x0 · 1 slots

COL `0x14323d040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140597a30` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemGemPropertyTable>

**class** · size 0x8 (scan) · vftable `0x142d634f0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemGemPropertyTable>` · TD `0x143a5e4e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d634f0` · subobject +0x0 · 1 slots

COL `0x14323de80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405af7c0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemGemStoneUpgradeTable>

**class** · size 0x8 (scan) · vftable `0x142d639b0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemGemStoneUpgradeTable>` · TD `0x143a5e5f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d639b0` · subobject +0x0 · 1 slots

COL `0x14323e318` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b26c0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemLapenshardTable>

**class** · size 0x8 (scan) · vftable `0x142d644a8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemLapenshardTable>` · TD `0x143a5e720` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d644a8` · subobject +0x0 · 1 slots

COL `0x14323e770` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405b71d0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemLoader>

**class** · size 0x8 (scan) · vftable `0x142e2ab68` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemLoader>` · TD `0x143a75aa0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e2ab68` · subobject +0x0 · 1 slots

COL `0x14326f2f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d38570` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemLockManager>

**class** · size 0x8 (scan) · vftable `0x142d69710` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemLockManager>` · TD `0x143a5fba0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d69710` · subobject +0x0 · 1 slots

COL `0x14323fe90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140614990` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemMergeOptionTable>

**class** · size 0x8 (scan) · vftable `0x142d65288` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemMergeOptionTable>` · TD `0x143a5ea70` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d65288` · subobject +0x0 · 1 slots

COL `0x14323f0a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405c4ed0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemOptionTable>

**class** · size 0x8 (scan) · vftable `0x142d69188` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemOptionTable>` · TD `0x143a5efb8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d69188` · subobject +0x0 · 1 slots

COL `0x14323f7f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607cb0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemRemakeScrollTable>

**class** · size 0x8 (scan) · vftable `0x142d69f70` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemRemakeScrollTable>` · TD `0x143a5fc38` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d69f70` · subobject +0x0 · 1 slots

COL `0x1432400e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061ae90` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemRePackingScrollTable>

**class** · size 0x8 (scan) · vftable `0x142d6a388` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemRePackingScrollTable>` · TD `0x143a5ff50` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6a388` · subobject +0x0 · 1 slots

COL `0x143240768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14061e250` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemService>

**class** · size 0x8 (scan) · vftable `0x142f10b48` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemService>` · TD `0x143a8a7a8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f10b48` · subobject +0x0 · 1 slots

COL `0x143299a68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14141c9a0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemSocketScrollTable>

**class** · size 0x8 (scan) · vftable `0x142d6afe8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemSocketScrollTable>` · TD `0x143a60120` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6afe8` · subobject +0x0 · 1 slots

COL `0x143240c70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406256f0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CItemSocketTable>

**class** · size 0x8 (scan) · vftable `0x142d6bd50` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CItemSocketTable>` · TD `0x143a60268` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6bd50` · subobject +0x0 · 1 slots

COL `0x143240f48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14062e1d0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CJobConditionTable>

**class** · size 0x8 (scan) · vftable `0x142d6ca00` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CJobConditionTable>` · TD `0x143a60340` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6ca00` · subobject +0x0 · 1 slots

COL `0x143241268` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406368e0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CKeyTable>

**class** · size 0x8 (scan) · vftable `0x142f12dc0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CKeyTable>` · TD `0x143a8abb8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f12dc0` · subobject +0x0 · 1 slots

COL `0x14329a108` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414360c0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CLearningQuestTable>

**class** · size 0x8 (scan) · vftable `0x142d6e2d8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CLearningQuestTable>` · TD `0x143a60588` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6e2d8` · subobject +0x0 · 1 slots

COL `0x1432418c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14064d530` | `TSingleton::~TSingleton` | yes |

## TSingleton<class Client::Constants>

**class** · size 0x8 (scan) · vftable `0x142d1ec18` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class Client::Constants>` · TD `0x143a55e40` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d1ec18` · subobject +0x0 · 1 slots

COL `0x14322a568` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402be5d0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class ClientLogManager>

**class** · size 0x8 (scan) · vftable `0x142f16218` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class ClientLogManager>` · TD `0x143a8b128` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f16218` · subobject +0x0 · 1 slots

COL `0x14329af08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141457a90` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CLoadingDescriptionTable>

**class** · size 0x8 (scan) · vftable `0x142f1e4a8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CLoadingDescriptionTable>` · TD `0x143a8bc28` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f1e4a8` · subobject +0x0 · 1 slots

COL `0x14329cc60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498600` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CLoadingImageTable>

**class** · size 0x8 (scan) · vftable `0x142e2beb8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CLoadingImageTable>` · TD `0x143a75db8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e2beb8` · subobject +0x0 · 1 slots

COL `0x14326f940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d47720` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CLocaleLanguage>

**class** · size 0x8 (scan) · vftable `0x142d6e6f8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CLocaleLanguage>` · TD `0x143a60620` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6e6f8` · subobject +0x0 · 1 slots

COL `0x143241a40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14064f990` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CLogString>

**class** · size 0x8 (scan) · vftable `0x142d6f4d8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CLogString>` · TD `0x143a60658` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d6f4d8` · subobject +0x0 · 1 slots

COL `0x143241a68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140658e20` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CLuaClient>

**class** · size 0x8 (scan) · vftable `0x142d74818` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CLuaClient>` · TD `0x143a60a60` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d74818` · subobject +0x0 · 1 slots

COL `0x143242620` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14067baf0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMachineIDManager>

**class** · size 0x8 (scan) · vftable `0x142e2c398` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMachineIDManager>` · TD `0x143a75fa0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e2c398` · subobject +0x0 · 1 slots

COL `0x14326fe68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d4fe70` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMagicService>

**class** · size 0x8 (scan) · vftable `0x142f17118` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMagicService>` · TD `0x143a8b2a8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f17118` · subobject +0x0 · 1 slots

COL `0x14329b3e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14146dc60` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMaidDescTable>

**class** · size 0x8 (scan) · vftable `0x142d752c0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMaidDescTable>` · TD `0x143a60c40` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d752c0` · subobject +0x0 · 1 slots

COL `0x143242bd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406812f0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMaidExpTable>

**class** · size 0x8 (scan) · vftable `0x142d75240` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMaidExpTable>` · TD `0x143a60b60` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75240` · subobject +0x0 · 1 slots

COL `0x143242840` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681330` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMaidGradeJockpotTable>

**class** · size 0x8 (scan) · vftable `0x142d75da8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMaidGradeJockpotTable>` · TD `0x143a60e58` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75da8` · subobject +0x0 · 1 slots

COL `0x1432430e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689ea0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMaidInfoTable>

**class** · size 0x8 (scan) · vftable `0x142d75280` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMaidInfoTable>` · TD `0x143a60bd0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75280` · subobject +0x0 · 1 slots

COL `0x143242a08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140681370` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMaidManufactureMsgTable>

**class** · size 0x8 (scan) · vftable `0x142d75300` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMaidManufactureMsgTable>` · TD `0x143a60cb0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75300` · subobject +0x0 · 1 slots

COL `0x143242d98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1406813b0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMaidRecipeGroupTable>

**class** · size 0x8 (scan) · vftable `0x142d75e38` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMaidRecipeGroupTable>` · TD `0x143a60f70` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75e38` · subobject +0x0 · 1 slots

COL `0x1432434f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689ee0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMaidRecipeTable>

**class** · size 0x8 (scan) · vftable `0x142d75df8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMaidRecipeTable>` · TD `0x143a60f00` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d75df8` · subobject +0x0 · 1 slots

COL `0x143243328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140689f20` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMainSystem>

**class** · size 0x8 (scan) · vftable `0x142f17ad8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMainSystem>` · TD `0x143a8b5f8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142f17ad8` · subobject +0x0 · 1 slots

COL `0x14329b910` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141475380` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CManufactureManager>

**class** · size 0x8 (scan) · vftable `0x142e2c648` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CManufactureManager>` · TD `0x143a76068` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142e2c648` · subobject +0x0 · 1 slots

COL `0x14326ff60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d51dc0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMasteryInteriorTable>

**class** · size 0x8 (scan) · vftable `0x142d70808` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMasteryInteriorTable>` · TD `0x143a607e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d70808` · subobject +0x0 · 1 slots

COL `0x143241f88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140664dd0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMasteryManager>

**class** · size 0x8 (scan) · vftable `0x142de04f8` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMasteryManager>` · TD `0x143a6e0e8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142de04f8` · subobject +0x0 · 1 slots

COL `0x143261b78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b6ddb0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMasteryTable>

**class** · size 0x8 (scan) · vftable `0x142d71728` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMasteryTable>` · TD `0x143a60878` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142d71728` · subobject +0x0 · 1 slots

COL `0x1432421a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14066da60` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMenteeSearchManager>

**class** · size 0x8 (scan) · vftable `0x142de0988` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMenteeSearchManager>` · TD `0x143a6e218` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142de0988` · subobject +0x0 · 1 slots

COL `0x143261df0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b6feb0` | `TSingleton::~TSingleton` | yes |

## TSingleton<class CMentoringManager>

**class** · size 0x8 (scan) · vftable `0x142de11a0` · source - (RTTI only) · status rtti-only

RTTI `TSingleton<class CMentoringManager>` · TD `0x143a6e2d8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, size-scan

### Vftable `0x142de11a0` · subobject +0x0 · 1 slots

COL `0x143261ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b734a0` | `TSingleton::~TSingleton` | yes |

---
[Class Atlas](Class-Atlas) · [Class Atlas - rtti-only](Class-Atlas---rtti-only)

