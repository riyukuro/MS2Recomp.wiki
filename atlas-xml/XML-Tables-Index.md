# XML data table atlas

Schema of the client's TinyXML data tables, extracted from the decompiled `src/` tree. Each page is one data file (or one source unit whose path is passed in from elsewhere). See also [XML Enums](XML-Enums) for the recovered enum value lists.

Attribute rows are per reader call, so a schema shared by several variants of one table (for example `shop_*_info.xml` vs `shop_game.xml`) is repeated on each variant page. `(path passed in)` means the unit builds the file name at run time and no literal `.xml` name is visible in that unit.

## Overview

| Tables | Attributes | Fully typed | Partial | Enums with values |
|---:|---:|---:|---:|---:|
369 | 6008 | 5911 | 97 | 27

## Tables

The source unit and reader addresses of each table are on its page.

| Table | File and loader | Attributes |
|---|---|---:|
| [pattern \_08d\_\_objectdata](XML-pattern-_08d__objectdata) | `%08d.xml`<br>`FUN_140704ec0` | 53 |
| [pattern \_s\_d\_\_uimessenger](XML-pattern-_s_d__uimessenger) | `%s%d.xml`<br>`FUN_141a26a00, FUN_141a27570` | 39 (1 partial) |
| [pattern \_08d\_\_camera](XML-pattern-_08d__camera) | `%s/%08d.xml`<br>`LoadMapLocalTargetCamera,`<br>`LoadMapCamera` | 18 |
| [pattern \_08u\_\_emotiondata](XML-pattern-_08u__emotiondata) | `%s/%08u.xml`<br>`ReadEmotionGroup` | 17 |
| [unit\_actioncameradata](XML-unit_actioncameradata) | `(path passed in)`<br>`readers: Load` | 1 |
| [unit\_actioncontainer](XML-unit_actioncontainer) | `(path passed in)`<br>`readers: LoadXml, Create` | 2 |
| [unit\_afterimageeffectparam](XML-unit_afterimageeffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 6 |
| [unit\_beameffectparam](XML-unit_beameffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 3 |
| [unit\_cameramoveeffectparam](XML-unit_cameramoveeffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 5 |
| [unit\_<br>chaoslighttransitiondata](XML-unit_chaoslighttransitiondata) | `(path passed in)`<br>`readers: vfunc_1` | 10 |
| [unit\_decoeditservice](XML-unit_decoeditservice) | `(path passed in)`<br>`readers: LoadXml` | 2 |
| [unit\_effectdummy](XML-unit_effectdummy) | `(path passed in)`<br>`readers: Parse` | 7 |
| [unit\_effectservice](XML-unit_effectservice) | `(path passed in)`<br>`readers: vfunc_1` | 10 |
| [unit\_fielddatacli](XML-unit_fielddatacli) | `(path passed in)`<br>`readers: vfunc_1` | 42 |
| [unit\_fogeffectparam](XML-unit_fogeffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 2 |
| [unit\_gameeventcli](XML-unit_gameeventcli) | `(path passed in)`<br>`readers: Load` | 6 |
| [unit\_gameobjecteffectnifctx](XML-unit_gameobjecteffectnifctx) | `(path passed in)`<br>`readers: LoadXml` | 5 |
| [unit\_gaussianblureffectparam](XML-unit_gaussianblureffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 2 |
| [unit\_groundeffectdata](XML-unit_groundeffectdata) | `(path passed in)`<br>`readers: Load` | 1 |
| [unit\_guideaction](XML-unit_guideaction) | `(path passed in)`<br>`readers: vfunc_2,`<br>`ReadValueList` | 38 |
| [unit\_guideentity\_9](XML-unit_guideentity_9) | `(path passed in)`<br>`readers: vfunc_2, Load` | 8 |
| [unit\_instrumentmanager](XML-unit_instrumentmanager) | `(path passed in)`<br>`readers: ?` | 1 (1 partial) |
| [unit\_interactobject](XML-unit_interactobject) | `(path passed in)`<br>`readers: FUN_141400800` | 4 |
| [unit\_lighteffectparam](XML-unit_lighteffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 12 (2 partial) |
| [unit\_lightningeffectparam](XML-unit_lightningeffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 8 |
| [unit\_monochromeeffectparam](XML-unit_monochromeeffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 2 |
| [unit\_nifeffectparam](XML-unit_nifeffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 28 (4 partial) |
| [unit\_npcdatacli](XML-unit_npcdatacli) | `(path passed in)`<br>`readers: LoadXml` | 17 |
| [unit\_posteffectparam](XML-unit_posteffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 4 |
| [unit\_postshimmerrenderstep](XML-unit_postshimmerrenderstep) | `(path passed in)`<br>`readers: vfunc_1` | 5 |
| [unit\_radialblureffectparam](XML-unit_radialblureffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 2 |
| [unit\_ribboneffectparam](XML-unit_ribboneffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 4 |
| [unit\_<br>screenmaskingeffectparam](XML-unit_screenmaskingeffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 3 |
| [unit\_scripttable](XML-unit_scripttable) | `(path passed in)`<br>`readers: Load` | 2 |
| [unit\_soundeventmgr](XML-unit_soundeventmgr) | `(path passed in)`<br>`readers: vfunc_1,`<br>`FUN_141776330, FUN_1417764c0` | 12 |
| [unit\_soundmusiceffectparam](XML-unit_soundmusiceffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 6 |
| [unit\_statuseffectparam](XML-unit_statuseffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 1 |
| [unit\_stringtable](XML-unit_stringtable) | `(path passed in)`<br>`readers: LoadDescEntries,`<br>`FUN_141815b30, FUN_141814a20` | 4 |
| [unit\_swoosheffectparam](XML-unit_swoosheffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 7 |
| [unit\_<br>textureoverrideeffectparam](XML-unit_textureoverrideeffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 1 |
| [unit\_transitioneffectparam](XML-unit_transitioneffectparam) | `(path passed in)`<br>`readers: FUN_14185f0b0` | 1 |
| [unit\_triggeractioncli](XML-unit_triggeractioncli) | `(path passed in)`<br>`readers: vfunc_2, Create,`<br>`Load ...` | 8 |
| [unit\_triggercli](XML-unit_triggercli) | `(path passed in)`<br>`readers: LoadState` | 1 |
| [unit\_uiachievedialog](XML-unit_uiachievedialog) | `(path passed in)`<br>`readers: vfunc_54` | 1 |
| [unit\_uiarcademaindialog](XML-unit_uiarcademaindialog) | `(path passed in)`<br>`readers: FUN_140ef80f0` | 4 |
| [unit\_uicommon](XML-unit_uicommon) | `(path passed in)`<br>`readers: FUN_141901660` | 3 |
| [unit\_uidebugguidedialog](XML-unit_uidebugguidedialog) | `(path passed in)`<br>`readers: Read` | 8 |
| [unit\_uidungeoncategory](XML-unit_uidungeoncategory) | `(path passed in)`<br>`readers: vfunc_54` | 1 |
| [unit\_uigroupmessenger](XML-unit_uigroupmessenger) | `(path passed in)`<br>`readers: vfunc_54` | 13 |
| [unit\_uimaidrecipelistdialog](XML-unit_uimaidrecipelistdialog) | `(path passed in)`<br>`readers: FUN_1412e1bd0,`<br>`FUN_1412dffb0, FUN_1412dfc40` | 9 |
| [unit\_uimainplayerinfo](XML-unit_uimainplayerinfo) | `(path passed in)`<br>`readers: vfunc_54` | 2 |
| [unit\_uimeratmarketdialog](XML-unit_uimeratmarketdialog) | `(path passed in)`<br>`readers: LoadSampleScore` | 1 |
| [unit\_uimessenger](XML-unit_uimessenger) | `(path passed in)`<br>`readers: vfunc_54` | 7 |
| [unit\_uisnowmaneventdialog](XML-unit_uisnowmaneventdialog) | `(path passed in)`<br>`readers: FUN_140e96a90` | 3 |
| [unit\_vibrateeffectparam](XML-unit_vibrateeffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 4 |
| [unit\_weathereffectparam](XML-unit_weathereffectparam) | `(path passed in)`<br>`readers: vfunc_1` | 1 |
| [unit\_webguide](XML-unit_webguide) | `(path passed in)`<br>`readers: LoadXml` | 2 |
| [unit\_weddingmanager](XML-unit_weddingmanager) | `(path passed in)`<br>`readers: ReadTicketMail` | 6 |
| [unit\_achievedata](XML-unit_achievedata) | `(path passed in)`<br>`readers: LoadClient` | 14 |
| [unit\_<br>additionalactionadditional](XML-unit_additionalactionadditional) | `(path passed in)`<br>`readers: Load, LoadCondition,`<br>`LoadOverlapKeepEffect` | 238 |
| [unit\_blackmarketitemoption](XML-unit_blackmarketitemoption) | `(path passed in)`<br>`readers: Load, ReadTabs` | 11 |
| [unit\_characterdecaldata](XML-unit_characterdecaldata) | `(path passed in)`<br>`readers: FUN_1401e4090` | 1 |
| [unit\_commonstruct\_wa](XML-unit_commonstruct_wa) | `(path passed in)`<br>`readers: vfunc_2` | 3 |
| [unit\_conditionutil](XML-unit_conditionutil) | `(path passed in)`<br>`readers: Load` | 6 |
| [unit\_dungeonmatch](XML-unit_dungeonmatch) | `(path passed in)`<br>`readers: Load` | 6 |
| [unit\_dungeonmissiondata](XML-unit_dungeonmissiondata) | `(path passed in)`<br>`readers: Load, Create` | 19 |
| [unit\_dungeonrewardcoupon](XML-unit_dungeonrewardcoupon) | `(path passed in)`<br>`readers: Load, ReadValueList` | 5 |
| [unit\_<br>dungeonroomshutdowncontext](XML-unit_dungeonroomshutdowncontext) | `(path passed in)`<br>`readers: FUN_140343eb0` | 1 |
| [unit\_gameevent](XML-unit_gameevent) | `(path passed in)`<br>`readers: vfunc_2,`<br>`FUN_1403c31c0, ReadRpsData`<br>`...` | 76 |
| [unit\_gameeventbase](XML-unit_gameeventbase) | `(path passed in)`<br>`readers: LoadXml` | 9 |
| [unit\_gameeventcontext](XML-unit_gameeventcontext) | `(path passed in)`<br>`readers: Load, LoadRewards,`<br>`LoadDance ...` | 51 |
| [unit\_guilddef\_2](XML-unit_guilddef_2) | `(path passed in)`<br>`readers: FUN_1404d54e0` | 5 |
| [unit\_itemdatastruct](XML-unit_itemdatastruct) | `(path passed in)`<br>`readers: Load, LoadXml,`<br>`LoadElement ...` | 167 |
| [unit\_itemdatatable](XML-unit_itemdatatable) | `(path passed in)`<br>`readers: LoadModelFile,`<br>`LoadItemFile` | 2 |
| [unit\_itemgift](XML-unit_itemgift) | `(path passed in)`<br>`readers: vfunc_4` | 3 |
| [unit\_itemoptiondata\_2](XML-unit_itemoptiondata_2) | `(path passed in)`<br>`readers: FUN_1405d2590,`<br>`Load` | 9 |
| [unit\_mailtextutil](XML-unit_mailtextutil) | `(path passed in)`<br>`readers: Load` | 4 |
| [unit\_meratmarketbasketinfo](XML-unit_meratmarketbasketinfo) | `(path passed in)`<br>`readers: LoadXml,`<br>`LoadUgcXml, FUN_1406a4b50` | 15 |
| [unit\_npcdata](XML-unit_npcdata) | `(path passed in)`<br>`readers: Load, LoadXml` | 106 |
| [unit\_npcshopdata](XML-unit_npcshopdata) | `(path passed in)`<br>`readers: Read, ?,`<br>`FUN_1406e4fa0` | 12 (4 partial) |
| [unit\_reactordata](XML-unit_reactordata) | `(path passed in)`<br>`readers: FUN_14076a1e0` | 1 |
| [unit\_scriptcontent](XML-unit_scriptcontent) | `(path passed in)`<br>`readers: vfunc_2, LoadXml` | 21 |
| [unit\_setiteminfo](XML-unit_setiteminfo) | `(path passed in)`<br>`readers: Load` | 4 |
| [unit\_setitemoptionpart](XML-unit_setitemoptionpart) | `(path passed in)`<br>`readers: Load` | 6 |
| [unit\_shopcategorytable](XML-unit_shopcategorytable) | `(path passed in)`<br>`readers: Load,`<br>`LoadCategories, LoadTabs` | 13 |
| [unit\_skillattackdata](XML-unit_skillattackdata) | `(path passed in)`<br>`readers: Load` | 70 |
| [unit\_skillleveldata](XML-unit_skillleveldata) | `(path passed in)`<br>`readers: Load, LoadElement` | 107 |
| [unit\_skilloverlapcompare](XML-unit_skilloverlapcompare) | `(path passed in)`<br>`readers: FUN_1407e5e70` | 1 |
| [unit\_systemmailcontent](XML-unit_systemmailcontent) | `(path passed in)`<br>`readers: FUN_140851c40` | 4 |
| [unit\_talkscript](XML-unit_talkscript) | `(path passed in)`<br>`readers: FUN_140859160,`<br>`FUN_140857f20, FUN_140858440` | 13 |
| [unit\_ugccubecategorytable](XML-unit_ugccubecategorytable) | `(path passed in)`<br>`readers: ReadTab, LoadMenus` | 9 |
| [unit\_ugcdesigntable](XML-unit_ugcdesigntable) | `(path passed in)`<br>`readers: Parse, Reload` | 12 |
| [unit\_ugcmapdata\_2](XML-unit_ugcmapdata_2) | `(path passed in)`<br>`readers: ?` | 30 (16 partial) |
| [unit\_nigfxlocalizemanager](XML-unit_nigfxlocalizemanager) | `(path passed in)`<br>`readers: ParseStringXml` | 2 |
| [unit\_uialignwidget](XML-unit_uialignwidget) | `(path passed in)`<br>`readers: FUN_1422e6960` | 4 |
| [unit\_worldmapmanager](XML-unit_worldmapmanager) | `(path passed in)`<br>`readers: LoadWorldMapFiles` | 12 |
| [unit\_unit\_140266860\_<br>sharedptredrecords](XML-unit_unit_140266860_sharedptredrecords) | `(path passed in)`<br>`readers: FUN_140266aa0` | 1 |
| [unit\_unit\_140269c30\_<br>shopmailpricevalue](XML-unit_unit_140269c30_shopmailpricevalue) | `(path passed in)`<br>`readers: LoadXml` | 2 |
| [unit\_unit\_14072bdc0\_<br>instrumenttable](XML-unit_unit_14072bdc0_instrumenttable) | `(path passed in)`<br>`readers: ?` | 19 |
| [unit\_unit\_1408001f0\_<br>skillrangeandtarget](XML-unit_unit_1408001f0_skillrangeandtarget) | `(path passed in)`<br>`readers: Load, LoadElement` | 21 |
| [unit\_unit\_1408d5040\_<br>usereventcoreloader](XML-unit_unit_1408d5040_usereventcoreloader) | `(path passed in)`<br>`readers: FUN_1408d5040` | 10 |
| [unit\_unit\_140dfef30\_<br>ugcoxevent](XML-unit_unit_140dfef30_ugcoxevent) | `(path passed in)`<br>`readers: FUN_140e01f10` | 1 |
| [unit\_unit\_140e3efd0\_<br>uiadpushdialog](XML-unit_unit_140e3efd0_uiadpushdialog) | `(path passed in)`<br>`readers: vfunc_4, vfunc_5` | 4 |
| [unit\_unit\_1413a6010](XML-unit_unit_1413a6010) | `(path passed in)`<br>`readers: vfunc_2` | 4 |
| [unit\_unit\_1413a6580](XML-unit_unit_1413a6580) | `(path passed in)`<br>`readers: vfunc_2` | 1 |
| [unit\_unit\_1413a6e30](XML-unit_unit_1413a6e30) | `(path passed in)`<br>`readers: vfunc_2` | 2 |
| [unit\_unit\_1413a8370](XML-unit_unit_1413a8370) | `(path passed in)`<br>`readers: vfunc_2` | 12 |
| [unit\_unit\_1413a9a50](XML-unit_unit_1413a9a50) | `(path passed in)`<br>`readers: vfunc_2` | 2 |
| [unit\_unit\_1413a9df0](XML-unit_unit_1413a9df0) | `(path passed in)`<br>`readers: vfunc_2` | 14 |
| [unit\_unit\_1413a9df0\_2](XML-unit_unit_1413a9df0_2) | `(path passed in)`<br>`readers: vfunc_2` | 9 |
| [unit\_unit\_141851ba0](XML-unit_unit_141851ba0) | `(path passed in)`<br>`readers: FUN_141851db0` | 4 |
| [pattern \_s\_\_<br>ugcmappackageinfo](XML-pattern-_s__ugcmappackageinfo) | `./Data/Xml/ExportedUGCMap/`<br>`%s.xml`<br>`LoadExportedUGCMap` | 6 |
| [pattern \_s\_\_fielddatacli](XML-pattern-_s__fielddatacli) | `./Data/Xml/MapXblock/`<br>`%s.xml`<br>`LoadXBlock` | 21 |
| [pattern \_08d\_\_unit\_<br>140781d80\_ridingtable](XML-pattern-_08d__unit_140781d80_ridingtable) | `./Data/Xml/Riding/`<br>`%08d.xml`<br>`LoadRiding,`<br>`LoadRidingEffectDummy` | 34 |
| [benchmark](XML-benchmark) | `./Data/Xml/Table/`<br>`benchmark.xml`<br>`FUN_1412438f0` | 5 |
| [benchmarkOption](XML-benchmarkOption) | `./Data/Xml/Table/`<br>`benchmarkOption.xml`<br>`FUN_1412438f0` | 5 |
| [DefaultKey](XML-DefaultKey) | `./Data/Xml/Table/default/`<br>`DefaultKey.xml`<br>`OnKeyTable` | 5 |
| [DefaultPSKey](XML-DefaultPSKey) | `./Data/Xml/Table/default/`<br>`DefaultPSKey.xml`<br>`OnKeyTable` | 5 |
| [DefaultXboxKey](XML-DefaultXboxKey) | `./Data/Xml/Table/default/`<br>`DefaultXboxKey.xml`<br>`OnKeyTable` | 5 |
| [fieldData](XML-fieldData) | `./Data/Xml/Table/`<br>`fieldData.xml`<br>`FUN_1418226b0, LoadFieldData` | 81 (5 partial) |
| [pattern FieldMetaData\_\_<br>tableexporter](XML-pattern-FieldMetaData__tableexporter) | `./Data/Xml/Table/{0}/`<br>`FieldMetaData.xml`<br>`FUN_1418226b0` | 81 (5 partial) |
| [customize](XML-customize) | `./data/xml/camera/`<br>`customize.xml`<br>`LoadCustomizeCamera` | 6 |
| [SkillCompactControl](XML-SkillCompactControl) | `./data/xml/table/`<br>`SkillCompactControl.xml`<br>`Load` | 5 |
| [TestCamerValue](XML-TestCamerValue) | `./data/xml/table/`<br>`TestCamerValue.xml`<br>`FUN_140aea4c0` | 13 |
| [magicPath](XML-magicPath) | `./data/xml/table/`<br>`magicPath.xml`<br>`LoadMagicPath` | 23 |
| [mapSpawnTag](XML-mapSpawnTag) | `./data/xml/table/`<br>`mapSpawnTag.xml`<br>`LoadMapSpawnTag` | 14 (5 partial) |
| [ignorepackfile](XML-ignorepackfile) | `./data/xmldebug/`<br>`ignorepackfile.xml`<br>`InitInstance` | 160 (11 partial) |
| [ignorepackfile\_cn](XML-ignorepackfile_cn) | `./data/xmldebug/`<br>`ignorepackfile_cn.xml`<br>`InitInstance` | 160 (11 partial) |
| [AccountOption](XML-AccountOption) | `AccountOption.xml`<br>`LoadAccountOption` | 1 |
| [AdventureLevelAbility](XML-AdventureLevelAbility) | `AdventureLevelAbility.xml`<br>`LoadAbility` | 1 |
| [AdventureLevelMission](XML-AdventureLevelMission) | `AdventureLevelMission.xml`<br>`LoadMission` | 1 |
| [AdventureLevelReward](XML-AdventureLevelReward) | `AdventureLevelReward.xml`<br>`LoadReward` | 2 |
| [AttendGiftData](XML-AttendGiftData) | `AttendGiftData.xml`<br>`Load` | 6 |
| [AutoActionPricePackage](XML-AutoActionPricePackage) | `AutoActionPricePackage.xml`<br>`LoadPackages` | 5 |
| [CAchieveGradeData first<br>Achieve](XML-CAchieveGradeData-first-Achieve) | `CAchieveGradeData first`<br>`Achieve.xml`<br>`Load` | 19 |
| [CharacterAbility](XML-CharacterAbility) | `CharacterAbility.xml`<br>`LoadCharacterAbility` | 7 |
| [CharacterAbilityCategory](XML-CharacterAbilityCategory) | `CharacterAbilityCategory.xml`<br>`LoadCharacterAbilityCategory` | 5 |
| [CharacterOption](XML-CharacterOption) | `CharacterOption.xml`<br>`LoadCharacterOption` | 1 |
| [ShaderVer](XML-ShaderVer) | `Config/ShaderVer.xml`<br>`PrepareShaderCache` | 1 |
| [CooltimeTable](XML-CooltimeTable) | `CooltimeTable.xml`<br>`Load` | 7 |
| [CostumeSet](XML-CostumeSet) | `CostumeSet.xml`<br>`LoadXml` | 7 |
| [DebugChatCommand](XML-DebugChatCommand) | `DebugChatCommand.xml`<br>`LoadDebugChatCommand` | 5 |
| [DropIcon](XML-DropIcon) | `DropIcon.xml`<br>`Get` | 3 |
| [DungeonConfig](XML-DungeonConfig) | `DungeonConfig.xml`<br>`LoadConfig` | 86 |
| [DungeonRankReward](XML-DungeonRankReward) | `DungeonRankReward.xml`<br>`LoadRankRewards` | 87 |
| [DungeonRewardCoupon](XML-DungeonRewardCoupon) | `DungeonRewardCoupon.xml`<br>`LoadCoupons` | 83 |
| [DungeonRoom](XML-DungeonRoom) | `DungeonRoom.xml`<br>`LoadRooms` | 87 |
| [DungeonRoundData](XML-DungeonRoundData) | `DungeonRoundData.xml`<br>`LoadRoundGroups` | 87 |
| [DungeonSeason](XML-DungeonSeason) | `DungeonSeason.xml`<br>`LoadSeasons` | 87 |
| [Eff\_AfterImage](XML-Eff_AfterImage) | `Eff_AfterImage.xml`<br>`ShowEffectAfterimage` | 6 |
| [EventSound](XML-EventSound) | `EventSound.xml`<br>`Load` | 16 |
| [ExpBaseTable](XML-ExpBaseTable) | `ExpBaseTable.xml`<br>`LoadReward` | 2 |
| [FieldMetaData](XML-FieldMetaData) | `FieldMetaData.xml`<br>`LoadFieldMetaData` | 19 |
| [FieldWarData](XML-FieldWarData) | `FieldWarData.xml`<br>`Load` | 13 |
| [GameEvent](XML-GameEvent) | `GameEvent.xml`<br>`FUN_1418226b0` | 81 (5 partial) |
| [GameOption](XML-GameOption) | `GameOption.xml`<br>`LoadGameOption,`<br>`FUN_141242f60` | 6 |
| [GuildBuff](XML-GuildBuff) | `GuildBuff.xml`<br>`LoadGuildBuff` | 12 |
| [GuildContribution](XML-GuildContribution) | `GuildContribution.xml`<br>`LoadGuildContribution` | 6 |
| [GuildEvent](XML-GuildEvent) | `GuildEvent.xml`<br>`LoadGuildEvent` | 4 |
| [GuildHouse](XML-GuildHouse) | `GuildHouse.xml`<br>`LoadGuildHouse` | 12 |
| [GuildNpc](XML-GuildNpc) | `GuildNpc.xml`<br>`LoadGuildNpc` | 10 |
| [GuildProperty](XML-GuildProperty) | `GuildProperty.xml`<br>`LoadGuildProperty` | 24 |
| [GuildQuestRewardFactor](XML-GuildQuestRewardFactor) | `GuildQuestRewardFactor.xml`<br>`LoadGuildQuestRewardFactor` | 11 (5 partial) |
| [GuildRaid](XML-GuildRaid) | `GuildRaid.xml`<br>`LoadGuildRaid` | 9 |
| [Housing](XML-Housing) | `Housing.xml`<br>`LoadHousing` | 1 |
| [IndividualArena](XML-IndividualArena) | `IndividualArena.xml`<br>`Load` | 13 |
| [InstrumentCategoryInfo](XML-InstrumentCategoryInfo) | `InstrumentCategoryInfo.xml`<br>`LoadCategories` | 1 |
| [InstrumentInfo](XML-InstrumentInfo) | `InstrumentInfo.xml`<br>`LoadInstruments` | 1 |
| [InteractObject](XML-InteractObject) | `InteractObject.xml`<br>`Load, LoadAll` | 74 |
| [InteractObject\_mastery](XML-InteractObject_mastery) | `InteractObject_mastery.xml`<br>`LoadAll` | 72 |
| [ItemChangeBeauty](XML-ItemChangeBeauty) | `ItemChangeBeauty.xml`<br>`Load` | 22 |
| [ItemData](XML-ItemData) | `ItemData.xml`<br>`Load` | 38 |
| [ItemEnchantTransform](XML-ItemEnchantTransform) | `ItemEnchantTransform.xml`<br>`LoadItemEnchantTransform` | 13 |
| [ItemExchangeScrollTable](XML-ItemExchangeScrollTable) | `ItemExchangeScrollTable.xml`<br>`Load` | 12 |
| [ItemGemProperty\_charEffect](XML-ItemGemProperty_charEffect) | `ItemGemProperty_charEffect.xml`<br>`Load` | 12 |
| [ItemGemProperty\_effect](XML-ItemGemProperty_effect) | `ItemGemProperty_effect.xml`<br>`Load` | 12 |
| [ItemGemProperty\_swim](XML-ItemGemProperty_swim) | `ItemGemProperty_swim.xml`<br>`Load` | 12 |
| [ItemGemProperty\_tomb](XML-ItemGemProperty_tomb) | `ItemGemProperty_tomb.xml`<br>`Load` | 12 |
| [ItemOptionConstant](XML-ItemOptionConstant) | `ItemOptionConstant.xml`<br>`LoadItemOptionConstant` | 9 |
| [MaidExp](XML-MaidExp) | `MaidExp.xml`<br>`Load` | 29 |
| [MaidGradeInfo](XML-MaidGradeInfo) | `MaidGradeInfo.xml`<br>`Load` | 28 |
| [MaidManufactureMessage](XML-MaidManufactureMessage) | `MaidManufactureMessage.xml`<br>`Load` | 29 |
| [MaidProperty](XML-MaidProperty) | `MaidProperty.xml`<br>`Load` | 29 |
| [MaidPropertyString](XML-MaidPropertyString) | `MaidPropertyString.xml`<br>`Load` | 29 |
| [MaidRecipe](XML-MaidRecipe) | `MaidRecipe.xml`<br>`Load` | 28 |
| [MaidRecipeGroup](XML-MaidRecipeGroup) | `MaidRecipeGroup.xml`<br>`Load` | 28 |
| [MaidSalary](XML-MaidSalary) | `MaidSalary.xml`<br>`Load` | 7 |
| [MapContinentTable](XML-MapContinentTable) | `MapContinentTable.xml`<br>`Load` | 4 |
| [MentoringConfig](XML-MentoringConfig) | `MentoringConfig.xml`<br>`Load` | 5 |
| [MusicScore](XML-MusicScore) | `MusicScore.xml`<br>`LoadMusicScore` | 1 |
| [NpcDataTable\_cpp\_Init \_<br>File not found<br>NpcRegionSpawnData](XML-NpcDataTable_cpp_Init-_-File-not-found-NpcRegionSpawnData) | `NpcDataTable.cpp:Init :`<br>`File not found`<br>`NpcRegionSpawnData.xml`<br>`LoadRegionSpawn` | 6 |
| [NpcRegionSpawnData](XML-NpcRegionSpawnData) | `NpcRegionSpawnData.xml`<br>`LoadRegionSpawn` | 6 |
| [ObjectData](XML-ObjectData) | `ObjectData.xml`<br>`Load` | 3 |
| [Optimization](XML-Optimization) | `Optimization.xml`<br>`LoadOptimization` | 11 (11 partial) |
| [QuestData](XML-QuestData) | `QuestData.xml`<br>`LoadQuestData` | 91 |
| [QuestDescription\_final](XML-QuestDescription_final) | `QuestDescription_final.xml`<br>`LoadQuestDescription` | 3 |
| [QuestGroupTable](XML-QuestGroupTable) | `QuestGroupTable.xml`<br>`LoadQuestGroupTable` | 3 |
| [QuestMaskNpc](XML-QuestMaskNpc) | `QuestMaskNpc.xml`<br>`Load` | 6 |
| [QuestMaskPortal](XML-QuestMaskPortal) | `QuestMaskPortal.xml`<br>`Load` | 6 |
| [RewardContent](XML-RewardContent) | `RewardContent.xml`<br>`ReadContents` | 15 |
| [RewardContentExpStaticTable](XML-RewardContentExpStaticTable) | `RewardContentExpStaticTable.xml`<br>`LoadReward` | 2 |
| [RewardContentItemTable](XML-RewardContentItemTable) | `RewardContentItemTable.xml`<br>`ReadItemTable` | 15 |
| [RewardContentMesoStaticTable](XML-RewardContentMesoStaticTable) | `RewardContentMesoStaticTable.xml`<br>`Load` | 15 |
| [RewardContentMesoTable](XML-RewardContentMesoTable) | `RewardContentMesoTable.xml`<br>`Load` | 15 |
| [RewardPreview\_boss](XML-RewardPreview_boss) | `RewardPreview_boss.xml`<br>`LoadBoss` | 5 |
| [RewardPreview\_dungeon](XML-RewardPreview_dungeon) | `RewardPreview_dungeon.xml`<br>`LoadDungeon` | 5 |
| [pattern SeasonData\_\_0\_\_\_<br>seasondatatable](XML-pattern-SeasonData__0___seasondatatable) | `SeasonData_{0}.xml`<br>`Load` | 7 |
| [SeasonReward\_mapleSurvival](XML-SeasonReward_mapleSurvival) | `SeasonReward_mapleSurvival.xml`<br>`ReadRewards` | 9 |
| [SetItemName](XML-SetItemName) | `SetItemName.xml`<br>`Load, GetSetItemName` | 16 |
| [SidePopupTalk](XML-SidePopupTalk) | `SidePopupTalk.xml`<br>`Init` | 15 (5 partial) |
| [StateEffectPC](XML-StateEffectPC) | `StateEffectPC.xml`<br>`Load` | 4 |
| [TriggerVoice](XML-TriggerVoice) | `TriggerVoice.xml`<br>`Load` | 16 |
| [UGCMapSetItem](XML-UGCMapSetItem) | `UGCMapSetItem.xml`<br>`LoadUGCMapSetItem` | 8 |
| [UGCMapSetItemName](XML-UGCMapSetItemName) | `UGCMapSetItemName.xml`<br>`Load, GetUGCMapSetItemName` | 16 |
| [UnlimitedEnchantOption](XML-UnlimitedEnchantOption) | `UnlimitedEnchantOption.xml`<br>`Load` | 8 |
| [achieveCategory](XML-achieveCategory) | `achieveCategory.xml`<br>`Load` | 12 |
| [achieveDescription](XML-achieveDescription) | `achieveDescription.xml`<br>`LoadDesc` | 5 |
| [arcadeGame](XML-arcadeGame) | `arcadeGame.xml`<br>`LoadMain` | 5 |
| [arcadeGameRecord](XML-arcadeGameRecord) | `arcadeGameRecord.xml`<br>`LoadRecord` | 6 |
| [arcadeReward](XML-arcadeReward) | `arcadeReward.xml`<br>`LoadReward` | 5 |
| [bankType](XML-bankType) | `bankType.xml`<br>`LoadBankType` | 4 |
| [banner](XML-banner) | `banner.xml`<br>`LoadTable` | 11 |
| [blackMarketSearchableItemID](XML-blackMarketSearchableItemID) | `blackMarketSearchableItemID.xml`<br>`LoadBlackMarketSearchable` | 5 |
| [changeJob](XML-changeJob) | `changeJob.xml`<br>`Load` | 15 |
| [chapterBook](XML-chapterBook) | `chapterBook.xml`<br>`Load` | 8 |
| [characterCreateSelect](XML-characterCreateSelect) | `characterCreateSelect.xml`<br>`LoadCharacterCreateSelect` | 15 |
| [chatCommand](XML-chatCommand) | `chatCommand.xml`<br>`Load` | 8 (1 partial) |
| [clubBuff](XML-clubBuff) | `clubBuff.xml`<br>`LoadClubBuff` | 3 |
| [colorConstants](XML-colorConstants) | `colorConstants.xml`<br>`LoadFiles` | 7 |
| [colorPalette](XML-colorPalette) | `colorPalette.xml`<br>`Load` | 38 |
| [commonExpTable](XML-commonExpTable) | `commonExpTable.xml`<br>`LoadCommonExp` | 3 |
| [constants](XML-constants) | `constants.xml`<br>`LoadFiles` | 7 |
| [coupleEmotion](XML-coupleEmotion) | `coupleEmotion.xml`<br>`Load` | 10 |
| [defaultItems](XML-defaultItems) | `defaultItems.xml`<br>`Load` | 9 |
| [dungeonCategory](XML-dungeonCategory) | `dungeonCategory.xml`<br>`Load` | 2 |
| [effectLimitCount](XML-effectLimitCount) | `effectLimitCount.xml`<br>`LoadLimitCount` | 6 |
| [effectOption](XML-effectOption) | `effectOption.xml`<br>`LoadOption` | 1 |
| [effect\_benchmark](XML-effect_benchmark) | `effect_benchmark.xml`<br>`LoadBenchmark` | 2 |
| [enchantLimitTable](XML-enchantLimitTable) | `enchantLimitTable.xml`<br>`Load` | 9 |
| [enchantScroll](XML-enchantScroll) | `enchantScroll.xml`<br>`LoadScrolls` | 17 |
| [enchantScrollRecipe](XML-enchantScrollRecipe) | `enchantScrollRecipe.xml`<br>`LoadRecipes` | 16 |
| [fame](XML-fame) | `fame.xml`<br>`LoadFame` | 19 |
| [fameDef](XML-fameDef) | `fameDef.xml`<br>`LoadFameDef` | 19 |
| [fameLimit](XML-fameLimit) | `fameLimit.xml`<br>`LoadFameLimit` | 19 |
| [fameLog](XML-fameLog) | `fameLog.xml`<br>`LoadFameLog` | 19 |
| [famePickMethod](XML-famePickMethod) | `famePickMethod.xml`<br>`LoadPickMethod` | 25 |
| [feature](XML-feature) | `feature.xml`<br>`LoadFeature` | 1 |
| [feature\_setting](XML-feature_setting) | `feature_setting.xml`<br>`LoadFeatureSetting` | 1 |
| [fieldMission](XML-fieldMission) | `fieldMission.xml`<br>`Load` | 4 |
| [fish](XML-fish) | `fish.xml`<br>`LoadFish` | 24 |
| [fishHabitat](XML-fishHabitat) | `fishHabitat.xml`<br>`LoadHabitats` | 2 |
| [fishingRod](XML-fishingRod) | `fishingRod.xml`<br>`LoadRods` | 24 |
| [fishingSpot](XML-fishingSpot) | `fishingSpot.xml`<br>`LoadSpots` | 24 |
| [gacha\_info](XML-gacha_info) | `gacha_info.xml`<br>`Load` | 19 |
| [gameMenu](XML-gameMenu) | `gameMenu.xml`<br>`LoadXml` | 5 |
| [gameOptionLocale](XML-gameOptionLocale) | `gameOptionLocale.xml`<br>`LoadGameOptionLocale` | 4 |
| [gameRankingCategory](XML-gameRankingCategory) | `gameRankingCategory.xml`<br>`LoadGameRankingCategory` | 8 |
| [glideData](XML-glideData) | `glideData.xml`<br>`LoadGlideData` | 75 |
| [globalDropItemBox\_Final](XML-globalDropItemBox_Final) | `globalDropItemBox_Final.xml`<br>`LoadGlobalBoxes` | 46 |
| [globalDropItemSet\_Final](XML-globalDropItemSet_Final) | `globalDropItemSet_Final.xml`<br>`LoadGlobalGroups` | 46 |
| [guide](XML-guide) | `guide.xml`<br>`Load` | 6 |
| [hideAndSeek](XML-hideAndSeek) | `hideAndSeek.xml`<br>`LoadHideAndSeek` | 2 |
| [hitSound](XML-hitSound) | `hitSound.xml`<br>`Load` | 16 |
| [individualItemDrop\_Final](XML-individualItemDrop_Final) | `individualItemDrop_Final.xml`<br>`LoadIndividualBoxes` | 46 |
| [introMovie](XML-introMovie) | `introMovie.xml`<br>`LoadIntroMovie` | 7 |
| [itemBreakIngredient](XML-itemBreakIngredient) | `itemBreakIngredient.xml`<br>`LoadBreakItems` | 2 |
| [itemDefine](XML-itemDefine) | `itemDefine.xml`<br>`LoadItemDefine` | 3 |
| [itemExtraction](XML-itemExtraction) | `itemExtraction.xml`<br>`Load` | 3 |
| [itemGemstoneUpgrade](XML-itemGemstoneUpgrade) | `itemGemstoneUpgrade.xml`<br>`Load` | 9 |
| [itemLapenshardUpgrade](XML-itemLapenshardUpgrade) | `itemLapenshardUpgrade.xml`<br>`Load` | 11 |
| [itemMergeOptionBase](XML-itemMergeOptionBase) | `itemMergeOptionBase.xml`<br>`LoadItemMergeOptionBase` | 12 |
| [itemName](XML-itemName) | `itemName.xml`<br>`LoadItemNames,`<br>`LoadItemNameIds` | 7 |
| [itemOptionSkillTier](XML-itemOptionSkillTier) | `itemOptionSkillTier.xml`<br>`LoadItemOptionSkillTier` | 3 |
| [itemOptionVariation](XML-itemOptionVariation) | `itemOptionVariation.xml`<br>`LoadItemOptionVariation` | 5 |
| [itemRePackingScroll](XML-itemRePackingScroll) | `itemRePackingScroll.xml`<br>`Load` | 7 |
| [itemRemakeScroll](XML-itemRemakeScroll) | `itemRemakeScroll.xml`<br>`Load` | 10 |
| [itemSocket](XML-itemSocket) | `itemSocket.xml`<br>`Load` | 6 |
| [itemSocketScroll](XML-itemSocketScroll) | `itemSocketScroll.xml`<br>`Load` | 10 |
| [itemWebfinder](XML-itemWebfinder) | `itemWebfinder.xml`<br>`LoadItem` | 5 |
| [job](XML-job) | `job.xml`<br>`Load` | 25 |
| [jobConditionTable](XML-jobConditionTable) | `jobConditionTable.xml`<br>`Load` | 4 |
| [jobPreview](XML-jobPreview) | `jobPreview.xml`<br>`LoadJobPreview` | 4 |
| [keySetting](XML-keySetting) | `keySetting.xml`<br>`LoadKeySettingTable` | 8 |
| [pattern keySetting\_\_0\_\_\_<br>keytable](XML-pattern-keySetting__0___keytable) | `keySetting_{0}.xml`<br>`SaveKeySetting,`<br>`LoadKeySetting` | 3 |
| [korDynamicAction](XML-korDynamicAction) | `korDynamicAction.xml`<br>`Load` | 7 |
| [korItemDescription](XML-korItemDescription) | `korItemDescription.xml`<br>`Load, GetItemDescription` | 16 |
| [korJobDescription](XML-korJobDescription) | `korJobDescription.xml`<br>`LoadJobDescription` | 1 |
| [learningQuest](XML-learningQuest) | `learningQuest.xml`<br>`Load` | 13 |
| [loadingImage](XML-loadingImage) | `loadingImage.xml`<br>`Load` | 7 |
| [lobbyField](XML-lobbyField) | `lobbyField.xml`<br>`Load` | 1 |
| [mastery](XML-mastery) | `mastery.xml`<br>`LoadMastery` | 7 |
| [masteryDifferentialFactor](XML-masteryDifferentialFactor) | `masteryDifferentialFactor.xml`<br>`LoadDifferentials` | 3 |
| [masteryReceipe](XML-masteryReceipe) | `masteryReceipe.xml`<br>`LoadReceipes` | 23 |
| [masteryUGCHousing](XML-masteryUGCHousing) | `masteryUGCHousing.xml`<br>`LoadMastery` | 3 |
| [monsterWebfinder\_Mob](XML-monsterWebfinder_Mob) | `monsterWebfinder_Mob.xml`<br>`LoadMob` | 5 |
| [monsterWebfinder\_Npc](XML-monsterWebfinder_Npc) | `monsterWebfinder_Npc.xml`<br>`LoadNpc` | 5 |
| [multicontrol](XML-multicontrol) | `multicontrol.xml`<br>`LoadMultiControl` | 2 |
| [nametagSymbol](XML-nametagSymbol) | `nametagSymbol.xml`<br>`Load` | 12 |
| [nextExp](XML-nextExp) | `nextExp.xml`<br>`LoadNextExp` | 1 |
| [npcName](XML-npcName) | `npcName.xml`<br>`LoadNpcName` | 1 |
| [pcEffectDummy](XML-pcEffectDummy) | `pcEffectDummy.xml`<br>`Load` | 1 |
| [petCollectGroup](XML-petCollectGroup) | `petCollectGroup.xml`<br>`Load` | 2 |
| [petEvolution](XML-petEvolution) | `petEvolution.xml`<br>`LoadPetEvolution` | 1 |
| [petExp](XML-petExp) | `petExp.xml`<br>`LoadPetExp` | 7 |
| [petProperty](XML-petProperty) | `petProperty.xml`<br>`LoadProperties` | 23 |
| [pitchSound](XML-pitchSound) | `pitchSound.xml`<br>`Load` | 16 |
| [pvpRankingDuelMode](XML-pvpRankingDuelMode) | `pvpRankingDuelMode.xml`<br>`Load` | 7 |
| [questToFieldTable](XML-questToFieldTable) | `questToFieldTable.xml`<br>`LoadQuestToField` | 2 |
| [reactor](XML-reactor) | `reactor.xml`<br>`Load` | 11 |
| [reactorState](XML-reactorState) | `reactorState.xml`<br>`Load` | 11 |
| [recommendContents](XML-recommendContents) | `recommendContents.xml`<br>`FUN_140f85ba0` | 9 |
| [recommendItem<br>smartRecommendShop](XML-recommendItem-smartRecommendShop) | `recommendItem`<br>`smartRecommendShop.xml`<br>`FUN_140815ac0` | 10 |
| [requireItem<br>smartRecommendShop](XML-requireItem-smartRecommendShop) | `requireItem`<br>`smartRecommendShop.xml`<br>`FUN_140815ac0` | 10 |
| [serverList](XML-serverList) | `serverList.xml`<br>`Load` | 2 |
| [shop\_Maid](XML-shop_Maid) | `shop_Maid.xml`<br>`Load` | 7 |
| [shop\_UGCAll](XML-shop_UGCAll) | `shop_UGCAll.xml`<br>`Load` | 7 |
| [shop\_beautyCoupon](XML-shop_beautyCoupon) | `shop_beautyCoupon.xml`<br>`LoadShopBeautyCoupon` | 4 |
| [shop\_gacha](XML-shop_gacha) | `shop_gacha.xml`<br>`FUN_1406df690` | 65 |
| [shop\_gacha\_info](XML-shop_gacha_info) | `shop_gacha_info.xml`<br>`FUN_1406df690` | 65 |
| [shop\_game](XML-shop_game) | `shop_game.xml`<br>`FUN_1406df690` | 65 |
| [shop\_game\_info](XML-shop_game_info) | `shop_game_info.xml`<br>`FUN_1406df690` | 65 |
| [shop\_meratGroup](XML-shop_meratGroup) | `shop_meratGroup.xml`<br>`LoadShopMeratGroup` | 4 |
| [shop\_specialRandom](XML-shop_specialRandom) | `shop_specialRandom.xml`<br>`FUN_1406df690` | 65 |
| [shop\_specialRandom\_info](XML-shop_specialRandom_info) | `shop_specialRandom_info.xml`<br>`FUN_1406df690` | 65 |
| [shop\_specialRandom\_new](XML-shop_specialRandom_new) | `shop_specialRandom_new.xml`<br>`FUN_1406df690` | 65 |
| [skillAutoDistribute](XML-skillAutoDistribute) | `skillAutoDistribute.xml`<br>`LoadAutoDistribute` | 11 |
| [skillSet](XML-skillSet) | `skillSet.xml`<br>`Load` | 9 |
| [smartPush](XML-smartPush) | `smartPush.xml`<br>`Load` | 12 |
| [smartRecommendShop](XML-smartRecommendShop) | `smartRecommendShop.xml`<br>`FUN_140815690` | 10 |
| [specialAbilityStringTable](XML-specialAbilityStringTable) | `specialAbilityStringTable.xml`<br>`LoadSpecialAbilityStringTable` | 7 |
| [stance](XML-stance) | `stance.xml`<br>`Load` | 8 |
| [statStringTable](XML-statStringTable) | `statStringTable.xml`<br>`LoadStatDefinitions` | 7 |
| [storybook](XML-storybook) | `storybook.xml`<br>`Load` | 10 |
| [string](XML-string) | `string.xml`<br>`Load` | 16 |
| [stringAdditionalDescription](XML-stringAdditionalDescription) | `stringAdditionalDescription.xml`<br>`Load` | 16 |
| [stringGuide](XML-stringGuide) | `stringGuide.xml`<br>`FUN_14195b970` | 4 |
| [stringSkillDescription](XML-stringSkillDescription) | `stringSkillDescription.xml`<br>`Load, GetSkillDescription` | 16 |
| [stringSpecialAbilityName](XML-stringSpecialAbilityName) | `stringSpecialAbilityName.xml`<br>`LoadStringSpecialAbilityName` | 2 |
| [stringStatName](XML-stringStatName) | `stringStatName.xml`<br>`LoadStatNames` | 2 |
| [systemMail](XML-systemMail) | `systemMail.xml`<br>`Load` | 16 |
| [systemMailContent](XML-systemMailContent) | `systemMailContent.xml`<br>`LoadSystemMailContent` | 4 |
| [systemSound](XML-systemSound) | `systemSound.xml`<br>`Load` | 16 |
| [tailEffect](XML-tailEffect) | `tailEffect.xml`<br>`Load` | 5 |
| [testConstants](XML-testConstants) | `testConstants.xml`<br>`LoadFiles` | 7 |
| [timeEventData](XML-timeEventData) | `timeEventData.xml`<br>`FUN_1418226b0` | 81 (5 partial) |
| [titleTag](XML-titleTag) | `titleTag.xml`<br>`Load` | 4 |
| [ugcBackground](XML-ugcBackground) | `ugcBackground.xml`<br>`LoadBg` | 10 |
| [ugcCubeDefaultCategory](XML-ugcCubeDefaultCategory) | `ugcCubeDefaultCategory.xml`<br>`LoadInteriors` | 4 |
| [ugcHousingCamera](XML-ugcHousingCamera) | `ugcHousingCamera.xml`<br>`LoadCamera` | 7 |
| [ugcHousingExtendArea](XML-ugcHousingExtendArea) | `ugcHousingExtendArea.xml`<br>`LoadArea` | 3 |
| [ugcHousingExtendHeight](XML-ugcHousingExtendHeight) | `ugcHousingExtendHeight.xml`<br>`LoadHeight` | 2 |
| [ugcHousingLight](XML-ugcHousingLight) | `ugcHousingLight.xml`<br>`LoadLight` | 6 |
| [ugcHousingPointReward](XML-ugcHousingPointReward) | `ugcHousingPointReward.xml`<br>`LoadRewards` | 4 |
| [uiMaterialSound](XML-uiMaterialSound) | `uiMaterialSound.xml`<br>`LoadUiMaterialSound` | 2 |
| [userConditionEvent](XML-userConditionEvent) | `userConditionEvent.xml`<br>`Load` | 16 |
| [pattern userStat\_d\_\_stat](XML-pattern-userStat_d__stat) | `userStat%d.xml`<br>`LoadUserStats` | 1 |
| [version](XML-version) | `version.xml`<br>`FUN_141ad93b0` | 1 |
| [vipBenefitEffectTable](XML-vipBenefitEffectTable) | `vipBenefitEffectTable.xml`<br>`LoadBenefitEffects` | 7 |
| [vipBenefitItemTable](XML-vipBenefitItemTable) | `vipBenefitItemTable.xml`<br>`LoadBenefitItems` | 9 |
| [vipGoodsTable](XML-vipGoodsTable) | `vipGoodsTable.xml`<br>`LoadGoods` | 21 |
| [weddingExp](XML-weddingExp) | `weddingExp.xml`<br>`LoadExp` | 28 |
| [weddingMaintenance](XML-weddingMaintenance) | `weddingMaintenance.xml`<br>`LoadMaintenance` | 24 |
| [weddingPackage](XML-weddingPackage) | `weddingPackage.xml`<br>`LoadPackage` | 28 |
| [weddingReward](XML-weddingReward) | `weddingReward.xml`<br>`LoadReward` | 28 |
| [weddingSkill](XML-weddingSkill) | `weddingSkill.xml`<br>`LoadSkill` | 24 |
| [worldMapFieldNameInfo](XML-worldMapFieldNameInfo) | `worldMapFieldNameInfo.xml`<br>`LoadFieldNameInfo` | 6 |
| [worldmap](XML-worldmap) | `worldmap.xml`<br>`LoadWorldMapNames` | 2 |
| [pattern \_0\_03d\_\_\_<br>itemdatatable](XML-pattern-_0_03d___itemdatatable) | `{0:03d}.xml`<br>`LoadItemDataFile` | 45 |
| [pattern \_0\_\_\_stringtable](XML-pattern-_0___stringtable) | `{0}.xml`<br>`Load` | 16 |
