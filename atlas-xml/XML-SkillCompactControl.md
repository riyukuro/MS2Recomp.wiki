# XML table `./data/xml/table/SkillCompactControl.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `./data/xml/table/SkillCompactControl.xml` |
| Source unit | `src/ms2/commonfiles/skillcompactcontroltable.cpp` |
| Loader | `Load` (0x140dca800) in `src/ms2/commonfiles/`<br>`skillcompactcontroltable.cpp` |
| Category | common |
| Attributes | 5 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > job`
- `ms2 > job > skill`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |

## Element `ms2 > job`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `Unk_CcJob` | `nCode` |  | `Unk_CcJob`<br>(Unk_CcJob_None=0) | `Load`<br>0x140dca800 | 119 |
| `baseSP` | `__int64` | `nBaseSP` |  |  | `Load`<br>0x140dca800 | 121 |

## Element `ms2 > job > skill`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nSkillId` |  |  | `Load`<br>0x140dca800 | 127 |
| `repeatCount` | `unsigned` | `m_nRepeatCount` |  |  | `Load`<br>0x140dca800 | 128 |
