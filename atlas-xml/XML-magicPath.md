# XML table `./data/xml/table/magicPath.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `./data/xml/table/magicPath.xml` |
| Source unit | `src/ms2/client/ms2/magicdata.cpp` |
| Loader | `LoadMagicPath` (0x14145c4d0) in `src/ms2/client/ms2/`<br>`magicdata.cpp` |
| Category | client |
| Attributes | 23 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > type`
- `ms2 > type > move`

## Element `ms2 > type`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 319 |

## Element `ms2 > type > move`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fireNode` | `CString` | `m_strFireNode` | `(empty)` |  | `LoadMagicPath`<br>0x14145c4d0 | 325 |
| `direction` | `CString` | `strDirection` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 327 |
| `dirRotZDegree` | `float` | `m_fDirRotZ` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 331 |
| `lifeTime` | `float` | `m_fLifeTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 335 |
| `delayTime` | `float` | `m_fDelayTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 336 |
| `spawnTime` | `float` | `m_fSpawnTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 337 |
| `ignoreCancelAtSpawnTime` | `int` | `m_nIgnoreCancelAtSpawnTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 338 |
| `vel` | `float` | `m_fVelocity` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 339 |
| `distance` | `float` | `m_fDistance` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 340 |
| `nonTargetMoveDistance` | `float` | `m_fNonTargetMoveDistance` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 341 |
| `destroyTime` | `float` | `m_fDestroyTime` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 342 |
| `controlRate` | `float` | `m_fControlRate` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 343 |
| `lookAtType` | `int` | `m_nLookAtType` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 344 |
| `catmullrom` | `int` | `m_nCatmullRom` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 345 |
| `rotation` | `int` | `m_nRotation` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 346 |
| `traceTargetDuration` | `float` | `m_fTraceTargetDuration` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 347 |
| `explosionByDestroy` | `int` | `m_nExplosionByDestroy` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 348 |
| `traceTargetOffsetPos` | `int` | `m_nTraceTargetOffsetPos` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 349 |
| `ignorePhysxTestInitPosition` | `int` | `m_nIgnorePhysxTestInitPosition` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 350 |
| `piercingAttackInterval` | `unsigned` | `m_nPiercingAttackInterval` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 351 |
| `piercingAttackMaxTargetCount` | `unsigned`<br>`char` | `m_nPiercingAttackMaxTargetCount` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 352 |
| `moveEndHoldDuration` | `unsigned` | `m_nMoveEndHoldDuration` |  |  | `LoadMagicPath`<br>0x14145c4d0 | 353 |
