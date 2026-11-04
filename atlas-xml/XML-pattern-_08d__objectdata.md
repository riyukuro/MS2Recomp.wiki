# XML file pattern `%08d.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `%08d.xml` |
| Source unit | `src/ms2/commonfiles/objectdata.cpp` |
| Loader | `FUN_140704ec0` (0x140704ec0) in `src/ms2/commonfiles/`<br>`objectdata.cpp` |
| Category | common |
| Attributes | 53 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > ConfigurableCube`
- `ms2 > FunctionCube`
- `ms2 > FunctionCube > firstAdditionalEffect`
- `ms2 > FunctionCube > firstPCAnimation`
- `ms2 > FunctionCube > fittingdoll`
- `ms2 > FunctionCube > forbidden`
- `ms2 > FunctionCube > fusioner`
- `ms2 > FunctionCube > noticePopup`
- `ms2 > FunctionCube > nurturing`
- `ms2 > FunctionCube > openWeb`
- `ms2 > FunctionCube > pvp`
- `ms2 > FunctionCube > skillobject`
- `ms2 > FunctionCube > spawner`

## Element `ms2 > ConfigurableCube`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `enable` | `bool` | `m_config.m_bEnabled` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 384 |
| `id` | `CString` | `m_config.m_strId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 385 |

## Element `ms2 > FunctionCube`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `UseKfm` | `int` | `m_cube.m_bUseKfm` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 118 |
| `DefaultState` | `int` | `m_cube.m_nDefaultState` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 119 |
| `StateChangeActionPermissionType` | `int` | `nPermission` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 154 |
| `ZeroPhysics` | `int` | `m_cube.m_anPhysics` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 188 |
| `FirstPhysics` | `int` | `m_cube.m_anPhysics` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 189 |
| `SecondPhysics` | `int` | `m_cube.m_anPhysics` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 190 |
| `AutoStateChangeTime` | `__int64` | `m_cube.m_autoState.m_nTime` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 199 |
| `enableTriggerControl` | `int` | `m_cube.m_bEnableTriggerControl` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 200 |
| `receipeID` | `int` | `m_cube.m_reactable.m_nRecipeId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 201 |
| `reactableEffect` | `CString` | `m_cube.m_reactable.m_strEffect` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 202 |

## Element `ms2 > FunctionCube > firstAdditionalEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `firstAdditionalEffectID` | `int` | `m_cube.m_firstEffect.m_nEffectId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 291 |
| `firstAdditionalEffectLevel` | `unsigned`<br>`short` | `m_cube.m_firstEffect.m_nLevel` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 292 |
| `firstAdditionalTarget` | `int` | `m_cube.m_firstEffect.m_nTarget` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 293 |
| `firstAdditionalRange` | `float` | `m_cube.m_firstEffect.m_fRange` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 294 |
| `firstAdditionalPopup` | `bool` | `m_cube.m_firstEffect.m_bPopup` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 295 |

## Element `ms2 > FunctionCube > firstPCAnimation`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `firstUsePCMove` | `int` | `m_cube.m_firs`<br>`tAnimation.m_`<br>`nUsePcMove` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 271 |
| `firstEmotionID` | `CString` | `m_cube.m_firs`<br>`tAnimation.m_`<br>`strEmotionId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 283 |
| `firstEffectStart` | `CString` | `m_cube.m_firs`<br>`tAnimation.m_`<br>`strEffectStar`<br>`t` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 284 |
| `firstEffectEnd` | `CString` | `m_cube.m_firs`<br>`tAnimation.m_`<br>`strEffectEnd` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 285 |

## Element `ms2 > FunctionCube > fittingdoll`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fittingdollGender` | `int` | `m_cube.m_fittingDoll.m_nGender` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 237 |
| `fittingdollType` | `int` | `m_cube.m_fittingDoll.m_nType` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 238 |
| `fittingdollAsset` | `CString` | `strAsset` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 240 |
| `fittingdollSkinColor0` | `CString` | `strColor` | `(empty)` |  | `FUN_140704ec0`<br>0x140704ec0 | 253 |
| `fittingdollSkinColor1` | `CString` | `strColor` | `(empty)` |  | `FUN_140704ec0`<br>0x140704ec0 | 255 |
| `fittingdollSkinColor2` | `CString` | `strColor` | `(empty)` |  | `FUN_140704ec0`<br>0x140704ec0 | 257 |

## Element `ms2 > FunctionCube > forbidden`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `forbidJump` | `int` | `m_cube.m_bForbidJump` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 300 |
| `forbidClimb` | `int` | `m_cube.m_bForbidClimb` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 301 |
| `forbidSkill` | `int` | `m_cube.m_bForbidSkill` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 302 |
| `forbidPlayInstrument` | `int` | `m_cube.m_bForbidPlayInstrument` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 303 |
| `forbidExceptOwner` | `int` | `m_cube.m_bForbidExceptOwner` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 304 |

## Element `ms2 > FunctionCube > fusioner`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `temperature` | `int` | `m_cube.m_fusioner.m_nTemperature` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 231 |
| `sacrifice` | `int` | `m_cube.m_fusioner.m_nSacrifice` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 232 |

## Element `ms2 > FunctionCube > noticePopup`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `CString` | `m_cube.m_notice.m_strType` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 321 |

## Element `ms2 > FunctionCube > nurturing`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `pluralNpcID` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 326 |
| `nurturingQuestTag` | `CStringW` | `m_cube.m_nurturing.m_strQuestTag` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 336 |
| `rewardItemByFeeding` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 337 |
| `rewardItem` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 347 |
| `requiredGrowth` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 357 |
| `rewardItemByGrowth` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 367 |

## Element `ms2 > FunctionCube > openWeb`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `opentype` | `int` | `m_cube.m_openWeb.m_nOpenType` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 315 |
| `target` | `CStringW` | `m_cube.m_openWeb.m_strTarget` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 316 |
| `webURL` | `CString` | `m_cube.m_openWeb.m_strUrl` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 317 |

## Element `ms2 > FunctionCube > pvp`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `enable` | `bool` | `m_cube.m_pvp.m_bEnabled` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 309 |
| `team` | `int` | `m_cube.m_pvp.m_nTeam` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 310 |

## Element `ms2 > FunctionCube > skillobject`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillID` | `int` | `m_cube.m_skill.m_nSkillId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 263 |
| `skillLevel` | `short` | `m_cube.m_skill.m_nSkillLevel` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 264 |
| `friendly` | `int` | `m_cube.m_skill.m_bFriendly` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 265 |

## Element `ms2 > FunctionCube > spawner`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `radius` | `float` | `m_cube.m_spawner.m_fRadius` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 223 |
| `npcCount` | `int` | `m_cube.m_spawner.m_nNpcCount` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 224 |
| `npcID` | `int` | `m_cube.m_spawner.m_nNpcId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 225 |
| `regenCheckTime` | `float` | `m_cube.m_spawner.m_fRegenCheckTime` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 226 |
