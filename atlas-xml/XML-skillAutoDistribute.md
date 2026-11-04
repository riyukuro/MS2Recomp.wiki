# XML table `skillAutoDistribute.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `skillAutoDistribute.xml` |
| Source unit | `src/ms2/client/ms2/uiskillbookautodistributedialog.cpp` |
| Loader | `LoadAutoDistribute` (0x140eccf50) in `src/ms2/client/ms2/`<br>`uiskillbookautodistributedialog.cpp` |
| Category | client |
| Attributes | 11 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > job`
- `skill`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CStringW` | `m_strName` |  |  | `LoadAutoDistribute`<br>0x140eccf50 | 1917 |
| `tooltip` | `CStringW` | `m_strTooltip` |  |  | `LoadAutoDistribute`<br>0x140eccf50 | 1918 |
| `subJobCode` | `Unk_JobCode` | `m_nSubJob` |  | `Unk_JobCode`<br>(Unk_JobCode_None=0) | `LoadAutoDistribute`<br>0x140eccf50 | 1919 |
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |

## Element `ms2 > job`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `Unk_JobGroupID` | `nJob` |  | `Unk_JobGroupID`<br>(Unk_JobGroupID_None=0) | `LoadAutoDistribute`<br>0x140eccf50 | 1907 |

## Element `skill`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadAutoDistribute`<br>0x140eccf50 | 1924 |
| `point` | `unsigned` | `nPoint` |  |  | `LoadAutoDistribute`<br>0x140eccf50 | 1925 |
