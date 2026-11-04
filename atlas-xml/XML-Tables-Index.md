# XML data table atlas

Schema of the client's TinyXML data tables, extracted from the decompiled `src/` tree. Each page is one data file (or one source unit whose path is passed in from elsewhere). See also [XML Enums](XML-Enums) for the recovered enum value lists.

Attribute rows are per reader call, so a schema shared by several variants of one table (for example `shop_*_info.xml` vs `shop_game.xml`) is repeated on each variant page. `(path passed in)` means the unit builds the file name at run time and no literal `.xml` name is visible in that unit.

## Overview

| Tables | Attributes | Fully typed | Partial | Enums with values |
|---:|---:|---:|---:|---:|
369 | 6008 | 5911 | 97 | 27

## Tables

| Table | File | Source | Loader | Attributes | Partial |
|---|---|---|---|---:|---:|
| [XML pattern _08d__objectdata](XML-pattern-_08d__objectdata) | `%08d.xml` | `src/ms2/commonfiles/objectdata.cpp` | `FUN_140704ec0 0x140704ec0` | 53 | 0 |
| [XML pattern _s_d__uimessenger](XML-pattern-_s_d__uimessenger) | `%s%d.xml` | `src/ms2/client/ms2/uimessenger.cpp` | `FUN_141a26a00 0x141a26a00, FUN_141a27570 0x141a27570` | 39 | 1 |
| [XML pattern _08d__camera](XML-pattern-_08d__camera) | `%s/%08d.xml` | `src/ms2/client/ms2/camera.cpp` | `LoadMapLocalTargetCamera 0x140aec0e0, LoadMapCamera 0x140aebb30` | 18 | 0 |
| [XML pattern _08u__emotiondata](XML-pattern-_08u__emotiondata) | `%s/%08u.xml` | `src/ms2/client/ms2/emotiondata.cpp` | `ReadEmotionGroup 0x1411be610` | 17 | 0 |
| [XML unit_actioncameradata](XML-unit_actioncameradata) | `(path passed in)` | `src/ms2/client/ms2/actioncameradata.cpp` | `readers: Load 0x140943890` | 1 | 0 |
| [XML unit_actioncontainer](XML-unit_actioncontainer) | `(path passed in)` | `src/ms2/client/ms2/actioncontainer.cpp` | `readers: LoadXml 0x140948b80, Create 0x1409493b0` | 2 | 0 |
| [XML unit_afterimageeffectparam](XML-unit_afterimageeffectparam) | `(path passed in)` | `src/ms2/client/ms2/afterimageeffectparam.cpp` | `readers: vfunc_1 0x140987520` | 6 | 0 |
| [XML unit_beameffectparam](XML-unit_beameffectparam) | `(path passed in)` | `src/ms2/client/ms2/beameffectparam.cpp` | `readers: vfunc_1 0x140a0c3a0` | 3 | 0 |
| [XML unit_cameramoveeffectparam](XML-unit_cameramoveeffectparam) | `(path passed in)` | `src/ms2/client/ms2/cameramoveeffectparam.cpp` | `readers: vfunc_1 0x140afe8f0` | 5 | 0 |
| [XML unit_chaoslighttransitiondata](XML-unit_chaoslighttransitiondata) | `(path passed in)` | `src/ms2/client/ms2/chaoslighttransitiondata.cpp` | `readers: vfunc_1 0x141045a60` | 10 | 0 |
| [XML unit_decoeditservice](XML-unit_decoeditservice) | `(path passed in)` | `src/ms2/client/ms2/decoeditservice.cpp` | `readers: LoadXml 0x14116fef0` | 2 | 0 |
| [XML unit_effectdummy](XML-unit_effectdummy) | `(path passed in)` | `src/ms2/client/ms2/effectdummy.cpp` | `readers: Parse 0x140a511b0` | 7 | 0 |
| [XML unit_effectservice](XML-unit_effectservice) | `(path passed in)` | `src/ms2/client/ms2/effectservice.cpp` | `readers: vfunc_1 0x1411a0290` | 10 | 0 |
| [XML unit_fielddatacli](XML-unit_fielddatacli) | `(path passed in)` | `src/ms2/client/ms2/fielddatacli.cpp` | `readers: vfunc_1 0x140a55500` | 42 | 0 |
| [XML unit_fogeffectparam](XML-unit_fogeffectparam) | `(path passed in)` | `src/ms2/client/ms2/fogeffectparam.cpp` | `readers: vfunc_1 0x141220910` | 2 | 0 |
| [XML unit_gameeventcli](XML-unit_gameeventcli) | `(path passed in)` | `src/ms2/client/ms2/gameeventcli.cpp` | `readers: Load 0x140cea090` | 6 | 0 |
| [XML unit_gameobjecteffectnifctx](XML-unit_gameobjecteffectnifctx) | `(path passed in)` | `src/ms2/client/ms2/gameobjecteffectnifctx.cpp` | `readers: LoadXml 0x140474740` | 5 | 0 |
| [XML unit_gaussianblureffectparam](XML-unit_gaussianblureffectparam) | `(path passed in)` | `src/ms2/client/ms2/gaussianblureffectparam.cpp` | `readers: vfunc_1 0x140cfd300` | 2 | 0 |
| [XML unit_groundeffectdata](XML-unit_groundeffectdata) | `(path passed in)` | `src/ms2/client/ms2/groundeffectdata.cpp` | `readers: Load 0x141377760` | 1 | 0 |
| [XML unit_guideaction](XML-unit_guideaction) | `(path passed in)` | `src/ms2/client/ms2/guideaction.cpp` | `readers: vfunc_2 0x141382ea0, vfunc_2 0x141383000, vfunc_2 0x1413831b0 ...` | 38 | 0 |
| [XML unit_guideentity_9](XML-unit_guideentity_9) | `(path passed in)` | `src/ms2/client/ms2/guideentity_9.cpp` | `readers: vfunc_2 0x1413a5670, Load 0x1413a33c0` | 8 | 0 |
| [XML unit_instrumentmanager](XML-unit_instrumentmanager) | `(path passed in)` | `src/ms2/client/ms2/instrumentmanager.cpp` | `readers: ?` | 1 | 1 |
| [XML unit_interactobject](XML-unit_interactobject) | `(path passed in)` | `src/ms2/client/ms2/interactobject.cpp` | `readers: FUN_141400800 0x141400800` | 4 | 0 |
| [XML unit_lighteffectparam](XML-unit_lighteffectparam) | `(path passed in)` | `src/ms2/client/ms2/lighteffectparam.cpp` | `readers: vfunc_1 0x141449600` | 12 | 2 |
| [XML unit_lightningeffectparam](XML-unit_lightningeffectparam) | `(path passed in)` | `src/ms2/client/ms2/lightningeffectparam.cpp` | `readers: vfunc_1 0x14144b880` | 8 | 0 |
| [XML unit_monochromeeffectparam](XML-unit_monochromeeffectparam) | `(path passed in)` | `src/ms2/client/ms2/monochromeeffectparam.cpp` | `readers: vfunc_1 0x141487730` | 2 | 0 |
| [XML unit_nifeffectparam](XML-unit_nifeffectparam) | `(path passed in)` | `src/ms2/client/ms2/nifeffectparam.cpp` | `readers: vfunc_1 0x141548b90` | 28 | 4 |
| [XML unit_npcdatacli](XML-unit_npcdatacli) | `(path passed in)` | `src/ms2/client/ms2/npcdatacli.cpp` | `readers: LoadXml 0x140a7c420` | 17 | 0 |
| [XML unit_posteffectparam](XML-unit_posteffectparam) | `(path passed in)` | `src/ms2/client/ms2/posteffectparam.cpp` | `readers: vfunc_1 0x140dbcc40` | 4 | 0 |
| [XML unit_postshimmerrenderstep](XML-unit_postshimmerrenderstep) | `(path passed in)` | `src/ms2/client/ms2/postprocessing/postshimmerrenderstep.cpp` | `readers: vfunc_1 0x140c8fa20` | 5 | 0 |
| [XML unit_radialblureffectparam](XML-unit_radialblureffectparam) | `(path passed in)` | `src/ms2/client/ms2/radialblureffectparam.cpp` | `readers: vfunc_1 0x1416ec180` | 2 | 0 |
| [XML unit_ribboneffectparam](XML-unit_ribboneffectparam) | `(path passed in)` | `src/ms2/client/ms2/ribboneffectparam.cpp` | `readers: vfunc_1 0x141701410` | 4 | 0 |
| [XML unit_screenmaskingeffectparam](XML-unit_screenmaskingeffectparam) | `(path passed in)` | `src/ms2/client/ms2/screenmaskingeffectparam.cpp` | `readers: vfunc_1 0x140dca130` | 3 | 0 |
| [XML unit_scripttable](XML-unit_scripttable) | `(path passed in)` | `src/ms2/client/ms2/scripttable.cpp` | `readers: Load 0x141020ce0` | 2 | 0 |
| [XML unit_soundeventmgr](XML-unit_soundeventmgr) | `(path passed in)` | `src/ms2/client/ms2/soundeventmgr.cpp` | `readers: vfunc_1 0x141775af0, FUN_141776330 0x141776330, FUN_1417764c0 0x1417764c0` | 12 | 0 |
| [XML unit_soundmusiceffectparam](XML-unit_soundmusiceffectparam) | `(path passed in)` | `src/ms2/client/ms2/soundmusiceffectparam.cpp` | `readers: vfunc_1 0x14178fdb0` | 6 | 0 |
| [XML unit_statuseffectparam](XML-unit_statuseffectparam) | `(path passed in)` | `src/ms2/client/ms2/statuseffectparam.cpp` | `readers: vfunc_1 0x1418010a0` | 1 | 0 |
| [XML unit_stringtable](XML-unit_stringtable) | `(path passed in)` | `src/ms2/client/ms2/stringtable.cpp` | `readers: LoadDescEntries 0x141815a20, FUN_141815b30 0x141815b30, FUN_141814a20 0x141814a20` | 4 | 0 |
| [XML unit_swoosheffectparam](XML-unit_swoosheffectparam) | `(path passed in)` | `src/ms2/client/ms2/swoosheffectparam.cpp` | `readers: vfunc_1 0x14181d010` | 7 | 0 |
| [XML unit_textureoverrideeffectparam](XML-unit_textureoverrideeffectparam) | `(path passed in)` | `src/ms2/client/ms2/textureoverrideeffectparam.cpp` | `readers: vfunc_1 0x14184b590` | 1 | 0 |
| [XML unit_transitioneffectparam](XML-unit_transitioneffectparam) | `(path passed in)` | `src/ms2/client/ms2/transitioneffectparam.cpp` | `readers: FUN_14185f0b0 0x14185f0b0` | 1 | 0 |
| [XML unit_triggeractioncli](XML-unit_triggeractioncli) | `(path passed in)` | `src/ms2/client/ms2/triggeractioncli.cpp` | `readers: vfunc_2 0x140de5010, Create 0x140de5690, vfunc_2 0x140de5aa0 ...` | 8 | 0 |
| [XML unit_triggercli](XML-unit_triggercli) | `(path passed in)` | `src/ms2/client/ms2/triggercli.cpp` | `readers: LoadState 0x14119b140` | 1 | 0 |
| [XML unit_uiachievedialog](XML-unit_uiachievedialog) | `(path passed in)` | `src/ms2/client/ms2/uiachievedialog.cpp` | `readers: vfunc_54 0x1418a88b0` | 1 | 0 |
| [XML unit_uiarcademaindialog](XML-unit_uiarcademaindialog) | `(path passed in)` | `src/ms2/client/ms2/uiarcademaindialog.cpp` | `readers: FUN_140ef80f0 0x140ef80f0` | 4 | 0 |
| [XML unit_uicommon](XML-unit_uicommon) | `(path passed in)` | `src/ms2/client/ms2/uicommon.cpp` | `readers: FUN_141901660 0x141901660` | 3 | 0 |
| [XML unit_uidebugguidedialog](XML-unit_uidebugguidedialog) | `(path passed in)` | `src/ms2/client/ms2/uidebugguidedialog.cpp` | `readers: Read 0x1412864c0, Read 0x141286520, Read 0x141286780` | 8 | 0 |
| [XML unit_uidungeoncategory](XML-unit_uidungeoncategory) | `(path passed in)` | `src/ms2/client/ms2/uidungeoncategory.cpp` | `readers: vfunc_54 0x140c0b920` | 1 | 0 |
| [XML unit_uigroupmessenger](XML-unit_uigroupmessenger) | `(path passed in)` | `src/ms2/client/ms2/uigroupmessenger.cpp` | `readers: vfunc_54 0x141948980, vfunc_54 0x141950c60` | 13 | 0 |
| [XML unit_uimaidrecipelistdialog](XML-unit_uimaidrecipelistdialog) | `(path passed in)` | `src/ms2/client/ms2/uimaidrecipelistdialog.cpp` | `readers: FUN_1412e1bd0 0x1412e1bd0, FUN_1412dffb0 0x1412dffb0, FUN_1412dfc40 0x1412dfc40` | 9 | 0 |
| [XML unit_uimainplayerinfo](XML-unit_uimainplayerinfo) | `(path passed in)` | `src/ms2/client/ms2/uimainplayerinfo.cpp` | `readers: vfunc_54 0x1419eeb80` | 2 | 0 |
| [XML unit_uimeratmarketdialog](XML-unit_uimeratmarketdialog) | `(path passed in)` | `src/ms2/client/ms2/uimeratmarketdialog.cpp` | `readers: LoadSampleScore 0x1413077f0` | 1 | 0 |
| [XML unit_uimessenger](XML-unit_uimessenger) | `(path passed in)` | `src/ms2/client/ms2/uimessenger.cpp` | `readers: vfunc_54 0x141a09af0` | 7 | 0 |
| [XML unit_uisnowmaneventdialog](XML-unit_uisnowmaneventdialog) | `(path passed in)` | `src/ms2/client/ms2/uisnowmaneventdialog.cpp` | `readers: FUN_140e96a90 0x140e96a90` | 3 | 0 |
| [XML unit_vibrateeffectparam](XML-unit_vibrateeffectparam) | `(path passed in)` | `src/ms2/client/ms2/vibrateeffectparam.cpp` | `readers: vfunc_1 0x141b72690` | 4 | 0 |
| [XML unit_weathereffectparam](XML-unit_weathereffectparam) | `(path passed in)` | `src/ms2/client/ms2/weathereffectparam.cpp` | `readers: vfunc_1 0x141b772a0` | 1 | 0 |
| [XML unit_webguide](XML-unit_webguide) | `(path passed in)` | `src/ms2/client/ms2/webguide.cpp` | `readers: LoadXml 0x141b81b70` | 2 | 0 |
| [XML unit_weddingmanager](XML-unit_weddingmanager) | `(path passed in)` | `src/ms2/client/ms2/weddingmanager.cpp` | `readers: ReadTicketMail 0x141b873c0` | 6 | 0 |
| [XML unit_achievedata](XML-unit_achievedata) | `(path passed in)` | `src/ms2/commonfiles/achievedata.cpp` | `readers: LoadClient 0x14015cff0` | 14 | 0 |
| [XML unit_additionalactionadditional](XML-unit_additionalactionadditional) | `(path passed in)` | `src/ms2/commonfiles/additionalactionadditional.cpp` | `readers: Load 0x140170160, Load 0x140170a10, Load 0x140170c60 ...` | 238 | 0 |
| [XML unit_blackmarketitemoption](XML-unit_blackmarketitemoption) | `(path passed in)` | `src/ms2/commonfiles/blackmarketitemoption.cpp` | `readers: Load 0x1401c3da0, ReadTabs 0x1401c4670` | 11 | 0 |
| [XML unit_characterdecaldata](XML-unit_characterdecaldata) | `(path passed in)` | `src/ms2/commonfiles/characterdecaldata.cpp` | `readers: FUN_1401e4090 0x1401e4090` | 1 | 0 |
| [XML unit_commonstruct_wa](XML-unit_commonstruct_wa) | `(path passed in)` | `src/ms2/commonfiles/commonstruct_wa.cpp` | `readers: vfunc_2 0x14026ae40` | 3 | 0 |
| [XML unit_conditionutil](XML-unit_conditionutil) | `(path passed in)` | `src/ms2/commonfiles/conditionutil.cpp` | `readers: Load 0x14029ea20` | 6 | 0 |
| [XML unit_dungeonmatch](XML-unit_dungeonmatch) | `(path passed in)` | `src/ms2/commonfiles/dungeonmatch.cpp` | `readers: Load 0x140314350` | 6 | 0 |
| [XML unit_dungeonmissiondata](XML-unit_dungeonmissiondata) | `(path passed in)` | `src/ms2/commonfiles/dungeonmissiondata.cpp` | `readers: Load 0x140314960, Create 0x140314d60, Load 0x140314fd0 ...` | 19 | 0 |
| [XML unit_dungeonrewardcoupon](XML-unit_dungeonrewardcoupon) | `(path passed in)` | `src/ms2/commonfiles/dungeonrewardcoupon.cpp` | `readers: Load 0x14031c5b0, ReadValueList 0x14031c740` | 5 | 0 |
| [XML unit_dungeonroomshutdowncontext](XML-unit_dungeonroomshutdowncontext) | `(path passed in)` | `src/ms2/commonfiles/dungeonroomshutdowncontext.cpp` | `readers: FUN_140343eb0 0x140343eb0` | 1 | 0 |
| [XML unit_gameevent](XML-unit_gameevent) | `(path passed in)` | `src/ms2/commonfiles/gameevent.cpp` | `readers: vfunc_2 0x1403bcd70, vfunc_2 0x1403be0e0, vfunc_2 0x1403c07b0 ...` | 76 | 0 |
| [XML unit_gameeventbase](XML-unit_gameeventbase) | `(path passed in)` | `src/ms2/commonfiles/gameeventbase.cpp` | `readers: LoadXml 0x1402e1f40` | 9 | 0 |
| [XML unit_gameeventcontext](XML-unit_gameeventcontext) | `(path passed in)` | `src/ms2/commonfiles/gameeventcontext.cpp` | `readers: Load 0x1403fc6a0, LoadRewards 0x1403fc7c0, Load 0x1403fd750 ...` | 51 | 0 |
| [XML unit_guilddef_2](XML-unit_guilddef_2) | `(path passed in)` | `src/ms2/commonfiles/guilddef_2.cpp` | `readers: FUN_1404d54e0 0x1404d54e0` | 5 | 0 |
| [XML unit_itemdatastruct](XML-unit_itemdatastruct) | `(path passed in)` | `src/ms2/commonfiles/itemdatastruct.cpp` | `readers: Load 0x140543730, Load 0x140543ca0, Load 0x140544b70 ...` | 167 | 0 |
| [XML unit_itemdatatable](XML-unit_itemdatatable) | `(path passed in)` | `src/ms2/commonfiles/itemdatatable.cpp` | `readers: LoadModelFile 0x14055f970, LoadItemFile 0x140558060` | 2 | 0 |
| [XML unit_itemgift](XML-unit_itemgift) | `(path passed in)` | `src/ms2/commonfiles/itemgift.cpp` | `readers: vfunc_4 0x1405b3b70, vfunc_4 0x1405b3c90` | 3 | 0 |
| [XML unit_itemoptiondata_2](XML-unit_itemoptiondata_2) | `(path passed in)` | `src/ms2/commonfiles/itemoptiondata_2.cpp` | `readers: FUN_1405d2590 0x1405d2590, Load 0x1405d3d00` | 9 | 0 |
| [XML unit_mailtextutil](XML-unit_mailtextutil) | `(path passed in)` | `src/ms2/commonfiles/mailtextutil.cpp` | `readers: Load 0x14065b240` | 4 | 0 |
| [XML unit_meratmarketbasketinfo](XML-unit_meratmarketbasketinfo) | `(path passed in)` | `src/ms2/commonfiles/meratmarketbasketinfo.cpp` | `readers: LoadXml 0x1406a12a0, LoadXml 0x1406a2900, LoadUgcXml 0x1406a2c50 ...` | 15 | 0 |
| [XML unit_npcdata](XML-unit_npcdata) | `(path passed in)` | `src/ms2/commonfiles/npcdata.cpp` | `readers: Load 0x1406cade0, LoadXml 0x1406cae60` | 106 | 0 |
| [XML unit_npcshopdata](XML-unit_npcshopdata) | `(path passed in)` | `src/ms2/commonfiles/npcshopdata.cpp` | `readers: Read 0x1406e2600, ?, FUN_1406e4fa0 0x1406e4fa0` | 12 | 4 |
| [XML unit_reactordata](XML-unit_reactordata) | `(path passed in)` | `src/ms2/commonfiles/reactordata.cpp` | `readers: FUN_14076a1e0 0x14076a1e0` | 1 | 0 |
| [XML unit_scriptcontent](XML-unit_scriptcontent) | `(path passed in)` | `src/ms2/commonfiles/scriptcontent.cpp` | `readers: vfunc_2 0x14078cfd0, LoadXml 0x14078d7c0, vfunc_2 0x14078de70` | 21 | 0 |
| [XML unit_setiteminfo](XML-unit_setiteminfo) | `(path passed in)` | `src/ms2/commonfiles/setiteminfo.cpp` | `readers: Load 0x1407ad2f0` | 4 | 0 |
| [XML unit_setitemoptionpart](XML-unit_setitemoptionpart) | `(path passed in)` | `src/ms2/commonfiles/setitemoptionpart.cpp` | `readers: Load 0x1407bc580` | 6 | 0 |
| [XML unit_shopcategorytable](XML-unit_shopcategorytable) | `(path passed in)` | `src/ms2/commonfiles/shopcategorytable.cpp` | `readers: Load 0x1407ca080, Load 0x1407ca590, LoadCategories 0x1407cad10 ...` | 13 | 0 |
| [XML unit_skillattackdata](XML-unit_skillattackdata) | `(path passed in)` | `src/ms2/commonfiles/skillattackdata.cpp` | `readers: Load 0x1407e1a50, Load 0x1407df190, Load 0x1407e1220 ...` | 70 | 0 |
| [XML unit_skillleveldata](XML-unit_skillleveldata) | `(path passed in)` | `src/ms2/commonfiles/skillleveldata.cpp` | `readers: Load 0x140801c40, Load 0x140802210, Load 0x140802830 ...` | 107 | 0 |
| [XML unit_skilloverlapcompare](XML-unit_skilloverlapcompare) | `(path passed in)` | `src/ms2/commonfiles/skilloverlapcompare.cpp` | `readers: FUN_1407e5e70 0x1407e5e70` | 1 | 0 |
| [XML unit_systemmailcontent](XML-unit_systemmailcontent) | `(path passed in)` | `src/ms2/commonfiles/systemmailcontent.cpp` | `readers: FUN_140851c40 0x140851c40` | 4 | 0 |
| [XML unit_talkscript](XML-unit_talkscript) | `(path passed in)` | `src/ms2/commonfiles/talkscript.cpp` | `readers: FUN_140859160 0x140859160, FUN_140857f20 0x140857f20, FUN_140858440 0x140858440` | 13 | 0 |
| [XML unit_ugccubecategorytable](XML-unit_ugccubecategorytable) | `(path passed in)` | `src/ms2/commonfiles/ugccubecategorytable.cpp` | `readers: ReadTab 0x140887530, LoadMenus 0x140886af0` | 9 | 0 |
| [XML unit_ugcdesigntable](XML-unit_ugcdesigntable) | `(path passed in)` | `src/ms2/commonfiles/ugcdesigntable.cpp` | `readers: Parse 0x14089e270, Reload 0x14089e630` | 12 | 0 |
| [XML unit_ugcmapdata_2](XML-unit_ugcmapdata_2) | `(path passed in)` | `src/ms2/commonfiles/ugcmapdata_2.cpp` | `readers: ?` | 30 | 16 |
| [XML unit_nigfxlocalizemanager](XML-unit_nigfxlocalizemanager) | `(path passed in)` | `src/ms2/gfxui/nigfxlocalizemanager.cpp` | `readers: ParseStringXml 0x1422ebc80` | 2 | 0 |
| [XML unit_uialignwidget](XML-unit_uialignwidget) | `(path passed in)` | `src/ms2/gfxui/uialignwidget.cpp` | `readers: FUN_1422e6960 0x1422e6960` | 4 | 0 |
| [XML unit_worldmapmanager](XML-unit_worldmapmanager) | `(path passed in)` | `src/ms2/guess/worldmapmanager.cpp` | `readers: LoadWorldMapFiles 0x141b95640` | 12 | 0 |
| [XML unit_unit_140266860_sharedptredrecords](XML-unit_unit_140266860_sharedptredrecords) | `(path passed in)` | `src/ms2/unnamed/unit_140266860_sharedptredrecords.cpp` | `readers: FUN_140266aa0 0x140266aa0` | 1 | 0 |
| [XML unit_unit_140269c30_shopmailpricevalue](XML-unit_unit_140269c30_shopmailpricevalue) | `(path passed in)` | `src/ms2/unnamed/unit_140269c30_shopmailpricevalue.cpp` | `readers: LoadXml 0x140269d30` | 2 | 0 |
| [XML unit_unit_14072bdc0_instrumenttable](XML-unit_unit_14072bdc0_instrumenttable) | `(path passed in)` | `src/ms2/unnamed/unit_14072bdc0_instrumenttable.cpp` | `readers: ?` | 19 | 0 |
| [XML unit_unit_1408001f0_skillrangeandtarget](XML-unit_unit_1408001f0_skillrangeandtarget) | `(path passed in)` | `src/ms2/unnamed/unit_1408001f0_skillrangeandtarget.cpp` | `readers: Load 0x1408003b0, LoadElement 0x140800b50` | 21 | 0 |
| [XML unit_unit_1408d5040_usereventcoreloader](XML-unit_unit_1408d5040_usereventcoreloader) | `(path passed in)` | `src/ms2/unnamed/unit_1408d5040_usereventcoreloader.cpp` | `readers: FUN_1408d5040 0x1408d5040` | 10 | 0 |
| [XML unit_unit_140dfef30_ugcoxevent](XML-unit_unit_140dfef30_ugcoxevent) | `(path passed in)` | `src/ms2/unnamed/unit_140dfef30_ugcoxevent.cpp` | `readers: FUN_140e01f10 0x140e01f10` | 1 | 0 |
| [XML unit_unit_140e3efd0_uiadpushdialog](XML-unit_unit_140e3efd0_uiadpushdialog) | `(path passed in)` | `src/ms2/unnamed/unit_140e3efd0_uiadpushdialog.cpp` | `readers: vfunc_4 0x140e3f590, vfunc_5 0x140e437f0` | 4 | 0 |
| [XML unit_unit_1413a6010](XML-unit_unit_1413a6010) | `(path passed in)` | `src/ms2/unnamed/unit_1413a6010.cpp` | `readers: vfunc_2 0x1413a6480` | 4 | 0 |
| [XML unit_unit_1413a6580](XML-unit_unit_1413a6580) | `(path passed in)` | `src/ms2/unnamed/unit_1413a6580.cpp` | `readers: vfunc_2 0x1413a6670` | 1 | 0 |
| [XML unit_unit_1413a6e30](XML-unit_unit_1413a6e30) | `(path passed in)` | `src/ms2/unnamed/unit_1413a6e30.cpp` | `readers: vfunc_2 0x1413a6f30` | 2 | 0 |
| [XML unit_unit_1413a8370](XML-unit_unit_1413a8370) | `(path passed in)` | `src/ms2/unnamed/unit_1413a8370.cpp` | `readers: vfunc_2 0x1413a89b0, vfunc_2 0x1413a9070, vfunc_2 0x1413a93d0 ...` | 12 | 0 |
| [XML unit_unit_1413a9a50](XML-unit_unit_1413a9a50) | `(path passed in)` | `src/ms2/unnamed/unit_1413a9a50.cpp` | `readers: vfunc_2 0x1413a9c70` | 2 | 0 |
| [XML unit_unit_1413a9df0](XML-unit_unit_1413a9df0) | `(path passed in)` | `src/ms2/unnamed/unit_1413a9df0.cpp` | `readers: vfunc_2 0x1413aa890, vfunc_2 0x1413aab00, vfunc_2 0x1413aad30 ...` | 14 | 0 |
| [XML unit_unit_1413a9df0_2](XML-unit_unit_1413a9df0_2) | `(path passed in)` | `src/ms2/unnamed/unit_1413a9df0_2.cpp` | `readers: vfunc_2 0x1413acef0, vfunc_2 0x1413ada00, vfunc_2 0x1413adf00 ...` | 9 | 0 |
| [XML unit_unit_141851ba0](XML-unit_unit_141851ba0) | `(path passed in)` | `src/ms2/unnamed/unit_141851ba0.cpp` | `readers: FUN_141851db0 0x141851db0` | 4 | 0 |
| [XML pattern _s__ugcmappackageinfo](XML-pattern-_s__ugcmappackageinfo) | `./Data/Xml/ExportedUGCMap/%s.xml` | `src/ms2/commonfiles/ugcmappackageinfo.cpp` | `LoadExportedUGCMap 0x1408b9cb0` | 6 | 0 |
| [XML pattern _s__fielddatacli](XML-pattern-_s__fielddatacli) | `./Data/Xml/MapXblock/%s.xml` | `src/ms2/client/ms2/fielddatacli.cpp` | `LoadXBlock 0x140a56690` | 21 | 0 |
| [XML pattern _08d__unit_140781d80_ridingtable](XML-pattern-_08d__unit_140781d80_ridingtable) | `./Data/Xml/Riding/%08d.xml` | `src/ms2/unnamed/unit_140781d80_ridingtable.cpp` | `LoadRiding 0x140784a20, LoadRidingEffectDummy 0x140784de0` | 34 | 0 |
| [XML benchmark](XML-benchmark) | `./Data/Xml/Table/benchmark.xml` | `src/ms2/client/ms2/gameoption.cpp` | `FUN_1412438f0 0x1412438f0` | 5 | 0 |
| [XML benchmarkOption](XML-benchmarkOption) | `./Data/Xml/Table/benchmarkOption.xml` | `src/ms2/client/ms2/gameoption.cpp` | `FUN_1412438f0 0x1412438f0` | 5 | 0 |
| [XML DefaultKey](XML-DefaultKey) | `./Data/Xml/Table/default/DefaultKey.xml` | `src/ms2/client/ms2/keytable.cpp` | `OnKeyTable 0x141428bb0` | 5 | 0 |
| [XML DefaultPSKey](XML-DefaultPSKey) | `./Data/Xml/Table/default/DefaultPSKey.xml` | `src/ms2/client/ms2/keytable.cpp` | `OnKeyTable 0x141428bb0` | 5 | 0 |
| [XML DefaultXboxKey](XML-DefaultXboxKey) | `./Data/Xml/Table/default/DefaultXboxKey.xml` | `src/ms2/client/ms2/keytable.cpp` | `OnKeyTable 0x141428bb0` | 5 | 0 |
| [XML fieldData](XML-fieldData) | `./Data/Xml/Table/fieldData.xml` | `src/ms2/client/ms2/tableexporter.cpp, src/ms2/commonfiles/fielddata.cpp` | `FUN_1418226b0 0x1418226b0, LoadFieldData 0x140373d50` | 81 | 5 |
| [XML pattern FieldMetaData__tableexporter](XML-pattern-FieldMetaData__tableexporter) | `./Data/Xml/Table/{0}/FieldMetaData.xml` | `src/ms2/client/ms2/tableexporter.cpp` | `FUN_1418226b0 0x1418226b0` | 81 | 5 |
| [XML customize](XML-customize) | `./data/xml/camera/customize.xml` | `src/ms2/client/ms2/uicameraeditdialog.cpp` | `LoadCustomizeCamera 0x1418de2b0` | 6 | 0 |
| [XML SkillCompactControl](XML-SkillCompactControl) | `./data/xml/table/SkillCompactControl.xml` | `src/ms2/commonfiles/skillcompactcontroltable.cpp` | `Load 0x140dca800` | 5 | 0 |
| [XML TestCamerValue](XML-TestCamerValue) | `./data/xml/table/TestCamerValue.xml` | `src/ms2/client/ms2/camera.cpp` | `FUN_140aea4c0 0x140aea4c0` | 13 | 0 |
| [XML magicPath](XML-magicPath) | `./data/xml/table/magicPath.xml` | `src/ms2/client/ms2/magicdata.cpp` | `LoadMagicPath 0x14145c4d0` | 23 | 0 |
| [XML mapSpawnTag](XML-mapSpawnTag) | `./data/xml/table/mapSpawnTag.xml` | `src/ms2/commonfiles/fielddata.cpp` | `LoadMapSpawnTag 0x140373340` | 14 | 5 |
| [XML ignorepackfile](XML-ignorepackfile) | `./data/xmldebug/ignorepackfile.xml` | `src/ms2/client/ms2/ms2.cpp` | `InitInstance 0x14148f360` | 160 | 11 |
| [XML ignorepackfile_cn](XML-ignorepackfile_cn) | `./data/xmldebug/ignorepackfile_cn.xml` | `src/ms2/client/ms2/ms2.cpp` | `InitInstance 0x14148f360` | 160 | 11 |
| [XML AccountOption](XML-AccountOption) | `AccountOption.xml` | `src/ms2/client/ms2/gameoption.cpp` | `LoadAccountOption 0x141242570` | 1 | 0 |
| [XML AdventureLevelAbility](XML-AdventureLevelAbility) | `AdventureLevelAbility.xml` | `src/ms2/commonfiles/adventureleveltablehelper.cpp` | `LoadAbility 0x140196550` | 1 | 0 |
| [XML AdventureLevelMission](XML-AdventureLevelMission) | `AdventureLevelMission.xml` | `src/ms2/commonfiles/adventureleveltablehelper.cpp` | `LoadMission 0x1401968b0` | 1 | 0 |
| [XML AdventureLevelReward](XML-AdventureLevelReward) | `AdventureLevelReward.xml` | `src/ms2/commonfiles/adventureleveltablehelper.cpp` | `LoadReward 0x1401961c0` | 2 | 0 |
| [XML AttendGiftData](XML-AttendGiftData) | `AttendGiftData.xml` | `src/ms2/commonfiles/attendgiftdatagroup.cpp` | `Load 0x1401ae2f0` | 6 | 0 |
| [XML AutoActionPricePackage](XML-AutoActionPricePackage) | `AutoActionPricePackage.xml` | `src/ms2/client/ms2/smartpushtable.cpp` | `LoadPackages 0x140810d30` | 5 | 0 |
| [XML CAchieveGradeData first Achieve](XML-CAchieveGradeData-first-Achieve) | `CAchieveGradeData first Achieve.xml` | `src/ms2/commonfiles/achievedata.cpp` | `Load 0x14015c270` | 19 | 0 |
| [XML CharacterAbility](XML-CharacterAbility) | `CharacterAbility.xml` | `src/ms2/commonfiles/characterability.cpp` | `LoadCharacterAbility 0x1401dfd40` | 7 | 0 |
| [XML CharacterAbilityCategory](XML-CharacterAbilityCategory) | `CharacterAbilityCategory.xml` | `src/ms2/commonfiles/characterability.cpp` | `LoadCharacterAbilityCategory 0x1401df860` | 5 | 0 |
| [XML CharacterOption](XML-CharacterOption) | `CharacterOption.xml` | `src/ms2/client/ms2/gameoption.cpp` | `LoadCharacterOption 0x141242990` | 1 | 0 |
| [XML ShaderVer](XML-ShaderVer) | `Config/ShaderVer.xml` | `src/ms2/client/ms2/ms2.cpp` | `PrepareShaderCache 0x14148a9a0` | 1 | 0 |
| [XML CooltimeTable](XML-CooltimeTable) | `CooltimeTable.xml` | `src/ms2/commonfiles/cooltimemanager.cpp` | `Load 0x140a40a40` | 7 | 0 |
| [XML CostumeSet](XML-CostumeSet) | `CostumeSet.xml` | `src/ms2/unnamed/unit_140535bc0_costumesettable.cpp` | `LoadXml 0x1405361e0` | 7 | 0 |
| [XML DebugChatCommand](XML-DebugChatCommand) | `DebugChatCommand.xml` | `src/ms2/client/ms2/uimessenger.cpp` | `LoadDebugChatCommand 0x141a0d930` | 5 | 0 |
| [XML DropIcon](XML-DropIcon) | `DropIcon.xml` | `src/ms2/client/ms2/dropitemdata.cpp` | `Get 0x1411929e0` | 3 | 0 |
| [XML DungeonConfig](XML-DungeonConfig) | `DungeonConfig.xml` | `src/ms2/commonfiles/dungeonroom.cpp` | `LoadConfig 0x14031fe80` | 86 | 0 |
| [XML DungeonRankReward](XML-DungeonRankReward) | `DungeonRankReward.xml` | `src/ms2/commonfiles/dungeonroom.cpp` | `LoadRankRewards 0x140320050` | 87 | 0 |
| [XML DungeonRewardCoupon](XML-DungeonRewardCoupon) | `DungeonRewardCoupon.xml` | `src/ms2/commonfiles/dungeonroom.cpp` | `LoadCoupons 0x140322000` | 83 | 0 |
| [XML DungeonRoom](XML-DungeonRoom) | `DungeonRoom.xml` | `src/ms2/commonfiles/dungeonroom.cpp` | `LoadRooms 0x14031f8a0` | 87 | 0 |
| [XML DungeonRoundData](XML-DungeonRoundData) | `DungeonRoundData.xml` | `src/ms2/commonfiles/dungeonroom.cpp` | `LoadRoundGroups 0x140320340` | 87 | 0 |
| [XML DungeonSeason](XML-DungeonSeason) | `DungeonSeason.xml` | `src/ms2/commonfiles/dungeonroom.cpp` | `LoadSeasons 0x14031fbf0` | 87 | 0 |
| [XML Eff_AfterImage](XML-Eff_AfterImage) | `Eff_AfterImage.xml` | `src/ms2/client/ms2/usercommandcli.cpp` | `ShowEffectAfterimage 0x1413687d0` | 6 | 0 |
| [XML EventSound](XML-EventSound) | `EventSound.xml` | `src/ms2/client/ms2/soundproperty.cpp` | `Load 0x141791940` | 16 | 0 |
| [XML ExpBaseTable](XML-ExpBaseTable) | `ExpBaseTable.xml` | `src/ms2/commonfiles/exptable.cpp` | `LoadReward 0x140352ac0` | 2 | 0 |
| [XML FieldMetaData](XML-FieldMetaData) | `FieldMetaData.xml` | `src/ms2/commonfiles/fieldmetatable.cpp` | `LoadFieldMetaData 0x1406f9dd0` | 19 | 0 |
| [XML FieldWarData](XML-FieldWarData) | `FieldWarData.xml` | `src/ms2/commonfiles/fieldwardata.cpp` | `Load 0x1403826e0` | 13 | 0 |
| [XML GameEvent](XML-GameEvent) | `GameEvent.xml` | `src/ms2/client/ms2/tableexporter.cpp` | `FUN_1418226b0 0x1418226b0` | 81 | 5 |
| [XML GameOption](XML-GameOption) | `GameOption.xml` | `src/ms2/client/ms2/gameoption.cpp` | `LoadGameOption 0x141241f30, FUN_141242f60 0x141242f60` | 6 | 0 |
| [XML GuildBuff](XML-GuildBuff) | `GuildBuff.xml` | `src/ms2/commonfiles/guilddef_2.cpp` | `LoadGuildBuff 0x1404d5d20` | 12 | 0 |
| [XML GuildContribution](XML-GuildContribution) | `GuildContribution.xml` | `src/ms2/commonfiles/guilddef_2.cpp` | `LoadGuildContribution 0x1404d6ec0` | 6 | 0 |
| [XML GuildEvent](XML-GuildEvent) | `GuildEvent.xml` | `src/ms2/commonfiles/guilddef_2.cpp` | `LoadGuildEvent 0x1404d5fa0` | 4 | 0 |
| [XML GuildHouse](XML-GuildHouse) | `GuildHouse.xml` | `src/ms2/commonfiles/guilddef_2.cpp` | `LoadGuildHouse 0x1404d6210` | 12 | 0 |
| [XML GuildNpc](XML-GuildNpc) | `GuildNpc.xml` | `src/ms2/commonfiles/guilddef_2.cpp` | `LoadGuildNpc 0x1404d64c0` | 10 | 0 |
| [XML GuildProperty](XML-GuildProperty) | `GuildProperty.xml` | `src/ms2/commonfiles/guilddef_2.cpp` | `LoadGuildProperty 0x1404d5a50` | 24 | 0 |
| [XML GuildQuestRewardFactor](XML-GuildQuestRewardFactor) | `GuildQuestRewardFactor.xml` | `src/ms2/commonfiles/guilddef_2.cpp` | `LoadGuildQuestRewardFactor 0x1404d6ac0` | 11 | 5 |
| [XML GuildRaid](XML-GuildRaid) | `GuildRaid.xml` | `src/ms2/commonfiles/guilddef_2.cpp` | `LoadGuildRaid 0x1404d67e0` | 9 | 0 |
| [XML Housing](XML-Housing) | `Housing.xml` | `src/ms2/commonfiles/itemdatatable.cpp` | `LoadHousing 0x14055b030` | 1 | 0 |
| [XML IndividualArena](XML-IndividualArena) | `IndividualArena.xml` | `src/ms2/client/ms2/individualarenadata.cpp` | `Load 0x14051a360` | 13 | 0 |
| [XML InstrumentCategoryInfo](XML-InstrumentCategoryInfo) | `InstrumentCategoryInfo.xml` | `src/ms2/unnamed/unit_14072bdc0_instrumenttable.cpp` | `LoadCategories 0x14072c920` | 1 | 0 |
| [XML InstrumentInfo](XML-InstrumentInfo) | `InstrumentInfo.xml` | `src/ms2/unnamed/unit_14072bdc0_instrumenttable.cpp` | `LoadInstruments 0x14072c6c0` | 1 | 0 |
| [XML InteractObject](XML-InteractObject) | `InteractObject.xml` | `src/ms2/commonfiles/interactobjectdata.cpp` | `Load 0x14051ce70, LoadAll 0x14051f2b0` | 74 | 0 |
| [XML InteractObject_mastery](XML-InteractObject_mastery) | `InteractObject_mastery.xml` | `src/ms2/commonfiles/interactobjectdata.cpp` | `LoadAll 0x14051f2b0` | 72 | 0 |
| [XML ItemChangeBeauty](XML-ItemChangeBeauty) | `ItemChangeBeauty.xml` | `src/ms2/commonfiles/itemdata.cpp` | `Load 0x1405394c0` | 22 | 0 |
| [XML ItemData](XML-ItemData) | `ItemData.xml` | `src/ms2/commonfiles/itemdatatable.cpp` | `Load 0x140556b70` | 38 | 0 |
| [XML ItemEnchantTransform](XML-ItemEnchantTransform) | `ItemEnchantTransform.xml` | `src/ms2/commonfiles/itemenchanttransformtable.cpp` | `LoadItemEnchantTransform 0x140591630` | 13 | 0 |
| [XML ItemExchangeScrollTable](XML-ItemExchangeScrollTable) | `ItemExchangeScrollTable.xml` | `src/ms2/commonfiles/itemexchangescrolltable.cpp` | `Load 0x1405951f0` | 12 | 0 |
| [XML ItemGemProperty_charEffect](XML-ItemGemProperty_charEffect) | `ItemGemProperty_charEffect.xml` | `src/ms2/commonfiles/itemgempropertytable.cpp` | `Load 0x1405abe50` | 12 | 0 |
| [XML ItemGemProperty_effect](XML-ItemGemProperty_effect) | `ItemGemProperty_effect.xml` | `src/ms2/commonfiles/itemgempropertytable.cpp` | `Load 0x1405abe50` | 12 | 0 |
| [XML ItemGemProperty_swim](XML-ItemGemProperty_swim) | `ItemGemProperty_swim.xml` | `src/ms2/commonfiles/itemgempropertytable.cpp` | `Load 0x1405abe50` | 12 | 0 |
| [XML ItemGemProperty_tomb](XML-ItemGemProperty_tomb) | `ItemGemProperty_tomb.xml` | `src/ms2/commonfiles/itemgempropertytable.cpp` | `Load 0x1405abe50` | 12 | 0 |
| [XML ItemOptionConstant](XML-ItemOptionConstant) | `ItemOptionConstant.xml` | `src/ms2/commonfiles/itemoptiondata_3.cpp` | `LoadItemOptionConstant 0x1405f8310` | 9 | 0 |
| [XML MaidExp](XML-MaidExp) | `MaidExp.xml` | `src/ms2/commonfiles/maid.cpp` | `Load 0x14067eab0` | 29 | 0 |
| [XML MaidGradeInfo](XML-MaidGradeInfo) | `MaidGradeInfo.xml` | `src/ms2/commonfiles/maidgradejockpottable.cpp` | `Load 0x1406847c0` | 28 | 0 |
| [XML MaidManufactureMessage](XML-MaidManufactureMessage) | `MaidManufactureMessage.xml` | `src/ms2/commonfiles/maid.cpp` | `Load 0x14067f920` | 29 | 0 |
| [XML MaidProperty](XML-MaidProperty) | `MaidProperty.xml` | `src/ms2/commonfiles/maid.cpp` | `Load 0x14067ee90` | 29 | 0 |
| [XML MaidPropertyString](XML-MaidPropertyString) | `MaidPropertyString.xml` | `src/ms2/commonfiles/maid.cpp` | `Load 0x14067f320` | 29 | 0 |
| [XML MaidRecipe](XML-MaidRecipe) | `MaidRecipe.xml` | `src/ms2/commonfiles/maidgradejockpottable.cpp` | `Load 0x140684ea0` | 28 | 0 |
| [XML MaidRecipeGroup](XML-MaidRecipeGroup) | `MaidRecipeGroup.xml` | `src/ms2/commonfiles/maidgradejockpottable.cpp` | `Load 0x140685760` | 28 | 0 |
| [XML MaidSalary](XML-MaidSalary) | `MaidSalary.xml` | `src/ms2/commonfiles/pricetable.cpp` | `Load 0x140738ba0` | 7 | 0 |
| [XML MapContinentTable](XML-MapContinentTable) | `MapContinentTable.xml` | `src/ms2/commonfiles/continentregiontable.cpp` | `Load 0x1402c52b0` | 4 | 0 |
| [XML MentoringConfig](XML-MentoringConfig) | `MentoringConfig.xml` | `src/ms2/commonfiles/mentoringdatatable.cpp` | `Load 0x14069bd90` | 5 | 0 |
| [XML MusicScore](XML-MusicScore) | `MusicScore.xml` | `src/ms2/commonfiles/itemdatatable.cpp` | `LoadMusicScore 0x14055ad50` | 1 | 0 |
| [XML NpcDataTable_cpp_Init _ File not found NpcRegionSpawnData](XML-NpcDataTable_cpp_Init-_-File-not-found-NpcRegionSpawnData) | `NpcDataTable.cpp:Init : File not found NpcRegionSpawnData.xml` | `src/ms2/commonfiles/npcdata.cpp` | `LoadRegionSpawn 0x1406ce6d0` | 6 | 0 |
| [XML NpcRegionSpawnData](XML-NpcRegionSpawnData) | `NpcRegionSpawnData.xml` | `src/ms2/commonfiles/npcdata.cpp` | `LoadRegionSpawn 0x1406ce6d0` | 6 | 0 |
| [XML ObjectData](XML-ObjectData) | `ObjectData.xml` | `src/ms2/commonfiles/objectdatatable.cpp` | `Load 0x14070c590` | 3 | 0 |
| [XML Optimization](XML-Optimization) | `Optimization.xml` | `src/ms2/client/ms2/optimizer.cpp` | `LoadOptimization 0x14161c490` | 11 | 11 |
| [XML QuestData](XML-QuestData) | `QuestData.xml` | `src/ms2/commonfiles/questdata.cpp` | `LoadQuestData 0x14074c320` | 91 | 0 |
| [XML QuestDescription_final](XML-QuestDescription_final) | `QuestDescription_final.xml` | `src/ms2/client/ms2/questuidata.cpp` | `LoadQuestDescription 0x1416e4340` | 3 | 0 |
| [XML QuestGroupTable](XML-QuestGroupTable) | `QuestGroupTable.xml` | `src/ms2/commonfiles/questdata.cpp` | `LoadQuestGroupTable 0x140750120` | 3 | 0 |
| [XML QuestMaskNpc](XML-QuestMaskNpc) | `QuestMaskNpc.xml` | `src/ms2/commonfiles/questmasktable.cpp` | `Load 0x1407649d0` | 6 | 0 |
| [XML QuestMaskPortal](XML-QuestMaskPortal) | `QuestMaskPortal.xml` | `src/ms2/commonfiles/questmasktable.cpp` | `Load 0x1407649d0` | 6 | 0 |
| [XML RewardContent](XML-RewardContent) | `RewardContent.xml` | `src/ms2/commonfiles/rewardcontentstable.cpp` | `ReadContents 0x140771730` | 15 | 0 |
| [XML RewardContentExpStaticTable](XML-RewardContentExpStaticTable) | `RewardContentExpStaticTable.xml` | `src/ms2/commonfiles/exptable.cpp` | `LoadReward 0x140352ac0` | 2 | 0 |
| [XML RewardContentItemTable](XML-RewardContentItemTable) | `RewardContentItemTable.xml` | `src/ms2/commonfiles/rewardcontentstable.cpp` | `ReadItemTable 0x1407713d0` | 15 | 0 |
| [XML RewardContentMesoStaticTable](XML-RewardContentMesoStaticTable) | `RewardContentMesoStaticTable.xml` | `src/ms2/commonfiles/rewardcontentstable.cpp` | `Load 0x140770d30` | 15 | 0 |
| [XML RewardContentMesoTable](XML-RewardContentMesoTable) | `RewardContentMesoTable.xml` | `src/ms2/commonfiles/rewardcontentstable.cpp` | `Load 0x140770d30` | 15 | 0 |
| [XML RewardPreview_boss](XML-RewardPreview_boss) | `RewardPreview_boss.xml` | `src/ms2/client/ms2/rewardpreviewitem.cpp` | `LoadBoss 0x140dc49e0` | 5 | 0 |
| [XML RewardPreview_dungeon](XML-RewardPreview_dungeon) | `RewardPreview_dungeon.xml` | `src/ms2/client/ms2/rewardpreviewitem.cpp` | `LoadDungeon 0x140dc4c60` | 5 | 0 |
| [XML pattern SeasonData__0___seasondatatable](XML-pattern-SeasonData__0___seasondatatable) | `SeasonData_{0}.xml` | `src/ms2/commonfiles/seasondatatable.cpp` | `Load 0x140791c30` | 7 | 0 |
| [XML SeasonReward_mapleSurvival](XML-SeasonReward_mapleSurvival) | `SeasonReward_mapleSurvival.xml` | `src/ms2/commonfiles/seasondatatable.cpp` | `ReadRewards 0x140793990` | 9 | 0 |
| [XML SetItemName](XML-SetItemName) | `SetItemName.xml` | `src/ms2/client/ms2/stringtable.cpp` | `Load 0x141810f70, GetSetItemName 0x1418128c0` | 16 | 0 |
| [XML SidePopupTalk](XML-SidePopupTalk) | `SidePopupTalk.xml` | `src/ms2/client/ms2/uisidepopuptalk_3.cpp` | `Init 0x140e8e020` | 15 | 5 |
| [XML StateEffectPC](XML-StateEffectPC) | `StateEffectPC.xml` | `src/ms2/client/ms2/stateeffectmgr.cpp` | `Load 0x140c9f8f0` | 4 | 0 |
| [XML TriggerVoice](XML-TriggerVoice) | `TriggerVoice.xml` | `src/ms2/client/ms2/soundproperty.cpp` | `Load 0x141791940` | 16 | 0 |
| [XML UGCMapSetItem](XML-UGCMapSetItem) | `UGCMapSetItem.xml` | `src/ms2/commonfiles/ugcmapsetiteminfo.cpp` | `LoadUGCMapSetItem 0x140b9e100` | 8 | 0 |
| [XML UGCMapSetItemName](XML-UGCMapSetItemName) | `UGCMapSetItemName.xml` | `src/ms2/client/ms2/stringtable.cpp` | `Load 0x141810f70, GetUGCMapSetItemName 0x141812a80` | 16 | 0 |
| [XML UnlimitedEnchantOption](XML-UnlimitedEnchantOption) | `UnlimitedEnchantOption.xml` | `src/ms2/commonfiles/unlimitedenchantoption.cpp` | `Load 0x1408c37f0` | 8 | 0 |
| [XML achieveCategory](XML-achieveCategory) | `achieveCategory.xml` | `src/ms2/client/ms2/achievemanager.cpp` | `Load 0x14093e610` | 12 | 0 |
| [XML achieveDescription](XML-achieveDescription) | `achieveDescription.xml` | `src/ms2/client/ms2/achievemanager.cpp` | `LoadDesc 0x14093af50` | 5 | 0 |
| [XML arcadeGame](XML-arcadeGame) | `arcadeGame.xml` | `src/ms2/commonfiles/arcademaindata.cpp` | `LoadMain 0x1401a2e90` | 5 | 0 |
| [XML arcadeGameRecord](XML-arcadeGameRecord) | `arcadeGameRecord.xml` | `src/ms2/commonfiles/arcademaindata.cpp` | `LoadRecord 0x1401a35d0` | 6 | 0 |
| [XML arcadeReward](XML-arcadeReward) | `arcadeReward.xml` | `src/ms2/commonfiles/arcademaindata.cpp` | `LoadReward 0x1401a31a0` | 5 | 0 |
| [XML bankType](XML-bankType) | `bankType.xml` | `src/ms2/commonfiles/banktable.cpp` | `LoadBankType 0x1401b47a0` | 4 | 0 |
| [XML banner](XML-banner) | `banner.xml` | `src/ms2/unnamed/unit_1401b6d10_fieldbannerdata.cpp` | `LoadTable 0x1401b7260` | 11 | 0 |
| [XML blackMarketSearchableItemID](XML-blackMarketSearchableItemID) | `blackMarketSearchableItemID.xml` | `src/ms2/commonfiles/itemdatatable.cpp` | `LoadBlackMarketSearchable 0x140557050` | 5 | 0 |
| [XML changeJob](XML-changeJob) | `changeJob.xml` | `src/ms2/commonfiles/changejobtable.cpp` | `Load 0x1401d6550` | 15 | 0 |
| [XML chapterBook](XML-chapterBook) | `chapterBook.xml` | `src/ms2/commonfiles/chapterbooktable.cpp` | `Load 0x1401d8ff0` | 8 | 0 |
| [XML characterCreateSelect](XML-characterCreateSelect) | `characterCreateSelect.xml` | `src/ms2/client/ms2/uicharactercreateselectdialog.cpp` | `LoadCharacterCreateSelect 0x140f2ef10` | 15 | 0 |
| [XML chatCommand](XML-chatCommand) | `chatCommand.xml` | `src/ms2/client/ms2/usercommandcli.cpp` | `Load 0x141362920` | 8 | 1 |
| [XML clubBuff](XML-clubBuff) | `clubBuff.xml` | `src/ms2/commonfiles/clubcommon.cpp` | `LoadClubBuff 0x1402113f0` | 3 | 0 |
| [XML colorConstants](XML-colorConstants) | `colorConstants.xml` | `src/ms2/unnamed/unit_1402ab440_constantsblocks.cpp` | `LoadFiles 0x1402b2010` | 7 | 0 |
| [XML colorPalette](XML-colorPalette) | `colorPalette.xml` | `src/ms2/commonfiles/itemdatatable.cpp` | `Load 0x140556b70` | 38 | 0 |
| [XML commonExpTable](XML-commonExpTable) | `commonExpTable.xml` | `src/ms2/commonfiles/exptable.cpp` | `LoadCommonExp 0x140352ba0` | 3 | 0 |
| [XML constants](XML-constants) | `constants.xml` | `src/ms2/unnamed/unit_1402ab440_constantsblocks.cpp` | `LoadFiles 0x1402b2010` | 7 | 0 |
| [XML coupleEmotion](XML-coupleEmotion) | `coupleEmotion.xml` | `src/ms2/commonfiles/coupleemotiontable.cpp` | `Load 0x1402c6f50` | 10 | 0 |
| [XML defaultItems](XML-defaultItems) | `defaultItems.xml` | `src/ms2/commonfiles/itemdefaultdata.cpp` | `Load 0x140583fa0` | 9 | 0 |
| [XML dungeonCategory](XML-dungeonCategory) | `dungeonCategory.xml` | `src/ms2/client/ms2/uidungeoncategory.cpp` | `Load 0x140c08b50` | 2 | 0 |
| [XML effectLimitCount](XML-effectLimitCount) | `effectLimitCount.xml` | `src/ms2/client/ms2/effectskipmgr.cpp` | `LoadLimitCount 0x1411b8d20` | 6 | 0 |
| [XML effectOption](XML-effectOption) | `effectOption.xml` | `src/ms2/client/ms2/effectskipmgr.cpp` | `LoadOption 0x1411b89e0` | 1 | 0 |
| [XML effect_benchmark](XML-effect_benchmark) | `effect_benchmark.xml` | `src/ms2/client/ms2/effectskipmgr.cpp` | `LoadBenchmark 0x1411b9900` | 2 | 0 |
| [XML enchantLimitTable](XML-enchantLimitTable) | `enchantLimitTable.xml` | `src/ms2/commonfiles/itemenchantlimittable.cpp` | `Load 0x14058dc50` | 9 | 0 |
| [XML enchantScroll](XML-enchantScroll) | `enchantScroll.xml` | `src/ms2/commonfiles/enchantscrolldata.cpp` | `LoadScrolls 0x14034de20` | 17 | 0 |
| [XML enchantScrollRecipe](XML-enchantScrollRecipe) | `enchantScrollRecipe.xml` | `src/ms2/commonfiles/enchantscrolldata.cpp` | `LoadRecipes 0x14034e0d0` | 16 | 0 |
| [XML fame](XML-fame) | `fame.xml` | `src/ms2/commonfiles/famegradedata.cpp` | `LoadFame 0x1403598c0` | 19 | 0 |
| [XML fameDef](XML-fameDef) | `fameDef.xml` | `src/ms2/commonfiles/famegradedata.cpp` | `LoadFameDef 0x14035a460` | 19 | 0 |
| [XML fameLimit](XML-fameLimit) | `fameLimit.xml` | `src/ms2/commonfiles/famegradedata.cpp` | `LoadFameLimit 0x140359e60` | 19 | 0 |
| [XML fameLog](XML-fameLog) | `fameLog.xml` | `src/ms2/commonfiles/famegradedata.cpp` | `LoadFameLog 0x140359bd0` | 19 | 0 |
| [XML famePickMethod](XML-famePickMethod) | `famePickMethod.xml` | `src/ms2/commonfiles/famegradedata.cpp` | `LoadPickMethod 0x14035a0f0` | 25 | 0 |
| [XML feature](XML-feature) | `feature.xml` | `src/ms2/commonfiles/featuremanager.cpp` | `LoadFeature 0x14036d040` | 1 | 0 |
| [XML feature_setting](XML-feature_setting) | `feature_setting.xml` | `src/ms2/commonfiles/featuremanager.cpp` | `LoadFeatureSetting 0x14036cd50` | 1 | 0 |
| [XML fieldMission](XML-fieldMission) | `fieldMission.xml` | `src/ms2/commonfiles/fieldmissiontable.cpp` | `Load 0x14037c010` | 4 | 0 |
| [XML fish](XML-fish) | `fish.xml` | `src/ms2/commonfiles/fishsimultedata.cpp` | `LoadFish 0x1403b2540` | 24 | 0 |
| [XML fishHabitat](XML-fishHabitat) | `fishHabitat.xml` | `src/ms2/commonfiles/fishsimultedata.cpp` | `LoadHabitats 0x1403b2a80` | 2 | 0 |
| [XML fishingRod](XML-fishingRod) | `fishingRod.xml` | `src/ms2/commonfiles/fishsimultedata.cpp` | `LoadRods 0x1403b27e0` | 24 | 0 |
| [XML fishingSpot](XML-fishingSpot) | `fishingSpot.xml` | `src/ms2/commonfiles/fishsimultedata.cpp` | `LoadSpots 0x1403b22a0` | 24 | 0 |
| [XML gacha_info](XML-gacha_info) | `gacha_info.xml` | `src/ms2/commonfiles/itemgachaboxtable.cpp` | `Load 0x14059dea0` | 19 | 0 |
| [XML gameMenu](XML-gameMenu) | `gameMenu.xml` | `src/ms2/client/ms2/gameeventmanagercli.cpp` | `LoadXml 0x140cf6ef0` | 5 | 0 |
| [XML gameOptionLocale](XML-gameOptionLocale) | `gameOptionLocale.xml` | `src/ms2/commonfiles/localepath.cpp` | `LoadGameOptionLocale 0x14064f390` | 4 | 0 |
| [XML gameRankingCategory](XML-gameRankingCategory) | `gameRankingCategory.xml` | `src/ms2/client/ms2/uigamerankingdialog.cpp` | `LoadGameRankingCategory 0x140e2e1d0` | 8 | 0 |
| [XML glideData](XML-glideData) | `glideData.xml` | `src/ms2/commonfiles/skilloverlapcompare.cpp` | `LoadGlideData 0x1407eef70` | 75 | 0 |
| [XML globalDropItemBox_Final](XML-globalDropItemBox_Final) | `globalDropItemBox_Final.xml` | `src/ms2/commonfiles/itemdroptable.cpp` | `LoadGlobalBoxes 0x1402ec9a0` | 46 | 0 |
| [XML globalDropItemSet_Final](XML-globalDropItemSet_Final) | `globalDropItemSet_Final.xml` | `src/ms2/commonfiles/itemdroptable.cpp` | `LoadGlobalGroups 0x1402ecce0` | 46 | 0 |
| [XML guide](XML-guide) | `guide.xml` | `src/ms2/client/ms2/guideentity_1b.cpp` | `Load 0x14138b3e0` | 6 | 0 |
| [XML hideAndSeek](XML-hideAndSeek) | `hideAndSeek.xml` | `src/ms2/commonfiles/hideandseek.cpp` | `LoadHideAndSeek 0x14050a830` | 2 | 0 |
| [XML hitSound](XML-hitSound) | `hitSound.xml` | `src/ms2/client/ms2/soundproperty.cpp` | `Load 0x141791940` | 16 | 0 |
| [XML individualItemDrop_Final](XML-individualItemDrop_Final) | `individualItemDrop_Final.xml` | `src/ms2/commonfiles/itemdroptable.cpp` | `LoadIndividualBoxes 0x1402ed0a0` | 46 | 0 |
| [XML introMovie](XML-introMovie) | `introMovie.xml` | `src/ms2/client/ms2/uiintromovie.cpp` | `LoadIntroMovie 0x141995880` | 7 | 0 |
| [XML itemBreakIngredient](XML-itemBreakIngredient) | `itemBreakIngredient.xml` | `src/ms2/commonfiles/item.cpp` | `LoadBreakItems 0x14052e010` | 2 | 0 |
| [XML itemDefine](XML-itemDefine) | `itemDefine.xml` | `src/ms2/commonfiles/banktable.cpp` | `LoadItemDefine 0x1401b4460` | 3 | 0 |
| [XML itemExtraction](XML-itemExtraction) | `itemExtraction.xml` | `src/ms2/commonfiles/itemextractiontable.cpp` | `Load 0x140597150` | 3 | 0 |
| [XML itemGemstoneUpgrade](XML-itemGemstoneUpgrade) | `itemGemstoneUpgrade.xml` | `src/ms2/commonfiles/itemgemstonedata.cpp` | `Load 0x1405b0dc0` | 9 | 0 |
| [XML itemLapenshardUpgrade](XML-itemLapenshardUpgrade) | `itemLapenshardUpgrade.xml` | `src/ms2/commonfiles/itemlapensharddata.cpp` | `Load 0x1405b4880` | 11 | 0 |
| [XML itemMergeOptionBase](XML-itemMergeOptionBase) | `itemMergeOptionBase.xml` | `src/ms2/commonfiles/itemmergeoptiontable.cpp` | `LoadItemMergeOptionBase 0x1405bfc70` | 12 | 0 |
| [XML itemName](XML-itemName) | `itemName.xml` | `src/ms2/commonfiles/blackmarketitemoption.cpp, src/ms2/commonfiles/itemdatatable.cpp` | `LoadItemNames 0x1401bd470, LoadItemNameIds 0x1405594b0` | 7 | 0 |
| [XML itemOptionSkillTier](XML-itemOptionSkillTier) | `itemOptionSkillTier.xml` | `src/ms2/client/ms2/skilltieroptionmanager.cpp` | `LoadItemOptionSkillTier 0x14080bc00` | 3 | 0 |
| [XML itemOptionVariation](XML-itemOptionVariation) | `itemOptionVariation.xml` | `src/ms2/commonfiles/itemoptiondata_3.cpp` | `LoadItemOptionVariation 0x1405f8780` | 5 | 0 |
| [XML itemRePackingScroll](XML-itemRePackingScroll) | `itemRePackingScroll.xml` | `src/ms2/commonfiles/itemrepackingscrolldata.cpp` | `Load 0x14061d130` | 7 | 0 |
| [XML itemRemakeScroll](XML-itemRemakeScroll) | `itemRemakeScroll.xml` | `src/ms2/commonfiles/itemremakescrolldata.cpp` | `Load 0x140615700` | 10 | 0 |
| [XML itemSocket](XML-itemSocket) | `itemSocket.xml` | `src/ms2/commonfiles/itemsocketsystemutil.cpp` | `Load 0x14062cbc0` | 6 | 0 |
| [XML itemSocketScroll](XML-itemSocketScroll) | `itemSocketScroll.xml` | `src/ms2/commonfiles/itemsocketscrolldata.cpp` | `Load 0x140624cc0` | 10 | 0 |
| [XML itemWebfinder](XML-itemWebfinder) | `itemWebfinder.xml` | `src/ms2/client/ms2/gamedictionarymanager.cpp` | `LoadItem 0x1403b77e0` | 5 | 0 |
| [XML job](XML-job) | `job.xml` | `src/ms2/commonfiles/jobtable.cpp` | `Load 0x140644540` | 25 | 0 |
| [XML jobConditionTable](XML-jobConditionTable) | `jobConditionTable.xml` | `src/ms2/commonfiles/jobconditiontable.cpp` | `Load 0x140636000` | 4 | 0 |
| [XML jobPreview](XML-jobPreview) | `jobPreview.xml` | `src/ms2/client/ms2/uijobchangedialog.cpp` | `LoadJobPreview 0x1419db630` | 4 | 0 |
| [XML keySetting](XML-keySetting) | `keySetting.xml` | `src/ms2/client/ms2/keytable.cpp` | `LoadKeySettingTable 0x14142fff0` | 8 | 0 |
| [XML pattern keySetting__0___keytable](XML-pattern-keySetting__0___keytable) | `keySetting_{0}.xml` | `src/ms2/client/ms2/keytable.cpp` | `SaveKeySetting 0x14142f8b0, LoadKeySetting 0x14142fc10` | 3 | 0 |
| [XML korDynamicAction](XML-korDynamicAction) | `korDynamicAction.xml` | `src/ms2/commonfiles/dynamicactiondata.cpp` | `Load 0x140347180` | 7 | 0 |
| [XML korItemDescription](XML-korItemDescription) | `korItemDescription.xml` | `src/ms2/client/ms2/stringtable.cpp` | `Load 0x141810f70, GetItemDescription 0x141811c90` | 16 | 0 |
| [XML korJobDescription](XML-korJobDescription) | `korJobDescription.xml` | `src/ms2/client/ms2/uijobchangedialog.cpp` | `LoadJobDescription 0x1419db970` | 1 | 0 |
| [XML learningQuest](XML-learningQuest) | `learningQuest.xml` | `src/ms2/commonfiles/learningquesttable.cpp` | `Load 0x14064cc80` | 13 | 0 |
| [XML loadingImage](XML-loadingImage) | `loadingImage.xml` | `src/ms2/client/ms2/loadingimagetable.cpp` | `Load 0x140d44590` | 7 | 0 |
| [XML lobbyField](XML-lobbyField) | `lobbyField.xml` | `src/ms2/client/ms2/scenestatemulti.cpp` | `Load 0x14174d4d0` | 1 | 0 |
| [XML mastery](XML-mastery) | `mastery.xml` | `src/ms2/commonfiles/masterytable.cpp` | `LoadMastery 0x140669c90` | 7 | 0 |
| [XML masteryDifferentialFactor](XML-masteryDifferentialFactor) | `masteryDifferentialFactor.xml` | `src/ms2/commonfiles/masterytable.cpp` | `LoadDifferentials 0x14066a740` | 3 | 0 |
| [XML masteryReceipe](XML-masteryReceipe) | `masteryReceipe.xml` | `src/ms2/commonfiles/masterytable.cpp` | `LoadReceipes 0x14066a300` | 23 | 0 |
| [XML masteryUGCHousing](XML-masteryUGCHousing) | `masteryUGCHousing.xml` | `src/ms2/commonfiles/masteryinteriortable.cpp` | `LoadMastery 0x140661df0` | 3 | 0 |
| [XML monsterWebfinder_Mob](XML-monsterWebfinder_Mob) | `monsterWebfinder_Mob.xml` | `src/ms2/client/ms2/gamedictionarymanager.cpp` | `LoadMob 0x1403b75f0` | 5 | 0 |
| [XML monsterWebfinder_Npc](XML-monsterWebfinder_Npc) | `monsterWebfinder_Npc.xml` | `src/ms2/client/ms2/gamedictionarymanager.cpp` | `LoadNpc 0x1403b7400` | 5 | 0 |
| [XML multicontrol](XML-multicontrol) | `multicontrol.xml` | `src/ms2/commonfiles/gloabalfactor.cpp` | `LoadMultiControl 0x1404c1400` | 2 | 0 |
| [XML nametagSymbol](XML-nametagSymbol) | `nametagSymbol.xml` | `src/ms2/commonfiles/nametagsymboltable.cpp` | `Load 0x1406c54d0` | 12 | 0 |
| [XML nextExp](XML-nextExp) | `nextExp.xml` | `src/ms2/commonfiles/exptable.cpp` | `LoadNextExp 0x140352840` | 1 | 0 |
| [XML npcName](XML-npcName) | `npcName.xml` | `src/ms2/client/ms2/uinpcpreviewdialog.cpp` | `LoadNpcName 0x141a6ec20` | 1 | 0 |
| [XML pcEffectDummy](XML-pcEffectDummy) | `pcEffectDummy.xml` | `src/ms2/client/ms2/pceffectdummy.cpp` | `Load 0x1416841f0` | 1 | 0 |
| [XML petCollectGroup](XML-petCollectGroup) | `petCollectGroup.xml` | `src/ms2/commonfiles/petgroupinfo.cpp` | `Load 0x140721190` | 2 | 0 |
| [XML petEvolution](XML-petEvolution) | `petEvolution.xml` | `src/ms2/commonfiles/exptable.cpp` | `LoadPetEvolution 0x1403532d0` | 1 | 0 |
| [XML petExp](XML-petExp) | `petExp.xml` | `src/ms2/commonfiles/exptable.cpp` | `LoadPetExp 0x140352e90` | 7 | 0 |
| [XML petProperty](XML-petProperty) | `petProperty.xml` | `src/ms2/unnamed/unit_140728140.cpp` | `LoadProperties 0x140728a70` | 23 | 0 |
| [XML pitchSound](XML-pitchSound) | `pitchSound.xml` | `src/ms2/client/ms2/soundproperty.cpp` | `Load 0x141791940` | 16 | 0 |
| [XML pvpRankingDuelMode](XML-pvpRankingDuelMode) | `pvpRankingDuelMode.xml` | `src/ms2/commonfiles/rankugcmarketbuy.cpp` | `Load 0x140768c90` | 7 | 0 |
| [XML questToFieldTable](XML-questToFieldTable) | `questToFieldTable.xml` | `src/ms2/client/ms2/questtable.cpp` | `LoadQuestToField 0x1416e3910` | 2 | 0 |
| [XML reactor](XML-reactor) | `reactor.xml` | `src/ms2/commonfiles/reactordata.cpp` | `Load 0x14076b7f0` | 11 | 0 |
| [XML reactorState](XML-reactorState) | `reactorState.xml` | `src/ms2/commonfiles/reactordata.cpp` | `Load 0x14076b7f0` | 11 | 0 |
| [XML recommendContents](XML-recommendContents) | `recommendContents.xml` | `src/ms2/client/ms2/uilevelupguidedialog.cpp` | `FUN_140f85ba0 0x140f85ba0` | 9 | 0 |
| [XML recommendItem smartRecommendShop](XML-recommendItem-smartRecommendShop) | `recommendItem smartRecommendShop.xml` | `src/ms2/guess/smartrecommendshoptable.cpp` | `FUN_140815ac0 0x140815ac0` | 10 | 0 |
| [XML requireItem smartRecommendShop](XML-requireItem-smartRecommendShop) | `requireItem smartRecommendShop.xml` | `src/ms2/guess/smartrecommendshoptable.cpp` | `FUN_140815ac0 0x140815ac0` | 10 | 0 |
| [XML serverList](XML-serverList) | `serverList.xml` | `src/ms2/client/ms2/serverlisttable.cpp` | `Load 0x1417517e0` | 2 | 0 |
| [XML shop_Maid](XML-shop_Maid) | `shop_Maid.xml` | `src/ms2/commonfiles/pricetable.cpp` | `Load 0x140738ba0` | 7 | 0 |
| [XML shop_UGCAll](XML-shop_UGCAll) | `shop_UGCAll.xml` | `src/ms2/commonfiles/pricetable.cpp` | `Load 0x140738ba0` | 7 | 0 |
| [XML shop_beautyCoupon](XML-shop_beautyCoupon) | `shop_beautyCoupon.xml` | `src/ms2/commonfiles/npcshopdata.cpp` | `LoadShopBeautyCoupon 0x1406e55b0` | 4 | 0 |
| [XML shop_gacha](XML-shop_gacha) | `shop_gacha.xml` | `src/ms2/commonfiles/npcshopdata.cpp` | `FUN_1406df690 0x1406df690` | 65 | 0 |
| [XML shop_gacha_info](XML-shop_gacha_info) | `shop_gacha_info.xml` | `src/ms2/commonfiles/npcshopdata.cpp` | `FUN_1406df690 0x1406df690` | 65 | 0 |
| [XML shop_game](XML-shop_game) | `shop_game.xml` | `src/ms2/commonfiles/npcshopdata.cpp` | `FUN_1406df690 0x1406df690` | 65 | 0 |
| [XML shop_game_info](XML-shop_game_info) | `shop_game_info.xml` | `src/ms2/commonfiles/npcshopdata.cpp` | `FUN_1406df690 0x1406df690` | 65 | 0 |
| [XML shop_meratGroup](XML-shop_meratGroup) | `shop_meratGroup.xml` | `src/ms2/commonfiles/npcshopdata.cpp` | `LoadShopMeratGroup 0x1406df1f0` | 4 | 0 |
| [XML shop_specialRandom](XML-shop_specialRandom) | `shop_specialRandom.xml` | `src/ms2/commonfiles/npcshopdata.cpp` | `FUN_1406df690 0x1406df690` | 65 | 0 |
| [XML shop_specialRandom_info](XML-shop_specialRandom_info) | `shop_specialRandom_info.xml` | `src/ms2/commonfiles/npcshopdata.cpp` | `FUN_1406df690 0x1406df690` | 65 | 0 |
| [XML shop_specialRandom_new](XML-shop_specialRandom_new) | `shop_specialRandom_new.xml` | `src/ms2/commonfiles/npcshopdata.cpp` | `FUN_1406df690 0x1406df690` | 65 | 0 |
| [XML skillAutoDistribute](XML-skillAutoDistribute) | `skillAutoDistribute.xml` | `src/ms2/client/ms2/uiskillbookautodistributedialog.cpp` | `LoadAutoDistribute 0x140eccf50` | 11 | 0 |
| [XML skillSet](XML-skillSet) | `skillSet.xml` | `src/ms2/commonfiles/skillset.cpp` | `Load 0x140809930` | 9 | 0 |
| [XML smartPush](XML-smartPush) | `smartPush.xml` | `src/ms2/client/ms2/smartpushtable.cpp` | `Load 0x140810730` | 12 | 0 |
| [XML smartRecommendShop](XML-smartRecommendShop) | `smartRecommendShop.xml` | `src/ms2/guess/smartrecommendshoptable.cpp` | `FUN_140815690 0x140815690` | 10 | 0 |
| [XML specialAbilityStringTable](XML-specialAbilityStringTable) | `specialAbilityStringTable.xml` | `src/ms2/commonfiles/specialability.cpp` | `LoadSpecialAbilityStringTable 0x14081ccd0` | 7 | 0 |
| [XML stance](XML-stance) | `stance.xml` | `src/ms2/commonfiles/stanceleveldata.cpp` | `Load 0x140829730` | 8 | 0 |
| [XML statStringTable](XML-statStringTable) | `statStringTable.xml` | `src/ms2/commonfiles/stat.cpp` | `LoadStatDefinitions 0x14082e7b0` | 7 | 0 |
| [XML storybook](XML-storybook) | `storybook.xml` | `src/ms2/client/ms2/storybooktable.cpp` | `Load 0x14180bd40` | 10 | 0 |
| [XML string](XML-string) | `string.xml` | `src/ms2/client/ms2/stringtable.cpp` | `Load 0x141810f70` | 16 | 0 |
| [XML stringAdditionalDescription](XML-stringAdditionalDescription) | `stringAdditionalDescription.xml` | `src/ms2/client/ms2/stringtable.cpp` | `Load 0x141810f70` | 16 | 0 |
| [XML stringGuide](XML-stringGuide) | `stringGuide.xml` | `src/ms2/client/ms2/uiguideeventarrow.cpp` | `FUN_14195b970 0x14195b970` | 4 | 0 |
| [XML stringSkillDescription](XML-stringSkillDescription) | `stringSkillDescription.xml` | `src/ms2/client/ms2/stringtable.cpp` | `Load 0x141810f70, GetSkillDescription 0x141811e50` | 16 | 0 |
| [XML stringSpecialAbilityName](XML-stringSpecialAbilityName) | `stringSpecialAbilityName.xml` | `src/ms2/commonfiles/specialability.cpp` | `LoadStringSpecialAbilityName 0x14081d060` | 2 | 0 |
| [XML stringStatName](XML-stringStatName) | `stringStatName.xml` | `src/ms2/commonfiles/stat.cpp` | `LoadStatNames 0x14082e5b0` | 2 | 0 |
| [XML systemMail](XML-systemMail) | `systemMail.xml` | `src/ms2/commonfiles/userconditioneventdata.cpp` | `Load 0x1408d2640` | 16 | 0 |
| [XML systemMailContent](XML-systemMailContent) | `systemMailContent.xml` | `src/ms2/commonfiles/systemmailcontent.cpp` | `LoadSystemMailContent 0x140851750` | 4 | 0 |
| [XML systemSound](XML-systemSound) | `systemSound.xml` | `src/ms2/client/ms2/soundproperty.cpp` | `Load 0x141791940` | 16 | 0 |
| [XML tailEffect](XML-tailEffect) | `tailEffect.xml` | `src/ms2/commonfiles/taileffectdatatable.cpp` | `Load 0x1408534b0` | 5 | 0 |
| [XML testConstants](XML-testConstants) | `testConstants.xml` | `src/ms2/unnamed/unit_1402ab440_constantsblocks.cpp` | `LoadFiles 0x1402b2010` | 7 | 0 |
| [XML timeEventData](XML-timeEventData) | `timeEventData.xml` | `src/ms2/client/ms2/tableexporter.cpp` | `FUN_1418226b0 0x1418226b0` | 81 | 5 |
| [XML titleTag](XML-titleTag) | `titleTag.xml` | `src/ms2/commonfiles/titletable.cpp` | `Load 0x14087a4e0` | 4 | 0 |
| [XML ugcBackground](XML-ugcBackground) | `ugcBackground.xml` | `src/ms2/client/ms2/ugchomebgdata.cpp` | `LoadBg 0x140b684a0` | 10 | 0 |
| [XML ugcCubeDefaultCategory](XML-ugcCubeDefaultCategory) | `ugcCubeDefaultCategory.xml` | `src/ms2/commonfiles/ugccubecategorytable.cpp` | `LoadInteriors 0x140886fc0` | 4 | 0 |
| [XML ugcHousingCamera](XML-ugcHousingCamera) | `ugcHousingCamera.xml` | `src/ms2/client/ms2/ugchomebgdata.cpp` | `LoadCamera 0x140b68b20` | 7 | 0 |
| [XML ugcHousingExtendArea](XML-ugcHousingExtendArea) | `ugcHousingExtendArea.xml` | `src/ms2/commonfiles/masteryinteriortable.cpp` | `LoadArea 0x1406626f0` | 3 | 0 |
| [XML ugcHousingExtendHeight](XML-ugcHousingExtendHeight) | `ugcHousingExtendHeight.xml` | `src/ms2/commonfiles/masteryinteriortable.cpp` | `LoadHeight 0x140662430` | 2 | 0 |
| [XML ugcHousingLight](XML-ugcHousingLight) | `ugcHousingLight.xml` | `src/ms2/client/ms2/ugchomebgdata.cpp` | `LoadLight 0x140b68810` | 6 | 0 |
| [XML ugcHousingPointReward](XML-ugcHousingPointReward) | `ugcHousingPointReward.xml` | `src/ms2/commonfiles/masteryinteriortable.cpp` | `LoadRewards 0x140662ae0` | 4 | 0 |
| [XML uiMaterialSound](XML-uiMaterialSound) | `uiMaterialSound.xml` | `src/ms2/commonfiles/itemdatatable.cpp` | `LoadUiMaterialSound 0x14055a230` | 2 | 0 |
| [XML userConditionEvent](XML-userConditionEvent) | `userConditionEvent.xml` | `src/ms2/commonfiles/userconditioneventdata.cpp` | `Load 0x1408d2640` | 16 | 0 |
| [XML pattern userStat_d__stat](XML-pattern-userStat_d__stat) | `userStat%d.xml` | `src/ms2/commonfiles/stat.cpp` | `LoadUserStats 0x14082eb80` | 1 | 0 |
| [XML version](XML-version) | `version.xml` | `src/ms2/client/ms2/uiservice.cpp` | `FUN_141ad93b0 0x141ad93b0` | 1 | 0 |
| [XML vipBenefitEffectTable](XML-vipBenefitEffectTable) | `vipBenefitEffectTable.xml` | `src/ms2/commonfiles/vipgoods.cpp` | `LoadBenefitEffects 0x1408f68b0` | 7 | 0 |
| [XML vipBenefitItemTable](XML-vipBenefitItemTable) | `vipBenefitItemTable.xml` | `src/ms2/commonfiles/vipgoods.cpp` | `LoadBenefitItems 0x1408f6460` | 9 | 0 |
| [XML vipGoodsTable](XML-vipGoodsTable) | `vipGoodsTable.xml` | `src/ms2/commonfiles/vipgoods.cpp` | `LoadGoods 0x1408f5a00` | 21 | 0 |
| [XML weddingExp](XML-weddingExp) | `weddingExp.xml` | `src/ms2/guess/weddingrewarditem.cpp` | `LoadExp 0x140908380` | 28 | 0 |
| [XML weddingMaintenance](XML-weddingMaintenance) | `weddingMaintenance.xml` | `src/ms2/guess/weddingrewarditem.cpp` | `LoadMaintenance 0x140908660` | 24 | 0 |
| [XML weddingPackage](XML-weddingPackage) | `weddingPackage.xml` | `src/ms2/guess/weddingrewarditem.cpp` | `LoadPackage 0x140907dc0` | 28 | 0 |
| [XML weddingReward](XML-weddingReward) | `weddingReward.xml` | `src/ms2/guess/weddingrewarditem.cpp` | `LoadReward 0x1409080a0` | 28 | 0 |
| [XML weddingSkill](XML-weddingSkill) | `weddingSkill.xml` | `src/ms2/guess/weddingrewarditem.cpp` | `LoadSkill 0x1409088e0` | 24 | 0 |
| [XML worldMapFieldNameInfo](XML-worldMapFieldNameInfo) | `worldMapFieldNameInfo.xml` | `src/ms2/guess/worldmapmanager.cpp` | `LoadFieldNameInfo 0x141b96930` | 6 | 0 |
| [XML worldmap](XML-worldmap) | `worldmap.xml` | `src/ms2/guess/worldmapmanager.cpp` | `LoadWorldMapNames 0x141b96f10` | 2 | 0 |
| [XML pattern _0_03d___itemdatatable](XML-pattern-_0_03d___itemdatatable) | `{0:03d}.xml` | `src/ms2/commonfiles/itemdatatable.cpp` | `LoadItemDataFile 0x140558260` | 45 | 0 |
| [XML pattern _0___stringtable](XML-pattern-_0___stringtable) | `{0}.xml` | `src/ms2/client/ms2/stringtable.cpp` | `Load 0x141810f70` | 16 | 0 |
