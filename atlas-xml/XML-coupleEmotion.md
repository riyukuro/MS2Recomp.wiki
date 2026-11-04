# XML table `coupleEmotion.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `coupleEmotion.xml` |
| Source unit | `src/ms2/commonfiles/coupleemotiontable.cpp` |
| Loader | `Load` (0x1402c6f50) in `src/ms2/commonfiles/`<br>`coupleemotiontable.cpp` |
| Category | common |
| Attributes | 10 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > coupleEmotion`

## Element `ms2 > coupleEmotion`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `animationDiffGender_female` | `CString` | `str` | `(empty)` |  | `Load`<br>0x1402c6f50 | 131 |
| `animationDiffGender_male` | `CString` | `str` | `(empty)` |  | `Load`<br>0x1402c6f50 | 136 |
| `animationDiffGender_pathNif` | `CString` | `str` | `(empty)` |  | `Load`<br>0x1402c6f50 | 141 |
| `animationSame`<br>`GenderMale_re`<br>`questUser` | `CString` | `str` | `(empty)` |  | `Load`<br>0x1402c6f50 | 152 |
| `animationSameGenderMale_targetUser` | `CString` | `str` | `(empty)` |  | `Load`<br>0x1402c6f50 | 157 |
| `animationSameGenderMale_pathNif` | `CString` | `str` | `(empty)` |  | `Load`<br>0x1402c6f50 | 162 |
| `animationSame`<br>`GenderFemale_`<br>`requestUser` | `CString` | `str` | `(empty)` |  | `Load`<br>0x1402c6f50 | 173 |
| `animationSame`<br>`GenderFemale_`<br>`targetUser` | `CString` | `str` | `(empty)` |  | `Load`<br>0x1402c6f50 | 178 |
| `animationSameGenderFemale_pathNif` | `CString` | `str` | `(empty)` |  | `Load`<br>0x1402c6f50 | 183 |
| `teleport_effect` | `CString` | `m_strTeleportEffect` |  |  | `Load`<br>0x1402c6f50 | 191 |
