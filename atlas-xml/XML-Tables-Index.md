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
| [XML pattern<br>_08d__<br>objectdata](XML-pattern-_08d__objectdata) | `%08d.xml` | `src/ms2/`<br>`commonfiles/`<br>`objectdata.cpp` | `FUN_140704ec0`<br>`0x140704ec0` | 53 | 0 |
| [XML pattern<br>_s_d__<br>uimessenger](XML-pattern-_s_d__uimessenger) | `%s%d.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uimessenger.cpp` | `FUN_141a26a00`<br>`0x141a26a00,`<br>`FUN_141a27570`<br>`0x141a27570` | 39 | 1 |
| [XML pattern<br>_08d__camera](XML-pattern-_08d__camera) | `%s/%08d.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`camera.cpp` | `LoadMapLocalTargetCamera`<br>`0x140aec0e0,`<br>`LoadMapCamera`<br>`0x140aebb30` | 18 | 0 |
| [XML pattern<br>_08u__<br>emotiondata](XML-pattern-_08u__emotiondata) | `%s/%08u.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`emotiondata.cpp` | `ReadEmotionGroup`<br>`0x1411be610` | 17 | 0 |
| [XML unit_<br>actioncameradata](XML-unit_actioncameradata) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`actioncameradata.cpp` | `readers:`<br>`Load`<br>`0x140943890` | 1 | 0 |
| [XML unit_<br>actioncontainer](XML-unit_actioncontainer) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`actioncontainer.cpp` | `readers:`<br>`LoadXml`<br>`0x140948b80,`<br>`Create`<br>`0x1409493b0` | 2 | 0 |
| [XML unit_<br>afterimageeffectparam](XML-unit_afterimageeffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`afterimageeffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x140987520` | 6 | 0 |
| [XML unit_<br>beameffectparam](XML-unit_beameffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`beameffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x140a0c3a0` | 3 | 0 |
| [XML unit_<br>cameramoveeffectparam](XML-unit_cameramoveeffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`cameramoveeffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x140afe8f0` | 5 | 0 |
| [XML unit_<br>chaoslighttransitiondata](XML-unit_chaoslighttransitiondata) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`chaoslighttransitiondata.cpp` | `readers:`<br>`vfunc_1`<br>`0x141045a60` | 10 | 0 |
| [XML unit_<br>decoeditservice](XML-unit_decoeditservice) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`decoeditservice.cpp` | `readers:`<br>`LoadXml`<br>`0x14116fef0` | 2 | 0 |
| [XML unit_<br>effectdummy](XML-unit_effectdummy) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`effectdummy.cpp` | `readers:`<br>`Parse`<br>`0x140a511b0` | 7 | 0 |
| [XML unit_<br>effectservice](XML-unit_effectservice) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`effectservice.cpp` | `readers:`<br>`vfunc_1`<br>`0x1411a0290` | 10 | 0 |
| [XML unit_<br>fielddatacli](XML-unit_fielddatacli) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`fielddatacli.cpp` | `readers:`<br>`vfunc_1`<br>`0x140a55500` | 42 | 0 |
| [XML unit_<br>fogeffectparam](XML-unit_fogeffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`fogeffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x141220910` | 2 | 0 |
| [XML unit_<br>gameeventcli](XML-unit_gameeventcli) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gameeventcli.cpp` | `readers:`<br>`Load`<br>`0x140cea090` | 6 | 0 |
| [XML unit_<br>gameobjecteffectnifctx](XML-unit_gameobjecteffectnifctx) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gameobjecteffectnifctx.cpp` | `readers:`<br>`LoadXml`<br>`0x140474740` | 5 | 0 |
| [XML unit_<br>gaussianblureffectparam](XML-unit_gaussianblureffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gaussianblureffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x140cfd300` | 2 | 0 |
| [XML unit_<br>groundeffectdata](XML-unit_groundeffectdata) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`groundeffectdata.cpp` | `readers:`<br>`Load`<br>`0x141377760` | 1 | 0 |
| [XML unit_<br>guideaction](XML-unit_guideaction) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`guideaction.cpp` | `readers:`<br>`vfunc_2`<br>`0x141382ea0,`<br>`vfunc_2`<br>`0x141383000,`<br>`vfunc_2`<br>`0x1413831b0`<br>`...` | 38 | 0 |
| [XML unit_<br>guideentity_<br>9](XML-unit_guideentity_9) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`guideentity_9.cpp` | `readers:`<br>`vfunc_2`<br>`0x1413a5670,`<br>`Load`<br>`0x1413a33c0` | 8 | 0 |
| [XML unit_<br>instrumentmanager](XML-unit_instrumentmanager) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`instrumentmanager.cpp` | `readers: ?` | 1 | 1 |
| [XML unit_<br>interactobject](XML-unit_interactobject) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`interactobject.cpp` | `readers:`<br>`FUN_141400800`<br>`0x141400800` | 4 | 0 |
| [XML unit_<br>lighteffectparam](XML-unit_lighteffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`lighteffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x141449600` | 12 | 2 |
| [XML unit_<br>lightningeffectparam](XML-unit_lightningeffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`lightningeffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x14144b880` | 8 | 0 |
| [XML unit_<br>monochromeeffectparam](XML-unit_monochromeeffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`monochromeeffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x141487730` | 2 | 0 |
| [XML unit_<br>nifeffectparam](XML-unit_nifeffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`nifeffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x141548b90` | 28 | 4 |
| [XML unit_<br>npcdatacli](XML-unit_npcdatacli) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`npcdatacli.cpp` | `readers:`<br>`LoadXml`<br>`0x140a7c420` | 17 | 0 |
| [XML unit_<br>posteffectparam](XML-unit_posteffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`posteffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x140dbcc40` | 4 | 0 |
| [XML unit_<br>postshimmerrenderstep](XML-unit_postshimmerrenderstep) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`postprocessing/`<br>`postshimmerrenderstep.cpp` | `readers:`<br>`vfunc_1`<br>`0x140c8fa20` | 5 | 0 |
| [XML unit_<br>radialblureffectparam](XML-unit_radialblureffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`radialblureffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x1416ec180` | 2 | 0 |
| [XML unit_<br>ribboneffectparam](XML-unit_ribboneffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`ribboneffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x141701410` | 4 | 0 |
| [XML unit_<br>screenmaskingeffectparam](XML-unit_screenmaskingeffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`screenmaskingeffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x140dca130` | 3 | 0 |
| [XML unit_<br>scripttable](XML-unit_scripttable) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`scripttable.cpp` | `readers:`<br>`Load`<br>`0x141020ce0` | 2 | 0 |
| [XML unit_<br>soundeventmgr](XML-unit_soundeventmgr) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`soundeventmgr.cpp` | `readers:`<br>`vfunc_1`<br>`0x141775af0,`<br>`FUN_141776330`<br>`0x141776330,`<br>`FUN_1417764c0`<br>`0x1417764c0` | 12 | 0 |
| [XML unit_<br>soundmusiceffectparam](XML-unit_soundmusiceffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`soundmusiceffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x14178fdb0` | 6 | 0 |
| [XML unit_<br>statuseffectparam](XML-unit_statuseffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`statuseffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x1418010a0` | 1 | 0 |
| [XML unit_<br>stringtable](XML-unit_stringtable) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`stringtable.cpp` | `readers:`<br>`LoadDescEntries`<br>`0x141815a20,`<br>`FUN_141815b30`<br>`0x141815b30,`<br>`FUN_141814a20`<br>`0x141814a20` | 4 | 0 |
| [XML unit_<br>swoosheffectparam](XML-unit_swoosheffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`swoosheffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x14181d010` | 7 | 0 |
| [XML unit_<br>textureoverrideeffectparam](XML-unit_textureoverrideeffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`textureoverrideeffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x14184b590` | 1 | 0 |
| [XML unit_<br>transitioneffectparam](XML-unit_transitioneffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`transitioneffectparam.cpp` | `readers:`<br>`FUN_14185f0b0`<br>`0x14185f0b0` | 1 | 0 |
| [XML unit_<br>triggeractioncli](XML-unit_triggeractioncli) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`triggeractioncli.cpp` | `readers:`<br>`vfunc_2`<br>`0x140de5010,`<br>`Create`<br>`0x140de5690,`<br>`vfunc_2`<br>`0x140de5aa0`<br>`...` | 8 | 0 |
| [XML unit_<br>triggercli](XML-unit_triggercli) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`triggercli.cpp` | `readers:`<br>`LoadState`<br>`0x14119b140` | 1 | 0 |
| [XML unit_<br>uiachievedialog](XML-unit_uiachievedialog) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uiachievedialog.cpp` | `readers:`<br>`vfunc_54`<br>`0x1418a88b0` | 1 | 0 |
| [XML unit_<br>uiarcademaindialog](XML-unit_uiarcademaindialog) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uiarcademaindialog.cpp` | `readers:`<br>`FUN_140ef80f0`<br>`0x140ef80f0` | 4 | 0 |
| [XML unit_<br>uicommon](XML-unit_uicommon) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uicommon.cpp` | `readers:`<br>`FUN_141901660`<br>`0x141901660` | 3 | 0 |
| [XML unit_<br>uidebugguidedialog](XML-unit_uidebugguidedialog) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uidebugguidedialog.cpp` | `readers:`<br>`Read`<br>`0x1412864c0,`<br>`Read`<br>`0x141286520,`<br>`Read`<br>`0x141286780` | 8 | 0 |
| [XML unit_<br>uidungeoncategory](XML-unit_uidungeoncategory) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uidungeoncategory.cpp` | `readers:`<br>`vfunc_54`<br>`0x140c0b920` | 1 | 0 |
| [XML unit_<br>uigroupmessenger](XML-unit_uigroupmessenger) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uigroupmessenger.cpp` | `readers:`<br>`vfunc_54`<br>`0x141948980,`<br>`vfunc_54`<br>`0x141950c60` | 13 | 0 |
| [XML unit_<br>uimaidrecipelistdialog](XML-unit_uimaidrecipelistdialog) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uimaidrecipelistdialog.cpp` | `readers:`<br>`FUN_1412e1bd0`<br>`0x1412e1bd0,`<br>`FUN_1412dffb0`<br>`0x1412dffb0,`<br>`FUN_1412dfc40`<br>`0x1412dfc40` | 9 | 0 |
| [XML unit_<br>uimainplayerinfo](XML-unit_uimainplayerinfo) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uimainplayerinfo.cpp` | `readers:`<br>`vfunc_54`<br>`0x1419eeb80` | 2 | 0 |
| [XML unit_<br>uimeratmarketdialog](XML-unit_uimeratmarketdialog) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uimeratmarketdialog.cpp` | `readers:`<br>`LoadSampleScore`<br>`0x1413077f0` | 1 | 0 |
| [XML unit_<br>uimessenger](XML-unit_uimessenger) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uimessenger.cpp` | `readers:`<br>`vfunc_54`<br>`0x141a09af0` | 7 | 0 |
| [XML unit_<br>uisnowmaneventdialog](XML-unit_uisnowmaneventdialog) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uisnowmaneventdialog.cpp` | `readers:`<br>`FUN_140e96a90`<br>`0x140e96a90` | 3 | 0 |
| [XML unit_<br>vibrateeffectparam](XML-unit_vibrateeffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`vibrateeffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x141b72690` | 4 | 0 |
| [XML unit_<br>weathereffectparam](XML-unit_weathereffectparam) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`weathereffectparam.cpp` | `readers:`<br>`vfunc_1`<br>`0x141b772a0` | 1 | 0 |
| [XML unit_<br>webguide](XML-unit_webguide) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`webguide.cpp` | `readers:`<br>`LoadXml`<br>`0x141b81b70` | 2 | 0 |
| [XML unit_<br>weddingmanager](XML-unit_weddingmanager) | `(path`<br>`passed in)` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`weddingmanager.cpp` | `readers:`<br>`ReadTicketMail`<br>`0x141b873c0` | 6 | 0 |
| [XML unit_<br>achievedata](XML-unit_achievedata) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`achievedata.cpp` | `readers:`<br>`LoadClient`<br>`0x14015cff0` | 14 | 0 |
| [XML unit_<br>additionalactionadditional](XML-unit_additionalactionadditional) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`additionalactionadditional.cpp` | `readers:`<br>`Load`<br>`0x140170160,`<br>`Load`<br>`0x140170a10,`<br>`Load`<br>`0x140170c60`<br>`...` | 238 | 0 |
| [XML unit_<br>blackmarketitemoption](XML-unit_blackmarketitemoption) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`blackmarketitemoption.cpp` | `readers:`<br>`Load`<br>`0x1401c3da0,`<br>`ReadTabs`<br>`0x1401c4670` | 11 | 0 |
| [XML unit_<br>characterdecaldata](XML-unit_characterdecaldata) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`characterdecaldata.cpp` | `readers:`<br>`FUN_1401e4090`<br>`0x1401e4090` | 1 | 0 |
| [XML unit_<br>commonstruct_<br>wa](XML-unit_commonstruct_wa) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`commonstruct_wa.cpp` | `readers:`<br>`vfunc_2`<br>`0x14026ae40` | 3 | 0 |
| [XML unit_<br>conditionutil](XML-unit_conditionutil) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`conditionutil.cpp` | `readers:`<br>`Load`<br>`0x14029ea20` | 6 | 0 |
| [XML unit_<br>dungeonmatch](XML-unit_dungeonmatch) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`dungeonmatch.cpp` | `readers:`<br>`Load`<br>`0x140314350` | 6 | 0 |
| [XML unit_<br>dungeonmissiondata](XML-unit_dungeonmissiondata) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`dungeonmissiondata.cpp` | `readers:`<br>`Load`<br>`0x140314960,`<br>`Create`<br>`0x140314d60,`<br>`Load`<br>`0x140314fd0`<br>`...` | 19 | 0 |
| [XML unit_<br>dungeonrewardcoupon](XML-unit_dungeonrewardcoupon) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`dungeonrewardcoupon.cpp` | `readers:`<br>`Load`<br>`0x14031c5b0,`<br>`ReadValueList`<br>`0x14031c740` | 5 | 0 |
| [XML unit_<br>dungeonroomshutdowncontext](XML-unit_dungeonroomshutdowncontext) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`dungeonroomshutdowncontext.cpp` | `readers:`<br>`FUN_140343eb0`<br>`0x140343eb0` | 1 | 0 |
| [XML unit_<br>gameevent](XML-unit_gameevent) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`gameevent.cpp` | `readers:`<br>`vfunc_2`<br>`0x1403bcd70,`<br>`vfunc_2`<br>`0x1403be0e0,`<br>`vfunc_2`<br>`0x1403c07b0`<br>`...` | 76 | 0 |
| [XML unit_<br>gameeventbase](XML-unit_gameeventbase) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`gameeventbase.cpp` | `readers:`<br>`LoadXml`<br>`0x1402e1f40` | 9 | 0 |
| [XML unit_<br>gameeventcontext](XML-unit_gameeventcontext) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`gameeventcontext.cpp` | `readers:`<br>`Load`<br>`0x1403fc6a0,`<br>`LoadRewards`<br>`0x1403fc7c0,`<br>`Load`<br>`0x1403fd750`<br>`...` | 51 | 0 |
| [XML unit_<br>guilddef_2](XML-unit_guilddef_2) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`guilddef_2.cpp` | `readers:`<br>`FUN_1404d54e0`<br>`0x1404d54e0` | 5 | 0 |
| [XML unit_<br>itemdatastruct](XML-unit_itemdatastruct) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`itemdatastruct.cpp` | `readers:`<br>`Load`<br>`0x140543730,`<br>`Load`<br>`0x140543ca0,`<br>`Load`<br>`0x140544b70`<br>`...` | 167 | 0 |
| [XML unit_<br>itemdatatable](XML-unit_itemdatatable) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`itemdatatable.cpp` | `readers:`<br>`LoadModelFile`<br>`0x14055f970,`<br>`LoadItemFile`<br>`0x140558060` | 2 | 0 |
| [XML unit_<br>itemgift](XML-unit_itemgift) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`itemgift.cpp` | `readers:`<br>`vfunc_4`<br>`0x1405b3b70,`<br>`vfunc_4`<br>`0x1405b3c90` | 3 | 0 |
| [XML unit_<br>itemoptiondata_<br>2](XML-unit_itemoptiondata_2) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`itemoptiondata_2.cpp` | `readers:`<br>`FUN_1405d2590`<br>`0x1405d2590,`<br>`Load`<br>`0x1405d3d00` | 9 | 0 |
| [XML unit_<br>mailtextutil](XML-unit_mailtextutil) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`mailtextutil.cpp` | `readers:`<br>`Load`<br>`0x14065b240` | 4 | 0 |
| [XML unit_<br>meratmarketbasketinfo](XML-unit_meratmarketbasketinfo) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`meratmarketbasketinfo.cpp` | `readers:`<br>`LoadXml`<br>`0x1406a12a0,`<br>`LoadXml`<br>`0x1406a2900,`<br>`LoadUgcXml`<br>`0x1406a2c50`<br>`...` | 15 | 0 |
| [XML unit_<br>npcdata](XML-unit_npcdata) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`npcdata.cpp` | `readers:`<br>`Load`<br>`0x1406cade0,`<br>`LoadXml`<br>`0x1406cae60` | 106 | 0 |
| [XML unit_<br>npcshopdata](XML-unit_npcshopdata) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `readers:`<br>`Read`<br>`0x1406e2600,`<br>`?,`<br>`FUN_1406e4fa0`<br>`0x1406e4fa0` | 12 | 4 |
| [XML unit_<br>reactordata](XML-unit_reactordata) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`reactordata.cpp` | `readers:`<br>`FUN_14076a1e0`<br>`0x14076a1e0` | 1 | 0 |
| [XML unit_<br>scriptcontent](XML-unit_scriptcontent) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`scriptcontent.cpp` | `readers:`<br>`vfunc_2`<br>`0x14078cfd0,`<br>`LoadXml`<br>`0x14078d7c0,`<br>`vfunc_2`<br>`0x14078de70` | 21 | 0 |
| [XML unit_<br>setiteminfo](XML-unit_setiteminfo) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`setiteminfo.cpp` | `readers:`<br>`Load`<br>`0x1407ad2f0` | 4 | 0 |
| [XML unit_<br>setitemoptionpart](XML-unit_setitemoptionpart) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`setitemoptionpart.cpp` | `readers:`<br>`Load`<br>`0x1407bc580` | 6 | 0 |
| [XML unit_<br>shopcategorytable](XML-unit_shopcategorytable) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`shopcategorytable.cpp` | `readers:`<br>`Load`<br>`0x1407ca080,`<br>`Load`<br>`0x1407ca590,`<br>`LoadCategories`<br>`0x1407cad10`<br>`...` | 13 | 0 |
| [XML unit_<br>skillattackdata](XML-unit_skillattackdata) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`skillattackdata.cpp` | `readers:`<br>`Load`<br>`0x1407e1a50,`<br>`Load`<br>`0x1407df190,`<br>`Load`<br>`0x1407e1220`<br>`...` | 70 | 0 |
| [XML unit_<br>skillleveldata](XML-unit_skillleveldata) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`skillleveldata.cpp` | `readers:`<br>`Load`<br>`0x140801c40,`<br>`Load`<br>`0x140802210,`<br>`Load`<br>`0x140802830`<br>`...` | 107 | 0 |
| [XML unit_<br>skilloverlapcompare](XML-unit_skilloverlapcompare) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`skilloverlapcompare.cpp` | `readers:`<br>`FUN_1407e5e70`<br>`0x1407e5e70` | 1 | 0 |
| [XML unit_<br>systemmailcontent](XML-unit_systemmailcontent) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`systemmailcontent.cpp` | `readers:`<br>`FUN_140851c40`<br>`0x140851c40` | 4 | 0 |
| [XML unit_<br>talkscript](XML-unit_talkscript) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`talkscript.cpp` | `readers:`<br>`FUN_140859160`<br>`0x140859160,`<br>`FUN_140857f20`<br>`0x140857f20,`<br>`FUN_140858440`<br>`0x140858440` | 13 | 0 |
| [XML unit_<br>ugccubecategorytable](XML-unit_ugccubecategorytable) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`ugccubecategorytable.cpp` | `readers:`<br>`ReadTab`<br>`0x140887530,`<br>`LoadMenus`<br>`0x140886af0` | 9 | 0 |
| [XML unit_<br>ugcdesigntable](XML-unit_ugcdesigntable) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`ugcdesigntable.cpp` | `readers:`<br>`Parse`<br>`0x14089e270,`<br>`Reload`<br>`0x14089e630` | 12 | 0 |
| [XML unit_<br>ugcmapdata_2](XML-unit_ugcmapdata_2) | `(path`<br>`passed in)` | `src/ms2/`<br>`commonfiles/`<br>`ugcmapdata_2.cpp` | `readers: ?` | 30 | 16 |
| [XML unit_<br>nigfxlocalizemanager](XML-unit_nigfxlocalizemanager) | `(path`<br>`passed in)` | `src/ms2/`<br>`gfxui/`<br>`nigfxlocalizemanager.cpp` | `readers:`<br>`ParseStringXml`<br>`0x1422ebc80` | 2 | 0 |
| [XML unit_<br>uialignwidget](XML-unit_uialignwidget) | `(path`<br>`passed in)` | `src/ms2/`<br>`gfxui/`<br>`uialignwidget.cpp` | `readers:`<br>`FUN_1422e6960`<br>`0x1422e6960` | 4 | 0 |
| [XML unit_<br>worldmapmanager](XML-unit_worldmapmanager) | `(path`<br>`passed in)` | `src/ms2/`<br>`guess/`<br>`worldmapmanager.cpp` | `readers:`<br>`LoadWorldMapFiles`<br>`0x141b95640` | 12 | 0 |
| [XML unit_<br>unit_<br>140266860_<br>sharedptredrecords](XML-unit_unit_140266860_sharedptredrecords) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1402668`<br>`60_sharedptr`<br>`edrecords.cp`<br>`p` | `readers:`<br>`FUN_140266aa0`<br>`0x140266aa0` | 1 | 0 |
| [XML unit_<br>unit_<br>140269c30_<br>shopmailpricevalue](XML-unit_unit_140269c30_shopmailpricevalue) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_140269c`<br>`30_shopmailp`<br>`ricevalue.cp`<br>`p` | `readers:`<br>`LoadXml`<br>`0x140269d30` | 2 | 0 |
| [XML unit_<br>unit_<br>14072bdc0_<br>instrumenttable](XML-unit_unit_14072bdc0_instrumenttable) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_14072bdc0_instrumenttable.cpp` | `readers: ?` | 19 | 0 |
| [XML unit_<br>unit_<br>1408001f0_<br>skillrangeandtarget](XML-unit_unit_1408001f0_skillrangeandtarget) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1408001`<br>`f0_skillrang`<br>`eandtarget.c`<br>`pp` | `readers:`<br>`Load`<br>`0x1408003b0,`<br>`LoadElement`<br>`0x140800b50` | 21 | 0 |
| [XML unit_<br>unit_<br>1408d5040_<br>usereventcoreloader](XML-unit_unit_1408d5040_usereventcoreloader) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1408d50`<br>`40_userevent`<br>`coreloader.c`<br>`pp` | `readers:`<br>`FUN_1408d5040`<br>`0x1408d5040` | 10 | 0 |
| [XML unit_<br>unit_<br>140dfef30_<br>ugcoxevent](XML-unit_unit_140dfef30_ugcoxevent) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_140dfef30_ugcoxevent.cpp` | `readers:`<br>`FUN_140e01f10`<br>`0x140e01f10` | 1 | 0 |
| [XML unit_<br>unit_<br>140e3efd0_<br>uiadpushdialog](XML-unit_unit_140e3efd0_uiadpushdialog) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_140e3efd0_uiadpushdialog.cpp` | `readers:`<br>`vfunc_4`<br>`0x140e3f590,`<br>`vfunc_5`<br>`0x140e437f0` | 4 | 0 |
| [XML unit_<br>unit_<br>1413a6010](XML-unit_unit_1413a6010) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1413a6010.cpp` | `readers:`<br>`vfunc_2`<br>`0x1413a6480` | 4 | 0 |
| [XML unit_<br>unit_<br>1413a6580](XML-unit_unit_1413a6580) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1413a6580.cpp` | `readers:`<br>`vfunc_2`<br>`0x1413a6670` | 1 | 0 |
| [XML unit_<br>unit_<br>1413a6e30](XML-unit_unit_1413a6e30) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1413a6e30.cpp` | `readers:`<br>`vfunc_2`<br>`0x1413a6f30` | 2 | 0 |
| [XML unit_<br>unit_<br>1413a8370](XML-unit_unit_1413a8370) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1413a8370.cpp` | `readers:`<br>`vfunc_2`<br>`0x1413a89b0,`<br>`vfunc_2`<br>`0x1413a9070,`<br>`vfunc_2`<br>`0x1413a93d0`<br>`...` | 12 | 0 |
| [XML unit_<br>unit_<br>1413a9a50](XML-unit_unit_1413a9a50) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1413a9a50.cpp` | `readers:`<br>`vfunc_2`<br>`0x1413a9c70` | 2 | 0 |
| [XML unit_<br>unit_<br>1413a9df0](XML-unit_unit_1413a9df0) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1413a9df0.cpp` | `readers:`<br>`vfunc_2`<br>`0x1413aa890,`<br>`vfunc_2`<br>`0x1413aab00,`<br>`vfunc_2`<br>`0x1413aad30`<br>`...` | 14 | 0 |
| [XML unit_<br>unit_<br>1413a9df0_2](XML-unit_unit_1413a9df0_2) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_1413a9df0_2.cpp` | `readers:`<br>`vfunc_2`<br>`0x1413acef0,`<br>`vfunc_2`<br>`0x1413ada00,`<br>`vfunc_2`<br>`0x1413adf00`<br>`...` | 9 | 0 |
| [XML unit_<br>unit_<br>141851ba0](XML-unit_unit_141851ba0) | `(path`<br>`passed in)` | `src/ms2/`<br>`unnamed/`<br>`unit_141851ba0.cpp` | `readers:`<br>`FUN_141851db0`<br>`0x141851db0` | 4 | 0 |
| [XML pattern<br>_s__<br>ugcmappackageinfo](XML-pattern-_s__ugcmappackageinfo) | `./Data/`<br>`Xml/`<br>`ExportedUGCMap/`<br>`%s.xml` | `src/ms2/`<br>`commonfiles/`<br>`ugcmappackageinfo.cpp` | `LoadExportedUGCMap`<br>`0x1408b9cb0` | 6 | 0 |
| [XML pattern<br>_s__<br>fielddatacli](XML-pattern-_s__fielddatacli) | `./Data/`<br>`Xml/`<br>`MapXblock/`<br>`%s.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`fielddatacli.cpp` | `LoadXBlock`<br>`0x140a56690` | 21 | 0 |
| [XML pattern<br>_08d__unit_<br>140781d80_<br>ridingtable](XML-pattern-_08d__unit_140781d80_ridingtable) | `./Data/`<br>`Xml/Riding/`<br>`%08d.xml` | `src/ms2/`<br>`unnamed/`<br>`unit_140781d80_ridingtable.cpp` | `LoadRiding`<br>`0x140784a20,`<br>`LoadRidingEffectDummy`<br>`0x140784de0` | 34 | 0 |
| [XML<br>benchmark](XML-benchmark) | `./Data/`<br>`Xml/Table/`<br>`benchmark.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gameoption.cpp` | `FUN_1412438f0`<br>`0x1412438f0` | 5 | 0 |
| [XML<br>benchmarkOption](XML-benchmarkOption) | `./Data/`<br>`Xml/Table/`<br>`benchmarkOption.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gameoption.cpp` | `FUN_1412438f0`<br>`0x1412438f0` | 5 | 0 |
| [XML<br>DefaultKey](XML-DefaultKey) | `./Data/`<br>`Xml/Table/`<br>`default/`<br>`DefaultKey.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`keytable.cpp` | `OnKeyTable`<br>`0x141428bb0` | 5 | 0 |
| [XML<br>DefaultPSKey](XML-DefaultPSKey) | `./Data/`<br>`Xml/Table/`<br>`default/`<br>`DefaultPSKey.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`keytable.cpp` | `OnKeyTable`<br>`0x141428bb0` | 5 | 0 |
| [XML<br>DefaultXboxKey](XML-DefaultXboxKey) | `./Data/`<br>`Xml/Table/`<br>`default/`<br>`DefaultXboxKey.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`keytable.cpp` | `OnKeyTable`<br>`0x141428bb0` | 5 | 0 |
| [XML<br>fieldData](XML-fieldData) | `./Data/`<br>`Xml/Table/`<br>`fieldData.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`tableexporter.cpp,`<br>`src/ms2/`<br>`commonfiles/`<br>`fielddata.cpp` | `FUN_1418226b0`<br>`0x1418226b0,`<br>`LoadFieldData`<br>`0x140373d50` | 81 | 5 |
| [XML pattern<br>FieldMetaData_<br>_<br>tableexporter](XML-pattern-FieldMetaData__tableexporter) | `./Data/`<br>`Xml/Table/`<br>`{0}/`<br>`FieldMetaData.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`tableexporter.cpp` | `FUN_1418226b0`<br>`0x1418226b0` | 81 | 5 |
| [XML<br>customize](XML-customize) | `./data/`<br>`xml/camera/`<br>`customize.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uicameraeditdialog.cpp` | `LoadCustomizeCamera`<br>`0x1418de2b0` | 6 | 0 |
| [XML<br>SkillCompactControl](XML-SkillCompactControl) | `./data/`<br>`xml/table/`<br>`SkillCompactControl.xml` | `src/ms2/`<br>`commonfiles/`<br>`skillcompactcontroltable.cpp` | `Load`<br>`0x140dca800` | 5 | 0 |
| [XML<br>TestCamerValue](XML-TestCamerValue) | `./data/`<br>`xml/table/`<br>`TestCamerValue.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`camera.cpp` | `FUN_140aea4c0`<br>`0x140aea4c0` | 13 | 0 |
| [XML<br>magicPath](XML-magicPath) | `./data/`<br>`xml/table/`<br>`magicPath.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`magicdata.cpp` | `LoadMagicPath`<br>`0x14145c4d0` | 23 | 0 |
| [XML<br>mapSpawnTag](XML-mapSpawnTag) | `./data/`<br>`xml/table/`<br>`mapSpawnTag.xml` | `src/ms2/`<br>`commonfiles/`<br>`fielddata.cpp` | `LoadMapSpawnTag`<br>`0x140373340` | 14 | 5 |
| [XML<br>ignorepackfile](XML-ignorepackfile) | `./data/`<br>`xmldebug/`<br>`ignorepackfile.xml` | `src/ms2/`<br>`client/`<br>`ms2/ms2.cpp` | `InitInstance`<br>`0x14148f360` | 160 | 11 |
| [XML<br>ignorepackfile_<br>cn](XML-ignorepackfile_cn) | `./data/`<br>`xmldebug/`<br>`ignorepackfile_cn.xml` | `src/ms2/`<br>`client/`<br>`ms2/ms2.cpp` | `InitInstance`<br>`0x14148f360` | 160 | 11 |
| [XML<br>AccountOption](XML-AccountOption) | `AccountOption.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gameoption.cpp` | `LoadAccountOption`<br>`0x141242570` | 1 | 0 |
| [XML<br>AdventureLevelAbility](XML-AdventureLevelAbility) | `AdventureLevelAbility.xml` | `src/ms2/`<br>`commonfiles/`<br>`adventureleveltablehelper.cpp` | `LoadAbility`<br>`0x140196550` | 1 | 0 |
| [XML<br>AdventureLevelMission](XML-AdventureLevelMission) | `AdventureLevelMission.xml` | `src/ms2/`<br>`commonfiles/`<br>`adventureleveltablehelper.cpp` | `LoadMission`<br>`0x1401968b0` | 1 | 0 |
| [XML<br>AdventureLevelReward](XML-AdventureLevelReward) | `AdventureLevelReward.xml` | `src/ms2/`<br>`commonfiles/`<br>`adventureleveltablehelper.cpp` | `LoadReward`<br>`0x1401961c0` | 2 | 0 |
| [XML<br>AttendGiftData](XML-AttendGiftData) | `AttendGiftData.xml` | `src/ms2/`<br>`commonfiles/`<br>`attendgiftdatagroup.cpp` | `Load`<br>`0x1401ae2f0` | 6 | 0 |
| [XML<br>AutoActionPricePackage](XML-AutoActionPricePackage) | `AutoActionPricePackage.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`smartpushtable.cpp` | `LoadPackages`<br>`0x140810d30` | 5 | 0 |
| [XML<br>CAchieveGradeData<br>first<br>Achieve](XML-CAchieveGradeData-first-Achieve) | `CAchieveGradeData`<br>`first`<br>`Achieve.xml` | `src/ms2/`<br>`commonfiles/`<br>`achievedata.cpp` | `Load`<br>`0x14015c270` | 19 | 0 |
| [XML<br>CharacterAbility](XML-CharacterAbility) | `CharacterAbility.xml` | `src/ms2/`<br>`commonfiles/`<br>`characterability.cpp` | `LoadCharacterAbility`<br>`0x1401dfd40` | 7 | 0 |
| [XML<br>CharacterAbilityCategory](XML-CharacterAbilityCategory) | `CharacterAbilityCategory.xml` | `src/ms2/`<br>`commonfiles/`<br>`characterability.cpp` | `LoadCharacterAbilityCategory`<br>`0x1401df860` | 5 | 0 |
| [XML<br>CharacterOption](XML-CharacterOption) | `CharacterOption.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gameoption.cpp` | `LoadCharacterOption`<br>`0x141242990` | 1 | 0 |
| [XML<br>ShaderVer](XML-ShaderVer) | `Config/`<br>`ShaderVer.xml` | `src/ms2/`<br>`client/`<br>`ms2/ms2.cpp` | `PrepareShaderCache`<br>`0x14148a9a0` | 1 | 0 |
| [XML<br>CooltimeTable](XML-CooltimeTable) | `CooltimeTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`cooltimemanager.cpp` | `Load`<br>`0x140a40a40` | 7 | 0 |
| [XML<br>CostumeSet](XML-CostumeSet) | `CostumeSet.xml` | `src/ms2/`<br>`unnamed/`<br>`unit_140535bc0_costumesettable.cpp` | `LoadXml`<br>`0x1405361e0` | 7 | 0 |
| [XML<br>DebugChatCommand](XML-DebugChatCommand) | `DebugChatCommand.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uimessenger.cpp` | `LoadDebugChatCommand`<br>`0x141a0d930` | 5 | 0 |
| [XML DropIcon](XML-DropIcon) | `DropIcon.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`dropitemdata.cpp` | `Get`<br>`0x1411929e0` | 3 | 0 |
| [XML<br>DungeonConfig](XML-DungeonConfig) | `DungeonConfig.xml` | `src/ms2/`<br>`commonfiles/`<br>`dungeonroom.cpp` | `LoadConfig`<br>`0x14031fe80` | 86 | 0 |
| [XML<br>DungeonRankReward](XML-DungeonRankReward) | `DungeonRankReward.xml` | `src/ms2/`<br>`commonfiles/`<br>`dungeonroom.cpp` | `LoadRankRewards`<br>`0x140320050` | 87 | 0 |
| [XML<br>DungeonRewardCoupon](XML-DungeonRewardCoupon) | `DungeonRewardCoupon.xml` | `src/ms2/`<br>`commonfiles/`<br>`dungeonroom.cpp` | `LoadCoupons`<br>`0x140322000` | 83 | 0 |
| [XML<br>DungeonRoom](XML-DungeonRoom) | `DungeonRoom.xml` | `src/ms2/`<br>`commonfiles/`<br>`dungeonroom.cpp` | `LoadRooms`<br>`0x14031f8a0` | 87 | 0 |
| [XML<br>DungeonRoundData](XML-DungeonRoundData) | `DungeonRoundData.xml` | `src/ms2/`<br>`commonfiles/`<br>`dungeonroom.cpp` | `LoadRoundGroups`<br>`0x140320340` | 87 | 0 |
| [XML<br>DungeonSeason](XML-DungeonSeason) | `DungeonSeason.xml` | `src/ms2/`<br>`commonfiles/`<br>`dungeonroom.cpp` | `LoadSeasons`<br>`0x14031fbf0` | 87 | 0 |
| [XML Eff_<br>AfterImage](XML-Eff_AfterImage) | `Eff_AfterImage.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`usercommandcli.cpp` | `ShowEffectAfterimage`<br>`0x1413687d0` | 6 | 0 |
| [XML<br>EventSound](XML-EventSound) | `EventSound.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`soundproperty.cpp` | `Load`<br>`0x141791940` | 16 | 0 |
| [XML<br>ExpBaseTable](XML-ExpBaseTable) | `ExpBaseTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`exptable.cpp` | `LoadReward`<br>`0x140352ac0` | 2 | 0 |
| [XML<br>FieldMetaData](XML-FieldMetaData) | `FieldMetaData.xml` | `src/ms2/`<br>`commonfiles/`<br>`fieldmetatable.cpp` | `LoadFieldMetaData`<br>`0x1406f9dd0` | 19 | 0 |
| [XML<br>FieldWarData](XML-FieldWarData) | `FieldWarData.xml` | `src/ms2/`<br>`commonfiles/`<br>`fieldwardata.cpp` | `Load`<br>`0x1403826e0` | 13 | 0 |
| [XML<br>GameEvent](XML-GameEvent) | `GameEvent.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`tableexporter.cpp` | `FUN_1418226b0`<br>`0x1418226b0` | 81 | 5 |
| [XML<br>GameOption](XML-GameOption) | `GameOption.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gameoption.cpp` | `LoadGameOption`<br>`0x141241f30,`<br>`FUN_141242f60`<br>`0x141242f60` | 6 | 0 |
| [XML<br>GuildBuff](XML-GuildBuff) | `GuildBuff.xml` | `src/ms2/`<br>`commonfiles/`<br>`guilddef_2.cpp` | `LoadGuildBuff`<br>`0x1404d5d20` | 12 | 0 |
| [XML<br>GuildContribution](XML-GuildContribution) | `GuildContribution.xml` | `src/ms2/`<br>`commonfiles/`<br>`guilddef_2.cpp` | `LoadGuildContribution`<br>`0x1404d6ec0` | 6 | 0 |
| [XML<br>GuildEvent](XML-GuildEvent) | `GuildEvent.xml` | `src/ms2/`<br>`commonfiles/`<br>`guilddef_2.cpp` | `LoadGuildEvent`<br>`0x1404d5fa0` | 4 | 0 |
| [XML<br>GuildHouse](XML-GuildHouse) | `GuildHouse.xml` | `src/ms2/`<br>`commonfiles/`<br>`guilddef_2.cpp` | `LoadGuildHouse`<br>`0x1404d6210` | 12 | 0 |
| [XML GuildNpc](XML-GuildNpc) | `GuildNpc.xml` | `src/ms2/`<br>`commonfiles/`<br>`guilddef_2.cpp` | `LoadGuildNpc`<br>`0x1404d64c0` | 10 | 0 |
| [XML<br>GuildProperty](XML-GuildProperty) | `GuildProperty.xml` | `src/ms2/`<br>`commonfiles/`<br>`guilddef_2.cpp` | `LoadGuildProperty`<br>`0x1404d5a50` | 24 | 0 |
| [XML<br>GuildQuestRewardFactor](XML-GuildQuestRewardFactor) | `GuildQuestRewardFactor.xml` | `src/ms2/`<br>`commonfiles/`<br>`guilddef_2.cpp` | `LoadGuildQuestRewardFactor`<br>`0x1404d6ac0` | 11 | 5 |
| [XML<br>GuildRaid](XML-GuildRaid) | `GuildRaid.xml` | `src/ms2/`<br>`commonfiles/`<br>`guilddef_2.cpp` | `LoadGuildRaid`<br>`0x1404d67e0` | 9 | 0 |
| [XML Housing](XML-Housing) | `Housing.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdatatable.cpp` | `LoadHousing`<br>`0x14055b030` | 1 | 0 |
| [XML<br>IndividualArena](XML-IndividualArena) | `IndividualArena.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`individualarenadata.cpp` | `Load`<br>`0x14051a360` | 13 | 0 |
| [XML<br>InstrumentCategoryInfo](XML-InstrumentCategoryInfo) | `InstrumentCategoryInfo.xml` | `src/ms2/`<br>`unnamed/`<br>`unit_14072bdc0_instrumenttable.cpp` | `LoadCategories`<br>`0x14072c920` | 1 | 0 |
| [XML<br>InstrumentInfo](XML-InstrumentInfo) | `InstrumentInfo.xml` | `src/ms2/`<br>`unnamed/`<br>`unit_14072bdc0_instrumenttable.cpp` | `LoadInstruments`<br>`0x14072c6c0` | 1 | 0 |
| [XML<br>InteractObject](XML-InteractObject) | `InteractObject.xml` | `src/ms2/`<br>`commonfiles/`<br>`interactobjectdata.cpp` | `Load`<br>`0x14051ce70,`<br>`LoadAll`<br>`0x14051f2b0` | 74 | 0 |
| [XML<br>InteractObject_<br>mastery](XML-InteractObject_mastery) | `InteractObject_mastery.xml` | `src/ms2/`<br>`commonfiles/`<br>`interactobjectdata.cpp` | `LoadAll`<br>`0x14051f2b0` | 72 | 0 |
| [XML<br>ItemChangeBeauty](XML-ItemChangeBeauty) | `ItemChangeBeauty.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdata.cpp` | `Load`<br>`0x1405394c0` | 22 | 0 |
| [XML ItemData](XML-ItemData) | `ItemData.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdatatable.cpp` | `Load`<br>`0x140556b70` | 38 | 0 |
| [XML<br>ItemEnchantTransform](XML-ItemEnchantTransform) | `ItemEnchantTransform.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemenchanttransformtable.cpp` | `LoadItemEnchantTransform`<br>`0x140591630` | 13 | 0 |
| [XML<br>ItemExchangeScrollTable](XML-ItemExchangeScrollTable) | `ItemExchangeScrollTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemexchangescrolltable.cpp` | `Load`<br>`0x1405951f0` | 12 | 0 |
| [XML<br>ItemGemProperty_<br>charEffect](XML-ItemGemProperty_charEffect) | `ItemGemProperty_charEffect.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemgempropertytable.cpp` | `Load`<br>`0x1405abe50` | 12 | 0 |
| [XML<br>ItemGemProperty_<br>effect](XML-ItemGemProperty_effect) | `ItemGemProperty_effect.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemgempropertytable.cpp` | `Load`<br>`0x1405abe50` | 12 | 0 |
| [XML<br>ItemGemProperty_<br>swim](XML-ItemGemProperty_swim) | `ItemGemProperty_swim.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemgempropertytable.cpp` | `Load`<br>`0x1405abe50` | 12 | 0 |
| [XML<br>ItemGemProperty_<br>tomb](XML-ItemGemProperty_tomb) | `ItemGemProperty_tomb.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemgempropertytable.cpp` | `Load`<br>`0x1405abe50` | 12 | 0 |
| [XML<br>ItemOptionConstant](XML-ItemOptionConstant) | `ItemOptionConstant.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemoptiondata_3.cpp` | `LoadItemOptionConstant`<br>`0x1405f8310` | 9 | 0 |
| [XML MaidExp](XML-MaidExp) | `MaidExp.xml` | `src/ms2/`<br>`commonfiles/`<br>`maid.cpp` | `Load`<br>`0x14067eab0` | 29 | 0 |
| [XML<br>MaidGradeInfo](XML-MaidGradeInfo) | `MaidGradeInfo.xml` | `src/ms2/`<br>`commonfiles/`<br>`maidgradejockpottable.cpp` | `Load`<br>`0x1406847c0` | 28 | 0 |
| [XML<br>MaidManufactureMessage](XML-MaidManufactureMessage) | `MaidManufactureMessage.xml` | `src/ms2/`<br>`commonfiles/`<br>`maid.cpp` | `Load`<br>`0x14067f920` | 29 | 0 |
| [XML<br>MaidProperty](XML-MaidProperty) | `MaidProperty.xml` | `src/ms2/`<br>`commonfiles/`<br>`maid.cpp` | `Load`<br>`0x14067ee90` | 29 | 0 |
| [XML<br>MaidPropertyString](XML-MaidPropertyString) | `MaidPropertyString.xml` | `src/ms2/`<br>`commonfiles/`<br>`maid.cpp` | `Load`<br>`0x14067f320` | 29 | 0 |
| [XML<br>MaidRecipe](XML-MaidRecipe) | `MaidRecipe.xml` | `src/ms2/`<br>`commonfiles/`<br>`maidgradejockpottable.cpp` | `Load`<br>`0x140684ea0` | 28 | 0 |
| [XML<br>MaidRecipeGroup](XML-MaidRecipeGroup) | `MaidRecipeGroup.xml` | `src/ms2/`<br>`commonfiles/`<br>`maidgradejockpottable.cpp` | `Load`<br>`0x140685760` | 28 | 0 |
| [XML<br>MaidSalary](XML-MaidSalary) | `MaidSalary.xml` | `src/ms2/`<br>`commonfiles/`<br>`pricetable.cpp` | `Load`<br>`0x140738ba0` | 7 | 0 |
| [XML<br>MapContinentTable](XML-MapContinentTable) | `MapContinentTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`continentregiontable.cpp` | `Load`<br>`0x1402c52b0` | 4 | 0 |
| [XML<br>MentoringConfig](XML-MentoringConfig) | `MentoringConfig.xml` | `src/ms2/`<br>`commonfiles/`<br>`mentoringdatatable.cpp` | `Load`<br>`0x14069bd90` | 5 | 0 |
| [XML<br>MusicScore](XML-MusicScore) | `MusicScore.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdatatable.cpp` | `LoadMusicScore`<br>`0x14055ad50` | 1 | 0 |
| [XML<br>NpcDataTable_<br>cpp_Init _<br>File not<br>found<br>NpcRegionSpawnData](XML-NpcDataTable_cpp_Init-_-File-not-found-NpcRegionSpawnData) | `NpcDataTable.cpp:`<br>`Init : File`<br>`not found`<br>`NpcRegionSpawnData.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcdata.cpp` | `LoadRegionSpawn`<br>`0x1406ce6d0` | 6 | 0 |
| [XML<br>NpcRegionSpawnData](XML-NpcRegionSpawnData) | `NpcRegionSpawnData.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcdata.cpp` | `LoadRegionSpawn`<br>`0x1406ce6d0` | 6 | 0 |
| [XML<br>ObjectData](XML-ObjectData) | `ObjectData.xml` | `src/ms2/`<br>`commonfiles/`<br>`objectdatatable.cpp` | `Load`<br>`0x14070c590` | 3 | 0 |
| [XML<br>Optimization](XML-Optimization) | `Optimization.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`optimizer.cpp` | `LoadOptimization`<br>`0x14161c490` | 11 | 11 |
| [XML<br>QuestData](XML-QuestData) | `QuestData.xml` | `src/ms2/`<br>`commonfiles/`<br>`questdata.cpp` | `LoadQuestData`<br>`0x14074c320` | 91 | 0 |
| [XML<br>QuestDescription_<br>final](XML-QuestDescription_final) | `QuestDescription_final.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`questuidata.cpp` | `LoadQuestDescription`<br>`0x1416e4340` | 3 | 0 |
| [XML<br>QuestGroupTable](XML-QuestGroupTable) | `QuestGroupTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`questdata.cpp` | `LoadQuestGroupTable`<br>`0x140750120` | 3 | 0 |
| [XML<br>QuestMaskNpc](XML-QuestMaskNpc) | `QuestMaskNpc.xml` | `src/ms2/`<br>`commonfiles/`<br>`questmasktable.cpp` | `Load`<br>`0x1407649d0` | 6 | 0 |
| [XML<br>QuestMaskPortal](XML-QuestMaskPortal) | `QuestMaskPortal.xml` | `src/ms2/`<br>`commonfiles/`<br>`questmasktable.cpp` | `Load`<br>`0x1407649d0` | 6 | 0 |
| [XML<br>RewardContent](XML-RewardContent) | `RewardContent.xml` | `src/ms2/`<br>`commonfiles/`<br>`rewardcontentstable.cpp` | `ReadContents`<br>`0x140771730` | 15 | 0 |
| [XML<br>RewardContentExpStaticTable](XML-RewardContentExpStaticTable) | `RewardContentExpStaticTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`exptable.cpp` | `LoadReward`<br>`0x140352ac0` | 2 | 0 |
| [XML<br>RewardContentItemTable](XML-RewardContentItemTable) | `RewardContentItemTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`rewardcontentstable.cpp` | `ReadItemTable`<br>`0x1407713d0` | 15 | 0 |
| [XML<br>RewardContentMesoStaticTable](XML-RewardContentMesoStaticTable) | `RewardContentMesoStaticTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`rewardcontentstable.cpp` | `Load`<br>`0x140770d30` | 15 | 0 |
| [XML<br>RewardContentMesoTable](XML-RewardContentMesoTable) | `RewardContentMesoTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`rewardcontentstable.cpp` | `Load`<br>`0x140770d30` | 15 | 0 |
| [XML<br>RewardPreview_<br>boss](XML-RewardPreview_boss) | `RewardPreview_boss.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`rewardpreviewitem.cpp` | `LoadBoss`<br>`0x140dc49e0` | 5 | 0 |
| [XML<br>RewardPreview_<br>dungeon](XML-RewardPreview_dungeon) | `RewardPreview_dungeon.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`rewardpreviewitem.cpp` | `LoadDungeon`<br>`0x140dc4c60` | 5 | 0 |
| [XML pattern<br>SeasonData__<br>0___<br>seasondatatable](XML-pattern-SeasonData__0___seasondatatable) | `SeasonData_{0}.xml` | `src/ms2/`<br>`commonfiles/`<br>`seasondatatable.cpp` | `Load`<br>`0x140791c30` | 7 | 0 |
| [XML<br>SeasonReward_<br>mapleSurvival](XML-SeasonReward_mapleSurvival) | `SeasonReward_mapleSurvival.xml` | `src/ms2/`<br>`commonfiles/`<br>`seasondatatable.cpp` | `ReadRewards`<br>`0x140793990` | 9 | 0 |
| [XML<br>SetItemName](XML-SetItemName) | `SetItemName.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`stringtable.cpp` | `Load`<br>`0x141810f70,`<br>`GetSetItemName`<br>`0x1418128c0` | 16 | 0 |
| [XML<br>SidePopupTalk](XML-SidePopupTalk) | `SidePopupTalk.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uisidepopuptalk_3.cpp` | `Init`<br>`0x140e8e020` | 15 | 5 |
| [XML<br>StateEffectPC](XML-StateEffectPC) | `StateEffectPC.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`stateeffectmgr.cpp` | `Load`<br>`0x140c9f8f0` | 4 | 0 |
| [XML<br>TriggerVoice](XML-TriggerVoice) | `TriggerVoice.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`soundproperty.cpp` | `Load`<br>`0x141791940` | 16 | 0 |
| [XML<br>UGCMapSetItem](XML-UGCMapSetItem) | `UGCMapSetItem.xml` | `src/ms2/`<br>`commonfiles/`<br>`ugcmapsetiteminfo.cpp` | `LoadUGCMapSetItem`<br>`0x140b9e100` | 8 | 0 |
| [XML<br>UGCMapSetItemName](XML-UGCMapSetItemName) | `UGCMapSetItemName.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`stringtable.cpp` | `Load`<br>`0x141810f70,`<br>`GetUGCMapSetItemName`<br>`0x141812a80` | 16 | 0 |
| [XML<br>UnlimitedEnchantOption](XML-UnlimitedEnchantOption) | `UnlimitedEnchantOption.xml` | `src/ms2/`<br>`commonfiles/`<br>`unlimitedenchantoption.cpp` | `Load`<br>`0x1408c37f0` | 8 | 0 |
| [XML<br>achieveCategory](XML-achieveCategory) | `achieveCategory.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`achievemanager.cpp` | `Load`<br>`0x14093e610` | 12 | 0 |
| [XML<br>achieveDescription](XML-achieveDescription) | `achieveDescription.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`achievemanager.cpp` | `LoadDesc`<br>`0x14093af50` | 5 | 0 |
| [XML<br>arcadeGame](XML-arcadeGame) | `arcadeGame.xml` | `src/ms2/`<br>`commonfiles/`<br>`arcademaindata.cpp` | `LoadMain`<br>`0x1401a2e90` | 5 | 0 |
| [XML<br>arcadeGameRecord](XML-arcadeGameRecord) | `arcadeGameRecord.xml` | `src/ms2/`<br>`commonfiles/`<br>`arcademaindata.cpp` | `LoadRecord`<br>`0x1401a35d0` | 6 | 0 |
| [XML<br>arcadeReward](XML-arcadeReward) | `arcadeReward.xml` | `src/ms2/`<br>`commonfiles/`<br>`arcademaindata.cpp` | `LoadReward`<br>`0x1401a31a0` | 5 | 0 |
| [XML bankType](XML-bankType) | `bankType.xml` | `src/ms2/`<br>`commonfiles/`<br>`banktable.cpp` | `LoadBankType`<br>`0x1401b47a0` | 4 | 0 |
| [XML banner](XML-banner) | `banner.xml` | `src/ms2/`<br>`unnamed/`<br>`unit_1401b6d10_fieldbannerdata.cpp` | `LoadTable`<br>`0x1401b7260` | 11 | 0 |
| [XML<br>blackMarketSearchableItemID](XML-blackMarketSearchableItemID) | `blackMarketSearchableItemID.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdatatable.cpp` | `LoadBlackMarketSearchable`<br>`0x140557050` | 5 | 0 |
| [XML<br>changeJob](XML-changeJob) | `changeJob.xml` | `src/ms2/`<br>`commonfiles/`<br>`changejobtable.cpp` | `Load`<br>`0x1401d6550` | 15 | 0 |
| [XML<br>chapterBook](XML-chapterBook) | `chapterBook.xml` | `src/ms2/`<br>`commonfiles/`<br>`chapterbooktable.cpp` | `Load`<br>`0x1401d8ff0` | 8 | 0 |
| [XML<br>characterCreateSelect](XML-characterCreateSelect) | `characterCreateSelect.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uicharactercreateselectdialog.cpp` | `LoadCharacterCreateSelect`<br>`0x140f2ef10` | 15 | 0 |
| [XML<br>chatCommand](XML-chatCommand) | `chatCommand.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`usercommandcli.cpp` | `Load`<br>`0x141362920` | 8 | 1 |
| [XML clubBuff](XML-clubBuff) | `clubBuff.xml` | `src/ms2/`<br>`commonfiles/`<br>`clubcommon.cpp` | `LoadClubBuff`<br>`0x1402113f0` | 3 | 0 |
| [XML<br>colorConstants](XML-colorConstants) | `colorConstants.xml` | `src/ms2/`<br>`unnamed/`<br>`unit_1402ab440_constantsblocks.cpp` | `LoadFiles`<br>`0x1402b2010` | 7 | 0 |
| [XML<br>colorPalette](XML-colorPalette) | `colorPalette.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdatatable.cpp` | `Load`<br>`0x140556b70` | 38 | 0 |
| [XML<br>commonExpTable](XML-commonExpTable) | `commonExpTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`exptable.cpp` | `LoadCommonExp`<br>`0x140352ba0` | 3 | 0 |
| [XML<br>constants](XML-constants) | `constants.xml` | `src/ms2/`<br>`unnamed/`<br>`unit_1402ab440_constantsblocks.cpp` | `LoadFiles`<br>`0x1402b2010` | 7 | 0 |
| [XML<br>coupleEmotion](XML-coupleEmotion) | `coupleEmotion.xml` | `src/ms2/`<br>`commonfiles/`<br>`coupleemotiontable.cpp` | `Load`<br>`0x1402c6f50` | 10 | 0 |
| [XML<br>defaultItems](XML-defaultItems) | `defaultItems.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdefaultdata.cpp` | `Load`<br>`0x140583fa0` | 9 | 0 |
| [XML<br>dungeonCategory](XML-dungeonCategory) | `dungeonCategory.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uidungeoncategory.cpp` | `Load`<br>`0x140c08b50` | 2 | 0 |
| [XML<br>effectLimitCount](XML-effectLimitCount) | `effectLimitCount.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`effectskipmgr.cpp` | `LoadLimitCount`<br>`0x1411b8d20` | 6 | 0 |
| [XML<br>effectOption](XML-effectOption) | `effectOption.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`effectskipmgr.cpp` | `LoadOption`<br>`0x1411b89e0` | 1 | 0 |
| [XML effect_<br>benchmark](XML-effect_benchmark) | `effect_benchmark.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`effectskipmgr.cpp` | `LoadBenchmark`<br>`0x1411b9900` | 2 | 0 |
| [XML<br>enchantLimitTable](XML-enchantLimitTable) | `enchantLimitTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemenchantlimittable.cpp` | `Load`<br>`0x14058dc50` | 9 | 0 |
| [XML<br>enchantScroll](XML-enchantScroll) | `enchantScroll.xml` | `src/ms2/`<br>`commonfiles/`<br>`enchantscrolldata.cpp` | `LoadScrolls`<br>`0x14034de20` | 17 | 0 |
| [XML<br>enchantScrollRecipe](XML-enchantScrollRecipe) | `enchantScrollRecipe.xml` | `src/ms2/`<br>`commonfiles/`<br>`enchantscrolldata.cpp` | `LoadRecipes`<br>`0x14034e0d0` | 16 | 0 |
| [XML fame](XML-fame) | `fame.xml` | `src/ms2/`<br>`commonfiles/`<br>`famegradedata.cpp` | `LoadFame`<br>`0x1403598c0` | 19 | 0 |
| [XML fameDef](XML-fameDef) | `fameDef.xml` | `src/ms2/`<br>`commonfiles/`<br>`famegradedata.cpp` | `LoadFameDef`<br>`0x14035a460` | 19 | 0 |
| [XML<br>fameLimit](XML-fameLimit) | `fameLimit.xml` | `src/ms2/`<br>`commonfiles/`<br>`famegradedata.cpp` | `LoadFameLimit`<br>`0x140359e60` | 19 | 0 |
| [XML fameLog](XML-fameLog) | `fameLog.xml` | `src/ms2/`<br>`commonfiles/`<br>`famegradedata.cpp` | `LoadFameLog`<br>`0x140359bd0` | 19 | 0 |
| [XML<br>famePickMethod](XML-famePickMethod) | `famePickMethod.xml` | `src/ms2/`<br>`commonfiles/`<br>`famegradedata.cpp` | `LoadPickMethod`<br>`0x14035a0f0` | 25 | 0 |
| [XML feature](XML-feature) | `feature.xml` | `src/ms2/`<br>`commonfiles/`<br>`featuremanager.cpp` | `LoadFeature`<br>`0x14036d040` | 1 | 0 |
| [XML feature_<br>setting](XML-feature_setting) | `feature_setting.xml` | `src/ms2/`<br>`commonfiles/`<br>`featuremanager.cpp` | `LoadFeatureSetting`<br>`0x14036cd50` | 1 | 0 |
| [XML<br>fieldMission](XML-fieldMission) | `fieldMission.xml` | `src/ms2/`<br>`commonfiles/`<br>`fieldmissiontable.cpp` | `Load`<br>`0x14037c010` | 4 | 0 |
| [XML fish](XML-fish) | `fish.xml` | `src/ms2/`<br>`commonfiles/`<br>`fishsimultedata.cpp` | `LoadFish`<br>`0x1403b2540` | 24 | 0 |
| [XML<br>fishHabitat](XML-fishHabitat) | `fishHabitat.xml` | `src/ms2/`<br>`commonfiles/`<br>`fishsimultedata.cpp` | `LoadHabitats`<br>`0x1403b2a80` | 2 | 0 |
| [XML<br>fishingRod](XML-fishingRod) | `fishingRod.xml` | `src/ms2/`<br>`commonfiles/`<br>`fishsimultedata.cpp` | `LoadRods`<br>`0x1403b27e0` | 24 | 0 |
| [XML<br>fishingSpot](XML-fishingSpot) | `fishingSpot.xml` | `src/ms2/`<br>`commonfiles/`<br>`fishsimultedata.cpp` | `LoadSpots`<br>`0x1403b22a0` | 24 | 0 |
| [XML gacha_<br>info](XML-gacha_info) | `gacha_info.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemgachaboxtable.cpp` | `Load`<br>`0x14059dea0` | 19 | 0 |
| [XML gameMenu](XML-gameMenu) | `gameMenu.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gameeventmanagercli.cpp` | `LoadXml`<br>`0x140cf6ef0` | 5 | 0 |
| [XML<br>gameOptionLocale](XML-gameOptionLocale) | `gameOptionLocale.xml` | `src/ms2/`<br>`commonfiles/`<br>`localepath.cpp` | `LoadGameOptionLocale`<br>`0x14064f390` | 4 | 0 |
| [XML<br>gameRankingCategory](XML-gameRankingCategory) | `gameRankingCategory.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uigamerankingdialog.cpp` | `LoadGameRankingCategory`<br>`0x140e2e1d0` | 8 | 0 |
| [XML<br>glideData](XML-glideData) | `glideData.xml` | `src/ms2/`<br>`commonfiles/`<br>`skilloverlapcompare.cpp` | `LoadGlideData`<br>`0x1407eef70` | 75 | 0 |
| [XML<br>globalDropItemBox_<br>Final](XML-globalDropItemBox_Final) | `globalDropItemBox_Final.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdroptable.cpp` | `LoadGlobalBoxes`<br>`0x1402ec9a0` | 46 | 0 |
| [XML<br>globalDropItemSet_<br>Final](XML-globalDropItemSet_Final) | `globalDropItemSet_Final.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdroptable.cpp` | `LoadGlobalGroups`<br>`0x1402ecce0` | 46 | 0 |
| [XML guide](XML-guide) | `guide.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`guideentity_1b.cpp` | `Load`<br>`0x14138b3e0` | 6 | 0 |
| [XML<br>hideAndSeek](XML-hideAndSeek) | `hideAndSeek.xml` | `src/ms2/`<br>`commonfiles/`<br>`hideandseek.cpp` | `LoadHideAndSeek`<br>`0x14050a830` | 2 | 0 |
| [XML hitSound](XML-hitSound) | `hitSound.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`soundproperty.cpp` | `Load`<br>`0x141791940` | 16 | 0 |
| [XML<br>individualItemDrop_<br>Final](XML-individualItemDrop_Final) | `individualItemDrop_Final.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdroptable.cpp` | `LoadIndividualBoxes`<br>`0x1402ed0a0` | 46 | 0 |
| [XML<br>introMovie](XML-introMovie) | `introMovie.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uiintromovie.cpp` | `LoadIntroMovie`<br>`0x141995880` | 7 | 0 |
| [XML<br>itemBreakIngredient](XML-itemBreakIngredient) | `itemBreakIngredient.xml` | `src/ms2/`<br>`commonfiles/`<br>`item.cpp` | `LoadBreakItems`<br>`0x14052e010` | 2 | 0 |
| [XML<br>itemDefine](XML-itemDefine) | `itemDefine.xml` | `src/ms2/`<br>`commonfiles/`<br>`banktable.cpp` | `LoadItemDefine`<br>`0x1401b4460` | 3 | 0 |
| [XML<br>itemExtraction](XML-itemExtraction) | `itemExtraction.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemextractiontable.cpp` | `Load`<br>`0x140597150` | 3 | 0 |
| [XML<br>itemGemstoneUpgrade](XML-itemGemstoneUpgrade) | `itemGemstoneUpgrade.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemgemstonedata.cpp` | `Load`<br>`0x1405b0dc0` | 9 | 0 |
| [XML<br>itemLapenshardUpgrade](XML-itemLapenshardUpgrade) | `itemLapenshardUpgrade.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemlapensharddata.cpp` | `Load`<br>`0x1405b4880` | 11 | 0 |
| [XML<br>itemMergeOptionBase](XML-itemMergeOptionBase) | `itemMergeOptionBase.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemmergeoptiontable.cpp` | `LoadItemMergeOptionBase`<br>`0x1405bfc70` | 12 | 0 |
| [XML itemName](XML-itemName) | `itemName.xml` | `src/ms2/`<br>`commonfiles/`<br>`blackmarketitemoption.cpp,`<br>`src/ms2/`<br>`commonfiles/`<br>`itemdatatable.cpp` | `LoadItemNames`<br>`0x1401bd470,`<br>`LoadItemNameIds`<br>`0x1405594b0` | 7 | 0 |
| [XML<br>itemOptionSkillTier](XML-itemOptionSkillTier) | `itemOptionSkillTier.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`skilltieroptionmanager.cpp` | `LoadItemOptionSkillTier`<br>`0x14080bc00` | 3 | 0 |
| [XML<br>itemOptionVariation](XML-itemOptionVariation) | `itemOptionVariation.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemoptiondata_3.cpp` | `LoadItemOptionVariation`<br>`0x1405f8780` | 5 | 0 |
| [XML<br>itemRePackingScroll](XML-itemRePackingScroll) | `itemRePackingScroll.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemrepackingscrolldata.cpp` | `Load`<br>`0x14061d130` | 7 | 0 |
| [XML<br>itemRemakeScroll](XML-itemRemakeScroll) | `itemRemakeScroll.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemremakescrolldata.cpp` | `Load`<br>`0x140615700` | 10 | 0 |
| [XML<br>itemSocket](XML-itemSocket) | `itemSocket.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemsocketsystemutil.cpp` | `Load`<br>`0x14062cbc0` | 6 | 0 |
| [XML<br>itemSocketScroll](XML-itemSocketScroll) | `itemSocketScroll.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemsocketscrolldata.cpp` | `Load`<br>`0x140624cc0` | 10 | 0 |
| [XML<br>itemWebfinder](XML-itemWebfinder) | `itemWebfinder.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gamedictionarymanager.cpp` | `LoadItem`<br>`0x1403b77e0` | 5 | 0 |
| [XML job](XML-job) | `job.xml` | `src/ms2/`<br>`commonfiles/`<br>`jobtable.cpp` | `Load`<br>`0x140644540` | 25 | 0 |
| [XML<br>jobConditionTable](XML-jobConditionTable) | `jobConditionTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`jobconditiontable.cpp` | `Load`<br>`0x140636000` | 4 | 0 |
| [XML<br>jobPreview](XML-jobPreview) | `jobPreview.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uijobchangedialog.cpp` | `LoadJobPreview`<br>`0x1419db630` | 4 | 0 |
| [XML<br>keySetting](XML-keySetting) | `keySetting.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`keytable.cpp` | `LoadKeySettingTable`<br>`0x14142fff0` | 8 | 0 |
| [XML pattern<br>keySetting__<br>0___keytable](XML-pattern-keySetting__0___keytable) | `keySetting_{0}.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`keytable.cpp` | `SaveKeySetting`<br>`0x14142f8b0,`<br>`LoadKeySetting`<br>`0x14142fc10` | 3 | 0 |
| [XML<br>korDynamicAction](XML-korDynamicAction) | `korDynamicAction.xml` | `src/ms2/`<br>`commonfiles/`<br>`dynamicactiondata.cpp` | `Load`<br>`0x140347180` | 7 | 0 |
| [XML<br>korItemDescription](XML-korItemDescription) | `korItemDescription.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`stringtable.cpp` | `Load`<br>`0x141810f70,`<br>`GetItemDescription`<br>`0x141811c90` | 16 | 0 |
| [XML<br>korJobDescription](XML-korJobDescription) | `korJobDescription.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uijobchangedialog.cpp` | `LoadJobDescription`<br>`0x1419db970` | 1 | 0 |
| [XML<br>learningQuest](XML-learningQuest) | `learningQuest.xml` | `src/ms2/`<br>`commonfiles/`<br>`learningquesttable.cpp` | `Load`<br>`0x14064cc80` | 13 | 0 |
| [XML<br>loadingImage](XML-loadingImage) | `loadingImage.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`loadingimagetable.cpp` | `Load`<br>`0x140d44590` | 7 | 0 |
| [XML<br>lobbyField](XML-lobbyField) | `lobbyField.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`scenestatemulti.cpp` | `Load`<br>`0x14174d4d0` | 1 | 0 |
| [XML mastery](XML-mastery) | `mastery.xml` | `src/ms2/`<br>`commonfiles/`<br>`masterytable.cpp` | `LoadMastery`<br>`0x140669c90` | 7 | 0 |
| [XML<br>masteryDifferentialFactor](XML-masteryDifferentialFactor) | `masteryDifferentialFactor.xml` | `src/ms2/`<br>`commonfiles/`<br>`masterytable.cpp` | `LoadDifferentials`<br>`0x14066a740` | 3 | 0 |
| [XML<br>masteryReceipe](XML-masteryReceipe) | `masteryReceipe.xml` | `src/ms2/`<br>`commonfiles/`<br>`masterytable.cpp` | `LoadReceipes`<br>`0x14066a300` | 23 | 0 |
| [XML<br>masteryUGCHousing](XML-masteryUGCHousing) | `masteryUGCHousing.xml` | `src/ms2/`<br>`commonfiles/`<br>`masteryinteriortable.cpp` | `LoadMastery`<br>`0x140661df0` | 3 | 0 |
| [XML<br>monsterWebfinder_<br>Mob](XML-monsterWebfinder_Mob) | `monsterWebfinder_Mob.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gamedictionarymanager.cpp` | `LoadMob`<br>`0x1403b75f0` | 5 | 0 |
| [XML<br>monsterWebfinder_<br>Npc](XML-monsterWebfinder_Npc) | `monsterWebfinder_Npc.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`gamedictionarymanager.cpp` | `LoadNpc`<br>`0x1403b7400` | 5 | 0 |
| [XML<br>multicontrol](XML-multicontrol) | `multicontrol.xml` | `src/ms2/`<br>`commonfiles/`<br>`gloabalfactor.cpp` | `LoadMultiControl`<br>`0x1404c1400` | 2 | 0 |
| [XML<br>nametagSymbol](XML-nametagSymbol) | `nametagSymbol.xml` | `src/ms2/`<br>`commonfiles/`<br>`nametagsymboltable.cpp` | `Load`<br>`0x1406c54d0` | 12 | 0 |
| [XML nextExp](XML-nextExp) | `nextExp.xml` | `src/ms2/`<br>`commonfiles/`<br>`exptable.cpp` | `LoadNextExp`<br>`0x140352840` | 1 | 0 |
| [XML npcName](XML-npcName) | `npcName.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uinpcpreviewdialog.cpp` | `LoadNpcName`<br>`0x141a6ec20` | 1 | 0 |
| [XML<br>pcEffectDummy](XML-pcEffectDummy) | `pcEffectDummy.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`pceffectdummy.cpp` | `Load`<br>`0x1416841f0` | 1 | 0 |
| [XML<br>petCollectGroup](XML-petCollectGroup) | `petCollectGroup.xml` | `src/ms2/`<br>`commonfiles/`<br>`petgroupinfo.cpp` | `Load`<br>`0x140721190` | 2 | 0 |
| [XML<br>petEvolution](XML-petEvolution) | `petEvolution.xml` | `src/ms2/`<br>`commonfiles/`<br>`exptable.cpp` | `LoadPetEvolution`<br>`0x1403532d0` | 1 | 0 |
| [XML petExp](XML-petExp) | `petExp.xml` | `src/ms2/`<br>`commonfiles/`<br>`exptable.cpp` | `LoadPetExp`<br>`0x140352e90` | 7 | 0 |
| [XML<br>petProperty](XML-petProperty) | `petProperty.xml` | `src/ms2/`<br>`unnamed/`<br>`unit_140728140.cpp` | `LoadProperties`<br>`0x140728a70` | 23 | 0 |
| [XML<br>pitchSound](XML-pitchSound) | `pitchSound.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`soundproperty.cpp` | `Load`<br>`0x141791940` | 16 | 0 |
| [XML<br>pvpRankingDuelMode](XML-pvpRankingDuelMode) | `pvpRankingDuelMode.xml` | `src/ms2/`<br>`commonfiles/`<br>`rankugcmarketbuy.cpp` | `Load`<br>`0x140768c90` | 7 | 0 |
| [XML<br>questToFieldTable](XML-questToFieldTable) | `questToFieldTable.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`questtable.cpp` | `LoadQuestToField`<br>`0x1416e3910` | 2 | 0 |
| [XML reactor](XML-reactor) | `reactor.xml` | `src/ms2/`<br>`commonfiles/`<br>`reactordata.cpp` | `Load`<br>`0x14076b7f0` | 11 | 0 |
| [XML<br>reactorState](XML-reactorState) | `reactorState.xml` | `src/ms2/`<br>`commonfiles/`<br>`reactordata.cpp` | `Load`<br>`0x14076b7f0` | 11 | 0 |
| [XML<br>recommendContents](XML-recommendContents) | `recommendContents.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uilevelupguidedialog.cpp` | `FUN_140f85ba0`<br>`0x140f85ba0` | 9 | 0 |
| [XML<br>recommendItem<br>smartRecommendShop](XML-recommendItem-smartRecommendShop) | `recommendItem`<br>`smartRecommendShop.xml` | `src/ms2/`<br>`guess/`<br>`smartrecommendshoptable.cpp` | `FUN_140815ac0`<br>`0x140815ac0` | 10 | 0 |
| [XML<br>requireItem<br>smartRecommendShop](XML-requireItem-smartRecommendShop) | `requireItem`<br>`smartRecommendShop.xml` | `src/ms2/`<br>`guess/`<br>`smartrecommendshoptable.cpp` | `FUN_140815ac0`<br>`0x140815ac0` | 10 | 0 |
| [XML<br>serverList](XML-serverList) | `serverList.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`serverlisttable.cpp` | `Load`<br>`0x1417517e0` | 2 | 0 |
| [XML shop_<br>Maid](XML-shop_Maid) | `shop_Maid.xml` | `src/ms2/`<br>`commonfiles/`<br>`pricetable.cpp` | `Load`<br>`0x140738ba0` | 7 | 0 |
| [XML shop_<br>UGCAll](XML-shop_UGCAll) | `shop_UGCAll.xml` | `src/ms2/`<br>`commonfiles/`<br>`pricetable.cpp` | `Load`<br>`0x140738ba0` | 7 | 0 |
| [XML shop_<br>beautyCoupon](XML-shop_beautyCoupon) | `shop_beautyCoupon.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `LoadShopBeautyCoupon`<br>`0x1406e55b0` | 4 | 0 |
| [XML shop_<br>gacha](XML-shop_gacha) | `shop_gacha.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `FUN_1406df690`<br>`0x1406df690` | 65 | 0 |
| [XML shop_<br>gacha_info](XML-shop_gacha_info) | `shop_gacha_info.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `FUN_1406df690`<br>`0x1406df690` | 65 | 0 |
| [XML shop_<br>game](XML-shop_game) | `shop_game.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `FUN_1406df690`<br>`0x1406df690` | 65 | 0 |
| [XML shop_<br>game_info](XML-shop_game_info) | `shop_game_info.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `FUN_1406df690`<br>`0x1406df690` | 65 | 0 |
| [XML shop_<br>meratGroup](XML-shop_meratGroup) | `shop_meratGroup.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `LoadShopMeratGroup`<br>`0x1406df1f0` | 4 | 0 |
| [XML shop_<br>specialRandom](XML-shop_specialRandom) | `shop_specialRandom.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `FUN_1406df690`<br>`0x1406df690` | 65 | 0 |
| [XML shop_<br>specialRandom_<br>info](XML-shop_specialRandom_info) | `shop_specialRandom_info.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `FUN_1406df690`<br>`0x1406df690` | 65 | 0 |
| [XML shop_<br>specialRandom_<br>new](XML-shop_specialRandom_new) | `shop_specialRandom_new.xml` | `src/ms2/`<br>`commonfiles/`<br>`npcshopdata.cpp` | `FUN_1406df690`<br>`0x1406df690` | 65 | 0 |
| [XML<br>skillAutoDistribute](XML-skillAutoDistribute) | `skillAutoDistribute.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uiskillbooka`<br>`utodistribut`<br>`edialog.cpp` | `LoadAutoDistribute`<br>`0x140eccf50` | 11 | 0 |
| [XML skillSet](XML-skillSet) | `skillSet.xml` | `src/ms2/`<br>`commonfiles/`<br>`skillset.cpp` | `Load`<br>`0x140809930` | 9 | 0 |
| [XML<br>smartPush](XML-smartPush) | `smartPush.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`smartpushtable.cpp` | `Load`<br>`0x140810730` | 12 | 0 |
| [XML<br>smartRecommendShop](XML-smartRecommendShop) | `smartRecommendShop.xml` | `src/ms2/`<br>`guess/`<br>`smartrecommendshoptable.cpp` | `FUN_140815690`<br>`0x140815690` | 10 | 0 |
| [XML<br>specialAbilityStringTable](XML-specialAbilityStringTable) | `specialAbilityStringTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`specialability.cpp` | `LoadSpecialAbilityStringTable`<br>`0x14081ccd0` | 7 | 0 |
| [XML stance](XML-stance) | `stance.xml` | `src/ms2/`<br>`commonfiles/`<br>`stanceleveldata.cpp` | `Load`<br>`0x140829730` | 8 | 0 |
| [XML<br>statStringTable](XML-statStringTable) | `statStringTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`stat.cpp` | `LoadStatDefinitions`<br>`0x14082e7b0` | 7 | 0 |
| [XML<br>storybook](XML-storybook) | `storybook.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`storybooktable.cpp` | `Load`<br>`0x14180bd40` | 10 | 0 |
| [XML string](XML-string) | `string.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`stringtable.cpp` | `Load`<br>`0x141810f70` | 16 | 0 |
| [XML<br>stringAdditionalDescription](XML-stringAdditionalDescription) | `stringAdditionalDescription.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`stringtable.cpp` | `Load`<br>`0x141810f70` | 16 | 0 |
| [XML<br>stringGuide](XML-stringGuide) | `stringGuide.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uiguideeventarrow.cpp` | `FUN_14195b970`<br>`0x14195b970` | 4 | 0 |
| [XML<br>stringSkillDescription](XML-stringSkillDescription) | `stringSkillDescription.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`stringtable.cpp` | `Load`<br>`0x141810f70,`<br>`GetSkillDescription`<br>`0x141811e50` | 16 | 0 |
| [XML<br>stringSpecialAbilityName](XML-stringSpecialAbilityName) | `stringSpecialAbilityName.xml` | `src/ms2/`<br>`commonfiles/`<br>`specialability.cpp` | `LoadStringSpecialAbilityName`<br>`0x14081d060` | 2 | 0 |
| [XML<br>stringStatName](XML-stringStatName) | `stringStatName.xml` | `src/ms2/`<br>`commonfiles/`<br>`stat.cpp` | `LoadStatNames`<br>`0x14082e5b0` | 2 | 0 |
| [XML<br>systemMail](XML-systemMail) | `systemMail.xml` | `src/ms2/`<br>`commonfiles/`<br>`userconditioneventdata.cpp` | `Load`<br>`0x1408d2640` | 16 | 0 |
| [XML<br>systemMailContent](XML-systemMailContent) | `systemMailContent.xml` | `src/ms2/`<br>`commonfiles/`<br>`systemmailcontent.cpp` | `LoadSystemMailContent`<br>`0x140851750` | 4 | 0 |
| [XML<br>systemSound](XML-systemSound) | `systemSound.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`soundproperty.cpp` | `Load`<br>`0x141791940` | 16 | 0 |
| [XML<br>tailEffect](XML-tailEffect) | `tailEffect.xml` | `src/ms2/`<br>`commonfiles/`<br>`taileffectdatatable.cpp` | `Load`<br>`0x1408534b0` | 5 | 0 |
| [XML<br>testConstants](XML-testConstants) | `testConstants.xml` | `src/ms2/`<br>`unnamed/`<br>`unit_1402ab440_constantsblocks.cpp` | `LoadFiles`<br>`0x1402b2010` | 7 | 0 |
| [XML<br>timeEventData](XML-timeEventData) | `timeEventData.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`tableexporter.cpp` | `FUN_1418226b0`<br>`0x1418226b0` | 81 | 5 |
| [XML titleTag](XML-titleTag) | `titleTag.xml` | `src/ms2/`<br>`commonfiles/`<br>`titletable.cpp` | `Load`<br>`0x14087a4e0` | 4 | 0 |
| [XML<br>ugcBackground](XML-ugcBackground) | `ugcBackground.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`ugchomebgdata.cpp` | `LoadBg`<br>`0x140b684a0` | 10 | 0 |
| [XML<br>ugcCubeDefaultCategory](XML-ugcCubeDefaultCategory) | `ugcCubeDefaultCategory.xml` | `src/ms2/`<br>`commonfiles/`<br>`ugccubecategorytable.cpp` | `LoadInteriors`<br>`0x140886fc0` | 4 | 0 |
| [XML<br>ugcHousingCamera](XML-ugcHousingCamera) | `ugcHousingCamera.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`ugchomebgdata.cpp` | `LoadCamera`<br>`0x140b68b20` | 7 | 0 |
| [XML<br>ugcHousingExtendArea](XML-ugcHousingExtendArea) | `ugcHousingExtendArea.xml` | `src/ms2/`<br>`commonfiles/`<br>`masteryinteriortable.cpp` | `LoadArea`<br>`0x1406626f0` | 3 | 0 |
| [XML<br>ugcHousingExtendHeight](XML-ugcHousingExtendHeight) | `ugcHousingExtendHeight.xml` | `src/ms2/`<br>`commonfiles/`<br>`masteryinteriortable.cpp` | `LoadHeight`<br>`0x140662430` | 2 | 0 |
| [XML<br>ugcHousingLight](XML-ugcHousingLight) | `ugcHousingLight.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`ugchomebgdata.cpp` | `LoadLight`<br>`0x140b68810` | 6 | 0 |
| [XML<br>ugcHousingPointReward](XML-ugcHousingPointReward) | `ugcHousingPointReward.xml` | `src/ms2/`<br>`commonfiles/`<br>`masteryinteriortable.cpp` | `LoadRewards`<br>`0x140662ae0` | 4 | 0 |
| [XML<br>uiMaterialSound](XML-uiMaterialSound) | `uiMaterialSound.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdatatable.cpp` | `LoadUiMaterialSound`<br>`0x14055a230` | 2 | 0 |
| [XML<br>userConditionEvent](XML-userConditionEvent) | `userConditionEvent.xml` | `src/ms2/`<br>`commonfiles/`<br>`userconditioneventdata.cpp` | `Load`<br>`0x1408d2640` | 16 | 0 |
| [XML pattern<br>userStat_d__<br>stat](XML-pattern-userStat_d__stat) | `userStat%d.xml` | `src/ms2/`<br>`commonfiles/`<br>`stat.cpp` | `LoadUserStats`<br>`0x14082eb80` | 1 | 0 |
| [XML version](XML-version) | `version.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`uiservice.cpp` | `FUN_141ad93b0`<br>`0x141ad93b0` | 1 | 0 |
| [XML<br>vipBenefitEffectTable](XML-vipBenefitEffectTable) | `vipBenefitEffectTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`vipgoods.cpp` | `LoadBenefitEffects`<br>`0x1408f68b0` | 7 | 0 |
| [XML<br>vipBenefitItemTable](XML-vipBenefitItemTable) | `vipBenefitItemTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`vipgoods.cpp` | `LoadBenefitItems`<br>`0x1408f6460` | 9 | 0 |
| [XML<br>vipGoodsTable](XML-vipGoodsTable) | `vipGoodsTable.xml` | `src/ms2/`<br>`commonfiles/`<br>`vipgoods.cpp` | `LoadGoods`<br>`0x1408f5a00` | 21 | 0 |
| [XML<br>weddingExp](XML-weddingExp) | `weddingExp.xml` | `src/ms2/`<br>`guess/`<br>`weddingrewarditem.cpp` | `LoadExp`<br>`0x140908380` | 28 | 0 |
| [XML<br>weddingMaintenance](XML-weddingMaintenance) | `weddingMaintenance.xml` | `src/ms2/`<br>`guess/`<br>`weddingrewarditem.cpp` | `LoadMaintenance`<br>`0x140908660` | 24 | 0 |
| [XML<br>weddingPackage](XML-weddingPackage) | `weddingPackage.xml` | `src/ms2/`<br>`guess/`<br>`weddingrewarditem.cpp` | `LoadPackage`<br>`0x140907dc0` | 28 | 0 |
| [XML<br>weddingReward](XML-weddingReward) | `weddingReward.xml` | `src/ms2/`<br>`guess/`<br>`weddingrewarditem.cpp` | `LoadReward`<br>`0x1409080a0` | 28 | 0 |
| [XML<br>weddingSkill](XML-weddingSkill) | `weddingSkill.xml` | `src/ms2/`<br>`guess/`<br>`weddingrewarditem.cpp` | `LoadSkill`<br>`0x1409088e0` | 24 | 0 |
| [XML<br>worldMapFieldNameInfo](XML-worldMapFieldNameInfo) | `worldMapFieldNameInfo.xml` | `src/ms2/`<br>`guess/`<br>`worldmapmanager.cpp` | `LoadFieldNameInfo`<br>`0x141b96930` | 6 | 0 |
| [XML worldmap](XML-worldmap) | `worldmap.xml` | `src/ms2/`<br>`guess/`<br>`worldmapmanager.cpp` | `LoadWorldMapNames`<br>`0x141b96f10` | 2 | 0 |
| [XML pattern<br>_0_03d___<br>itemdatatable](XML-pattern-_0_03d___itemdatatable) | `{0:03d}.xml` | `src/ms2/`<br>`commonfiles/`<br>`itemdatatable.cpp` | `LoadItemDataFile`<br>`0x140558260` | 45 | 0 |
| [XML pattern<br>_0___<br>stringtable](XML-pattern-_0___stringtable) | `{0}.xml` | `src/ms2/`<br>`client/`<br>`ms2/`<br>`stringtable.cpp` | `Load`<br>`0x141810f70` | 16 | 0 |
