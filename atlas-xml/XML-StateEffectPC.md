# XML table `StateEffectPC.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `StateEffectPC.xml` |
| Source unit | `src/ms2/client/ms2/stateeffectmgr.cpp` |
| Loader | `Load` (0x140c9f8f0) in `src/ms2/client/ms2/stateeffectmgr.cpp` |
| Category | client |
| Attributes | 4 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > StateEffect > Info`

## Element `ms2 > StateEffect > Info`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `emotionSkillID` | `int` | `data.m_nEmotionSkillId` |  |  | `LoadXml`<br>0x140c9fc90 | 192 |
| `setID` | `int` | `data.m_nSetId` |  |  | `LoadXml`<br>0x140c9fc90 | 193 |
| `skillID` | `int` | `data.m_nSkillId` |  |  | `LoadXml`<br>0x140c9fc90 | 194 |
| `gender` | `int` | `data.m_nGender` |  |  | `LoadXml`<br>0x140c9fc90 | 195 |
