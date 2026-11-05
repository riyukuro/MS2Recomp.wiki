# XML table `arcadeGameRecord.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `arcadeGameRecord.xml` |
| Source unit | `src/ms2/commonfiles/arcademaindata.cpp` |
| Loader | `LoadRecord` (0x1401a35d0) in `src/ms2/commonfiles/`<br>`arcademaindata.cpp` |
| Category | common |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > arcadeGame`
- `ms2 > arcadeGame > rank`
- `ms2 > key`

## Element `ms2 > arcadeGame`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nArcadeId` |  |  | `LoadRecord`<br>0x1401a35d0 | 185 |

## Element `ms2 > arcadeGame > rank`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `npcID` | `unsigned` | `nNpcId` |  |  | `LoadRecord`<br>0x1401a35d0 | 193 |
| `score` | `int` | `record.first` |  |  | `LoadRecord`<br>0x1401a35d0 | 194 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1064 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1065 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1100 |
