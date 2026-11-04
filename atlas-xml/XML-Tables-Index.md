# XML data table atlas

Schema of the client's TinyXML data tables, extracted from the decompiled `src/` tree. Each page is one data file (or one source unit whose path is passed in from elsewhere). See also [XML Enums](XML-Enums) for the recovered enum value lists.

Attribute rows are per reader call, so a schema shared by several variants of one table (for example `shop_*_info.xml` vs `shop_game.xml`) is repeated on each variant page. `(path passed in)` means the unit builds the file name at run time and no literal `.xml` name is visible in that unit.

## Overview

| Tables | Attributes | Fully typed | Partial | Enums with values |
|---:|---:|---:|---:|---:|
369 | 6008 | 5911 | 97 | 27

## Tables

The source unit and reader addresses of each table are on its page.

| Table | File | Loader | Attributes |
|---|---|---|---:|
| [pattern _08d__<br>objectdata](XML-pattern-_08d__objectdata) | `%08d.xml` | `FUN_140704ec0` | 53 |
| [pattern _s_d__<br>uimessenger](XML-pattern-_s_d__uimessenger) | `%s%d.xml` | `FUN_141a26a00,`<br>`FUN_141a27570` | 39 (1 partial) |
| [pattern _08d__<br>camera](XML-pattern-_08d__camera) | `%s/%08d.xml` | `LoadMapLocalTargetCamera,`<br>`LoadMapCamera` | 18 |
| [pattern _08u__<br>emotiondata](XML-pattern-_08u__emotiondata) | `%s/%08u.xml` | `ReadEmotionGroup` | 17 |
| [unit_<br>actioncameradata](XML-unit_actioncameradata) | `(path passed in)` | `readers: Load` | 1 |
| [unit_<br>actioncontainer](XML-unit_actioncontainer) | `(path passed in)` | `readers: LoadXml,`<br>`Create` | 2 |
| [unit_<br>afterimageeffectparam](XML-unit_afterimageeffectparam) | `(path passed in)` | `readers: vfunc_1` | 6 |
| [unit_<br>beameffectparam](XML-unit_beameffectparam) | `(path passed in)` | `readers: vfunc_1` | 3 |
| [unit_<br>cameramoveeffectparam](XML-unit_cameramoveeffectparam) | `(path passed in)` | `readers: vfunc_1` | 5 |
| [unit_<br>chaoslighttransitiondata](XML-unit_chaoslighttransitiondata) | `(path passed in)` | `readers: vfunc_1` | 10 |
| [unit_<br>decoeditservice](XML-unit_decoeditservice) | `(path passed in)` | `readers: LoadXml` | 2 |
| [unit_effectdummy](XML-unit_effectdummy) | `(path passed in)` | `readers: Parse` | 7 |
| [unit_effectservice](XML-unit_effectservice) | `(path passed in)` | `readers: vfunc_1` | 10 |
| [unit_fielddatacli](XML-unit_fielddatacli) | `(path passed in)` | `readers: vfunc_1` | 42 |
| [unit_<br>fogeffectparam](XML-unit_fogeffectparam) | `(path passed in)` | `readers: vfunc_1` | 2 |
| [unit_gameeventcli](XML-unit_gameeventcli) | `(path passed in)` | `readers: Load` | 6 |
| [unit_<br>gameobjecteffectnifctx](XML-unit_gameobjecteffectnifctx) | `(path passed in)` | `readers: LoadXml` | 5 |
| [unit_<br>gaussianblureffectparam](XML-unit_gaussianblureffectparam) | `(path passed in)` | `readers: vfunc_1` | 2 |
| [unit_<br>groundeffectdata](XML-unit_groundeffectdata) | `(path passed in)` | `readers: Load` | 1 |
| [unit_guideaction](XML-unit_guideaction) | `(path passed in)` | `readers: vfunc_2,`<br>`ReadValueList` | 38 |
| [unit_guideentity_9](XML-unit_guideentity_9) | `(path passed in)` | `readers: vfunc_2,`<br>`Load` | 8 |
| [unit_<br>instrumentmanager](XML-unit_instrumentmanager) | `(path passed in)` | `readers: ?` | 1 (1 partial) |
| [unit_<br>interactobject](XML-unit_interactobject) | `(path passed in)` | `readers:`<br>`FUN_141400800` | 4 |
| [unit_<br>lighteffectparam](XML-unit_lighteffectparam) | `(path passed in)` | `readers: vfunc_1` | 12 (2 partial) |
| [unit_<br>lightningeffectparam](XML-unit_lightningeffectparam) | `(path passed in)` | `readers: vfunc_1` | 8 |
| [unit_<br>monochromeeffectparam](XML-unit_monochromeeffectparam) | `(path passed in)` | `readers: vfunc_1` | 2 |
| [unit_<br>nifeffectparam](XML-unit_nifeffectparam) | `(path passed in)` | `readers: vfunc_1` | 28 (4 partial) |
| [unit_npcdatacli](XML-unit_npcdatacli) | `(path passed in)` | `readers: LoadXml` | 17 |
| [unit_<br>posteffectparam](XML-unit_posteffectparam) | `(path passed in)` | `readers: vfunc_1` | 4 |
| [unit_<br>postshimmerrenderstep](XML-unit_postshimmerrenderstep) | `(path passed in)` | `readers: vfunc_1` | 5 |
| [unit_<br>radialblureffectparam](XML-unit_radialblureffectparam) | `(path passed in)` | `readers: vfunc_1` | 2 |
| [unit_<br>ribboneffectparam](XML-unit_ribboneffectparam) | `(path passed in)` | `readers: vfunc_1` | 4 |
| [unit_<br>screenmaskingeffectparam](XML-unit_screenmaskingeffectparam) | `(path passed in)` | `readers: vfunc_1` | 3 |
| [unit_scripttable](XML-unit_scripttable) | `(path passed in)` | `readers: Load` | 2 |
| [unit_soundeventmgr](XML-unit_soundeventmgr) | `(path passed in)` | `readers: vfunc_1,`<br>`FUN_141776330,`<br>`FUN_1417764c0` | 12 |
| [unit_<br>soundmusiceffectparam](XML-unit_soundmusiceffectparam) | `(path passed in)` | `readers: vfunc_1` | 6 |
| [unit_<br>statuseffectparam](XML-unit_statuseffectparam) | `(path passed in)` | `readers: vfunc_1` | 1 |
| [unit_stringtable](XML-unit_stringtable) | `(path passed in)` | `readers:`<br>`LoadDescEntries,`<br>`FUN_141815b30,`<br>`FUN_141814a20` | 4 |
| [unit_<br>swoosheffectparam](XML-unit_swoosheffectparam) | `(path passed in)` | `readers: vfunc_1` | 7 |
| [unit_<br>textureoverrideeffectparam](XML-unit_textureoverrideeffectparam) | `(path passed in)` | `readers: vfunc_1` | 1 |
| [unit_<br>transitioneffectparam](XML-unit_transitioneffectparam) | `(path passed in)` | `readers:`<br>`FUN_14185f0b0` | 1 |
| [unit_<br>triggeractioncli](XML-unit_triggeractioncli) | `(path passed in)` | `readers: vfunc_2,`<br>`Create, Load ...` | 8 |
| [unit_triggercli](XML-unit_triggercli) | `(path passed in)` | `readers: LoadState` | 1 |
| [unit_<br>uiachievedialog](XML-unit_uiachievedialog) | `(path passed in)` | `readers: vfunc_54` | 1 |
| [unit_<br>uiarcademaindialog](XML-unit_uiarcademaindialog) | `(path passed in)` | `readers:`<br>`FUN_140ef80f0` | 4 |
| [unit_uicommon](XML-unit_uicommon) | `(path passed in)` | `readers:`<br>`FUN_141901660` | 3 |
| [unit_<br>uidebugguidedialog](XML-unit_uidebugguidedialog) | `(path passed in)` | `readers: Read` | 8 |
| [unit_<br>uidungeoncategory](XML-unit_uidungeoncategory) | `(path passed in)` | `readers: vfunc_54` | 1 |
| [unit_<br>uigroupmessenger](XML-unit_uigroupmessenger) | `(path passed in)` | `readers: vfunc_54` | 13 |
| [unit_<br>uimaidrecipelistdialog](XML-unit_uimaidrecipelistdialog) | `(path passed in)` | `readers:`<br>`FUN_1412e1bd0,`<br>`FUN_1412dffb0,`<br>`FUN_1412dfc40` | 9 |
| [unit_<br>uimainplayerinfo](XML-unit_uimainplayerinfo) | `(path passed in)` | `readers: vfunc_54` | 2 |
| [unit_<br>uimeratmarketdialog](XML-unit_uimeratmarketdialog) | `(path passed in)` | `readers:`<br>`LoadSampleScore` | 1 |
| [unit_uimessenger](XML-unit_uimessenger) | `(path passed in)` | `readers: vfunc_54` | 7 |
| [unit_<br>uisnowmaneventdialog](XML-unit_uisnowmaneventdialog) | `(path passed in)` | `readers:`<br>`FUN_140e96a90` | 3 |
| [unit_<br>vibrateeffectparam](XML-unit_vibrateeffectparam) | `(path passed in)` | `readers: vfunc_1` | 4 |
| [unit_<br>weathereffectparam](XML-unit_weathereffectparam) | `(path passed in)` | `readers: vfunc_1` | 1 |
| [unit_webguide](XML-unit_webguide) | `(path passed in)` | `readers: LoadXml` | 2 |
| [unit_<br>weddingmanager](XML-unit_weddingmanager) | `(path passed in)` | `readers:`<br>`ReadTicketMail` | 6 |
| [unit_achievedata](XML-unit_achievedata) | `(path passed in)` | `readers:`<br>`LoadClient` | 14 |
| [unit_<br>additionalactionadditional](XML-unit_additionalactionadditional) | `(path passed in)` | `readers: Load,`<br>`LoadCondition,`<br>`LoadOverlapKeepEffect` | 238 |
| [unit_<br>blackmarketitemoption](XML-unit_blackmarketitemoption) | `(path passed in)` | `readers: Load,`<br>`ReadTabs` | 11 |
| [unit_<br>characterdecaldata](XML-unit_characterdecaldata) | `(path passed in)` | `readers:`<br>`FUN_1401e4090` | 1 |
| [unit_commonstruct_<br>wa](XML-unit_commonstruct_wa) | `(path passed in)` | `readers: vfunc_2` | 3 |
| [unit_conditionutil](XML-unit_conditionutil) | `(path passed in)` | `readers: Load` | 6 |
| [unit_dungeonmatch](XML-unit_dungeonmatch) | `(path passed in)` | `readers: Load` | 6 |
| [unit_<br>dungeonmissiondata](XML-unit_dungeonmissiondata) | `(path passed in)` | `readers: Load,`<br>`Create` | 19 |
| [unit_<br>dungeonrewardcoupon](XML-unit_dungeonrewardcoupon) | `(path passed in)` | `readers: Load,`<br>`ReadValueList` | 5 |
| [unit_<br>dungeonroomshutdowncontext](XML-unit_dungeonroomshutdowncontext) | `(path passed in)` | `readers:`<br>`FUN_140343eb0` | 1 |
| [unit_gameevent](XML-unit_gameevent) | `(path passed in)` | `readers: vfunc_2,`<br>`FUN_1403c31c0,`<br>`ReadRpsData ...` | 76 |
| [unit_gameeventbase](XML-unit_gameeventbase) | `(path passed in)` | `readers: LoadXml` | 9 |
| [unit_<br>gameeventcontext](XML-unit_gameeventcontext) | `(path passed in)` | `readers: Load,`<br>`LoadRewards,`<br>`LoadDance ...` | 51 |
| [unit_guilddef_2](XML-unit_guilddef_2) | `(path passed in)` | `readers:`<br>`FUN_1404d54e0` | 5 |
| [unit_<br>itemdatastruct](XML-unit_itemdatastruct) | `(path passed in)` | `readers: Load,`<br>`LoadXml,`<br>`LoadElement ...` | 167 |
| [unit_itemdatatable](XML-unit_itemdatatable) | `(path passed in)` | `readers:`<br>`LoadModelFile,`<br>`LoadItemFile` | 2 |
| [unit_itemgift](XML-unit_itemgift) | `(path passed in)` | `readers: vfunc_4` | 3 |
| [unit_<br>itemoptiondata_2](XML-unit_itemoptiondata_2) | `(path passed in)` | `readers:`<br>`FUN_1405d2590,`<br>`Load` | 9 |
| [unit_mailtextutil](XML-unit_mailtextutil) | `(path passed in)` | `readers: Load` | 4 |
| [unit_<br>meratmarketbasketinfo](XML-unit_meratmarketbasketinfo) | `(path passed in)` | `readers: LoadXml,`<br>`LoadUgcXml,`<br>`FUN_1406a4b50` | 15 |
| [unit_npcdata](XML-unit_npcdata) | `(path passed in)` | `readers: Load,`<br>`LoadXml` | 106 |
| [unit_npcshopdata](XML-unit_npcshopdata) | `(path passed in)` | `readers: Read, ?,`<br>`FUN_1406e4fa0` | 12 (4 partial) |
| [unit_reactordata](XML-unit_reactordata) | `(path passed in)` | `readers:`<br>`FUN_14076a1e0` | 1 |
| [unit_scriptcontent](XML-unit_scriptcontent) | `(path passed in)` | `readers: vfunc_2,`<br>`LoadXml` | 21 |
| [unit_setiteminfo](XML-unit_setiteminfo) | `(path passed in)` | `readers: Load` | 4 |
| [unit_<br>setitemoptionpart](XML-unit_setitemoptionpart) | `(path passed in)` | `readers: Load` | 6 |
| [unit_<br>shopcategorytable](XML-unit_shopcategorytable) | `(path passed in)` | `readers: Load,`<br>`LoadCategories,`<br>`LoadTabs` | 13 |
| [unit_<br>skillattackdata](XML-unit_skillattackdata) | `(path passed in)` | `readers: Load` | 70 |
| [unit_<br>skillleveldata](XML-unit_skillleveldata) | `(path passed in)` | `readers: Load,`<br>`LoadElement` | 107 |
| [unit_<br>skilloverlapcompare](XML-unit_skilloverlapcompare) | `(path passed in)` | `readers:`<br>`FUN_1407e5e70` | 1 |
| [unit_<br>systemmailcontent](XML-unit_systemmailcontent) | `(path passed in)` | `readers:`<br>`FUN_140851c40` | 4 |
| [unit_talkscript](XML-unit_talkscript) | `(path passed in)` | `readers:`<br>`FUN_140859160,`<br>`FUN_140857f20,`<br>`FUN_140858440` | 13 |
| [unit_<br>ugccubecategorytable](XML-unit_ugccubecategorytable) | `(path passed in)` | `readers: ReadTab,`<br>`LoadMenus` | 9 |
| [unit_<br>ugcdesigntable](XML-unit_ugcdesigntable) | `(path passed in)` | `readers: Parse,`<br>`Reload` | 12 |
| [unit_ugcmapdata_2](XML-unit_ugcmapdata_2) | `(path passed in)` | `readers: ?` | 30 (16 partial) |
| [unit_<br>nigfxlocalizemanager](XML-unit_nigfxlocalizemanager) | `(path passed in)` | `readers:`<br>`ParseStringXml` | 2 |
| [unit_uialignwidget](XML-unit_uialignwidget) | `(path passed in)` | `readers:`<br>`FUN_1422e6960` | 4 |
| [unit_<br>worldmapmanager](XML-unit_worldmapmanager) | `(path passed in)` | `readers:`<br>`LoadWorldMapFiles` | 12 |
| [unit_unit_<br>140266860_<br>sharedptredrecords](XML-unit_unit_140266860_sharedptredrecords) | `(path passed in)` | `readers:`<br>`FUN_140266aa0` | 1 |
| [unit_unit_<br>140269c30_<br>shopmailpricevalue](XML-unit_unit_140269c30_shopmailpricevalue) | `(path passed in)` | `readers: LoadXml` | 2 |
| [unit_unit_<br>14072bdc0_<br>instrumenttable](XML-unit_unit_14072bdc0_instrumenttable) | `(path passed in)` | `readers: ?` | 19 |
| [unit_unit_<br>1408001f0_<br>skillrangeandtarget](XML-unit_unit_1408001f0_skillrangeandtarget) | `(path passed in)` | `readers: Load,`<br>`LoadElement` | 21 |
| [unit_unit_<br>1408d5040_<br>usereventcoreloader](XML-unit_unit_1408d5040_usereventcoreloader) | `(path passed in)` | `readers:`<br>`FUN_1408d5040` | 10 |
| [unit_unit_<br>140dfef30_<br>ugcoxevent](XML-unit_unit_140dfef30_ugcoxevent) | `(path passed in)` | `readers:`<br>`FUN_140e01f10` | 1 |
| [unit_unit_<br>140e3efd0_<br>uiadpushdialog](XML-unit_unit_140e3efd0_uiadpushdialog) | `(path passed in)` | `readers: vfunc_4,`<br>`vfunc_5` | 4 |
| [unit_unit_<br>1413a6010](XML-unit_unit_1413a6010) | `(path passed in)` | `readers: vfunc_2` | 4 |
| [unit_unit_<br>1413a6580](XML-unit_unit_1413a6580) | `(path passed in)` | `readers: vfunc_2` | 1 |
| [unit_unit_<br>1413a6e30](XML-unit_unit_1413a6e30) | `(path passed in)` | `readers: vfunc_2` | 2 |
| [unit_unit_<br>1413a8370](XML-unit_unit_1413a8370) | `(path passed in)` | `readers: vfunc_2` | 12 |
| [unit_unit_<br>1413a9a50](XML-unit_unit_1413a9a50) | `(path passed in)` | `readers: vfunc_2` | 2 |
| [unit_unit_<br>1413a9df0](XML-unit_unit_1413a9df0) | `(path passed in)` | `readers: vfunc_2` | 14 |
| [unit_unit_<br>1413a9df0_2](XML-unit_unit_1413a9df0_2) | `(path passed in)` | `readers: vfunc_2` | 9 |
| [unit_unit_<br>141851ba0](XML-unit_unit_141851ba0) | `(path passed in)` | `readers:`<br>`FUN_141851db0` | 4 |
| [pattern _s__<br>ugcmappackageinfo](XML-pattern-_s__ugcmappackageinfo) | `./Data/Xml/`<br>`ExportedUGCMap/`<br>`%s.xml` | `LoadExportedUGCMap` | 6 |
| [pattern _s__<br>fielddatacli](XML-pattern-_s__fielddatacli) | `./Data/Xml/`<br>`MapXblock/%s.xml` | `LoadXBlock` | 21 |
| [pattern _08d__<br>unit_140781d80_<br>ridingtable](XML-pattern-_08d__unit_140781d80_ridingtable) | `./Data/Xml/`<br>`Riding/%08d.xml` | `LoadRiding,`<br>`LoadRidingEffectDummy` | 34 |
| [benchmark](XML-benchmark) | `./Data/Xml/`<br>`Table/`<br>`benchmark.xml` | `FUN_1412438f0` | 5 |
| [benchmarkOption](XML-benchmarkOption) | `./Data/Xml/`<br>`Table/`<br>`benchmarkOption.xml` | `FUN_1412438f0` | 5 |
| [DefaultKey](XML-DefaultKey) | `./Data/Xml/`<br>`Table/default/`<br>`DefaultKey.xml` | `OnKeyTable` | 5 |
| [DefaultPSKey](XML-DefaultPSKey) | `./Data/Xml/`<br>`Table/default/`<br>`DefaultPSKey.xml` | `OnKeyTable` | 5 |
| [DefaultXboxKey](XML-DefaultXboxKey) | `./Data/Xml/`<br>`Table/default/`<br>`DefaultXboxKey.xml` | `OnKeyTable` | 5 |
| [fieldData](XML-fieldData) | `./Data/Xml/`<br>`Table/`<br>`fieldData.xml` | `FUN_1418226b0,`<br>`LoadFieldData` | 81 (5 partial) |
| [pattern<br>FieldMetaData__<br>tableexporter](XML-pattern-FieldMetaData__tableexporter) | `./Data/Xml/`<br>`Table/{0}/`<br>`FieldMetaData.xml` | `FUN_1418226b0` | 81 (5 partial) |
| [customize](XML-customize) | `./data/xml/`<br>`camera/`<br>`customize.xml` | `LoadCustomizeCamera` | 6 |
| [SkillCompactControl](XML-SkillCompactControl) | `./data/xml/`<br>`table/`<br>`SkillCompactControl.xml` | `Load` | 5 |
| [TestCamerValue](XML-TestCamerValue) | `./data/xml/`<br>`table/`<br>`TestCamerValue.xml` | `FUN_140aea4c0` | 13 |
| [magicPath](XML-magicPath) | `./data/xml/`<br>`table/`<br>`magicPath.xml` | `LoadMagicPath` | 23 |
| [mapSpawnTag](XML-mapSpawnTag) | `./data/xml/`<br>`table/`<br>`mapSpawnTag.xml` | `LoadMapSpawnTag` | 14 (5 partial) |
| [ignorepackfile](XML-ignorepackfile) | `./data/xmldebug/`<br>`ignorepackfile.xml` | `InitInstance` | 160 (11 partial) |
| [ignorepackfile_cn](XML-ignorepackfile_cn) | `./data/xmldebug/`<br>`ignorepackfile_cn.xml` | `InitInstance` | 160 (11 partial) |
| [AccountOption](XML-AccountOption) | `AccountOption.xml` | `LoadAccountOption` | 1 |
| [AdventureLevelAbility](XML-AdventureLevelAbility) | `AdventureLevelAbility.xml` | `LoadAbility` | 1 |
| [AdventureLevelMission](XML-AdventureLevelMission) | `AdventureLevelMission.xml` | `LoadMission` | 1 |
| [AdventureLevelReward](XML-AdventureLevelReward) | `AdventureLevelReward.xml` | `LoadReward` | 2 |
| [AttendGiftData](XML-AttendGiftData) | `AttendGiftData.xml` | `Load` | 6 |
| [AutoActionPricePackage](XML-AutoActionPricePackage) | `AutoActionPricePackage.xml` | `LoadPackages` | 5 |
| [CAchieveGradeData<br>first Achieve](XML-CAchieveGradeData-first-Achieve) | `CAchieveGradeData`<br>`first Achieve.xml` | `Load` | 19 |
| [CharacterAbility](XML-CharacterAbility) | `CharacterAbility.xml` | `LoadCharacterAbility` | 7 |
| [CharacterAbilityCategory](XML-CharacterAbilityCategory) | `CharacterAbilityCategory.xml` | `LoadCharacterAbilityCategory` | 5 |
| [CharacterOption](XML-CharacterOption) | `CharacterOption.xml` | `LoadCharacterOption` | 1 |
| [ShaderVer](XML-ShaderVer) | `Config/`<br>`ShaderVer.xml` | `PrepareShaderCache` | 1 |
| [CooltimeTable](XML-CooltimeTable) | `CooltimeTable.xml` | `Load` | 7 |
| [CostumeSet](XML-CostumeSet) | `CostumeSet.xml` | `LoadXml` | 7 |
| [DebugChatCommand](XML-DebugChatCommand) | `DebugChatCommand.xml` | `LoadDebugChatCommand` | 5 |
| [DropIcon](XML-DropIcon) | `DropIcon.xml` | `Get` | 3 |
| [DungeonConfig](XML-DungeonConfig) | `DungeonConfig.xml` | `LoadConfig` | 86 |
| [DungeonRankReward](XML-DungeonRankReward) | `DungeonRankReward.xml` | `LoadRankRewards` | 87 |
| [DungeonRewardCoupon](XML-DungeonRewardCoupon) | `DungeonRewardCoupon.xml` | `LoadCoupons` | 83 |
| [DungeonRoom](XML-DungeonRoom) | `DungeonRoom.xml` | `LoadRooms` | 87 |
| [DungeonRoundData](XML-DungeonRoundData) | `DungeonRoundData.xml` | `LoadRoundGroups` | 87 |
| [DungeonSeason](XML-DungeonSeason) | `DungeonSeason.xml` | `LoadSeasons` | 87 |
| [Eff_AfterImage](XML-Eff_AfterImage) | `Eff_AfterImage.xml` | `ShowEffectAfterimage` | 6 |
| [EventSound](XML-EventSound) | `EventSound.xml` | `Load` | 16 |
| [ExpBaseTable](XML-ExpBaseTable) | `ExpBaseTable.xml` | `LoadReward` | 2 |
| [FieldMetaData](XML-FieldMetaData) | `FieldMetaData.xml` | `LoadFieldMetaData` | 19 |
| [FieldWarData](XML-FieldWarData) | `FieldWarData.xml` | `Load` | 13 |
| [GameEvent](XML-GameEvent) | `GameEvent.xml` | `FUN_1418226b0` | 81 (5 partial) |
| [GameOption](XML-GameOption) | `GameOption.xml` | `LoadGameOption,`<br>`FUN_141242f60` | 6 |
| [GuildBuff](XML-GuildBuff) | `GuildBuff.xml` | `LoadGuildBuff` | 12 |
| [GuildContribution](XML-GuildContribution) | `GuildContribution.xml` | `LoadGuildContribution` | 6 |
| [GuildEvent](XML-GuildEvent) | `GuildEvent.xml` | `LoadGuildEvent` | 4 |
| [GuildHouse](XML-GuildHouse) | `GuildHouse.xml` | `LoadGuildHouse` | 12 |
| [GuildNpc](XML-GuildNpc) | `GuildNpc.xml` | `LoadGuildNpc` | 10 |
| [GuildProperty](XML-GuildProperty) | `GuildProperty.xml` | `LoadGuildProperty` | 24 |
| [GuildQuestRewardFactor](XML-GuildQuestRewardFactor) | `GuildQuestRewardFactor.xml` | `LoadGuildQuestRewardFactor` | 11 (5 partial) |
| [GuildRaid](XML-GuildRaid) | `GuildRaid.xml` | `LoadGuildRaid` | 9 |
| [Housing](XML-Housing) | `Housing.xml` | `LoadHousing` | 1 |
| [IndividualArena](XML-IndividualArena) | `IndividualArena.xml` | `Load` | 13 |
| [InstrumentCategoryInfo](XML-InstrumentCategoryInfo) | `InstrumentCategoryInfo.xml` | `LoadCategories` | 1 |
| [InstrumentInfo](XML-InstrumentInfo) | `InstrumentInfo.xml` | `LoadInstruments` | 1 |
| [InteractObject](XML-InteractObject) | `InteractObject.xml` | `Load, LoadAll` | 74 |
| [InteractObject_<br>mastery](XML-InteractObject_mastery) | `InteractObject_mastery.xml` | `LoadAll` | 72 |
| [ItemChangeBeauty](XML-ItemChangeBeauty) | `ItemChangeBeauty.xml` | `Load` | 22 |
| [ItemData](XML-ItemData) | `ItemData.xml` | `Load` | 38 |
| [ItemEnchantTransform](XML-ItemEnchantTransform) | `ItemEnchantTransform.xml` | `LoadItemEnchantTransform` | 13 |
| [ItemExchangeScrollTable](XML-ItemExchangeScrollTable) | `ItemExchangeScrollTable.xml` | `Load` | 12 |
| [ItemGemProperty_<br>charEffect](XML-ItemGemProperty_charEffect) | `ItemGemProperty_charEffect.xml` | `Load` | 12 |
| [ItemGemProperty_<br>effect](XML-ItemGemProperty_effect) | `ItemGemProperty_effect.xml` | `Load` | 12 |
| [ItemGemProperty_<br>swim](XML-ItemGemProperty_swim) | `ItemGemProperty_swim.xml` | `Load` | 12 |
| [ItemGemProperty_<br>tomb](XML-ItemGemProperty_tomb) | `ItemGemProperty_tomb.xml` | `Load` | 12 |
| [ItemOptionConstant](XML-ItemOptionConstant) | `ItemOptionConstant.xml` | `LoadItemOptionConstant` | 9 |
| [MaidExp](XML-MaidExp) | `MaidExp.xml` | `Load` | 29 |
| [MaidGradeInfo](XML-MaidGradeInfo) | `MaidGradeInfo.xml` | `Load` | 28 |
| [MaidManufactureMessage](XML-MaidManufactureMessage) | `MaidManufactureMessage.xml` | `Load` | 29 |
| [MaidProperty](XML-MaidProperty) | `MaidProperty.xml` | `Load` | 29 |
| [MaidPropertyString](XML-MaidPropertyString) | `MaidPropertyString.xml` | `Load` | 29 |
| [MaidRecipe](XML-MaidRecipe) | `MaidRecipe.xml` | `Load` | 28 |
| [MaidRecipeGroup](XML-MaidRecipeGroup) | `MaidRecipeGroup.xml` | `Load` | 28 |
| [MaidSalary](XML-MaidSalary) | `MaidSalary.xml` | `Load` | 7 |
| [MapContinentTable](XML-MapContinentTable) | `MapContinentTable.xml` | `Load` | 4 |
| [MentoringConfig](XML-MentoringConfig) | `MentoringConfig.xml` | `Load` | 5 |
| [MusicScore](XML-MusicScore) | `MusicScore.xml` | `LoadMusicScore` | 1 |
| [NpcDataTable_cpp_<br>Init _ File not<br>found<br>NpcRegionSpawnData](XML-NpcDataTable_cpp_Init-_-File-not-found-NpcRegionSpawnData) | `NpcDataTable.cpp:`<br>`Init : File not`<br>`found`<br>`NpcRegionSpawnData.xml` | `LoadRegionSpawn` | 6 |
| [NpcRegionSpawnData](XML-NpcRegionSpawnData) | `NpcRegionSpawnData.xml` | `LoadRegionSpawn` | 6 |
| [ObjectData](XML-ObjectData) | `ObjectData.xml` | `Load` | 3 |
| [Optimization](XML-Optimization) | `Optimization.xml` | `LoadOptimization` | 11 (11 partial) |
| [QuestData](XML-QuestData) | `QuestData.xml` | `LoadQuestData` | 91 |
| [QuestDescription_<br>final](XML-QuestDescription_final) | `QuestDescription_final.xml` | `LoadQuestDescription` | 3 |
| [QuestGroupTable](XML-QuestGroupTable) | `QuestGroupTable.xml` | `LoadQuestGroupTable` | 3 |
| [QuestMaskNpc](XML-QuestMaskNpc) | `QuestMaskNpc.xml` | `Load` | 6 |
| [QuestMaskPortal](XML-QuestMaskPortal) | `QuestMaskPortal.xml` | `Load` | 6 |
| [RewardContent](XML-RewardContent) | `RewardContent.xml` | `ReadContents` | 15 |
| [RewardContentExpStaticTable](XML-RewardContentExpStaticTable) | `RewardContentExpStaticTable.xml` | `LoadReward` | 2 |
| [RewardContentItemTable](XML-RewardContentItemTable) | `RewardContentItemTable.xml` | `ReadItemTable` | 15 |
| [RewardContentMesoStaticTable](XML-RewardContentMesoStaticTable) | `RewardContentMesoStaticTable.xml` | `Load` | 15 |
| [RewardContentMesoTable](XML-RewardContentMesoTable) | `RewardContentMesoTable.xml` | `Load` | 15 |
| [RewardPreview_boss](XML-RewardPreview_boss) | `RewardPreview_boss.xml` | `LoadBoss` | 5 |
| [RewardPreview_<br>dungeon](XML-RewardPreview_dungeon) | `RewardPreview_dungeon.xml` | `LoadDungeon` | 5 |
| [pattern<br>SeasonData__0___<br>seasondatatable](XML-pattern-SeasonData__0___seasondatatable) | `SeasonData_{0}.xml` | `Load` | 7 |
| [SeasonReward_<br>mapleSurvival](XML-SeasonReward_mapleSurvival) | `SeasonReward_mapleSurvival.xml` | `ReadRewards` | 9 |
| [SetItemName](XML-SetItemName) | `SetItemName.xml` | `Load,`<br>`GetSetItemName` | 16 |
| [SidePopupTalk](XML-SidePopupTalk) | `SidePopupTalk.xml` | `Init` | 15 (5 partial) |
| [StateEffectPC](XML-StateEffectPC) | `StateEffectPC.xml` | `Load` | 4 |
| [TriggerVoice](XML-TriggerVoice) | `TriggerVoice.xml` | `Load` | 16 |
| [UGCMapSetItem](XML-UGCMapSetItem) | `UGCMapSetItem.xml` | `LoadUGCMapSetItem` | 8 |
| [UGCMapSetItemName](XML-UGCMapSetItemName) | `UGCMapSetItemName.xml` | `Load,`<br>`GetUGCMapSetItemName` | 16 |
| [UnlimitedEnchantOption](XML-UnlimitedEnchantOption) | `UnlimitedEnchantOption.xml` | `Load` | 8 |
| [achieveCategory](XML-achieveCategory) | `achieveCategory.xml` | `Load` | 12 |
| [achieveDescription](XML-achieveDescription) | `achieveDescription.xml` | `LoadDesc` | 5 |
| [arcadeGame](XML-arcadeGame) | `arcadeGame.xml` | `LoadMain` | 5 |
| [arcadeGameRecord](XML-arcadeGameRecord) | `arcadeGameRecord.xml` | `LoadRecord` | 6 |
| [arcadeReward](XML-arcadeReward) | `arcadeReward.xml` | `LoadReward` | 5 |
| [bankType](XML-bankType) | `bankType.xml` | `LoadBankType` | 4 |
| [banner](XML-banner) | `banner.xml` | `LoadTable` | 11 |
| [blackMarketSearchableItemID](XML-blackMarketSearchableItemID) | `blackMarketSearchableItemID.xml` | `LoadBlackMarketSearchable` | 5 |
| [changeJob](XML-changeJob) | `changeJob.xml` | `Load` | 15 |
| [chapterBook](XML-chapterBook) | `chapterBook.xml` | `Load` | 8 |
| [characterCreateSelect](XML-characterCreateSelect) | `characterCreateSelect.xml` | `LoadCharacterCreateSelect` | 15 |
| [chatCommand](XML-chatCommand) | `chatCommand.xml` | `Load` | 8 (1 partial) |
| [clubBuff](XML-clubBuff) | `clubBuff.xml` | `LoadClubBuff` | 3 |
| [colorConstants](XML-colorConstants) | `colorConstants.xml` | `LoadFiles` | 7 |
| [colorPalette](XML-colorPalette) | `colorPalette.xml` | `Load` | 38 |
| [commonExpTable](XML-commonExpTable) | `commonExpTable.xml` | `LoadCommonExp` | 3 |
| [constants](XML-constants) | `constants.xml` | `LoadFiles` | 7 |
| [coupleEmotion](XML-coupleEmotion) | `coupleEmotion.xml` | `Load` | 10 |
| [defaultItems](XML-defaultItems) | `defaultItems.xml` | `Load` | 9 |
| [dungeonCategory](XML-dungeonCategory) | `dungeonCategory.xml` | `Load` | 2 |
| [effectLimitCount](XML-effectLimitCount) | `effectLimitCount.xml` | `LoadLimitCount` | 6 |
| [effectOption](XML-effectOption) | `effectOption.xml` | `LoadOption` | 1 |
| [effect_benchmark](XML-effect_benchmark) | `effect_benchmark.xml` | `LoadBenchmark` | 2 |
| [enchantLimitTable](XML-enchantLimitTable) | `enchantLimitTable.xml` | `Load` | 9 |
| [enchantScroll](XML-enchantScroll) | `enchantScroll.xml` | `LoadScrolls` | 17 |
| [enchantScrollRecipe](XML-enchantScrollRecipe) | `enchantScrollRecipe.xml` | `LoadRecipes` | 16 |
| [fame](XML-fame) | `fame.xml` | `LoadFame` | 19 |
| [fameDef](XML-fameDef) | `fameDef.xml` | `LoadFameDef` | 19 |
| [fameLimit](XML-fameLimit) | `fameLimit.xml` | `LoadFameLimit` | 19 |
| [fameLog](XML-fameLog) | `fameLog.xml` | `LoadFameLog` | 19 |
| [famePickMethod](XML-famePickMethod) | `famePickMethod.xml` | `LoadPickMethod` | 25 |
| [feature](XML-feature) | `feature.xml` | `LoadFeature` | 1 |
| [feature_setting](XML-feature_setting) | `feature_setting.xml` | `LoadFeatureSetting` | 1 |
| [fieldMission](XML-fieldMission) | `fieldMission.xml` | `Load` | 4 |
| [fish](XML-fish) | `fish.xml` | `LoadFish` | 24 |
| [fishHabitat](XML-fishHabitat) | `fishHabitat.xml` | `LoadHabitats` | 2 |
| [fishingRod](XML-fishingRod) | `fishingRod.xml` | `LoadRods` | 24 |
| [fishingSpot](XML-fishingSpot) | `fishingSpot.xml` | `LoadSpots` | 24 |
| [gacha_info](XML-gacha_info) | `gacha_info.xml` | `Load` | 19 |
| [gameMenu](XML-gameMenu) | `gameMenu.xml` | `LoadXml` | 5 |
| [gameOptionLocale](XML-gameOptionLocale) | `gameOptionLocale.xml` | `LoadGameOptionLocale` | 4 |
| [gameRankingCategory](XML-gameRankingCategory) | `gameRankingCategory.xml` | `LoadGameRankingCategory` | 8 |
| [glideData](XML-glideData) | `glideData.xml` | `LoadGlideData` | 75 |
| [globalDropItemBox_<br>Final](XML-globalDropItemBox_Final) | `globalDropItemBox_Final.xml` | `LoadGlobalBoxes` | 46 |
| [globalDropItemSet_<br>Final](XML-globalDropItemSet_Final) | `globalDropItemSet_Final.xml` | `LoadGlobalGroups` | 46 |
| [guide](XML-guide) | `guide.xml` | `Load` | 6 |
| [hideAndSeek](XML-hideAndSeek) | `hideAndSeek.xml` | `LoadHideAndSeek` | 2 |
| [hitSound](XML-hitSound) | `hitSound.xml` | `Load` | 16 |
| [individualItemDrop_<br>Final](XML-individualItemDrop_Final) | `individualItemDrop_Final.xml` | `LoadIndividualBoxes` | 46 |
| [introMovie](XML-introMovie) | `introMovie.xml` | `LoadIntroMovie` | 7 |
| [itemBreakIngredient](XML-itemBreakIngredient) | `itemBreakIngredient.xml` | `LoadBreakItems` | 2 |
| [itemDefine](XML-itemDefine) | `itemDefine.xml` | `LoadItemDefine` | 3 |
| [itemExtraction](XML-itemExtraction) | `itemExtraction.xml` | `Load` | 3 |
| [itemGemstoneUpgrade](XML-itemGemstoneUpgrade) | `itemGemstoneUpgrade.xml` | `Load` | 9 |
| [itemLapenshardUpgrade](XML-itemLapenshardUpgrade) | `itemLapenshardUpgrade.xml` | `Load` | 11 |
| [itemMergeOptionBase](XML-itemMergeOptionBase) | `itemMergeOptionBase.xml` | `LoadItemMergeOptionBase` | 12 |
| [itemName](XML-itemName) | `itemName.xml` | `LoadItemNames,`<br>`LoadItemNameIds` | 7 |
| [itemOptionSkillTier](XML-itemOptionSkillTier) | `itemOptionSkillTier.xml` | `LoadItemOptionSkillTier` | 3 |
| [itemOptionVariation](XML-itemOptionVariation) | `itemOptionVariation.xml` | `LoadItemOptionVariation` | 5 |
| [itemRePackingScroll](XML-itemRePackingScroll) | `itemRePackingScroll.xml` | `Load` | 7 |
| [itemRemakeScroll](XML-itemRemakeScroll) | `itemRemakeScroll.xml` | `Load` | 10 |
| [itemSocket](XML-itemSocket) | `itemSocket.xml` | `Load` | 6 |
| [itemSocketScroll](XML-itemSocketScroll) | `itemSocketScroll.xml` | `Load` | 10 |
| [itemWebfinder](XML-itemWebfinder) | `itemWebfinder.xml` | `LoadItem` | 5 |
| [job](XML-job) | `job.xml` | `Load` | 25 |
| [jobConditionTable](XML-jobConditionTable) | `jobConditionTable.xml` | `Load` | 4 |
| [jobPreview](XML-jobPreview) | `jobPreview.xml` | `LoadJobPreview` | 4 |
| [keySetting](XML-keySetting) | `keySetting.xml` | `LoadKeySettingTable` | 8 |
| [pattern<br>keySetting__0___<br>keytable](XML-pattern-keySetting__0___keytable) | `keySetting_{0}.xml` | `SaveKeySetting,`<br>`LoadKeySetting` | 3 |
| [korDynamicAction](XML-korDynamicAction) | `korDynamicAction.xml` | `Load` | 7 |
| [korItemDescription](XML-korItemDescription) | `korItemDescription.xml` | `Load,`<br>`GetItemDescription` | 16 |
| [korJobDescription](XML-korJobDescription) | `korJobDescription.xml` | `LoadJobDescription` | 1 |
| [learningQuest](XML-learningQuest) | `learningQuest.xml` | `Load` | 13 |
| [loadingImage](XML-loadingImage) | `loadingImage.xml` | `Load` | 7 |
| [lobbyField](XML-lobbyField) | `lobbyField.xml` | `Load` | 1 |
| [mastery](XML-mastery) | `mastery.xml` | `LoadMastery` | 7 |
| [masteryDifferentialFactor](XML-masteryDifferentialFactor) | `masteryDifferentialFactor.xml` | `LoadDifferentials` | 3 |
| [masteryReceipe](XML-masteryReceipe) | `masteryReceipe.xml` | `LoadReceipes` | 23 |
| [masteryUGCHousing](XML-masteryUGCHousing) | `masteryUGCHousing.xml` | `LoadMastery` | 3 |
| [monsterWebfinder_<br>Mob](XML-monsterWebfinder_Mob) | `monsterWebfinder_Mob.xml` | `LoadMob` | 5 |
| [monsterWebfinder_<br>Npc](XML-monsterWebfinder_Npc) | `monsterWebfinder_Npc.xml` | `LoadNpc` | 5 |
| [multicontrol](XML-multicontrol) | `multicontrol.xml` | `LoadMultiControl` | 2 |
| [nametagSymbol](XML-nametagSymbol) | `nametagSymbol.xml` | `Load` | 12 |
| [nextExp](XML-nextExp) | `nextExp.xml` | `LoadNextExp` | 1 |
| [npcName](XML-npcName) | `npcName.xml` | `LoadNpcName` | 1 |
| [pcEffectDummy](XML-pcEffectDummy) | `pcEffectDummy.xml` | `Load` | 1 |
| [petCollectGroup](XML-petCollectGroup) | `petCollectGroup.xml` | `Load` | 2 |
| [petEvolution](XML-petEvolution) | `petEvolution.xml` | `LoadPetEvolution` | 1 |
| [petExp](XML-petExp) | `petExp.xml` | `LoadPetExp` | 7 |
| [petProperty](XML-petProperty) | `petProperty.xml` | `LoadProperties` | 23 |
| [pitchSound](XML-pitchSound) | `pitchSound.xml` | `Load` | 16 |
| [pvpRankingDuelMode](XML-pvpRankingDuelMode) | `pvpRankingDuelMode.xml` | `Load` | 7 |
| [questToFieldTable](XML-questToFieldTable) | `questToFieldTable.xml` | `LoadQuestToField` | 2 |
| [reactor](XML-reactor) | `reactor.xml` | `Load` | 11 |
| [reactorState](XML-reactorState) | `reactorState.xml` | `Load` | 11 |
| [recommendContents](XML-recommendContents) | `recommendContents.xml` | `FUN_140f85ba0` | 9 |
| [recommendItem<br>smartRecommendShop](XML-recommendItem-smartRecommendShop) | `recommendItem`<br>`smartRecommendShop.xml` | `FUN_140815ac0` | 10 |
| [requireItem<br>smartRecommendShop](XML-requireItem-smartRecommendShop) | `requireItem`<br>`smartRecommendShop.xml` | `FUN_140815ac0` | 10 |
| [serverList](XML-serverList) | `serverList.xml` | `Load` | 2 |
| [shop_Maid](XML-shop_Maid) | `shop_Maid.xml` | `Load` | 7 |
| [shop_UGCAll](XML-shop_UGCAll) | `shop_UGCAll.xml` | `Load` | 7 |
| [shop_beautyCoupon](XML-shop_beautyCoupon) | `shop_beautyCoupon.xml` | `LoadShopBeautyCoupon` | 4 |
| [shop_gacha](XML-shop_gacha) | `shop_gacha.xml` | `FUN_1406df690` | 65 |
| [shop_gacha_info](XML-shop_gacha_info) | `shop_gacha_info.xml` | `FUN_1406df690` | 65 |
| [shop_game](XML-shop_game) | `shop_game.xml` | `FUN_1406df690` | 65 |
| [shop_game_info](XML-shop_game_info) | `shop_game_info.xml` | `FUN_1406df690` | 65 |
| [shop_meratGroup](XML-shop_meratGroup) | `shop_meratGroup.xml` | `LoadShopMeratGroup` | 4 |
| [shop_specialRandom](XML-shop_specialRandom) | `shop_specialRandom.xml` | `FUN_1406df690` | 65 |
| [shop_<br>specialRandom_info](XML-shop_specialRandom_info) | `shop_specialRandom_info.xml` | `FUN_1406df690` | 65 |
| [shop_<br>specialRandom_new](XML-shop_specialRandom_new) | `shop_specialRandom_new.xml` | `FUN_1406df690` | 65 |
| [skillAutoDistribute](XML-skillAutoDistribute) | `skillAutoDistribute.xml` | `LoadAutoDistribute` | 11 |
| [skillSet](XML-skillSet) | `skillSet.xml` | `Load` | 9 |
| [smartPush](XML-smartPush) | `smartPush.xml` | `Load` | 12 |
| [smartRecommendShop](XML-smartRecommendShop) | `smartRecommendShop.xml` | `FUN_140815690` | 10 |
| [specialAbilityStringTable](XML-specialAbilityStringTable) | `specialAbilityStringTable.xml` | `LoadSpecialAbilityStringTable` | 7 |
| [stance](XML-stance) | `stance.xml` | `Load` | 8 |
| [statStringTable](XML-statStringTable) | `statStringTable.xml` | `LoadStatDefinitions` | 7 |
| [storybook](XML-storybook) | `storybook.xml` | `Load` | 10 |
| [string](XML-string) | `string.xml` | `Load` | 16 |
| [stringAdditionalDescription](XML-stringAdditionalDescription) | `stringAdditionalDescription.xml` | `Load` | 16 |
| [stringGuide](XML-stringGuide) | `stringGuide.xml` | `FUN_14195b970` | 4 |
| [stringSkillDescription](XML-stringSkillDescription) | `stringSkillDescription.xml` | `Load,`<br>`GetSkillDescription` | 16 |
| [stringSpecialAbilityName](XML-stringSpecialAbilityName) | `stringSpecialAbilityName.xml` | `LoadStringSpecialAbilityName` | 2 |
| [stringStatName](XML-stringStatName) | `stringStatName.xml` | `LoadStatNames` | 2 |
| [systemMail](XML-systemMail) | `systemMail.xml` | `Load` | 16 |
| [systemMailContent](XML-systemMailContent) | `systemMailContent.xml` | `LoadSystemMailContent` | 4 |
| [systemSound](XML-systemSound) | `systemSound.xml` | `Load` | 16 |
| [tailEffect](XML-tailEffect) | `tailEffect.xml` | `Load` | 5 |
| [testConstants](XML-testConstants) | `testConstants.xml` | `LoadFiles` | 7 |
| [timeEventData](XML-timeEventData) | `timeEventData.xml` | `FUN_1418226b0` | 81 (5 partial) |
| [titleTag](XML-titleTag) | `titleTag.xml` | `Load` | 4 |
| [ugcBackground](XML-ugcBackground) | `ugcBackground.xml` | `LoadBg` | 10 |
| [ugcCubeDefaultCategory](XML-ugcCubeDefaultCategory) | `ugcCubeDefaultCategory.xml` | `LoadInteriors` | 4 |
| [ugcHousingCamera](XML-ugcHousingCamera) | `ugcHousingCamera.xml` | `LoadCamera` | 7 |
| [ugcHousingExtendArea](XML-ugcHousingExtendArea) | `ugcHousingExtendArea.xml` | `LoadArea` | 3 |
| [ugcHousingExtendHeight](XML-ugcHousingExtendHeight) | `ugcHousingExtendHeight.xml` | `LoadHeight` | 2 |
| [ugcHousingLight](XML-ugcHousingLight) | `ugcHousingLight.xml` | `LoadLight` | 6 |
| [ugcHousingPointReward](XML-ugcHousingPointReward) | `ugcHousingPointReward.xml` | `LoadRewards` | 4 |
| [uiMaterialSound](XML-uiMaterialSound) | `uiMaterialSound.xml` | `LoadUiMaterialSound` | 2 |
| [userConditionEvent](XML-userConditionEvent) | `userConditionEvent.xml` | `Load` | 16 |
| [pattern userStat_<br>d__stat](XML-pattern-userStat_d__stat) | `userStat%d.xml` | `LoadUserStats` | 1 |
| [version](XML-version) | `version.xml` | `FUN_141ad93b0` | 1 |
| [vipBenefitEffectTable](XML-vipBenefitEffectTable) | `vipBenefitEffectTable.xml` | `LoadBenefitEffects` | 7 |
| [vipBenefitItemTable](XML-vipBenefitItemTable) | `vipBenefitItemTable.xml` | `LoadBenefitItems` | 9 |
| [vipGoodsTable](XML-vipGoodsTable) | `vipGoodsTable.xml` | `LoadGoods` | 21 |
| [weddingExp](XML-weddingExp) | `weddingExp.xml` | `LoadExp` | 28 |
| [weddingMaintenance](XML-weddingMaintenance) | `weddingMaintenance.xml` | `LoadMaintenance` | 24 |
| [weddingPackage](XML-weddingPackage) | `weddingPackage.xml` | `LoadPackage` | 28 |
| [weddingReward](XML-weddingReward) | `weddingReward.xml` | `LoadReward` | 28 |
| [weddingSkill](XML-weddingSkill) | `weddingSkill.xml` | `LoadSkill` | 24 |
| [worldMapFieldNameInfo](XML-worldMapFieldNameInfo) | `worldMapFieldNameInfo.xml` | `LoadFieldNameInfo` | 6 |
| [worldmap](XML-worldmap) | `worldmap.xml` | `LoadWorldMapNames` | 2 |
| [pattern _0_03d___<br>itemdatatable](XML-pattern-_0_03d___itemdatatable) | `{0:03d}.xml` | `LoadItemDataFile` | 45 |
| [pattern _0___<br>stringtable](XML-pattern-_0___stringtable) | `{0}.xml` | `Load` | 16 |
