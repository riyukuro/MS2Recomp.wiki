# XML file pattern `./Data/Xml/Riding/%08d.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `./Data/Xml/Riding/%08d.xml` |
| Source unit | `src/ms2/unnamed/unit_140781d80_ridingtable.cpp` |
| Loader | `LoadRiding` (0x140784a20) in `src/ms2/unnamed/`<br>`unit_140781d80_ridingtable.cpp`; `LoadRidingEffectDummy`<br>(0x140784de0) in `src/ms2/unnamed/unit_140781d80_ridingtable.cpp` |
| Category | unnamed |
| Attributes | 34 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `basic`
- `collision`
- `ms2 > effectdummy > dummy`
- `shadow`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `passengerid` | `int` | `m_nPassengerId` |  |  | `FUN_140782110`<br>0x140782110 | 173 |
| `nameTagOffsetY` | `float` | `m_fNameTagOffsetY` |  |  | `FUN_140782110`<br>0x140782110 | 174 |
| `hpBarOffsetY` | `float` | `m_fHpBarOffsetY` |  |  | `FUN_140782110`<br>0x140782110 | 175 |
| `nameTagHide` | `int` | `m_nNameTagHide` |  |  | `FUN_140782110`<br>0x140782110 | 176 |
| `useRidingNavi` | `int` | `m_nUseRidingNavi` |  |  | `FUN_140782110`<br>0x140782110 | 177 |

## Element `basic`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 345 |
| `pID` | `int` | `m_nParentId` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 346 |
| `kfm` | `CString` | `m_strKfm` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 348 |
| `kfm2` | `CString` | `m_strKfm2` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 349 |
| `nif` | `CString` | `m_strNif` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 350 |
| `scale` | `float` | `m_fScale` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 351 |
| `hideRider` | `int` | `m_nHideRider` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 352 |
| `battleLife` | `int` | `m_nBattleLife` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 354 |
| `enableRideOffUI` | `int` | `m_nEnableRideOffUI` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 355 |
| `useRidingUI` | `int` | `m_nUseRidingUI` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 356 |
| `skillSetID` | `int` | `m_nSkillSetId` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 357 |
| `showRideeNameTag` | `int` | `m_nShowRideeNameTag` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 358 |
| `disablePickUp` | `int` | `m_nDisablePickUp` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 359 |
| `disableHideOnBush` | `int` | `m_nDisableHideOnBush` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 360 |
| `rideSummonCastTime` | `float` | `m_fSummonCastTime` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 361 |
| `walkSpeed` | `float` | `m_fWalkSpeed` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 363 |
| `runSpeed` | `float` | `m_fRunSpeed` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 364 |
| `runXSpeed` | `float` | `m_fRunXSpeed` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 365 |
| `swimSpeed` | `float` | `m_fSwimSpeed` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 366 |
| `enableSwim` | `int` | `m_nEnableSwim` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 367 |
| `runXConsumeEp` | `__int64` | `m_nRunXConsumeEp` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 374 |
| `fallDamageDown` | `int` | `m_nFallDamageDown` |  |  | `FUN_140782fb0`<br>0x140782fb0 | 375 |

## Element `collision`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `width` | `float` | `m_fWidth` |  |  | `FUN_140783800`<br>0x140783800 | 428 |
| `height` | `float` | `m_fHeight` |  |  | `FUN_140783800`<br>0x140783800 | 429 |
| `depth` | `float` | `m_fDepth` |  |  | `FUN_140783800`<br>0x140783800 | 430 |
| `physic` | `bool` | `m_bPhysic` |  |  | `FUN_140783800`<br>0x140783800 | 431 |

## Element `ms2 > effectdummy > dummy`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CString` | `strName` |  |  | `LoadRidingEffectDummy`<br>0x140784de0 | 812 |

## Element `shadow`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `scale` | `float` | `m_fScale` |  |  | `FUN_140783980`<br>0x140783980 | 470 |
