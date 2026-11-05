# Client gameplay (src/ms2/client/ms2) (U - U)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 503 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## Unk_ProdPremium

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/npcshopproductbase.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x1c8]` |  |
| +0x1c8 | `int` | `m_1c8` |  |
| +0x1cc | `int` | `m_1cc` |  |

## Unk_PropertyCacheEntry

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/hardwareinstancingservice.h:82` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_id` |  |
| - | `void*` | `m_pValue` |  |
| - | `unsigned` | `m_type` |  |

*Other unit-local views:* `src/ms2/client/ms2/alphaanimation.cpp:135`, `src/ms2/client/ms2/bosstargetcamera.cpp:72`, `src/ms2/client/ms2/fieldpropertycli.cpp:256`, `src/ms2/client/ms2/scenestategame.cpp:11825`, `src/ms2/placeholder/propertycache.h:22`

## Unk_PropertyCacheIter

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/alphaanimation.cpp:145` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/bosstargetcamera.cpp:83`

## Unk_PropertyCacheMap

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/alphaanimation.cpp:154` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pHead` | std::map: head node and size |
| - | `size_t` | `m_nSize` |  |

*Other unit-local views:* `src/ms2/client/ms2/bosstargetcamera.cpp:92`

## Unk_ProxyCollisionSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/proxyobject.cpp:131` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(NiPoint3 ptPos,`<br>`NiPoint3 ptDir, float fScale)` |

## Unk_ProxyMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/proxyobject.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `ATL::CRBMap<egf::EntityID, efd::`<br>`SmartPointer<CProxyObject> >` | `m_proxies` |  |
| +0x30 | `int` | `m_nEnabled` |  |

## Unk_ProxyTarget

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/proxygameobject.cpp:26` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| - | `void*` | `m_pad_10` |  |
| +0x18 | `void*` | `m_key` | (its address is passed on) |
| - | `void*` | `m_pad_20` |  |
| - | `void*` | `m_pad_28` |  |
| - | `void*` | `m_pad_30` |  |
| - | `void*` | `m_pad_38` |  |
| - | `void*` | `m_pad_40` |  |
| - | `void*` | `m_pad_48` |  |
| - | `void*` | `m_pad_50` |  |
| - | `void*` | `m_pad_58` |  |
| - | `void*` | `m_pad_60` |  |
| - | `void*` | `m_pad_68` |  |
| - | `void*` | `m_pad_70` |  |
| - | `void*` | `m_pad_78` |  |
| - | `void*` | `m_pad_80` |  |
| - | `void*` | `m_pad_88` |  |
| - | `void*` | `m_pad_90` |  |
| - | `void*` | `m_pad_98` |  |
| - | `void*` | `m_pad_a0` |  |
| - | `void*` | `m_pad_a8` |  |
| - | `void*` | `m_pad_b0` |  |
| - | `void*` | `m_pad_b8` |  |
| - | `void*` | `m_pad_c0` |  |
| - | `void*` | `m_pad_c8` |  |
| - | `void*` | `m_pad_d0` |  |
| - | `void*` | `m_pad_d8` |  |
| - | `void*` | `m_pad_e0` |  |
| - | `void*` | `m_pad_e8` |  |
| - | `void*` | `m_pad_f0` |  |
| - | `void*` | `m_pad_f8` |  |
| - | `void*` | `m_pad_100` |  |
| - | `void*` | `m_pad_108` |  |
| - | `void*` | `m_pad_110` |  |
| - | `void*` | `m_pad_118` |  |
| - | `void*` | `m_pad_120` |  |
| - | `void*` | `m_pad_128` |  |
| - | `void*` | `m_pad_130` |  |
| - | `void*` | `m_pad_138` |  |
| - | `void*` | `m_pad_140` |  |
| - | `void*` | `m_pad_148` |  |
| - | `void*` | `m_pad_150` |  |
| - | `void*` | `m_pad_158` |  |
| +0x160 | `int` | `m_160` | type; 8 = special |

## Unk_PrScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uipvpresultdialog.cpp:73` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PsConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipartysearchregisterdialog.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_0[0xe770]` |  |
| - | `std::vector<int>` | `m_e770` |  |

*Other unit-local views:* `src/ms2/client/ms2/uipetsystemdialog.cpp:51`

## Unk_PsdChatWindow

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipartysearchdialog.cpp:109` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_0[0x48]` |  |
| - | `UIMessengerBrowser*` | `m_48` |  |

## Unk_PsdConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipartysearchdialog.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_0[8]` |  |
| - | `Unk_PsdFlags` | `m_8` |  |

## Unk_PsdKeyBase

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipartysearchdialog.cpp:135` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_PsdKeyBase` | - | `virtual ~Unk_PsdKeyBase()` |

## Unk_PsdKeyEvent

**class** · size unknown · bases `Unk_PsdKeyBase`, `Unk_PsdKeyState` (source) · vftable unknown · source `src/ms2/client/ms2/uipartysearchdialog.cpp:146` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PsdKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uipartysearchdialog.cpp:131` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PsdKeyState

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipartysearchdialog.cpp:140` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual bool vfunc_1()` |

## Unk_PsKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uipartysearchregisterdialog.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PsPane

**class** · size unknown · bases `UIItemAutoUseOptionDialog` (source) · vftable unknown · source `src/ms2/client/ms2/petslot.cpp:69` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PsPlayer

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/petslot.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PsRegState

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uipartysearchregisterdialog.h:18` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_text` |  |
| +0x08 | `unsigned char` | `m_flag` | allow auto join |

## Unk_PsSkills

**class** · size unknown · bases `CSkillSystem` (source) · vftable unknown · source `src/ms2/client/ms2/petslot.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PtConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpteamresultdialog.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x4f70]` |  |
| +0x4f70 | `Unk_PtConst` | `m_rewardItem` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiitempettrainingdialog.cpp:57`

## Unk_PtConst

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpteamresultdialog.cpp:83` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_n` |  |

## Unk_PtMember

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpteamresultdialog.cpp:43` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_0` | character id |
| - | `CStringW` | `m_8` | name |
| - | `int` | `m_10` | steal |
| - | `int` | `m_14` | kill |
| - | `int` | `m_18` | death |
| - | `int` | `m_1c` | job |
| - | `bool` | `m_20` | offline |

## Unk_PtMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpteamresultdialog.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x68]` |  |
| - | `Unk_PvpEntryBlock` | `m_68` |  |

## Unk_PtScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uipvpteamresultdialog.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PurgeView

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/alphacomponent.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `PurgeRendererData` | - | `virtual void PurgeRendererData(`<br>`NiRenderer* pRenderer)` |

## Unk_PvpActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pvpmanager.cpp:20` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `AddRef` | - | `virtual void AddRef()` |
| 2 | own | `Release` | - | `virtual void Release()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |

## Unk_PvpActorPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pvpmanager.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_PvpActor*` | `p` |  |

## Unk_PvpAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiugcpvpcontroldialog.cpp:20` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PvpEntryBlock

**class** · size 0x60 (pin) · vftable unknown · source `src/ms2/client/ms2/pvpmanager.h:119` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_PvpEntryTable` | `m_a` |  |
| - | `Unk_PvpEntryTable` | `m_b` |  |

## Unk_PvpEntryItem

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/pvpmanager.h:70` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned __int64` | `m_nCharId` |  |
| +0x08 | `CStringW` | `m_strName` |  |
| +0x10 | `int` | `m_nKill` |  |
| +0x14 | `int` | `m_nWin` |  |
| +0x18 | `int` | `m_nLose` |  |
| +0x1c | `int` | `m_nJob` |  |
| +0x20 | `bool` | `m_bOnline` |  |

## Unk_PvpEntryTable

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/pvpmanager.h:100` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_0` |  |
| - | `int` | `m_4` |  |
| +0x08 | `std::vector<Unk_PvpEntryItem*>` | `m_items` |  |
| +0x20 | `std::map<unsigned __int64,`<br>`Unk_PvpEntryItem*>` | `m_targets` | by character id |

## Unk_PvPGuildRoundInfo

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/client/ms2/uipvpguildteamdialog.h:54` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nRound` | 0 = no round yet |
| +0x04 | `unsigned` | `m_nEndTime` | the tick the round ends at;<br>0 = no timer |
| +0x08 | `int` | `m_n8` |  |
| +0x0c | `int` | `m_nC` |  |
| +0x10 | `std::vector<__int64>` | `m_characters` | the fighting characters of<br>both guilds |
| +0x28 | `Unk_PvPGuildScore` | `m_scoreA` |  |
| +0x38 | `Unk_PvPGuildScore` | `m_scoreB` |  |

## Unk_PvPGuildScore

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uipvpguildteamdialog.h:38` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nGuildId` |  |
| +0x08 | `int` | `m_nScore` |  |

## Unk_PvPGuildTeamInfo

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/uipvpguildteamdialog.h:24` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nGuildIdA` |  |
| +0x08 | `__int64` | `m_nGuildIdB` |  |
| +0x10 | `CStringW` | `m_strNameA` |  |
| +0x18 | `CStringW` | `m_strNameB` |  |
| +0x20 | `CStringW` | `m_strMarkA` | the guild mark file (turned into a URL) |
| +0x28 | `CStringW` | `m_strMarkB` |  |

## Unk_PvpMgr

**class** · size unknown · bases `CPVPManager` (source) · vftable unknown · source `src/ms2/client/ms2/uiindividualpvpdialog.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_PvPObsInfo

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/client/ms2/uipvpobserverdialog.h:52` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_PvPObsInput` | `m_a` |  |
| +0x20 | `Unk_PvPObsInput` | `m_b` |  |
| +0x40 | `int` | `m_nCenter` | the center camera team |
| - | `int` | `m_44` |  |

## Unk_PvPObsInput

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/uipvpobserverdialog.h:41` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nCharId` |  |
| +0x08 | `__int64` | `m_nHp` |  |
| +0x10 | `__int64` | `m_nMaxHp` |  |
| +0x18 | `int` | `m_nWins` |  |
| +0x1c | `int` | `m_nRating` |  |

## Unk_PvPObsSide

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/uipvpobserverdialog.h:18` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nCharId` |  |
| +0x08 | `__int64` | `m_nHp` |  |
| +0x10 | `__int64` | `m_nMaxHp` |  |
| +0x18 | `int` | `m_nShownWins` | the win mark the movie shows |
| +0x1c | `int` | `m_nWins` |  |
| +0x20 | `int` | `m_nRating` | duel rating |
| +0x24 | `int` | `m_24` | (never written) |

## Unk_PvPRankEntry

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpresultdialog.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nCharId` |  |
| +0x08 | `CStringW` | `m_strName` |  |
| +0x10 | `int` | `m_nScore` |  |
| +0x14 | `int` | `m_nKill` |  |
| +0x18 | `int` | `m_nDeath` |  |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `__int64` | `m_nDamage` |  |
| +0x28 | `bool` | `m_bOnline` |  |

*Other unit-local views:* `src/ms2/client/ms2/uipvprankingdialog.cpp:47`

## Unk_PvPRankService

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvprankingdialog.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `Unk_PvPRankTable` | `m_table` |  |

*Other unit-local views:* `src/ms2/client/ms2/uipvpresultdialog.cpp:56`

## Unk_PvpTimer

**class** · size 0x48 (pin) · vftable unknown · source `src/ms2/client/ms2/pvpmanager.h:20` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `m_0` |  |
| - | `unsigned __int64` | `m_8` |  |
| +0x10 | `int` | `m_nId` |  |
| +0x14 | `float` | `m_fA` |  |
| +0x18 | `float` | `m_fB` |  |
| +0x1c | `float` | `m_fC` |  |
| - | `unsigned __int64` | `m_20` |  |
| - | `unsigned __int64` | `m_28` |  |
| - | `int` | `m_30` |  |
| +0x34 | `int` | `m_nE` |  |
| - | `void*` | `m_38` |  |
| - | `void*` | `m_40` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141017950_pvprankinglist.cpp:119`

## Unk_PvpTimerBlock

**class** · size 0x60 (pin) · vftable unknown · source `src/ms2/client/ms2/pvpmanager.h:87` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_PvpTimer` | `m_timer` |  |
| +0x48 | `std::vector<Unk_PvpTimerItem*>` | `m_items` |  |

## Unk_PxApp

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/proxyobject.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| +0x08 | `efd::SmartPointer<Unk_PxServiceMgr>` | `m_spServiceManager` |  |

## Unk_QdActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:130` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_QdActor` | - | `virtual ~Unk_QdActor()` |
| 1 | own | `Unk_Slot1` | - | `virtual void Unk_Slot1()` |
| 2 | own | `Unk_Slot2` | - | `virtual void Unk_Slot2()` |
| 3 | own | `Unk_Slot3` | - | `virtual void Unk_Slot3()` |
| 4 | own | `Unk_Slot4` | - | `virtual void Unk_Slot4()` |
| 5 | own | `Unk_Slot5` | - | `virtual void Unk_Slot5()` |
| 6 | own | `Unk_Slot6` | - | `virtual void Unk_Slot6()` |
| 7 | own | `Unk_Slot7` | - | `virtual void Unk_Slot7()` |
| 8 | own | `Unk_Slot8` | - | `virtual void Unk_Slot8()` |
| 9 | own | `Unk_Slot9` | - | `virtual void Unk_Slot9()` |
| 10 | own | `Unk_Slot10` | - | `virtual void Unk_Slot10()` |
| 11 | own | `Unk_Slot11` | - | `virtual void Unk_Slot11()` |
| 12 | own | `Unk_Slot12` | - | `virtual void Unk_Slot12()` |
| 13 | own | `Unk_Slot13` | - | `virtual void Unk_Slot13()` |
| 14 | own | `Unk_Slot14` | - | `virtual void Unk_Slot14()` |
| 15 | own | `Unk_Slot15` | - | `virtual void Unk_Slot15()` |
| 16 | own | `Unk_Slot16` | - | `virtual void Unk_Slot16()` |
| 17 | own | `Unk_Slot17` | - | `virtual void Unk_Slot17()` |
| 18 | own | `Unk_Slot18` | - | `virtual void Unk_Slot18()` |
| 19 | own | `Unk_Slot19` | - | `virtual void Unk_Slot19()` |
| 20 | own | `Unk_Slot20` | - | `virtual void Unk_Slot20()` |
| 21 | own | `Unk_Slot21` | - | `virtual void Unk_Slot21()` |
| 22 | own | `Unk_Slot22` | - | `virtual void Unk_Slot22()` |
| 23 | own | `Unk_Slot23` | - | `virtual void Unk_Slot23()` |
| 24 | own | `Unk_Slot24` | - | `virtual void Unk_Slot24()` |
| 25 | own | `Unk_Slot25` | - | `virtual void Unk_Slot25()` |
| 26 | own | `Unk_Slot26` | - | `virtual void Unk_Slot26()` |
| 27 | own | `Unk_Slot27` | - | `virtual void Unk_Slot27()` |
| 28 | own | `Unk_Slot28` | - | `virtual void Unk_Slot28()` |
| 29 | own | `Unk_Slot29` | - | `virtual void Unk_Slot29()` |
| 30 | own | `Unk_Slot30` | - | `virtual void Unk_Slot30()` |
| 31 | own | `Unk_Slot31` | - | `virtual void Unk_Slot31()` |
| 32 | own | `Unk_Slot32` | - | `virtual void Unk_Slot32()` |
| 33 | own | `Unk_Slot33` | - | `virtual void Unk_Slot33()` |
| 34 | own | `Unk_Slot34` | - | `virtual void Unk_Slot34()` |
| 35 | own | `Unk_Slot35` | - | `virtual void Unk_Slot35()` |
| 36 | own | `Unk_Slot36` | - | `virtual void Unk_Slot36()` |
| 37 | own | `Unk_Slot37` | - | `virtual void Unk_Slot37()` |
| 38 | own | `Unk_Slot38` | - | `virtual void Unk_Slot38()` |
| 39 | own | `Unk_Slot39` | - | `virtual void Unk_Slot39()` |
| 40 | own | `Unk_Slot40` | - | `virtual void Unk_Slot40()` |
| 41 | own | `Unk_Slot41` | - | `virtual void Unk_Slot41()` |
| 42 | own | `Unk_Slot42` | - | `virtual void Unk_Slot42()` |
| 43 | own | `Unk_Slot43` | - | `virtual void Unk_Slot43()` |
| 44 | own | `Unk_Slot44` | - | `virtual void Unk_Slot44()` |
| 45 | own | `Unk_Slot45` | - | `virtual void Unk_Slot45()` |
| 46 | own | `Unk_Slot46` | - | `virtual void Unk_Slot46()` |
| 47 | own | `Unk_Slot47` | - | `virtual void Unk_Slot47()` |
| 48 | own | `Unk_Slot48` | - | `virtual void Unk_Slot48()` |
| 49 | own | `Unk_Slot49` | - | `virtual void Unk_Slot49()` |
| 50 | own | `Unk_Slot50` | - | `virtual void Unk_Slot50()` |
| 51 | own | `Unk_Slot51` | - | `virtual void Unk_Slot51()` |
| 52 | own | `Unk_Slot52` | - | `virtual void Unk_Slot52()` |
| 53 | own | `Unk_Slot53` | - | `virtual void Unk_Slot53()` |
| 54 | own | `Unk_Slot54` | - | `virtual void Unk_Slot54()` |
| 55 | own | `Unk_Slot55` | - | `virtual void Unk_Slot55()` |
| 56 | own | `Unk_Slot56` | - | `virtual void Unk_Slot56()` |
| 57 | own | `Unk_Slot57` | - | `virtual void Unk_Slot57()` |
| 58 | own | `Unk_Slot58` | - | `virtual void Unk_Slot58()` |
| 59 | own | `Unk_Slot59` | - | `virtual void Unk_Slot59()` |
| 60 | own | `Unk_Slot60` | - | `virtual void Unk_Slot60()` |
| 61 | own | `Unk_Slot61` | - | `virtual void Unk_Slot61()` |
| 62 | own | `Unk_Slot62` | - | `virtual void Unk_Slot62()` |
| 63 | own | `Unk_Slot63` | - | `virtual void Unk_Slot63()` |
| 64 | own | `Unk_Slot64` | - | `virtual void Unk_Slot64()` |
| 65 | own | `Unk_Slot65` | - | `virtual void Unk_Slot65()` |
| 66 | own | `Unk_Slot66` | - | `virtual void Unk_Slot66()` |
| 67 | own | `Unk_Slot67` | - | `virtual void Unk_Slot67()` |
| 68 | own | `Unk_Slot68` | - | `virtual void Unk_Slot68()` |
| 69 | own | `Unk_Slot69` | - | `virtual void Unk_Slot69()` |
| 70 | own | `Unk_Slot70` | - | `virtual void Unk_Slot70()` |
| 71 | own | `Unk_Slot71` | - | `virtual void Unk_Slot71()` |
| 72 | own | `Unk_Slot72` | - | `virtual void Unk_Slot72()` |
| 73 | own | `Unk_Slot73` | - | `virtual void Unk_Slot73()` |
| 74 | own | `Unk_Slot74` | - | `virtual void Unk_Slot74()` |
| 75 | own | `Unk_Slot75` | - | `virtual void Unk_Slot75()` |
| 76 | own | `Unk_Slot76` | - | `virtual void Unk_Slot76()` |
| 77 | own | `Unk_Slot77` | - | `virtual void Unk_Slot77()` |
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |

## Unk_QdCtl

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:256` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_QdFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:276` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x20]` |  |
| - | `bool` | `m_20` |  |
| - | `bool` | `m_21` |  |
| - | `bool` | `m_22` |  |

## Unk_QdGuide

**class** · size unknown · bases `UIWorldMapDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:282` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QdInfo

**class** · size unknown · bases `Unk_QdCtl` (source) · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:268` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QdLevelSet

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:1630` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CRBMultiMap<int, MS2Ptr<CQuestData> >` | `m_pad` |  |

## Unk_QdMap

**class** · size unknown · bases `UIMinimapDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:283` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QdOptions

**class** · size unknown · bases `CGameOption` (source) · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:277` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QdPane

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:281` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QdWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uiquestdialog.cpp:213` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QgCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquesteventlistener.cpp:112` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x4078]` |  |
| - | `Unk_QgCfgInt` | `m_4078` | max tracked quests |
| - | `char` | `m_pad_4080[0x40d0 -`<br>`0x4080]` |  |
| +0x40d0 | `Unk_QgCfgInt` | `m_40d0` | max tracked quests<br>(second) |

## Unk_QgCfgInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquesteventlistener.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |

## Unk_QgNavi

**class** · size unknown · bases `CQuestNavigator` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:475` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiquestnavigation.cpp:59`

## Unk_QgQuestTable

**class** · size unknown · bases `QuestDataTable` (source) · vftable unknown · source `src/ms2/client/ms2/questmanager_2.cpp:202` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QhDialogAS

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquizhostdialog.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x30]` |  |
| - | `MS2Ptr<AScript>` | `m_30` |  |

## Unk_QmClientConfig

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/questmanager_2.cpp:266` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `CContentShutdown` | `m_shutdown` |  |

## Unk_QmEffectCfg

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/questmanager_2.cpp:311` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x5a0]` |  |
| +0x5a0 | `CString` | `m_portalEffect` |  |
| - | `char` | `m_pad_5a8[0x5b8 - 0x5a8]` |  |
| +0x5b8 | `CString` | `m_allianceIcons[8]` |  |

## Unk_QmFieldObject

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/questmanager_2.cpp:260` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x38]` |  |
| +0x38 | `float m_rotX, m_rotY,` | `m_rotZ` | euler angles in degrees |

## Unk_QmGroupReward

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/questmanager_2.cpp:181` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `int` | `m_kind` | 1 = item |
| - | `char` | `m_pad_1c[0x38 - 0x1c]` |  |
| +0x38 | `Unk_QmRewardGrade` | `m_reward` |  |
| +0x40 | `int` | `m_itemId` |  |

## Unk_QmNpcQuestEntry

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/questmanager_2.h:50` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_score` | FUN_1416d1100 flags |
| - | `unsigned` | `m_questId` |  |
| - | `int` | `m_state` |  |

## Unk_QmNpcQuestState

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/questmanager_2.h:34` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_icon` | quest kind of the best quest (FUN_14074bc90) |
| +0x04 | `int` | `m_state` | 0 completable, 1 in progress, 2 acceptable,<br>4 none |
| +0x08 | `unsigned` | `m_questId` |  |
| +0x10 | `CStringW` | `m_text` | tooltip list of the npc's quests |
| +0x18 | `int` | `m_npcId` |  |
| +0x1c | `int` | `m_wantText` | build m_text |

## Unk_QmRewardGrade

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/questmanager_2.cpp:180` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |

## Unk_QmTalkManager

**class** · size unknown · bases `UITalkManager` (source) · vftable unknown · source `src/ms2/client/ms2/questmanager_2.cpp:178` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QnPosView

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquestnavigation.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `v0` | - | `virtual void v0()` |
| 1 | own | `v1` | - | `virtual void v1()` |
| 2 | own | `v2` | - | `virtual void v2()` |
| 3 | own | `v3` | - | `virtual void v3()` |
| 4 | own | `v4` | - | `virtual void v4()` |
| 5 | own | `v5` | - | `virtual void v5()` |
| 6 | own | `v6` | - | `virtual void v6()` |
| 7 | own | `v7` | - | `virtual void v7()` |
| 8 | own | `v8` | - | `virtual void v8()` |
| 9 | own | `v9` | - | `virtual void v9()` |
| 10 | own | `v10` | - | `virtual void v10()` |
| 11 | own | `v11` | - | `virtual void v11()` |
| 12 | own | `v12` | - | `virtual void v12()` |
| 13 | own | `v13` | - | `virtual void v13()` |
| 14 | own | `v14` | - | `virtual void v14()` |
| 15 | own | `v15` | - | `virtual void v15()` |
| 16 | own | `v16` | - | `virtual void v16()` |
| 17 | own | `v17` | - | `virtual void v17()` |
| 18 | own | `vfunc_18` | - | `virtual Vector3 vfunc_18()` |

## Unk_QoCombo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquizoxcreatedialog.cpp:32` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_QueryMgr

**class** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/scenestatemulti.cpp:190` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QuestDebugAccess

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uiquestdebugdialog.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QuestDebugGlobal

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquestdebugdialog.cpp:65` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `Unk_QuestDebugState` | `state` |  |

## Unk_QuestDebugHandle

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquestdebugdialog.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_p` |  |

## Unk_QuestDebugMap

**class** · size unknown · bases `ATL::CAtlMap<CString, CString, ATL::CStringElementTraitsI<CString>>` (source) · vftable unknown · source `src/ms2/client/ms2/uiquestdebugdialog.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QuestDebugSort

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquestdebugdialog.cpp:79` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `standard` |  |

## Unk_QuestItemLink

**struct** · size 0xc (pin) · vftable unknown · source `src/ms2/client/ms2/questmanager_2.h:20` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_questId` |  |
| - | `int` | `m_state` | 4 = not offered |
| - | `int` | `m_kind` | 0 start item, 1 progress item |

## Unk_QuiLoader

**class** · size unknown · bases `CFileSystem` (source) · vftable unknown · source `src/ms2/client/ms2/questuidata.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_QuizDialogAS

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiquizoxwelcomedialog.cpp:29` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x30]` |  |
| - | `MS2Ptr<AScript>` | `m_30` |  |

## Unk_RainActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/raindroponcubeemitter.cpp:102` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `GetPosition` | - | `virtual Vector3 GetPosition()` |

## Unk_RainDrop

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/raindroponcubeemitter.h:24` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `double` | `m_dTime` |  |
| - | `Unk_CubePoint` | `m_kPos` |  |

## Unk_RainPaths

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/raindroponcubeemitter.cpp:133` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x100]` |  |
| - | `CString` | `m_strTexture` |  |

## Unk_Random

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/client/ms2/randomeffectparam.h:17` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_s1` |  |
| +0x04 | `unsigned` | `m_s2` |  |
| +0x08 | `unsigned` | `m_s3` |  |
| - | `unsigned` | `m_pad_0c` |  |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |

*Other unit-local views:* `src/ms2/client/ms2/magicdata.cpp:607`, `src/ms2/commonfiles/buffercryptmanager.cpp:31`, `src/ms2/commonfiles/itemdata.cpp:138`, `src/ms2/commonfiles/questdata.cpp:170`

## Unk_RankActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pvprankduelcomponent.cpp:126` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `AddRef` | - | `virtual void AddRef()` |
| 2 | own | `Release` | - | `virtual void Release()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `SetPosition` | - | `virtual void SetPosition(`<br>`Unk_RankVec3 pos)` |

## Unk_RankArr

**class** · size unknown · bases `ASArray` (source) · vftable unknown · source `src/ms2/client/ms2/uigamerankingdialog.cpp:135` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RankAS

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uigamerankingdialog.cpp:143` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RankBoxPtr

**class** · size 0x18 (comment) · vftable unknown · source `src/ms2/client/ms2/uigamerankingdialog.h:142` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_RankClientFlags

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/pvprankduelcomponent.cpp:100` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_0` |  |
| - | `unsigned char` | `m_observer` |  |

*Other unit-local views:* `src/ms2/client/ms2/uirankpvpdialog.cpp:59`

## Unk_RankComPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pvprankduelcomponent.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `T*` | `p` |  |

## Unk_RankCtl

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uigamerankingdialog.cpp:122` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool b)` |

## Unk_RankEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/pvprankduelcomponent.cpp:109` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x28]` |  |
| - | `int` | `m_rating` |  |

## Unk_RankFlags

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamerankingdialog.cpp:154` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p0` |  |
| - | `CContentShutdown` | `flags` |  |

## Unk_RankInput

**class** · size unknown · bases `ASTextInput` (source) · vftable unknown · source `src/ms2/client/ms2/uigroupmessenger.cpp:130` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RankInputState

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uigamerankingdialog.cpp:152` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RankKeyTraits

**struct** · size unknown · bases `ATL::CElementTraits<int>` (source) · vftable unknown · source `src/ms2/client/ms2/uigamerankingdialog.h:212` · status partial

flags: placeholder-name, size-unknown

## Unk_RankNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamerankingdialog.h:65` · status stub

flags: placeholder-name, size-unknown

*Other unit-local views:* `src/ms2/placeholder/gamerankingcli.h:90`

## Unk_RankPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uigamerankingdialog.h:76` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## Unk_RankVec3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/pvprankduelcomponent.cpp:116` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_RayCastInfo

**struct** · size 0x68 (pin) · vftable unknown · source `src/ms2/client/ms2/physxhelper.h:27` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Vector3` | `m_origin` |  |
| +0x0c | `Vector3` | `m_dir` |  |
| +0x18 | `float` | `m_maxDist` |  |
| +0x1c | `int` | `m_groups` | collision groups (0x389 by default) |
| +0x20 | `void*` | `m_20` | first ignored entity |
| +0x28 | `void*` | `m_28` | second ignored entity |
| +0x30 | `void*` | `m_hitEntity` | entity owning the hit actor |
| +0x38 | `void*` | `m_hitActor` | hit NxActor |
| +0x40 | `void*` | `m_hitShape` | hit NxShape |
| +0x48 | `float` | `m_hitDist` | distance in game units |
| +0x4c | `Vector3` | `m_hitPoint` |  |
| +0x58 | `Vector3` | `m_hitNormal` |  |

*Other unit-local views:* `src/ms2/client/ms2/effectservice.cpp:858`, `src/ms2/client/ms2/fishingmanager.cpp:894`, `src/ms2/client/ms2/pc.cpp:405`, `src/ms2/client/ms2/state.cpp:247`, `src/ms2/client/ms2/statecoupleemotion.cpp:133`, `src/ms2/client/ms2/stateladder.cpp:41`, `src/ms2/client/ms2/statemicrogame.cpp:149`

## Unk_RcKeys

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uirandomcoupon.cpp:57` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ReactorInfo

**struct** · size 0x30 (comment) · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:184` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nReactTimeMSec` | +0 |
| - | `char` | `m_pad_04[0x24]` |  |
| +0x28 | `CStringW` | `m_strAction` |  |

## Unk_ReactSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statereact.cpp:76` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_SR_SLOTS` | - | `#define MS2_SR_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_SR_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(efd::`<br>`Point3 kPos)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 65 | own | `MS2_SR_SLOTS` | - | `MS2_SR_SLOTS(25, 26, 27, 28,`<br>`29) MS2_SR_SLOTS(30, 31, 32,`<br>`33, 34) MS2_SR_SLOTS(35, 36,`<br>`37, 38, 39) MS2_SR_SLOTS(40,`<br>`41, 42, 43, 44) MS2_SR_SLOTS(`<br>`45, 46, 47, 48, 49)`<br>`MS2_SR_SLOTS(50` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `virtual bool vfunc_68(efd::`<br>`Point3 kMove, double fTime, int`<br>`b, unsigned c, int d)` |

## Unk_Rec24

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/fieldpropertycli.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `b[24]` |  |

## Unk_RecodeSurfaceInfo

**struct** · size 0x444 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2rendercontext.h:27` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nWidth` | back buffer width |
| +0x04 | `int` | `m_nHeight` | back buffer height |
| +0x08 | `int` | `m_nFrameSize` | width * height * 4 |
| +0x0c | `int` | `m_nOutWidth` | 0x500 |
| +0x10 | `int` | `m_nOutHeight` | 0x2d0 |
| +0x14 | `int` | `m_bFrameReady[2]` | per-frame "filled" flags |
| +0x1c | `char` | `m_szFrameName[0x20]` | name of the pixel mapping |
| +0x3c | `int` | `m_bActive` |  |
| +0x40 | `char` | `m_szText[0x400]` |  |
| +0x440 | `char` | `m_bTextValid` |  |

## Unk_Rect4

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/afterimageitem.h:30` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float l, r, t,` | `b` |  |

*Other unit-local views:* `src/ms2/client/ms2/fielddatacli.h:14`

## Unk_Ref

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:239` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pObj` |  |
| - | `void*` | `m_pCtrl` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiugccubepalettedialog.cpp:129`

## Unk_RefArrayA

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:250` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_Ref*` | `m_pData` |  |
| - | `size_t` | `m_nSize` |  |
| - | `size_t` | `m_nMaxSize` |  |
| - | `size_t` | `m_nGrowBy` |  |

## Unk_RefArrayB

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:260` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_Ref*` | `m_pData` |  |
| - | `size_t` | `m_nSize` |  |
| - | `size_t` | `m_nMaxSize` |  |
| - | `size_t` | `m_nGrowBy` |  |

## Unk_RendererDrawStats

**struct** · size unknown · bases `NiDX9Renderer` (source) · vftable unknown · source `src/ms2/client/ms2/ms2fragmentshader.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_RendererMatrices

**struct** · size unknown · bases `NiDX9Renderer` (source) · vftable unknown · source `src/ms2/client/ms2/mirrored3drenderview.cpp:18` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_ReObj

**class** · size unknown · bases `ASObj` (source) · vftable unknown · source `src/ms2/client/ms2/uirealestatedialog.cpp:117` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ReportBlindManager

**class** · size unknown · bases `BlindManager` (source) · vftable unknown · source `src/ms2/client/ms2/uireportdialog.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ReportDelegateImpl

**class** · size unknown · bases `Unk_ReportDelegateImplBase` (source) · vftable unknown · source `src/ms2/client/ms2/uitencentuserreportdialog.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `F` | `m_f` |  |

## Unk_ReportDelegateImplBase

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitencentuserreportdialog.cpp:81` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_ReportDelegateImplBase` | - | `virtual`<br>`~Unk_ReportDelegateImplBase(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual`<br>`Unk_ReportDelegateImplBase*`<br>`vfunc_1() const = 0` |
| 2 | own | `vfunc_2` | - | `virtual R vfunc_2(A1`<br>`a1, A2 a2) = 0` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3(`<br>`const`<br>`Unk_ReportDelegateImplBase*`<br>`p) const = 0` |

## Unk_ReportDialogAccess

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uitencentuserreportdialog.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ReportId

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2clientplatformbase.h:16` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nType` |  |
| - | `__int64` | `m_nValue` |  |

## Unk_ReportOwner

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitencentuserreportdialog.h:11` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unused` |  |
| - | `T*` | `m_p` |  |

## Unk_ReportScript

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/uitencentuserreportdialog.cpp:43` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_id` |  |

## Unk_ReportTarget

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/uitencentuserreportdialog.cpp:136` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `low` |  |
| - | `__int64` | `high` |  |

*Other unit-local views:* `src/ms2/client/ms2/uireportdialog.cpp:47`

## Unk_ReservationDialogView

**struct** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiweddinghallreservationpagechange.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nSelectedHallId` |  |

## Unk_ReservationDialogView2

**struct** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiweddinghallreservationpageselect.cpp:77` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x178 | `int` | `m_nSelectedHallId` |  |
| +0x17c | `int` | `m_nSelectedPackage` |  |

## Unk_ResourceMgr

**class** · size unknown · bases `CNifLoadingService` (source) · vftable unknown · source `src/ms2/client/ms2/ribboneffectparam.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/swoosheffectparam.cpp:158`

## Unk_RevConsts

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uirevivaldialog.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x51d8]` |  |
| - | `Unk_RevUIntVal` | `m_51d8` |  |
| - | `char` | `m_pad_51d9[0x8cc0 -`<br>`0x51d9]` |  |
| - | `Unk_RevFloatVal` | `m_8cc0` |  |
| - | `char` | `m_pad_8cc1[0x90f8 -`<br>`0x8cc1]` |  |
| +0x90f8 | `float` | `m_90f8` |  |
| - | `char` | `m_pad_90fc[0xa278 -`<br>`0x90fc]` |  |
| +0xa278 | `unsigned char` | `m_a278` |  |
| - | `char` | `m_pad_a279[0xcfe0 -`<br>`0xa279]` |  |
| +0xcfe0 | `Unk_RevIntVal` | `m_cfe0` | the auto-decline<br>countdown |

## Unk_RevEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uirevivaldialog.cpp:108` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(const CString&`<br>`strLabel)` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |

## Unk_RewardActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.cpp:96` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(int)` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual efd::Point3 vfunc_18()` |

## Unk_RewardAvatar

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.cpp:142` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`IUIAvatarEventListener*)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(int)` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual Unk_RewardActor* vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual int vfunc_27(const char*, const`<br>`Scaleform::GFx::Value*, unsigned int)` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28(void*, TPtr<`<br>`Unk_UISwfEntity_25>, void*, void*)` |

## Unk_RewardBits

**class** · size 0x4 (pin) · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.h:32` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_d[4]` |  |

*Nested types:* `Ref`

## Unk_RewardCamera

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.cpp:119` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(int)` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(const`<br>`Unk_PetBoxCameraData&)` |

## Unk_RewardClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.cpp:62` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uidungeonroomdialog.cpp:250`

## Unk_RewardMissionPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.cpp:68` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `Unk_RewardMission*` | `m_p` |  |

## Unk_RewardOtherDialog

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uipvpguildteamdialog.cpp:97`

## Unk_RewardPActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.cpp:258` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual CStringW vfunc_77()` |

## Unk_RewardStream

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.cpp:52` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual bool vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual unsigned char vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual short vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3()` |

## Unk_RewardThing

**class** · size unknown · bases `PCGemEquip` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonrewarddialog.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RibbonTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ribboneffectparam.h:38` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| +0x10 | `void*` | `m_hNode` | handle of the owner's<br>scene node |
| - | `char` | `m_pad_18[0x10]` |  |
| +0x28 | `ATL::CAtlArray<`<br>`Vector3>*` | `m_pPoints` | the points the ribbon<br>follows |

## Unk_RideeCamera

**class** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/ridee.cpp:226` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RideeClock

**class** · size unknown · bases `CMainSystem` (source) · vftable unknown · source `src/ms2/client/ms2/ridee.cpp:220` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RideeFieldObj

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/pcbase.cpp:453` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/worldservice_1.cpp:175`, `src/ms2/client/ms2/worldservice_3.cpp:416`, `src/ms2/client/ms2/worldservice_4.cpp:216`

## Unk_RideePC

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/ridee.cpp:266` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RideePhysX

**class** · size unknown · bases `CPhysXHelper` (source) · vftable unknown · source `src/ms2/client/ms2/ridee.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RideeWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/ridee.cpp:181` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RimLight

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uirimlightdialog.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `float` | `s_fPitch` |  |
| static | `float` | `s_fYaw` |  |
| static | `Unk_Color3` | `s_sssColor` |  |
| static | `float` | `s_fSSSPower` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_14107ac30_tcreatecharinfo.cpp:76`

## Unk_RiObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/rideeinterpolator.cpp:20` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `v0` | - | `virtual void v0()` |
| 1 | own | `v1` | - | `virtual void v1()` |
| 2 | own | `v2` | - | `virtual void v2()` |
| 3 | own | `v3` | - | `virtual void v3()` |
| 4 | own | `v4` | - | `virtual void v4()` |
| 5 | own | `vfunc_5` | - | `virtual bool vfunc_5(int nId, __int64*`<br>`pOut)` |

## Unk_RlRegion

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiregionlistdialog.h:15` · status partial

flags: placeholder-name, assumed-names, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_id` | the region key kept in the settings |
| +0x08 | `CStringW` | `m_label` |  |
| +0x10 | `CString` | `m_host` | the login host name |
| +0x18 | `CString` | `m_image` | icon file name |
| +0x20 | `int` | `m_status` |  |

## Unk_RlScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiregionlistdialog.cpp:115` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RlServer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiregionlistdialog.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57(ATL::CAtlArray<`<br>`Unk_RlPtr>* pOut)` |

## Unk_RmMutex

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/recodemgr.cpp:27` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `DWORD` | `m_dwError` |  |
| +0x08 | `HANDLE` | `m_hMutex` |  |

## Unk_RmRenderLink

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/recodemgr.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x38]` |  |
| - | `ecr::RenderContext*` | `m_pContext` |  |

## Unk_RmRenderService

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/recodemgr.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x48]` |  |
| - | `Unk_RmRenderLink*` | `m_pLink` |  |

## Unk_RmScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiitemremakescrolldialog.cpp:152` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RNAchieve

**class** · size unknown · bases `CAchieve` (source) · vftable unknown · source `src/ms2/client/ms2/uirewardnotify.cpp:142` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RNConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uirewardnotify.cpp:91` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x158]` |  |
| +0x158 | `CString` | `m_158` |  |
| - | `char` | `m_pad_160[0x10]` |  |
| +0x190 | `CString m_170, m_178, m_180, m_188,` | `m_190` |  |
| - | `char` | `m_pad_198[8]` |  |
| +0x1c0 | `CString m_1a0, m_1a8, m_1b0, m_1b8,` | `m_1c0` |  |
| - | `char` | `m_pad_1c8[8]` |  |
| +0x1d0 | `CString` | `m_1d0` |  |

## Unk_RNNotice

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uirewardnotify.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `void*` | `m_8` |  |
| - | `void*` | `m_10` |  |
| +0x18 | `int` | `m_kind` |  |
| - | `int` | `m_1c` |  |
| - | `void*` | `m_20` |  |
| +0x28 | `__int64` | `m_count` |  |

## Unk_RoomPacket

**class** · size 0x10 (pin) · bases `Unk_RoomPacketPrefix`, `Unk_OSInput` (source) · vftable unknown · source `src/ms2/client/ms2/roomtimermanager.h:9` · status full

flags: placeholder-name, no-fields

## Unk_RoomPacketPrefix

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/roomtimermanager.h:7` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |

## Unk_RoomPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/roomtimermanager.h:12` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `T*` | `m_p` |  |

## Unk_RouletteSpin

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/uirewardnotify.h:94` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_slot` |  |
| - | `int` | `m_itemId` |  |
| - | `unsigned` | `m_rarity` |  |
| - | `int` | `m_count` |  |

## Unk_RpgActor

**class** · size unknown · bases `Unk_CameraTargetEntity` (source) · vftable unknown · source `src/ms2/client/ms2/fpscameramode.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(int bVisible)` |

*Other unit-local views:* `src/ms2/client/ms2/consolecameramode.cpp:50`, `src/ms2/client/ms2/rpgcameramode.cpp:67`, `src/ms2/client/ms2/toolsmoothcameramode.cpp:54`, `src/ms2/client/ms2/tpscameramode.cpp:33`

## Unk_RpItemData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemrepackingscrolldialog.cpp:90` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x2b0]` |  |
| - | `ItemFunctionArgs` | `m_args` |  |

## Unk_RpsAvatar

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uirpseventdialog.cpp:66` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(int, int, int,`<br>`int)` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual void vfunc_78()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79()` |
| 80 | own | `vfunc_80` | - | `virtual void vfunc_80()` |
| 81 | own | `vfunc_81` | - | `virtual void vfunc_81()` |
| 82 | own | `vfunc_82` | - | `virtual void vfunc_82()` |
| 83 | own | `vfunc_83` | - | `virtual void vfunc_83()` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84()` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85()` |
| 86 | own | `vfunc_86` | - | `virtual void vfunc_86()` |
| 87 | own | `vfunc_87` | - | `virtual MS2Ptr<Unk_PCBaseComp_ac8>`<br>`vfunc_87()` |

## Unk_RpsMode

**class** · size unknown · bases `Unk_ActionKeyManager` (source) · vftable unknown · source `src/ms2/client/ms2/uirpseventdialog.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RrMatrix3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/rootrotateinterpolator.h:9` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m[9]` |  |

## Unk_RrPoint3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/rootrotateinterpolator.h:8` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_RrQuat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/rootrotateinterpolator.cpp:16` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `v[4]` |  |

## Unk_RrTransform

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/rootrotateinterpolator.cpp:17` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_rotate[0x24]` |  |
| - | `Unk_RrPoint3` | `m_translate` |  |
| - | `float` | `m_fScale` |  |

## Unk_RsApp

**class** · size unknown · bases `Unk_GsApp` (source) · vftable unknown · source `src/ms2/client/ms2/ms2renderservice.cpp:175` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xd0]` |  |
| +0xd0 | `bool` | `m_bHidden` |  |

*Other unit-local views:* `src/ms2/client/ms2/ms2inputservice.cpp:65`

## Unk_RsCollector

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2renderservice.cpp:240` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `Collect` | - | `virtual void Collect(NiAVObject* pRoot,`<br>`NiTPointerList<NiAVObject*>* pOut,`<br>`bool bRecurse)` |

## Unk_RsFadeObject

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2renderservice.cpp:260` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `SetFadeValue` | - | `virtual void SetFadeValue(float`<br>`fValue)` |

## Unk_RsRenderer

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2renderservice.cpp:214` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xe20]` |  |
| +0xe20 | `efd::CriticalSection` | `m_kLock` |  |

## Unk_RsRendererSize

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2renderservice.cpp:227` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x1074]` |  |
| +0x1074 | `unsigned int` | `m_uiWidth` |  |
| +0x1078 | `unsigned int` | `m_uiHeight` |  |

## Unk_RsSceneRoot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2renderservice.cpp:246` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x218]` |  |
| +0x218 | `Unk_RsCollector*` | `m_pCollector` |  |

## Unk_RsScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uirevivaldialog.cpp:97` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/unnamed/unit_14129ba60_recallscrollnotifydialog.cpp:37`

## Unk_RsUI

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2renderservice.cpp:198` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `ShowCloseNotice` | - | `virtual void ShowCloseNotice(`<br>`int nStringId, const char*`<br>`pszArg)` |

## Unk_RsVideoOptions

**class** · size unknown · bases `Unk_AeGraphicOption` (source) · vftable unknown · source `src/ms2/client/ms2/ms2renderservice.cpp:160` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_RtClickList

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/renderedtexturerenderclick.cpp:59` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_RtClickNode*` | `head` |  |
| - | `Unk_RtClickNode*` | `tail` |  |
| - | `int` | `count` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual Unk_RtClickNode* vfunc_1()` |

## Unk_RtClickNode

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/renderedtexturerenderclick.cpp:58` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_RtClickNode*` | `next` |  |
| - | `Unk_RtClickNode*` | `prev` |  |

## Unk_RtePlayer

**struct** · size unknown · bases `IRteWorldObject` (source) · vftable unknown · source `src/ms2/client/ms2/randomtargeteffect.h:37` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_08[0x12c8 - 8]` |  |
| +0x12c8 | `MS2Ptr<CRandomTargetEffect>` | `m_spEffect` |  |

## Unk_RteTPtrTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/randomtargeteffect.cpp:424` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `Release` | - | `virtual void Release()` |

## Unk_RtEventTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/renderedtexturerenderclick.cpp:52` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(char c)` |

## Unk_RuMentoring

**class** · size unknown · bases `CGameEventValueMentoring` (source) · vftable unknown · source `src/ms2/client/ms2/uimentoringmenteeregisterpage.cpp:51` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uimentoringmentorpage.cpp:290`, `src/ms2/client/ms2/uimentoringrewardpage.cpp:42`, `src/ms2/commonfiles/gameeventreturnuser.cpp:21`

## Unk_RwConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/reservedwordtable.cpp:98` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x50d0]` |  |
| - | `int` | `m_nValue` |  |

## Unk_RwLevelView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/reservedwordtable.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Unk_Slot0` | - | `virtual void Unk_Slot0()` |
| 1 | own | `Unk_Slot1` | - | `virtual void Unk_Slot1()` |
| 2 | own | `Unk_Slot2` | - | `virtual void Unk_Slot2()` |
| 3 | own | `Unk_Slot3` | - | `virtual void Unk_Slot3()` |
| 4 | own | `Unk_Slot4` | - | `virtual void Unk_Slot4()` |
| 5 | own | `Unk_Slot5` | - | `virtual void Unk_Slot5()` |
| 6 | own | `Unk_Slot6` | - | `virtual void Unk_Slot6()` |
| 7 | own | `Unk_Slot7` | - | `virtual void Unk_Slot7()` |
| 8 | own | `Unk_Slot8` | - | `virtual void Unk_Slot8()` |
| 9 | own | `Unk_Slot9` | - | `virtual void Unk_Slot9()` |
| 10 | own | `Unk_Slot10` | - | `virtual void Unk_Slot10()` |
| 11 | own | `Unk_Slot11` | - | `virtual void Unk_Slot11()` |
| 12 | own | `Unk_Slot12` | - | `virtual void Unk_Slot12()` |
| 13 | own | `Unk_Slot13` | - | `virtual void Unk_Slot13()` |
| 14 | own | `Unk_Slot14` | - | `virtual void Unk_Slot14()` |
| 15 | own | `Unk_Slot15` | - | `virtual void Unk_Slot15()` |
| 16 | own | `Unk_Slot16` | - | `virtual void Unk_Slot16()` |
| 17 | own | `Unk_Slot17` | - | `virtual void Unk_Slot17()` |
| 18 | own | `Unk_Slot18` | - | `virtual void Unk_Slot18()` |
| 19 | own | `Unk_Slot19` | - | `virtual void Unk_Slot19()` |
| 20 | own | `Unk_Slot20` | - | `virtual void Unk_Slot20()` |
| 21 | own | `Unk_Slot21` | - | `virtual void Unk_Slot21()` |
| 22 | own | `Unk_Slot22` | - | `virtual void Unk_Slot22()` |
| 23 | own | `Unk_Slot23` | - | `virtual void Unk_Slot23()` |
| 24 | own | `Unk_Slot24` | - | `virtual void Unk_Slot24()` |
| 25 | own | `Unk_Slot25` | - | `virtual void Unk_Slot25()` |
| 26 | own | `Unk_Slot26` | - | `virtual void Unk_Slot26()` |
| 27 | own | `Unk_Slot27` | - | `virtual void Unk_Slot27()` |
| 28 | own | `Unk_Slot28` | - | `virtual void Unk_Slot28()` |
| 29 | own | `Unk_Slot29` | - | `virtual void Unk_Slot29()` |
| 30 | own | `Unk_Slot30` | - | `virtual void Unk_Slot30()` |
| 31 | own | `Unk_Slot31` | - | `virtual void Unk_Slot31()` |
| 32 | own | `Unk_Slot32` | - | `virtual void Unk_Slot32()` |
| 33 | own | `Unk_Slot33` | - | `virtual void Unk_Slot33()` |
| 34 | own | `Unk_Slot34` | - | `virtual void Unk_Slot34()` |
| 35 | own | `Unk_Slot35` | - | `virtual void Unk_Slot35()` |
| 36 | own | `Unk_Slot36` | - | `virtual void Unk_Slot36()` |
| 37 | own | `Unk_Slot37` | - | `virtual void Unk_Slot37()` |
| 38 | own | `Unk_Slot38` | - | `virtual void Unk_Slot38()` |
| 39 | own | `Unk_Slot39` | - | `virtual void Unk_Slot39()` |
| 40 | own | `Unk_Slot40` | - | `virtual void Unk_Slot40()` |
| 41 | own | `Unk_Slot41` | - | `virtual void Unk_Slot41()` |
| 42 | own | `Unk_Slot42` | - | `virtual void Unk_Slot42()` |
| 43 | own | `Unk_Slot43` | - | `virtual void Unk_Slot43()` |
| 44 | own | `Unk_Slot44` | - | `virtual void Unk_Slot44()` |
| 45 | own | `Unk_Slot45` | - | `virtual void Unk_Slot45()` |
| 46 | own | `Unk_Slot46` | - | `virtual void Unk_Slot46()` |
| 47 | own | `Unk_Slot47` | - | `virtual void Unk_Slot47()` |
| 48 | own | `Unk_Slot48` | - | `virtual void Unk_Slot48()` |
| 49 | own | `Unk_Slot49` | - | `virtual void Unk_Slot49()` |
| 50 | own | `Unk_Slot50` | - | `virtual void Unk_Slot50()` |
| 51 | own | `Unk_Slot51` | - | `virtual void Unk_Slot51()` |
| 52 | own | `Unk_Slot52` | - | `virtual void Unk_Slot52()` |
| 53 | own | `Unk_Slot53` | - | `virtual void Unk_Slot53()` |
| 54 | own | `Unk_Slot54` | - | `virtual void Unk_Slot54()` |
| 55 | own | `Unk_Slot55` | - | `virtual void Unk_Slot55()` |
| 56 | own | `Unk_Slot56` | - | `virtual void Unk_Slot56()` |
| 57 | own | `Unk_Slot57` | - | `virtual void Unk_Slot57()` |
| 58 | own | `Unk_Slot58` | - | `virtual void Unk_Slot58()` |
| 59 | own | `Unk_Slot59` | - | `virtual void Unk_Slot59()` |
| 60 | own | `Unk_Slot60` | - | `virtual void Unk_Slot60()` |
| 61 | own | `Unk_Slot61` | - | `virtual void Unk_Slot61()` |
| 62 | own | `Unk_Slot62` | - | `virtual void Unk_Slot62()` |
| 63 | own | `Unk_Slot63` | - | `virtual void Unk_Slot63()` |
| 64 | own | `Unk_Slot64` | - | `virtual void Unk_Slot64()` |
| 65 | own | `Unk_Slot65` | - | `virtual void Unk_Slot65()` |
| 66 | own | `Unk_Slot66` | - | `virtual void Unk_Slot66()` |
| 67 | own | `Unk_Slot67` | - | `virtual void Unk_Slot67()` |
| 68 | own | `Unk_Slot68` | - | `virtual void Unk_Slot68()` |
| 69 | own | `Unk_Slot69` | - | `virtual void Unk_Slot69()` |
| 70 | own | `Unk_Slot70` | - | `virtual void Unk_Slot70()` |
| 71 | own | `Unk_Slot71` | - | `virtual void Unk_Slot71()` |
| 72 | own | `Unk_Slot72` | - | `virtual void Unk_Slot72()` |
| 73 | own | `Unk_Slot73` | - | `virtual void Unk_Slot73()` |
| 74 | own | `Unk_Slot74` | - | `virtual void Unk_Slot74()` |
| 75 | own | `Unk_Slot75` | - | `virtual void Unk_Slot75()` |
| 76 | own | `Unk_Slot76` | - | `virtual void Unk_Slot76()` |
| 77 | own | `Unk_Slot77` | - | `virtual void Unk_Slot77()` |
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |

## Unk_RxAnimAccess

**struct** · size unknown · bases `egmAnimation::AnimationService` (source) · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:831` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_RxAnimRec

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:823` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `void*` | `m_spActorManager` |  |
| - | `void*` | `m_spAssetData` |  |

## Unk_RxCellInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:139` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x44]` |  |
| +0x44 | `int` | `m_nState` |  |
| - | `char` | `m_pad_48[8]` |  |
| +0x50 | `int` | `m_nCount` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiitembillboarddialog.cpp:152`

## Unk_RxFxRequest

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:74` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_strName` |  |
| - | `int` | `m_nOwnerId` |  |
| - | `int` | `m_pad_0c` |  |
| - | `void*` | `m_pSlot10` |  |
| - | `NiTransform*` | `m_pXform` |  |

## Unk_RxMapInfo

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:150` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0xc4 - 0x18]` |  |
| +0xc4 | `int` | `m_nKind` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiitembillboarddialog.cpp:164`

## Unk_RxNpc

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:176` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiitembillboarddialog.cpp:176`

## Unk_RxNpcData

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/reactor.cpp:175` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SchedTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiweddinghallreservationpageschedule.cpp:48` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x20]` |  |
| +0x20 | `int` | `m_nKind` |  |
| - | `int` | `m_pad_24` |  |
| +0x28 | `__int64` | `m_nTime` |  |

## Unk_ScHotKeyState

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/uiskillcompactcontroldialog.h:20` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nState` | 1 = a key was captured |
| +0x08 | `CStringW` | `m_strTab` | the tab being edited |
| +0x10 | `int` | `m_nKey` |  |

## Unk_ScoreDialogAS

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uipvpteamscoredialog.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x30]` |  |
| - | `MS2Ptr<AScript>` | `m_30` |  |

## Unk_ScreenPoint

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uirenderview.h:33` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x,` | `y` |  |

## Unk_SdOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateswimdash.cpp:60` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_SD_SLOTS` | - | `#define MS2_SD_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_SD_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(efd::`<br>`Point3 kDir)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 65 | own | `MS2_SD_SLOTS` | - | `MS2_SD_SLOTS(25, 26, 27, 28,`<br>`29) MS2_SD_SLOTS(30, 31, 32,`<br>`33, 34) MS2_SD_SLOTS(35, 36,`<br>`37, 38, 39) MS2_SD_SLOTS(40,`<br>`41, 42, 43, 44) MS2_SD_SLOTS(`<br>`45, 46, 47, 48, 49)`<br>`MS2_SD_SLOTS(50` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `#undef MS2_SD_SLOTS virtual`<br>`bool vfunc_68(efd::Point3`<br>`kMove, double fTime, int b,`<br>`unsigned c, int d)` |

## Unk_SdRadio

**class** · size unknown · bases `ASButton` (source) · vftable unknown · source `src/ms2/client/ms2/uitalkpanelsettingdialog.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SeiPoint

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateemotionidle.cpp:100` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_SeiSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateemotionidle.cpp:133` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 15 | own | `MS2_SEI_SLOTS` | - | `#define MS2_SEI_SLOTS(a, b,`<br>`c, d, e) virtual void`<br>`vfunc_##a(); virtual void`<br>`vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual void`<br>`vfunc_##d(); virtual void`<br>`vfunc_##e(); MS2_SEI_SLO` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x14166bbe0` | `virtual efd::Point3 vfunc_18(`<br>`)` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | `0x14166bc50` | `virtual efd::Point3 vfunc_20(`<br>`)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(`<br>`Unk_SeiPoint kPos)` |
| 68 | own | `MS2_SEI_SLOTS` | `0x14166e100` | `#define MS2_SEI_SLOTS(a, b,`<br>`c, d, e) virtual void`<br>`vfunc_##a(); virtual void`<br>`vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual void`<br>`vfunc_##d(); virtual void`<br>`vfunc_##e(); MS2_SEI_SLO` |

## Unk_SeparateNode

**class** · size 0x138 (pin) · bases `NiNode` (source) · vftable `0x142f60d20` · source `src/ms2/client/ms2/camera.cpp:279` · status full

flags: placeholder-name, unit-local-view, vtable-slots-unknown, no-fields

Vftable symbol(s): `??_7Unk_SeparateNode@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/lighteffectparam.cpp:126`, `src/ms2/client/ms2/nifeffectparam.cpp:588`, `src/ms2/client/ms2/swoosheffectparam.cpp:174`

## Unk_SeqAccess

**struct** · size unknown · bases `NiControllerSequence` (source) · vftable unknown · source `src/ms2/client/ms2/effectobject.cpp:81` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_SeRangeSlots

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundeventmgr.cpp:226` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(NiPoint3 ptPos,`<br>`NiPoint3 ptDir, float fScale)` |

## Unk_Service6100017

**class** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/ridee.cpp:302` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

*Other unit-local views:* `src/ms2/client/ms2/actionkeyobject.cpp:200`, `src/ms2/client/ms2/cinematiccomponent.cpp:113`, `src/ms2/client/ms2/cubecraft_2.cpp:91`, `src/ms2/client/ms2/entityvibrator.cpp:38`, `src/ms2/client/ms2/proxygameobject.cpp:69`, `src/ms2/client/ms2/scenestategame.cpp:531`, `src/ms2/client/ms2/uiitembillboarddialog.cpp:162`, `src/ms2/client/ms2/weddingmanager.cpp:161`, `src/ms2/commonfiles/buddy.cpp:36`, `src/ms2/commonfiles/ugcbuildvalidator.cpp:47`, `src/ms2/unnamed/unit_140ad1860_mousecontroller.cpp:61`, `src/ms2/unnamed/unit_140fa9eb0_uihomesaveslotdialog.cpp:87`

## Unk_SetEffectBits

**class** · size 0x1 (pin) · vftable unknown · source `src/ms2/client/ms2/equipment.cpp:233` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_bits[1]` |  |

## Unk_SetPieceEquipped

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/astooltip.cpp:896` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `m_nPieceId` |  |

## Unk_Settings

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestatemulti.cpp:166` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xe258]` |  |
| - | `unsigned` | `m_nLobbyMap` |  |

## Unk_SfString

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:785` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `m_tagged` |  |

## Unk_SfStringData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uimaidrecipelistdialog.cpp:772` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned __int64` | `m_size` |  |
| +0x08 | `int` | `m_nRef` |  |
| +0x0c | `char` | `m_str[1]` |  |

## Unk_SGCacheView

**struct** · size unknown · bases `ecr::SceneGraphCache` (source) · vftable unknown · source `src/ms2/client/ms2/ms2animationservice.cpp:507` · status partial

flags: placeholder-name, unit-local-view, size-unknown

*Other unit-local views:* `src/ms2/unnamed/unit_14149fd50.cpp:190`

## Unk_SgRidee

**class** · size unknown · bases `Ridee` (source) · vftable unknown · source `src/ms2/client/ms2/ms2scenegraphservice.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SgRider

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/ms2scenegraphservice.cpp:88` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ShaderColor

**class** · size 0x10 (pin) · bases `Unk_ShaderVec4` (source) · vftable unknown · source `src/ms2/client/ms2/uiupperhuddialog.cpp:1379` · status full

flags: placeholder-name, unit-local-view, no-fields

*Other unit-local views:* `src/ms2/client/ms2/postprocessing/postprocessingservice.cpp:181`

## Unk_ShaderVec4

**class** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/postprocessing/postprocesssetting.cpp:148` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_a` |  |
| - | `float` | `m_b` |  |
| - | `float` | `m_c` |  |
| - | `float` | `m_d` |  |

*Other unit-local views:* `src/ms2/client/ms2/meshuvpicker.h:29`, `src/ms2/client/ms2/uiupperhuddialog.cpp:1358`, `src/ms2/client/ms2/postprocessing/postprocessingservice.cpp:163`

## Unk_ShadowModelNode

**class** · size unknown · bases `NiNode` (source) · vftable unknown · source `src/ms2/client/ms2/ms2shadowclickgenerator.cpp:113` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_130` |  |
| +0x131 | `bool` | `m_bIgnoreShadow` |  |
| - | `char` | `m_pad_132[0x17c - 0x132 - 2 + 2]` |  |
| +0x17c | `int` | `m_nMode` |  |

## Unk_SharedMemory

**class** · size 0x30 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2rendercontext.h:13` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `void*` | `m_hMapping` |  |
| +0x08 | `char` | `m_szName[0x20]` |  |
| +0x28 | `void*` | `m_pView` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1402226b0_featureenumhelpers.cpp:58`

## Unk_ShieldActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uishieldbar.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ShieldCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uishieldbar.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x2c8]` |  |
| - | `Unk_ShieldCfgFloat` | `m_2c8` |  |
| - | `Unk_ShieldCfgInt` | `m_e610` |  |

## Unk_ShieldCfgData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uishieldbar.cpp:70` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xb]` |  |
| - | `bool` | `m_b` |  |
| - | `char` | `m_c` |  |
| - | `bool` | `m_d` |  |

## Unk_ShieldCfgFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uishieldbar.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_ShieldCfgInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uishieldbar.cpp:38` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unknown` |  |

## Unk_ShieldClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uishieldbar.cpp:21` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(const CString&`<br>`strLabel)` |

## Unk_ShieldEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uishieldbar.cpp:28` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ShopAvatarView

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uishopdialog.cpp:427` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 24 | own | `SHOP_V` | - | `#define SHOP_V(n) virtual void`<br>`vfunc_##n(); SHOP_V(0) SHOP_V(1)`<br>`SHOP_V(2) SHOP_V(3) SHOP_V(4) SHOP_V(`<br>`5) SHOP_V(6) SHOP_V(7) SHOP_V(8)`<br>`SHOP_V(9) SHOP_V(10) SHOP_V(11)`<br>`SHOP_V(12) SHO` |

## Unk_ShopBannerProductKey

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/shoptabinfo.h:55` · status full

flags: placeholder-name, assumed-names

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nPremiumId` |  |
| +0x08 | `__int64` | `m_nUgcId` |  |

## Unk_ShopConfig

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uishopdialog.cpp:281` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_0` |  |
| - | `CContentShutdown` | `m_flags` |  |

## Unk_ShopMarket

**class** · size unknown · bases `CMeratMarketMan` (source) · vftable unknown · source `src/ms2/client/ms2/uishopdialog.cpp:185` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_ShopPtrBits

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/uishopdialog.cpp:2153` · status full

flags: placeholder-name, unit-local-view

## Unk_ShopRequestCheck

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uishopdialog.cpp:263` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 37 | own | `SHOP_V` | - | `#define SHOP_V(n) virtual void`<br>`vfunc_##n(); SHOP_V(0) SHOP_V(1)`<br>`SHOP_V(2) SHOP_V(3) SHOP_V(4) SHOP_V(`<br>`5) SHOP_V(6) SHOP_V(7) SHOP_V(8)`<br>`SHOP_V(9) SHOP_V(10) SHOP_V(11)`<br>`SHOP_V(12) SHO` |
| 43 | own | `SHOP_V` | - | `#define SHOP_V(n) virtual void`<br>`vfunc_##n(); SHOP_V(38) SHOP_V(39)`<br>`SHOP_V(40) SHOP_V(41) SHOP_V(42)`<br>`#undef SHOP_V virtual void vfunc_43(int`<br>`nKind, int nArg, int nDelay)` |

## Unk_ShopRowObj

**struct** · size unknown · bases `ASObj` (source) · vftable unknown · source `src/ms2/client/ms2/uishopdialog.cpp:383` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_ShOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statehit.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 18 | own | `MS2_SH_SLOTS` | `0x14166bbe0` | `#define MS2_SH_SLOTS(a, b, c,`<br>`d, e, f) virtual void`<br>`vfunc_##a(); virtual void`<br>`vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual void`<br>`vfunc_##d(); virtual void`<br>`vfunc_##e(); virtual v` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(efd::`<br>`Point3 kDir)` |

## Unk_SibItemData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiselectitemboxdialog.cpp:61` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x2b0]` |  |
| +0x2b0 | `Unk_SibArgs` | `m_args` |  |
| - | `char` | `m_pad_2b1[0x320 - 0x2b0 - 1]` |  |
| +0x320 | `Unk_SibProps` | `m_props` |  |

## Unk_SibPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uiselectitemboxdialog.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SibSlot

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiselectitemboxdialog.h:30` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(int bVisible)` |

## Unk_SiConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateidle.cpp:89` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[0x8a0]` |  |
| +0x8a0 | `Unk_SiDelay` | `m_delayLeave` |  |
| - | `char` | `m_pad1[0xa00 - 0x8a1]` |  |
| +0xa00 | `Unk_SiDelay` | `m_delayBore` |  |
| - | `char` | `m_pad2[0x7de0 - 0xa01]` |  |
| +0x7de0 | `Unk_SiUInt` | `m_intervalA` |  |
| - | `char` | `m_pad3[0x7e90 - 0x7de1]` |  |
| +0x7e90 | `Unk_SiUInt` | `m_intervalB` |  |
| - | `char` | `m_pad4[0xe038 - 0x7e91]` |  |
| +0xe038 | `Unk_SiName` | `m_strSoundJob50` |  |
| - | `char` | `m_pad5[0xe098 - 0xe039]` |  |
| +0xe098 | `Unk_SiName` | `m_strSoundJob110` |  |

## Unk_SiDelay

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateidle.cpp:84` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_c` |  |

## Unk_SiEquip

**class** · size unknown · bases `PCGemEquip` (source) · vftable unknown · source `src/ms2/client/ms2/stateinteractdata.cpp:162` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SingletonObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ugcimagepath.cpp:36` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad[0x90]` |  |
| +0x90 | `CString` | `m_strNoProfile` |  |
| +0x98 | `CString` | `m_strNoGuild` |  |
| +0xa0 | `CString` | `m_strBlocked` | (the +0xa8 is the next one) |
| +0xa8 | `CString` | `m_strBlockedProfile` |  |

*Other unit-local views:* `src/ms2/client/ms2/state.cpp:238`, `src/ms2/client/ms2/stateweddingemotiondata.cpp:29`, `src/ms2/unnamed/unit_1414a1c30.cpp:87`

## Unk_SiNpc

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/stateinteractdata.cpp:126` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SiPetBook

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateidle.cpp:137` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_c` |  |

## Unk_SiPetData

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateidle.cpp:139` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x68]` |  |
| - | `Unk_SiPetBook` | `m_book` |  |

## Unk_SiPointSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateinteractdata.cpp:112` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_SI_SLOTS` | - | `#define MS2_SI_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_SI_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(efd::`<br>`Point3 kPos)` |

## Unk_SiPos

**class** · size 0xc (comment) · vftable unknown · source `src/ms2/client/ms2/stateinteractdata.cpp:58` · status partial

flags: placeholder-name, unit-local-view, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual Vector3 vfunc_18()` |

## Unk_SiQuestEval

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateinteractdata.cpp:142` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vf00` | - | `virtual void vf00() = 0` |
| 1 | own | `vf01` | - | `virtual void vf01() = 0` |
| 2 | own | `vf02` | - | `virtual void vf02() = 0` |
| 3 | own | `vf03` | - | `virtual void vf03() = 0` |
| 4 | own | `vf04` | - | `virtual void vf04() = 0` |
| 5 | own | `vf05` | - | `virtual void vf05() = 0` |
| 6 | own | `vf06` | - | `virtual void vf06() = 0` |
| 7 | own | `vf07` | - | `virtual void vf07() = 0` |
| 8 | own | `vf08` | - | `virtual void vf08() = 0` |
| 9 | own | `vf09` | - | `virtual void vf09() = 0` |
| 10 | own | `vf10` | - | `virtual void vf10() = 0` |
| 11 | own | `vf11` | - | `virtual void vf11() = 0` |
| 12 | own | `vf12` | - | `virtual void vf12() = 0` |
| 13 | own | `vf13` | - | `virtual void vf13() = 0` |
| 14 | own | `vf14` | - | `virtual void vf14() = 0` |
| 15 | own | `vf15` | - | `virtual void vf15() = 0` |
| 16 | own | `vf16` | - | `virtual void vf16() = 0` |
| 17 | own | `vf17` | - | `virtual void vf17() = 0` |
| 18 | own | `vf18` | - | `virtual void vf18() = 0` |
| 19 | own | `vf19` | - | `virtual void vf19() = 0` |
| 20 | own | `vf20` | - | `virtual void vf20() = 0` |
| 21 | own | `vf21` | - | `virtual void vf21() = 0` |
| 22 | own | `vf22` | - | `virtual void vf22() = 0` |
| 23 | own | `CheckMask` | - | `virtual int CheckMask(const QuestMask*`<br>`pMask) = 0` |

## Unk_SiQuestMgr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateinteractdata.cpp:153` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| - | `void*` | `m_pEvalVptr` |  |

## Unk_SiSyncRecord

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateinteractdata.cpp:174` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x64]` |  |
| - | `int` | `m_nObjectId` |  |
| - | `char` | `m_pad_68[8]` |  |
| - | `CString` | `m_strAnim` |  |

## Unk_SiUInt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateidle.cpp:86` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_c` |  |

## Unk_SiWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/stateinteractdata.cpp:133` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SkColView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/skillcollisionmanager.cpp:368` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(NiPoint3 ptPos,`<br>`NiPoint3 ptDir, float fScale)` |

## Unk_SkillCooltime

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/skillsystem.h:25` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned __int64` | `m_nKey` |  |
| +0x08 | `float` | `m_fCombo` | the combo window (the key is kept) |
| +0x0c | `int` | `m_bCombo` | started by a combo |
| +0x10 | `float` | `m_f10` |  |
| +0x14 | `float` | `m_f14` |  |
| +0x18 | `unsigned` | `m_nStart` |  |
| +0x1c | `unsigned` | `m_nEnd` |  |
| +0x20 | `int` | `m_nState` |  |

## Unk_SkillDlgView

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiskillbookautodistributedialog.cpp:136` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SkillMagicInfo

**class** · size 0x68 (pin) · bases `CPtred` (source) · vftable `0x142f5fb08` · source `src/ms2/client/ms2/scenestategame.cpp:11744` · status full

flags: placeholder-name, unit-local-view, vtable-slots-unknown

> // CSkillMagicControlGuide::SkillContext (RTTI); cubecraft_1.h knows it as Unk_SkillMagicInfo.

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_nTagId` |  |
| +0x20 | `int` | `m_nSkillId` |  |
| +0x24 | `short` | `m_nLevel` |  |
| +0x28 | `int` | `m_nSrcLevel` |  |
| +0x2c | `int` | `m_nSrcIndex` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x38 | `ATL::CAtlList<Unk_MagicTagPtr>` | `m_tags` |  |

Vftable symbol(s): `??_7Unk_SkillMagicInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubecraft_1.cpp:188`

## Unk_SkillPacketView

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uiskillbookautodistributedialog.cpp:425` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SkillPauseEvent

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/stateskill.h:33` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `float` | `m_fStart` | the pause start time (0: off) |
| +0x04 | `float` | `m_fPending` | a start time before the arm |
| - | `char` | `m_pad08[8]` |  |
| +0x10 | `SkillAttackData*` | `m_pAttack` |  |

## Unk_SkillService

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiskillbookautodistributedialog.cpp:379` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `S0` | - | `virtual void S0()` |
| 1 | own | `S1` | - | `virtual void S1()` |
| 2 | own | `S2` | - | `virtual void S2()` |
| 3 | own | `S3` | - | `virtual void S3()` |
| 4 | own | `S4` | - | `virtual void S4()` |
| 5 | own | `S5` | - | `virtual void S5()` |
| 6 | own | `S6` | - | `virtual void S6()` |
| 7 | own | `S7` | - | `virtual void S7()` |
| 8 | own | `S8` | - | `virtual void S8()` |
| 9 | own | `S9` | - | `virtual void S9()` |
| 10 | own | `S10` | - | `virtual void S10()` |
| 11 | own | `S11` | - | `virtual void S11()` |
| 12 | own | `S12` | - | `virtual void S12()` |
| 13 | own | `S13` | - | `virtual void S13()` |
| 14 | own | `S14` | - | `virtual void S14()` |
| 15 | own | `S15` | - | `virtual void S15()` |
| 16 | own | `S16` | - | `virtual void S16()` |
| 17 | own | `S17` | - | `virtual void S17()` |
| 18 | own | `S18` | - | `virtual void S18()` |
| 19 | own | `S19` | - | `virtual void S19()` |
| 20 | own | `S20` | - | `virtual void S20()` |
| 21 | own | `S21` | - | `virtual void S21()` |
| 22 | own | `S22` | - | `virtual void S22()` |
| 23 | own | `S23` | - | `virtual void S23()` |
| 24 | own | `S24` | - | `virtual void S24()` |
| 25 | own | `S25` | - | `virtual void S25()` |
| 26 | own | `S26` | - | `virtual void S26()` |
| 27 | own | `S27` | - | `virtual void S27()` |
| 28 | own | `S28` | - | `virtual void S28()` |
| 29 | own | `S29` | - | `virtual void S29()` |
| 30 | own | `S30` | - | `virtual void S30()` |
| 31 | own | `S31` | - | `virtual void S31()` |
| 32 | own | `S32` | - | `virtual void S32()` |
| 33 | own | `S33` | - | `virtual void S33()` |
| 34 | own | `S34` | - | `virtual void S34()` |
| 35 | own | `S35` | - | `virtual void S35()` |
| 36 | own | `State` | - | `virtual int State()` |
| 37 | own | `Execute` | - | `virtual int Execute(Unk_BlockList&`<br>`command)` |
| 38 | own | `S38` | - | `virtual void S38()` |
| 39 | own | `S39` | - | `virtual void S39()` |
| 40 | own | `HasMeret` | - | `virtual bool HasMeret(__int64 nAmount)` |
| 41 | own | `HasMoney` | - | `virtual bool HasMoney(__int64 nAmount)` |
| 42 | own | `S42` | - | `virtual void S42()` |
| 43 | own | `Notify` | - | `virtual void Notify(int nA, int nB, int`<br>`nC)` |

## Unk_SkillSlotValueTraits

**struct** · size unknown · bases `ATL::CElementTraits<int>` (source) · vftable unknown · source `src/ms2/client/ms2/skillslot.h:19` · status partial

flags: placeholder-name, size-unknown

## Unk_SkillSrc

**class** · size unknown · bases `SkillLevelData` (source) · vftable unknown · source `src/ms2/client/ms2/skillcollisionmanager.cpp:47` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SkipActor

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectskipmgr.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `GetPosition` | - | `virtual void GetPosition(`<br>`Unk_SkipActorPos* pOut)` |

## Unk_SkipActorPos

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectskipmgr.h:16` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float m_x, m_y,` | `m_z` |  |

## Unk_SkipCheck

**struct** · size 0x1c (pin) · vftable unknown · source `src/ms2/client/ms2/effectskipmgr.h:19` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nRow` | distance table row (the effect<br>kind) |
| +0x04 | `int` | `m_nCaster` | distance table column (the caster<br>kind), 0 = never skip |
| +0x08 | `efd::Point3` | `m_pos` |  |
| +0x14 | `int` | `m_n14` | nonzero together with row 1 means<br>"never skip" |
| +0x18 | `float` | `m_fViewDistance` | per-effect override, -1 = use the<br>table |

## Unk_SkipEffect

**class** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/effectskipmgr.cpp:85` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x24]` | NiMatrix3 m_Rotate |
| +0x24 | `efd::Point3` | `m_pos` | m_Translate |
| +0x30 | `float` | `m_fScale` |  |

## Unk_SkipItem

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/effectskipmgr.cpp:95` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x18]` |  |
| +0x18 | `int` | `m_nKind` |  |
| - | `char` | `m_pad_1c[8]` |  |
| +0x24 | `efd::Point3` | `m_pos` |  |
| - | `char` | `m_pad_30` |  |
| +0x31 | `bool` | `m_bIgnore` |  |
| - | `char` | `m_pad_32[0x7a]` |  |
| +0xac | `float` | `m_fViewDistance` |  |

## Unk_SkipRow

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/effectskipmgr.h:31` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::vector<float>` | `m_dist` |  |

## Unk_SlEnterRequest

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiserverlistdialog.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nCharId` |  |
| +0x08 | `int` | `m_nChannel` |  |

## Unk_SlLogin

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiserverlistdialog.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20(int nChannel,`<br>`int n)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(int nStep, const`<br>`char* szName)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |

## Unk_SlOptions

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiserverlistdialog.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `void*` | `m_00` |  |
| +0x08 | `CStringW` | `m_strServer` |  |
| +0x10 | `CString` | `m_strChannel` | text of the channel (atoi) |
| - | `void*` | `m_18` |  |
| - | `void*` | `m_20` |  |
| +0x28 | `__int64` | `m_nCharId` | the chosen character (compared in<br>FUN_141ad2c50) |
| - | `char` | `m_30` |  |
| +0x31 | `unsigned char` | `m_bLocaledName` |  |

## Unk_SlotBindInfo

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemslotbinder.cpp:15` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual bool vfunc_3()` |

## Unk_SlotEquipSet

**class** · size unknown · bases `CEquipment` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:609` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SlotIconSource

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:646` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00[0xc0 / 8]` |  |
| +0xc0 | `CString` | `m_strIcon` |  |

## Unk_SlotInventoryDialog

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:705` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad_1a0` |  |
| +0x1a4 | `int` | `m_nMode` |  |

## Unk_SlotLapenTable

**class** · size unknown · bases `CItemLapenshardTable` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:692` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SlotPc

**class** · size unknown · bases `MyPC` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:597` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SlotSkillBook

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:588` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual MS2Ptr<SkillLevelData>`<br>`vfunc_1(int nSkillId)` |

## Unk_SlotSkillCooldowns

**class** · size unknown · bases `CSkillSystem` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:594` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SlotSkillData

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:630` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `CString` | `m_strIcon` |  |

## Unk_SlotSkillInfo

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:620` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[7]` |  |
| +0x1f | `bool` | `m_bLearned` |  |

## Unk_SlotSkillRow

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/asitemslot.cpp:579` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad_178` |  |
| +0x17c | `int` | `m_bCooldown` | the skill has a cooldown |

## Unk_SlScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uiserverlistdialog.cpp:222` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SlUIMgr

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/uiscenelogo.cpp:25` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SmallObjectAllocator

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:146` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x10]` |  |
| - | `Unk_PoolEntry` | `m_entries[256]` |  |

## Unk_SmallObjectAllocatorRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:154` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_SmallObjectAllocator*` | `m_p` |  |

## Unk_SMBlk180

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:656` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad[2]` |  |
| - | `float` | `m_n8` |  |

## Unk_SmBody

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uisystemmailnotifydialog.cpp:74` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nId` |  |
| +0x04 | `int` | `m_nPending` | the mail id a later popup<br>is pending for |
| +0x08 | `CString` | `m_strKey` | string table key of the<br>description |
| +0x10 | `CString` | `m_strAttach` | "attachment" or a text |
| +0x18 | `ATL::CAtlArray<`<br>`Unk_SmReward>` | `m_rewards` |  |

## Unk_SMClassDef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:168` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::ClassID` | `m_ID` |  |
| - | `const char*` | `m_Name` |  |
| - | `const efd::ClassInfo*` | `m_ClassInfo` |  |
| - | `efd::UInt32` | `m_Offset` |  |

## Unk_SMClassInfoView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:169` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::UInt32` | `m_ClassCount` |  |
| - | `Unk_SMClassDef` | `m_Classes[32]` |  |

## Unk_SmClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uisystemmailnotifydialog.cpp:139` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SmConsts

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uisystemmenudialog.cpp:101` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0xcfe0]` |  |
| +0xcfe0 | `Unk_SmSlot` | `m_cfe0` |  |

## Unk_SmData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uisystemmailnotifydialog.cpp:93` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad_00[0x34]` |  |
| +0x34 | `int` | `m_nUrlTextId` |  |
| - | `unsigned char` | `m_pad_38[0x38]` |  |
| +0x70 | `Unk_SmBody` | `m_body` |  |

## Unk_SMDepPlatform

**struct** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:1533` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_SMDepSix

**struct** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:1535` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_SMDepWorld

**struct** · size unknown · bases `efd::ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:1534` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## Unk_SMField690

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:146` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x18]` |  |
| - | `efd::Point3` | `m_pos18` |  |

## Unk_SmHandle

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uisystemmailnotifydialog.cpp:104` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| +0x08 | `Unk_SmData*` | `m_p` |  |

## Unk_SMKeyTraits

**struct** · size unknown · bases `ATL::CDefaultElementTraits<int>` (source) · vftable unknown · source `src/ms2/client/ms2/statemanager.h:101` · status partial

flags: placeholder-name, size-unknown

## Unk_SmNode

**class** · size unknown · bases `ASDisplayObjectContainer` (source) · vftable unknown · source `src/ms2/client/ms2/uisystemmailnotifydialog.cpp:129` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SMNpcData

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:904` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x10]` |  |
| +0x28 | `long long` | `m_n28` |  |
| - | `char` | `m_pad_30[0x18]` |  |
| +0x48 | `int` | `m_n48` |  |

## Unk_SMNpcTpl

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:913` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_18[0x538]` |  |
| +0x550 | `CStringA` | `m_str550` | effect name |

## Unk_SmPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/uisystemmailnotifydialog.cpp:155` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SmPlayerState

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiscenemodeselect.cpp:27` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_pad0` |  |
| - | `int` | `m_pad4` |  |
| - | `int` | `m_8` |  |

## Unk_SmPointSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statesummon.cpp:138` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_SM_SLOTS` | - | `#define MS2_SM_SLOTS(a, b, c, d, e)`<br>`virtual void vfunc_##a(); virtual`<br>`void vfunc_##b(); virtual void`<br>`vfunc_##c(); \ virtual void`<br>`vfunc_##d(); virtual void`<br>`vfunc_##e(); MS2_SM_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(efd::Point3`<br>`kPos)` |

## Unk_SmReward

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/client/ms2/uisystemmailnotifydialog.cpp:64` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nJob` |  |
| +0x04 | `unsigned` | `m_nItemId` |  |
| +0x08 | `int` | `m_nCount` |  |
| - | `int` | `m_pad_0c[2]` |  |

## Unk_SMSceneTraits

**struct** · size unknown · bases `ATL::CElementTraits<unsigned>` (source) · vftable unknown · source `src/ms2/client/ms2/statemanager.h:109` · status partial

flags: placeholder-name, size-unknown

## Unk_SmScript

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/uisystemmailnotifydialog.cpp:124` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uisystemmenudialog.cpp:72`

## Unk_SMSession

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:657` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad` |  |

## Unk_SMSkillData

**class** · size unknown · bases `StateData` (source) · vftable unknown · source `src/ms2/client/ms2/statemanager.h:166` · status partial

RTTI `StateSkillData` · flags: placeholder-name, size-unknown, offsets-incomplete

> // StateSkillData stand-in (id +0x18, level +0x1c). The exe's class is StateSkillData (RTTI .?AVStateSkillData@@).

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nSkill` |  |
| +0x1c | `short` | `m_nLevel` |  |
| - | `short` | `m_pad_1e` |  |

## Unk_SmSlot

**class** · size unknown · bases `ASMDragTarget` (source) · vftable unknown · source `src/ms2/client/ms2/uisystemmailnotifydialog.cpp:119` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uisystemmenudialog.cpp:100`

## Unk_SMStageView

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statemanager.cpp:1536` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p0` |  |
| - | `void*` | `m_pTarget` |  |

## Unk_SMStateSlots

**class** · size unknown · bases `State` (source) · vftable unknown · source `src/ms2/client/ms2/statemanager.h:91` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36(int n)` |
| 37 | own | `vfunc_37` | - | `virtual int vfunc_37()` |

## Unk_SmWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/uisystemmenudialog.cpp:83` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SndMessageList

**struct** · size unknown · bases `std::list<CStringW>` (source) · vftable unknown · source `src/ms2/client/ms2/soundservice.cpp:270` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_SndMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiugccubepalettedialog.cpp:166` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43(int a, int b, int`<br>`c)` |

## Unk_SndRevIt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundservice.cpp:264` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pNode` |  |

## Unk_SnowmanDisplay

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uisnowmaneventdialog.cpp:75` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(int, int, int, int,`<br>`int)` |

## Unk_SocketAddress

**struct** · size 0x10 (pin) · bases `sockaddr_in` (source) · vftable unknown · source `src/ms2/client/ms2/gamesocket.h:47` · status full

flags: placeholder-name

## Unk_SocketCommand

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/gamesocket.h:79` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CSimpleSocket*` | `socket` |  |
| - | `int` | `events` |  |
| - | `HANDLE` | `done` |  |

## Unk_SocketOptions

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/gamesocket.h:55` · status full

flags: placeholder-name

## Unk_SocketPageBag

**class** · size unknown · bases `ASUIComponent` (source) · vftable unknown · source `src/ms2/client/ms2/itemsocketsystempagecontrols.h:6` · status partial

flags: placeholder-name, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(const Scaleform::`<br>`GFx::Value&)` |

## Unk_SocketRef

**struct** · size 0x48 (comment) · vftable unknown · source `src/ms2/client/ms2/clubcli.h:27` · status full

flags: placeholder-name

*Other unit-local views:* `src/ms2/client/ms2/addresstable.h:60`, `src/ms2/client/ms2/astooltip_local.h:281`, `src/ms2/client/ms2/homeblockmanager.h:13`, `src/ms2/client/ms2/magicdata.h:65`, `src/ms2/client/ms2/magicdata.h:282`, `src/ms2/commonfiles/changejobtable.h:46`, `src/ms2/commonfiles/commonstringtable.h:48`, `src/ms2/commonfiles/skillcompactcontroltable.h:35`, `src/ms2/unnamed/unit_1401b6d10.h:86`, `src/ms2/placeholder/crideedata.h:57`, `src/ms2/placeholder/fieldspawn.h:73`, `src/ms2/placeholder/socketptr.h:10`

## Unk_SoundCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/soundservice.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x78]` |  |
| +0x78 | `CStringA` | `m_strTarget` |  |
| +0x80 | `CStringA` | `m_strSource` |  |

## Unk_SoundFade

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/client/ms2/soundeventmgr.h:203` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nCategory` |  |
| +0x04 | `int` | `m_nMode` | 1 = fade in, 2 = fade out |
| +0x08 | `float` | `m_fVolume` | the volume at the start |
| +0x10 | `Timer` | `m_timer` |  |

## Unk_SoundFlag

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionsounddefault.h:33` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_b` | (default 0) |

## Unk_SoundMgr

**class** · size unknown · bases `CSoundEventMgr` (source) · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:129` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SoundParam

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uifishingfloatdialog.cpp:64` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_name` |  |
| - | `int` | `m_08` |  |
| - | `int` | `m_0c` |  |
| - | `__int64 m_10, m_18, m_20, m_28, m_30, m_38, m_40,`<br>`m_48, m_50, m_58, m_60,` | `m_68` |  |

## Unk_SoundPitch

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/soundproperty.h:106` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_fPitch` |  |
| - | `int` | `m_nUnits` |  |

*Other unit-local views:* `src/ms2/client/ms2/soundeventmgr.cpp:194`

## Unk_SoundState

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptionsounddefault.h:7` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool m_b00,` | `m_b01` | /+0x01 (default 0) |
| +0x28 | `int` | `m_n28` | (default 7) |
| +0x2c | `int` | `m_n2c` | (default 10) |
| +0x30 | `bool` | `m_b30` | (default 1) |

## Unk_SoundTag

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/soundservice.h:33` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nSubSound` | sub sound index in the bank |
| - | `unsigned` | `m_uLength` | length in ms |
| - | `size_t` | `m_nBank` | index into the bank vector |

## Unk_SpawnEntry

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statespawn.cpp:31` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x550]` |  |
| +0x550 | `CString` | `m_strEffect` |  |

## Unk_SpawnGroup

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:243` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x28]` |  |
| - | `Unk_EntryArray` | `m_entries` |  |

## Unk_SpawnMgr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:293` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |
| - | `char` | `m_groups[1]` |  |

## Unk_SpawnMount

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/statespawn.cpp:36` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SpawnRot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statespawn.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_af[9]` |  |

## Unk_SpawnXform

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/statespawn.cpp:43` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Unk_SpawnRot` | `m_rotate` |  |
| - | `float` | `m_translate[3]` | NiPoint3 (no ctor: NiTransform's<br>ctor 0x140a332d0 builds it) |
| - | `float` | `m_fScale` |  |

## Unk_SpGameObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/smartpush.cpp:165` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | `0x14166bbe0` | `virtual Vector3 vfunc_18()` |

## Unk_SpHome

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/smartpush.cpp:181` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SpInstrument

**class** · size unknown · bases `CInstrumentManager` (source) · vftable unknown · source `src/ms2/client/ms2/smartpush.cpp:157` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SpInventory

**class** · size unknown · bases `Unk_Inventory` (source) · vftable unknown · source `src/ms2/client/ms2/smartpush.cpp:204` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SpiPos

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateplayinstrumentdata.cpp:123` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual Vector3 vfunc_18()` |

## Unk_SpNet

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uismartpush.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s0` | - | `virtual void s0()` |
| 1 | own | `s1` | - | `virtual void s1()` |
| 2 | own | `s2` | - | `virtual void s2()` |
| 3 | own | `s3` | - | `virtual void s3()` |
| 4 | own | `s4` | - | `virtual void s4()` |
| 5 | own | `s5` | - | `virtual void s5()` |
| 6 | own | `s6` | - | `virtual void s6()` |
| 7 | own | `s7` | - | `virtual void s7()` |
| 8 | own | `s8` | - | `virtual void s8()` |
| 9 | own | `s9` | - | `virtual void s9()` |
| 10 | own | `s10` | - | `virtual void s10()` |
| 11 | own | `s11` | - | `virtual void s11()` |
| 12 | own | `s12` | - | `virtual void s12()` |
| 13 | own | `s13` | - | `virtual void s13()` |
| 14 | own | `s14` | - | `virtual void s14()` |
| 15 | own | `s15` | - | `virtual void s15()` |
| 16 | own | `s16` | - | `virtual void s16()` |
| 17 | own | `s17` | - | `virtual void s17()` |
| 18 | own | `s18` | - | `virtual void s18()` |
| 19 | own | `s19` | - | `virtual void s19()` |
| 20 | own | `s20` | - | `virtual void s20()` |
| 21 | own | `s21` | - | `virtual void s21()` |
| 22 | own | `s22` | - | `virtual void s22()` |
| 23 | own | `s23` | - | `virtual void s23()` |
| 24 | own | `s24` | - | `virtual void s24()` |
| 25 | own | `s25` | - | `virtual void s25()` |
| 26 | own | `s26` | - | `virtual void s26()` |
| 27 | own | `s27` | - | `virtual void s27()` |
| 28 | own | `s28` | - | `virtual void s28()` |
| 29 | own | `s29` | - | `virtual void s29()` |
| 30 | own | `s30` | - | `virtual void s30()` |
| 31 | own | `s31` | - | `virtual void s31()` |
| 32 | own | `s32` | - | `virtual void s32()` |
| 33 | own | `s33` | - | `virtual void s33()` |
| 34 | own | `s34` | - | `virtual void s34()` |
| 35 | own | `s35` | - | `virtual void s35()` |
| 36 | own | `s36` | - | `virtual void s36()` |
| 37 | own | `s37` | - | `virtual void s37()` |
| 38 | own | `s38` | - | `virtual void s38()` |
| 39 | own | `s39` | - | `virtual void s39()` |
| 40 | own | `s40` | - | `virtual void s40()` |
| 41 | own | `s41` | - | `virtual void s41()` |
| 42 | own | `s42` | - | `virtual void s42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43(int nEvent, int`<br>`a2, int nDelay)` |

## Unk_SpOptionData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/smartpushmanager.cpp:39` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x14]` |  |
| +0x14 | `bool` | `m_bSuppress` |  |

## Unk_SptNpcNotice

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uisidepopuptalk_1.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_nNpcId` |  |

## Unk_SPtr

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubecraft_1.cpp:1613` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_p` |  |

## Unk_SrBuffLevel

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/skillrecord.cpp:59` · status partial

RTTI `CPtred` · flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

> // The buffs of an actor (AdditionalCli is RTTI CPtred, ?\additionalcli.cpp; only its level data is read).

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_unk00[0x298]` |  |
| +0x298 | `int` | `m_nDotDamageType` |  |

## Unk_SrConstTable

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uismartrecommendbillingdialog.cpp:72` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xce80]` |  |
| +0xce80 | `Unk_SrConstUInt` | `m_closeDelay` |  |

## Unk_SrConstUInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uismartrecommendbillingdialog.cpp:71` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x58]` |  |

## Unk_SrMyPC

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/skillrecord.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SrState

**class** · size unknown · bases `StateSkill` (source) · vftable unknown · source `src/ms2/client/ms2/skillrecord.cpp:40` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SrWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/skillrecord.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsBuffs

**class** · size unknown · bases `AdditionalCliList` (source) · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:167` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsConst

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:2236` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_pad0[0x9a90]` |  |
| +0x9a90 | `int` | `m_nSkillItemA` |  |
| - | `int` | `m_n9a94` |  |
| +0x9a98 | `int` | `m_nSkillItemB` |  |
| +0x9a9c | `int` | `m_nGlideSkill` |  |
| - | `unsigned char` | `m_pad1[0xa284 - 0x9aa0]` |  |
| +0xa284 | `int` | `m_nSkillItemC` |  |
| - | `unsigned char` | `m_pad2[0xbdc0 - 0xa288]` |  |
| +0xbdc0 | `Unk_SsValueI` | `m_kFlyCast` |  |
| +0xbe18 | `Unk_SsValueF` | `m_kCastReuse` |  |
| +0xbe70 | `Unk_SsValueI` | `m_kCastRepeat` |  |

## Unk_SsCubeControl

**class** · size unknown · bases `CSkillMagicControlGuide` (source) · vftable unknown · source `src/ms2/client/ms2/stateskill.cpp:159` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsDialog

**class** · size unknown · bases `UIStoreDialog` (source) · vftable unknown · source `src/ms2/client/ms2/storeslot.cpp:62` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsdItemOne

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemsocketscrolldialog.cpp:111` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool` | `m_bFlag` |  |
| - | `__int64` | `m_nUid` |  |
| - | `MS2Ptr<CItem>` | `m_spItem` |  |
| - | `unsigned` | `m_nByte` |  |

## Unk_SsDragMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:229` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(SkillSlot* pSlot)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(SkillSlot* pSlot)` |

## Unk_SsdUidIntByte

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemsocketscrolldialog.cpp:98` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nUid` |  |
| - | `unsigned` | `m_nValue` |  |
| - | `int` | `m_nByte` |  |

## Unk_SsdUidPair

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uiitemsocketscrolldialog.cpp:105` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nFirst` |  |
| - | `__int64` | `m_nSecond` |  |

## Unk_SsFn

**class** · size unknown · bases `AScript` (source) · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:215` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uidamagetext.cpp:63`

## Unk_SSG1c0d90

**class** · size unknown · bases `CGameRule` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:492` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSG535320

**class** · size unknown · bases `CPetManager` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:2611` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSG5b5dd0

**class** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:1144` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nA` |  |
| - | `__int64` | `m_n8` |  |
| +0x10 | `int` | `m_nB` |  |

## Unk_SSG5b5e70

**class** · size 0x4 (pin) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:1160` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nA` |  |

## Unk_SSG931510

**class** · size unknown · bases `CMyCharacter` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:565` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSG9331e0

**class** · size unknown · bases `CGuideManager` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:561` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSG9670b0

**class** · size unknown · bases `CFunctionCubeService` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:843` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSG9670e0

**class** · size unknown · bases `CubeMapInformationService` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:8186` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSG97a780

**class** · size unknown · bases `CBuddyManager` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:845` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGad4b90

**class** · size unknown · bases `CTriggerService` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:841` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGArcadePCSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:8196` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(efd::Point3`<br>`kPos)` |

## Unk_SSGBeautyReq

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:1120` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nType` |  |
| - | `__int64` | `m_nUid` |  |

## Unk_SSGc8dac0

**class** · size unknown · bases `CInstrumentManager` (source) · vftable unknown · source `src/ms2/client/ms2/mypc.cpp:471` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGCachedEntity

**class** · size unknown · bases `egf::Entity` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:11834` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xc8 | `bool` | `m_bCaching` |  |
| +0xd0 | `efd::map<unsigned,`<br>`Unk_PropertyCacheEntry>` | `m_mapCache` |  |
| +0xe0 | `efd::map<unsigned, efd::map<efd::`<br>`utf8string, Unk_PropertyCacheEntry> >` | `m_mapKeyedCache` |  |

## Unk_SSGcea070

**class** · size unknown · bases `CSmartPushManager` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:995` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGCharNameResult

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:4684` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_bFailed` |  |
| +0x08 | `__int64` | `m_nItemUid` |  |
| +0x10 | `CStringW` | `m_strName` |  |

## Unk_SSGChatHolder

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:472` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[0x100]` |  |
| +0x100 | `int` | `m_nPvPState` |  |
| +0x104 | `int` | `m_nPvPArg` |  |

## Unk_SSGChatTab

**class** · size unknown · bases `CPvpRankDuelComponent` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:462` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGCodiTabInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:8578` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nActorId` |  |
| +0x08 | `__int64` | `m_nStart` |  |
| +0x10 | `__int64` | `m_nEnd` |  |
| +0x18 | `__int64` | `m_nExpire` | (0 = limitless) |
| +0x20 | `bool` | `m_bSilent` |  |

## Unk_SSGCommandLog

**class** · size unknown · bases `CLogString` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:954` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGCommunityPopup

**class** · size unknown · bases `UICommunityPopup` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:1117` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGDialog4edc

**class** · size unknown · bases `UISystemMailNotifyDialog` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:380` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGDlg2711

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:987` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual void vfunc_78()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79()` |
| 80 | own | `vfunc_80` | - | `virtual void vfunc_80()` |
| 81 | own | `vfunc_81` | - | `virtual void vfunc_81()` |
| 82 | own | `vfunc_82` | - | `virtual void vfunc_82()` |
| 83 | own | `vfunc_83` | - | `virtual void vfunc_83()` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84()` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85()` |
| 86 | own | `vfunc_86` | - | `virtual void vfunc_86()` |
| 87 | own | `vfunc_87` | - | `virtual void vfunc_87()` |
| 88 | own | `vfunc_88` | - | `virtual void vfunc_88()` |
| 89 | own | `vfunc_89` | - | `virtual void vfunc_89()` |
| 90 | own | `vfunc_90` | - | `virtual void vfunc_90()` |
| 91 | own | `vfunc_91` | - | `virtual void vfunc_91()` |
| 92 | own | `vfunc_92` | - | `virtual void vfunc_92()` |
| 93 | own | `vfunc_93` | - | `virtual void vfunc_93()` |
| 94 | own | `vfunc_94` | - | `virtual void vfunc_94()` |
| 95 | own | `vfunc_95` | - | `virtual void vfunc_95()` |
| 96 | own | `vfunc_96` | - | `virtual void vfunc_96()` |
| 97 | own | `vfunc_97` | - | `virtual void vfunc_97()` |
| 98 | own | `vfunc_98` | - | `virtual void vfunc_98()` |
| 99 | own | `vfunc_99` | - | `virtual void vfunc_99(const CStringW&`<br>`strName)` |

## Unk_SSGDlg4e28

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/uileveluppackagedialog.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_178[0x1a0 - 0x178]` |  |
| - | `int` | `m_nDirty` |  |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:899`

## Unk_SSGDlg4e29

**class** · size unknown · bases `UIMinimapDialog` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:942` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGDlg4e47

**class** · size unknown · bases `UIStoreDialog` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:936` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/store.cpp:29`

## Unk_SSGDlg4ed8

**class** · size unknown · bases `UIHomeInfoDialog` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:938` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGDlgInv

**class** · size unknown · bases `UIInventoryDialog` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:1031` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGDropItem

**class** · size unknown · bases `GameObject` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:649` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |
| - | `unsigned char` | `m_pad_140[0x150 - 0x140]` |  |
| +0x150 | `__int64` | `m_n150` |  |
| - | `unsigned char` | `m_pad_158[0x294 - 0x158]` |  |
| +0x294 | `int` | `m_n294` |  |

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_2.cpp:125`

## Unk_SSGEffectCfg

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:999` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0xd0]` |  |
| - | `CString` | `m_strd0` |  |
| - | `char` | `m_pad_d8[0x2c8 - 0xd8]` |  |
| - | `CString` | `m_str2c8` |  |
| - | `CString` | `m_str2d0` |  |
| +0x2d8 | `CString` | `m_str2d8` |  |
| - | `char` | `m_pad_2e0[0x328 - 0x2e0]` |  |
| - | `CString` | `m_str328` |  |
| - | `char` | `m_pad_330[0x358 - 0x330]` |  |
| +0x358 | `CString` | `m_str358` |  |
| - | `CString` | `m_str360` |  |
| - | `char` | `m_pad_368[0x380 - 0x368]` |  |
| - | `CString` | `m_str380` |  |
| - | `char` | `m_pad_388[0x5b0 - 0x388]` |  |
| - | `CString` | `m_str5b0` |  |

## Unk_SSGEnterRequest

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:415` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `__int64` | `m_nAccountId` |  |
| +0x08 | `int` | `m_n8` |  |
| +0x0c | `int` | `m_nC` |  |
| +0x10 | `Unk_SSGMachineId` | `m_machineId` |  |

## Unk_SSGEntListPtr

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:11786` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `Unk_SSGEntList*` | `m_p` |  |

## Unk_SSGExpDlg

**class** · size unknown · bases `UIDialog` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:4123` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGGameOpt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:6605` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `bool m_b0, m_b1, m_b2, m_b3, m_b4, m_b5,`<br>`m_b6, m_b7,` | `m_b8` |  |
| - | `bool` | `m_bBlockInvite` |  |

## Unk_SSGGemEquip

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:4801` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nItemUid` |  |
| - | `int` | `m_nSlot` |  |
| - | `MS2Ptr<TSocketGemStoneInfo>` | `m_spGem` |  |

*Other unit-local views:* `src/ms2/commonfiles/itemsocketsystemutil.cpp:604`, `src/ms2/unnamed/unit_140c47c80_gemstoneswappage.cpp:104`, `src/ms2/unnamed/unit_140f6c680_itemsocketsystempagesbase.cpp:295`

## Unk_SSGGemUnequip

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:4805` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nItemUid` |  |
| - | `__int64` | `m_nGemUid` |  |
| - | `int` | `m_nSlot` |  |

*Other unit-local views:* `src/ms2/commonfiles/itemsocketsystemutil.cpp:610`, `src/ms2/unnamed/unit_140c47c80_gemstoneswappage.cpp:111`, `src/ms2/unnamed/unit_140f6c680_itemsocketsystempagesbase.cpp:302`

## Unk_SSGGrabState

**class** · size unknown · bases `StateGrabTarget` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:981` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGGuildMgr

**class** · size unknown · bases `CGuildManager` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:232` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGHitReport

**class** · size unknown · bases `GameObjectControllerHitReport` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:747` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGHouseCfg

**class** · size unknown · bases `CPersonalInfoAgreement` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:9823` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGHouseKey

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/astooltip_local.h:168` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nA` |  |
| - | `unsigned int` | `m_nB` |  |

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:4424`, `src/ms2/client/ms2/scenestategame.cpp:9850`

## Unk_SSGHouseRule

**class** · size 0x3 (pin) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:518` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char m_a, m_b,` | `m_c` |  |

## Unk_SSGInput

**class** · size unknown · bases `CMouseController` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:237` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGItemHub

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:694` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(CItem* pItem)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(CItem* pItem, bool`<br>`bRemoved)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(CItem* pItem, int`<br>`nDelta)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(CItem* pItem, int`<br>`n)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(CItem* pItem)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(CItem* pItem)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(CItem* pItem)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(CItem* pItem)` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14(CItem* pItem)` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15(CItem* pItem)` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16(CItem* pItem, int`<br>`nValue)` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20(CItem* pItem)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(CItem* pItem)` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(CItem* pItem)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(CItem* pItem)` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(CItem* pItem)` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29(CItem* pItem)` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30(CItem* pItem)` |

## Unk_SSGItemUgc

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:11489` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CUgcItemLook` | `m_look` |  |

## Unk_SSGLinkedActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:3291` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGMachineId

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:410` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned char` | `m_data[16]` |  |

## Unk_SSGMagicService

**class** · size unknown · bases `CMagicService` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:642` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGMessengerBrowser

**class** · size unknown · bases `UIMessengerBrowser` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:967` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGMyPCScore

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:1234` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x179c]` |  |
| - | `int` | `m_n179c` |  |

## Unk_SSGMyPCSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:1248` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22()` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25()` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26()` |
| 27 | own | `vfunc_27` | - | `virtual void vfunc_27()` |
| 28 | own | `vfunc_28` | - | `virtual void vfunc_28()` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31()` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32()` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33()` |
| 34 | own | `vfunc_34` | - | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | - | `virtual void vfunc_35()` |
| 36 | own | `vfunc_36` | - | `virtual void vfunc_36()` |
| 37 | own | `vfunc_37` | - | `virtual void vfunc_37()` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38()` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | - | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | - | `virtual void vfunc_41()` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42()` |
| 43 | own | `vfunc_43` | - | `virtual void vfunc_43()` |
| 44 | own | `vfunc_44` | - | `virtual void vfunc_44()` |
| 45 | own | `vfunc_45` | - | `virtual void vfunc_45()` |
| 46 | own | `vfunc_46` | - | `virtual void vfunc_46()` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47()` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48()` |
| 49 | own | `vfunc_49` | - | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()` |
| 52 | own | `vfunc_52` | - | `virtual void vfunc_52()` |
| 53 | own | `vfunc_53` | - | `virtual void vfunc_53()` |
| 54 | own | `vfunc_54` | - | `virtual void vfunc_54()` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55()` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56()` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57()` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58()` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59()` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60()` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63()` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64()` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65()` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71()` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73()` |
| 74 | own | `vfunc_74` | - | `virtual void vfunc_74()` |
| 75 | own | `vfunc_75` | - | `virtual void vfunc_75()` |
| 76 | own | `vfunc_76` | - | `virtual void vfunc_76()` |
| 77 | own | `vfunc_77` | - | `virtual void vfunc_77()` |
| 78 | own | `vfunc_78` | - | `virtual void vfunc_78()` |
| 79 | own | `vfunc_79` | - | `virtual void vfunc_79()` |
| 80 | own | `vfunc_80` | - | `virtual void vfunc_80()` |
| 81 | own | `vfunc_81` | - | `virtual void vfunc_81()` |
| 82 | own | `vfunc_82` | - | `virtual void vfunc_82()` |
| 83 | own | `vfunc_83` | - | `virtual void vfunc_83()` |
| 84 | own | `vfunc_84` | - | `virtual void vfunc_84()` |
| 85 | own | `vfunc_85` | - | `virtual void vfunc_85()` |
| 86 | own | `vfunc_86` | - | `virtual void vfunc_86()` |
| 87 | own | `vfunc_87` | - | `virtual void vfunc_87()` |
| 88 | own | `vfunc_88` | - | `virtual UIEpProgress* vfunc_88()` |

## Unk_SSGMyPCV

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:1015` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 147 | own | `vfunc_147` | - | `virtual void vfunc_147()` |
| 148 | own | `vfunc_148` | - | `virtual void vfunc_148()` |
| 149 | own | `vfunc_149` | - | `virtual void vfunc_149()` |

## Unk_SSGMyPCView

**class** · size unknown · bases `PC`, `IMessageListener` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:4569` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad12e8[0x17a0 - 0x12e8]` |  |
| +0x17a0 | `Unk_SSGPortalMove` | `m_kPortalMove` |  |

## Unk_SSGNamedObj

**class** · size unknown · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:11781` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiquestnavigation.cpp:52`

## Unk_SSGNpc

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:662` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_d40[0xe50 - 0xd40]` |  |
| +0xe50 | `char` | `m_ce50` |  |
| - | `char` | `m_pad_e51[0xe58 - 0xe51]` |  |
| +0xe58 | `int` | `m_ne58` |  |
| - | `char` | `m_pad_e5c[0xea8 - 0xe5c]` |  |
| +0xea8 | `int` | `m_nea8` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 124 | own | `vfunc_124` | - | `virtual int vfunc_124(int nNpcId)` |
| 125 | own | `vfunc_125` | - | `virtual void vfunc_125(int n)` |

*Other unit-local views:* `src/ms2/client/ms2/uiquestnavigation.cpp:40`

## Unk_SSGPatchMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:9130` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad0[0xd0]` |  |
| +0xd0 | `Unk_SSGTextFilter` | `m_kFilter` |  |

## Unk_SSGPortalMove

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:4559` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nPortalId` |  |
| +0x04 | `int` | `m_nA` |  |
| +0x08 | `int` | `m_nB` |  |
| +0x10 | `__int64` | `m_nC` |  |
| +0x18 | `int` | `m_nD` |  |
| +0x1c | `int` | `m_bWithPwd` |  |

## Unk_SSGProxyListener

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:11324` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(MS2Ptr<`<br>`CProxyGameObject> spProxy, int nFlags)` |

## Unk_SSGPt3

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:6033` · status partial

flags: placeholder-name, assumed-names, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## Unk_SSGQuery

**class** · size unknown · bases `CameraMgr` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:251` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGRecallDlg

**class** · size unknown · bases `UIRecallScrollNotifyDialog` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:8032` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGSidePopupTalk

**class** · size unknown · bases `UISidePopupTalk` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:9095` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGSkillBook

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:7416` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(unsigned short`<br>`nLevel)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(CInPacket& packet)` |

## Unk_SSGSkillLevel

**class** · size 0x10 (comment) · bases `CPtred` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:5475` · status full

RTTI `SkillTargetRecord` · flags: placeholder-name, unit-local-view, no-fields

> // The cast record (RTTI SkillTargetRecord, new(0xd8); ?\skillrecord.cpp owns its members). magicdata.h hands it out

## Unk_SSGSpecialNpcUI

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:9750` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(SpecialNPCInfo*`<br>`pInfo, int nA, int nB)` |

## Unk_SSGStBody

**class** · size unknown · bases `GameObjectController` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:748` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGStorage

**class** · size unknown · bases `CPetInventory` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:2607` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGSubActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:315` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 124 | own | `vfunc_124` | - | `virtual void vfunc_124()` |
| 125 | own | `vfunc_125` | - | `virtual void vfunc_125()` |
| 126 | own | `vfunc_126` | - | `virtual void vfunc_126()` |

## Unk_SSGUgcEvents

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:9809` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(int bChanged)` |

## Unk_SSGUIMgr

**class** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:227` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SSGUserChat

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:8151` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nCharId` |  |
| - | `CStringW` | `m_strName` |  |
| - | `unsigned char` | `m_nType` |  |
| - | `CStringW` | `m_strMsg` |  |

## Unk_SSGWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:212` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/uiquestnavigation.cpp:53`

## Unk_SSGXform

**struct** · size 0x34 (pin) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:6035` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Unk_SSGRot` | `m_rotate` |  |
| +0x24 | `Unk_SSGPt3` | `m_translate` |  |
| +0x30 | `float` | `m_fScale` |  |

## Unk_SsHeldItem

**class** · size unknown · bases `CItem` (source) · vftable unknown · source `src/ms2/client/ms2/stateskill.cpp:158` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsInvSlot

**class** · size unknown · bases `MS2DragSlot` (source) · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:198` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsItemSlot

**class** · size unknown · bases `MS2DragSlot` (source) · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:199` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsMove

**class** · size unknown · bases `Unk_PCMove` (source) · vftable unknown · source `src/ms2/client/ms2/stateskill.cpp:152` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsNode

**class** · size unknown · bases `ASDisplayObjectContainer` (source) · vftable unknown · source `src/ms2/client/ms2/uidungeonsearchsettingdialog.cpp:37` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateskill.cpp:2827` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 65 | own | `MS2_SS_SLOTS` | - | `#define MS2_SS_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_SS_SLOTS` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `#undef MS2_SS_SLOTS virtual`<br>`bool vfunc_68(efd::Point3`<br>`kMove, double fTime, int b,`<br>`unsigned c, int d)` |

## Unk_SsPc

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:156` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsPlayer

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/storeslot.cpp:51` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SsPushMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uisystemshopdialog.cpp:99` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_vfptr` |  |
| +0x08 | `unsigned` | `m_nLastTick` |  |
| +0x10 | `PushMap` | `m_pushes` | id -> push |

## Unk_SsSkillBook

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:160` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `v0` | - | `virtual void v0()` |
| 1 | own | `vfunc_1` | - | `virtual MS2Ptr<SkillLevelData>`<br>`vfunc_1(int nSkillId)` |
| 2 | own | `vfunc_2` | - | `virtual bool vfunc_2(int nSkillId)` |

## Unk_SsValueF

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:2234` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_f` |  |

## Unk_SsValueI

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:2232` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |

## Unk_SsWorld

**class** · size unknown · bases `WorldService` (source) · vftable unknown · source `src/ms2/client/ms2/skillslot.cpp:168` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/stateskill.cpp:137`

## Unk_StActor

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uistatuseventlistener.cpp:249` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Unk_Slot0` | - | `virtual void Unk_Slot0()` |
| 1 | own | `Unk_Slot1` | - | `virtual void Unk_Slot1()` |
| 2 | own | `Unk_Slot2` | - | `virtual void Unk_Slot2()` |
| 3 | own | `Unk_Slot3` | - | `virtual void Unk_Slot3()` |
| 4 | own | `Unk_Slot4` | - | `virtual void Unk_Slot4()` |
| 5 | own | `Unk_Slot5` | - | `virtual void Unk_Slot5()` |
| 6 | own | `Unk_Slot6` | - | `virtual void Unk_Slot6()` |
| 7 | own | `Unk_Slot7` | - | `virtual void Unk_Slot7()` |
| 8 | own | `Unk_Slot8` | - | `virtual void Unk_Slot8()` |
| 9 | own | `Unk_Slot9` | - | `virtual void Unk_Slot9()` |
| 10 | own | `Unk_Slot10` | - | `virtual void Unk_Slot10()` |
| 11 | own | `Unk_Slot11` | - | `virtual void Unk_Slot11()` |
| 12 | own | `Unk_Slot12` | - | `virtual void Unk_Slot12()` |
| 13 | own | `Unk_Slot13` | - | `virtual void Unk_Slot13()` |
| 14 | own | `Unk_Slot14` | - | `virtual void Unk_Slot14()` |
| 15 | own | `Unk_Slot15` | - | `virtual void Unk_Slot15()` |
| 16 | own | `Unk_Slot16` | - | `virtual void Unk_Slot16()` |
| 17 | own | `Unk_Slot17` | - | `virtual void Unk_Slot17()` |
| 18 | own | `Unk_Slot18` | - | `virtual void Unk_Slot18()` |
| 19 | own | `Unk_Slot19` | - | `virtual void Unk_Slot19()` |
| 20 | own | `Unk_Slot20` | - | `virtual void Unk_Slot20()` |
| 21 | own | `Unk_Slot21` | - | `virtual void Unk_Slot21()` |
| 22 | own | `Unk_Slot22` | - | `virtual void Unk_Slot22()` |
| 23 | own | `Unk_Slot23` | - | `virtual void Unk_Slot23()` |
| 24 | own | `Unk_Slot24` | - | `virtual void Unk_Slot24()` |
| 25 | own | `Unk_Slot25` | - | `virtual void Unk_Slot25()` |
| 26 | own | `Unk_Slot26` | - | `virtual void Unk_Slot26()` |
| 27 | own | `Unk_Slot27` | - | `virtual void Unk_Slot27()` |
| 28 | own | `Unk_Slot28` | - | `virtual void Unk_Slot28()` |
| 29 | own | `Unk_Slot29` | - | `virtual void Unk_Slot29()` |
| 30 | own | `Unk_Slot30` | - | `virtual void Unk_Slot30()` |
| 31 | own | `Unk_Slot31` | - | `virtual void Unk_Slot31()` |
| 32 | own | `Unk_Slot32` | - | `virtual void Unk_Slot32()` |
| 33 | own | `Unk_Slot33` | - | `virtual void Unk_Slot33()` |
| 34 | own | `Unk_Slot34` | - | `virtual void Unk_Slot34()` |
| 35 | own | `Unk_Slot35` | - | `virtual void Unk_Slot35()` |
| 36 | own | `Unk_Slot36` | - | `virtual void Unk_Slot36()` |
| 37 | own | `Unk_Slot37` | - | `virtual void Unk_Slot37()` |
| 38 | own | `Unk_Slot38` | - | `virtual void Unk_Slot38()` |
| 39 | own | `Unk_Slot39` | - | `virtual void Unk_Slot39()` |
| 40 | own | `Unk_Slot40` | - | `virtual void Unk_Slot40()` |
| 41 | own | `Unk_Slot41` | - | `virtual void Unk_Slot41()` |
| 42 | own | `Unk_Slot42` | - | `virtual void Unk_Slot42()` |
| 43 | own | `Unk_Slot43` | - | `virtual void Unk_Slot43()` |
| 44 | own | `Unk_Slot44` | - | `virtual void Unk_Slot44()` |
| 45 | own | `Unk_Slot45` | - | `virtual void Unk_Slot45()` |
| 46 | own | `Unk_Slot46` | - | `virtual void Unk_Slot46()` |
| 47 | own | `Unk_Slot47` | - | `virtual void Unk_Slot47()` |
| 48 | own | `Unk_Slot48` | - | `virtual void Unk_Slot48()` |
| 49 | own | `Unk_Slot49` | - | `virtual void Unk_Slot49()` |
| 50 | own | `Unk_Slot50` | - | `virtual void Unk_Slot50()` |
| 51 | own | `Unk_Slot51` | - | `virtual void Unk_Slot51()` |
| 52 | own | `Unk_Slot52` | - | `virtual void Unk_Slot52()` |
| 53 | own | `Unk_Slot53` | - | `virtual void Unk_Slot53()` |
| 54 | own | `Unk_Slot54` | - | `virtual void Unk_Slot54()` |
| 55 | own | `Unk_Slot55` | - | `virtual void Unk_Slot55()` |
| 56 | own | `Unk_Slot56` | - | `virtual void Unk_Slot56()` |
| 57 | own | `Unk_Slot57` | - | `virtual void Unk_Slot57()` |
| 58 | own | `Unk_Slot58` | - | `virtual void Unk_Slot58()` |
| 59 | own | `Unk_Slot59` | - | `virtual void Unk_Slot59()` |
| 60 | own | `Unk_Slot60` | - | `virtual void Unk_Slot60()` |
| 61 | own | `Unk_Slot61` | - | `virtual void Unk_Slot61()` |
| 62 | own | `Unk_Slot62` | - | `virtual void Unk_Slot62()` |
| 63 | own | `Unk_Slot63` | - | `virtual void Unk_Slot63()` |
| 64 | own | `Unk_Slot64` | - | `virtual void Unk_Slot64()` |
| 65 | own | `Unk_Slot65` | - | `virtual void Unk_Slot65()` |
| 66 | own | `Unk_Slot66` | - | `virtual void Unk_Slot66()` |
| 67 | own | `Unk_Slot67` | - | `virtual void Unk_Slot67()` |
| 68 | own | `Unk_Slot68` | - | `virtual void Unk_Slot68()` |
| 69 | own | `Unk_Slot69` | - | `virtual void Unk_Slot69()` |
| 70 | own | `Unk_Slot70` | - | `virtual void Unk_Slot70()` |
| 71 | own | `Unk_Slot71` | - | `virtual void Unk_Slot71()` |
| 72 | own | `Unk_Slot72` | - | `virtual void Unk_Slot72()` |
| 73 | own | `Unk_Slot73` | - | `virtual void Unk_Slot73()` |
| 74 | own | `Unk_Slot74` | - | `virtual void Unk_Slot74()` |
| 75 | own | `Unk_Slot75` | - | `virtual void Unk_Slot75()` |
| 76 | own | `Unk_Slot76` | - | `virtual void Unk_Slot76()` |
| 77 | own | `Unk_Slot77` | - | `virtual void Unk_Slot77()` |
| 78 | own | `vfunc_78` | - | `virtual unsigned short vfunc_78()` |
| 79 | own | `Unk_Slot79` | - | `virtual void Unk_Slot79()` |
| 80 | own | `Unk_Slot80` | - | `virtual void Unk_Slot80()` |
| 81 | own | `Unk_Slot81` | - | `virtual void Unk_Slot81()` |
| 82 | own | `Unk_Slot82` | - | `virtual void Unk_Slot82()` |
| 83 | own | `Unk_Slot83` | - | `virtual void Unk_Slot83()` |
| 84 | own | `Unk_Slot84` | - | `virtual void Unk_Slot84()` |
| 85 | own | `Unk_Slot85` | - | `virtual void Unk_Slot85()` |
| 86 | own | `Unk_Slot86` | - | `virtual void Unk_Slot86()` |
| 87 | own | `Unk_Slot87` | - | `virtual void Unk_Slot87()` |
| 88 | own | `Unk_Slot88` | - | `virtual void Unk_Slot88()` |
| 89 | own | `Unk_Slot89` | - | `virtual void Unk_Slot89()` |
| 90 | own | `Unk_Slot90` | - | `virtual void Unk_Slot90()` |
| 91 | own | `Unk_Slot91` | - | `virtual void Unk_Slot91()` |
| 92 | own | `Unk_Slot92` | - | `virtual void Unk_Slot92()` |
| 93 | own | `Unk_Slot93` | - | `virtual void Unk_Slot93()` |
| 94 | own | `Unk_Slot94` | - | `virtual void Unk_Slot94()` |
| 95 | own | `Unk_Slot95` | - | `virtual void Unk_Slot95()` |
| 96 | own | `Unk_Slot96` | - | `virtual void Unk_Slot96()` |
| 97 | own | `Unk_Slot97` | - | `virtual void Unk_Slot97()` |
| 98 | own | `Unk_Slot98` | - | `virtual void Unk_Slot98()` |
| 99 | own | `Unk_Slot99` | - | `virtual void Unk_Slot99()` |
| 100 | own | `Unk_Slot100` | - | `virtual void Unk_Slot100()` |
| 101 | own | `Unk_Slot101` | - | `virtual void Unk_Slot101()` |
| 102 | own | `Unk_Slot102` | - | `virtual void Unk_Slot102()` |
| 103 | own | `Unk_Slot103` | - | `virtual void Unk_Slot103()` |
| 104 | own | `Unk_Slot104` | - | `virtual void Unk_Slot104()` |
| 105 | own | `Unk_Slot105` | - | `virtual void Unk_Slot105()` |
| 106 | own | `Unk_Slot106` | - | `virtual void Unk_Slot106()` |
| 107 | own | `Unk_Slot107` | - | `virtual void Unk_Slot107()` |
| 108 | own | `Unk_Slot108` | - | `virtual void Unk_Slot108()` |
| 109 | own | `Unk_Slot109` | - | `virtual void Unk_Slot109()` |
| 110 | own | `Unk_Slot110` | - | `virtual void Unk_Slot110()` |
| 111 | own | `Unk_Slot111` | - | `virtual void Unk_Slot111()` |
| 112 | own | `Unk_Slot112` | - | `virtual void Unk_Slot112()` |
| 113 | own | `Unk_Slot113` | - | `virtual void Unk_Slot113()` |
| 114 | own | `Unk_Slot114` | - | `virtual void Unk_Slot114()` |
| 115 | own | `Unk_Slot115` | - | `virtual void Unk_Slot115()` |
| 116 | own | `Unk_Slot116` | - | `virtual void Unk_Slot116()` |
| 117 | own | `Unk_Slot117` | - | `virtual void Unk_Slot117()` |
| 118 | own | `Unk_Slot118` | - | `virtual void Unk_Slot118()` |
| 119 | own | `Unk_Slot119` | - | `virtual void Unk_Slot119()` |
| 120 | own | `Unk_Slot120` | - | `virtual void Unk_Slot120()` |
| 121 | own | `Unk_Slot121` | - | `virtual void Unk_Slot121()` |
| 122 | own | `Unk_Slot122` | - | `virtual void Unk_Slot122()` |
| 123 | own | `Unk_Slot123` | - | `virtual void Unk_Slot123()` |
| 124 | own | `Unk_Slot124` | - | `virtual void Unk_Slot124()` |
| 125 | own | `Unk_Slot125` | - | `virtual void Unk_Slot125()` |
| 126 | own | `Unk_Slot126` | - | `virtual void Unk_Slot126()` |
| 127 | own | `Unk_Slot127` | - | `virtual void Unk_Slot127()` |
| 128 | own | `Unk_Slot128` | - | `virtual void Unk_Slot128()` |
| 129 | own | `Unk_Slot129` | - | `virtual void Unk_Slot129()` |
| 130 | own | `Unk_Slot130` | - | `virtual void Unk_Slot130()` |
| 131 | own | `Unk_Slot131` | - | `virtual void Unk_Slot131()` |
| 132 | own | `Unk_Slot132` | - | `virtual void Unk_Slot132()` |
| 133 | own | `Unk_Slot133` | - | `virtual void Unk_Slot133()` |
| 134 | own | `Unk_Slot134` | - | `virtual void Unk_Slot134()` |
| 135 | own | `Unk_Slot135` | - | `virtual void Unk_Slot135()` |
| 136 | own | `Unk_Slot136` | - | `virtual void Unk_Slot136()` |
| 137 | own | `Unk_Slot137` | - | `virtual void Unk_Slot137()` |
| 138 | own | `Unk_Slot138` | - | `virtual void Unk_Slot138()` |
| 139 | own | `Unk_Slot139` | - | `virtual void Unk_Slot139()` |
| 140 | own | `Unk_Slot140` | - | `virtual void Unk_Slot140()` |
| 141 | own | `vfunc_141` | - | `virtual int vfunc_141()` |

## Unk_StatActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uistatcontroldialog.cpp:35` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_StateArg22

**class** · size 0xb8 (pin) · bases `CPtred` (source) · vftable `0x142d97a28` · source `src/ms2/client/ms2/statemanager.h:36` · status partial

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nState` | state id |
| +0x1c | `int` | `m_nSub` | sub state id |
| +0x20 | `efd::Point3` | `m_pos20` | position |
| +0x2c | `efd::Point3` | `m_dir2c` | direction |
| +0x38 | `unsigned char` | `m_nDirFlags` | m_vel3c x/y packed as -1/0/1 (bits<br>0-1, 2-3), 0x80 = sent as floats |
| +0x3c | `efd::Point3` | `m_vel3c` | velocity (actor slot 22) |
| +0x48 | `efd::Point3` | `m_pos48` |  |
| +0x54 | `int` | `m_n54` |  |
| +0x58 | `float` | `m_f58` | (PCBase +0x934) |
| +0x5c | `float` | `m_fTime` | remaining time of the request |
| +0x60 | `Unk_PartyBits` | `m_optional` | which of the optional fields below<br>are sent |
| +0x64 | `int` | `m_n64` | (bit 0) |
| +0x68 | `int` | `m_n68` | (bit 1) |
| +0x6c | `unsigned short` | `m_n6c` | (bit 2) |
| +0x70 | `CStringA` | `m_str70` | (bit 3) |
| +0x78 | `efd::Point3` | `m_pos78` | (bit 4) |
| +0x88 | `CStringA` | `m_str88` | object name (bit 4) |
| +0x90 | `int` | `m_n90` | (bit 5) |
| +0x98 | `CStringA` | `m_str98` | (bit 5) |
| +0xa0 | `int` | `m_nA0` | (0x7fffffff = unset) |
| +0xa4 | `float` | `m_fA4` |  |
| +0xa8 | `int` | `m_nA8` | already-fired flag |
| +0xac | `int` | `m_nAC` | server tick (Ridee::FUN_141706650) |
| +0xb0 | `void*` | `m_pB0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Unk_StateArg22` | `0x1408353e0` | `virtual ~Unk_StateArg22(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(`<br>`COutputStream& kOut)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2(`<br>`CInPacket& kIn)` |

Vftable symbol(s): `??_7Unk_StateArg22@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubecraft_1.cpp:257`, `src/ms2/client/ms2/statedatagrabtarget.cpp:36`, `src/ms2/client/ms2/stateemotionidle.cpp:73`, `src/ms2/client/ms2/stateobserver.cpp:70`, `src/ms2/placeholder/stateweddingemotion.h:50`

## Unk_StateArg29

**class** · size unknown · bases `CItem` (source) · vftable unknown · source `src/ms2/client/ms2/scenestategame.cpp:10998` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

*Other unit-local views:* `src/ms2/client/ms2/stateidle.cpp:49`, `src/ms2/client/ms2/stateswim.cpp:73`

## Unk_StateDataArgDance

**class** · size unknown · bases `Unk_StateDataArg` (source) · vftable unknown · source `src/ms2/client/ms2/state.cpp:164` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nB8` |  |
| - | `bool` | `m_bBC` |  |
| +0xc0 | `CStringA` | `m_strC0` |  |

## Unk_StateDataArgRps

**class** · size unknown · bases `Unk_StateDataArg` (source) · vftable unknown · source `src/ms2/client/ms2/state.cpp:155` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nB8` |  |
| - | `int` | `m_nBC` |  |
| - | `int` | `m_nC0` |  |
| +0xc8 | `CStringW` | `m_strC8` |  |

## Unk_StateEffectIdList

**class** · size unknown · bases `std::list<unsigned>` (source) · vftable unknown · source `src/ms2/client/ms2/stateeffectmgr.h:32` · status partial

flags: placeholder-name, size-unknown, no-fields

## Unk_StatusFlag

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/gameoptionstatus.h:43` · status partial

flags: placeholder-name, size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `bool` | `m_b` | (default 0) |

## Unk_StatusState

**struct** · size 0x1c (pin) · vftable unknown · source `src/ms2/client/ms2/gameoptionstatus.h:7` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `short` | `m_pad16` |  |
| +0x18 | `int` | `m_n18` | (default 0) |

## Unk_StatusTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statuseffectparam.cpp:80` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_pad_00` |  |
| - | `void*` | `m_pad_08` |  |
| +0x10 | `void*` | `m_hNode` |  |

## Unk_StBagCtl

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uistatuseventlistener.cpp:114` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11(void* p)` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(void* p)` |

## Unk_StCandList

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uistatuseventlistener.cpp:189` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x40]` |  |

## Unk_StConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/state.cpp:227` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0[0x1a80]` |  |
| +0x1a80 | `Unk_StCfgValue` | `m_climbOverShake` |  |
| - | `char` | `m_pad_1[0x28c0 - 0x1a81]` |  |
| +0x28c0 | `Unk_StCfgValue` | `m_climbSpeedV` |  |
| - | `char` | `m_pad_2[0x2918 - 0x28c1]` |  |
| +0x2918 | `Unk_StCfgValue` | `m_climbSpeedH` |  |

## Unk_StEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uisystemtext.cpp:120` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_StepProfiler

**class** · size 0x58 (pin) · vftable unknown · source `src/ms2/client/ms2/ms2.h:92` · status full

flags: placeholder-name

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CLockCriticalSection` | `m_lock` |  |
| +0x30 | `CString` | `m_strName` |  |
| +0x38 | `CString` | `m_strStep` |  |
| +0x40 | `unsigned int` | `m_uiStepStart` |  |
| +0x44 | `unsigned int` | `m_uiStart` |  |
| +0x48 | `int` | `m_nStep` |  |
| +0x50 | `void*` | `m_pListener` |  |

## Unk_StFmtArg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/stringtable.cpp:979` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned long long` | `m_a` |  |
| - | `unsigned long long` | `m_b` |  |

*Other unit-local views:* `src/ms2/client/ms2/uiservice.cpp:3253`

## Unk_StInput

**class** · size unknown · bases `ASDisplayObject` (source) · vftable unknown · source `src/ms2/client/ms2/uistatuseventlistener.cpp:127` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `s6` | - | `virtual void s6()` |
| 1 | own | `s7` | - | `virtual void s7()` |
| 2 | own | `s8` | - | `virtual void s8()` |
| 3 | own | `s9` | - | `virtual void s9()` |
| 4 | own | `s10` | - | `virtual void s10()` |
| 5 | own | `s11` | - | `virtual void s11()` |
| 6 | own | `s12` | - | `virtual void s12()` |
| 7 | own | `s13` | - | `virtual void s13()` |
| 8 | own | `s14` | - | `virtual void s14()` |
| 9 | own | `s15` | - | `virtual void s15()` |
| 10 | own | `s16` | - | `virtual void s16()` |
| 11 | own | `s17` | - | `virtual void s17()` |
| 12 | own | `s18` | - | `virtual void s18()` |
| 13 | own | `s19` | - | `virtual void s19()` |
| 14 | own | `s20` | - | `virtual void s20()` |
| 15 | own | `s21` | - | `virtual void s21()` |
| 16 | own | `s22` | - | `virtual void s22()` |
| 17 | own | `s23` | - | `virtual void s23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24(bool bFocus)` |

## Unk_StInputState

**class** · size unknown · bases `CInputKeyHandler` (source) · vftable unknown · source `src/ms2/client/ms2/uistatuseventlistener.cpp:154` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_StoreEvents

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/store.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0() = 0` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2() = 0` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3() = 0` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4() = 0` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5() = 0` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6() = 0` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7() = 0` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(CItem* pItem) = 0` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(CItem* pItem) = 0` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10(CItem* pItem) = 0` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11() = 0` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12() = 0` |

## Unk_StoreUIMgr

**struct** · size unknown · bases `CUIService` (source) · vftable unknown · source `src/ms2/client/ms2/store.cpp:30` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_StOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/state.cpp:353` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_ST_SLOTS` | - | `#define MS2_ST_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_ST_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(efd::`<br>`Point3 kVel)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 65 | own | `MS2_ST_SLOTS` | - | `MS2_ST_SLOTS(25, 26, 27, 28,`<br>`29) MS2_ST_SLOTS(30, 31, 32,`<br>`33, 34) MS2_ST_SLOTS(35, 36,`<br>`37, 38, 39) MS2_ST_SLOTS(40,`<br>`41, 42, 43, 44) MS2_ST_SLOTS(`<br>`45, 46, 47, 48, 49)`<br>`MS2_ST_SLOTS(50` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `#undef MS2_ST_SLOTS virtual`<br>`bool vfunc_68(efd::Point3`<br>`kMove, double fTime, int b,`<br>`unsigned c, int d)` |

## Unk_StPC

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/state.cpp:338` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_StPhysObj

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/state.cpp:273` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x20]` |  |
| +0x20 | `efd::SmartPointer<egf::Entity>` | `m_spEntity` |  |

## Unk_StPlayer

**class** · size unknown · bases `PC` (source) · vftable unknown · source `src/ms2/client/ms2/stringtable.cpp:672` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_STPResMgr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/ms2searchtexturepath.h:34` · status stub

flags: placeholder-name, size-unknown, no-fields

## Unk_StreamElementDesc

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/client/ms2/charactermeshmerger.cpp:695` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiFixedString` | `m_kSemantic` |  |
| - | `unsigned int` | `m_uiIndex` |  |
| - | `NiDataStreamElement::Format` | `m_eFormat` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_141073440_charactermeshmergercomdattail.cpp:155`, `src/ms2/unnamed/unit_1410799d0_charactermeshmergercomdattail2.cpp:29`

## Unk_StringArgFormatter

**class** · size 0x10 (pin) · bases `Unk_TextFormat` (source) · vftable unknown · source `src/ms2/client/ms2/string/stringidinterface.cpp:46` · status full

flags: placeholder-name, unit-local-view

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `m_strFormat` |  |
| +0x08 | `int` | `m_nCount` |  |
| +0x0c | `int` | `m_nPad` |  |

## Unk_StSpeedCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/state.cpp:369` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_f0` |  |
| - | `float` | `m_f4` |  |
| - | `float` | `m_f8` |  |

## Unk_StunSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/statestun.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 65 | own | `MS2_SS_SLOTS` | - | `#define MS2_SS_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_SS_SLOTS` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `virtual bool vfunc_68(efd::`<br>`Point3 kMove, double fTime, int`<br>`b, unsigned c, int d)` |

## Unk_SummonUid0

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/statesummon.cpp:161` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nUid` |  |

## Unk_SummonUid3

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/client/ms2/statesummon.cpp:162` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `__int64` | `m_nUid` |  |

## Unk_SwimConsts

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateswimdash.cpp:42` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x56a8]` |  |
| - | `Unk_SwimScale` | `m_scale` |  |

## Unk_SwimHitReport

**class** · size unknown · bases `GameObjectControllerHitReport` (source) · vftable unknown · source `src/ms2/client/ms2/stateswim.cpp:62` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SwimSkillTbl

**class** · size unknown · bases `CKeyTable` (source) · vftable unknown · source `src/ms2/client/ms2/stateswimdash.cpp:56` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_SwooshTarget

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/swoosheffectparam.cpp:182` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x10]` |  |
| +0x10 | `void*` | `m_hNode` |  |

## Unk_SwOwnerSlots

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/stateswim.cpp:46` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 20 | own | `MS2_SW_SLOTS` | - | `#define MS2_SW_SLOTS(a, b, c,`<br>`d, e) virtual void vfunc_##a(`<br>`); virtual void vfunc_##b();`<br>`virtual void vfunc_##c(); \`<br>`virtual void vfunc_##d();`<br>`virtual void vfunc_##e();`<br>`MS2_SW_SLOTS` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21()` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(efd::`<br>`Point3 kDir)` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()` |
| 65 | own | `MS2_SW_SLOTS` | - | `MS2_SW_SLOTS(25, 26, 27, 28,`<br>`29) MS2_SW_SLOTS(30, 31, 32,`<br>`33, 34) MS2_SW_SLOTS(35, 36,`<br>`37, 38, 39) MS2_SW_SLOTS(40,`<br>`41, 42, 43, 44) MS2_SW_SLOTS(`<br>`45, 46, 47, 48, 49)`<br>`MS2_SW_SLOTS(50` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()` |
| 68 | own | `vfunc_68` | `0x14166e100` | `#undef MS2_SW_SLOTS virtual`<br>`bool vfunc_68(efd::Point3`<br>`kMove, double fTime, int b,`<br>`unsigned c, int d)` |

## Unk_T14IBase

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail14.cpp:952` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `vptr` |  |

## Unk_T14ISystemService

**struct** · size unknown · bases `Unk_T14IBase` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail14.cpp:953` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_T14Service

**struct** · size unknown · bases `Unk_T14ISystemService` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail14.cpp:954` · status partial

flags: placeholder-name, unit-local-view, size-unknown

## Unk_TableExporter::_NpcInfo

**struct** · size unknown · namespace `Unk_TableExporter` · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:210` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nFieldId` |  |
| - | `D3DXVECTOR3` | `m_pos` | spawn position |
| - | `CStringW` | `m_strStart` | event start / end (gameEvent spawns) |
| - | `CStringW` | `m_strEnd` |  |

## Unk_TableExporter::PortalInfo

**struct** · size unknown · namespace `Unk_TableExporter` · vftable unknown · source `src/ms2/client/ms2/tableexporter.cpp:201` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `m_nId` |  |
| - | `unsigned int` | `m_nTargetField` |  |
| - | `unsigned int` | `m_nTargetPortal` |  |
| - | `int` | `m_nType` |  |

## Unk_TalkNpcData

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statetalk.cpp:49` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_00[0x8a]` |  |
| +0x8a | `unsigned char` | `m_bTalkable` |  |

## Unk_TalkUi

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mouseinteract.cpp:592` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[8]` |  |

## Unk_TamingActor

**class** · size unknown · bases `PCBase` (source) · vftable unknown · source `src/ms2/client/ms2/uitamingbar.cpp:51` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TamingCfg

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitamingbar.cpp:34` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_0000[0x2c8]` |  |
| - | `Unk_TamingCfgFloat` | `m_2c8` |  |
| - | `Unk_AdvCfgExp` | `m_8468` |  |

## Unk_TamingCfgFloat

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitamingbar.cpp:32` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0x58]` |  |

## Unk_TamingClip

**class** · size unknown · bases `ASMovieClip` (source) · vftable unknown · source `src/ms2/client/ms2/uitamingbar.cpp:20` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TamingEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uitamingbar.cpp:23` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TamingPlayer

**class** · size unknown · bases `GameObject` (source) · vftable unknown · source `src/ms2/client/ms2/uitamingbar.cpp:55` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TamingTamed

**class** · size unknown · bases `CPet` (source) · vftable unknown · source `src/ms2/client/ms2/uitamingbar.cpp:50` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_Target2DPose

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/client/ms2/target2dcameramode.h:11` · status full

flags: placeholder-name, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Vector3` | `m_rot` |  |
| - | `Vector3` | `m_pos` |  |

## Unk_TargetEnt

**class** · size unknown · bases `Unk_CameraTargetEntity` (source) · vftable unknown · source `src/ms2/client/ms2/localtargetcameramode.cpp:45` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20()` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(Vector3 pt)` |

## Unk_TargetRpg

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/localtargetcameramode.cpp:54` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual void vfunc_0()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13()` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | - | `virtual void vfunc_17()` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18()` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | - | `virtual Vector3 vfunc_20()` |

## Unk_TaxiEntRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/autofindtaxistation.cpp:41` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_p` |  |

## Unk_TaxiInfo

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/autofindtaxistation.cpp:96` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xb8]` |  |
| - | `int` | `m_nValue` |  |

## Unk_TaxiPtr

**class** · size 0x18 (comment) · vftable unknown · source `src/ms2/client/ms2/autofindtaxistation.cpp:52` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

*Other unit-local views:* `src/ms2/commonfiles/taximanager.cpp:41`

## Unk_TaxiReq

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statetaxicalldata.h:28` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_nTaxiId` |  |
| - | `int` | `m_nCost` |  |

## Unk_TcBstrHolder

**struct** · size 0x10 (comment) · vftable unknown · source `src/ms2/client/ms2/ms2clientplatformtencent.cpp:442` · status full

flags: placeholder-name, unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `BSTR` | `m_bstr` |  |
| - | `void*` | `m_8` |  |

## Unk_TcConstValue

**class** · size unknown · bases `Unk_SSGConstValue` (source) · vftable unknown · source `src/ms2/client/ms2/statetaxicalldata.cpp:67` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TcEntity

**class** · size unknown · bases `ASGameEntity` (source) · vftable unknown · source `src/ms2/client/ms2/uitalkcinematic.cpp:87` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | - | `virtual void vfunc_13(const CString&`<br>`strCall)` |

## Unk_TcInt

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitalkcinematic.cpp:778` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_n` |  |

## Unk_TcNpc

**class** · size unknown · bases `CNpc` (source) · vftable unknown · source `src/ms2/client/ms2/uitalkcinematic.cpp:166` · status partial

flags: placeholder-name, unit-local-view, size-unknown, no-fields

## Unk_TcOpt

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitalkcinematic.cpp:141` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[6]` |  |
| - | `unsigned char` | `m_6` |  |

## Unk_TcRot

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/statetaxicalldata.cpp:102` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float` | `m_af[9]` |  |

## Unk_TcSettings

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uitalkcinematic.cpp:132` · status partial

flags: placeholder-name, unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad[0xe0f8]` |  |

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

