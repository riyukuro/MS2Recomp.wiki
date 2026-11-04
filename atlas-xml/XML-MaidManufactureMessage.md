# XML table `MaidManufactureMessage.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `MaidManufactureMessage.xml` |
| Source unit | `src/ms2/commonfiles/maid.cpp` |
| Loader | `Load` (0x14067f920) in `src/ms2/commonfiles/maid.cpp` |
| Category | common |
| Attributes | 29 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > Desc`
- `ms2 > Exp`
- `ms2 > Message`
- `ms2 > Property`

## Element `ms2 > Desc`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `MaidID` | `int` | `maidId` |  |  | `Load` 0x14067f320 | 485 |
| `Specialty` | `CStringW` | `specialty` |  |  | `Load` 0x14067f320 | 486 |
| `Title` | `CStringW` | `title` |  |  | `Load` 0x14067f320 | 487 |
| `Name` | `CStringW` | `name` |  |  | `Load` 0x14067f320 | 488 |
| `BirthDay` | `CStringW` | `birthDay` |  |  | `Load` 0x14067f320 | 489 |
| `Constellation` | `CStringW` | `constellation` |  |  | `Load` 0x14067f320 | 490 |
| `Height` | `CStringW` | `height` |  |  | `Load` 0x14067f320 | 491 |
| `Weight` | `unsigned` | `weight` |  |  | `Load` 0x14067f320 | 492 |
| `SpecialDetail` | `CStringW` | `specialDetail` |  |  | `Load` 0x14067f320 | 493 |
| `Like` | `CStringW` | `like` |  |  | `Load` 0x14067f320 | 494 |
| `Hate` | `CStringW` | `hate` |  |  | `Load` 0x14067f320 | 495 |
| `Hobby` | `CStringW` | `hobby` |  |  | `Load` 0x14067f320 | 496 |
| `OwnerName` | `CStringW` | `ownerName` |  |  | `Load` 0x14067f320 | 497 |
| `BelongTo` | `CStringW` | `belongTo` |  |  | `Load` 0x14067f320 | 498 |
| `SpecialTitle` | `CStringW` | `specialTitle` |  |  | `Load` 0x14067f320 | 499 |
| `Background` | `CStringW` | `background` |  |  | `Load` 0x14067f320 | 500 |

## Element `ms2 > Exp`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `Level` | `int` | `nLevel` |  |  | `Load` 0x14067eab0 | 375 |
| `Exp` | `int` | `nExp` |  |  | `Load` 0x14067eab0 | 376 |

## Element `ms2 > Message`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `MaidID` | `int` | `maidId` |  |  | `Load` 0x14067f920 | 549 |
| `SelectItem` | `CStringW` | `selectItem` |  |  | `Load` 0x14067f920 | 550 |
| `CraftRequest` | `CStringW` | `craftRequest` |  |  | `Load` 0x14067f920 | 552 |
| `CraftCancel` | `CStringW` | `craftCancel` |  |  | `Load` 0x14067f920 | 554 |
| `RecieveItem` | `CStringW` | `receiveItem` |  |  | `Load` 0x14067f920 | 556 |
| `RecieveJackpot` | `CStringW` | `receiveJackpot` |  |  | `Load` 0x14067f920 | 558 |
| `NotEnoughIgd` | `CStringW` | `notEnoughIgd` |  |  | `Load` 0x14067f920 | 560 |
| `Expired` | `CStringW` | `expired` |  |  | `Load` 0x14067f920 | 562 |

## Element `ms2 > Property`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `MaidID` | `int` | `maidId` |  |  | `Load` 0x14067ee90 | 435 |
| `RecipeGroupID` | `int` | `recipeGroupId` |  |  | `Load` 0x14067ee90 | 436 |
| `NPCID` | `unsigned` | `npcId` |  |  | `Load` 0x14067ee90 | 437 |
