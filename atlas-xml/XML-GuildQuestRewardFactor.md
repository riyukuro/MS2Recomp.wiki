# XML table `GuildQuestRewardFactor.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `GuildQuestRewardFactor.xml` |
| Source unit | `src/ms2/commonfiles/guilddef_2.cpp` |
| Loader | `LoadGuildQuestRewardFactor` (0x1404d6ac0) in `src/ms2/`<br>`commonfiles/guilddef_2.cpp` |
| Category | common |
| Attributes | 11 (5 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `level` | `unsigned`<br>`short` | `level` |  |  | `LoadGuildQuestRewardFactor`<br>0x1404d6ac0 | 590 |
| `guildExpFactor` | `?` | `guildExp` |  |  | `LoadGuildQuestRewardFactor`<br>0x1404d6ac0 | 591 |
| `userExpFactor` | `?` | `userExp` |  |  | `LoadGuildQuestRewardFactor`<br>0x1404d6ac0 | 592 |
| `guildFundFactor` | `?` | `guildFund` |  |  | `LoadGuildQuestRewardFactor`<br>0x1404d6ac0 | 593 |
| `userMesoFactor` | `?` | `userMeso` |  |  | `LoadGuildQuestRewardFactor`<br>0x1404d6ac0 | 594 |
| `GuildCoinFactor` | `?` | `guildCoin` |  |  | `LoadGuildQuestRewardFactor`<br>0x1404d6ac0 | 595 |

> 5 attribute(s) on this page have an unresolved C++ type (`?`). They are still listed with their XML name and output field.
