# Recovered placeholders (src/ms2/placeholder) (C - T)

[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder) · 173 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CUgcViewerRidee

**class** · size 0x108 (pin) · bases `IUgcViewer` (source) · vftable `0x142f8ef40` · source `src/ms2/placeholder/cugcuploadctrl.h:111` · status partial

RTTI `CUgcViewerRidee` · TD `0x143a97c48` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcViewer` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcItemRidee` | `m_item` |  |
| +0x68 | `CUgcItemIconPC` | `m_icon` |  |
| +0x100 | `char` | `m_pad_100[8]` | (never written; the sized delete<br>frees 0x108) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcViewerRidee` | `0x1418a2830` | `virtual ~CUgcViewerRidee(`<br>`)` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`MS2Ptr<CUploadFile>`<br>`spFile)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(`<br>`COutPacket& packet)` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(`<br>`MS2Ptr<IUgcProxy>`<br>`spProxy, int nKind)` |
| 10 | own | `vfunc_10` | - | `virtual __int64 vfunc_10(`<br>`)` |
| 11 | own | `vfunc_11` | - | `virtual CString vfunc_11(`<br>`)` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(`<br>`__int64 itemUid)` |

### Vftable `0x142f8ef40` · subobject +0x0 · 13 slots

COL `0x1432bca98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a6fe0` | `CUgcViewerRidee::~CUgcViewerRidee` | yes |
| 1 | `0x1418a71e0` | `IUgcViewer::vfunc_1` | yes |
| 2 | `0x1418a2880` | `CUgcViewerRidee::vfunc_2` | yes |
| 3 | `0x1418a2a80` | `CUgcViewerRidee::vfunc_3` | yes |
| 4 | `0x1418a2ca0` | `CUgcViewerRidee::vfunc_4` | yes |
| 5 | `0x1418a2d50` | `CUgcViewerRidee::vfunc_5` | yes |
| 6 | `0x1418a2e10` | `CUgcViewerRidee::vfunc_6` | yes |
| 7 | `0x1418a71b0` | `IUgcViewer::vfunc_7` | yes |
| 8 | `0x1418a2e50` | `CUgcViewerRidee::vfunc_8` | yes |
| 9 | `0x1418a7180` | `IUgcViewer::vfunc_9` | yes |
| 10 | `0x1418a7150` | `CUgcViewerRidee::vfunc_10` | yes |
| 11 | `0x1418a2d60` | `CUgcViewerRidee::vfunc_11` | yes |
| 12 | `0x1418a2f90` | `CUgcViewerRidee::vfunc_12` | yes |

Vftable symbol(s): `??_7CUgcViewerRidee@@6B@`

## CUgcViewerWeddingProfile

**class** · size 0x60 (pin) · bases `IUgcViewer` (source) · vftable `0x142f8edd8` · source `src/ms2/placeholder/cugcuploadctrl.h:155` · status partial

RTTI `CUgcViewerWeddingProfile` · TD `0x143a97f88` · 1 RTTI vftables, 14 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IUgcViewer` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CUgcUserProxy` | `m_user` |  |
| +0x58 | `int` | `m_bRefreshed` |  |
| - | `char` | `m_pad_5c[0x60 - 0x5c]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUgcViewerWeddingProfile` | `0x1418a1670` | `virtual`<br>`~CUgcViewerWeddingProfile(`<br>`)` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(`<br>`MS2Ptr<CUploadFile>`<br>`spFile)` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5(`<br>`)` |
| 9 | own | `vfunc_9` | - | `virtual int vfunc_9(`<br>`)` |
| 10 | own | `vfunc_10` | - | `virtual __int64`<br>`vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual CString`<br>`vfunc_11()` |
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(`<br>`MS2Ptr<IUgcProxy>`<br>`spProxy)` |

### Vftable `0x142f8edd8` · subobject +0x0 · 14 slots

COL `0x1432bc900` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a7020` | `CUgcViewerWeddingProfile::`<br>`~CUgcViewerWeddingProfile` | yes |
| 1 | `0x1418a71e0` | `IUgcViewer::vfunc_1` | yes |
| 2 | `0x1418a70a0` | `IUgcViewer::vfunc_2` | yes |
| 3 | `0x1418a16b0` | `CUgcViewerWeddingProfile::vfunc_3` | yes |
| 4 | `0x1418a1970` | `CUgcViewerWeddingProfile::vfunc_4` | yes |
| 5 | `0x1418a19b0` | `CUgcViewerWeddingProfile::vfunc_5` | yes |
| 6 | `0x1418a71a0` | `IUgcViewer::vfunc_6` | yes |
| 7 | `0x1418a71b0` | `IUgcViewer::vfunc_7` | yes |
| 8 | `0x1418a70b0` | `IUgcViewer::vfunc_8` | yes |
| 9 | `0x1418a1b30` | `CUgcViewerWeddingProfile::vfunc_9` | yes |
| 10 | `0x1418a7160` | `CUgcViewerWeddingProfile::vfunc_10` | yes |
| 11 | `0x1418a19d0` | `CUgcViewerWeddingProfile::vfunc_11` | yes |
| 12 | `0x1418a71c0` | `IUgcViewer::vfunc_12` | yes |
| 13 | `0x1418a1a70` | `CUgcViewerWeddingProfile::vfunc_13` | yes |

Vftable symbol(s): `??_7CUgcViewerWeddingProfile@@6B@`

## CUserEventManager

**class** · size 0x450 (pin) · bases `TSingleton<CUserEventManager>` (source) · vftable `0x142da4110` · source `src/ms2/placeholder/cusereventmanager.h:19` · status partial

RTTI `CUserEventManager` · TD `0x143a67580` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // cusereventmanager.h - CUserEventManager (RTTI .?AVCUserEventManager@@, 0x450 bytes, TSingleton<CUserEventManager> at

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CUserEventManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock38` |  |
| +0x38 | `ATL::CAtlMap<int, MS2Ptr<Context38> >` | `m_map38` |  |
| - | `CLockCriticalSection` | `m_lockB0` |  |
| +0xb0 | `ATL::CAtlMap<int, MS2Ptr<ContextB0> >` | `m_mapB0` |  |
| - | `CLockCriticalSection` | `m_lockMentoring` |  |
| +0x128 | `ATL::CAtlMap<int, MS2Ptr<`<br>`ContextMentoring> >` | `m_mentoring` |  |
| - | `CLockCriticalSection` | `m_lock1A0` |  |
| +0x1a0 | `ATL::CAtlMap<int, MS2Ptr<Context1A0>`<br>`>` | `m_map1A0` |  |
| - | `CLockCriticalSection` | `m_lock218` |  |
| +0x218 | `MS2Ptr<Context218>` | `m_ptr218` |  |
| - | `CLockCriticalSection` | `m_lock258` |  |
| +0x258 | `MS2Ptr<Context258>` | `m_ptr258` |  |
| - | `CLockCriticalSection` | `m_lock298` |  |
| +0x298 | `MS2Ptr<Context298>` | `m_ptr298` |  |
| - | `CLockCriticalSection` | `m_lock2D8` |  |
| +0x2d8 | `ATL::CAtlMap<int, MS2Ptr<Context2D8>`<br>`>` | `m_map2D8` |  |
| - | `CLockCriticalSection` | `m_lock350` |  |
| +0x350 | `ATL::CAtlMap<int, MS2Ptr<Context350>`<br>`>` | `m_map350` |  |
| - | `CLockCriticalSection` | `m_lock3C8` |  |
| +0x3c8 | `MS2Ptr<Context3C8>` | `m_ptr3C8` |  |
| - | `CLockCriticalSection` | `m_lockDTReward` |  |
| +0x408 | `ATL::CAtlMap<int, MS2Ptr<`<br>`CommonUserEvent::DTRewardEventContext>`<br>`>` | `m_dtRewards` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUserEventManager` | `0x1408d6e50` | `virtual`<br>`~CUserEventManager()` |

### Vftable `0x142da4110` · subobject +0x0 · 1 slots

COL `0x143250ed8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408d9920` | `CUserEventManager::~CUserEventManager` | yes |

Vftable symbol(s): `??_7CUserEventManager@@6B@`

*Nested types:* `Context38`, `ContextB0`, `ContextMentoring`, `Context1A0`, `Context218`, `Context258`, `Context298`, `Context2D8`, `Context350`, `Context3C8`

## CUserLimitGroup

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d15ac0` · source `src/ms2/placeholder/commonstructptred.h:39` · status full

RTTI `CUserLimitGroup` · TD `0x143a55558` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI CUserLimitGroup (ctor 0x140269440, dtor 0x1402694a0): the histories of one limit group by product id. The map

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_groupId` |  |
| +0x20 | `ATL::CRBMap<unsigned`<br>`__int64, TPtrValue<`<br>`HistoryList> >` | `m_histories` | (unsigned key:<br>CompareElementsOrdered<br>0x140212e20) |

### Vftable `0x142d15ac0` · subobject +0x0 · 1 slots

COL `0x143229448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027feb0` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7CUserLimitGroup@@6B@`

## CUserLimitHistory

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d15a98` · source `src/ms2/placeholder/commonstructptred.h:19` · status full

RTTI `CUserLimitHistory` · TD `0x143a55530` · 1 RTTI vftables, 4 slots · 4 recovered slots · flags: rtti-vftables

> // RTTI CUserLimitHistory (vftable 0x142d15a98, 4 slots: ??_G, Reset 0x1402691b0, Write 0x140269220, Read 0x1402692f0;

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_accountId` |  |
| +0x20 | `__int64` | `m_characterId` |  |
| +0x28 | `__int64` | `m_28` |  |
| +0x30 | `int` | `m_type` |  |
| +0x38 | `__int64` | `m_productId` | the CUserLimitGroup map key |
| +0x40 | `int` | `m_count` |  |
| +0x48 | `__int64` | `m_expireTime` | (0x1402694f0 drops expired records) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Reset` | - | `virtual void Reset()` |
| 1 | own | `Write` | - | `virtual void Write(COutputStream* pOut)` |
| 2 | own | `Read` | - | `virtual void Read(CInPacket& in)` |

### Vftable `0x142d15a98` · subobject +0x0 · 4 slots

COL `0x1432293c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14027fef0` | `Unk_ScalarDeletingDtor` | - |
| 1 | `0x1402691b0` | `CUserLimitHistory::Initialize` | - |
| 2 | `0x140269220` | `CUserLimitHistory::Serialize` | - |
| 3 | `0x1402692f0` | `CUserLimitHistory::Deserialize` | - |

Vftable symbol(s): `??_7CUserLimitHistory@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140269160_userlimithistory.cpp:15`

## CUserMaidManager

**class** · size 0x38 (pin) · bases `TSingleton<CUserMaidManager>` (source) · vftable `0x142ecfb18` · source `src/ms2/placeholder/cusermaidmanager.h:17` · status partial

RTTI `CUserMaidManager` · TD `0x143a853a0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // cusermaidmanager.h - PLACEHOLDER for CUserMaidManager (RTTI .?AVCUserMaidManager@@, 0x38 bytes). NOT an original

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`CUserMaidManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `MaidMap` | `m_mapMaid` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUserMaidManager` | - | `virtual ~CUserMaidManager()` |

### Vftable `0x142ecfb18` · subobject +0x0 · 1 slots

COL `0x14328e648` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14127f490` | `CUserMaidManager::~CUserMaidManager` | yes |

Vftable symbol(s): `??_7CUserMaidManager@@6B@`

## CUserPlayInfoProxy

**class** · size 0x1a0 (pin) · bases `CPtred` (source) · vftable `0x142da6410` · source `src/ms2/placeholder/cuserplayinfoproxy.h:50` · status partial

RTTI `CUserPlayInfoProxy` · TD `0x143a676d8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd8 | `UserPlayCommonInfoData m_18,` | `m_d8` |  |
| +0x198 | `__int64` | `m_198` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CUserPlayInfoProxy` | - | `virtual ~CUserPlayInfoProxy(`<br>`) = default` |

### Vftable `0x142da6410` · subobject +0x0 · 1 slots

COL `0x1432512f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408f2af0` | `CUserPlayInfoProxy::~CUserPlayInfoProxy` | yes |

Vftable symbol(s): `??_7CUserPlayInfoProxy@@6B@`

## CValidData

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/cvaliddata.h:6` · status partial

RTTI `V?$CValidData::V<T>` · flags: size-unknown, no-fields

> // cvaliddata.h - CValidData<T> (RTTI .?AV?$CValidData@V<T>@@, 8 bytes: a vftable with the virtual dtor only).

## CWebBrowserService

**class** · size 0x120 (pin) · bases `efd::ISystemService`, `TSingleton<CWebBrowserService>` (source) · vftable `0x142ff5410` (base subobject) · source `src/ms2/placeholder/cwebbrowserservice.h:45` · status partial

RTTI `CWebBrowserService` · TD `0x143a9e6b0` · 2 RTTI vftables, 17 slots · flags: vtable-base-only, rtti-vftables

> // cwebbrowserservice.h - CWebBrowserService (RTTI .?AVCWebBrowserService@@, 0x120 bytes). NOT an original header (the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `TSingleton<class`<br>`CWebBrowserService>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `HINSTANCE` | `m_hInstance` |  |
| +0x30 | `ATL::CAtlArray<ATL::`<br>`CAtlRegExp<>*>` | `m_aAllowedURLs` |  |
| +0x50 | `CefRefPtr<`<br>`COffscreenWebBrowser>` | `m_aBrowsers[kMaxBrowsers]` |  |
| +0x88 | `std::queue<`<br>`Unk_WebBrowserMessage>` | `m_messages` |  |
| +0xb0 | `CLockCriticalSection` | `m_messageLock` |  |
| +0xe0 | `CefRefPtr<CefV8Context>` | `m_tokenContext` |  |
| +0xe8 | `CefRefPtr<CefV8Value>` | `m_tokenCallback` |  |
| +0xf0 | `CLockCriticalSection` | `m_tokenLock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CWebBrowserService` | `0x141b77aa0` | `virtual`<br>`~CWebBrowserService()` |

### Vftable `0x142ff5410` · subobject +0x0 · 16 slots

COL `0x1432cba48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b7c400` | `CWebBrowserService::DeleteThis` | - |
| 1 | `0x141b7ca60` | `CWebBrowserService::IncRefCount` | - |
| 2 | `0x141b7c3c0` | `CWebBrowserService::DecRefCount` | - |
| 3 | `0x141b7c700` | `CWebBrowserService::GetRefCount` | - |
| 4 | `0x141b80260` | `CWebBrowserService::TypeCast` | - |
| 5 | `0x141b80210` | `CWebBrowserService::TypeCast` | - |
| 6 | `0x141b7c670` | `CWebBrowserService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141b7be50` | `CWebBrowserService::~CWebBrowserService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x141b79190` | `CWebBrowserService::OnPreInit` | - |
| 12 | `0x141b791b0` | `CWebBrowserService::OnInit` | - |
| 13 | `0x141b791d0` | `CWebBrowserService::OnTick` | - |
| 14 | `0x141b79420` | `CWebBrowserService::OnShutdown` | - |
| 15 | `0x141b794c0` | `CWebBrowserService::GetDisplayName` | - |

### Vftable `0x142ff5498` · subobject +0x18 · 1 slots

COL `0x1432cbb58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b7bc78` | `CWebBrowserService::~CWebBrowserService` | yes |

Vftable symbol(s): `??_7CWebBrowserService@@6BISystemService@efd@@@`, `??_7CWebBrowserService@@6B?$TSingleton@VCWebBrowserService@@@@@`

## CWeddingMission

**class** · size 0x78 (pin) · bases `CQuest` (source) · vftable `0x142e30bf8` (base subobject) · source `src/ms2/placeholder/questkinds.h:145` · status partial

RTTI `CWeddingMission` · TD `0x143a76608` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CQuest` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CWeddingMission` | `0x140d735c0` | `virtual ~CWeddingMission(`<br>`)` |

### Vftable `0x142e30bf8` · subobject +0x0 · 20 slots

COL `0x143270a80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d73880` | `CWeddingMission::~CWeddingMission` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x140d73960` | `CQuest::FUN_140d73960` | yes |
| 5 | `0x140d73950` | `CQuest::FUN_140d73950` | yes |
| 6 | `0x140d73970` | `CQuest::FUN_140d73970` | yes |
| 7 | `0x140d738e0` | `CQuest::FUN_140d738e0` | yes |
| 8 | `0x140d738c0` | `CQuest::FUN_140d738c0` | yes |
| 9 | `0x140d738d0` | `CQuest::FUN_140d738d0` | yes |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x140d73600` | `CWeddingMission::ShowRewards` | - |
| 15 | `0x140d73940` | `CWeddingMission::GetQuestType` | - |
| 16 | `0x1416c7960` | `CQuest::DecodeStart` | yes |
| 17 | `0x1416c7a60` | `CQuest::DecodeProgress` | yes |
| 18 | `0x1416c7bd0` | `CQuest::Complete` | yes |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142e30ca0` · subobject +0x18 · 11 slots

COL `0x143270b10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CWeddingMission@@6BCPtred@@@`, `??_7CWeddingMission@@6BCQuestCommon@@@`

## CWinHttpClient

**class** · size 0x210 (pin) · vftable unknown · source `src/ms2/placeholder/cwinhttpclient.h:14` · status full

RTTI `name`

> // cwinhttpclient.h - CWinHttpClient (RTTI name; TPtredDummy<CWinHttpClient> 0x228 bytes, deleting dtor 0x140518120).

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `HINTERNET` | `m_sessionHandle` |  |
| +0x08 | `bool` | `m_requireValidSsl` |  |
| +0x10 | `std::wstring` | `m_requestURL` |  |
| +0x30 | `std::wstring` | `m_requestHost` |  |
| +0x50 | `std::wstring` | `m_responseHeader` |  |
| +0x70 | `std::wstring` | `m_responseContent` |  |
| +0x90 | `std::wstring` | `m_responseCharset` |  |
| +0xb0 | `BYTE*` | `m_pResponse` |  |
| +0xb8 | `unsigned int` | `m_responseByteCountReceived` |  |
| +0xbc | `unsigned int` | `m_responseByteCount` |  |
| +0xc0 | `std::wstring` | `m_responseCookies` |  |
| +0xe0 | `BYTE*` | `m_pDataToSend` |  |
| +0xe8 | `unsigned int` | `m_dataToSendSize` |  |
| +0xf0 | `std::wstring` | `m_additionalRequestCookies` |  |
| +0x110 | `std::wstring` | `m_additionalRequestHeaders` |  |
| +0x130 | `std::wstring` | `m_proxy` |  |
| +0x150 | `std::wstring` | `m_statusCode` |  |
| +0x170 | `std::wstring` | `m_userAgent` |  |
| +0x190 | `bool` | `m_bForceCharset` |  |
| +0x198 | `std::wstring` | `m_proxyUsername` |  |
| +0x1b8 | `std::wstring` | `m_proxyPassword` |  |
| +0x1d8 | `std::wstring` | `m_location` |  |
| +0x1f8 | `unsigned int` | `m_resolveTimeout` |  |
| +0x1fc | `unsigned int` | `m_connectTimeout` |  |
| +0x200 | `unsigned int` | `m_sendTimeout` |  |
| +0x204 | `unsigned int` | `m_receiveTimeout` |  |
| +0x208 | `DWORD` | `m_dwLastError` |  |

## CWorldQuest

**class** · size 0x80 (pin) · bases `CStoryQuest` (source) · vftable `0x142f7f108` (base subobject) · source `src/ms2/placeholder/questkinds.h:37` · status partial

RTTI `CWorldQuest` · TD `0x143a96c28` · 2 RTTI vftables, 31 slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CStoryQuest` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `CQuest` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CQuestCommon` | 24 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CWorldQuest` | - | `virtual ~CWorldQuest()` |

### Vftable `0x142f7f108` · subobject +0x0 · 20 slots

COL `0x1432b91b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418108f0` | `CWorldQuest::~CWorldQuest` | yes |
| 1 | `0x1416c6510` | `CQuest::Init` | yes |
| 2 | `0x1416c6610` | `CQuest::GetFlag` | yes |
| 3 | `0x1416c6b70` | `CQuest::GetTrackingState` | yes |
| 4 | `0x14180f5c0` | `CStoryQuest::FUN_140d73960` | - |
| 5 | `0x14180fa50` | `CStoryQuest::FUN_140d73950` | - |
| 6 | `0x14180fa70` | `CStoryQuest::FUN_140d73970` | - |
| 7 | `0x14180fbb0` | `CStoryQuest::FUN_140d738e0` | - |
| 8 | `0x14180fbe0` | `CStoryQuest::FUN_140d738c0` | - |
| 9 | `0x14180fc30` | `CStoryQuest::FUN_140d738d0` | - |
| 10 | `0x1416c6ec0` | `CQuest::ShowProgress` | yes |
| 11 | `0x1416c7130` | `CQuest::PlayAcceptSound` | yes |
| 12 | `0x1416c71d0` | `CQuest::PlayProgressSound` | yes |
| 13 | `0x1416c7270` | `CQuest::PlayRewardSound` | yes |
| 14 | `0x1416c7310` | `CQuest::ShowRewards` | yes |
| 15 | `0x141810980` | `CWorldQuest::GetQuestType` | - |
| 16 | `0x14180f0d0` | `CStoryQuest::DecodeStart` | - |
| 17 | `0x14180f290` | `CStoryQuest::DecodeProgress` | - |
| 18 | `0x14180f2c0` | `CStoryQuest::Complete` | - |
| 19 | `0x1416c7c40` | `CQuest::ShowExpired` | yes |

### Vftable `0x142f7f1b0` · subobject +0x18 · 11 slots

COL `0x1432b9248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416c6360` | `CQuest::GetData` | - |
| 1 | `0x1416c63b0` | `CQuest::IsComplete` | - |
| 2 | `0x1416c6470` | `CQuest::IsActive` | - |
| 3 | `0x1416c64b0` | `CQuest::IsRewarded` | - |
| 4 | `0x1416c64f0` | `CQuest::GetStartTime` | - |
| 5 | `0x1407441f0` | `CQuestCommon::FUN_1407441f0` | yes |
| 6 | `0x1416c6de0` | `CQuest::FUN_1407443e0` | - |
| 7 | `0x1416c6e80` | `CQuest::FUN_140744670` | - |
| 8 | `0x1407447c0` | `CQuestCommon::FUN_1407447c0` | yes |
| 9 | `0x1407448a0` | `CQuestCommon::FUN_1407448a0` | yes |
| 10 | `0x140744b90` | `CQuestCommon::FUN_140744b90` | yes |

Vftable symbol(s): `??_7CWorldQuest@@6BCPtred@@@`, `??_7CWorldQuest@@6BCQuestCommon@@@`

## CXmlData

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142daa300` · source `src/ms2/placeholder/cxmldata.h:16` · status partial

RTTI `CXmlData` · TD `0x143a67bb8` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // cxmldata.h - PLACEHOLDER for CXmlData (RTTI .?AVCXmlData@@, 0x60 bytes, base CPtred, vftable 0x142daa300).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~CXmlData` | `0x14092c2a0` | `virtual ~CXmlData()` |

### Vftable `0x142daa300` · subobject +0x0 · 1 slots

COL `0x1432521c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14092c780` | `CXmlData::~CXmlData` | yes |

Vftable symbol(s): `??_7CXmlData@@6B@`

## DataTable

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/datatable.h:17` · status partial

RTTI `V?$DataTable::VWebGuide` · flags: size-unknown

> // datatable.h - DataTable<T> (RTTI .?AV?$DataTable@VWebGuide@@@@, .?AV?$DataTable@VPCActionGroup@@@@), the generic xml

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `CLockCriticalSection` | `m_lock` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Add` | - | `virtual void Add(MS2Ptr<T> spRow) = 0` |
| 2 | own | `Create` | - | `virtual MS2Ptr<T> Create(Unk_140165cf0*`<br>`pNode) = 0` |

## DataTableBase

**class** · size unknown · bases `DataTable<T>` (source) · vftable unknown · source `src/ms2/placeholder/datatable.h:32` · status partial

flags: size-unknown, no-fields

## DataTableMap

**class** · size unknown · bases `DataTableBase<T>` (source) · vftable unknown · source `src/ms2/placeholder/datatablemap.h:13` · status partial

RTTI `V?$DataTableMap::VWebGuide` · flags: size-unknown

> // datatablemap.h - DataTableMap<T, K, KTraits> (RTTI .?AV?$DataTableMap@VWebGuide@@V?$CStringT@D...@ATL@@V?$CStringElementTraits@...@3@@@):

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `RowMap` | `m_map` |  |

## DelegateImpl

**class** · size unknown · bases `DelegateImplBase` (source) · vftable `0x142ec0458` · source `src/ms2/placeholder/delegate.h:178` · status partial

flags: vtable-slots-unknown, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `F` | `m_f` |  |

*Other unit-local views:* `src/ms2/client/ms2/alphaanimation.h:33`, `src/ms2/client/ms2/tmarketbilldataparam.h:44`, `src/ms2/client/ms2/uiitemblueprintcreatedialog.cpp:5258`, `src/ms2/placeholder/delegate.h:31`, `src/ms2/placeholder/delegate.h:105`, `src/ms2/placeholder/delegate.h:242`

## DelegateLib::Delegate2

**class** · size unknown · bases `DelegateBase` (source) · namespace `DelegateLib` · vftable unknown · source `src/ms2/placeholder/delegatelib.h:30` · status partial

RTTI `names` · flags: size-unknown, no-fields

> // delegatelib.h - DelegateLib::DelegateBase / Delegate2<A1,A2,R> / DelegateMember2<C,A1,A2,R> (RTTI names): the small

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `operator` | - | `virtual R operator()(A1 a1, A2 a2) = 0` |

## DelegateLib::DelegateBase

**class** · size 0x8 (scan) · namespace `DelegateLib` · vftable `0x142d192f0` · source `src/ms2/placeholder/delegatelib.h:15` · status partial

RTTI `names` · TD `0x143a559a0` · 1 RTTI vftables, 4 slots · flags: no-fields, rtti-vftables

> // delegatelib.h - DelegateLib::DelegateBase / Delegate2<A1,A2,R> / DelegateMember2<C,A1,A2,R> (RTTI names): the small

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Clone` | - | `virtual DelegateBase* Clone() const = 0` |

### Vftable `0x142d192f0` · subobject +0x0 · 4 slots

COL `0x14322a0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1402a5ec0` | `DelegateBase::DelegateLib::~DelegateLib` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x1402a5b80` | `DelegateLib::9DelegateBase` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7DelegateBase@DelegateLib@@6B@`

## DelegateLib::DelegateMember2

**class** · size unknown · bases `Delegate2<A1, A2, R>` (source) · namespace `DelegateLib` · vftable unknown · source `src/ms2/placeholder/delegatelib.h:39` · status partial

RTTI `names` · flags: size-unknown

> // delegatelib.h - DelegateLib::DelegateBase / Delegate2<A1,A2,R> / DelegateMember2<C,A1,A2,R> (RTTI names): the small

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `C*` | `m_pObject` |  |
| +0x10 | `MemberFunc` | `m_pFunc` |  |

## DungeonRoomShutdownContext

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d28e00` · source `src/ms2/placeholder/dungeonroomshutdowncontext.h:16` · status full

RTTI `DungeonRoomShutdownContext` · TD `0x143a57268` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // dungeonroomshutdowncontext.h - PLACEHOLDER for DungeonRoomShutdownContext (RTTI .?AVDungeonRoomShutdownContext@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::set<unsigned>` | `m_roomIds` |  |
| +0x28 | `std::set<Unk_DungeonGroupType>` | `m_groups` |  |

### Vftable `0x142d28e00` · subobject +0x0 · 1 slots

COL `0x14322d188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140345b00` | `DungeonRoomShutdownContext::`<br>`~DungeonRoomShutdownContext` | - |

Vftable symbol(s): `??_7DungeonRoomShutdownContext@@6B@`

## ecrPhysX::PhysXPropMessage

**class** · size unknown · bases `efd::IMessage` (source) · namespace `ecrPhysX` · vftable unknown · source `src/ms2/placeholder/physxpropmessage.h:14` · status partial

TD `0x143a8a750` · flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `egf::EntityID` | `m_entityID` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Serialize` | - | `virtual void Serialize(efd::Archive&`<br>`ar)` |

## ecrPhysX::PropService

**class** · size unknown · namespace `ecrPhysX` · vftable unknown · source `src/ms2/placeholder/physxpropservice.h:15` · status partial

TD `0x143a8c9c0` · flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const efd::ClassID` | `CLASS_ID` |  |

## EditBrush

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142eb9100` · source `src/ms2/placeholder/editbrush.h:23` · status full

RTTI `EditBrush` · TD `0x143a831a0` · 1 RTTI vftables, 10 slots · 10 recovered slots · flags: rtti-vftables

> // editbrush.h - the deco-edit brush classes (RTTI EditBrush / PaintBrush / NoiseBrush). NOT an original header. Owning

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `NiColorA` | `m_kColor` |  |
| +0x28 | `Vector3` | `m_ptPos` |  |
| +0x34 | `efd::Point2` | `m_vUnused` |  |
| +0x40 | `Timer` | `m_timer` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~EditBrush` | - | `virtual ~EditBrush()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(float fRadius)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(float fDensity)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(efd::Point2 v)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(efd::Point2 v)` |

### Vftable `0x142eb9100` · subobject +0x0 · 10 slots

COL `0x143289d60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141198670` | `EditBrush::~EditBrush` | yes |
| 1 | `0x1411987b0` | `EditBrush::vfunc_1` | yes |
| 2 | `0x141197370` | `EditBrush::vfunc_2` | yes |
| 3 | `0x1411987c0` | `EditBrush::vfunc_3` | yes |
| 4 | `0x141198780` | `EditBrush::vfunc_4` | yes |
| 5 | `0x141198770` | `EditBrush::vfunc_5` | yes |
| 6 | `0x1411987e0` | `EditBrush::vfunc_6` | yes |
| 7 | `0x1411987d0` | `EditBrush::vfunc_7` | yes |
| 8 | `0x141198800` | `EditBrush::vfunc_8` | yes |
| 9 | `0x1411987f0` | `EditBrush::vfunc_9` | yes |

Vftable symbol(s): `??_7EditBrush@@6B@`

## egf::LuaBehaviorDebugger

**class** · size unknown · namespace `egf` · vftable unknown · source `src/ms2/placeholder/luabehaviordebugger.h:16` · status partial

RTTI `LuaBehaviorDebugger::egf` · flags: assumed-names, size-unknown, offsets-incomplete

> // luabehaviordebugger.h - PLACEHOLDER for egf::LuaBehaviorDebugger (RTTI .?AVLuaBehaviorDebugger@egf@@): the

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_opaque[0x18]` |  |
| +0x18 | `efd::map<efd::utf8string,`<br>`UserDataInterpreter*>` | `m_userDataInterpreters` |  |
| static | `efd::SmartPointer<`<br>`LuaBehaviorDebugger>` | `ms_spInstance` |  |

## egf::SchedulerLua

**class** · size 0x78 (pin) · bases `egf::ISchedulerScripting` (source) · namespace `egf` · vftable unknown · source `src/ms2/placeholder/schedulerlua.h:18` · status partial

RTTI `SchedulerLua::egf` · flags: assumed-names, no-fields

> // schedulerlua.h - PLACEHOLDER for egf::SchedulerLua (RTTI .?AVSchedulerLua@egf@@, 0x78 bytes): the Lua scripting

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SchedulerLua` | - | `virtual ~SchedulerLua()` |
| 1 | own | `GetLuaState` | - | `virtual lua_State*`<br>`GetLuaState() const` |
| 2 | own | `GetAssetLoadCategory` | - | `virtual efd::Category`<br>`GetAssetLoadCategory()`<br>`const` |
| 3 | own | `InitForScripting` | - | `virtual bool`<br>`InitForScripting(`<br>`Scheduler* pScheduler)` |
| 4 | own | `PreloadModule` | - | `virtual void PreloadModule(`<br>`const char* moduleName,`<br>`efd::Category callback =`<br>`efd::kCAT_INVALID)` |
| 5 | own | `ReloadModule` | - | `virtual bool ReloadModule(`<br>`const char* moduleName)` |
| 6 | own | `DoScriptBehavior` | - | `virtual bool`<br>`DoScriptBehavior(egf::`<br>`PendingBehavior*`<br>`pPendBehavior)` |
| 7 | own | `Shutdown` | - | `virtual void Shutdown()` |

## egmPhysXWhitebox::PhysXWhiteboxService

**class** · size 0x178 (pin) · bases `efd::ISystemService` (source) · namespace `egmPhysXWhitebox` · vftable unknown · source `src/ms2/placeholder/physxwhiteboxservice.h:15` · status partial

RTTI `PhysXWhiteboxService::` · flags: assumed-names, offsets-incomplete

> // physxwhiteboxservice.h - PLACEHOLDER for egmPhysXWhitebox::PhysXWhiteboxService (RTTI .?AVPhysXWhiteboxService@

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_1c[0x178 - 0x1c]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetDisplayName` | - | `virtual const char*`<br>`GetDisplayName() const` |

## EmptyParam

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/tfunctor.h:6` · status stub

flags: size-unknown, no-fields

## EquipColorInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142d61668` · source `src/ms2/placeholder/citemextradata.h:16` · status full

RTTI `EquipColorInfo` · TD `0x143a5e0a8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_aRgb[3]` |  |
| +0x24 | `int` | `m_n24` | palette colour id (-1) |
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `int` | `m_n2c` |  |

### Vftable `0x142d61668` · subobject +0x0 · 1 slots

COL `0x14323d110` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14059d070` | `EquipColorInfo::~EquipColorInfo` | - |

Vftable symbol(s): `??_7EquipColorInfo@@6B@`

## FittingDollPC

**class** · size 0x1300 (pin) · bases `PC` (source) · vftable `0x142ec2b60` (base subobject) · source `src/ms2/placeholder/fittingdollpc.h:544` · status full

RTTI `FittingDollPC` · TD `0x143a844a8` · 2 RTTI vftables, 153 slots · 147 recovered slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PC` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `PCBase` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int type, index,` | `unknown12e8` |  |
| - | `void*` | `unknown12f0` |  |
| +0x12f8 | `NiFixedString` | `parentName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FittingDollPC` | `0x14121b540` | `virtual ~FittingDollPC()` |
| 9 | own | `vfunc_9` | `0x14121c140` | `virtual void vfunc_9(void*`<br>`p)` |
| 10 | own | `vfunc_10` | `0x14121bec0` | `virtual int vfunc_10()` |
| 12 | own | `vfunc_12` | `0x14121bf10` | `virtual void vfunc_12()` |
| 19 | own | `vfunc_19` | `0x14121c1c0` | `virtual void vfunc_19(`<br>`efd::Point3 kPos)` |
| 53 | own | `vfunc_53` | `0x14121bf80` | `virtual void vfunc_53(`<br>`float f)` |
| 68 | own | `vfunc_68` | `0x14121bf60` | `virtual bool vfunc_68(`<br>`void* a, double t, int b,`<br>`unsigned c, int d)` |
| 80 | own | `vfunc_80` | `0x14121ce10` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a58>`<br>`vfunc_80()` |
| 82 | own | `vfunc_82` | `0x14121ce50` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a78>`<br>`vfunc_82()` |
| 83 | own | `vfunc_83` | `0x14121cd90` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a88>`<br>`vfunc_83()` |
| 85 | own | `vfunc_85` | `0x14121cd40` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_aa8>`<br>`vfunc_85()` |
| 86 | own | `vfunc_86` | `0x14121ce90` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_ab8>`<br>`vfunc_86()` |
| 87 | own | `vfunc_87` | `0x14121cd00` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_ac8>`<br>`vfunc_87()` |
| 88 | own | `vfunc_88` | `0x14121cdd0` | `virtual UISwfEntity*`<br>`vfunc_88()` |
| 138 | own | `vfunc_138` | `0x14121c230` | `virtual void vfunc_138(`<br>`NiAVObject* pRoot, int n,`<br>`const Unk_CharEquip*`<br>`pEquip)` |
| 145 | own | `vfunc_145` | `0x14121ca50` | `virtual int vfunc_145()` |

### Vftable `0x142ec2b60` · subobject +0x0 · 147 slots

COL `0x14328c460` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x14121cfa0` | `FUN_14121cfa0` | - |
| 5 | `0x14121cf50` | `FUN_14121cf50` | - |
| 6 | `0x14121cd80` | `FittingDollPC::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14121cca0` | `FittingDollPC::~FittingDollPC` | yes |
| 9 | `0x14121c140` | `FittingDollPC::vfunc_9` | yes |
| 10 | `0x14121bec0` | `FittingDollPC::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x14121bf10` | `FittingDollPC::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x141651bb0` | `PC::vfunc_14` | yes |
| 15 | `0x141651d00` | `PC::vfunc_15` | yes |
| 16 | `0x141651d40` | `PC::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14121c1c0` | `FittingDollPC::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14165c320` | `PC::vfunc_23` | yes |
| 24 | `0x14121ced0` | `FittingDollPC::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14166bd70` | `PCBase::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x141652030` | `PC::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x141652080` | `PC::vfunc_33` | yes |
| 34 | `0x1416529f0` | `PC::vfunc_34` | yes |
| 35 | `0x141652e20` | `PC::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14165d8d0` | `PC::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14165dad0` | `PC::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14165dd80` | `PC::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x141660e00` | `PC::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x141651d80` | `PC::vfunc_52` | yes |
| 53 | `0x14121bf80` | `FittingDollPC::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x141653ce0` | `PC::vfunc_57` | yes |
| 58 | `0x14166c7e0` | `PCBase::vfunc_58` | yes |
| 59 | `0x1416537d0` | `PC::vfunc_59` | yes |
| 60 | `0x141658a30` | `PC::vfunc_60` | yes |
| 61 | `0x141658b80` | `PC::vfunc_61` | yes |
| 62 | `0x141658c40` | `PC::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x141654840` | `PC::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x1416544f0` | `PC::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x14121bf60` | `FittingDollPC::vfunc_68` | yes |
| 69 | `0x14165f480` | `PC::vfunc_69` | yes |
| 70 | `0x14166fa00` | `PCBase::vfunc_70` | yes |
| 71 | `0x14165ff00` | `PC::vfunc_71` | yes |
| 72 | `0x14165ff80` | `PC::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x141656af0` | `PC::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x141656c70` | `PC::vfunc_77` | yes |
| 78 | `0x1416578f0` | `PC::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x14121ce10` | `FittingDollPC::vfunc_80` | yes |
| 81 | `0x141656f80` | `PC::vfunc_81` | yes |
| 82 | `0x14121ce50` | `FittingDollPC::vfunc_82` | yes |
| 83 | `0x14121cd90` | `FittingDollPC::vfunc_83` | yes |
| 84 | `0x1416572b0` | `PC::vfunc_84` | yes |
| 85 | `0x14121cd40` | `FittingDollPC::vfunc_85` | yes |
| 86 | `0x14121ce90` | `FittingDollPC::vfunc_86` | yes |
| 87 | `0x14121cd00` | `FittingDollPC::vfunc_87` | yes |
| 88 | `0x14121cdd0` | `FittingDollPC::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141657910` | `PC::vfunc_90` | yes |
| 91 | `0x141657c40` | `PC::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x14165e4a0` | `PC::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141654850` | `PC::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141673890` | `PCBase::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1416739c0` | `PCBase::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x14165f720` | `PC::vfunc_107` | yes |
| 108 | `0x141674bf0` | `PCBase::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141674c50` | `PCBase::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x14165fec0` | `PC::vfunc_113` | yes |
| 114 | `0x14165c4e0` | `PC::vfunc_114` | yes |
| 115 | `0x14165e500` | `PC::vfunc_115` | yes |
| 116 | `0x14165ebe0` | `PC::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x141655a30` | `PC::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x1416561e0` | `PC::vfunc_120` | yes |
| 121 | `0x1416562d0` | `PC::vfunc_121` | yes |
| 122 | `0x14165f5d0` | `PC::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x141653840` | `PC::vfunc_124` | yes |
| 125 | `0x141654900` | `PC::vfunc_125` | yes |
| 126 | `0x141655230` | `PC::vfunc_126` | yes |
| 127 | `0x1416563c0` | `PC::vfunc_127` | yes |
| 128 | `0x1416564a0` | `PC::vfunc_128` | yes |
| 129 | `0x141656ba0` | `PC::vfunc_129` | yes |
| 130 | `0x141656c00` | `PC::vfunc_130` | yes |
| 131 | `0x141657820` | `PC::vfunc_131` | yes |
| 132 | `0x141657e20` | `PC::vfunc_132` | yes |
| 133 | `0x141657dc0` | `PC::vfunc_133` | yes |
| 134 | `0x141658cd0` | `PC::vfunc_134` | yes |
| 135 | `0x141659450` | `PC::vfunc_135` | yes |
| 136 | `0x14165c240` | `PC::vfunc_136` | yes |
| 137 | `0x14165d6d0` | `PC::vfunc_137` | yes |
| 138 | `0x14121c230` | `FittingDollPC::vfunc_138` | yes |
| 139 | `0x14165efa0` | `PC::vfunc_139` | yes |
| 140 | `0x1416600c0` | `PC::vfunc_140` | yes |
| 141 | `0x141660100` | `PC::vfunc_141` | yes |
| 142 | `0x141660740` | `PC::vfunc_142` | yes |
| 143 | `0x141660920` | `PC::vfunc_143` | yes |
| 144 | `0x141660f80` | `PC::vfunc_144` | yes |
| 145 | `0x14121ca50` | `FittingDollPC::vfunc_145` | yes |
| 146 | `0x141662e50` | `PC::vfunc_146` | yes |

### Vftable `0x142ec3000` · subobject +0x8 · 6 slots

COL `0x14328c508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14121cc8c` | `FittingDollPC::~FittingDollPC` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7FittingDollPC@@6BIBase@efd@@@`, `??_7FittingDollPC@@6BCallbackObject@NiActorManager@@@`

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:230`

## fmt::Unk_WcArgType

**struct** · size unknown · namespace `fmt` · vftable unknown · source `src/ms2/placeholder/wcformat.h:13` · status partial

flags: placeholder-name, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ULongLong` | `type` |  |

*Other unit-local views:* `src/ms2/client/ms2/achievemanager.cpp:186`, `src/ms2/client/ms2/uiitembillboarddialog.cpp:108`, `src/ms2/client/ms2/uiitemenchantdialog.cpp:93`, `src/ms2/client/ms2/uimentoringmenteeregisterpage.cpp:60`, `src/ms2/client/ms2/uiworldchampionrewarddialog.cpp:68`, `src/ms2/commonfiles/item.cpp:2174`

## fmt::Unk_WcFormatter

**struct** · size unknown · bases `BasicFormatter<wchar_t>` (source) · namespace `fmt` · vftable unknown · source `src/ms2/placeholder/wcformat.h:11` · status partial

flags: placeholder-name, size-unknown

## FontConfig

**class** · size 0x48 (scan) · bases `Scaleform::RefCountBase<FontConfig, Scaleform::Stat_Default_Mem>` (source) · vftable `0x14311af58` · source `src/ms2/placeholder/fontconfigparser.h:140` · status partial

RTTI `FontConfig` · TD `0x143aa0918` · 1 RTTI vftables, 1 slots · flags: assumed-names, size-conflict, rtti-vftables

> // recovered yet). NOT an original header. The classes are in the global namespace (RTTI .?AVFontConfig@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`RefCountBase<class`<br>`FontConfig, 2>` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `Scaleform::String` | `ConfigName` |  |
| +0x18 | `ProviderType` | `Provider` |  |
| +0x20 | `Scaleform::ArrayLH<Scaleform::String>` | `FontLibFiles` |  |
| +0x38 | `Scaleform::Ptr<Scaleform::GFx::FontMap>` | `pFontMap` |  |
| +0x40 | `Scaleform::Ptr<FontTranslator>` | `pTranslation` |  |

### Vftable `0x14311af58` · subobject +0x0 · 1 slots

COL `0x1432d1b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422fc600` | `FontConfig::~FontConfig` | - |

Vftable symbol(s): `??_7FontConfig@@6B@`

## FontConfigSet

**class** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/fontconfigparser.h:163` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `Scaleform::Array<`<br>`Scaleform::Ptr<`<br>`FontConfig> >` | `Configs` |  |
| +0x18 | `int` | `nCurrent` | MS2: the config<br>FUN_1422ebf10 selected |

## FontTranslator

**class** · size 0x28 (scan) · bases `Scaleform::GFx::Translator` (source) · vftable `0x14311af20` · source `src/ms2/placeholder/fontconfigparser.h:126` · status partial

RTTI `FontTranslator` · TD `0x143aa08f0` · 1 RTTI vftables, 4 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`Translator` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `MappingHash` | `Mappings` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Translate` | `0x1422f9d10` | `virtual void Translate(`<br>`TranslateInfo* ptranslateInfo)` |

### Vftable `0x14311af20` · subobject +0x0 · 4 slots

COL `0x1432d1ac0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422fc660` | `FontTranslator::~FontTranslator` | - |
| 1 | `0x1422fce40` | `FontTranslator::GetCaps` | - |
| 2 | `0x1422f9d10` | `FontTranslator::Translate` | yes |
| 3 | `0x1425ab880` | `Scaleform::GFx::Translator::OnWordWrapping` | - |

Vftable symbol(s): `??_7FontTranslator@@6B@`

## FunctorHandler

**class** · size unknown · bases `FunctorImpl<R,ParamList<A,ParamList<B,EmptyParam>>>` (source) · vftable unknown · source `src/ms2/placeholder/tfunctor2.h:15` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Fn` | `fn` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FunctorHandler` | - | `virtual ~FunctorHandler() =`<br>`default` |

*Other unit-local views:* `src/ms2/placeholder/tfunctor_small.h:46`

## FunctorImpl

**class** · size 0x8 (comment) · bases `FunctorImplBase<R>` (source) · vftable unknown · source `src/ms2/placeholder/tfunctor.h:16` · status partial

flags: no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~FunctorImpl` | - | `virtual ~FunctorImpl() = default` |
| 1 | own | `Invoke` | - | `virtual R Invoke(A, B, C, D, E) = 0` |

*Other unit-local views:* `src/ms2/client/ms2/flybycameramode.h:12`, `src/ms2/placeholder/tfunctor.h:72`, `src/ms2/placeholder/tfunctor2.h:6`, `src/ms2/placeholder/tfunctor_search.h:4`, `src/ms2/placeholder/tfunctor_small.h:4`

## FunctorImplBase

**class** · size 0x8 (comment) · vftable unknown · source `src/ms2/placeholder/tfunctor.h:8` · status partial

flags: no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Clone` | - | `virtual FunctorImplBase* Clone() const =`<br>`0` |

## GameDictionaryData

**struct** · size 0x14 (pin) · vftable unknown · source `src/ms2/placeholder/gamedictionarymanager.h:17` · status full

RTTI `TPtredDummy`

> // One <key> row of a web-finder table (RTTI TPtredDummy<struct GameDictionaryData>; ctor 0x1403b86f0 zeroes all five).

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_id` | "id" |
| +0x04 | `int` | `m_level` | set by SetMobLevel (not in the xml) |
| +0x08 | `int` | `m_grade` | "grade" |
| +0x0c | `int` | `m_invisibleLevel` | "invisibleLevel" |
| +0x10 | `unsigned` | `m_fieldId` | "FieldID" |

## GameDictionaryManager

**class** · size 0x98 (pin) · bases `TSingleton<GameDictionaryManager>` (source) · vftable `0x142d34b78` · source `src/ms2/placeholder/gamedictionarymanager.h:28` · status partial

RTTI `GameDictionaryManager` · TD `0x143a59b58` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // gamedictionarymanager.h - PLACEHOLDER for GameDictionaryManager (RTTI .?AVGameDictionaryManager@@, 0x98 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`GameDictionaryManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `DataMap` | `m_npcs` | kNpc |
| +0x38 | `DataMap` | `m_mobs` | kMob |
| +0x68 | `DataMap` | `m_items` | kItem |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameDictionaryManager` | `0x1403b7360` | `virtual`<br>`~GameDictionaryManager(`<br>`)` |

### Vftable `0x142d34b78` · subobject +0x0 · 1 slots

COL `0x143232618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403b8aa0` | `GameDictionaryManager::~GameDictionaryManager` | yes |

Vftable symbol(s): `??_7GameDictionaryManager@@6B@`

## GameEventManagerCli

**class** · size 0x60 (pin) · bases `TSingleton<GameEventManagerCli>` (source) · vftable `0x142e21730` · source `src/ms2/placeholder/gameeventmanagercli.h:18` · status partial

RTTI `GameEventManagerCli` · TD `0x143a74e48` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // gameeventmanagercli.h - GameEventManagerCli (RTTI .?AVGameEventManagerCli@@, 0x60 bytes). Recovered with

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`GameEventManagerCli>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlMap<int, MS2Ptr<`<br>`GameEvent> >` | `m_events` | id -> event |
| +0x50 | `std::map<CStringW,`<br>`unsigned int>` | `m_states` | event name -> number of<br>running events |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameEventManagerCli` | `0x140ceab00` | `virtual`<br>`~GameEventManagerCli(`<br>`)` |

### Vftable `0x142e21730` · subobject +0x0 · 1 slots

COL `0x14326df00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cee200` | `GameEventManagerCli::~GameEventManagerCli` | yes |

Vftable symbol(s): `??_7GameEventManagerCli@@6B@`

## GameEventUserValueManager

**class** · size 0x18 (pin) · bases `TSingleton<GameEventUserValueManager>` (source) · vftable `0x142e35180` · source `src/ms2/placeholder/gameeventuservaluemanager.h:14` · status partial

RTTI `GameEventUserValueManager` · TD `0x143a77938` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // gameeventuservaluemanager.h - PLACEHOLDER for GameEventUserValueManager (RTTI .?AVGameEventUserValueManager@@, 0x18 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`GameEventUserValueManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameEventUserValueManager` | - | `virtual`<br>`~GameEventUserValueManager(`<br>`)` |

### Vftable `0x142e35180` · subobject +0x0 · 1 slots

COL `0x143272f20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140daf050` | `GameEventUserValueManager::`<br>`~GameEventUserValueManager` | yes |

Vftable symbol(s): `??_7GameEventUserValueManager@@6B@`

## GameEventUserValueNameTable

**class** · size 0x50 (pin) · bases `TSingleton<GameEventUserValueNameTable>` (source) · vftable `0x142d45e70` · source `src/ms2/placeholder/gameeventuservaluenametable.h:19` · status partial

RTTI `GameEventUserValueNameTable` · TD `0x143a5bf20` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // gameeventuservaluenametable.h - GameEventUserValueNameTable (RTTI .?AVGameEventUserValueNameTable@@, 0x50 bytes:

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`GameEventUserValueNameTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CAtlMap<CStringW, Unk_GameEventUserValueType,`<br>`ATL::CStringElementTraitsI<CStringW> >` | `m_ids` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameEventUserValueNameTable` | `0x1404217d0` | `virtual`<br>`~GameEventUserValueNameTable(`<br>`)` |

### Vftable `0x142d45e70` · subobject +0x0 · 1 slots

COL `0x1432388f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140421bc0` | `GameEventUserValueNameTable::`<br>`~GameEventUserValueNameTable` | yes |

Vftable symbol(s): `??_7GameEventUserValueNameTable@@6B@`

## GFxClipboard

**class** · size 0x40 (pin) · bases `Scaleform::GFx::TextClipboard` (source) · vftable `0x1431095b8` · source `src/ms2/placeholder/gfxclipboard.h:11` · status partial

RTTI `GFxClipboard` · TD `0x143a9fa88` · 1 RTTI vftables, 5 slots · flags: assumed-names, no-fields, rtti-vftables

> // gfxclipboard.h - PLACEHOLDER for GFxClipboard (RTTI .?AVGFxClipboard@@, base Scaleform::GFx::TextClipboard, 0x40 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`TextClipboard` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 4 | own | `OnTextStore` | `0x1422ecd70` | `virtual void OnTextStore(const`<br>`wchar_t* ptext, Scaleform::`<br>`UPInt len)` |

### Vftable `0x1431095b8` · subobject +0x0 · 5 slots

COL `0x1432ce258` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4d00` | `GFxClipboard::~GFxClipboard` | - |
| 1 | `0x14258e040` | `Scaleform::GFx::TextClipboard::GetText` | - |
| 2 | `0x14258e030` | `Scaleform::GFx::TextClipboard::`<br>`GetStyledText` | - |
| 3 | `0x1422b5300` | `Scaleform::GFx::TextClipboard::`<br>`ContainsRichText` | - |
| 4 | `0x1422ecd70` | `GFxClipboard::OnTextStore` | yes |

Vftable symbol(s): `??_7GFxClipboard@@6B@`

## GfxException

**class** · size 0x18 (pin) · bases `std::exception` (source) · vftable `0x1431143c8` · source `src/ms2/placeholder/gfxexception.h:11` · status full

RTTI `GfxException` · TD `0x143aa00e0` · 1 RTTI vftables, 2 slots · flags: assumed-names, no-fields, rtti-vftables

> // gfxexception.h - PLACEHOLDER for GfxException / GfxExceptionSwfLoad (RTTI, 0x18 bytes each = std::exception,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::exception` | 0 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x1431143c8` · subobject +0x0 · 2 slots

COL `0x1432cfb90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e16a0` | `GfxException::~GfxException` | - |
| 1 | `0x1402e0ff0` | `std::exception::what` | - |

Vftable symbol(s): `??_7GfxException@@6B@`

## GfxExceptionSwfLoad

**class** · size 0x18 (pin) · bases `GfxException` (source) · vftable `0x1431143e0` · source `src/ms2/placeholder/gfxexception.h:18` · status full

RTTI `GfxExceptionSwfLoad` · TD `0x143aa0108` · 1 RTTI vftables, 2 slots · flags: assumed-names, no-fields, rtti-vftables

> // gfxexception.h - PLACEHOLDER for GfxException / GfxExceptionSwfLoad (RTTI, 0x18 bytes each = std::exception,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GfxException` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431143e0` · subobject +0x0 · 2 slots

COL `0x1432cfc10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422e16e0` | `GfxExceptionSwfLoad::~GfxExceptionSwfLoad` | - |
| 1 | `0x1402e0ff0` | `std::exception::what` | - |

Vftable symbol(s): `??_7GfxExceptionSwfLoad@@6B@`

## GFxFileOpener

**class** · size 0x28 (pin) · bases `Scaleform::GFx::FileOpener` (source) · vftable `0x143116b58` · source `src/ms2/placeholder/gfxfileopener.h:13` · status partial

RTTI `GFxFileOpener` · TD `0x143aa0558` · 1 RTTI vftables, 4 slots · flags: assumed-names, rtti-vftables

> // gfxfileopener.h - PLACEHOLDER for GFxFileOpener (RTTI .?AVGFxFileOpener@@, vftable 0x143116b58, 0x28 bytes): the game's

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`FileOpener` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `Scaleform::GFx::`<br>`FileOpenerBase` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_bImeXmlOpened` | "ime.xml" was redirected once |
| +0x1c | `int` | `m_bImeSwfOpened` | "Ime.swf"/"Ime.gfx" was redirected once |
| +0x20 | `CString` | `m_strImeXmlPath` | "./Data/Xml/Table/ime.xml" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxFileOpener` | `0x1422eaf20` | `virtual ~GFxFileOpener()` |
| 1 | own | `OpenFile` | `0x1422eaf60` | `virtual Scaleform::File*`<br>`OpenFile(const char* purl,`<br>`int flags, int mode)` |

### Vftable `0x143116b58` · subobject +0x0 · 4 slots

COL `0x1432d0e38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422eb420` | `GFxFileOpener::~GFxFileOpener` | yes |
| 1 | `0x1422eaf60` | `GFxFileOpener::OpenFile` | yes |
| 2 | `0x14258d0c0` | `Scaleform::GFx::FileOpener::`<br>`GetFileModifyTime` | - |
| 3 | `0x14258d210` | `Scaleform::GFx::FileOpener::OpenFileEx` | - |

Vftable symbol(s): `??_7GFxFileOpener@@6B@`

## GFxImageLoader

**class** · size 0x88 (pin) · bases `Scaleform::GFx::ImageCreator` (source) · vftable `0x1431170b0` · source `src/ms2/placeholder/gfximageloader.h:27` · status partial

RTTI `GFxImageLoader` · TD `0x143aa05d0` · 1 RTTI vftables, 6 slots · flags: assumed-names, rtti-vftables

> // gfximageloader.h - PLACEHOLDER for GFxImageLoader (RTTI .?AVGFxImageLoader@@, base Scaleform::GFx::ImageCreator, 0x88

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::GFx::`<br>`ImageCreator` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `Scaleform::GFx::`<br>`State` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::GFx::`<br>`State, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `CRBMap<__int64,`<br>`CString>` | `m_map20` | (only constructed /<br>destroyed in the unit) |
| +0x50 | `CRBMap<CString,`<br>`Scaleform::String>` | `m_map50` | (only constructed /<br>destroyed in the unit) |
| +0x80 | `ImageCallback` | `m_fnCallback` | the emoticon image<br>callback |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `LoadProtocolImage` | `0x1422ed950` | `virtual Scaleform::`<br>`Render::Image*`<br>`LoadProtocolImage(const`<br>`Scaleform::GFx::`<br>`ImageCreateInfo& info,`<br>`const Scaleform::String&`<br>`url)` |

### Vftable `0x1431170b0` · subobject +0x0 · 6 slots

COL `0x1432d1000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422eecb0` | `GFxImageLoader::~GFxImageLoader` | - |
| 1 | `0x1422ed950` | `GFxImageLoader::LoadProtocolImage` | yes |
| 2 | `0x142592ec0` | `Scaleform::GFx::ImageCreator::LoadImageFile` | - |
| 3 | `0x142592d40` | `Scaleform::GFx::ImageCreator::`<br>`LoadExportedImage` | - |
| 4 | `0x142592cf0` | `Scaleform::GFx::ImageCreator::CreateImage` | - |
| 5 | `0x1422eee80` | `Scaleform::GFx::ImageCreator::GetBindKey` | - |

Vftable symbol(s): `??_7GFxImageLoader@@6B@`

*Nested types:* `Protocol`

## GFxManager

**class** · size 0x1f0 (pin) · bases `efd::MemObject`, `SingletonClass<GFxManager>` (source) · vftable `0x1431095e8` · source `src/ms2/placeholder/gfxmanager.h:45` · status partial

RTTI `GFxManager` · TD `0x143a9fae8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // gfxmanager.h - GFxManager (RTTI .?AVGFxManager@@, vftable 0x1431095e8), the GFx UI manager singleton of the game's GFx

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | yes |
| 2 | `SingletonClass<`<br>`class GFxManager>` | 9 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `Scaleform::Lock` | `m_lock` | guards m_mapMovies |
| +0x38 | `NiPointer<GFxVideo>` | `m_spVideo` |  |
| +0x40 | `NiPointer<`<br>`GFxRenderer>` | `m_spRenderer` | GFxRenderSingleThread |
| +0x48 | `CRBMap<int,`<br>`NiPointer<GFxMovie>`<br>`>` | `m_mapMovies` | movie id -> movie |
| +0x78 | `Scaleform::GFx::`<br>`Loader` | `m_loader` |  |
| +0x98 | `NiPointer<`<br>`Unk_NotifyContext>` | `m_spNotifyContext` |  |
| +0xa0 | `NiPointer<`<br>`NiGFxLocalizeManager>` | `m_spLocalize` |  |
| +0xa8 | `NiPointer<`<br>`GFxSoundFMOD>` | `m_spSound` |  |
| +0xb0 | `int` | `m_bArchive` | ctor 1 |
| +0xb8 | `CString` | `m_strIme` | the movie paths |
| +0xc0 | `CString` | `m_strFontConfig` |  |
| +0xc8 | `CString` | `m_strMain` |  |
| +0xd0 | `CString` | `m_strTooltip` |  |
| +0xd8 | `CString` | `m_strBackground` |  |
| +0xe0 | `CString` | `m_strMouseCursor` |  |
| +0xe8 | `CString` | `m_strHeadUpDisplay` |  |
| +0xf0 | `CString` | `m_strPostDisplay` |  |
| +0xf8 | `CString` | `m_strDamageText` |  |
| +0x100 | `HWND` | `m_hWnd` | not set by the ctor |
| +0x118 | `int` | `m_bPause` |  |
| +0x128 | `TFunctor<bool,`<br>`ParamList<HWND,`<br>`EmptyParam> >` | `m_fnIme` |  |
| +0x138 | `GFxImageLoader::`<br>`ImageCallback` | `m_fnImage` | the "img://" image<br>callback |
| +0x140 | `TFunctor<unsigned`<br>`int, ParamList<const`<br>`CString&, ParamList<`<br>`const CString&,`<br>`EmptyParam> > >` | `m_fnSound` |  |
| +0x148 | `int` | `m_anStageWidth[7]` |  |
| +0x164 | `int` | `m_anStageHeight[7]` |  |
| +0x180 | `int` | `m_180` | render device ready |
| +0x184 | `int` | `m_184` |  |
| +0x188 | `Scaleform::Lock` | `m_lockFiles` | guards m_mapFiles |
| +0x1b0 | `CRBMap<Scaleform::`<br>`String, Scaleform::`<br>`Ptr<Scaleform::File>`<br>`>` | `m_mapFiles` |  |
| +0x1e0 | `CStringW` | `m_strComposition` | the last IME<br>composition string |
| +0x1e8 | `bool` | `m_1e8` | movies reloaded |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxManager` | `0x1422ad3a0` | `virtual ~GFxManager()` |

### Vftable `0x1431095e8` · subobject +0x0 · 1 slots

COL `0x1432ce378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422b4d60` | `GFxManager::~GFxManager` | yes |

Vftable symbol(s): `??_7GFxManager@@6B@`

*Other unit-local views:* `src/ms2/placeholder/gfxrenderhelpers.h:17`

## GFxMovie

**class** · size 0x80 (pin) · bases `NiRefObject` (source) · vftable `0x14310aa60` · source `src/ms2/placeholder/gfxmovie.h:36` · status full

RTTI `GFxMovie` · TD `0x143a6df40` · 1 RTTI vftables, 16 slots · 16 recovered slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // GFxMovie : NiRefObject, 0x80 bytes. RTTI .?AVGFxMovie@@, vftable 0x14310aa60 (16 slots), ctor 0x1422bced0, dtor 0x1422bcfe0

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` | ("GFxMovie", no parent;<br>vfunc_2 returns it) |
| +0x10 | `int` | `m_10` | ctor 0 |
| +0x14 | `float` | `m_14` | ctor 1.0f |
| +0x18 | `int` | `m_18` | not set by the ctor<br>(derived classes store 4) |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `MS2Ptr<ASStage>` | `m_20` | the stage object (created<br>by FUN_140b62400) |
| +0x30 | `MS2Ptr<ASMouseCursor>` | `m_30` | the mouse cursor (type 6 of<br>the movie manager) |
| +0x40 | `MS2Ptr<`<br>`ASMovieClipLoader>` | `m_40` | vfunc_11 invokes "shutdown"<br>on it (FUN_140b62350) |
| +0x50 | `unsigned` | `m_50` | ctor 0;<br>MemoryParams::MaxCollectionRoots<br>if set |
| +0x54 | `Scaleform::KeyModifiers` | `m_54` | the last key modifiers<br>(ctor FUN_14127c3b0) |
| - | `Scaleform::UInt8` | `m_pad_55[3]` |  |
| +0x58 | `MS2_GFX_LOADER*` | `m_58` | ctor 0; vfunc_6 argument |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxMovie` | `0x1422bcfe0` | `virtual ~GFxMovie()` |
| 2 | own | `vfunc_2` | `0x1422bf590` | `virtual void* vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(const char*`<br>`szEvent, const Scaleform::GFx::`<br>`Value* pArgs, unsigned nArgs)` |
| 4 | own | `vfunc_4` | `0x1422bd370` | `virtual void vfunc_4(void*,`<br>`const char*, const Scaleform::`<br>`GFx::Value*, unsigned)` |
| 5 | own | `vfunc_5` | `0x1422bd390` | `virtual void vfunc_5(bool)` |
| 6 | own | `vfunc_6` | - | `virtual int vfunc_6(`<br>`MS2_GFX_LOADER* pLoader, CString`<br>`strPath, int nLoadFlags)` |
| 7 | own | `vfunc_7` | `0x1422bd880` | `virtual int vfunc_7(int x, int`<br>`y)` |
| 8 | own | `vfunc_8` | `0x1422bda00` | `virtual void vfunc_8(float`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1422bdb90` | `virtual void vfunc_9(`<br>`MS2_GFX_PTR(Unk_GFxHandleObj),`<br>`MS2_GFX_PTR(Unk_GFxUIRenderer2D))` |
| 10 | own | `vfunc_10` | `0x1422bdc50` | `virtual void vfunc_10(`<br>`MS2_GFX_PTR(Unk_GFxHandleObj),`<br>`MS2_GFX_PTR(Unk_GFxUIRenderer2D))` |
| 11 | own | `vfunc_11` | `0x1422bdd20` | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | `0x1422bddd0` | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | `0x1422bdde0` | `virtual bool vfunc_13()` |
| 14 | own | `vfunc_14` | `0x1422bddf0` | `virtual int vfunc_14(void* hwnd,`<br>`unsigned msg, unsigned __int64`<br>`wParam, __int64 lParam)` |
| 15 | own | `vfunc_15` | `0x1422bde10` | `virtual int vfunc_15(void* hwnd,`<br>`unsigned msg, unsigned __int64`<br>`wParam, __int64 lParam)` |

### Vftable `0x14310aa60` · subobject +0x0 · 16 slots

COL `0x1432ce748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422bf490` | `GFxMovie::~GFxMovie` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1422bf590` | `GFxMovie::vfunc_2` | yes |
| 3 | `0x1422bd350` | `GFxMovie::vfunc_3` | yes |
| 4 | `0x1422bd370` | `GFxMovie::vfunc_4` | yes |
| 5 | `0x1422bd390` | `GFxMovie::vfunc_5` | yes |
| 6 | `0x1422bd3f0` | `GFxMovie::vfunc_6` | yes |
| 7 | `0x1422bd880` | `GFxMovie::vfunc_7` | yes |
| 8 | `0x1422bda00` | `GFxMovie::vfunc_8` | yes |
| 9 | `0x1422bdb90` | `GFxMovie::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x1422bdd20` | `GFxMovie::vfunc_11` | yes |
| 12 | `0x1422bddd0` | `GFxMovie::vfunc_12` | yes |
| 13 | `0x1422bdde0` | `GFxMovie::vfunc_13` | yes |
| 14 | `0x1422bddf0` | `GFxMovie::vfunc_14` | yes |
| 15 | `0x1422bde10` | `GFxMovie::vfunc_15` | yes |

Vftable symbol(s): `??_7GFxMovie@@6B@`

## GFxMovieEventHandler

**class** · size 0x90 (pin) · bases `GFxMovie` (source) · vftable `0x143112638` · source `src/ms2/placeholder/gfxmovie.h:126` · status full

RTTI `GFxMovieEventHandler` · TD `0x143a6df10` · 1 RTTI vftables, 40 slots · 40 recovered slots · flags: assumed-names, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GFxMovie` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` | (symbols-manual data row; vfunc_2<br>returns it) |
| static | `bool` | `ms_bImeEnabled` | (initially true; vfunc_15 IME<br>pre-processing) |
| +0x80 | `unsigned` | `m_80` | tick count of the last input |
| +0x84 | `int` | `m_84` | mouse-tracking flag |
| +0x88 | `void*` | `m_88` | an HWND |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxMovieEventHandler` | `0x1422d8e20` | `virtual`<br>`~GFxMovieEventHandler(`<br>`)` |
| 11 | own | `vfunc_11` | `0x1422d9f50` | `virtual void vfunc_11(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1422d9040` | `virtual int vfunc_14(`<br>`void* hwnd, unsigned`<br>`msg, unsigned __int64`<br>`wParam, __int64`<br>`lParam)` |
| 15 | own | `vfunc_15` | `0x1422d9c30` | `virtual int vfunc_15(`<br>`void* hwnd, unsigned`<br>`msg, unsigned __int64`<br>`wParam, __int64`<br>`lParam)` |
| 16 | own | `vfunc_16` | `0x1422d9db0` | `virtual void vfunc_16(`<br>`)` |
| 17 | own | `vfunc_17` | `0x1422d9e60` | `virtual void vfunc_17(`<br>`void* hwnd)` |
| 18 | own | `vfunc_18` | `0x1422d9ef0` | `virtual void vfunc_18(`<br>`void* hwnd)` |
| 19 | own | `vfunc_19` | `0x1422d9f90` | `virtual void vfunc_19(`<br>`void*)` |
| 20 | own | `vfunc_20` | `0x1422d9fb0` | `virtual void vfunc_20(`<br>`void*)` |
| 21 | own | `vfunc_21` | `0x1422d9fd0` | `virtual void vfunc_21(`<br>`void*)` |
| 22 | own | `vfunc_22` | `0x1422da020` | `virtual void vfunc_22(`<br>`void*)` |
| 23 | own | `vfunc_23` | `0x1422da060` | `virtual void vfunc_23(`<br>`void*)` |
| 24 | own | `vfunc_24` | `0x1422da0a0` | `virtual void vfunc_24(`<br>`void* hwnd)` |
| 25 | own | `vfunc_25` | `0x1422da150` | `virtual void vfunc_25(`<br>`void* hwnd, unsigned`<br>`__int64 wParam,`<br>`__int64 lParam)` |
| 26 | own | `vfunc_26` | `0x1422da1e0` | `virtual void vfunc_26(`<br>`void* hwnd, float x,`<br>`float y)` |
| 27 | own | `vfunc_27` | `0x1422da2e0` | `virtual void vfunc_27(`<br>`void* hwnd, float x,`<br>`float y)` |
| 28 | own | `vfunc_28` | `0x1422da300` | `virtual void vfunc_28(`<br>`void* hwnd, float x,`<br>`float y)` |
| 29 | own | `vfunc_29` | `0x1422da340` | `virtual void vfunc_29(`<br>`void* hwnd, float x,`<br>`float y)` |
| 30 | own | `vfunc_30` | `0x1422da360` | `virtual void vfunc_30(`<br>`void* hwnd, float x,`<br>`float y, float fDelta)` |
| 31 | own | `vfunc_31` | `0x1422da420` | `virtual void vfunc_31(`<br>`void* hwnd, float x,`<br>`float y)` |
| 32 | own | `vfunc_32` | `0x1422da4e0` | `virtual void vfunc_32(`<br>`void* hwnd, float x,`<br>`float y)` |
| 33 | own | `vfunc_33` | `0x1422da5a0` | `virtual void vfunc_33(`<br>`void* hwnd, float x,`<br>`float y)` |
| 34 | own | `vfunc_34` | `0x1422da660` | `virtual void vfunc_34(`<br>`void* hwnd, float x,`<br>`float y)` |
| 35 | own | `vfunc_35` | `0x1422da720` | `virtual void vfunc_35(`<br>`void* hwnd, float x,`<br>`float y)` |
| 36 | own | `vfunc_36` | `0x1422da7e0` | `virtual void vfunc_36(`<br>`void* hwnd, float x,`<br>`float y)` |
| 37 | own | `vfunc_37` | `0x1422da8a0` | `virtual int vfunc_37(`<br>`void* hwnd, int n,`<br>`void* a, void* b)` |
| 38 | own | `vfunc_38` | `0x1422da960` | `virtual int vfunc_38(`<br>`void* hwnd, int n,`<br>`unsigned __int64`<br>`wParam, __int64`<br>`lParam)` |
| 39 | own | `vfunc_39` | - | `virtual void vfunc_39(`<br>`int a, int b, int c,`<br>`bool d, bool e)` |

### Vftable `0x143112638` · subobject +0x0 · 40 slots

COL `0x1432cf908` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422db0b0` | `GFxMovieEventHandler::~GFxMovieEventHandler` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1422db110` | `GFxMovieEventHandler::vfunc_2` | - |
| 3 | `0x1422bd350` | `GFxMovie::vfunc_3` | yes |
| 4 | `0x1422bd370` | `GFxMovie::vfunc_4` | yes |
| 5 | `0x1422bd390` | `GFxMovie::vfunc_5` | yes |
| 6 | `0x1422bd3f0` | `GFxMovie::vfunc_6` | yes |
| 7 | `0x1422bd880` | `GFxMovie::vfunc_7` | yes |
| 8 | `0x1422bda00` | `GFxMovie::vfunc_8` | yes |
| 9 | `0x1422bdb90` | `GFxMovie::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x1422d9f50` | `GFxMovieEventHandler::vfunc_11` | yes |
| 12 | `0x1422bddd0` | `GFxMovie::vfunc_12` | yes |
| 13 | `0x1422bdde0` | `GFxMovie::vfunc_13` | yes |
| 14 | `0x1422d9040` | `GFxMovieEventHandler::vfunc_14` | yes |
| 15 | `0x1422d9c30` | `GFxMovieEventHandler::vfunc_15` | yes |
| 16 | `0x1422d9db0` | `GFxMovieEventHandler::vfunc_16` | yes |
| 17 | `0x1422d9e60` | `GFxMovieEventHandler::vfunc_17` | yes |
| 18 | `0x1422d9ef0` | `GFxMovieEventHandler::vfunc_18` | yes |
| 19 | `0x1422d9f90` | `GFxMovieEventHandler::vfunc_19` | yes |
| 20 | `0x1422d9fb0` | `GFxMovieEventHandler::vfunc_20` | yes |
| 21 | `0x1422d9fd0` | `GFxMovieEventHandler::vfunc_21` | yes |
| 22 | `0x1422da020` | `GFxMovieEventHandler::vfunc_22` | yes |
| 23 | `0x1422da060` | `GFxMovieEventHandler::vfunc_23` | yes |
| 24 | `0x1422da0a0` | `GFxMovieEventHandler::vfunc_24` | yes |
| 25 | `0x1422da150` | `GFxMovieEventHandler::vfunc_25` | yes |
| 26 | `0x1422da1e0` | `GFxMovieEventHandler::vfunc_26` | yes |
| 27 | `0x1422da2e0` | `GFxMovieEventHandler::vfunc_27` | yes |
| 28 | `0x1422da300` | `GFxMovieEventHandler::vfunc_28` | yes |
| 29 | `0x1422da340` | `GFxMovieEventHandler::vfunc_29` | yes |
| 30 | `0x1422da360` | `GFxMovieEventHandler::vfunc_30` | yes |
| 31 | `0x1422da420` | `GFxMovieEventHandler::vfunc_31` | yes |
| 32 | `0x1422da4e0` | `GFxMovieEventHandler::vfunc_32` | yes |
| 33 | `0x1422da5a0` | `GFxMovieEventHandler::vfunc_33` | yes |
| 34 | `0x1422da660` | `GFxMovieEventHandler::vfunc_34` | yes |
| 35 | `0x1422da720` | `GFxMovieEventHandler::vfunc_35` | yes |
| 36 | `0x1422da7e0` | `GFxMovieEventHandler::vfunc_36` | yes |
| 37 | `0x1422da8a0` | `GFxMovieEventHandler::vfunc_37` | yes |
| 38 | `0x1422da960` | `GFxMovieEventHandler::vfunc_38` | yes |
| 39 | `0x1422daa40` | `GFxMovieEventHandler::vfunc_39` | yes |

Vftable symbol(s): `??_7GFxMovieEventHandler@@6B@`

## GFxSceneService

**class** · size 0x40 (pin) · bases `efd::ISystemService`, `SingletonClass<GFxSceneService>` (source) · vftable `0x143109b80` · source `src/ms2/placeholder/gfxservice.h:61` · status full

RTTI `GFxSceneService` · TD `0x143a9fb68` · 1 RTTI vftables, 16 slots · 16 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `SingletonClass<`<br>`class GFxSceneService>` | 25 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nPrevSceneId` |  |
| +0x24 | `int` | `m_nSceneId` |  |
| +0x28 | `int` | `m_nPrevSubSceneId` |  |
| +0x2c | `int` | `m_nSubSceneId` |  |
| +0x30 | `UISceneEntity*` | `m_pSubScene` |  |
| +0x38 | `UISceneEntity*` | `m_pScene` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `OnPreInit` | `0x1422ba2f0` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pDependencyRegistrar)` |
| 1 | own | `OnInit` | `0x1422ba340` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 2 | own | `OnTick` | `0x1422ba360` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 3 | own | `OnShutdown` | `0x1422ba380` | `virtual efd::AsyncResult`<br>`OnShutdown()` |
| 4 | own | `GetDisplayName` | `0x1422b9d80` | `virtual const char*`<br>`GetDisplayName() const` |

### Vftable `0x143109b80` · subobject +0x0 · 16 slots

COL `0x1432ce4f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422ba540` | `GFxSceneService::DeleteThis` | - |
| 1 | `0x1422ba5c0` | `GFxSceneService::IncRefCount` | - |
| 2 | `0x1422ba500` | `GFxSceneService::DecRefCount` | - |
| 3 | `0x1422ba5a0` | `GFxSceneService::GetRefCount` | - |
| 4 | `0x1422ba690` | `GFxSceneService::TypeCast` | - |
| 5 | `0x1422ba640` | `GFxSceneService::TypeCast` | - |
| 6 | `0x1422ba590` | `GFxSceneService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1422ba4a0` | `GFxSceneService::~GFxSceneService` | - |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1422ba2f0` | `GFxSceneService::OnPreInit` | yes |
| 12 | `0x1422ba340` | `GFxSceneService::OnInit` | yes |
| 13 | `0x1422ba360` | `GFxSceneService::OnTick` | yes |
| 14 | `0x1422ba380` | `GFxSceneService::OnShutdown` | yes |
| 15 | `0x1422b9d80` | `GFxSceneService::GetDisplayName` | yes |

Vftable symbol(s): `??_7GFxSceneService@@6B@`

## GFxService

**class** · size 0x30 (pin) · bases `SingletonClass<GFxService>`, `efd::ISystemService` (source) · vftable `0x1431169d8` · source `src/ms2/placeholder/gfxservice.h:23` · status full

RTTI `GFxService` · TD `0x143aa04d0` · 1 RTTI vftables, 20 slots · 20 recovered slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // gfxservice.h - PLACEHOLDER for GFxService and GFxSceneService (RTTI .?AVGFxService@@ 0x30 bytes, .?AVGFxSceneService@@

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `SingletonClass<`<br>`class GFxService>` | 25 | -1 | 0 | 0 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `int` | `s_nCaptureBlock` | screenshots blocked while set |
| +0x20 | `GFxSysAlloc*` | `m_pSysAlloc` | Scaleform's system allocator |
| +0x28 | `CString` | `m_strFont` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxService` | `0x1422e9b40` | `virtual ~GFxService()` |
| 1 | own | `OnPreInit` | `0x1422e9e80` | `virtual efd::SyncResult`<br>`OnPreInit(efd::`<br>`IDependencyRegistrar*`<br>`pDependencyRegistrar)` |
| 2 | own | `OnInit` | `0x1422e9ed0` | `virtual efd::AsyncResult`<br>`OnInit()` |
| 3 | own | `OnTick` | `0x1422ea020` | `virtual efd::AsyncResult`<br>`OnTick()` |
| 4 | own | `OnShutdown` | `0x1422ea080` | `virtual efd::AsyncResult`<br>`OnShutdown()` |
| 5 | own | `GetDisplayName` | `0x1422e9c20` | `virtual const char*`<br>`GetDisplayName() const` |
| 16 | own | `vfunc_16` | `0x1422e9c40` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1422e9c90` | `virtual bool vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1422e9d90` | `virtual int vfunc_18(HWND`<br>`hWnd, UINT uMsg, WPARAM`<br>`wParam, LPARAM lParam)` |
| 19 | own | `vfunc_19` | `0x1422e9df0` | `virtual int vfunc_19(HWND`<br>`hWnd, UINT uMsg, WPARAM`<br>`wParam, LPARAM lParam)` |

### Vftable `0x1431169d8` · subobject +0x0 · 20 slots

COL `0x1432d0c90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422ea820` | `GFxService::DeleteThis` | - |
| 1 | `0x1422eaa70` | `GFxService::IncRefCount` | - |
| 2 | `0x1422ea7e0` | `GFxService::DecRefCount` | - |
| 3 | `0x1422eaa50` | `GFxService::GetRefCount` | - |
| 4 | `0x1422eab40` | `GFxService::TypeCast` | - |
| 5 | `0x1422eaaf0` | `GFxService::TypeCast` | - |
| 6 | `0x1422eaa30` | `GFxService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1422ea450` | `GFxService::~GFxService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1422e9e80` | `GFxService::OnPreInit` | yes |
| 12 | `0x1422e9ed0` | `GFxService::OnInit` | yes |
| 13 | `0x1422ea020` | `GFxService::OnTick` | yes |
| 14 | `0x1422ea080` | `GFxService::OnShutdown` | yes |
| 15 | `0x1422e9c20` | `GFxService::GetDisplayName` | yes |
| 16 | `0x1422e9c40` | `GFxService::vfunc_16` | yes |
| 17 | `0x1422e9c90` | `GFxService::vfunc_17` | yes |
| 18 | `0x1422e9d90` | `GFxService::vfunc_18` | yes |
| 19 | `0x1422e9df0` | `GFxService::vfunc_19` | yes |

Vftable symbol(s): `??_7GFxService@@6B@`

## GFxSysAlloc

**class** · size 0x10 (pin) · bases `Scaleform::SysAllocMalloc` (source) · vftable `0x143116a90` · source `src/ms2/placeholder/gfxsysalloc.h:14` · status partial

RTTI `GFxSysAlloc` · TD `0x143aa0530` · 1 RTTI vftables, 6 slots · flags: assumed-names, no-fields, rtti-vftables

> // gfxsysalloc.h - PLACEHOLDER for GFxSysAlloc (RTTI .?AVGFxSysAlloc@@, vftable 0x143116a90): the game's Scaleform system

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`SysAllocMalloc` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `Scaleform::`<br>`SysAllocBase_SingletonSupport<`<br>`class Scaleform::`<br>`SysAllocMalloc,`<br>`class Scaleform::`<br>`SysAlloc>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `Scaleform::SysAlloc` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `Scaleform::`<br>`SysAllocBase` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxSysAlloc` | `0x1422eabd0` | `virtual ~GFxSysAlloc()` |
| 1 | own | `Alloc` | - | `virtual void* Alloc(`<br>`Scaleform::UPInt size,`<br>`Scaleform::UPInt align)` |
| 2 | own | `Free` | - | `virtual void Free(void* ptr,`<br>`Scaleform::UPInt size,`<br>`Scaleform::UPInt align)` |
| 3 | own | `Realloc` | - | `virtual void* Realloc(void*`<br>`oldPtr, Scaleform::UPInt`<br>`oldSize, Scaleform::UPInt`<br>`newSize, Scaleform::UPInt`<br>`align)` |

### Vftable `0x143116a90` · subobject +0x0 · 6 slots

COL `0x1432d0da0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422eae60` | `GFxSysAlloc::~GFxSysAlloc` | yes |
| 1 | `0x1425899d0` | `Scaleform::SysAlloc::initHeapEngine` | - |
| 2 | `0x141808590` | `SysAllocBase_SingletonSupport::`<br>`shutdownHeapEngine` | - |
| 3 | `0x1422eac00` | `GFxSysAlloc::Alloc` | yes |
| 4 | `0x1422eadf0` | `GFxSysAlloc::Free` | yes |
| 5 | `0x1422eaca0` | `GFxSysAlloc::Realloc` | yes |

Vftable symbol(s): `??_7GFxSysAlloc@@6B@`

## GFxVideo

**class** · size 0x28 (pin) · bases `NiRefObject` (source) · vftable `0x143116e90` · source `src/ms2/placeholder/gfxvideo.h:14` · status partial

RTTI `GFxVideo` · TD `0x143aa05b0` · 1 RTTI vftables, 2 slots · flags: assumed-names, rtti-vftables

> // gfxvideo.h - PLACEHOLDER for GFxVideo (RTTI .?AVGFxVideo@@, bases NiRefObject / efd::MemObject, 0x28 bytes, vftable

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `Scaleform::Ptr<Scaleform::`<br>`GFx::Video::Video>` | `m_spVideo` |  |
| +0x18 | `Scaleform::Ptr<Scaleform::`<br>`GFx::Video::`<br>`MS2VideoSoundSystemDX8>` | `m_spSoundSystem` |  |
| +0x20 | `Scaleform::Thread::`<br>`ThreadPriority` | `m_eDecodePriority` | NormalPriority |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxVideo` | `0x1422ec3d0` | `virtual ~GFxVideo()` |

### Vftable `0x143116e90` · subobject +0x0 · 2 slots

COL `0x1432d0f78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1422ecc50` | `GFxVideo::~GFxVideo` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7GFxVideo@@6B@`

## GuideOccurContainer

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142f00c60` · source `src/ms2/placeholder/guideoccurcontainer.h:20` · status partial

RTTI `GuideOccurContainer` · TD `0x143a88d90` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // guideoccurcontainer.h - PLACEHOLDER for GuideOccurContainer (RTTI .?AVGuideOccurContainer@@, 0x40 bytes) and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::map<int, std::vector<MS2Ptr<`<br>`CGuideEntity> > >` | `m_byValue` |  |
| +0x28 | `std::vector<MS2Ptr<CGuideEntity> >` | `m_all` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GuideOccurContainer` | `0x141398330` | `virtual`<br>`~GuideOccurContainer(`<br>`) = default` |

### Vftable `0x142f00c60` · subobject +0x0 · 1 slots

COL `0x1432953e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141399580` | `GuideOccurContainer::~GuideOccurContainer` | yes |

Vftable symbol(s): `??_7GuideOccurContainer@@6B@`

## GuideTriggerEventGroup

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142f00c70` · source `src/ms2/placeholder/guideoccurcontainer.h:34` · status partial

RTTI `GuideTriggerEventGroup` · TD `0x143a88dc0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::set<int>` | `m_values` |  |
| +0x28 | `std::set<int>` | `m_subValues` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GuideTriggerEventGroup` | `0x141398370` | `virtual`<br>`~GuideTriggerEventGroup(`<br>`) = default` |

### Vftable `0x142f00c70` · subobject +0x0 · 1 slots

COL `0x143295460` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413995c0` | `GuideTriggerEventGroup::`<br>`~GuideTriggerEventGroup` | yes |

Vftable symbol(s): `??_7GuideTriggerEventGroup@@6B@`

## ICastingEventListener

**class** · size 0x8 (comment) · vftable `0x142dd2140` · source `src/ms2/placeholder/icastingeventlistener.h:9` · status full

RTTI `ICastingEventListener` · TD `0x143a6c010` · 1 RTTI vftables, 2 slots · flags: assumed-names, no-fields, rtti-vftables

> // icastingeventlistener.h - PLACEHOLDER for ICastingEventListener (RTTI .?AVICastingEventListener@@), the 8-byte

### Vftable `0x142dd2140` · subobject +0x0 · 2 slots

COL `0x14325c660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac3240` | `ICastingEventListener::OnCastingFinished` | - |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7ICastingEventListener@@6B@`

## IClientPlatform

**class** · size 0x8 (pin) · vftable `0x142e10008` · source `src/ms2/placeholder/iclientplatform.h:21` · status full

RTTI `IClientPlatform` · TD `0x143a72f68` · 1 RTTI vftables, 78 slots · 78 recovered slots · flags: assumed-names, no-fields, rtti-vftables

> // iclientplatform.h - PLACEHOLDER for IClientPlatform (RTTI .?AVIClientPlatform@@, vftable 0x142e10008, 78 slots).

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 3 | own | `vfunc_3` | - | `virtual const char* vfunc_3()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 4 | own | `vfunc_4` | - | `virtual int vfunc_4()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 10 | own | `vfunc_10` | - | `virtual void vfunc_10()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 11 | own | `vfunc_11` | - | `virtual void vfunc_11()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 12 | own | `vfunc_12` | - | `virtual int vfunc_12()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 13 | own | `vfunc_13` | - | `virtual CStringA vfunc_13()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 14 | own | `vfunc_14` | - | `virtual void vfunc_14()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 15 | own | `vfunc_15` | - | `virtual void vfunc_15()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 16 | own | `vfunc_16` | - | `virtual void vfunc_16()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 17 | own | `vfunc_17` | - | `virtual int vfunc_17()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 18 | own | `vfunc_18` | - | `virtual void vfunc_18(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(int a1,`<br>`void* a2, void* a3)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20(int a1, int`<br>`a2) MS2_ICLIENTPLATFORM_PURE` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(int nCode,`<br>`const char* pszFormat, ...)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 23 | own | `vfunc_23` | - | `virtual void vfunc_23(int nCode,`<br>`const char* pszFormat, ...)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 24 | own | `vfunc_24` | - | `virtual void vfunc_24()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 25 | own | `vfunc_25` | - | `virtual void vfunc_25(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 26 | own | `vfunc_26` | - | `virtual void vfunc_26(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 27 | own | `vfunc_27` | - | `virtual int vfunc_27()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 28 | own | `vfunc_28` | - | `virtual void* vfunc_28()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 29 | own | `vfunc_29` | - | `virtual void vfunc_29()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 30 | own | `vfunc_30` | - | `virtual void vfunc_30()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 31 | own | `vfunc_31` | - | `virtual void vfunc_31(CStringA`<br>`a1, int a2, int a3)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 32 | own | `vfunc_32` | - | `virtual void vfunc_32(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 33 | own | `vfunc_33` | - | `virtual void vfunc_33(__int64`<br>`a1) MS2_ICLIENTPLATFORM_PURE` |
| 34 | own | `vfunc_34` | - | `virtual int vfunc_34(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 35 | own | `vfunc_35` | - | `virtual int vfunc_35(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 36 | own | `vfunc_36` | - | `virtual int vfunc_36()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 37 | own | `vfunc_37` | - | `virtual int vfunc_37(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 38 | own | `vfunc_38` | - | `virtual void vfunc_38(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 39 | own | `vfunc_39` | - | `virtual bool vfunc_39(__int64`<br>`a1, int a2) MS2_ICLIENTPLATFORM_PURE` |
| 40 | own | `vfunc_40` | - | `virtual bool vfunc_40(__int64`<br>`a1) MS2_ICLIENTPLATFORM_PURE` |
| 41 | own | `vfunc_41` | - | `virtual bool vfunc_41(__int64`<br>`a1) MS2_ICLIENTPLATFORM_PURE` |
| 42 | own | `vfunc_42` | - | `virtual void vfunc_42(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 43 | own | `vfunc_43` | - | `virtual bool vfunc_43(int a1,`<br>`bool a2, int a3)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 44 | own | `vfunc_44` | `0x140c75d30` | `virtual void vfunc_44()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 45 | own | `vfunc_45` | `0x140c75d60` | `virtual void vfunc_45()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 46 | own | `vfunc_46` | - | `virtual int vfunc_46()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 47 | own | `vfunc_47` | - | `virtual void vfunc_47(CStringA`<br>`a1, CStringA a2)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 48 | own | `vfunc_48` | - | `virtual void vfunc_48(MS2Ptr<`<br>`CUserReportData> spReport)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 49 | own | `vfunc_49` | - | `virtual int vfunc_49()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 50 | own | `vfunc_50` | - | `virtual void vfunc_50()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 51 | own | `vfunc_51` | - | `virtual void vfunc_51()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 52 | own | `vfunc_52` | - | `virtual int vfunc_52(void* a1,`<br>`int a2) MS2_ICLIENTPLATFORM_PURE` |
| 53 | own | `vfunc_53` | - | `virtual int vfunc_53(void* a1,`<br>`int a2) MS2_ICLIENTPLATFORM_PURE` |
| 54 | own | `vfunc_54` | - | `virtual int vfunc_54(CStringW`<br>`a1, CStringW a2, int a3, CStringW`<br>`a4) MS2_ICLIENTPLATFORM_PURE` |
| 55 | own | `vfunc_55` | - | `virtual void vfunc_55(float a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 56 | own | `vfunc_56` | - | `virtual void vfunc_56(int a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 57 | own | `vfunc_57` | - | `virtual void vfunc_57(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 58 | own | `vfunc_58` | - | `virtual void vfunc_58(int a1, int`<br>`a2) MS2_ICLIENTPLATFORM_PURE` |
| 59 | own | `vfunc_59` | - | `virtual void vfunc_59(int a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 60 | own | `vfunc_60` | - | `virtual void vfunc_60(int a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 61 | own | `vfunc_61` | - | `virtual void vfunc_61()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 62 | own | `vfunc_62` | - | `virtual void vfunc_62()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 63 | own | `vfunc_63` | - | `virtual void vfunc_63(bool a1,`<br>`int a2, int a3)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 64 | own | `vfunc_64` | - | `virtual void vfunc_64(int a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 65 | own | `vfunc_65` | - | `virtual void vfunc_65(int a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 66 | own | `vfunc_66` | - | `virtual void vfunc_66()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 67 | own | `vfunc_67` | - | `virtual void vfunc_67()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 68 | own | `vfunc_68` | - | `virtual void vfunc_68()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 69 | own | `vfunc_69` | - | `virtual void vfunc_69()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 70 | own | `vfunc_70` | - | `virtual void vfunc_70()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 71 | own | `vfunc_71` | - | `virtual void vfunc_71(void* a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 72 | own | `vfunc_72` | - | `virtual void vfunc_72()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 73 | own | `vfunc_73` | - | `virtual void vfunc_73(int a1)`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 74 | own | `vfunc_74` | - | `virtual int vfunc_74()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 75 | own | `vfunc_75` | - | `virtual CStringA vfunc_75()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 76 | own | `vfunc_76` | - | `virtual CStringA vfunc_76()`<br>`MS2_ICLIENTPLATFORM_PURE` |
| 77 | own | `vfunc_77` | - | `virtual CStringA vfunc_77()`<br>`MS2_ICLIENTPLATFORM_PURE` |

### Vftable `0x142e10008` · subobject +0x0 · 78 slots

COL `0x143269ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 17 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 20 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 21 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 22 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 23 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 24 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 25 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 26 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 27 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 28 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 29 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 30 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 31 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 32 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 33 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 34 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 35 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 36 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 37 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 38 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 39 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 40 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 41 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 42 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 43 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 44 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 45 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 46 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 47 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 48 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 49 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 50 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 51 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 52 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 53 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 54 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 55 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 56 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 57 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 58 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 59 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 60 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 61 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 62 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 63 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 64 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 65 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 66 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 67 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 68 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 69 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 70 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 71 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 72 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 73 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 74 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 75 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 76 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 77 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7IClientPlatform@@6B@`

## IDataCheck

**class** · size unknown · vftable `0x142d8a8d8` · source `src/ms2/placeholder/crideedata.h:21` · status partial

RTTI `IDataCheck` · TD `0x143a63308` · 1 RTTI vftables, 1 slots · flags: size-unknown, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual int vfunc_0() = 0` |

### Vftable `0x142d8a8d8` · subobject +0x0 · 1 slots

COL `0x1432494e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7IDataCheck@@6B@`

## IEquipmentCutting

**class** · size 0x10 (pin) · bases `NiRefObject` (source) · vftable `0x142ec0578` · source `src/ms2/placeholder/cpriortycutting.h:21` · status partial

RTTI `IEquipmentCutting` · TD `0x143a841c8` · 1 RTTI vftables, 3 slots · flags: assumed-names, no-fields, rtti-vftables

> // cpriortycutting.h - PLACEHOLDER for IEquipmentCutting (RTTI, 0x10, vftable 0x142ec0578) and CPriortyCutting (RTTI,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~IEquipmentCutting` | `0x1411ff710` | `virtual`<br>`~IEquipmentCutting()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()`<br>`= 0` |

### Vftable `0x142ec0578` · subobject +0x0 · 3 slots

COL `0x14328bc10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411ff7a0` | `IEquipmentCutting::~IEquipmentCutting` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7IEquipmentCutting@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_1411ff4c0_equipmentcuttinginterface.cpp:46`

## IMessageListener

**class** · size unknown · vftable `0x142ea6a48` · source `src/ms2/placeholder/imessagelistener.h:15` · status partial

RTTI `IMessageListener` · TD `0x143a6ecb8` · 1 RTTI vftables, 1 slots · flags: assumed-names, size-unknown, no-fields, rtti-vftables

> // IMessageListener: RTTI .?AVIMessageListener@@, vftable 0x142ea6a48 = { _purecall }: an interface with one pure

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `OnMessage` | - | `virtual int OnMessage(UISwfEntity*`<br>`pSender, UIMsg* pMsg) = 0` |

### Vftable `0x142ea6a48` · subobject +0x0 · 1 slots

COL `0x1432869a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7IMessageListener@@6B@`

## InvokeEffectOption

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142d15a28` · source `src/ms2/placeholder/invokeeffectoption.h:9` · status full

RTTI `InvokeEffectOption` · TD `0x143a55418` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // invokeeffectoption.h - PLACEHOLDER for InvokeEffectOption (RTTI, 0x28 bytes): one stat option an invoke effect adds

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nA` | stat option type |
| +0x1c | `int` | `m_nB` | count |
| +0x20 | `float` | `m_fC` | rate |
| - | `int` | `m_pad_24` |  |

### Vftable `0x142d15a28` · subobject +0x0 · 1 slots

COL `0x1432290c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140280030` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7InvokeEffectOption@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140266860_sharedptredrecords.cpp:61`

## ItemAdditionalEffect

**struct** · size 0x48 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:281` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `ATL::CAtlArray<unsigned>` | `ids` | "id" |
| +0x20 | `ATL::CAtlArray<unsigned short>` | `levels` | "level" |
| +0x40 | `int` | `dropEffect` | "dropEffect" |
| - | `int` | `unknown44` |  |

## ItemCloset::SlotInfo

**struct** · size 0x30 (pin) · bases `CPtred` (source) · namespace `ItemCloset` · vftable `0x142d8c5b0` · source `src/ms2/placeholder/itemcloset.h:15` · status full

RTTI `SlotInfo::ItemCloset` · TD `0x143a63948` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // itemcloset.h - PLACEHOLDER for ItemCloset::SlotInfo (RTTI .?AUSlotInfo@ItemCloset@@, 0x30 bytes, base CPtred, vftable

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_itemId` |  |
| +0x20 | `int` | `m_20` | item id |
| +0x24 | `unsigned int` | `m_24` | equip slot (zero-extended into<br>FUN_140be4750) |
| +0x28 | `int` | `m_28` | rarity |

### Vftable `0x142d8c5b0` · subobject +0x0 · 1 slots

COL `0x14324a1e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407ab540` | `SlotInfo::ItemCloset::~ItemCloset` | - |

Vftable symbol(s): `??_7SlotInfo@ItemCloset@@6B@`

## ItemCloset::TabInfo

**struct** · size 0x50 (pin) · bases `CPtred` (source) · namespace `ItemCloset` · vftable `0x142cedec0` · source `src/ms2/placeholder/itemcloset.h:25` · status full

RTTI `TabInfo::ItemCloset` · TD `0x143a70258` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // 0x142d8c5b0) and ItemCloset::TabInfo (RTTI .?AUTabInfo@ItemCloset@@, 0x50 bytes, base CPtred, vftable 0x142df50e8).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int m_18, m_1c,` | `m_20` |  |
| +0x28 | `ATL::CAtlArray<MS2Ptr<SlotInfo> >` | `m_slots` |  |
| +0x48 | `CStringW` | `m_name` |  |

### Vftable `0x142df50e8` · subobject +0x0 · 1 slots

COL `0x143265170` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140be3fe0` | `TabInfo::ItemCloset::~ItemCloset` | - |

Vftable symbol(s): `??_7TabInfo@CBlackMarketTable@@6B@`, `??_7TabInfo@CShopCategoryTable@@6B@`, `??_7TabInfo@UGCCubeCategoryTable@@6B@`, `??_7TabInfo@ItemCloset@@6B@`, `??_7TabInfo@UILapenshardSystemDialog@@6B@`, `??_7TabInfo@UIPetSystemDialog@@6B@`

## ItemCustom

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d15a08` · source `src/ms2/placeholder/itemcustom.h:13` · status partial

RTTI `ItemCustom` · TD `0x143a553c8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // itemcustom.h - PLACEHOLDER for ItemCustom (RTTI .?AVItemCustom@@, 0x38 bytes), the <custom> child of an item model

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::Point3` | `unknown18` |  |
| +0x24 | `efd::Point3` | `unknown24` |  |
| +0x30 | `CString` | `name` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemCustom` | `0x14027e890` | `virtual ~ItemCustom()` |

### Vftable `0x142d15a08` · subobject +0x0 · 1 slots

COL `0x143228fc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140280070` | `Unk_ScalarDeletingDtor` | - |

Vftable symbol(s): `??_7ItemCustom@@6B@`

## ItemEffect

**struct** · size 0x30 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:191` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `enchantShape` | "enchantShape" (default 1) |
| +0x08 | `CString` | `idle` | "idle" |
| +0x10 | `CString` | `battleIdle` | "battleIdle" |
| +0x18 | `CString` | `characterIdle` | "characterIdle" |
| +0x20 | `CString` | `characterBattleIdle` | "characterBattleIdle" |
| +0x28 | `bool` | `sameBattleIdle` | idle == battleIdle (no case) |
| +0x29 | `bool` | `sameCharacterBattleIdle` | characterIdle ==<br>characterBattleIdle (no case) |

## ItemFunction

**struct** · size 0xf0 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:312` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `name` | (functionName) |
| +0x08 | `CStringW` | `name2` |  |
| +0x10 | `int arg0, arg1,` | `arg2` |  |
| - | `int` | `unknown1c` |  |
| +0x20 | `ItemFunctionArgs` | `parameter` |  |
| +0x90 | `CXmlData` | `xml` |  |

## ItemFunctionArgs

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:297` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CStringW` | `text` |  |
| +0x08 | `ATL::CAtlArray<CStringW>` | `args` |  |
| +0x28 | `ATL::CAtlMap<int, int>` | `values` |  |

## ItemFusion

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:271` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `fusionable` |  |
| - | `int` | `unknown4` |  |

## ItemHousing

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142d5c058` · source `src/ms2/placeholder/citemdata.h:243` · status full

RTTI `ItemHousing` · TD `0x143a5d2f8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // <housing> block (RTTI .?AVItemHousing@@, vftable 0x142d5c058 holds only the destructor). Its constructor, XML

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `price` | price table |
| +0x20 | `std::vector<`<br>`unsigned>` | `categoryTag` | "categoryTag" |
| +0x38 | `ItemHousingFilter` | `filter` | "filter" (default 100) |
| +0x3c | `ItemHousingCategory` | `categoryIndex` | "categoryIndex"<br>(default 10000) |
| +0x40 | `int` | `priceCount` | price table (default<br>1) |
| +0x44 | `unsigned` | `trophyID` | "trophyID" |
| +0x48 | `unsigned` | `trophyLevel` | "trophyLevel" (default<br>1) |
| +0x4c | `unsigned short` | `interiorLevel` | "interiorLevel"<br>(default 1) |
| +0x4e | `bool` | `hasPrice` | the price table has<br>the item |
| +0x50 | `unsigned` | `setItemID` | "setItemID" |
| +0x54 | `bool` | `doNotInstallBlueprint` | "doNotInstallBlueprint" |
| +0x58 | `int` | `itemId` |  |

### Vftable `0x142d5c058` · subobject +0x0 · 1 slots

COL `0x14323ba10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140552b60` | `ItemHousing::~ItemHousing` | - |

Vftable symbol(s): `??_7ItemHousing@@6B@`

## ItemInstallData

**struct** · size 0x60 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:141` · status full

flags: assumed-names

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `asset` | "asset" |
| +0x08 | `CString` | `preset` | "preset" |
| +0x10 | `int` | `space` | "space": placement mask, tested<br>as (space & CFieldData indoor<br>mask) == mask |
| +0x14 | `int` | `placeable` | "placeable" |
| +0x18 | `int` | `stackable` | "stackable" |
| +0x1c | `int` | `attachable` | "attachable" |
| +0x20 | `int` | `wall` | "wall" |
| +0x24 | `int` | `cubeProp` | "cubeProp" |
| +0x28 | `int` | `animatable` | "animatable" |
| +0x2c | `int` | `generatePhysX` | "generatePhysX" |
| +0x30 | `int` | `unchangeable` | "unchangeable" |
| +0x34 | `int` | `cannotStackAttach` | "cannotStackAttach" |
| +0x38 | `unsigned` | `objCode` | "objCode" (read as unsigned,<br>0x140873220) |
| +0x3c | `float` | `staticAngle` | "staticAngle" |
| +0x40 | `efd::Point3` | `physXdimension` | "physXdimension" "%.6f, %.6f,<br>%.6f" |
| +0x4c | `int` | `unknown4c` | alignment |
| +0x50 | `CString` | `mapAttribute` | "mapAttribute" |
| +0x58 | `int` | `propCollisionGroup` | "propCollisionGroup" |
| +0x5c | `bool` | `useInstancing` | "useInstancing" (default true) |

## ItemLimit

**struct** · size 0x70 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:107` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `levelLimit` | "levelLimit" (default<br>1) |
| +0x04 | `unsigned` | `genderLimit` | "genderLimit" (default<br>2 = both) |
| +0x08 | `ATL::CAtlArray<`<br>`unsigned>` | `jobLimit` |  |
| +0x28 | `ATL::CAtlArray<`<br>`unsigned>` | `disableJobLimit` |  |
| +0x48 | `std::set<int>` | `recommendJobs` |  |
| +0x58 | `ItemTransferType` | `transferType` |  |
| +0x5c | `int` | `transferTypeVersion` |  |
| +0x60 | `bool` | `shopSell` |  |
| +0x64 | `ItemEnableBreak` | `enableBreak` |  |
| +0x68 | `bool` | `enableRegisterMeratMarket` |  |
| +0x69 | `bool` | `exceptEnchant` |  |
| +0x6a | `bool` | `flag6a` | "vip" |
| +0x6b | `bool` | `wedding` |  |
| +0x6c | `int` | `vipLevel` |  |

## ItemMaterial

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:38` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `unknown0` |  |
| - | `int` | `attack` |  |

## ItemMusicScore

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142d5c068` · source `src/ms2/placeholder/citemdata.h:214` · status full

RTTI `ItemMusicScore` · TD `0x143a5d320` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // The <MusicScore> block of a music score item (RTTI ItemMusicScore, 0x40 bytes, vftable 0x142d5c068). Ctor, reader,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `playCount` | "playCount" |
| - | `int` | `unknown1c` |  |
| +0x20 | `int` | `masteryValueMax` | "masteryValueMax" |
| +0x24 | `bool` | `isCustomNote` | "isCustomNote" |
| +0x28 | `int` | `recommendCategoryId` | "recommendCategoryId" (a music book<br>id) |
| +0x2c | `int` | `noteLengthMax` | "noteLengthMax" |
| +0x30 | `CString` | `fileName` | "fileName" |
| +0x38 | `int` | `playTime` | "playTime" |

### Vftable `0x142d5c068` · subobject +0x0 · 1 slots

COL `0x14323ba90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140552be0` | `ItemMusicScore::~ItemMusicScore` | - |

Vftable symbol(s): `??_7ItemMusicScore@@6B@`

## ItemPeriod

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:87` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `usePeriod` | "usePeriod" |
| +0x08 | `CMsTime` | `expiration` | "expirationPeriod"<br>(y-m-d-h-m-s) |
| +0x18 | `ItemExpirationType` | `expirationType` | "expirationType" |
| +0x1c | `unsigned` | `numberOfWeeksMonths` | "numberOfWeeksMonths" |
| +0x20 | `CStringW` | `termTag` |  |

## ItemProperty

**struct** · size 0x98 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:49` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `slotIcon` |  |
| +0x08 | `bool` | `flag08` |  |
| +0x09 | `bool` | `flag09` | (CItemData +0x79 is<br>set from it) |
| +0x0c | `int` | `collection` |  |
| +0x10 | `int` | `doNotPreview` |  |
| +0x14 | `int` | `applyFatiguePenalty` |  |
| +0x18 | `unsigned` | `slotMax` | (default 1; clamped to<br>99999 on read) |
| - | `int` | `unknown1c` |  |
| +0x20 | `CString` | `movie` |  |
| +0x28 | `CString` | `category` |  |
| +0x30 | `CString` | `blackMarketCategory` |  |
| +0x38 | `unsigned` | `gearScore` |  |
| +0x3c | `bool` | `remakeDisable` |  |
| +0x40 | `int` | `tradableCountDeduction` |  |
| +0x44 | `int` | `unlimitedEnchantMaxGrade` |  |
| +0x48 | `unsigned` | `socketDataId` |  |
| +0x4c | `int` | `rePackingLimitCount` |  |
| +0x50 | `int` | `rePackingItemConsumeCount` |  |
| +0x58 | `ATL::CAtlArray<int>` | `rePackingScrollID` |  |
| +0x78 | `bool` | `moveDisable` |  |
| +0x80 | `std::vector<`<br>`__int64>` | `sellPrice` | <sell price>: one<br>value or six |

## ItemSkill

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:26` · status full

flags: assumed-names, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `skillId` | "skillID" |
| +0x04 | `unsigned short` | `skillLevel` | "skillLevel" (default 1) |
| - | `unsigned short` | `unknown6` |  |

## ItemSlotBinder

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142e2b9e0` · source `src/ms2/placeholder/itemslotbinder.h:13` · status partial

RTTI `ItemSlotBinder` · TD `0x143a75d60` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // itemslotbinder.h - PLACEHOLDER for ItemSlotBinder (RTTI .?AVItemSlotBinder@@, 0x40 bytes, base CPtred, own

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_18` | owner name |
| +0x20 | `unsigned` | `m_20` | running slot counter |
| +0x24 | `int` | `m_24` | 0x11 |
| +0x28 | `int` | `m_28` | 0x800 |
| - | `int` | `m_2c` |  |
| +0x30 | `std::set<CString>` | `m_slots` | names of the bound slots (16 bytes) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemSlotBinder` | `0x140d43260` | `virtual ~ItemSlotBinder(`<br>`)` |

### Vftable `0x142e2b9e0` · subobject +0x0 · 1 slots

COL `0x14326f748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d43de0` | `ItemSlotBinder::~ItemSlotBinder` | yes |

Vftable symbol(s): `??_7ItemSlotBinder@@6B@`

## ItemUccMesh

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/citemdata.h:181` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `mesh` | "mesh" |

## ItemUtilTransfer::TOutBindingParam

**struct** · size 0x30 (pin) · bases `CPtred` (source) · namespace `ItemUtilTransfer` · vftable `0x142dcb170` · source `src/ms2/placeholder/itemutiltransfer.h:6` · status full

RTTI `name` · TD `0x143a6aff8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // ItemUtilTransfer::TOutBindingParam: RTTI name; ctor 0x140a69c70.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `kind` |  |
| +0x20 | `CStringW` | `name` |  |
| +0x28 | `__int64` | `characterId` |  |

### Vftable `0x142dcb170` · subobject +0x0 · 1 slots

COL `0x14325a688` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a6a010` | `TOutBindingParam::ItemUtilTransfer::`<br>`~ItemUtilTransfer` | - |

Vftable symbol(s): `??_7TOutBindingParam@ItemUtilTransfer@@6B@`

## IUgcViewer

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142f8eb98` · source `src/ms2/placeholder/cugcuploadctrl.h:29` · status full

RTTI `IUgcViewer` · TD `0x143a97bd0` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual int vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual int vfunc_3(MS2Ptr<`<br>`CUploadFile> spFile) = 0` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4() = 0` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(COutPacket&`<br>`packet)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(void* p)` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(MS2Ptr<IUgcProxy>`<br>`spProxy, int nKind)` |
| 9 | own | `vfunc_9` | - | `virtual int vfunc_9()` |
| 10 | own | `vfunc_10` | - | `virtual __int64 vfunc_10()` |
| 11 | own | `vfunc_11` | - | `virtual CString vfunc_11() = 0` |
| 12 | own | `vfunc_12` | - | `virtual void vfunc_12(__int64 itemUid)` |

### Vftable `0x142f8eb98` · subobject +0x0 · 13 slots

COL `0x1432bc5d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1418a7060` | `IUgcViewer::~IUgcViewer` | - |
| 1 | `0x1418a71e0` | `IUgcViewer::vfunc_1` | yes |
| 2 | `0x1418a70a0` | `IUgcViewer::vfunc_2` | yes |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x1418a71d0` | `IUgcViewer::vfunc_5` | yes |
| 6 | `0x1418a71a0` | `IUgcViewer::vfunc_6` | yes |
| 7 | `0x1418a71b0` | `IUgcViewer::vfunc_7` | yes |
| 8 | `0x1418a70b0` | `IUgcViewer::vfunc_8` | yes |
| 9 | `0x1418a7180` | `IUgcViewer::vfunc_9` | yes |
| 10 | `0x1418a7170` | `IUgcViewer::vfunc_10` | yes |
| 11 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 12 | `0x1418a71c0` | `IUgcViewer::vfunc_12` | yes |

Vftable symbol(s): `??_7IUgcViewer@@6B@`

## IWorldServiceCallback

**class** · size 0x8 (pin) · vftable `0x142dc3a78` · source `src/ms2/placeholder/iworldservicecallback.h:10` · status full

RTTI `name` · TD `0x143a6a470` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: assumed-names, no-fields, rtti-vftables

> // iworldservicecallback.h - PLACEHOLDER for IWorldServiceCallback (RTTI name; vftable 0x142dc3a78, 8 slots, ctor

### Vftable `0x142dc3a78` · subobject +0x0 · 8 slots

COL `0x1432587c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a184c0` | `IWorldServiceCallback::vfunc_0` | - |
| 1 | `0x140a184d0` | `IWorldServiceCallback::vfunc_1` | - |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x140a18530` | `IWorldServiceCallback::vfunc_3` | - |
| 4 | `0x140a18540` | `IWorldServiceCallback::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7IWorldServiceCallback@@6B@`

## MentoringDataTable

**class** · size 0x38 (pin) · bases `TSingleton<MentoringDataTable>` (source) · vftable `0x142d76f68` · source `src/ms2/placeholder/mentoringdatatable.h:13` · status partial

RTTI `MentoringDataTable` · TD `0x143a61348` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // mentoringdatatable.h - MentoringDataTable (RTTI .?AVMentoringDataTable@@, 0x38 bytes): the mentoring rewards read from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`MentoringDataTable>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nMentorRewardCoin` |  |
| - | `int` | `m_pad_c` |  |
| +0x10 | `std::vector<unsigned int>` | `m_attendRewardCoins` |  |
| +0x28 | `unsigned int` | `m_nMaxMentorDailyRewardCoin` |  |
| +0x2c | `unsigned int` | `m_nMaxMenteeDailyRewardCoin` |  |
| +0x30 | `bool` | `m_bShowIcon` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MentoringDataTable` | - | `virtual ~MentoringDataTable(`<br>`)` |

### Vftable `0x142d76f68` · subobject +0x0 · 1 slots

COL `0x143243d08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14069c280` | `MentoringDataTable::~MentoringDataTable` | yes |

Vftable symbol(s): `??_7MentoringDataTable@@6B@`

## MergePoolEntry

**class** · size 0x18 (comment) · vftable unknown · source `src/ms2/placeholder/citemmergeoptionproxy.h:58` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `MS2Ptr<T>` | `m_spOption` |  |
| - | `int` | `m_nWeight` |  |

## MergePoolRecord

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/citemmergeoptionproxy.h:64` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `std::map<unsigned, MergePoolEntry<T> >` | `m_pool` |  |
| - | `int` | `m_nTotal` |  |

## MeshInstancing

**class** · size 0xd8 (pin) · vftable `0x142f18448` · source `src/ms2/placeholder/meshinstancing.h:70` · status partial

RTTI `MeshInstancing` · TD `0x143a828a8` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::SmartPointer<egf::Entity>` | `source` |  |
| - | `egf::EntityID id10,` | `id18` |  |
| - | `unsigned` | `capacity` |  |
| - | `bool unknown24, dirty, flag26, flag27, flag28,`<br>`ready, flag2a,` | `flag2b` |  |
| +0x30 | `NiPointer<NiNode>` | `root` |  |
| +0x38 | `Unk_MeshInstancingConfig` | `config` |  |
| +0xa8 | `efd::vector<NiMesh*>` | `meshes` |  |
| +0xc0 | `std::map<egf::EntityID, Unk_MeshInstanceEntry>` | `entries` |  |
| - | `int` | `mode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MeshInstancing` | - | `virtual ~MeshInstancing()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |

### Vftable `0x142f18448` · subobject +0x0 · 2 slots

COL `0x14329bd18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14147d7c0` | `MeshInstancing::~MeshInstancing` | yes |
| 1 | `0x14147c600` | `MeshInstancing::vfunc_1` | yes |

Vftable symbol(s): `??_7MeshInstancing@@6B@`

## MS2BoxPtr

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/cquestnavigationmap.h:54` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_00` |  |
| - | `T*` | `m_p` |  |

## MS2Color

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/ms2color.h:5` · status full

RTTI `names`

> // RTTI names this value type MS2Color in Common::Constants::Values<MS2Color>.

## MS2Colors

**struct** · size unknown · bases `ATL::CAtlArray<unsigned long>` (source) · vftable unknown · source `src/ms2/placeholder/clientconstants.h:20` · status partial

flags: size-unknown

## MS2MemFile

**class** · size 0x40 (pin) · bases `efd::FileCommon` (source) · vftable `0x142f46710` · source `src/ms2/placeholder/ms2memfile.h:16` · status partial

RTTI `MS2MemFile` · TD `0x143a91fb0` · 1 RTTI vftables, 14 slots · flags: assumed-names, rtti-vftables

> // ms2memfile.h - PLACEHOLDER for MS2MemFile (RTTI .?AVMS2MemFile@@, 0x40 bytes, vftable 0x142f46710). NOT an original

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::FileCommon` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::File` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::BinaryStream` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `unsigned int` | `m_uiPos` | read position |
| +0x30 | `Unk_PayloadPtr<`<br>`CFileBuffer>` | `m_buffer` | the shared CFileBuffer<br>handle |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2MemFile` | `0x141627050` | `virtual ~MS2MemFile()` |
| 6 | own | `SetEndianSwap` | `0x141627210` | `virtual void SetEndianSwap(`<br>`bool bDoSwap)` |
| 7 | own | `Flush` | `0x1416271a0` | `virtual bool Flush()` |
| 8 | own | `Seek` | `0x141627090` | `virtual bool Seek(int`<br>`iOffset, SeekOrigin`<br>`eSeekFrom)` |
| 9 | own | `GetFileSize` | `0x1416271c0` | `virtual unsigned int`<br>`GetFileSize() const` |
| 12 | own | `FUN_141627270` | - | `virtual unsigned int`<br>`FUN_141627270(void* pDest,`<br>`unsigned int nBytes)` |
| 13 | own | `FUN_141627370` | - | `virtual unsigned int`<br>`FUN_141627370(const void*`<br>`pSrc, unsigned int nBytes)` |

### Vftable `0x142f46710` · subobject +0x0 · 14 slots

COL `0x1432ad230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416297e0` | `MS2MemFile::~MS2MemFile` | yes |
| 1 | `0x14209ce70` | `efd::BFileCommon` | - |
| 2 | `0x1420b18f0` | `efd::File::Seek` | - |
| 3 | `0x1420b7e00` | `efd::BinaryStream::GetPosition` | - |
| 4 | `0x1420b7e70` | `efd::BinaryStream::Read` | - |
| 5 | `0x1420b7f30` | `efd::BinaryStream::Write` | - |
| 6 | `0x141627210` | `MS2MemFile::SetEndianSwap` | yes |
| 7 | `0x1416271a0` | `MS2MemFile::Flush` | yes |
| 8 | `0x141627090` | `MS2MemFile::Seek` | yes |
| 9 | `0x1416271c0` | `MS2MemFile::GetFileSize` | yes |
| 10 | `0x14209cef0` | `efd::FileCommon::eof` | - |
| 11 | `0x14209cee0` | `efd::FileCommon::IsGood` | - |
| 12 | `0x141627270` | `MS2MemFile::FUN_141627270` | yes |
| 13 | `0x141627370` | `MS2MemFile::FUN_141627370` | yes |

Vftable symbol(s): `??_7MS2MemFile@@6B@`

## MS2PropertyVisualizationService

**class** · size 0xa8 (pin) · bases `egmVisualizers::PropertyVisualizationService` (source) · vftable `0x142f1e618` · source `src/ms2/placeholder/ms2propertyvisualizationservice.h:12` · status partial

RTTI `MS2PropertyVisualizationService` · TD `0x143a8bf40` · 1 RTTI vftables, 16 slots · flags: assumed-names, no-fields, rtti-vftables

> // ms2propertyvisualizationservice.h - PLACEHOLDER for MS2PropertyVisualizationService (RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egmVisualizers::`<br>`PropertyVisualizationService` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetDisplayName` | `0x1414a5680` | `virtual const char*`<br>`GetDisplayName() const` |

### Vftable `0x142f1e618` · subobject +0x0 · 16 slots

COL `0x14329d520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14149fe20` | `egmVisualizers::`<br>`PropertyVisualizationService::DeleteThis` | - |
| 1 | `0x1414a5a10` | `egmVisualizers::`<br>`PropertyVisualizationService::IncRefCount` | - |
| 2 | `0x14149fd10` | `egmVisualizers::`<br>`PropertyVisualizationService::DecRefCount` | - |
| 3 | `0x1414a5960` | `egmVisualizers::`<br>`PropertyVisualizationService::GetRefCount` | - |
| 4 | `0x1414a6b00` | `MS2PropertyVisualizationService::TypeCast` | - |
| 5 | `0x1414a6ab0` | `MS2PropertyVisualizationService::TypeCast` | - |
| 6 | `0x1414a5660` | `MS2PropertyVisualizationService::`<br>`GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141498b20` | `MS2PropertyVisualizationService::`<br>`~MS2PropertyVisualizationService` | - |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x14228c550` | `egmVisualizers::`<br>`PropertyVisualizationService::OnPreInit` | - |
| 12 | `0x14209cf40` | `efd::ISystemService::OnInit` | - |
| 13 | `0x14209cf90` | `efd::ISystemService::OnTick` | - |
| 14 | `0x14228c700` | `egmVisualizers::`<br>`PropertyVisualizationService::OnShutdown` | - |
| 15 | `0x1414a5680` | `MS2PropertyVisualizationService::`<br>`GetDisplayName` | yes |

Vftable symbol(s): `??_7MS2PropertyVisualizationService@@6B@`

## MS2Ptr

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/ascript.h:23` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| +0x08 | `T*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/questnavigation.cpp:57`, `src/ms2/placeholder/tusercommandinfo.h:18`

## MS2ShimmerSortProcessor

**class** · size 0xc0 (pin) · bases `NiShaderSortProcessor` (source) · vftable `0x142f52230` · source `src/ms2/placeholder/ms2renderprocessors.h:36` · status partial

RTTI `MS2ShimmerSortProcessor` · TD `0x143a93340` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiShaderSortProcessor` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiAlphaSortProcessor` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiBackToFrontSortProcessor` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `NiMaterialPtr` | `m_spMaterial` |  |
| +0xb8 | `NiMaterialPtr` | `m_spSkinnedMaterial` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `PreRenderProcessList` | `0x14150c5e0` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142f52230` · subobject +0x0 · 6 slots

COL `0x1432afe50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b0150` | `MS2ShimmerSortProcessor::`<br>`~MS2ShimmerSortProcessor` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416b0e30` | `MS2ShimmerSortProcessor::GetRTTI` | - |
| 3 | `0x14150c5e0` | `MS2ShimmerSortProcessor::PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d2b140` | `NiShaderSortProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2ShimmerSortProcessor@@6B@`

## MS2SvrNewTag

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/ms2svrptr.h:11` · status stub

flags: size-unknown

## MS2Tick

**struct** · size unknown · vftable unknown · source `src/ms2/placeholder/clientconstants.h:18` · status partial

RTTI `names` · flags: size-unknown, offsets-incomplete

> // and their Object / Value<T> / Values<T> members. RTTI names: Common::Constants::Value<MS2Tick\|MS2Color\|...>.

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned` | `value` |  |

## MS2VelocityMaterialSwapProcessor

**class** · size 0x28 (pin) · bases `NiMaterialSwapProcessor` (source) · vftable `0x142f521f8` · source `src/ms2/placeholder/ms2renderprocessors.h:17` · status partial

RTTI `MS2VelocityMaterialSwapProcessor` · TD `0x143a93308` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiMaterialSwapProcessor` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiRenderListProcessor` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `int` | `m_nMode` | (not set by the ctor) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~MS2VelocityMaterialSwapProcessor` | `0x1416af0e0` | `virtual`<br>`~MS2VelocityMaterialSwapProcessor(`<br>`) = default` |
| 1 | own | `PreRenderProcessList` | `0x1415154d0` | `virtual void`<br>`PreRenderProcessList(`<br>`const NiVisibleArray*`<br>`pkInput,`<br>`NiVisibleArray&`<br>`kOutput, void*`<br>`pvExtraData)` |

### Vftable `0x142f521f8` · subobject +0x0 · 6 slots

COL `0x1432afdb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b01b0` | `MS2VelocityMaterialSwapProcessor::`<br>`~MS2VelocityMaterialSwapProcessor` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416b0e40` | `MS2VelocityMaterialSwapProcessor::GetRTTI` | - |
| 3 | `0x1415154d0` | `MS2VelocityMaterialSwapProcessor::`<br>`PreRenderProcessList` | yes |
| 4 | `0x141d28230` | `NiRenderListProcessor::PostRenderProcessList` | - |
| 5 | `0x141d282b0` | `NiRenderListProcessor::ReleaseCaches` | - |

Vftable symbol(s): `??_7MS2VelocityMaterialSwapProcessor@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiupperhuddialog.cpp:1352`

## NiGFxExternalInterfaceDelegate

**class** · size 0x30 (comment) · bases `Scaleform::GFx::ExternalInterface` (source) · vftable unknown · source `src/ms2/placeholder/nigfxexternalinterfacedelegate.h:11` · status full

flags: assumed-names

> // nigfxexternalinterfacedelegate.h - PLACEHOLDER for NiGFxExternalInterfaceDelegate<T> (RTTI

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `T*` | `m_pObj` |  |
| +0x20 | `Callback_t` | `m_pfn` | (16 bytes: pointer + this adjustment) |

## NMChatSessionTarget

**struct** · size 0x10 (pin) · vftable unknown · source `src/ms2/placeholder/nmfunc.h:116` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `uIDCode` |  |
| - | `unsigned int` | `uVirtualIDCode` |  |
| - | `unsigned int` | `n0c` |  |

## NMFriendKey

**struct** · size 0x18 (pin) · vftable unknown · source `src/ms2/placeholder/nmfunc.h:125` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned __int64` | `uIDCode` |  |
| - | `unsigned int` | `n08` |  |
| - | `unsigned int` | `n0c` |  |
| - | `unsigned int` | `n10` |  |
| - | `unsigned int` | `n14` |  |

## NMKey64

**struct** · size 0x8 (pin) · vftable unknown · source `src/ms2/placeholder/nmfunc.h:109` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `unsigned int` | `nLow` |  |
| - | `unsigned int` | `nHigh` |  |

## NoiseBrush

**class** · size 0x98 (pin) · bases `EditBrush` (source) · vftable `0x142eb91b0` · source `src/ms2/placeholder/editbrush.h:65` · status full

RTTI `EditBrush` · TD `0x143a831e8` · 1 RTTI vftables, 10 slots · 10 recovered slots · flags: rtti-vftables

> // editbrush.h - the deco-edit brush classes (RTTI EditBrush / PaintBrush / NoiseBrush). NOT an original header. Owning

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `EditBrush` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `float` | `m_fRadius` |  |
| +0x7c | `efd::Point2` | `m_vScale` |  |
| +0x84 | `efd::Point2` | `m_vRotation` |  |
| +0x90 | `NiMeshPtr` | `m_spMesh` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NoiseBrush` | `0x141197b00` | `virtual ~NoiseBrush()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(float`<br>`fRadius)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(efd::`<br>`Point2 v)` |
| 9 | own | `vfunc_9` | - | `virtual void vfunc_9(efd::`<br>`Point2 v)` |

### Vftable `0x142eb91b0` · subobject +0x0 · 10 slots

COL `0x143289e68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411986b0` | `NoiseBrush::~NoiseBrush` | yes |
| 1 | `0x141197b40` | `NoiseBrush::vfunc_1` | yes |
| 2 | `0x141197ba0` | `NoiseBrush::vfunc_2` | yes |
| 3 | `0x141197c60` | `NoiseBrush::vfunc_3` | yes |
| 4 | `0x141197cd0` | `NoiseBrush::vfunc_4` | yes |
| 5 | `0x141197e60` | `NoiseBrush::vfunc_5` | yes |
| 6 | `0x141197e70` | `NoiseBrush::vfunc_6` | yes |
| 7 | `0x1411987d0` | `EditBrush::vfunc_7` | yes |
| 8 | `0x141197eb0` | `NoiseBrush::vfunc_8` | yes |
| 9 | `0x141197ed0` | `NoiseBrush::vfunc_9` | yes |

Vftable symbol(s): `??_7NoiseBrush@@6B@`

## NoticeMessage

**class** · size 0x70 (pin) · vftable unknown · source `src/ms2/placeholder/effectquery.h:52` · status full

flags: assumed-names

> // effectquery.h - PLACEHOLDER for NoticeMessage (name from the v2525 reference decomp, unconfirmed by RTTI): the

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `CString` | `m_strName` | effect file name |
| +0x08 | `int` | `m_nObject` | owner object (player<br>manager lookup); ctor 9 |
| +0x10 | `efd::SmartPointer<`<br>`NiAVObject>` | `m_spNode` |  |
| +0x18 | `void*` | `m_p18` | (magicdata: the transform<br>to play at) |
| +0x20 | `void*` | `m_p20` |  |
| +0x28 | `void*` | `m_p28` | (magicdata: where the<br>spawned ids are collected) |
| +0x30 | `bool` | `m_bFlag30` |  |
| +0x31 | `bool` | `m_bFlag31` | hidden (CanShow) |
| +0x32 | `bool` | `m_bFlag32` |  |
| +0x33 | `bool` | `m_bFlag33` |  |
| +0x34 | `bool` | `m_bFlag34` | ctor true |
| +0x38 | `unsigned __int64` | `m_n38` |  |
| +0x40 | `Unk_NoticeCallbackPtr` | `m_callback` |  |
| +0x48 | `int` | `m_nMode48` | ctor 6 |
| +0x4c | `int` | `m_n4c` |  |
| +0x50 | `int` | `m_nObjectCode` |  |
| +0x54 | `int` | `m_nActor` | the owner actor id<br>(WorldService<br>FUN_141bd1180) |
| +0x58 | `GameObject*` | `m_pOwner` |  |
| +0x60 | `int` | `m_nLookupId` | (WorldService<br>FUN_141bd1180) |
| +0x68 | `double` | `m_dTimestamp` |  |

*Other unit-local views:* `src/ms2/client/ms2/additionalcli_1.cpp:37`, `src/ms2/client/ms2/avatarpc.cpp:189`, `src/ms2/client/ms2/breakableobject.cpp:42`, `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2491`, `src/ms2/client/ms2/dropitem.cpp:152`, `src/ms2/client/ms2/entityvibrator.cpp:28`, `src/ms2/client/ms2/functioncubeobject.cpp:350`, `src/ms2/client/ms2/getexp.cpp:46`, `src/ms2/client/ms2/guideaction.cpp:59`, `src/ms2/client/ms2/liftableobject.cpp:19`, `src/ms2/client/ms2/magicdata.cpp:646`, `src/ms2/client/ms2/pc.cpp:258`

## NotifyChangeActiveMyCodiTab

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142ec0418` · source `src/ms2/placeholder/notifychangeactivemycoditab.h:10` · status partial

RTTI `NotifyChangeActiveMyCodiTab` · TD `0x143a7d060` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // notifychangeactivemycoditab.h - NotifyChangeActiveMyCodiTab (RTTI, 0x20, vftable 0x142ec0418). Split out of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned char` | `m_nActive` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4d30` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142ec0418` · subobject +0x0 · 2 slots

COL `0x14328bb00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411f86a0` | `NotifyChangeActiveMyCodiTab::`<br>`~NotifyChangeActiveMyCodiTab` | - |
| 1 | `0x140db4d30` | `NotifyChangeActiveMyCodiTab::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeActiveMyCodiTab@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uibeautyshopdialog.cpp:145`, `src/ms2/client/ms2/uibeautyshopstyledialog.cpp:106`, `src/ms2/client/ms2/uiitemcoloringdialog.cpp:75`, `src/ms2/client/ms2/uiitemeditdialog.cpp:49`

## NotifyChangedTokenMoney

**class** · size 0x30 (pin) · bases `NotifyObject` (source) · vftable `0x142f5fb70` · source `src/ms2/placeholder/notifychangedtokenmoney.h:12` · status partial

RTTI `NotifyChangedTokenMoney` · TD `0x143a7d570` · 1 RTTI vftables, 2 slots · flags: assumed-names, rtti-vftables

> // notifychangedtokenmoney.h - PLACEHOLDER for NotifyChangedTokenMoney (RTTI .?AVNotifyChangedTokenMoney@@ : NotifyObject,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | the token kind |
| +0x20 | `__int64` | `m_nValue` | the new amount |
| +0x28 | `__int64` | `m_nDelta` | the change |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyChangedTokenMoney` | - | `virtual`<br>`~NotifyChangedTokenMoney(`<br>`)` |
| 1 | own | `GetTypeName` | `0x140db4610` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142f5fb70` · subobject +0x0 · 2 slots

COL `0x1432b31f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417478d0` | `NotifyChangedTokenMoney::`<br>`~NotifyChangedTokenMoney` | yes |
| 1 | `0x140db4610` | `NotifyChangedTokenMoney::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangedTokenMoney@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:819`, `src/ms2/client/ms2/uishopdialog.cpp:160`, `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:303`

## NotifyChangeServer

**class** · size 0x18 (pin) · bases `NotifyObject` (source) · vftable `0x142ffedd8` · source `src/ms2/placeholder/notifyworld.h:10` · status partial

RTTI `NotifyChangeServer` · TD `0x143a9edb0` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

> // notifyworld.h - the NotifyObject messages WorldService posts (RTTI .?AVNotifyChangeServer@@ etc.). NOT an original

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4310` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142ffedd8` · subobject +0x0 · 2 slots

COL `0x1432ccc60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bfa970` | `NotifyChangeServer::~NotifyChangeServer` | - |
| 1 | `0x140db4310` | `NotifyChangeServer::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyChangeServer@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:296`

## NotifyCreateMyPC

**class** · size 0x18 (pin) · bases `NotifyObject` (source) · vftable `0x142ffee08` · source `src/ms2/placeholder/notifyworld.h:18` · status partial

RTTI `NotifyCreateMyPC` · TD `0x143a9ee10` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db44f0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142ffee08` · subobject +0x0 · 2 slots

COL `0x1432ccd80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bfa9b0` | `NotifyCreateMyPC::~NotifyCreateMyPC` | - |
| 1 | `0x140db44f0` | `NotifyCreateMyPC::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyCreateMyPC@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:301`

## NotifyGameEventChanged

**class** · size 0x30 (pin) · bases `NotifyObject` (source) · vftable `0x142e21740` · source `src/ms2/placeholder/notifygameeventchanged.h:7` · status partial

RTTI `NotifyGameEventChanged` · TD `0x143a74eb8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_id` |  |
| +0x20 | `CStringW` | `m_eventName` |  |
| +0x28 | `int` | `m_type` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4130` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142e21740` · subobject +0x0 · 2 slots

COL `0x14326dff8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cee240` | `NotifyGameEventChanged::`<br>`~NotifyGameEventChanged` | - |
| 1 | `0x140db4130` | `NotifyGameEventChanged::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyGameEventChanged@@6B@`

## NotifyGameStart

**class** · size 0x18 (pin) · bases `NotifyObject` (source) · vftable `0x142ffedc0` · source `src/ms2/placeholder/notifyworld.h:26` · status partial

RTTI `NotifyGameStart` · TD `0x143a9ed88` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db42b0` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142ffedc0` · subobject +0x0 · 2 slots

COL `0x1432ccbd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bfa9f0` | `NotifyGameStart::~NotifyGameStart` | - |
| 1 | `0x140db42b0` | `NotifyGameStart::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyGameStart@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:295`

## NotifyObject

**class** · size 0x18 (pin) · bases `ClassObject` (source) · vftable `0x142dac100` · source `src/ms2/placeholder/notifyobject.h:6` · status partial

RTTI `and` · TD `0x143a67ce0` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

> // NotifyObject: CPtred base and the name virtual, from RTTI and 140939070.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |

### Vftable `0x142dac100` · subobject +0x0 · 2 slots

COL `0x143252340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140939590` | `NotifyObject::~NotifyObject` | - |
| 1 | `0x140db40d0` | `NotifyObject::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyObject@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uinoticedialog.cpp:59`, `src/ms2/client/ms2/uireportdialog.cpp:48`, `src/ms2/client/ms2/uitencentuserreportdialog.cpp:137`, `src/ms2/unnamed/unit_141121cf0_cubemapinformationserviceconstructorcomdats.cpp:253`

## NotifyRemoveGameObject

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142ffedf0` · source `src/ms2/placeholder/notifyworld.h:34` · status partial

RTTI `NotifyRemoveGameObject` · TD `0x143a9ede0` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nObjectId` | the removed object's id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | `0x140db4430` | `virtual CStringW GetTypeName(`<br>`)` |

### Vftable `0x142ffedf0` · subobject +0x0 · 2 slots

COL `0x1432cccf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141bfaa30` | `NotifyRemoveGameObject::`<br>`~NotifyRemoveGameObject` | - |
| 1 | `0x140db4430` | `NotifyRemoveGameObject::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyRemoveGameObject@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140da50e0_observermanagers.cpp:299`

## NotifyShortkeyPage

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142f12e08` · source `src/ms2/placeholder/notifykeytable.h:11` · status partial

RTTI `NotifyShortkeyPage` · TD `0x143a8ac48` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPrev` |  |
| +0x1c | `int` | `m_nCur` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifyShortkeyPage` | - | `virtual`<br>`~NotifyShortkeyPage()`<br>`= default` |
| 1 | own | `GetTypeName` | `0x140db5460` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142f12e08` · subobject +0x0 · 2 slots

COL `0x14329a240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414362c0` | `NotifyShortkeyPage::~NotifyShortkeyPage` | yes |
| 1 | `0x140db5460` | `NotifyShortkeyPage::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifyShortkeyPage@@6B@`

## NotifySkillSetMode

**class** · size 0x20 (pin) · bases `NotifyObject` (source) · vftable `0x142f12df0` · source `src/ms2/placeholder/notifykeytable.h:24` · status partial

RTTI `NotifySkillSetMode` · TD `0x143a8ac18` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NotifyObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_bMode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifySkillSetMode` | - | `virtual`<br>`~NotifySkillSetMode()`<br>`= default` |
| 1 | own | `GetTypeName` | `0x140db5400` | `virtual CStringW`<br>`GetTypeName()` |

### Vftable `0x142f12df0` · subobject +0x0 · 2 slots

COL `0x14329a1b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141436300` | `NotifySkillSetMode::~NotifySkillSetMode` | yes |
| 1 | `0x140db5400` | `NotifySkillSetMode::GetTypeName` | yes |

Vftable symbol(s): `??_7NotifySkillSetMode@@6B@`

## NotifySystem

**class** · size 0x18 (pin) · bases `TSingleton<NotifySystem>` (source) · vftable `0x142e35140` · source `src/ms2/placeholder/notifysystem.h:17` · status partial

RTTI `NotifySystem` · TD `0x143a77868` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // notifysystem.h - PLACEHOLDER for NotifySystem (RTTI .?AVNotifySystem@@, 0x18 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`NotifySystem>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NotifySystem` | - | `virtual ~NotifySystem()` |

### Vftable `0x142e35140` · subobject +0x0 · 1 slots

COL `0x143272d30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140daf090` | `NotifySystem::~NotifySystem` | yes |

Vftable symbol(s): `??_7NotifySystem@@6B@`

## NpcDataTable

**class** · size 0x158 (pin) · vftable unknown · source `src/ms2/placeholder/npcdatatable.h:8` · status partial

RTTI `NpcDataTable` · TD `0x143a6b328` · flags: assumed-names, offsets-incomplete

> // npcdatatable.h - PLACEHOLDER for NpcDataTable (RTTI .?AVNpcDataTable@@: NpcDataTableCli's base at +0x8, after its

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_8[0x158 - 0x8]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NpcDataTable` | - | `virtual ~NpcDataTable()` |

## OnceCallbackTimer

**class** · size 0x20 (pin) · bases `TSingleton<OnceCallbackTimer>` (source) · vftable `0x142e16ed8` · source `src/ms2/placeholder/oncecallbacktimer.h:14` · status partial

RTTI `OnceCallbackTimer` · TD `0x143a73ad0` · 1 RTTI vftables, 1 slots · flags: assumed-names, offsets-incomplete, rtti-vftables

> // oncecallbacktimer.h - PLACEHOLDER for OnceCallbackTimer (RTTI .?AVOnceCallbackTimer@@, 0x20 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`OnceCallbackTimer>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<unsigned, Entry>` | `m_timers` |  |
| +0x18 | `efd::IClock*` | `m_pClock` |  |
| static | `unsigned` | `s_nextId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~OnceCallbackTimer` | - | `virtual ~OnceCallbackTimer(`<br>`)` |

### Vftable `0x142e16ed8` · subobject +0x0 · 1 slots

COL `0x14326b458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ca8910` | `OnceCallbackTimer::~OnceCallbackTimer` | yes |

Vftable symbol(s): `??_7OnceCallbackTimer@@6B@`

*Nested types:* `Entry`

## OutlineRenderClick

**class** · size 0xd0 (pin) · bases `NiViewRenderClick` (source) · vftable `0x142f52348` · source `src/ms2/placeholder/ms2renderprocessors.h:60` · status full

RTTI `OutlineRenderClick` · TD `0x143a936a8` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiViewRenderClick` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiRenderClick` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f52348` · subobject +0x0 · 8 slots

COL `0x1432b02b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b02d0` | `OutlineRenderClick::~OutlineRenderClick` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141475d40` | `NiViewRenderClick::GetRTTI` | - |
| 3 | `0x1416b0df0` | `OutlineRenderClick::GetNumObjectsDrawn` | - |
| 4 | `0x141d2b3d0` | `NiViewRenderClick::GetCullTime` | - |
| 5 | `0x141d2b3f0` | `NiViewRenderClick::GetRenderTime` | - |
| 6 | `0x141d2b600` | `NiViewRenderClick::ReleaseCaches` | - |
| 7 | `0x141d2b400` | `NiViewRenderClick::PerformRendering` | - |

Vftable symbol(s): `??_7OutlineRenderClick@@6B@`

## PacketHandlerManager

**class** · size 0x18 (pin) · bases `TSingleton<PacketHandlerManager>` (source) · vftable `0x142e35160` · source `src/ms2/placeholder/packethandlermanager.h:14` · status partial

RTTI `PacketHandlerManager` · TD `0x143a778c8` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // packethandlermanager.h - PLACEHOLDER for PacketHandlerManager (RTTI .?AVPacketHandlerManager@@, 0x18 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`PacketHandlerManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PacketHandlerManager` | - | `virtual`<br>`~PacketHandlerManager()` |

### Vftable `0x142e35160` · subobject +0x0 · 1 slots

COL `0x143272e28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140daf0d0` | `PacketHandlerManager::~PacketHandlerManager` | yes |

Vftable symbol(s): `??_7PacketHandlerManager@@6B@`

## PacketLogQueue

**class** · size 0x28 (pin) · vftable unknown · source `src/ms2/placeholder/packetlogqueue.h:12` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `volatile LONG` | `m_cursor` |  |
| - | `ATL::CAtlArray<Unk_CommonPacketLogEntry>` | `m_entries` |  |

## PaintBrush

**class** · size 0x88 (pin) · bases `EditBrush` (source) · vftable `0x142eb9158` · source `src/ms2/placeholder/editbrush.h:47` · status full

RTTI `EditBrush` · TD `0x143a831c0` · 1 RTTI vftables, 10 slots · 10 recovered slots · flags: rtti-vftables

> // editbrush.h - the deco-edit brush classes (RTTI EditBrush / PaintBrush / NoiseBrush). NOT an original header. Owning

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `EditBrush` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `float` | `m_fRadius` |  |
| +0x7c | `float` | `m_fDensity` | stamps per application |
| +0x80 | `NiMeshPtr` | `m_spMesh` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PaintBrush` | `0x141197580` | `virtual ~PaintBrush()` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual void vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(float`<br>`fRadius)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(float`<br>`fDensity)` |

### Vftable `0x142eb9158` · subobject +0x0 · 10 slots

COL `0x143289de0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411986f0` | `PaintBrush::~PaintBrush` | yes |
| 1 | `0x1411975c0` | `PaintBrush::vfunc_1` | yes |
| 2 | `0x141197620` | `PaintBrush::vfunc_2` | yes |
| 3 | `0x1411976e0` | `PaintBrush::vfunc_3` | yes |
| 4 | `0x141197750` | `PaintBrush::vfunc_4` | yes |
| 5 | `0x1411978a0` | `PaintBrush::vfunc_5` | yes |
| 6 | `0x1411979e0` | `PaintBrush::vfunc_6` | yes |
| 7 | `0x141197a20` | `PaintBrush::vfunc_7` | yes |
| 8 | `0x141198800` | `EditBrush::vfunc_8` | yes |
| 9 | `0x1411987f0` | `EditBrush::vfunc_9` | yes |

Vftable symbol(s): `??_7PaintBrush@@6B@`

## ParamList

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/tfunctor.h:7` · status stub

flags: size-unknown, no-fields

## PartyVoteCli

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142dcdd58` · source `src/ms2/placeholder/partyvotecli.h:7` · status partial

RTTI `PartyVoteCli` · TD `0x143a6b8a0` · 1 RTTI vftables, 8 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int id,` | `kind` |  |
| - | `__int64 owner,` | `expires` |  |
| - | `std::set<unsigned`<br>`__int64> participants,`<br>`yes,` | `no` | unsigned: find(key)<br>0x1404c0270 / erase(key)<br>0x1404bfb40 use less<unsigned<br>__int64> (jae) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PartyVoteCli` | - | `virtual ~PartyVoteCli() = default` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1(CInPacket&)` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | - | `virtual CStringW vfunc_4()` |
| 5 | own | `vfunc_5` | - | `virtual unsigned char vfunc_5()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6(unsigned`<br>`__int64)` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(__int64,`<br>`bool)` |

### Vftable `0x142dcdd58` · subobject +0x0 · 8 slots

COL `0x14325b4e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a8ab90` | `PartyVoteCli::~PartyVoteCli` | yes |
| 1 | `0x140a89380` | `PartyVoteCli::vfunc_1` | yes |
| 2 | `0x140a89420` | `PartyVoteCli::vfunc_2` | yes |
| 3 | `0x140a89430` | `PartyVoteCli::vfunc_3` | yes |
| 4 | `0x140a89440` | `PartyVoteCli::vfunc_4` | yes |
| 5 | `0x140a89490` | `PartyVoteCli::vfunc_5` | yes |
| 6 | `0x140a894a0` | `PartyVoteCli::vfunc_6` | yes |
| 7 | `0x140a89700` | `PartyVoteCli::vfunc_7` | yes |

Vftable symbol(s): `??_7PartyVoteCli@@6B@`

## PaybackTable

**class** · size 0x40 (pin) · bases `TSingleton<PaybackTable>`, `CValidData<PaybackTable>` (source) · vftable `0x142d820f0` (base subobject) · source `src/ms2/placeholder/paybacktable.h:13` · status full

RTTI `PaybackTable` · TD `0x143a62270` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // paybacktable.h - PLACEHOLDER for PaybackTable (RTTI .?AVPaybackTable@@, 0x40 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`PaybackTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`PaybackTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` |  |
| +0x10 | `__int64` | `m_nStart` | PaybackStartDate<br>00:00:00 |
| +0x18 | `__int64` | `m_nEnd` | PaybackEndDate 23:59:59 |
| +0x20 | `std::vector<`<br>`LevelEntry>` | `m_levels` | sorted by level |
| +0x38 | `int` | `m_nTotalWeight` |  |
| +0x3c | `bool` | `m_bLocale` |  |

### Vftable `0x142d820f0` · subobject +0x0 · 1 slots

COL `0x143246650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14071d790` | `PaybackTable::~PaybackTable` | - |

### Vftable `0x142d82100` · subobject +0x8 · 1 slots

COL `0x1432467a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14071d700` | `PaybackTable::~PaybackTable` | - |

Vftable symbol(s): `??_7PaybackTable@@6B?$TSingleton@VPaybackTable@@@@@`, `??_7PaybackTable@@6B?$CValidData@VPaybackTable@@@@@`

*Nested types:* `LevelEntry`

## PC

**class** · size 0x12e0 (pin) · bases `PCBase` (source) · vftable `0x142f4ae28` (base subobject) · source `src/ms2/placeholder/fittingdollpc.h:105` · status partial

RTTI `PC` · TD `0x143a6a068` · 2 RTTI vftables, 153 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PCBase` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd40 | `bool` | `m_bD40` | (ctor: true) |
| +0xd48 | `ATL::CAtlArray<`<br>`MS2Ptr<CItem> >` | `m_kListD48` | owned items<br>(FUN_141653d10 adds;<br>MyPC/PortraitPC read) |
| +0xd68 | `int` | `m_nD68` | (FUN_1416566f0 /<br>FUN_1416566d0) |
| +0xd70 | `MS2Ptr<`<br>`CWeaponAction>` | `m_spWeaponActionD70` | the worn weapon pair's<br>action row<br>(FUN_141653f00<br>rebuilds it) |
| +0xd80 | `int` | `m_nD80` | (FUN_141663040) |
| +0xd88 | `MS2Ptr<Unk_PCD88>` | `m_spD88` |  |
| +0xd98 | `NiColor` | `m_colorD98[2]` | (FUN_141659220 /<br>FUN_1416591e0) |
| +0xdb0 | `egf::EntityID` | `m_entityDB0` | (FUN_141658fc0) |
| +0xdb8 | `__int64` | `m_nCharIdDB8` | (FUN_141656a50 /<br>FUN_141656a80) |
| +0xdc0 | `__int64` | `m_nAccountIdDC0` | (FUN_141656aa0 /<br>FUN_141656ad0) |
| +0xdc8 | `CStringW` | `m_strNameDC8` | (vfunc_129) |
| +0xdd0 | `CStringA` | `m_strDD0` | (vfunc_130) |
| +0xdd8 | `int` | `m_nGenderDD8` | (FUN_141658e40 /<br>FUN_141658e60) |
| +0xddc | `unsigned short` | `m_nLevelDDC` | the level (vfunc_131 /<br>vfunc_78; ctor: 1) |
| +0xde0 | `Unk_PCEquipSet` | `m_kEquipDE0` | equip holder<br>(FUN_1411e3de0) |
| +0xf78 | `Unk_PCItemSlots4` | `m_kItemsF78` | (FUN_1416561c0) |
| +0xfb8 | `MS2Ptr<JobSystemCli>` | `m_spJobFB8` | (FUN_1416546d0) |
| +0xfc8 | `MS2Ptr<`<br>`Unk_PCActionTimer>` | `m_spFC8` |  |
| +0xfd8 | `MS2Ptr<`<br>`Unk_PCLinkFD8>` | `m_spFD8` | (FUN_141657730) |
| +0xfe8 | `__int64` | `m_nFE8` | (FUN_141658e80 /<br>FUN_141658eb0) |
| +0xff0 | `int` | `m_nFF0` |  |
| +0xff4 | `int` | `m_nFF4` |  |
| +0xff8 | `unsigned char` | `m_nFF8` | PC bang grade<br>(FUN_141658ed0 /<br>FUN_141658f10) |
| +0xff9 | `unsigned char` | `m_nFF9` | PC bang bonus flags<br>(FUN_141658f70) |
| +0xffc | `int` | `m_nCubeModeFFC` | the cube craft mode<br>(GetCubeMode /<br>IsInCubeMode) |
| +0x1000 | `int` | `m_n1000` |  |
| +0x1008 | `MS2Ptr<CubeItemInfo>` | `m_spCube1008` |  |
| +0x1018 | `int` | `m_n1018` |  |
| +0x1020 | `class Unk_PCCubeCraft*` | `m_pCubeCraft` | (GetCubeCraft; cube<br>craft mode only) |
| +0x1028 | `CStringA` | `m_str1028` | the profile image key<br>(FUN_1416612e0) |
| +0x1030 | `CStringW` | `m_strName1030` | the displayed name<br>(FUN_141661330) |
| +0x1038 | `int` | `m_n1038` | (FUN_14165f090) |
| +0x1040 | `MS2Ptr<CItem>` | `m_spItem1040` | (FUN_14165f0b0 /<br>FUN_14165f100) |
| +0x1050 | `int` | `m_n1050` | (FUN_14165f130 /<br>FUN_14165f150; not set<br>by the ctor) |
| +0x1054 | `int` | `m_n1054` |  |
| +0x1058 | `int` | `m_n1058` | (non-zero: buffs never<br>resist knock-back) |
| +0x105c | `int` | `m_n105c` |  |
| +0x1060 | `int` | `m_n1060` | an effect id (the dtor<br>removes it) |
| +0x1064 | `int` | `m_n1064` |  |
| +0x1068 | `unsigned int` | `m_n1068` | the blink phase<br>(FUN_1416616a0,<br>0..1000) |
| +0x106c | `unsigned int` | `m_n106c` | the last blink tick |
| +0x1070 | `bool` | `m_b1070` | the blink state (not<br>set by the ctor) |
| - | `char` | `m_pad_1071[7]` |  |
| +0x1078 | `PCGemEquip` | `m_kGemEquip1078` | (FUN_14165f460) |
| +0x10e8 | `unsigned int` | `m_n10e8` |  |
| +0x10ec | `int` | `m_n10ec` |  |
| +0x10f0 | `int` | `m_n10f0` |  |
| +0x10f4 | `int` | `m_n10f4` | the title<br>(FUN_141661c70) |
| +0x10f8 | `short` | `m_n10f8` |  |
| +0x10fc | `int` | `m_n10fc` |  |
| +0x1100 | `MS2Ptr<`<br>`CSetItemManager>` | `m_spSetItems` | the set item bonuses<br>(GetSetItems) |
| +0x1110 | `MS2Ptr<`<br>`CSkillTierOptionManager>` | `m_spSkillTier1110` | (FUN_1409eee00) |
| +0x1120 | `MS2Ptr<`<br>`CStatPointManager>` | `m_spStatPoint1120` |  |
| +0x1130 | `MS2Ptr<`<br>`CostumeManager>` | `m_spCostume` | the costume sets<br>(additionalcli.cpp) |
| +0x1140 | `__int64` | `m_n1140` |  |
| +0x1148 | `int` | `m_n1148` |  |
| +0x114c | `int` | `m_n114c` |  |
| +0x1150 | `unsigned int` | `m_aMastery1150[12]` | mastery exp<br>(GetMastery) |
| +0x1180 | `float` | `m_f1180` | (ctor: 1.0) |
| +0x1184 | `int` | `m_n1184` |  |
| +0x1188 | `int` | `m_n1188` |  |
| +0x1190 | `__int64` | `m_n1190` |  |
| +0x1198 | `int` | `m_n1198` |  |
| +0x119c | `int` | `m_n119c` |  |
| +0x11a0 | `int` | `m_n11a0` |  |
| +0x11a8 | `std::set<unsigned`<br>`int>` | `m_set11a8` | ClonePC ids (the dtor<br>detaches them) |
| +0x11b8 | `MS2Ptr<CItem>` | `m_spItem11b8` |  |
| +0x11c8 | `int` | `m_n11c8` | (FUN_14174a340) |
| +0x11cc | `int` | `m_n11cc` |  |
| +0x11d0 | `int` | `m_n11d0` |  |
| +0x11d8 | `MS2Ptr<`<br>`CoupleEffectSystem>` | `m_spCouple11d8` |  |
| +0x11e8 | `__int64` | `m_n11e8` |  |
| +0x11f0 | `int` | `m_n11f0` |  |
| +0x11f4 | `int` | `m_n11f4` |  |
| +0x11f8 | `__int64` | `m_n11f8` |  |
| +0x1200 | `int` | `m_n1200` | fade delay in ms<br>(WorldService<br>0x141bd7390) |
| +0x1204 | `unsigned char` | `m_b1204` | faded out<br>(WorldService<br>0x141bd7390, set by<br>0x141bfaec0) |
| +0x1208 | `int` | `m_n1208` |  |
| +0x120c | `short` | `m_n120c` |  |
| +0x1210 | `std::set<unsigned`<br>`int>` | `m_set1210` |  |
| +0x1220 | `int` | `m_n1220` |  |
| +0x1224 | `bool` | `m_b1224` | (FUN_1416642c0) |
| +0x1228 | `efd::SmartPointer<`<br>`CGuideObject>` | `m_spGuide1228[3]` | the cube guides<br>(SetGuide) |
| +0x1240 | `MS2Ptr<CPvPInfo>` | `m_spInteractMode` | the pvp point / team /<br>mode |
| +0x1250 | `MS2Ptr<HideAndSeek::`<br>`Info>` | `m_spHideAndSeek1250` |  |
| +0x1260 | `MS2Ptr<`<br>`WaterGunBattleInfo>` | `m_spWaterGun1260` |  |
| +0x1270 | `MS2Ptr<`<br>`CTailEffectObject>` | `m_spTailEffect1270` |  |
| +0x1280 | `ATL::CAtlMap<int,`<br>`MS2Ptr<`<br>`CTailEffectObjectFromAdditional>`<br>`>` | `m_mapTail1280` | additional-effect<br>tails (a separate<br>MS2Ptr instantiation<br>from +0x1270's) |
| +0x12c8 | `MS2Ptr<`<br>`CRandomTargetEffect>` | `m_spRandomTarget12c8` |  |
| +0x12d8 | `efd::SmartPointer<`<br>`NiAVObject>` | `m_sp12d8` | (init<br>0x14097eba0(p,0), as<br>PCBase +0xbe8) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PC` | - | `virtual ~PC()` |
| 9 | own | `vfunc_9` | `0x141651300` | `virtual void vfunc_9(void* p)` |
| 10 | own | `vfunc_10` | `0x141651370` | `virtual int vfunc_10()` |
| 12 | own | `vfunc_12` | `0x1416515a0` | `virtual void vfunc_12()` |
| 14 | own | `vfunc_14` | `0x141651bb0` | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | `0x141651d00` | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | `0x141651d40` | `virtual void vfunc_16()` |
| 23 | own | `vfunc_23` | `0x14165c320` | `virtual void vfunc_23(int n)` |
| 24 | own | `vfunc_24` | `0x141662160` | `virtual void vfunc_24(int`<br>`nFlags)` |
| 31 | own | `vfunc_31` | `0x141652030` | `virtual void vfunc_31(bool b)` |
| 33 | own | `vfunc_33` | `0x141652080` | `virtual void vfunc_33(void* a,`<br>`void* b)` |
| 34 | own | `vfunc_34` | `0x1416529f0` | `virtual void vfunc_34(void* p)` |
| 35 | own | `vfunc_35` | `0x141652e20` | `virtual void vfunc_35(void* p)` |
| 40 | own | `vfunc_40` | `0x14165d8d0` | `virtual void vfunc_40(float a,`<br>`float b, float c, float d)` |
| 42 | own | `vfunc_42` | `0x14165dad0` | `virtual void vfunc_42(float f,`<br>`bool b)` |
| 44 | own | `vfunc_44` | `0x14165dd80` | `virtual void vfunc_44(void* p)` |
| 49 | own | `vfunc_49` | `0x141660e00` | `virtual void vfunc_49()` |
| 52 | own | `vfunc_52` | `0x141651d80` | `virtual void vfunc_52(double`<br>`fTime)` |
| 53 | own | `vfunc_53` | `0x141660240` | `virtual void vfunc_53(float f)` |
| 57 | own | `vfunc_57` | `0x141653ce0` | `virtual int vfunc_57()` |
| 59 | own | `vfunc_59` | `0x1416537d0` | `virtual void vfunc_59(int`<br>`nState, StateData* pData, int`<br>`nSub, int bForce)` |
| 60 | own | `vfunc_60` | `0x141658a30` | `virtual CString vfunc_60()` |
| 61 | own | `vfunc_61` | `0x141658b80` | `virtual int vfunc_61()` |
| 62 | own | `vfunc_62` | `0x141658c40` | `virtual bool vfunc_62()` |
| 64 | own | `vfunc_64` | `0x141654840` | `virtual int vfunc_64()` |
| 66 | own | `vfunc_66` | `0x1416544f0` | `virtual void vfunc_66(int n)` |
| 69 | own | `vfunc_69` | `0x14165f480` | `virtual int vfunc_69()` |
| 71 | own | `vfunc_71` | `0x14165ff00` | `virtual void vfunc_71(MS2Ptr<`<br>`Unk_PCBaseFxSet> spSet)` |
| 72 | own | `vfunc_72` | `0x14165ff80` | `virtual void vfunc_72()` |
| 74 | own | `vfunc_74` | `0x141656af0` | `virtual void vfunc_74(__int64`<br>`nCur, __int64 nMax)` |
| 77 | own | `vfunc_77` | `0x141656c70` | `virtual CStringW vfunc_77()` |
| 78 | own | `vfunc_78` | `0x1416578f0` | `virtual unsigned short vfunc_78(`<br>`)` |
| 80 | own | `vfunc_80` | `0x141656db0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a58> vfunc_80()` |
| 81 | own | `vfunc_81` | `0x141656f80` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a68> vfunc_81()` |
| 82 | own | `vfunc_82` | `0x141657100` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a78> vfunc_82()` |
| 83 | own | `vfunc_83` | `0x141657670` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a88> vfunc_83()` |
| 84 | own | `vfunc_84` | `0x1416572b0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a98> vfunc_84()` |
| 85 | own | `vfunc_85` | `0x1416573b0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_aa8> vfunc_85()` |
| 86 | own | `vfunc_86` | `0x141657470` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_ab8> vfunc_86()` |
| 87 | own | `vfunc_87` | `0x1416575b0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_ac8> vfunc_87()` |
| 90 | own | `vfunc_90` | `0x141657910` | `virtual void vfunc_90(void* p)` |
| 91 | own | `vfunc_91` | `0x141657c40` | `virtual void vfunc_91(void* p)` |
| 95 | own | `vfunc_95` | `0x14165e4a0` | `virtual float vfunc_95()` |
| 99 | own | `vfunc_99` | `0x141654850` | `virtual int vfunc_99(int n)` |
| 107 | own | `vfunc_107` | `0x14165f720` | `virtual void vfunc_107(MS2Ptr<`<br>`CDamageRecord> spRecord, float`<br>`fScale)` |
| 113 | own | `vfunc_113` | `0x14165fec0` | `virtual void vfunc_113(void* p)` |
| 114 | own | `vfunc_114` | `0x14165c4e0` | `virtual void vfunc_114(void*)` |
| 115 | own | `vfunc_115` | `0x14165e500` | `virtual float vfunc_115(float a,`<br>`float b, float c, float d, int`<br>`nFlag, int* pOut)` |
| 116 | own | `vfunc_116` | `0x14165ebe0` | `virtual int vfunc_116()` |
| 118 | own | `vfunc_118` | `0x141655a30` | `virtual int vfunc_118(const`<br>`NiPoint3& kPos, float* pDist,`<br>`CString* pName)` |
| 120 | own | `vfunc_120` | `0x1416561e0` | `virtual void vfunc_120(MS2Ptr<`<br>`RideOnAction> spAction)` |
| 121 | own | `vfunc_121` | `0x1416562d0` | `virtual void vfunc_121(MS2Ptr<`<br>`RideOffAction> spAction)` |
| 122 | own | `vfunc_122` | `0x14165f5d0` | `virtual int vfunc_122(void* p)` |
| 124 | own | `vfunc_124` | `0x141653840` | `virtual int vfunc_124(int a, int`<br>`b)` |
| 125 | own | `vfunc_125` | `0x141654900` | `virtual void vfunc_125(MS2Ptr<`<br>`Unk_PCArg125> p)` |
| 126 | own | `vfunc_126` | `0x141655230` | `virtual void vfunc_126(MS2Ptr<`<br>`Unk_PCArg125> p, int n)` |
| 127 | own | `vfunc_127` | `0x1416563c0` | `virtual void vfunc_127(CItem*`<br>`pItem, int n)` |
| 128 | own | `vfunc_128` | `0x1416564a0` | `virtual void vfunc_128(CItem*`<br>`pItem, int n)` |
| 129 | own | `vfunc_129` | `0x141656ba0` | `virtual void vfunc_129(const`<br>`CStringW& str)` |
| 130 | own | `vfunc_130` | `0x141656c00` | `virtual void vfunc_130(CStringA`<br>`str)` |
| 131 | own | `vfunc_131` | `0x141657820` | `virtual void vfunc_131(short n)` |
| 132 | own | `vfunc_132` | `0x141657e20` | `virtual int vfunc_132(CItem*`<br>`pItem, int n, bool b)` |
| 133 | own | `vfunc_133` | `0x141657dc0` | `virtual int vfunc_133(CItem*`<br>`pItem, bool b)` |
| 134 | own | `vfunc_134` | `0x141658cd0` | `virtual CStringW vfunc_134()` |
| 135 | own | `vfunc_135` | `0x141659450` | `virtual void vfunc_135(int a,`<br>`int b, void* p)` |
| 136 | own | `vfunc_136` | `0x14165c240` | `virtual void vfunc_136(const`<br>`CString& strModel, const efd::`<br>`utf8string& kAnim, float fBlend)` |
| 137 | own | `vfunc_137` | `0x14165d6d0` | `virtual int vfunc_137()` |
| 138 | own | `vfunc_138` | `0x14165f050` | `virtual void vfunc_138(`<br>`NiAVObject* pRoot, int n, const`<br>`Unk_CharEquip* pEquip)` |
| 139 | own | `vfunc_139` | `0x14165efa0` | `virtual void vfunc_139()` |
| 140 | own | `vfunc_140` | `0x1416600c0` | `virtual void vfunc_140(int n)` |
| 141 | own | `vfunc_141` | `0x141660100` | `virtual int vfunc_141()` |
| 142 | own | `vfunc_142` | `0x141660740` | `virtual void vfunc_142()` |
| 143 | own | `vfunc_143` | `0x141660920` | `virtual void vfunc_143()` |
| 144 | own | `vfunc_144` | `0x141660f80` | `virtual void vfunc_144()` |
| 145 | own | `vfunc_145` | `0x141661be0` | `virtual int vfunc_145()` |
| 146 | own | `vfunc_146` | `0x141662e50` | `virtual bool vfunc_146()` |

### Vftable `0x142f4ae28` · subobject +0x0 · 147 slots

COL `0x1432ae198` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x141669010` | `PC::TypeCast` | - |
| 5 | `0x141668fc0` | `PC::TypeCast` | - |
| 6 | `0x141667cd0` | `PC::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1416678b0` | `PC::~PC` | yes |
| 9 | `0x141651300` | `PC::vfunc_9` | yes |
| 10 | `0x141651370` | `PC::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x1416515a0` | `PC::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x141651bb0` | `PC::vfunc_14` | yes |
| 15 | `0x141651d00` | `PC::vfunc_15` | yes |
| 16 | `0x141651d40` | `PC::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14165c320` | `PC::vfunc_23` | yes |
| 24 | `0x141662160` | `PC::vfunc_24` | yes |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14166bd70` | `PCBase::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x141652030` | `PC::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x141652080` | `PC::vfunc_33` | yes |
| 34 | `0x1416529f0` | `PC::vfunc_34` | yes |
| 35 | `0x141652e20` | `PC::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14165d8d0` | `PC::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14165dad0` | `PC::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14165dd80` | `PC::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x141660e00` | `PC::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x141651d80` | `PC::vfunc_52` | yes |
| 53 | `0x141660240` | `PC::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x141653ce0` | `PC::vfunc_57` | yes |
| 58 | `0x14166c7e0` | `PCBase::vfunc_58` | yes |
| 59 | `0x1416537d0` | `PC::vfunc_59` | yes |
| 60 | `0x141658a30` | `PC::vfunc_60` | yes |
| 61 | `0x141658b80` | `PC::vfunc_61` | yes |
| 62 | `0x141658c40` | `PC::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x141654840` | `PC::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x1416544f0` | `PC::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x14166e100` | `PCBase::vfunc_68` | yes |
| 69 | `0x14165f480` | `PC::vfunc_69` | yes |
| 70 | `0x14166fa00` | `PCBase::vfunc_70` | yes |
| 71 | `0x14165ff00` | `PC::vfunc_71` | yes |
| 72 | `0x14165ff80` | `PC::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x141656af0` | `PC::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x141656c70` | `PC::vfunc_77` | yes |
| 78 | `0x1416578f0` | `PC::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x141656db0` | `PC::vfunc_80` | yes |
| 81 | `0x141656f80` | `PC::vfunc_81` | yes |
| 82 | `0x141657100` | `PC::vfunc_82` | yes |
| 83 | `0x141657670` | `PC::vfunc_83` | yes |
| 84 | `0x1416572b0` | `PC::vfunc_84` | yes |
| 85 | `0x1416573b0` | `PC::vfunc_85` | yes |
| 86 | `0x141657470` | `PC::vfunc_86` | yes |
| 87 | `0x1416575b0` | `PC::vfunc_87` | yes |
| 88 | `0x14166ffe0` | `PCBase::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141657910` | `PC::vfunc_90` | yes |
| 91 | `0x141657c40` | `PC::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x14165e4a0` | `PC::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141654850` | `PC::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141673890` | `PCBase::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1416739c0` | `PCBase::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x14165f720` | `PC::vfunc_107` | yes |
| 108 | `0x141674bf0` | `PCBase::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141674c50` | `PCBase::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x14165fec0` | `PC::vfunc_113` | yes |
| 114 | `0x14165c4e0` | `PC::vfunc_114` | yes |
| 115 | `0x14165e500` | `PC::vfunc_115` | yes |
| 116 | `0x14165ebe0` | `PC::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x141655a30` | `PC::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x1416561e0` | `PC::vfunc_120` | yes |
| 121 | `0x1416562d0` | `PC::vfunc_121` | yes |
| 122 | `0x14165f5d0` | `PC::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |
| 124 | `0x141653840` | `PC::vfunc_124` | yes |
| 125 | `0x141654900` | `PC::vfunc_125` | yes |
| 126 | `0x141655230` | `PC::vfunc_126` | yes |
| 127 | `0x1416563c0` | `PC::vfunc_127` | yes |
| 128 | `0x1416564a0` | `PC::vfunc_128` | yes |
| 129 | `0x141656ba0` | `PC::vfunc_129` | yes |
| 130 | `0x141656c00` | `PC::vfunc_130` | yes |
| 131 | `0x141657820` | `PC::vfunc_131` | yes |
| 132 | `0x141657e20` | `PC::vfunc_132` | yes |
| 133 | `0x141657dc0` | `PC::vfunc_133` | yes |
| 134 | `0x141658cd0` | `PC::vfunc_134` | yes |
| 135 | `0x141659450` | `PC::vfunc_135` | yes |
| 136 | `0x14165c240` | `PC::vfunc_136` | yes |
| 137 | `0x14165d6d0` | `PC::vfunc_137` | yes |
| 138 | `0x14165f050` | `PC::vfunc_138` | yes |
| 139 | `0x14165efa0` | `PC::vfunc_139` | yes |
| 140 | `0x1416600c0` | `PC::vfunc_140` | yes |
| 141 | `0x141660100` | `PC::vfunc_141` | yes |
| 142 | `0x141660740` | `PC::vfunc_142` | yes |
| 143 | `0x141660920` | `PC::vfunc_143` | yes |
| 144 | `0x141660f80` | `PC::vfunc_144` | yes |
| 145 | `0x141661be0` | `PC::vfunc_145` | yes |
| 146 | `0x141662e50` | `PC::vfunc_146` | yes |

### Vftable `0x142f4b2c8` · subobject +0x8 · 6 slots

COL `0x1432ae1c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416677f8` | `PC::~PC` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7PC@@6BIBase@efd@@@`, `??_7PC@@6BCallbackObject@NiActorManager@@@`

*Other unit-local views:* `src/ms2/client/ms2/uirewardnotify.cpp:410`

## PCGemEquip

**class** · size 0x70 (pin) · vftable unknown · source `src/ms2/placeholder/pcgemequip.h:19` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `PC*` | `m_pOwner` |  |
| +0x08 | `ATL::CAtlArray<MS2Ptr<`<br>`CItem> >` | `m_items` | one per gem type |
| +0x28 | `ATL::CAtlMap<__int64,`<br>`int>` | `m_mapEffect` | item uid -> effect handle |

## PCInfo

**class** · size 0x558 (pin) · bases `CPtred` (source) · vftable `0x142e370d8` · source `src/ms2/placeholder/pcinfo.h:20` · status full

RTTI `PCInfo` · TD `0x143a77c88` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned short` | `m_18` | (1) level<br>(UIPCInfoDialog::vfunc_95<br>zero-extends it) |
| +0x1c | `int` | `m_1c` | (1) |
| +0x20 | `int` | `m_20` | (10) |
| +0x28 | `__int64` | `m_28` |  |
| +0x30 | `__int64` | `m_30` | pc id |
| +0x38 | `int` | `m_38` |  |
| +0x40 | `ATL::CAtlArray<`<br>`unsigned int>` | `m_aIds` |  |
| +0x60 | `int` | `m_60` |  |
| +0x68 | `__int64` | `m_aStats0[0x23]` | stat values, kind 0 |
| +0x180 | `__int64` | `m_aStats1[0x23]` | kind 1 |
| +0x298 | `__int64` | `m_aStats2[0x23]` | kind 2 |
| +0x3b0 | `std::map<SAType,`<br>`int>` | `m_3b0` |  |
| +0x3c0 | `int` | `m_3c0` |  |
| +0x3c4 | `int` | `m_3c4` | (3) |
| +0x3c8 | `int` | `m_3c8` |  |
| +0x3cc | `int` | `m_3cc` |  |
| +0x3d0 | `int` | `m_3d0` |  |
| +0x3d4 | `int` | `m_3d4` |  |
| +0x3d8 | `int` | `m_3d8` |  |
| +0x3dc | `int` | `m_3dc` |  |
| +0x3e0 | `CStringA` | `m_3e0` |  |
| +0x3e8 | `CStringW` | `m_3e8` |  |
| +0x3f0 | `CStringW` | `m_3f0` |  |
| +0x3f8 | `CStringW` | `m_3f8` |  |
| +0x400 | `CStringW` | `m_400` |  |
| +0x408 | `CStringW` | `m_408` |  |
| +0x410 | `ATL::CAtlArray<`<br>`MS2Ptr<CItem> >` | `m_aItems` |  |
| +0x430 | `ATL::CAtlMap<`<br>`Unk_InventoryEquipSlot,`<br>`MS2Ptr<CItem> >` | `m_mapEquip0` |  |
| +0x478 | `ATL::CAtlMap<`<br>`Unk_InventoryEquipSlot,`<br>`MS2Ptr<CItem> >` | `m_mapEquip1` |  |
| +0x4c0 | `ATL::CAtlMap<`<br>`Unk_InventoryEquipSlot,`<br>`MS2Ptr<CItem> >` | `m_mapEquip2` |  |
| +0x508 | `bool` | `m_508` |  |
| +0x510 | `CMsTime` | `m_510` |  |
| +0x520 | `CMsTime` | `m_520` |  |
| +0x530 | `int` | `m_530` |  |
| +0x534 | `int` | `m_nGuildRank` |  |
| +0x538 | `CStringW` | `m_strGuildName` |  |
| +0x540 | `CStringW` | `m_strGuildEmblemPath` |  |
| +0x548 | `__int64` | `m_nGuildId` |  |
| +0x550 | `__int64` | `m_nGuildEmblem` |  |

### Vftable `0x142e370d8` · subobject +0x0 · 1 slots

COL `0x1432739e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dbabc0` | `PCInfo::~PCInfo` | - |

Vftable symbol(s): `??_7PCInfo@@6B@`

## PetSystemTabContents

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142dd3cd8` · source `src/ms2/placeholder/petsystemtabcontents.h:16` · status partial

RTTI `PetSystemTabContents` · TD `0x143a6c258` · 1 RTTI vftables, 11 slots · flags: assumed-names, no-fields, rtti-vftables

> // petsystemtabcontents.h - PLACEHOLDER for PetSystemTabContents (RTTI .?AVPetSystemTabContents@@, 0x18 bytes: CPtred and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PetSystemTabContents` | `0x140c8ef00` | `virtual`<br>`~PetSystemTabContents(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140c8ef30` | `virtual void vfunc_1(`<br>`)` |
| 2 | own | `vfunc_2` | `0x140c8ef40` | `virtual void vfunc_2(`<br>`int nTab)` |
| 3 | own | `vfunc_3` | - | `virtual void vfunc_3(`<br>`MS2Ptr<ASUIComponent>`<br>`ui) = 0` |
| 4 | own | `vfunc_4` | `0x140c8ef50` | `virtual void vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x140c8ef60` | `virtual void vfunc_5(`<br>`void* a1, void* a2,`<br>`void* a3)` |
| 6 | own | `vfunc_6` | `0x140c8ef80` | `virtual int vfunc_6(`<br>`const char* szEvent,`<br>`const Scaleform::`<br>`GFx::Value* pArgs,`<br>`unsigned nArgs)` |
| 7 | own | `vfunc_7` | `0x140c8efa0` | `virtual void vfunc_7(`<br>`void* a1, TPtr<`<br>`Unk_UISwfEntity_25>`<br>`a2, void* a3, void* a4)` |
| 8 | own | `vfunc_8` | - | `virtual int vfunc_8(`<br>`) = 0` |
| 9 | own | `vfunc_9` | `0x140ace4d0` | `virtual void vfunc_9(`<br>`void*)` |
| 10 | own | `vfunc_10` | `0x140c8efd0` | `virtual void vfunc_10(`<br>`void* a1, bool b)` |

### Vftable `0x142dd3cd8` · subobject +0x0 · 11 slots

COL `0x14325cb98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140acdb50` | `PetSystemTabContents::~PetSystemTabContents` | yes |
| 1 | `0x140c8ef30` | `PetSystemTabContents::vfunc_1` | yes |
| 2 | `0x140c8ef40` | `PetSystemTabContents::vfunc_2` | yes |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x140c8ef50` | `PetSystemTabContents::vfunc_4` | yes |
| 5 | `0x140c8ef60` | `PetSystemTabContents::vfunc_5` | yes |
| 6 | `0x140c8ef80` | `PetSystemTabContents::vfunc_6` | yes |
| 7 | `0x140c8efa0` | `PetSystemTabContents::vfunc_7` | yes |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x140ace4d0` | `PetSystemTabContents::vfunc_9` | yes |
| 10 | `0x140c8efd0` | `PetSystemTabContents::vfunc_10` | yes |

Vftable symbol(s): `??_7PetSystemTabContents@@6B@`

## PostProcessEffect

**class** · size 0xa0 (pin) · bases `NiDefaultClickRenderStep` (source) · vftable `0x142f50a28` · source `src/ms2/placeholder/postprocesseffect.h:36` · status full

RTTI `PostProcessEffect` · TD `0x143a73440` · 1 RTTI vftables, 23 slots · 23 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` | (0x143afa7a8 is<br>NiDefaultClickRenderStep::ms_RTTI) |
| - | `unsigned __int64` | `m_70` |  |
| - | `void*` | `m_78` |  |
| - | `efd::SmartPointer<`<br>`NiRenderedTexture>` | `m_80` | the step's output texture<br>(ctor 0x14127c2a0) |
| - | `efd::SmartPointer<`<br>`NiRenderTargetGroup>` | `m_88` | its render target group (ctor<br>0x1414748a0) |
| - | `unsigned char` | `m_90` | vfunc_15 result (output<br>created) |
| - | `void*` | `m_98` | vfunc_15 argument b (the<br>service's shared targets) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PostProcessEffect` | `0x1416a2910` | `virtual`<br>`~PostProcessEffect() =`<br>`0` |
| 1 | own | `GetRTTI` | - | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | - | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | - | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416a2990` | `virtual bool vfunc_15(`<br>`unsigned int a, void* b)` |
| 16 | own | `vfunc_16` | `0x1416a2b50` | `virtual void vfunc_16(`<br>`)` |
| 17 | own | `vfunc_17` | - | `virtual void* vfunc_17(`<br>`)` |
| 18 | own | `vfunc_18` | - | `virtual void* vfunc_18(`<br>`)` |
| 19 | own | `vfunc_19` | - | `virtual void vfunc_19(`<br>`)` |
| 20 | own | `vfunc_20` | - | `virtual void vfunc_20(`<br>`)` |
| 21 | own | `vfunc_21` | - | `virtual void vfunc_21(`<br>`)` |
| 22 | own | `vfunc_22` | - | `virtual void vfunc_22(`<br>`)` |

### Vftable `0x142f50a28` · subobject +0x0 · 23 slots

COL `0x1432af870` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a2e90` | `PostProcessEffect::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x1416a2ec0` | `PostProcessEffect::vfunc_13` | yes |
| 14 | `0x1416a2eb0` | `PostProcessEffect::vfunc_14` | yes |
| 15 | `0x1416a2990` | `PostProcessEffect::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7PostProcessEffect@@6B@`

## QuestNavigation::TraceContext

**class** · size 0x50 (pin) · bases `CPtred` (source) · namespace `QuestNavigation` · vftable `0x142e14778` · source `src/ms2/placeholder/cquestnavigationmap.h:24` · status partial

RTTI `TraceContext::QuestNavigation` · TD `0x143a73568` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // QuestNavigation trace records (RTTI .?AVTraceContext@QuestNavigation@@ / .?AVTraceResult@QuestNavigation@@, 0x50 each).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | map id |
| +0x20 | `std::set<unsigned>` | `m_20` | npc ids |
| +0x30 | `std::set<int>` | `m_30` | interact object ids |
| +0x40 | `std::set<unsigned>` | `m_40` | liftable ids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TraceContext` | `0x140c903c0` | `virtual ~TraceContext()` |

### Vftable `0x142e14778` · subobject +0x0 · 1 slots

COL `0x14326aa68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c905f0` | `TraceContext::QuestNavigation::`<br>`~QuestNavigation` | - |

Vftable symbol(s): `??_7TraceContext@QuestNavigation@@6B@`

## QuestNavigation::TraceResult

**class** · size 0x50 (pin) · bases `CPtred` (source) · namespace `QuestNavigation` · vftable `0x142e14788` · source `src/ms2/placeholder/cquestnavigationmap.h:36` · status full

RTTI `TraceContext::QuestNavigation` · TD `0x143a735a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // QuestNavigation trace records (RTTI .?AVTraceContext@QuestNavigation@@ / .?AVTraceResult@QuestNavigation@@, 0x50 each).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | quest id (not reset by Clear) |
| +0x1c | `int` | `m_1c` |  |
| +0x20 | `efd::Point3` | `m_20` |  |
| +0x2c | `efd::Point3` | `m_2c` |  |
| +0x38 | `CStringW` | `m_38` |  |
| +0x40 | `MS2Ptr<TraceContext>` | `m_40` |  |

### Vftable `0x142e14788` · subobject +0x0 · 1 slots

COL `0x14326aae8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c90630` | `TraceResult::QuestNavigation::`<br>`~QuestNavigation` | - |

Vftable symbol(s): `??_7TraceResult@QuestNavigation@@6B@`

## RankDuelStatisticalData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142e38048` · source `src/ms2/placeholder/cpvprankduelcomponent.h:18` · status full

RTTI `RankDuelStatisticalData` · TD `0x143a77d18` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // 0x142e... with the destructor only) and RankDuelStatisticalData (RTTI .?AVRankDuelStatisticalData@@, 0x28 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_key` | map key |
| +0x1c | `int` | `m_value1c` | (summed into the component's +0x2c) |
| +0x20 | `int` | `m_value20` | (summed into the component's +0x30) |
| +0x24 | `bool` | `m_flag24` |  |

### Vftable `0x142e38048` · subobject +0x0 · 1 slots

COL `0x143273d68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dc1970` | `RankDuelStatisticalData::`<br>`~RankDuelStatisticalData` | - |

Vftable symbol(s): `??_7RankDuelStatisticalData@@6B@`

## RecodeMgr

**class** · size 0x78 (pin) · bases `CThread`, `TSingleton<RecodeMgr>` (source) · vftable `0x142e15448` (base subobject) · source `src/ms2/placeholder/recodemgr.h:14` · status partial

RTTI `RecodeMgr` · TD `0x143a738b0` · 2 RTTI vftables, 3 slots · flags: vtable-base-only, rtti-vftables

> // recodemgr.h - RecodeMgr (RTTI .?AVRecodeMgr@@, 0x78 bytes): the screen-recording service of the client. NOT an original

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CThread` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`RecodeMgr>` | 24 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `char` | `m_pad_20[0x18]` | not touched by the ctor |
| +0x38 | `CLockCriticalSection` | `m_lock` |  |
| +0x68 | `int` | `m_bRecording` |  |
| +0x6c | `int` | `m_6c` |  |
| +0x70 | `int` | `m_70` |  |
| +0x74 | `int` | `m_74` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RecodeMgr` | `0x140c9bac0` | `virtual ~RecodeMgr()` |

### Vftable `0x142e15448` · subobject +0x0 · 2 slots

COL `0x14326af30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c9c160` | `RecodeMgr::~RecodeMgr` | yes |
| 1 | `0x1401d4030` | `CThread::vfunc_1` | yes |

### Vftable `0x142e15460` · subobject +0x18 · 1 slots

COL `0x14326b030` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c9c0c8` | `RecodeMgr::~RecodeMgr` | yes |

Vftable symbol(s): `??_7RecodeMgr@@6BCThread@@@`, `??_7RecodeMgr@@6B?$TSingleton@VRecodeMgr@@@@@`

## ReconnectionContext

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142cf2940` · source `src/ms2/placeholder/reconnectionstructs.h:25` · status partial

RTTI `ReconnectionContext` · TD `0x143a54ec0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` |  |
| - | `CString` | `m_20` |  |
| - | `int` | `m_28` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ReconnectionContext` | - | `virtual`<br>`~ReconnectionContext()` |

### Vftable `0x142cf2940` · subobject +0x0 · 1 slots

COL `0x143228260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14020a8b0` | `ReconnectionContext::~ReconnectionContext` | yes |

Vftable symbol(s): `??_7ReconnectionContext@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/clientreconnectionstructs.h:37`

## ReconnectionContextCli

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142cf2950` · source `src/ms2/placeholder/reconnectionstructs.h:36` · status partial

RTTI `ReconnectionContextCli` · TD `0x143a54ef0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_attempt` |  |
| +0x1c | `int` | `m_maxAttempts` |  |
| +0x20 | `int` | `m_postParam` |  |
| +0x24 | `int` | `m_session` |  |
| +0x28 | `bool` | `m_pending` |  |
| +0x2c | `int` | `m_lastError` |  |
| +0x30 | `bool` | `m_disabled` |  |
| +0x34 | `int` | `m_startTick` |  |
| +0x38 | `int` | `m_lastTick` |  |
| - | `int` | `m_3c` |  |
| +0x40 | `CString` | `m_host` |  |
| +0x48 | `int` | `m_port` |  |
| +0x4c | `int` | `m_deadline` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ReconnectionContextCli` | - | `virtual`<br>`~ReconnectionContextCli(`<br>`)` |

### Vftable `0x142cf2950` · subobject +0x0 · 1 slots

COL `0x1432282e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14020a8f0` | `ReconnectionContextCli::`<br>`~ReconnectionContextCli` | yes |

Vftable symbol(s): `??_7ReconnectionContextCli@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/clientreconnectionstructs.h:51`

## ReconnectionOptions

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142cf2930` · source `src/ms2/placeholder/reconnectionstructs.h:13` · status partial

RTTI `ReconnectionOptions` · TD `0x143a54e90` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_values[11]` | (0x2c payload bytes); an array, so a local is a<br>/GS buffer as in the exe |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ReconnectionOptions` | - | `virtual`<br>`~ReconnectionOptions()` |

### Vftable `0x142cf2930` · subobject +0x0 · 1 slots

COL `0x1432281e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14020a930` | `ReconnectionOptions::~ReconnectionOptions` | yes |

Vftable symbol(s): `??_7ReconnectionOptions@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/clientreconnectionstructs.h:23`

## ReloadablePostProcess

**class** · size 0xb8 (pin) · bases `PostProcessEffect` (source) · vftable `0x142f50ae8` · source `src/ms2/placeholder/postprocesseffect.h:65` · status partial

RTTI `ReloadablePostProcess` · TD `0x143a91cd8` · 1 RTTI vftables, 24 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PostProcessEffect` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| - | `NiFixedString` | `m_a0` |  |
| - | `unsigned char` | `m_a8` |  |
| - | `void*` | `m_b0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetRTTI` | - | `virtual const NiRTTI* GetRTTI()`<br>`const` |
| 13 | own | `vfunc_13` | `0x141626ab0` | `virtual bool vfunc_13()` |
| 14 | own | `vfunc_14` | `0x141626aa0` | `virtual bool vfunc_14()` |
| 21 | own | `vfunc_21` | `0x1416a2c60` | `virtual void vfunc_21()` |
| 23 | own | `vfunc_23` | - | `virtual bool vfunc_23() = 0` |

### Vftable `0x142f50ae8` · subobject +0x0 · 24 slots

COL `0x1432af898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a2dd0` | `ReloadablePostProcess::`<br>`~ReloadablePostProcess` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a2ea0` | `ReloadablePostProcess::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x141626ab0` | `ReloadablePostProcess::vfunc_13` | yes |
| 14 | `0x141626aa0` | `ReloadablePostProcess::vfunc_14` | yes |
| 15 | `0x1416a2990` | `PostProcessEffect::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x1416a2c60` | `ReloadablePostProcess::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |
| 23 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7ReloadablePostProcess@@6B@`

## RideeData::Basic

**class** · size 0xd8 (pin) · bases `IDataCheck` (source) · namespace `RideeData` · vftable `0x142d8a8e8` · source `src/ms2/placeholder/crideedata.h:81` · status partial

RTTI `Basic` · TD `0x143a63330` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IDataCheck` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nId` | "id" |
| +0x0c | `int` | `m_nParentId` | "pID" |
| +0x10 | `int` | `m_nType` | "type" (default / battle /<br>object) |
| +0x18 | `CString` | `m_strKfm` | "kfm" |
| +0x20 | `CString` | `m_strKfm2` | "kfm2" |
| +0x28 | `CString` | `m_strNif` | "nif" |
| +0x30 | `float` | `m_fScale` | "scale" |
| +0x34 | `int` | `m_nHideRider` |  |
| +0x38 | `int` | `m_nBattleLife` |  |
| +0x3c | `int` | `m_nEnableRideOffUI` |  |
| +0x40 | `int` | `m_nUseRidingUI` |  |
| +0x44 | `int` | `m_nHidePCInfo` |  |
| +0x48 | `int` | `m_nSkillSetId` |  |
| +0x4c | `float` | `m_fSummonCastTime` | "rideSummonCastTime" (ms) |
| +0x50 | `float` | `m_fWalkSpeed` |  |
| +0x54 | `float` | `m_fRunSpeed` |  |
| +0x58 | `float` | `m_fRunXSpeed` |  |
| +0x5c | `float` | `m_fSwimSpeed` |  |
| +0x60 | `int` | `m_nEnableSwim` |  |
| +0x64 | `int` | `m_pad64` |  |
| +0x68 | `CString` | `m_strIdleXMotion` |  |
| +0x70 | `CString` | `m_strRunXMotion` |  |
| +0x78 | `__int64` | `m_nRunXConsumeEp` |  |
| +0x80 | `int` | `m_nFallDamageDown` |  |
| +0x84 | `int` | `m_nShowRideeNameTag` |  |
| +0x88 | `int` | `m_nDisablePickUp` |  |
| +0x8c | `int` | `m_nDisableHideOnBush` |  |
| +0x90 | `CString` | `m_strPressXEffectIdle` |  |
| +0x98 | `CString` | `m_strPressXEffectRun` |  |
| +0xa0 | `CString` | `m_strA0` |  |
| +0xa8 | `CString` | `m_strPressXEffectIdleNonstop` |  |
| +0xb0 | `CString` | `m_strPressXEffectRunNonstop` |  |
| +0xb8 | `CString` | `m_strLoopEffect` |  |
| +0xc0 | `CString` | `m_strRideOffBySkillEffect` |  |
| +0xc8 | `Unk_RiderPtr` | `m_spRider` | the default seat |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140782f90` | `virtual int vfunc_0()` |

### Vftable `0x142d8a8e8` · subobject +0x0 · 1 slots

COL `0x143249560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140782f90` | `RideeData::Basic::vfunc_0` | yes |

Vftable symbol(s): `??_7Basic@RideeData@@6B@`

## RideeData::Collision

**class** · size 0x18 (pin) · bases `IDataCheck` (source) · namespace `RideeData` · vftable `0x142d8a8f8` · source `src/ms2/placeholder/crideedata.h:128` · status partial

RTTI `Collision` · TD `0x143a63390` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IDataCheck` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `float` | `m_fWidth` |  |
| +0x0c | `float` | `m_fHeight` |  |
| +0x10 | `float` | `m_fDepth` |  |
| +0x14 | `bool` | `m_bPhysic` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1407837e0` | `virtual int vfunc_0()` |

### Vftable `0x142d8a8f8` · subobject +0x0 · 1 slots

COL `0x143249660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407837e0` | `RideeData::Collision::vfunc_0` | yes |

Vftable symbol(s): `??_7Collision@RideeData@@6B@`

## RideeData::FaceCamera

**class** · size 0x20 (pin) · bases `IDataCheck` (source) · namespace `RideeData` · vftable `0x142d8a918` · source `src/ms2/placeholder/crideedata.h:159` · status partial

RTTI `FaceCamera` · TD `0x143a633e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IDataCheck` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `efd::Point3` | `m_vLookAtPosition` |  |
| +0x14 | `efd::Point3` | `m_vCameraPosition` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140783ae0` | `virtual int vfunc_0()` |

### Vftable `0x142d8a918` · subobject +0x0 · 1 slots

COL `0x143249760` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140783ae0` | `RideeData::FaceCamera::vfunc_0` | yes |

Vftable symbol(s): `??_7FaceCamera@RideeData@@6B@`

## RideeData::Passengers

**class** · size 0x18 (pin) · bases `IDataCheck` (source) · namespace `RideeData` · vftable `0x142d8a938` · source `src/ms2/placeholder/crideedata.h:188` · status partial

RTTI `Passengers` · TD `0x143a63440` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IDataCheck` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::map<int, Unk_RiderPtr>` | `m_seats` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140783ff0` | `virtual int vfunc_0()` |

### Vftable `0x142d8a938` · subobject +0x0 · 1 slots

COL `0x143249860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140783ff0` | `RideeData::Passengers::vfunc_0` | yes |

Vftable symbol(s): `??_7Passengers@RideeData@@6B@`

## RideeData::Rider

**struct** · size 0x70 (pin) · namespace `RideeData` · vftable unknown · source `src/ms2/placeholder/crideedata.h:30` · status full

flags: assumed-names

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nPassengerId` | "passengerid" |
| +0x08 | `CString` | `m_strRideBone` | "rideBone" |
| +0x10 | `efd::Point3` | `m_vTranslation` | "rideTranslation" |
| +0x1c | `efd::Point3` | `m_vRotation` | "rideRotation" |
| +0x28 | `CString` | `m_strAniPC` | "rideAniPC" |
| +0x30 | `CString` | `m_strAniPCIdle` |  |
| +0x38 | `CString` | `m_strAniPCRun` |  |
| +0x40 | `CString` | `m_strAniPCJump` |  |
| +0x48 | `CString` | `m_strAniPCSPIdle` |  |
| +0x50 | `CString` | `m_strAniPCSPRun` |  |
| +0x58 | `CString` | `m_strAniPCSPJump` |  |
| +0x60 | `float` | `m_fNameTagOffsetY` |  |
| +0x64 | `float` | `m_fHpBarOffsetY` |  |
| +0x68 | `int` | `m_nNameTagHide` |  |
| +0x6c | `int` | `m_nUseRidingNavi` |  |

## RideeData::Shadow

**class** · size 0x10 (pin) · bases `IDataCheck` (source) · namespace `RideeData` · vftable `0x142d8a908` · source `src/ms2/placeholder/crideedata.h:145` · status partial

RTTI `Shadow` · TD `0x143a633c0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IDataCheck` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `float` | `m_fScale` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140783960` | `virtual int vfunc_0()` |

### Vftable `0x142d8a908` · subobject +0x0 · 1 slots

COL `0x1432496e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140783960` | `RideeData::Shadow::vfunc_0` | yes |

Vftable symbol(s): `??_7Shadow@RideeData@@6B@`

## RideeData::Stat

**class** · size 0x120 (pin) · bases `IDataCheck` (source) · namespace `RideeData` · vftable `0x142d8a928` · source `src/ms2/placeholder/crideedata.h:174` · status partial

RTTI `Stat` · TD `0x143a63418` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IDataCheck` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `__int64` | `m_values[0x23]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140783e40` | `virtual int vfunc_0()` |

### Vftable `0x142d8a928` · subobject +0x0 · 1 slots

COL `0x1432497e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140783e40` | `RideeData::Stat::vfunc_0` | yes |

Vftable symbol(s): `??_7Stat@RideeData@@6B@`

## Scaleform::GFxIMEManagerWin32

**class** · size unknown · bases `IMEManagerBase` (source) · namespace `Scaleform` · vftable `0x1431383e0` · source `src/ms2/placeholder/gfximemanagerwin32.h:13` · status partial

RTTI `GFxIMEManagerWin32` · flags: assumed-names, vtable-slots-unknown, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `UInt32` | `m_80` |  |
| +0x84 | `UInt32` | `m_dwConversionMode` | (GFxManager::FUN_1422af8a0; 0x1000000<br>= none) |

Vftable symbol(s): `??_7GFxIMEManagerWin32@IME@GFx@Scaleform@@6B@`

## Scaleform::HALInitParams

**struct** · size unknown · namespace `Scaleform` · vftable unknown · source `src/ms2/placeholder/gfxrenderer2d.h:25` · status partial

flags: size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `MemoryManager*` | `pMemoryManager` |  |
| +0x08 | `unsigned long` | `ConfigFlags` |  |
| +0x10 | `void*` | `RenderThreadId` |  |
| +0x18 | `Ptr<TextureManager>` | `pTextureManager` |  |
| +0x20 | `Ptr<RenderBufferManager>` | `pRenderBufferManager` |  |
| +0x28 | `unsigned` | `RenderQueueSize` |  |

*Other unit-local views:* `src/ms2/placeholder/gfxrenderer2d.h:42`

## Scaleform::MS2VideoSoundSystemDX8

**class** · size 0x20 (comment) · bases `VideoSoundSystem` (source) · namespace `Scaleform` · vftable `0x14311b1c8` · source `src/ms2/placeholder/sfvideo.h:34` · status partial

RTTI `MS2VideoSoundSystemDX8::Video::GFx::Scaleform`

> // MS2VideoSoundSystemDX8 (RTTI .?AVMS2VideoSoundSystemDX8@Video@GFx@Scaleform@@, 0x20 bytes, vftable 0x14311b1c8 with 3

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `class MS2VideoSoundSystemDX8Impl*` | `pImpl` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Create` | `0x1422fe920` | `virtual VideoSound* Create()` |

Vftable symbol(s): `??_7MS2VideoSoundSystemDX8@Video@GFx@Scaleform@@6B@`

## Scaleform::Renderer2D

**class** · size unknown · namespace `Scaleform` · vftable `0x143183fb0` · source `src/ms2/placeholder/gfxrenderhandle.h:102` · status partial

RTTI `Renderer2D` · flags: vtable-slots-unknown, size-unknown, no-fields

Vftable symbol(s): `??_7Renderer2D@Render@Scaleform@@6B@`

*Other unit-local views:* `src/ms2/placeholder/gfxrenderhelpers.h:28`

## Scaleform::RTHandle

**class** · size unknown · namespace `Scaleform` · vftable unknown · source `src/ms2/placeholder/gfxrenderhandle.h:93` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `pData` |  |

*Other unit-local views:* `src/ms2/client/ms2/gfxmoviebackground.cpp:238`

## SetItemTable

**class** · size 0x98 (pin) · bases `TSingleton<SetItemTable>`, `CValidData<SetItemTable>` (source) · vftable `0x142d8e138` (base subobject) · source `src/ms2/placeholder/setitemtable.h:21` · status partial

RTTI `SetItemTable` · TD `0x143a64068` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

> // setitemtable.h - SetItemTable (RTTI .?AVSetItemTable@@, 0x98 bytes): the equipment set table, read from

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`SetItemTable>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`SetItemTable>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `bool` | `s_bInit` | DAT_143ab0fa8 |
| +0x10 | `CLockCriticalSection` | `m_lock` |  |
| +0x40 | `ATL::CAtlMap<int,`<br>`SetItemInfoPtr>` | `m_map` | set id -> row |
| +0x88 | `std::multimap<unsigned,`<br>`SetItemInfoPtr>` | `m_byItem` | piece item id -> sets |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SetItemTable` | `0x1407c4a50` | `virtual ~SetItemTable()` |

### Vftable `0x142d8e138` · subobject +0x0 · 1 slots

COL `0x14324a900` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407c76d0` | `SetItemTable::~SetItemTable` | yes |

### Vftable `0x142d8e148` · subobject +0x8 · 1 slots

COL `0x14324aa50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407c75b8` | `SetItemTable::~SetItemTable` | yes |

Vftable symbol(s): `??_7SetItemTable@@6B?$TSingleton@VSetItemTable@@@@@`, `??_7SetItemTable@@6B?$CValidData@VSetItemTable@@@@@`

## SidePopupTalkParam

**class** · size 0xd0 (pin) · bases `CPtred` (source) · vftable `0x142e5b3a0` · source `src/ms2/placeholder/sidepopuptalkparam.h:13` · status full

RTTI `SidePopupTalkParam` · TD `0x143a7bc60` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // sidepopuptalkparam.h - PLACEHOLDER for SidePopupTalkParam (RTTI .?AVSidePopupTalkParam@@, vftable 0x142e5b3a0,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nKind` | "type": the ui type<br>(talk 0, movie 1, cutin<br>2, talkbottom 3) |
| +0x20 | `std::vector<unsigned>` | `m_script` | string table 0x44 ids;<br>one is picked at random<br>as the text |
| +0x38 | `CStringW` | `m_strText` | "msg" (used when<br>m_script is empty) |
| +0x40 | `CStringA` | `m_strIcon` | "illust" |
| +0x48 | `CStringA` | `m_strName` | "movie" (usm) |
| +0x50 | `unsigned` | `m_nNpcId` | "duration" (tick value) |
| +0x58 | `CStringA` | `m_strSound` | "voice" |
| +0x60 | `CStringA` | `m_strScript` | "sound" |
| +0x68 | `CStringA` | `m_str68` | "mapTile" image path<br>(scenestategame 0x11f) |
| +0x70 | `CStringW` | `m_str70` | "mapName" display name |
| +0x78 | `CStringA` | `m_str78` | "expire" |
| +0x80 | `CStringW` | `m_strUserValue` | "userValue" |
| +0x88 | `ATL::CAtlMap<CStringA,`<br>`CStringW, ATL::`<br>`CStringElementTraits<`<br>`CStringA> >` | `m_extra` | extra AS members (name<br>-> value) |

### Vftable `0x142e5b3a0` · subobject +0x0 · 1 slots

COL `0x14327b660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e91870` | `SidePopupTalkParam::~SidePopupTalkParam` | - |

Vftable symbol(s): `??_7SidePopupTalkParam@@6B@`

## SingletonClass

**class** · size unknown · vftable unknown · source `src/ms2/placeholder/singletonclass.h:16` · status partial

RTTI `V?$SingletonClass::V<T>` · flags: assumed-names, size-unknown, offsets-incomplete

> // singletonclass.h - PLACEHOLDER for SingletonClass<T> (RTTI .?AV?$SingletonClass@V<T>@@@@): the empty singleton base of the

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `T*` | `ms_pSingleton` |  |

*Other unit-local views:* `src/ms2/unnamed/unit_1414a1c30.cpp:308`

## SoftParticlesManager

**class** · size 0x28 (pin) · bases `NiRefObject` (source) · vftable `0x142db5b48` · source `src/ms2/placeholder/softparticlesmanager.h:12` · status partial

RTTI `name` · TD `0x143a69408` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // softparticlesmanager.h - SoftParticlesManager (0x28 bytes; RTTI name from vftable 0x142db5b48; ctor

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `efd::SmartPointer<`<br>`NiViewRenderClick>` | `m_spClick` | the "SoftParticleClick"<br>render click |
| +0x18 | `efd::SmartPointer<`<br>`Ni3DRenderView>` | `m_spView` | the mirrored 3D view |
| +0x20 | `efd::SmartPointer<`<br>`NiMaterial>` | `m_spMaterial` | the material created for<br>the view |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SoftParticlesManager` | `0x1417738e0` | `virtual`<br>`~SoftParticlesManager(`<br>`)` |

### Vftable `0x142db5b48` · subobject +0x0 · 2 slots

COL `0x143255ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409a8710` | `SoftParticlesManager::~SoftParticlesManager` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7SoftParticlesManager@@6B@`

## SoundPropertyMgr

**class** · size 0xe0 (pin) · bases `TSingleton<SoundPropertyMgr>`, `CValidData<SoundPropertyMgr>` (source) · vftable `0x142f69220` (base subobject) · source `src/ms2/placeholder/soundpropertymgr.h:11` · status partial

RTTI `SoundPropertyMgr` · TD `0x143a95770` · 2 RTTI vftables, 2 slots · flags: assumed-names, vtable-base-only, offsets-incomplete, rtti-vftables

> // soundpropertymgr.h - PLACEHOLDER for SoundPropertyMgr (RTTI .?AVSoundPropertyMgr@@, 0xe0 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`SoundPropertyMgr>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `CValidData<class`<br>`SoundPropertyMgr>` | 8 | -1 | 0 | 0 | 77 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `char` | `m_pad_10[0xe0 - 0x10]` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SoundPropertyMgr` | - | `virtual ~SoundPropertyMgr()` |

### Vftable `0x142f69220` · subobject +0x0 · 1 slots

COL `0x1432b50d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417a37a0` | `SoundPropertyMgr::~SoundPropertyMgr` | yes |

### Vftable `0x142f69230` · subobject +0x8 · 1 slots

COL `0x1432b5220` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417a348c` | `SoundPropertyMgr::~SoundPropertyMgr` | yes |

Vftable symbol(s): `??_7SoundPropertyMgr@@6B?$TSingleton@VSoundPropertyMgr@@@@@`, `??_7SoundPropertyMgr@@6B?$CValidData@VSoundPropertyMgr@@@@@`

*Other unit-local views:* `src/ms2/client/ms2/soundproperty.h:123`

## SpecialNPCInfo

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/placeholder/specialnpcinfo.h:11` · status full

RTTI `of` · flags: assumed-names

> // specialnpcinfo.h - PLACEHOLDER for SpecialNPCInfo (real name from the RTTI of TPtredDummy<SpecialNPCInfo>), 0x20 bytes:

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nNpcId` |  |
| +0x04 | `unsigned` | `m_nFieldId` |  |
| +0x08 | `int` | `m_n08` | the level (sort key of the world map icons;<br>read as |
| +0x10 | `__int64` | `m_n10` |  |
| +0x18 | `int` | `m_n18` |  |

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:9734`

## State

**class** · size 0x40 (pin) · vftable `0x142f6c218` · source `src/ms2/placeholder/state.h:51` · status full

RTTI `State` · TD `0x143a6bfc8` · 1 RTTI vftables, 36 slots · 36 recovered slots · flags: rtti-vftables

> // state.h - State (RTTI .?AVState@@, vftable 0x142f6c218, 36 slots, 0x40 bytes) and StateData (RTTI .?AVStateData@@,

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `PCBase*` | `m_pOwner` |  |
| +0x10 | `int` | `m_n10` |  |
| +0x14 | `int` | `m_n14` | (ctor: 1) |
| +0x18 | `std::list<unsigned>` | `m_ids` |  |
| +0x28 | `int` | `m_n28` |  |
| +0x30 | `MS2Ptr<StateData>` | `m_spData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~State` | `0x1417b7dc0` | `virtual ~State()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1() = 0` |
| 2 | own | `vfunc_2` | `0x1417b7e20` | `virtual void vfunc_2(int n)` |
| 3 | own | `vfunc_3` | `0x1417b7e60` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417b7e80` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417b7f50` | `virtual void vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x1417b7f90` | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | `0x1417b7fa0` | `virtual void vfunc_7(int n)` |
| 8 | own | `vfunc_8` | `0x1417b7fb0` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417b8070` | `virtual void vfunc_9(double`<br>`fTime)` |
| 10 | own | `vfunc_10` | `0x1417b8090` | `virtual void vfunc_10(float`<br>`a, float b, float c, float d,`<br>`int e)` |
| 11 | own | `AnimActivated` | `0x1417b80d0` | `virtual void AnimActivated(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 12 | own | `TextKeyEvent` | `0x1417b80f0` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`const NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequence* pkSeq,`<br>`floa` |
| 13 | own | `EndOfSequence` | `0x1417b8110` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 14 | own | `vfunc_14` | `0x1417b8130` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x1417b8150` | `virtual int vfunc_15()` |
| 16 | own | `vfunc_16` | `0x1417b8160` | `virtual int vfunc_16()` |
| 17 | own | `vfunc_17` | `0x1417b8170` | `virtual int vfunc_17()` |
| 18 | own | `vfunc_18` | `0x1417b8190` | `virtual int vfunc_18()` |
| 19 | own | `vfunc_19` | `0x1417b81b0` | `virtual int vfunc_19()` |
| 20 | own | `vfunc_20` | `0x1417b81d0` | `virtual int vfunc_20()` |
| 21 | own | `vfunc_21` | `0x1417b81e0` | `virtual void vfunc_21(int n)` |
| 22 | own | `vfunc_22` | `0x1417b81f0` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 23 | own | `vfunc_23` | `0x1417b8220` | `virtual void vfunc_23()` |
| 24 | own | `vfunc_24` | `0x1417b8230` | `virtual void vfunc_24()` |
| 25 | own | `vfunc_25` | `0x1417b8240` | `virtual bool vfunc_25(int n,`<br>`void* p)` |
| 26 | own | `vfunc_26` | `0x1417b8280` | `virtual void vfunc_26(`<br>`Unk_StateDataArg* p)` |
| 27 | own | `vfunc_27` | `0x1417b82d0` | `virtual MS2Ptr<StateData>`<br>`vfunc_27()` |
| 28 | own | `vfunc_28` | `0x1417b8310` | `virtual bool vfunc_28(`<br>`MS2Ptr<Unk_StateArg22> p)` |
| 29 | own | `vfunc_29` | `0x1417b93b0` | `virtual void vfunc_29(`<br>`MS2Ptr<Unk_StateArg29> p)` |
| 30 | own | `vfunc_30` | `0x1417b93e0` | `virtual void vfunc_30(`<br>`MS2Ptr<Unk_StateArg29> p)` |
| 31 | own | `vfunc_31` | `0x1417b9410` | `virtual void vfunc_31(int n)` |
| 34 | own | `vfunc_34` | `0x1417b9420` | `virtual void vfunc_34()` |
| 35 | own | `vfunc_35` | `0x1417b9430` | `virtual StateData* vfunc_35(`<br>`)` |

### Vftable `0x142f6c218` · subobject +0x0 · 36 slots

COL `0x1432b54f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417ba930` | `State::~State` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417b7e80` | `State::vfunc_4` | yes |
| 5 | `0x1417b7f50` | `State::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417b82d0` | `State::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7State@@6B@`, `??_7State@GFx@Scaleform@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uimicrogamecoupledance.cpp:854`

## StateCoupleEmotion

**class** · size 0xa8 (pin) · bases `State` (source) · vftable `0x142de5940` · source `src/ms2/placeholder/statecoupleemotion.h:103` · status partial

RTTI `StateCoupleEmotion` · TD `0x143a6e5c0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<`<br>`StateCoupleEmotionData>` | `m_spCoupleData` |  |
| +0x50 | `MS2Ptr<`<br>`CoupleEmotionAnimInfo>` | `m_spAnimInfo` |  |
| +0x60 | `efd::Point3` | `m_posSaved` | position before the<br>emotion started |
| +0x6c | `unsigned` | `m_n6c` | time (ms) the current<br>phase was entered |
| +0x70 | `NiNodePtr` | `m_spLoopEffectNode` |  |
| +0x78 | `ATL::CRBMap<`<br>`CStringA, int>` | `m_effects` | effect name -> effect<br>handle |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateCoupleEmotion` | `0x140b80820` | `virtual`<br>`~StateCoupleEmotion()` |
| 1 | own | `vfunc_1` | `0x140b86220` | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140b81950` | `virtual void vfunc_2(`<br>`int n)` |
| 3 | own | `vfunc_3` | `0x140b80f00` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140b808a0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140b80d10` | `virtual void vfunc_5(`<br>`int n)` |
| 6 | own | `vfunc_6` | `0x140b81650` | `virtual void vfunc_6(`<br>`)` |
| 8 | own | `vfunc_8` | `0x140b81830` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x140b810d0` | `virtual void vfunc_9(`<br>`double fTime)` |
| 12 | own | `TextKeyEvent` | `0x140b81a30` | `virtual void`<br>`TextKeyEvent(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID, const`<br>`NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequence*`<br>`pkSeq, floa` |
| 13 | own | `EndOfSequence` | `0x140b81670` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 22 | own | `vfunc_22` | `0x140b81da0` | `virtual int vfunc_22(`<br>`MS2Ptr<Unk_StateArg22>`<br>`p)` |
| 24 | own | `vfunc_24` | `0x140b811d0` | `virtual void vfunc_24(`<br>`)` |
| 27 | own | `vfunc_27` | `0x140b86100` | `virtual MS2Ptr<`<br>`StateData> vfunc_27()` |
| 28 | own | `vfunc_28` | `0x140b81f70` | `virtual bool vfunc_28(`<br>`MS2Ptr<Unk_StateArg22>`<br>`p)` |

### Vftable `0x142de5940` · subobject +0x0 · 36 slots

COL `0x143262628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b86080` | `StateCoupleEmotion::~StateCoupleEmotion` | yes |
| 1 | `0x140b86220` | `StateCoupleEmotion::vfunc_1` | yes |
| 2 | `0x140b81950` | `StateCoupleEmotion::vfunc_2` | yes |
| 3 | `0x140b80f00` | `StateCoupleEmotion::vfunc_3` | yes |
| 4 | `0x140b808a0` | `StateCoupleEmotion::vfunc_4` | yes |
| 5 | `0x140b80d10` | `StateCoupleEmotion::vfunc_5` | yes |
| 6 | `0x140b81650` | `StateCoupleEmotion::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x140b81830` | `StateCoupleEmotion::vfunc_8` | yes |
| 9 | `0x140b810d0` | `StateCoupleEmotion::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x140b81a30` | `StateCoupleEmotion::TextKeyEvent` | yes |
| 13 | `0x140b81670` | `StateCoupleEmotion::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x140b81da0` | `StateCoupleEmotion::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x140b811d0` | `StateCoupleEmotion::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140b86100` | `StateCoupleEmotion::vfunc_27` | yes |
| 28 | `0x140b81f70` | `StateCoupleEmotion::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateCoupleEmotion@@6B@`

## StateCoupleEmotionData

**class** · size 0x40 (pin) · bases `StateData` (source) · vftable `0x142de5910` · source `src/ms2/placeholder/statecoupleemotion.h:28` · status partial

RTTI `StateCoupleEmotionData` · TD `0x143a6e560` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nEmotion` | coupleEmotion table id |
| +0x1c | `int` | `m_nPartnerId` | object id of the other actor |
| +0x20 | `int` | `m_nRequesterId` | object id of the actor that asked |
| +0x24 | `int` | `m_nAni` | animation index |
| +0x28 | `efd::Point3` | `m_posStart` |  |
| +0x34 | `efd::Point3` | `m_posEnd` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140b7fb00` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x140b7fbe0` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142de5910` · subobject +0x0 · 3 slots

COL `0x143262520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b860c0` | `StateCoupleEmotionData::`<br>`~StateCoupleEmotionData` | - |
| 1 | `0x140b7fb00` | `StateCoupleEmotionData::vfunc_1` | yes |
| 2 | `0x140b7fbe0` | `StateCoupleEmotionData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateCoupleEmotionData@@6B@`

## StateData

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142f6cde0` · source `src/ms2/placeholder/state.h:41` · status partial

RTTI `StateData` · TD `0x143a6c0d0` · 1 RTTI vftables, 3 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateData` | `0x1417c0b00` | `virtual ~StateData()` |
| 1 | own | `vfunc_1` | `0x1417c0b30` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417c0b50` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6cde0` · subobject +0x0 · 3 slots

COL `0x1432b5788` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c1e00` | `StateData::~StateData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateData@@6B@`

## StateTriggerEmotionData

**class** · size 0x48 (pin) · bases `StateData` (source) · vftable `0x142f6d9d8` · source `src/ms2/placeholder/statetriggeremotiondata.h:11` · status full

RTTI `StateTriggerEmotionData` · TD `0x143a95d88` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<`<br>`CStringA>` | `m_aEmotions` | emotion names |
| +0x38 | `int` | `m_nMode` | 0 = from a list, 1 = single |
| +0x3c | `int` | `m_nFlag` |  |
| +0x40 | `int` | `m_nValue` |  |
| +0x44 | `bool` | `m_bLoop` | play the first animation<br>looped |
| - | `char` | `m_pad_45[3]` |  |

### Vftable `0x142f6d9d8` · subobject +0x0 · 3 slots

COL `0x1432b63d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c5580` | `StateTriggerEmotionData::`<br>`~StateTriggerEmotionData` | - |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateTriggerEmotionData@@6B@`

## StateWeddingEmotion

**class** · size 0x70 (pin) · bases `State` (source) · vftable `0x142dd2c80` · source `src/ms2/placeholder/stateweddingemotion.h:90` · status partial

RTTI `StateWeddingEmotion` · TD `0x143a6c228` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<`<br>`StateWeddingEmotionData>` | `m_spData` |  |
| +0x50 | `unsigned` | `m_n50` | start time (ms) |
| +0x58 | `MS2Ptr<`<br>`WeddingEmotionData>` | `m_spEmotion` | the row the animation names<br>come from |
| +0x68 | `unsigned` | `m_n68` | animation index |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateWeddingEmotion` | `0x140ac6790` | `virtual`<br>`~StateWeddingEmotion(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140ac7500` | `virtual int vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x140ac6c40` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x140ac67e0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140ac6c70` | `virtual void vfunc_5(`<br>`int n)` |
| 7 | own | `vfunc_7` | `0x140ac6bc0` | `virtual void vfunc_7(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x140ac6ca0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x140ac6ce0` | `virtual void vfunc_9(`<br>`double fTime)` |
| 13 | own | `EndOfSequence` | `0x140ac6d10` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned`<br>`int eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float`<br>`fEventTime)` |
| 22 | own | `vfunc_22` | `0x140ac7090` | `virtual int vfunc_22(`<br>`MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 27 | own | `vfunc_27` | `0x140ac7460` | `virtual MS2Ptr<`<br>`StateData> vfunc_27(`<br>`)` |

### Vftable `0x142dd2c80` · subobject +0x0 · 36 slots

COL `0x14325cb18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac73e0` | `StateWeddingEmotion::~StateWeddingEmotion` | yes |
| 1 | `0x140ac7500` | `StateWeddingEmotion::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140ac6c40` | `StateWeddingEmotion::vfunc_3` | yes |
| 4 | `0x140ac67e0` | `StateWeddingEmotion::vfunc_4` | yes |
| 5 | `0x140ac6c70` | `StateWeddingEmotion::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x140ac6bc0` | `StateWeddingEmotion::vfunc_7` | yes |
| 8 | `0x140ac6ca0` | `StateWeddingEmotion::vfunc_8` | yes |
| 9 | `0x140ac6ce0` | `StateWeddingEmotion::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x140ac6d10` | `StateWeddingEmotion::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x140ac7090` | `StateWeddingEmotion::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140ac7460` | `StateWeddingEmotion::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateWeddingEmotion@@6B@`

## StateWeddingEmotionData

**class** · size 0x38 (pin) · bases `StateData` (source) · vftable `0x142dd2c60` · source `src/ms2/placeholder/stateweddingemotion.h:59` · status partial

RTTI `StateWeddingEmotionData` · TD `0x143a6c1f8` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_b18` |  |
| - | `char` | `m_pad_19[7]` |  |
| +0x20 | `CString` | `m_strAnim` |  |
| +0x28 | `int` | `m_n28` |  |
| +0x2c | `bool` | `m_b2c` |  |
| +0x2d | `bool` | `m_b2d` |  |
| - | `char` | `m_pad_2e[2]` |  |
| +0x30 | `unsigned` | `m_n30` | duration (ms) |
| - | `int` | `m_pad_34` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateWeddingEmotionData` | `0x140ac6490` | `virtual`<br>`~StateWeddingEmotionData(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140ac64d0` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x140ac65d0` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142dd2c60` · subobject +0x0 · 3 slots

COL `0x14325ca90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ac7420` | `StateWeddingEmotionData::`<br>`~StateWeddingEmotionData` | yes |
| 1 | `0x140ac64d0` | `StateWeddingEmotionData::vfunc_1` | yes |
| 2 | `0x140ac65d0` | `StateWeddingEmotionData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateWeddingEmotionData@@6B@`

## StringIdInterface

**class** · size 0x40 (pin) · bases `StringIdInterfaceBase` (source) · vftable `0x142d8c5e0` · source `src/ms2/placeholder/stringidinterface.h:23` · status partial

RTTI `StringIdInterface` · TD `0x143a639a8` · 1 RTTI vftables, 1 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StringIdInterfaceBase` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StringIdInterface` | - | `virtual ~StringIdInterface(`<br>`)` |

### Vftable `0x142d8c5e0` · subobject +0x0 · 1 slots

COL `0x14324a2e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407ab580` | `StringIdInterface::~StringIdInterface` | yes |

Vftable symbol(s): `??_7StringIdInterface@@6B@`

## StringIdInterfaceBase

**class** · size 0x40 (pin) · vftable `0x142d8c5d0` · source `src/ms2/placeholder/stringidinterface.h:7` · status partial

RTTI `StringIdInterfaceBase` · TD `0x143a638e8` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int kind,` | `id` |  |
| +0x10 | `ATL::CAtlArray<CStringW>` | `arguments` |  |
| - | `bool` | `formatted` |  |
| +0x38 | `CStringW` | `text` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StringIdInterfaceBase` | - | `virtual`<br>`~StringIdInterfaceBase(`<br>`)` |

### Vftable `0x142d8c5d0` · subobject +0x0 · 1 slots

COL `0x14324a0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407ab5c0` | `StringIdInterfaceBase::~StringIdInterfaceBase` | yes |

Vftable symbol(s): `??_7StringIdInterfaceBase@@6B@`

## StringManager

**class** · size 0x38 (pin) · bases `TSingleton<StringManager>` (source) · vftable `0x142d99cc8` · source `src/ms2/placeholder/stringmanager.h:15` · status partial

RTTI `StringManager` · TD `0x143a65ed0` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // stringmanager.h - PLACEHOLDER for StringManager (RTTI .?AVStringManager@@, 0x38 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`StringManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `ATL::CRBMap<StringXmlCategory, MS2Ptr<`<br>`StringXmlProcBase> >` | `m_tables` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StringManager` | - | `virtual ~StringManager()` |

### Vftable `0x142d99cc8` · subobject +0x0 · 1 slots

COL `0x14324d2d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408503b0` | `StringManager::~StringManager` | yes |

Vftable symbol(s): `??_7StringManager@@6B@`

## StringXmlProc

**class** · size unknown · bases `StringXmlProcBase` (source) · vftable unknown · source `src/ms2/placeholder/stringxmlproc.h:29` · status partial

RTTI `StringXmlProcBase` · flags: assumed-names, size-unknown

> // stringxmlproc.h - PLACEHOLDER for StringXmlProcBase / StringXmlProc<T> (RTTI .?AVStringXmlProcBase@@,

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringA` | `m_path18` | xml file (below the table dir) |
| +0x20 | `CStringA` | `m_keyAttribute20` | attribute holding the name |
| +0x28 | `CStringA` | `m_valueAttribute28` | attribute holding the text |
| +0x38 | `ValueMap*` | `m_cached38` | loaded on first use |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StringXmlProc` | `0x14084ff80` | `virtual ~StringXmlProc()` |

## StringXmlProcBase

**class** · size 0x18 (pin) · bases `CPtred` (source) · vftable `0x142d99ca8` · source `src/ms2/placeholder/stringxmlproc.h:21` · status partial

RTTI `StringXmlProcBase` · TD `0x143a65ea8` · 1 RTTI vftables, 1 slots · flags: assumed-names, no-fields, rtti-vftables

> // stringxmlproc.h - PLACEHOLDER for StringXmlProcBase / StringXmlProc<T> (RTTI .?AVStringXmlProcBase@@,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StringXmlProcBase` | `0x140850140` | `virtual`<br>`~StringXmlProcBase()` |

### Vftable `0x142d99ca8` · subobject +0x0 · 1 slots

COL `0x14324d250` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1408503f0` | `StringXmlProcBase::~StringXmlProcBase` | yes |

Vftable symbol(s): `??_7StringXmlProcBase@@6B@`

## TCreateCharInfo

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142ea60a8` · source `src/ms2/placeholder/tcreatecharinfo.h:25` · status partial

RTTI `TCreateCharInfo` · TD `0x143a81e30` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // tcreatecharinfo.h - PLACEHOLDER for TCreateCharInfo (RTTI .?AUTCreateCharInfo@@, bases CPtred; ctors 0x14107ac30 /

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | (3 = lobby preview) |
| +0x20 | `unsigned long long` | `m_n20` |  |
| +0x28 | `int` | `m_nGender` |  |
| +0x2c | `int` | `m_nJobCode` |  |
| +0x30 | `int` | `m_n30` |  |
| +0x34 | `int` | `m_n34` |  |
| +0x38 | `CStringW` | `m_str38` |  |
| +0x40 | `Unk_CharEquip` | `m_equip[2]` |  |
| +0x58 | `bool` | `m_b58` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TCreateCharInfo` | `0x14107ad50` | `virtual ~TCreateCharInfo(`<br>`)` |

### Vftable `0x142ea60a8` · subobject +0x0 · 1 slots

COL `0x143286928` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14107cba0` | `TCreateCharInfo::~TCreateCharInfo` | yes |

Vftable symbol(s): `??_7TCreateCharInfo@@6B@`

## TDamageFontAttr

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142e418b8` · source `src/ms2/placeholder/uidamagefont.h:13` · status full

RTTI `TDamageFontAttr` · TD `0x143a792c0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` |  |
| - | `__int64` | `m_20` |  |

### Vftable `0x142e418b8` · subobject +0x0 · 1 slots

COL `0x1432767a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e0ddb0` | `TDamageFontAttr::~TDamageFontAttr` | - |

Vftable symbol(s): `??_7TDamageFontAttr@@6B@`

*Other unit-local views:* `src/ms2/unnamed/unit_140e0da60_uidamagefont.cpp:19`

## TermTagContext

**class** · size 0x50 (scan) · bases `CPtred` (source) · vftable `0x142d9afa8` · source `src/ms2/placeholder/termtagcontext.h:13` · status partial

RTTI `TermTagContext` · TD `0x143a66330` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // termtagcontext.h - TermTagContext (?\termtagcontext.cpp, 0x1408665e0-0x140866b00; RTTI .?AVTermTagContext@@, 0x50 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_18` |  |
| +0x20 | `CStringW` | `m_20` | name |
| - | `CMsTime` | `m_28` |  |
| - | `CMsTime` | `m_38` |  |
| - | `bool` | `m_48` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TermTagContext` | `0x140866a90` | `virtual ~TermTagContext(`<br>`) = default` |

### Vftable `0x142d9afa8` · subobject +0x0 · 1 slots

COL `0x14324dc78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140866ac0` | `TermTagContext::~TermTagContext` | yes |

Vftable symbol(s): `??_7TermTagContext@@6B@`

## TermTagManagerCli

**class** · size 0x108 (pin) · bases `TSingleton<TermTagManagerCli>` (source) · vftable `0x142f1e498` · source `src/ms2/placeholder/termtagmanagercli.h:21` · status full

RTTI `TermTagManagerCli` · TD `0x143a8bbc8` · 1 RTTI vftables, 1 slots · flags: assumed-names, rtti-vftables

> // termtagmanagercli.h - PLACEHOLDER for TermTagManagerCli (RTTI .?AVTermTagManagerCli@@, 0x108 bytes). NOT an original header.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`TermTagManagerCli>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `std::unordered_map<unsigned long,`<br>`MS2Ptr<TermTagContext> >` | `m_runningById` |  |
| +0x48 | `std::unordered_map<unsigned long,`<br>`MS2Ptr<TermTagContext> >` | `m_finishedById` |  |
| +0x88 | `std::unordered_map<CStringW, MS2Ptr<`<br>`TermTagContext> >` | `m_runningByName` |  |
| +0xc8 | `std::unordered_map<CStringW, MS2Ptr<`<br>`TermTagContext> >` | `m_finishedByName` |  |

### Vftable `0x142f1e498` · subobject +0x0 · 1 slots

COL `0x14329c9f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141498c20` | `TermTagManagerCli::~TermTagManagerCli` | - |

Vftable symbol(s): `??_7TermTagManagerCli@@6B@`

## TFunctor

**class** · size 0x8 (comment) · vftable unknown · source `src/ms2/placeholder/tfunctor.h:42` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `Impl*` | `implementation` |  |

*Other unit-local views:* `src/ms2/client/ms2/flybycameramode.h:19`, `src/ms2/placeholder/tfunctor.h:79`, `src/ms2/placeholder/tfunctor2.h:28`, `src/ms2/placeholder/tfunctor_search.h:8`, `src/ms2/placeholder/tfunctor_small.h:26`

## TiXmlDocument

**class** · size 0x70 (pin) · bases `TiXmlNode`, `TiXmlBase` (RTTI) · vftable `0x142ce6780` · source `src/ms2/placeholder/tixmldocument.h:10` · status partial

RTTI `TiXmlDocument` · TD `0x143a53918` · 1 RTTI vftables, 17 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TiXmlNode` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `TiXmlBase` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_08` |  |
| - | `void*` | `m_10` |  |
| - | `void*` | `m_18` |  |
| - | `void*` | `m_20` |  |
| - | `void*` | `m_28` |  |
| - | `void*` | `m_30` |  |
| - | `void*` | `m_38` |  |
| - | `void*` | `m_40` |  |
| - | `void*` | `m_48` |  |
| - | `void*` | `m_50` |  |
| - | `void*` | `m_58` |  |
| - | `void*` | `m_60` |  |
| - | `void*` | `m_68` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TiXmlDocument` | - | `virtual ~TiXmlDocument()` |
| 1 | own | `Print` | `0x140871470` | `virtual void Print(FILE*`<br>`pFile, int nDepth) const` |
| 2 | own | `Parse` | `0x140879940` | `virtual const char* Parse(`<br>`const char* p, void* pData,`<br>`int nEncoding)` |
| 15 | own | `Clone` | `0x140871580` | `virtual TiXmlDocument*`<br>`Clone() const` |
| 16 | own | `Accept` | `0x1408714e0` | `virtual bool Accept(void*`<br>`pVisitor) const` |

### Vftable `0x142ce6780` · subobject +0x0 · 17 slots

COL `0x143224f70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140165230` | `TiXmlDocument::~TiXmlDocument` | yes |
| 1 | `0x140871470` | `TiXmlDocument::Print` | yes |
| 2 | `0x140879940` | `TiXmlDocument::Parse` | yes |
| 3 | `0x14016a580` | `TiXmlDocument::ToDocument` | - |
| 4 | `0x14016a590` | `TiXmlDocument::ToDocument` | - |
| 5 | `0x14016a5a0` | `TiXmlDocument::ToElement` | - |
| 6 | `0x14016a5b0` | `TiXmlDocument::ToElement` | - |
| 7 | `0x14016a540` | `TiXmlDocument::ToComment` | - |
| 8 | `0x14016a550` | `TiXmlDocument::ToComment` | - |
| 9 | `0x14016a880` | `TiXmlDocument::ToUnknown` | - |
| 10 | `0x14016a890` | `TiXmlDocument::ToUnknown` | - |
| 11 | `0x14016a860` | `TiXmlDocument::ToText` | - |
| 12 | `0x14016a870` | `TiXmlDocument::ToText` | - |
| 13 | `0x14016a560` | `TiXmlDocument::ToDeclaration` | - |
| 14 | `0x14016a570` | `TiXmlDocument::ToDeclaration` | - |
| 15 | `0x140871580` | `TiXmlDocument::Clone` | yes |
| 16 | `0x1408714e0` | `TiXmlDocument::Accept` | yes |

Vftable symbol(s): `??_7TiXmlDocument@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/tinyxml.h:1371`

---
[Class Atlas](Class-Atlas) · [Class Atlas - placeholder](Class-Atlas---placeholder)

