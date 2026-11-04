# XML unit achievedata

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/commonfiles/achievedata.cpp` |
| Loader | no single loader; readers: `LoadClient` (0x14015cff0) |
| Category | common |
| Attributes | 14 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `grade`
- `grade > reward`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `LoadClient`<br>0x14015cff0 | 1000 |
| `noticePercent` | `int` | `m_nNoticePercent` |  |  | `LoadClient`<br>0x14015cff0 | 1001 |
| `account` | `int` | `m_nAccount` |  |  | `LoadClient`<br>0x14015cff0 | 1002 |
| `feature` | `CStringW` | `m_strFeature` |  |  | `LoadClient`<br>0x14015cff0 | 1003 |
| `locale` | `CString` | `m_strLocale` |  |  | `LoadClient`<br>0x14015cff0 | 1004 |
| `locking` | `int` | `m_nLocking` |  |  | `LoadClient`<br>0x14015cff0 | 1005 |
| `contentsTag` | `CStringA` | `m_strContentsTag` |  |  | `LoadClient`<br>0x14015cff0 | 1006 |
| `categoryTag` | `CStringA` | `m_strCategoryTag` |  |  | `LoadClient`<br>0x14015cff0 | 1007 |
| `icon` | `CString` | `m_strIcon` | `(empty)` |  | `LoadClient`<br>0x14015cff0 | 1016 |

## Element `grade`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `value` | `int` | `m_nGrade` |  |  | `LoadClient`<br>0x14015cff0 | 1021 |

## Element `grade > reward`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `unsigned` | `m_reward.m_nCode` |  |  | `LoadClient`<br>0x14015cff0 | 1036 |
| `value` | `int` | `m_reward.m_nValue` |  |  | `LoadClient`<br>0x14015cff0 | 1037 |
| `subJobLevel` | `int` | `nSubJob` |  |  | `LoadClient`<br>0x14015cff0 | 1040 |
| `extra` | `CString` | `strExtra` |  |  | `LoadClient`<br>0x14015cff0 | 1046 |
