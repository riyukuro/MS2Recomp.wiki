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
| `enable` | `bool` | `m_config.m_bEnabled` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 383 |
| `id` | `CString` | `m_config.m_strId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 384 |

## Element `ms2 > FunctionCube`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `UseKfm` | `int` | `m_cube.m_bUseKfm` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 117 |
| `DefaultState` | `int` | `m_cube.m_nDefaultState` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 118 |
| `StateChangeActionPermissionType` | `int` | `nPermission` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 153 |
| `ZeroPhysics` | `int` | `m_cube.m_anPhysics` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 187 |
| `FirstPhysics` | `int` | `m_cube.m_anPhysics` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 188 |
| `SecondPhysics` | `int` | `m_cube.m_anPhysics` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 189 |
| `AutoStateChangeTime` | `__int64` | `m_cube.m_autoState.m_nTime` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 198 |
| `enableTriggerControl` | `int` | `m_cube.m_bEnableTriggerControl` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 199 |
| `receipeID` | `int` | `m_cube.m_reactable.m_nRecipeId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 200 |
| `reactableEffect` | `CString` | `m_cube.m_reactable.m_strEffect` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 201 |

## Element `ms2 > FunctionCube > firstAdditionalEffect`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `firstAdditionalEffectID` | `int` | `m_cube.m_firstEffect.m_nEffectId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 290 |
| `firstAdditionalEffectLevel` | `unsigned`<br>`short` | `m_cube.m_firstEffect.m_nLevel` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 291 |
| `firstAdditionalTarget` | `int` | `m_cube.m_firstEffect.m_nTarget` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 292 |
| `firstAdditionalRange` | `float` | `m_cube.m_firstEffect.m_fRange` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 293 |
| `firstAdditionalPopup` | `bool` | `m_cube.m_firstEffect.m_bPopup` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 294 |

## Element `ms2 > FunctionCube > firstPCAnimation`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `firstUsePCMove` | `int` | `m_cube.m_firs`<br>`tAnimation.m_`<br>`nUsePcMove` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 270 |
| `firstEmotionID` | `CString` | `m_cube.m_firs`<br>`tAnimation.m_`<br>`strEmotionId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 282 |
| `firstEffectStart` | `CString` | `m_cube.m_firs`<br>`tAnimation.m_`<br>`strEffectStar`<br>`t` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 283 |
| `firstEffectEnd` | `CString` | `m_cube.m_firs`<br>`tAnimation.m_`<br>`strEffectEnd` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 284 |

## Element `ms2 > FunctionCube > fittingdoll`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fittingdollGender` | `int` | `m_cube.m_fittingDoll.m_nGender` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 236 |
| `fittingdollType` | `int` | `m_cube.m_fittingDoll.m_nType` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 237 |
| `fittingdollAsset` | `CString` | `strAsset` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 239 |
| `fittingdollSkinColor0` | `CString` | `strColor` | `(empty)` |  | `FUN_140704ec0`<br>0x140704ec0 | 252 |
| `fittingdollSkinColor1` | `CString` | `strColor` | `(empty)` |  | `FUN_140704ec0`<br>0x140704ec0 | 254 |
| `fittingdollSkinColor2` | `CString` | `strColor` | `(empty)` |  | `FUN_140704ec0`<br>0x140704ec0 | 256 |

## Element `ms2 > FunctionCube > forbidden`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `forbidJump` | `int` | `m_cube.m_bForbidJump` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 299 |
| `forbidClimb` | `int` | `m_cube.m_bForbidClimb` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 300 |
| `forbidSkill` | `int` | `m_cube.m_bForbidSkill` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 301 |
| `forbidPlayInstrument` | `int` | `m_cube.m_bForbidPlayInstrument` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 302 |
| `forbidExceptOwner` | `int` | `m_cube.m_bForbidExceptOwner` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 303 |

## Element `ms2 > FunctionCube > fusioner`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `temperature` | `int` | `m_cube.m_fusioner.m_nTemperature` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 230 |
| `sacrifice` | `int` | `m_cube.m_fusioner.m_nSacrifice` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 231 |

## Element `ms2 > FunctionCube > noticePopup`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `CString` | `m_cube.m_notice.m_strType` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 320 |

## Element `ms2 > FunctionCube > nurturing`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `pluralNpcID` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 325 |
| `nurturingQuestTag` | `CStringW` | `m_cube.m_nurturing.m_strQuestTag` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 335 |
| `rewardItemByFeeding` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 336 |
| `rewardItem` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 346 |
| `requiredGrowth` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 356 |
| `rewardItemByGrowth` | `ATL::`<br>`CAtlArray<`<br>`unsigned>` | `list` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 366 |

## Element `ms2 > FunctionCube > openWeb`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `opentype` | `int` | `m_cube.m_openWeb.m_nOpenType` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 314 |
| `target` | `CStringW` | `m_cube.m_openWeb.m_strTarget` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 315 |
| `webURL` | `CString` | `m_cube.m_openWeb.m_strUrl` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 316 |

## Element `ms2 > FunctionCube > pvp`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `enable` | `bool` | `m_cube.m_pvp.m_bEnabled` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 308 |
| `team` | `int` | `m_cube.m_pvp.m_nTeam` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 309 |

## Element `ms2 > FunctionCube > skillobject`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `skillID` | `int` | `m_cube.m_skill.m_nSkillId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 262 |
| `skillLevel` | `short` | `m_cube.m_skill.m_nSkillLevel` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 263 |
| `friendly` | `int` | `m_cube.m_skill.m_bFriendly` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 264 |

## Element `ms2 > FunctionCube > spawner`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `radius` | `float` | `m_cube.m_spawner.m_fRadius` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 222 |
| `npcCount` | `int` | `m_cube.m_spawner.m_nNpcCount` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 223 |
| `npcID` | `int` | `m_cube.m_spawner.m_nNpcId` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 224 |
| `regenCheckTime` | `float` | `m_cube.m_spawner.m_fRegenCheckTime` |  |  | `FUN_140704ec0`<br>0x140704ec0 | 225 |
