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
| `level` | `unsigned short` | `m_nLevel` |  |  | `Load` 0x140829150 | 48 |
| `hitCount` | `unsigned` | `m_nHitCount` |  |  | `Load` 0x140829150 | 49 |
| `multiplyDamageRate` | `unsigned` | `m_nMultiplyDamageRate` |  |  | `Load` 0x140829150 | 50 |
| `maxAccDamageRate` | `unsigned` | `m_nMaxAccDamageRate` |  |  | `Load` 0x140829150 | 51 |
| `stanceAdditionalID` | `unsigned` | `m_nStanceAdditionalID` |  |  | `Load` 0x140829330 | 79 |
| `hitCountAdditinoalID` | `unsigned` | `m_nHitCountAdditionalID` |  |  | `Load` 0x140829330 | 80 |
| `damageSkillIDs` | `std::set<unsigned>` | `m_damageSkillIDs` |  |  | `Load` 0x140829330 | 81 |
| `finishStanceSkillIDs` | `std::set<unsigned>` | `m_finishStanceSkillIDs` |  |  | `Load` 0x140829330 | 82 |
