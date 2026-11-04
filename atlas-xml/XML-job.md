# XML table `job.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `job.xml` |
| Source unit | `src/ms2/commonfiles/jobtable.cpp` |
| Loader | `Load` (0x140644540) in `src/ms2/commonfiles/jobtable.cpp` |
| Category | common |
| Attributes | 25 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710` 0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160` 0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160` 0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160` 0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160` 0x14036e160 | 1071 |
| `skillID` | `unsigned` | `m_skillID` |  |  | `Load` 0x140643720 | 99 |
| `uiPosition` | `CPoint` | `m_uiPosition` |  |  | `Load` 0x140643720 | 100 |
| `uiHighlight` | `bool` | `m_uiHighlight` |  |  | `Load` 0x140643720 | 101 |
| `quickSlotPriority` | `unsigned` | `m_quickSlotPriority` |  |  | `Load` 0x140643720 | 102 |
| `jobLevel` | `int` | `m_jobLevel` |  |  | `Load` 0x140643720 | 103 |
| `subSkillIDs` | `std::vector<unsigned>` | `m_subSkillIDs` |  |  | `Load` 0x140643720 | 104 |
| `isLearn` | `bool` | `m_isLearn` |  |  | `Load` 0x140643720 | 105 |
| `requireLevel` | `std::vector<unsigned short>` | `m_requireLevel` |  |  | `Load` 0x140643720 | 106 |
| `requireSkillIDs` | `ATL::CAtlArray<unsigned>` | `m_requireSkillIDs` |  |  | `Load` 0x140643720 | 107 |
| `requireSkillLevels` | `ATL::CAtlArray<unsigned short>` | `m_requireSkillLevels` |  |  | `Load` 0x140643720 | 108 |
| `requireQuestID` | `unsigned` | `m_requireQuestID` |  |  | `Load` 0x140643720 | 109 |
| `jobGroupID` | `Unk_JobGroupID` | `m_jobGroupID` |  | `Unk_JobGroupID` (Unk_JobGroupID_None=0) | `Load` 0x140643a60 | 147 |
| `characterBGM` | `unsigned` | `m_characterBGM` |  |  | `Load` 0x140643a60 | 148 |
| `defaultWeaponSlot` | `int` | `m_defaultWeaponSlot` |  |  | `Load` 0x140643a60 | 149 |
| `startField` | `unsigned` | `m_startField` |  |  | `Load` 0x140643a60 | 150 |
| `characterVoice` | `CString` | `m_characterVoice` |  |  | `Load` 0x140643a60 | 151 |
| `startItems` | `std::vector<unsigned>` | `m_startItems` |  |  | `Load` 0x140643a60 | 152 |
| `subJob1` | `Unk_JobCode` | `m_subJob1` |  | `Unk_JobCode` (Unk_JobCode_None=0) | `Load` 0x140643a60 | 153 |
| `subJob2` | `Unk_JobCode` | `m_subJob2` |  | `Unk_JobCode` (Unk_JobCode_None=0) | `Load` 0x140643a60 | 154 |
| `maxLevel` | `unsigned short` | `nMaxLevel` |  |  | `Load` 0x140643a60 | 168 |
