# XML table `QuestMaskPortal.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `QuestMaskPortal.xml` |
| Source unit | `src/ms2/commonfiles/questmasktable.cpp` |
| Loader | `Load` (0x1407649d0) in `src/ms2/commonfiles/questmasktable.cpp` |
| Category | common |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > field`
- `ms2 > field > key`
- `ms2 > field > key > mask`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > field`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `fieldID` | `int` | `nFieldId` |  |  | `LoadFile`<br>0x140765080 | 330 |

## Element `ms2 > field > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nKey` |  |  | `LoadFile`<br>0x140765080 | 343 |
| `enableInMask` | `int` | `m_nEnable` |  |  | `LoadFile`<br>0x140765080 | 348 |

## Element `ms2 > field > key > mask`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `startQuestID` | `__int64` | `range.a` |  |  | `LoadFile`<br>0x140765080 | 355 |
| `endQuestID` | `__int64` | `range.b` |  |  | `LoadFile`<br>0x140765080 | 357 |
