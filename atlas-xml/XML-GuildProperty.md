# XML table `GuildProperty.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `GuildProperty.xml` |
| Source unit | `src/ms2/commonfiles/guilddef_2.cpp` |
| Loader | `LoadGuildProperty` (0x1404d5a50) in `src/ms2/commonfiles/`<br>`guilddef_2.cpp` |
| Category | common |
| Attributes | 24 (0 partial) |

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `locale` | `CString` | `strLocale` | `(empty)` |  | `FUN_14028f710`<br>0x14028f710 | 1048 |
| `feature` | `CStringW` | `strFeatureA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1058 |
| `feature` | `CStringW` | `strFeatureB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1059 |
| `locale` | `CStringW` | `strLocaleA` |  |  | `FUN_14036e160`<br>0x14036e160 | 1070 |
| `locale` | `CStringW` | `strLocaleB` |  |  | `FUN_14036e160`<br>0x14036e160 | 1071 |
| `level` | `int` | `f18` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 335 |
| `accumExp` | `int` | `f1c` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 336 |
| `capacity` | `int` | `f20` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 337 |
| `fundMax` | `int` | `f28` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 338 |
| `donationMax` | `int` | `f30` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 339 |
| `attendGuildExp` | `int` | `f34` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 340 |
| `winMiniGameGuildExp` | `int` | `f38` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 341 |
| `loseMiniGameGuildExp` | `int` | `f3c` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 342 |
| `raidGuildExp` | `void*` | `f40` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 343 |
| `attendGuildFund` | `int` | `f44` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 344 |
| `winMiniGameGuildFund` | `Unk_CMISTree<`<br>`257>` | `f48` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 345 |
| `loseMiniGameGuildFund` | `int` | `f4c` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 346 |
| `raidGuildFund` | `int` | `f50` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 347 |
| `attendUserExpFactor` | `float` | `f54` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 348 |
| `donationUserExpFactor` | `Unk_CMISTree<`<br>`258>` | `f58` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 349 |
| `attendGuildCoin` | `int` | `f5c` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 350 |
| `winMiniGameGuildCoin` | `int` | `f64` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 351 |
| `donateGuildCoin` | `ATL::`<br>`CAtlArray<`<br>`Unk_PayloadPtr<`<br>`CGuildStroageHistory>`<br>`>` | `f60` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 352 |
| `loseMiniGameGuildCoin` | `Unk_CMISTree<`<br>`256>` | `f68` |  |  | `FUN_1404d4990`<br>0x1404d4990 | 353 |
