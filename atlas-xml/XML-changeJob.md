# XML table `changeJob.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `changeJob.xml` |
| Source unit | `src/ms2/commonfiles/changejobtable.cpp` |
| Loader | `Load` (0x1401d6550) in `src/ms2/commonfiles/changejobtable.cpp` |
| Category | common |
| Attributes | 15 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`
- `ms2 > subjob`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `CString` | `strId` |  |  | `FUN_141813f10`<br>0x141813f10 | 1069 |
| `name` | `CStringW` | `strText` |  |  | `FUN_141813f10`<br>0x141813f10 | 1070 |
| `id` | `int` | `nId` |  |  | `FUN_141814310`<br>0x141814310 | 1105 |

## Element `ms2 > subjob`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `feature` | `CStringW` | `strFeature` |  |  | `Load`<br>0x1401d6550 | 80 |
| `subJobCode` | `int` | `nValue` |  |  | `Load`<br>0x1401d6550 | 85 |
| `changeSubJobCode` | `int` | `nValue` |  |  | `Load`<br>0x1401d6550 | 87 |
| `startquestid` | `int` | `nValue` |  |  | `Load`<br>0x1401d6550 | 89 |
| `endquestid` | `int` | `nValue` |  |  | `Load`<br>0x1401d6550 | 91 |
| `movie` | `CStringA` | `m_strMovie` |  |  | `Load`<br>0x1401d6550 | 94 |
| `desc` | `int` | `nStringId` |  |  | `Load`<br>0x1401d6550 | 96 |
| `skilldesc1` | `int` | `nStringId` |  |  | `Load`<br>0x1401d6550 | 98 |
| `skilldesc2` | `int` | `nStringId` |  |  | `Load`<br>0x1401d6550 | 100 |
| `skillID1` | `CString` | `strSkills1` |  |  | `Load`<br>0x1401d6550 | 104 |
| `skillID2` | `CString` | `strSkills2` |  |  | `Load`<br>0x1401d6550 | 112 |
