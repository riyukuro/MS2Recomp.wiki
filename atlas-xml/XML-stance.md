# XML table `stance.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `stance.xml` |
| Source unit | `src/ms2/commonfiles/stanceleveldata.cpp` |
| Loader | `Load` (0x140829730) in `src/ms2/commonfiles/stanceleveldata.cpp` |
| Category | common |
| Attributes | 8 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `level` | `unsigned`<br>`short` | `m_nLevel` |  |  | `Load`<br>0x140829150 | 48 |
| `hitCount` | `unsigned` | `m_nHitCount` |  |  | `Load`<br>0x140829150 | 49 |
| `multiplyDamageRate` | `unsigned` | `m_nMultiplyDamageRate` |  |  | `Load`<br>0x140829150 | 50 |
| `maxAccDamageRate` | `unsigned` | `m_nMaxAccDamageRate` |  |  | `Load`<br>0x140829150 | 51 |
| `stanceAdditionalID` | `unsigned` | `m_nStanceAdditionalID` |  |  | `Load`<br>0x140829330 | 79 |
| `hitCountAdditinoalID` | `unsigned` | `m_nHitCountAdditionalID` |  |  | `Load`<br>0x140829330 | 80 |
| `damageSkillIDs` | `std::set<`<br>`unsigned>` | `m_damageSkillIDs` |  |  | `Load`<br>0x140829330 | 81 |
| `finishStanceSkillIDs` | `std::set<`<br>`unsigned>` | `m_finishStanceSkillIDs` |  |  | `Load`<br>0x140829330 | 82 |
