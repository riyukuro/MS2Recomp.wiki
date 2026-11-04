# XML unit fielddatacli

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/fielddatacli.cpp` |
| Loader | no single loader; readers: `vfunc_1` (0x140a55500) |
| Category | client |
| Attributes | 42 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `bgm`
- `camera`
- `fov`
- `hdr`
- `optimize`
- `shadow`
- `ui`

## Element `bgm`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `m_nBgmId` |  |  | `vfunc_1`<br>0x140a55500 | 242 |
| `param` | `unsigned` | `m_nBgmParam` |  |  | `vfunc_1`<br>0x140a55500 | 243 |
| `value` | `float` | `m_fBgmValue` |  |  | `vfunc_1`<br>0x140a55500 | 244 |
| `boss` | `unsigned` | `m_nBossBgmId` |  |  | `vfunc_1`<br>0x140a55500 | 245 |
| `bossParam` | `unsigned` | `m_nBossBgmParam` |  |  | `vfunc_1`<br>0x140a55500 | 246 |
| `bossValue` | `float` | `m_fBossBgmValue` |  |  | `vfunc_1`<br>0x140a55500 | 247 |
| `enterSystemSound` | `CString` | `m_strEnterSystemSound` |  |  | `vfunc_1`<br>0x140a55500 | 248 |

## Element `camera`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `distance` | `float` | `m_fCameraDistance` |  |  | `vfunc_1`<br>0x140a55500 | 261 |
| `hangle` | `float` | `m_fCameraHAngle` |  |  | `vfunc_1`<br>0x140a55500 | 262 |
| `vangle` | `float` | `m_fCameraVAngle` |  |  | `vfunc_1`<br>0x140a55500 | 263 |
| `zoomOutHeightOffset` | `float` | `m_fZoomOutHeightOffset` |  |  | `vfunc_1`<br>0x140a55500 | 264 |
| `zoomInHeightOffset` | `float` | `m_fZoomInHeightOffset` |  |  | `vfunc_1`<br>0x140a55500 | 265 |
| `useFileSetting` | `bool` | `m_bUseFileSetting` |  |  | `vfunc_1`<br>0x140a55500 | 266 |

## Element `fov`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `float` | `m_fFov` |  |  | `vfunc_1` 0x140a55500 | 284 |

## Element `hdr`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `threshold` | `float` | `m_fHdrThreshold` |  |  | `vfunc_1`<br>0x140a55500 | 253 |
| `offset` | `float` | `m_fHdrOffset` |  |  | `vfunc_1`<br>0x140a55500 | 254 |
| `middlegray` | `float` | `m_fHdrMiddleGray` |  |  | `vfunc_1`<br>0x140a55500 | 255 |
| `bloomscale` | `float` | `m_fHdrBloomScale` |  |  | `vfunc_1`<br>0x140a55500 | 256 |
| `glowscale` | `float` | `m_fHdrGlowScale` |  |  | `vfunc_1`<br>0x140a55500 | 257 |

## Element `optimize`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fastglow` | `bool` | `m_bFastGlow` |  |  | `vfunc_1`<br>0x140a55500 | 288 |
| `fastshimmer` | `int` | `m_nFastShimmer` |  |  | `vfunc_1`<br>0x140a55500 | 289 |

## Element `shadow`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `intensity` | `float` | `m_fShadowIntensity` |  |  | `vfunc_1`<br>0x140a55500 | 278 |
| `simpleshadow` | `float` | `m_fShadowSimple` |  |  | `vfunc_1`<br>0x140a55500 | 279 |

## Element `ui`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `bgMask` | `CString` | `m_strBgMask` |  |  | `vfunc_1`<br>0x140a55500 | 220 |
| `vscroll` | `int` | `m_nVScroll` |  |  | `vfunc_1`<br>0x140a55500 | 221 |
| `hscroll` | `int` | `m_nHScroll` |  |  | `vfunc_1`<br>0x140a55500 | 222 |
| `useEffLight` | `int` | `m_nUseEffLight` |  |  | `vfunc_1`<br>0x140a55500 | 223 |
| `fieldName` | `int` | `m_nFieldName` |  |  | `vfunc_1`<br>0x140a55500 | 224 |
| `effectLOD` | `int` | `m_nEffectLOD` |  |  | `vfunc_1`<br>0x140a55500 | 225 |
| `instancingGrid` | `int` | `m_nInstancingGrid` |  |  | `vfunc_1`<br>0x140a55500 | 226 |
| `fallDamage` | `int` | `m_nFallDamage` |  |  | `vfunc_1`<br>0x140a55500 | 227 |
| `useEPSkill` | `int` | `m_nUseEPSkill` |  |  | `vfunc_1`<br>0x140a55500 | 228 |
| `useRidee` | `int` | `m_nUseRidee` |  |  | `vfunc_1`<br>0x140a55500 | 229 |
| `usePet` | `int` | `m_nUsePet` |  |  | `vfunc_1`<br>0x140a55500 | 230 |
| `globalNameTag` | `int` | `m_nGlobalNameTag` |  |  | `vfunc_1`<br>0x140a55500 | 231 |
| `useOptimalHide` | `int` | `m_nUseOptimalHide` |  |  | `vfunc_1`<br>0x140a55500 | 232 |
| `showHitEffect` | `int` | `m_nShowHitEffect` |  |  | `vfunc_1`<br>0x140a55500 | 233 |
| `applyCameraOption` | `int` | `m_nApplyCameraOption` |  |  | `vfunc_1`<br>0x140a55500 | 234 |
| `cameraExtraDistance` | `float` | `m_fCameraExtraDistance` |  |  | `vfunc_1`<br>0x140a55500 | 235 |
| `isNoSkipFrame` | `bool` | `m_bNoSkipFrame` |  |  | `vfunc_1`<br>0x140a55500 | 236 |
| `autoFindTaxiStation` | `int` | `m_nAutoFindTaxiStation` |  |  | `vfunc_1`<br>0x140a55500 | 237 |
| `mapEffectId` | `CString` | `m_strMapEffectId` |  |  | `vfunc_1`<br>0x140a55500 | 238 |
