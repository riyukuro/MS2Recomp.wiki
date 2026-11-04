# Client gameplay (src/ms2/client/ms2) (P - S)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 110 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## PCBase

**class** · size 0xd40 (pin) · bases `GameObject` (source) · vftable `0x142f4c6f0` (base subobject) · source `src/ms2/client/ms2/pcbase.h:139` · status full

RTTI `PCBase` · TD `0x143a690f8` · 2 RTTI vftables, 130 slots · 124 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameObject` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 4 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x140 | `MS2Ptr<CStateManager>` | `m_spStateMgr` | (init 0x14167dfe0;<br>CubeSpawnObject assigns<br>via AssignRaw) |
| +0x150 | `Unk_PCBaseBody*` | `m_unk_150` | = 0; created by vfunc_10 |
| +0x158 | `int` | `m_unk_158` |  |
| +0x15c | `int` | `m_unk_15c` |  |
| +0x160 | `int` | `m_unk_160` |  |
| +0x164 | `float` | `m_f164` | (not initialised by<br>PCBase; derived ctors<br>load config floats) |
| +0x168 | `float` | `m_f168` |  |
| +0x16c | `float` | `m_f16c` |  |
| +0x170 | `float` | `m_f170` |  |
| +0x174 | `float` | `m_f174` |  |
| +0x178 | `float` | `m_f178` |  |
| +0x17c | `float` | `m_f17c` |  |
| +0x180 | `Unk_Vec4` | `m_unk_180` | (ctor 0x140266620; m_x =<br>1800.0, m_z move speed:<br>vfunc_10 -><br>FUN_141671960) |
| +0x190 | `Unk_Vec4` | `m_unk_190` | (ctor 0x140266620; m_x =<br>turn speed in degrees<br>per second, 1800.0) |
| +0x1a0 | `Unk_Vec7` | `m_unk_1a0` | (ctor 0x1402666f0; m_a =<br>50.0) |
| +0x1bc | `int` | `m_unk_1bc` |  |
| +0x508 | `__int64` | `m_unk_508[0x23]` | zero-filled record |
| +0x620 | `efd::Point2` | `m_unk_620` | (init 0x140a0a600(p,<br>25.0, 105.0)) model size |
| +0x628 | `MS2Ptr<CBoxCollision>` | `m_sp628` | collision box<br>(FUN_141670fd0) |
| +0x638 | `MS2Ptr<`<br>`Unk_PCBaseEmoPlayer>` | `m_sp638` | (init 0x14167e030) |
| +0x648 | `CColorBoostManager` | `m_colorBoost` | (0x48) |
| +0x690 | `CPushControl` | `m_pushControl` | (0x48) |
| +0x6d8 | `Unk_PCBaseBuffTracker` | `m_unk_6d8` |  |
| +0x748 | `Unk_PCBaseBuffList` | `m_unk_748` | buffs |
| +0x8e8 | `CAtlList<MS2Ptr<`<br>`Unk_PCBaseComp_b18> >` | `m_unk_8e8` | (init<br>0x14167de50(p,10)); head<br>probed by vfunc_103 |
| +0x918 | `CStringW` | `m_strW918` |  |
| +0x920 | `NiPoint3` | `m_pos920` | = ZERO |
| +0x92c | `float` | `m_f92c` | = 1.0 |
| +0x930 | `float` | `m_f930` | = 1.0 |
| +0x934 | `float` | `m_f934` | = 0 |
| +0x938 | `float` | `m_f938` | = 1.0 |
| +0x940 | `CString` | `m_str940` | = "" |
| +0x948 | `CString` | `m_str948` | = "" |
| +0x950 | `CString` | `m_str950` |  |
| +0x958 | `CString` | `m_str958` | = "" |
| +0x960 | `CString` | `m_str960` | = "" |
| +0x968 | `int` | `m_unk_968` |  |
| +0x970 | `Timer` | `m_timer970` |  |
| +0x9a8 | `int` | `m_unk_9a8` |  |
| +0x9ac | `efd::Point3` | `m_pos9ac` | = ZERO (shadow ground<br>point) |
| +0x9b8 | `NiPoint3` | `m_pos9b8` | (init 0x1402bd040) |
| +0x9c4 | `unsigned short` | `m_unk_9c4` | ground material kind |
| +0x9c8 | `float` | `m_f9c8` | (FLT_MAX / 0; shadow<br>argument) |
| +0x9cc | `float` | `m_f9cc` | = 0 |
| +0x9d0 | `bool` | `m_b9d0` | = 1 |
| +0x9d1 | `bool` | `m_b9d1` | = 1 |
| +0x9d8 | `CString` | `m_str9d8` | = "default" |
| +0x9e0 | `CString` | `m_str9e0` |  |
| +0x9e8 | `Timer` | `m_timer9e8` |  |
| +0xa20 | `float` | `m_afA20[4]` | "FA_Skin" floats extra<br>data (FUN_141679fa0; not<br>initialised by the ctor) |
| +0xa30 | `CAtlArray<unsigned`<br>`int>` | `m_arrA30` | effect handles<br>(vfunc_73) |
| +0xa50 | `int` | `m_unk_a50` | = 1 |
| +0xa58 | `MS2Ptr<`<br>`Unk_PCBaseComp_a58>` | `m_spA58` |  |
| +0xa68 | `MS2Ptr<`<br>`Unk_PCBaseComp_a68>` | `m_spA68` | (init 0x14167e0b0) |
| +0xa78 | `MS2Ptr<`<br>`Unk_PCBaseComp_a78>` | `m_spA78` |  |
| +0xa88 | `MS2Ptr<`<br>`Unk_PCBaseComp_a88>` | `m_spA88` |  |
| +0xa98 | `MS2Ptr<`<br>`Unk_PCBaseComp_a98>` | `m_spA98` |  |
| +0xaa8 | `MS2Ptr<`<br>`Unk_PCBaseComp_aa8>` | `m_spAA8` |  |
| +0xab8 | `MS2Ptr<`<br>`Unk_PCBaseComp_ab8>` | `m_spAB8` |  |
| +0xac8 | `MS2Ptr<`<br>`Unk_PCBaseComp_ac8>` | `m_spAC8` | (init 0x14167e090) |
| +0xad8 | `UISwfEntity*` | `m_unk_ad8` | = 0 (the dtor<br>unregisters it from the<br>UISwfEntityManager) |
| +0xae0 | `egf::EntityID` | `m_unk_ae0` | (init 0x1408995b0, then<br>0x140899bd0(p,<br>0x143ae3278)); EntityID<br>per Ridee |
| +0xae8 | `NiPoint3` | `m_posAE8` | (= ZERO) |
| +0xaf4 | `int` | `m_unk_af4` | = 0x7fffffff |
| +0xaf8 | `int` | `m_unk_af8` |  |
| +0xb00 | `MS2Ptr<RideOnAction>` | `m_spB00` | (init 0x1407810b0(p,0))<br>the pending ride-on<br>action |
| +0xb10 | `efd::SmartPointer<`<br>`Ridee>` | `m_spB10` | the mount (ctor<br>0x140963df0(p,0), dtor<br>0x1409648b0) |
| +0xb18 | `MS2Ptr<`<br>`Unk_PCBaseComp_b18>` | `m_spB18` |  |
| +0xb28 | `CAtlMap<unsigned int,`<br>`int>` | `m_mapB28` | (17 bins, .75/.25/2.25,<br>block 10; init<br>0x140163400) |
| +0xb70 | `int` | `m_unk_b70` |  |
| +0xb78 | `__int64` | `m_nUidB78` | (FUN_141676a50: the<br>+0xca8 key) |
| +0xb80 | `int` | `m_unk_b80` |  |
| +0xb88 | `ATL::CRBMap<CString,`<br>`efd::SmartPointer<`<br>`NiAVObject> >` | `m_unk_b88` | (init<br>0x14167deb0(p,10)); node<br>map per Ridee |
| +0xbb8 | `ATL::CRBMap<CString,`<br>`efd::SmartPointer<`<br>`NiAVObject> >` | `m_unk_bb8` | (init<br>0x14167deb0(p,10));<br>second node map |
| +0xbe8 | `efd::SmartPointer<`<br>`NiAVObject>` | `m_spBE8` | (init 0x14097eba0(p,0)) |
| +0xbf0 | `float` | `m_fBF0` | (FUN_1410a7600 /<br>FUN_1410a77e0) |
| +0xbf4 | `NiPoint3` | `m_posBF4` | = ZERO |
| +0xc00 | `int` | `m_unk_c00` |  |
| +0xc04 | `int` | `m_unk_c04` | = 1 |
| +0xc08 | `Unk_PCBaseFlags` | `m_unk_c08` | hide reasons |
| +0xc0c | `int` | `m_unk_c0c` |  |
| +0xc10 | `efd::Point3` | `m_posC10` | = ZERO (fall start<br>height) |
| +0xc1c | `efd::Point3` | `m_posC1C` | the move requested this<br>frame (vfunc_68) |
| +0xc28 | `efd::Point3` | `m_posC28` | the body position before<br>this frame's move |
| +0xc38 | `efd::SmartPointer<`<br>`NiAVObject>` | `m_spC38` | (init 0x14097eba0(p,0)) |
| +0xc40 | `efd::SmartPointer<`<br>`NiAVObject>` | `m_spC40` | (init 0x14097eba0(p,0))<br>attached under "Eff_UI" |
| +0xc48 | `int` | `m_unk_c48` | = 5 |
| +0xc50 | `MS2Ptr<StateData>` | `m_unk_c50` | state request queued<br>before the model loads<br>(init 0x14167e100(p,0)) |
| +0xc60 | `int` | `m_unk_c60` |  |
| +0xc64 | `int` | `m_unk_c64` |  |
| +0xc68 | `int` | `m_unk_c68` |  |
| +0xc70 | `Timer` | `m_timerC70` | (armed 1000 ms) |
| +0xca8 | `CAtlMap<__int64, int>` | `m_mapCA8` | item uid -> n (init<br>0x140c69c80) |
| +0xcf0 | `std::map<int, std::`<br>`map<CString, std::`<br>`vector<unsigned int>`<br>`> >` | `m_mapCF0` | (init 0x14167e4b0) key<br>-> prefixed sequence<br>name -> animation ids |
| +0xd00 | `MS2Ptr<`<br>`Unk_PCBaseActions>` | `m_spD00` | (init 0x14094d440 =<br>MS2Ptr()); vfunc_123<br>looks up here<br>(0x14094e040 = ->) |
| +0xd10 | `MS2Ptr<`<br>`Unk_PCBaseFxSource>` | `m_spD10` | (init 0x1411bf870) |
| +0xd20 | `int` | `m_unk_d20` |  |
| +0xd28 | `std::vector<`<br>`unsigned>` | `m_vecD28` | (init 0x140182ed0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PCBase` | `0x14166af20` | `virtual ~PCBase()` |
| 1 | own | `AnimActivated` | `0x14166bec0` | `virtual void AnimActivated(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::SequenceID`<br>`eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 2 | own | `TextKeyEvent` | `0x14166bf40` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::SequenceID`<br>`eSequenceID, const`<br>`NiFixedString& kTextKey,`<br>`const NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequenc` |
| 3 | own | `EndOfSequence` | `0x14166c550` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::SequenceID`<br>`eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 9 | own | `vfunc_9` | `0x14166b470` | `virtual void vfunc_9(void*`<br>`p)` |
| 10 | own | `vfunc_10` | `0x14166b550` | `virtual int vfunc_10()` |
| 12 | own | `vfunc_12` | `0x14166b810` | `virtual void vfunc_12()` |
| 14 | own | `vfunc_14` | `0x14166b880` | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | `0x14166b990` | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | `0x14166b9e0` | `virtual void vfunc_16()` |
| 18 | own | `vfunc_18` | `0x14166bbe0` | `virtual NiPoint3 vfunc_18()` |
| 19 | own | `vfunc_19` | `0x14166bb10` | `virtual void vfunc_19(efd::`<br>`Point3 kPos)` |
| 20 | own | `vfunc_20` | `0x14166bc50` | `virtual NiPoint3 vfunc_20()` |
| 21 | own | `vfunc_21` | `0x14166bb60` | `virtual void vfunc_21(efd::`<br>`Point3 kDir)` |
| 23 | own | `vfunc_23` | `0x14166c5b0` | `virtual void vfunc_23(int n)` |
| 26 | own | `vfunc_26` | `0x14166bd70` | `virtual Unk_GoAttachment*`<br>`vfunc_26()` |
| 32 | own | `vfunc_32` | `0x14166bdd0` | `virtual void vfunc_32(bool`<br>`b)` |
| 37 | own | `vfunc_37` | `0x14166bcc0` | `virtual NiPoint3 vfunc_37()` |
| 52 | own | `vfunc_52` | `0x14166c640` | `virtual void vfunc_52(double`<br>`fTime)` |
| 53 | own | `vfunc_53` | `0x141679450` | `virtual void vfunc_53(float`<br>`f)` |
| 57 | own | `vfunc_57` | `0x14166c7d0` | `virtual int vfunc_57()` |
| 58 | own | `vfunc_58` | `0x14166c7e0` | `virtual int vfunc_58()` |
| 59 | own | `vfunc_59` | `0x14166c800` | `virtual void vfunc_59(int`<br>`nState, StateData* pData, int`<br>`nSub, int bForce)` |
| 60 | own | `vfunc_60` | `0x14166c9b0` | `virtual CString vfunc_60()` |
| 61 | own | `vfunc_61` | `0x14166ca00` | `virtual int vfunc_61()` |
| 62 | own | `vfunc_62` | `0x14166ca10` | `virtual bool vfunc_62()` |
| 63 | own | `vfunc_63` | `0x14166ce00` | `virtual int vfunc_63()` |
| 64 | own | `vfunc_64` | `0x14166cec0` | `virtual int vfunc_64()` |
| 65 | own | `vfunc_65` | `0x14166ced0` | `virtual int vfunc_65()` |
| 66 | own | `vfunc_66` | `0x14166cef0` | `virtual void vfunc_66(int n)` |
| 67 | own | `vfunc_67` | `0x14166cf40` | `virtual void vfunc_67(efd::`<br>`Point3* pDir, efd::Point3*`<br>`pSide)` |
| 68 | own | `vfunc_68` | `0x14166e100` | `virtual bool vfunc_68(void*`<br>`a, double t, int b, unsigned`<br>`c, int d)` |
| 69 | own | `vfunc_69` | `0x14166f9f0` | `virtual int vfunc_69()` |
| 70 | own | `vfunc_70` | `0x14166fa00` | `virtual Unk_PCBaseFxLib*`<br>`vfunc_70()` |
| 71 | own | `vfunc_71` | `0x14166fa30` | `virtual void vfunc_71(`<br>`MS2Ptr<Unk_PCBaseFxSet>`<br>`spSet)` |
| 72 | own | `vfunc_72` | `0x14166fa60` | `virtual void vfunc_72()` |
| 73 | own | `vfunc_73` | `0x14166fa70` | `virtual void vfunc_73(`<br>`MS2Ptr<Unk_PCBaseFxSet>`<br>`spSet, int bFx)` |
| 74 | own | `vfunc_74` | `0x14166fbf0` | `virtual void vfunc_74(`<br>`__int64 nCur, __int64 nMax)` |
| 75 | own | `vfunc_75` | `0x14166fc70` | `virtual void vfunc_75(`<br>`__int64 nCur, __int64 nMax)` |
| 76 | own | `vfunc_76` | `0x14166fcf0` | `virtual void vfunc_76(`<br>`CStringW str)` |
| 77 | own | `vfunc_77` | `0x14166fd50` | `virtual CStringW vfunc_77()` |
| 78 | own | `vfunc_78` | `0x14166fda0` | `virtual unsigned short`<br>`vfunc_78()` |
| 79 | own | `vfunc_79` | `0x14166fdb0` | `virtual unsigned short`<br>`vfunc_79()` |
| 80 | own | `vfunc_80` | `0x14166fde0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a58> vfunc_80(`<br>`)` |
| 81 | own | `vfunc_81` | `0x14166fe20` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a68> vfunc_81(`<br>`)` |
| 82 | own | `vfunc_82` | `0x14166fe60` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a78> vfunc_82(`<br>`)` |
| 83 | own | `vfunc_83` | `0x14166fea0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a88> vfunc_83(`<br>`)` |
| 84 | own | `vfunc_84` | `0x14166fee0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a98> vfunc_84(`<br>`)` |
| 85 | own | `vfunc_85` | `0x14166ff20` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_aa8> vfunc_85(`<br>`)` |
| 86 | own | `vfunc_86` | `0x14166ff60` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_ab8> vfunc_86(`<br>`)` |
| 87 | own | `vfunc_87` | `0x14166ffa0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_ac8> vfunc_87(`<br>`)` |
| 88 | own | `vfunc_88` | `0x14166ffe0` | `virtual UISwfEntity*`<br>`vfunc_88()` |
| 89 | own | `vfunc_89` | `0x141670450` | `virtual float vfunc_89()` |
| 90 | own | `vfunc_90` | `0x141670a90` | `virtual void vfunc_90(void*`<br>`p)` |
| 91 | own | `vfunc_91` | `0x141670cd0` | `virtual void vfunc_91(void*`<br>`p)` |
| 92 | own | `vfunc_92` | `0x141670d10` | `virtual void vfunc_92(void*`<br>`p)` |
| 93 | own | `vfunc_93` | `0x141671130` | `virtual void vfunc_93(bool`<br>`b)` |
| 94 | own | `vfunc_94` | `0x141671380` | `virtual void vfunc_94(int n)` |
| 95 | own | `vfunc_95` | `0x141671620` | `virtual float vfunc_95()` |
| 96 | own | `vfunc_96` | `0x141671680` | `virtual float vfunc_96()` |
| 97 | own | `vfunc_97` | `0x141671720` | `virtual float vfunc_97()` |
| 98 | own | `vfunc_98` | `0x1416718d0` | `virtual float vfunc_98(float`<br>`f)` |
| 99 | own | `vfunc_99` | `0x141671b70` | `virtual int vfunc_99(int n)` |
| 100 | own | `vfunc_100` | `0x141672910` | `virtual void vfunc_100(`<br>`MS2Ptr<CSkillRecord> skill,`<br>`int n)` |
| 101 | own | `vfunc_101` | `0x141672de0` | `virtual void vfunc_101(`<br>`MS2Ptr<CSkillRecord> skill,`<br>`int n, void* q)` |
| 102 | own | `vfunc_102` | `0x141673890` | `virtual bool vfunc_102(`<br>`MS2Ptr<CSkillRecord> skill)` |
| 103 | own | `vfunc_103` | `0x1416738c0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_b18>`<br>`vfunc_103()` |
| 104 | own | `vfunc_104` | `0x1416739c0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_b18>`<br>`vfunc_104(bool a, bool b,`<br>`bool c)` |
| 105 | own | `vfunc_105` | `0x141673a10` | `virtual void vfunc_105(efd:`<br>`:Point3 kPos, void* b, void*`<br>`c, int d)` |
| 106 | own | `vfunc_106` | `0x141674750` | `virtual void vfunc_106(const`<br>`efd::Point3& kMove, double`<br>`dTime, int nFlags)` |
| 107 | own | `vfunc_107` | `0x141674020` | `virtual void vfunc_107(`<br>`MS2Ptr<CDamageRecord>`<br>`spRecord, float fScale)` |
| 108 | own | `vfunc_108` | `0x141674bf0` | `virtual int vfunc_108()` |
| 109 | own | `vfunc_109` | `0x141674c00` | `virtual void vfunc_109(int`<br>`n)` |
| 110 | own | `vfunc_110` | `0x141674c50` | `virtual void vfunc_110()` |
| 111 | own | `vfunc_111` | `0x141674c60` | `virtual void vfunc_111(void*`<br>`p, int a, int b, efd::Point3`<br>`kPos)` |
| 112 | own | `vfunc_112` | `0x141674d80` | `virtual void vfunc_112(void*`<br>`p, int n)` |
| 113 | own | `vfunc_113` | `0x141674ec0` | `virtual void vfunc_113(void*`<br>`p)` |
| 115 | own | `vfunc_115` | `0x141675270` | `virtual float vfunc_115(`<br>`float a, float b, float c,`<br>`float d, int nFlag, int* pOut)` |
| 116 | own | `vfunc_116` | `0x140a4efd0` | `virtual int vfunc_116() = 0` |
| 117 | own | `vfunc_117` | `0x1416752a0` | `virtual int vfunc_117()` |
| 118 | own | `vfunc_118` | `0x1416752f0` | `virtual int vfunc_118(const`<br>`NiPoint3& kPos, float* pDist,`<br>`CString* pName)` |
| 119 | own | `vfunc_119` | `0x141675450` | `virtual void vfunc_119()` |
| 120 | own | `vfunc_120` | `0x141676b90` | `virtual void vfunc_120(`<br>`MS2Ptr<RideOnAction>`<br>`spAction)` |
| 121 | own | `vfunc_121` | `0x1416773f0` | `virtual void vfunc_121(`<br>`MS2Ptr<RideOffAction>`<br>`spAction)` |
| 122 | own | `vfunc_122` | `0x1416781c0` | `virtual int vfunc_122(void*`<br>`p)` |
| 123 | own | `vfunc_123` | `0x1416790b0` | `virtual const char* vfunc_123(`<br>`int n)` |

### Vftable `0x142f4c6f0` · subobject +0x0 · 124 slots

COL `0x1432ae1e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x141680770` | `PCBase::TypeCast` | - |
| 5 | `0x141680720` | `PCBase::TypeCast` | - |
| 6 | `0x14167f940` | `PCBase::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14167f670` | `PCBase::~PCBase` | yes |
| 9 | `0x14166b470` | `PCBase::vfunc_9` | yes |
| 10 | `0x14166b550` | `PCBase::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x14166b810` | `PCBase::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14166b880` | `PCBase::vfunc_14` | yes |
| 15 | `0x14166b990` | `PCBase::vfunc_15` | yes |
| 16 | `0x14166b9e0` | `PCBase::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14166c5b0` | `PCBase::vfunc_23` | yes |
| 24 | `0x1409f3020` | `GameObject::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14166bd70` | `PCBase::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14166c640` | `PCBase::vfunc_52` | yes |
| 53 | `0x141679450` | `PCBase::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x14166c7d0` | `PCBase::vfunc_57` | yes |
| 58 | `0x14166c7e0` | `PCBase::vfunc_58` | yes |
| 59 | `0x14166c800` | `PCBase::vfunc_59` | yes |
| 60 | `0x14166c9b0` | `PCBase::vfunc_60` | yes |
| 61 | `0x14166ca00` | `PCBase::vfunc_61` | yes |
| 62 | `0x14166ca10` | `PCBase::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x14166cec0` | `PCBase::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x14166cef0` | `PCBase::vfunc_66` | yes |
| 67 | `0x14166cf40` | `PCBase::vfunc_67` | yes |
| 68 | `0x14166e100` | `PCBase::vfunc_68` | yes |
| 69 | `0x14166f9f0` | `PCBase::vfunc_69` | yes |
| 70 | `0x14166fa00` | `PCBase::vfunc_70` | yes |
| 71 | `0x14166fa30` | `PCBase::vfunc_71` | yes |
| 72 | `0x14166fa60` | `PCBase::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x14166fbf0` | `PCBase::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x14166fd50` | `PCBase::vfunc_77` | yes |
| 78 | `0x14166fda0` | `PCBase::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x14166fde0` | `PCBase::vfunc_80` | yes |
| 81 | `0x14166fe20` | `PCBase::vfunc_81` | yes |
| 82 | `0x14166fe60` | `PCBase::vfunc_82` | yes |
| 83 | `0x14166fea0` | `PCBase::vfunc_83` | yes |
| 84 | `0x14166fee0` | `PCBase::vfunc_84` | yes |
| 85 | `0x14166ff20` | `PCBase::vfunc_85` | yes |
| 86 | `0x14166ff60` | `PCBase::vfunc_86` | yes |
| 87 | `0x14166ffa0` | `PCBase::vfunc_87` | yes |
| 88 | `0x14166ffe0` | `PCBase::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141670a90` | `PCBase::vfunc_90` | yes |
| 91 | `0x141670cd0` | `PCBase::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x141671620` | `PCBase::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141671b70` | `PCBase::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141673890` | `PCBase::vfunc_102` | yes |
| 103 | `0x1416738c0` | `PCBase::vfunc_103` | yes |
| 104 | `0x1416739c0` | `PCBase::vfunc_104` | yes |
| 105 | `0x141673a10` | `PCBase::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x141674020` | `PCBase::vfunc_107` | yes |
| 108 | `0x141674bf0` | `PCBase::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141674c50` | `PCBase::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x141674ec0` | `PCBase::vfunc_113` | yes |
| 114 | `0x140a4ffb0` | `PCBase::vfunc_114` | - |
| 115 | `0x141675270` | `PCBase::vfunc_115` | yes |
| 116 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x1416752f0` | `PCBase::vfunc_118` | yes |
| 119 | `0x141675450` | `PCBase::vfunc_119` | yes |
| 120 | `0x141676b90` | `PCBase::vfunc_120` | yes |
| 121 | `0x1416773f0` | `PCBase::vfunc_121` | yes |
| 122 | `0x1416781c0` | `PCBase::vfunc_122` | yes |
| 123 | `0x1416790b0` | `PCBase::vfunc_123` | yes |

### Vftable `0x142f4cad8` · subobject +0x8 · 6 slots

COL `0x1432ae210` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14167f518` | `PCBase::~PCBase` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7PCBase@@6BIBase@efd@@@`, `??_7PCBase@@6BCallbackObject@NiActorManager@@@`

## PCBaseRef

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/mouseinteract.cpp:96` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `PCBase*` | `m_p` |  |

## PCHitPoint

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/pc.cpp:873` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `float x, y,` | `z` |  |

## PendingEffect

**class** · size 0x130 (pin) · bases `CPtred` (source) · vftable `0x142dce5d8` · source `src/ms2/client/ms2/pendingeffect.h:41` · status partial

RTTI `name` · TD `0x143a6b9e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // pendingeffect.h - PendingEffect (RTTI name): an effect request that is waiting for its resources. It owns the effect

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` |  |
| +0x20 | `MS2Ptr<Unk_PeEffectSet>` | `m_spSet` |  |
| +0x30 | `NoticeMessage` | `m_target` |  |
| +0xa0 | `Unk_IntervalTimer` | `m_tick` | (C3: the real 50 ms timer) |
| +0xa8 | `NiTransform` | `m_xformA` |  |
| +0xdc | `NiTransform` | `m_xformB` |  |
| +0x110 | `Unk_PePointArray` | `m_points` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PendingEffect` | `0x140a8f290` | `virtual ~PendingEffect()` |

### Vftable `0x142dce5d8` · subobject +0x0 · 1 slots

COL `0x14325b7e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a90260` | `PendingEffect::~PendingEffect` | yes |

Vftable symbol(s): `??_7PendingEffect@@6B@`

## PetCardSlot

**class** · size 0x98 (pin) · bases `MS2DragSlot` (source) · vftable `0x142de2240` (base subobject) · source `src/ms2/client/ms2/petcardslot.h:17` · status full

RTTI `PetCardSlot` · TD `0x143a6e478` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `unsigned __int64` | `m_nItemUid` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140b770b0` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~PetCardSlot` | `0x140b77070` | `virtual ~PetCardSlot()` |
| 8 | own | `vfunc_8` | `0x140b771f0` | `virtual int vfunc_8(void* p)` |
| 25 | own | `vfunc_25` | `0x140b77330` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142de2240` · subobject +0x0 · 26 slots

COL `0x143262088` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b781f0` | `PetCardSlot::~PetCardSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140b78370` | `PetCardSlot::GetClassDesc` | - |
| 3 | `0x140b78530` | `PetCardSlot::TypeCast` | - |
| 4 | `0x140b78580` | `PetCardSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140b771f0` | `PetCardSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x1422cc530` | `DragSlot::vfunc_14` | - |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x1422cc5f0` | `DragSlot::vfunc_18` | - |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140b77330` | `PetCardSlot::vfunc_25` | yes |

### Vftable `0x142de2318` · subobject +0x78 · 1 slots

COL `0x143262130` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b770b0` | `PetCardSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7PetCardSlot@@6BBindData@NotifyContext@@@`, `??_7PetCardSlot@@6BITooltip@@@`

## PetCardSlotBag

**class** · size 0xa8 (pin) · bases `DragSlotBag` (source) · vftable `0x142de2338` · source `src/ms2/client/ms2/petcardslot.h:41` · status full

RTTI `PetCardSlotBag` · TD `0x143a6e4a0` · 1 RTTI vftables, 17 slots · 16 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `ATL::CAtlArray<unsigned __int64>` | `m_uids` | item uids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PetCardSlotBag` | `0x140b775d0` | `virtual ~PetCardSlotBag(`<br>`)` |
| 15 | own | `vfunc_15` | `0x140b77610` | `virtual CString vfunc_15(`<br>`int nIndex)` |
| 16 | own | `vfunc_16` | `0x140b776d0` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)` |

### Vftable `0x142de2338` · subobject +0x0 · 17 slots

COL `0x143262158` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b78250` | `PetCardSlotBag::~PetCardSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140b78380` | `PetCardSlotBag::GetClassDesc` | - |
| 3 | `0x140b785d0` | `PetCardSlotBag::TypeCast` | - |
| 4 | `0x140b78620` | `PetCardSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x140b77610` | `PetCardSlotBag::vfunc_15` | yes |
| 16 | `0x140b776d0` | `PetCardSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7PetCardSlotBag@@6B@`

## PetComposeBase

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142e185e8` · source `src/ms2/client/ms2/tabcontentspetcompose.h:20` · status partial

RTTI `PetComposeBase` · TD `0x143a73be8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PetComposeBase` | `0x140cb6db0` | `virtual ~PetComposeBase(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140cb1d90` | `virtual void vfunc_1()` |

### Vftable `0x142e185e8` · subobject +0x0 · 6 slots

COL `0x14326b7b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb6ff0` | `PetComposeBase::~PetComposeBase` | yes |
| 1 | `0x140cb1d90` | `PetComposeBase::vfunc_1` | yes |
| 2 | `0x140cb7d80` | `PetComposeBase::vfunc_2` | - |
| 3 | `0x140cb71c0` | `PetComposeBase::vfunc_3` | - |
| 4 | `0x140cb71b0` | `PetComposeBase::vfunc_4` | - |
| 5 | `0x140cb80e0` | `PetComposeBase::vfunc_5` | - |

Vftable symbol(s): `??_7PetComposeBase@@6B@`

## PetComposePetCard

**class** · size 0x38 (pin) · bases `PetComposeBase` (source) · vftable `0x142e18620` · source `src/ms2/client/ms2/tabcontentspetcompose.h:36` · status partial

RTTI `PetComposePetCard` · TD `0x143a73c10` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetComposeBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | item bag registry name |
| +0x30 | `TabContentsPetCompose*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140cb1e30` | `virtual void vfunc_2()` |
| 4 | own | `vfunc_4` | `0x140cb1e60` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140cb2060` | `virtual void vfunc_5(int nTab)` |

### Vftable `0x142e18620` · subobject +0x0 · 6 slots

COL `0x14326b830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb7030` | `PetComposePetCard::~PetComposePetCard` | - |
| 1 | `0x140cb1d90` | `PetComposeBase::vfunc_1` | yes |
| 2 | `0x140cb1e30` | `PetComposePetCard::vfunc_2` | yes |
| 3 | `0x140cb71c0` | `PetComposeBase::vfunc_3` | - |
| 4 | `0x140cb1e60` | `PetComposePetCard::vfunc_4` | yes |
| 5 | `0x140cb2060` | `PetComposePetCard::vfunc_5` | yes |

Vftable symbol(s): `??_7PetComposePetCard@@6B@`

## PetComposePetEnchant

**class** · size 0x40 (pin) · bases `PetComposeBase` (source) · vftable `0x142e18690` · source `src/ms2/client/ms2/tabcontentspetcompose.h:64` · status partial

RTTI `PetComposePetEnchant` · TD `0x143a73c68` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetComposeBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | "PetComposePetEnchantBag"<br>(the selected ingredients) |
| +0x30 | `CString` | `m_strTarget` | "...Target" (the pet card) |
| +0x38 | `TabContentsPetCompose*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140cb2430` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140cb2470` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140cb2b20` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140cb2ee0` | `virtual void vfunc_5(int nTab)` |

### Vftable `0x142e18690` · subobject +0x0 · 6 slots

COL `0x14326b940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb7070` | `PetComposePetEnchant::~PetComposePetEnchant` | - |
| 1 | `0x140cb1d90` | `PetComposeBase::vfunc_1` | yes |
| 2 | `0x140cb2430` | `PetComposePetEnchant::vfunc_2` | yes |
| 3 | `0x140cb2470` | `PetComposePetEnchant::vfunc_3` | yes |
| 4 | `0x140cb2b20` | `PetComposePetEnchant::vfunc_4` | yes |
| 5 | `0x140cb2ee0` | `PetComposePetEnchant::vfunc_5` | yes |

Vftable symbol(s): `??_7PetComposePetEnchant@@6B@`

## PetComposePetIngredient

**class** · size 0x38 (pin) · bases `PetComposeBase` (source) · vftable `0x142e18658` · source `src/ms2/client/ms2/tabcontentspetcompose.h:50` · status partial

RTTI `PetComposePetIngredient` · TD `0x143a73c38` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetComposeBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` |  |
| +0x30 | `TabContentsPetCompose*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140cb2120` | `virtual void vfunc_2()` |
| 4 | own | `vfunc_4` | `0x140cb2150` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140cb2350` | `virtual void vfunc_5(int nTab)` |

### Vftable `0x142e18658` · subobject +0x0 · 6 slots

COL `0x14326b8b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb70b0` | `PetComposePetIngredient::`<br>`~PetComposePetIngredient` | - |
| 1 | `0x140cb1d90` | `PetComposeBase::vfunc_1` | yes |
| 2 | `0x140cb2120` | `PetComposePetIngredient::vfunc_2` | yes |
| 3 | `0x140cb71c0` | `PetComposeBase::vfunc_3` | - |
| 4 | `0x140cb2150` | `PetComposePetIngredient::vfunc_4` | yes |
| 5 | `0x140cb2350` | `PetComposePetIngredient::vfunc_5` | yes |

Vftable symbol(s): `??_7PetComposePetIngredient@@6B@`

## PetConsumeSlot

**class** · size 0xa0 (pin) · bases `MS2DragSlot` (source) · vftable `0x142de23d8` (base subobject) · source `src/ms2/client/ms2/petcardslot.h:62` · status full

RTTI `PetConsumeSlot` · TD `0x143a6e4c8` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `int` | `m_nCount` |  |
| - | `int` | `m_pad_94` |  |
| +0x98 | `unsigned __int64` | `m_nItemUid` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140b778b0` | `virtual int vfunc_0(void*`<br>`p)` |
| 1 | own | `~PetConsumeSlot` | `0x140b77870` | `virtual ~PetConsumeSlot(`<br>`)` |
| 8 | own | `vfunc_8` | `0x140b779f0` | `virtual int vfunc_8(void*`<br>`p)` |
| 25 | own | `vfunc_25` | `0x140b77b70` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142de23d8` · subobject +0x0 · 26 slots

COL `0x1432621f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b782b0` | `PetConsumeSlot::~PetConsumeSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140b78390` | `PetConsumeSlot::GetClassDesc` | - |
| 3 | `0x140b78670` | `PetConsumeSlot::TypeCast` | - |
| 4 | `0x140b786c0` | `PetConsumeSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140b779f0` | `PetConsumeSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x1422cc530` | `DragSlot::vfunc_14` | - |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x1422cc5f0` | `DragSlot::vfunc_18` | - |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140b77b70` | `PetConsumeSlot::vfunc_25` | yes |

### Vftable `0x142de24b0` · subobject +0x78 · 1 slots

COL `0x143262298` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b778b0` | `PetConsumeSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7PetConsumeSlot@@6BBindData@NotifyContext@@@`, `??_7PetConsumeSlot@@6BITooltip@@@`

## PetConsumeSlotBag

**class** · size 0xa8 (pin) · bases `DragSlotBag` (source) · vftable `0x142de24c0` · source `src/ms2/client/ms2/petcardslot.h:91` · status full

RTTI `PetConsumeSlotBag` · TD `0x143a6e4f0` · 1 RTTI vftables, 17 slots · 16 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `ATL::CAtlArray<Entry>` | `m_entries` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PetConsumeSlotBag` | `0x140b77f20` | `virtual`<br>`~PetConsumeSlotBag()` |
| 15 | own | `vfunc_15` | `0x140b77f60` | `virtual CString`<br>`vfunc_15(int nIndex)` |
| 16 | own | `vfunc_16` | `0x140b78020` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)` |

### Vftable `0x142de24c0` · subobject +0x0 · 17 slots

COL `0x1432622c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b78310` | `PetConsumeSlotBag::~PetConsumeSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140b783a0` | `PetConsumeSlotBag::GetClassDesc` | - |
| 3 | `0x140b78710` | `PetConsumeSlotBag::TypeCast` | - |
| 4 | `0x140b78760` | `PetConsumeSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x140b77f60` | `PetConsumeSlotBag::vfunc_15` | yes |
| 16 | `0x140b78020` | `PetConsumeSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7PetConsumeSlotBag@@6B@`

## PetEvolutionBase

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142dd3d38` · source `src/ms2/client/ms2/tabcontentspetevolution.h:19` · status partial

RTTI `PetEvolutionBase` · TD `0x143a6c2b8` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PetEvolutionBase` | `0x140acd7d0` | `virtual`<br>`~PetEvolutionBase()` |
| 1 | own | `vfunc_1` | `0x140ac7740` | `virtual void vfunc_1()` |

### Vftable `0x142dd3d38` · subobject +0x0 · 6 slots

COL `0x14325cca0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140acda50` | `PetEvolutionBase::~PetEvolutionBase` | yes |
| 1 | `0x140ac7740` | `PetEvolutionBase::vfunc_1` | yes |
| 2 | `0x140ace4c0` | `PetEvolutionBase::vfunc_2` | - |
| 3 | `0x140acdf80` | `PetEvolutionBase::vfunc_3` | - |
| 4 | `0x140acddc0` | `PetEvolutionBase::vfunc_4` | - |
| 5 | `0x140ace4e0` | `PetEvolutionBase::vfunc_5` | - |

Vftable symbol(s): `??_7PetEvolutionBase@@6B@`

## PetEvolutionPetCard

**class** · size 0x38 (pin) · bases `PetEvolutionBase` (source) · vftable `0x142dd3d70` · source `src/ms2/client/ms2/tabcontentspetevolution.h:35` · status partial

RTTI `PetEvolutionPetCard` · TD `0x143a6c2e0` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetEvolutionBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | item bag registry name |
| +0x30 | `TabContentsPetEvolution*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140ac77e0` | `virtual void vfunc_2()` |
| 4 | own | `vfunc_4` | `0x140ac7810` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140ac7a10` | `virtual void vfunc_5(int nTab)` |

### Vftable `0x142dd3d70` · subobject +0x0 · 6 slots

COL `0x14325cd20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140acda90` | `PetEvolutionPetCard::~PetEvolutionPetCard` | - |
| 1 | `0x140ac7740` | `PetEvolutionBase::vfunc_1` | yes |
| 2 | `0x140ac77e0` | `PetEvolutionPetCard::vfunc_2` | yes |
| 3 | `0x140acdf80` | `PetEvolutionBase::vfunc_3` | - |
| 4 | `0x140ac7810` | `PetEvolutionPetCard::vfunc_4` | yes |
| 5 | `0x140ac7a10` | `PetEvolutionPetCard::vfunc_5` | yes |

Vftable symbol(s): `??_7PetEvolutionPetCard@@6B@`

## PetEvolutionPetEnchant

**class** · size 0x48 (pin) · bases `PetEvolutionBase` (source) · vftable `0x142dd3de0` · source `src/ms2/client/ms2/tabcontentspetevolution.h:63` · status partial

RTTI `PetEvolutionPetEnchant` · TD `0x143a6c340` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetEvolutionBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | "PetEvolutionPetEnchantBag"<br>(the selected ingredients) |
| +0x30 | `CString` | `m_strTarget` | "...Target" (the pet card) |
| +0x38 | `CString` | `m_strResult` | "...Result" |
| +0x40 | `TabContentsPetEvolution*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140ac7e30` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140ac7e80` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140ac8530` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140ac88d0` | `virtual void vfunc_5(int nTab)` |

### Vftable `0x142dd3de0` · subobject +0x0 · 6 slots

COL `0x14325ce30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140acdad0` | `PetEvolutionPetEnchant::`<br>`~PetEvolutionPetEnchant` | - |
| 1 | `0x140ac7740` | `PetEvolutionBase::vfunc_1` | yes |
| 2 | `0x140ac7e30` | `PetEvolutionPetEnchant::vfunc_2` | yes |
| 3 | `0x140ac7e80` | `PetEvolutionPetEnchant::vfunc_3` | yes |
| 4 | `0x140ac8530` | `PetEvolutionPetEnchant::vfunc_4` | yes |
| 5 | `0x140ac88d0` | `PetEvolutionPetEnchant::vfunc_5` | yes |

Vftable symbol(s): `??_7PetEvolutionPetEnchant@@6B@`

## PetEvolutionPetIngredient

**class** · size 0x38 (pin) · bases `PetEvolutionBase` (source) · vftable `0x142dd3da8` · source `src/ms2/client/ms2/tabcontentspetevolution.h:49` · status partial

RTTI `PetEvolutionPetIngredient` · TD `0x143a6c310` · 1 RTTI vftables, 6 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetEvolutionBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` |  |
| +0x30 | `TabContentsPetEvolution*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140ac7ad0` | `virtual void vfunc_2()` |
| 4 | own | `vfunc_4` | `0x140ac7b00` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140ac7d00` | `virtual void vfunc_5(int nTab)` |

### Vftable `0x142dd3da8` · subobject +0x0 · 6 slots

COL `0x14325cda8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140acdb10` | `PetEvolutionPetIngredient::`<br>`~PetEvolutionPetIngredient` | - |
| 1 | `0x140ac7740` | `PetEvolutionBase::vfunc_1` | yes |
| 2 | `0x140ac7ad0` | `PetEvolutionPetIngredient::vfunc_2` | yes |
| 3 | `0x140acdf80` | `PetEvolutionBase::vfunc_3` | - |
| 4 | `0x140ac7b00` | `PetEvolutionPetIngredient::vfunc_4` | yes |
| 5 | `0x140ac7d00` | `PetEvolutionPetIngredient::vfunc_5` | yes |

Vftable symbol(s): `??_7PetEvolutionPetIngredient@@6B@`

## PetInfoBase

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142e19748` · source `src/ms2/client/ms2/tabcontentspetinfo.h:23` · status partial

RTTI `PetInfoBase` · TD `0x143a73df0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nPet` | 0 = the own pet, else the other<br>player's pet |
| +0x20 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PetInfoBase` | `0x140cbe740` | `virtual ~PetInfoBase()` |
| 7 | own | `vfunc_7` | `0x140cbf030` | `virtual void vfunc_7(void*`<br>`a1, TPtr<Unk_UISwfEntity_25>`<br>`a2, void* a3, void* a4)` |

### Vftable `0x142e19748` · subobject +0x0 · 8 slots

COL `0x14326ba50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbea60` | `PetInfoBase::~PetInfoBase` | yes |
| 1 | `0x140cbeff0` | `PetInfoBase::vfunc_1` | - |
| 2 | `0x140cbf020` | `PetInfoBase::vfunc_2` | - |
| 3 | `0x140cbecb0` | `PetInfoBase::vfunc_3` | - |
| 4 | `0x140cbeca0` | `PetInfoBase::vfunc_4` | - |
| 5 | `0x140cbf060` | `PetInfoBase::vfunc_5` | - |
| 6 | `0x140cbf000` | `PetInfoBase::vfunc_6` | - |
| 7 | `0x140cbf030` | `PetInfoBase::vfunc_7` | yes |

Vftable symbol(s): `??_7PetInfoBase@@6B@`

## PetInfoBasic

**class** · size 0x38 (pin) · bases `PetInfoBase` (source) · vftable `0x142e19790` · source `src/ms2/client/ms2/tabcontentspetinfo.h:67` · status partial

RTTI `PetInfoBasic` · TD `0x143a73e18` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetInfoBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CString` | `m_strBag` | item bag registry name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140cb8850` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140cb8880` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140cb9240` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140cb9790` | `virtual void vfunc_5(int nTab)` |
| 6 | own | `vfunc_6` | `0x140cb9870` | `virtual int vfunc_6(const char*`<br>`szEvent, const Scaleform::GFx::`<br>`Value* pArgs, unsigned nArgs)` |

### Vftable `0x142e19790` · subobject +0x0 · 8 slots

COL `0x14326bad0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbeaa0` | `PetInfoBasic::~PetInfoBasic` | - |
| 1 | `0x140cbeff0` | `PetInfoBase::vfunc_1` | - |
| 2 | `0x140cb8850` | `PetInfoBasic::vfunc_2` | yes |
| 3 | `0x140cb8880` | `PetInfoBasic::vfunc_3` | yes |
| 4 | `0x140cb9240` | `PetInfoBasic::vfunc_4` | yes |
| 5 | `0x140cb9790` | `PetInfoBasic::vfunc_5` | yes |
| 6 | `0x140cb9870` | `PetInfoBasic::vfunc_6` | yes |
| 7 | `0x140cbf030` | `PetInfoBase::vfunc_7` | yes |

Vftable symbol(s): `??_7PetInfoBasic@@6B@`

## PetInfoInventory

**class** · size 0x38 (pin) · bases `PetInfoBase` (source) · vftable `0x142e197d8` · source `src/ms2/client/ms2/tabcontentspetinfo.h:88` · status partial

RTTI `PetInfoInventory` · TD `0x143a73e40` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetInfoBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CString` | `m_strBag` | item bag registry name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140cba2b0` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140cba2e0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140cbaa00` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140cbabc0` | `virtual void vfunc_5(int nTab)` |

### Vftable `0x142e197d8` · subobject +0x0 · 8 slots

COL `0x14326bb58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbeae0` | `PetInfoInventory::~PetInfoInventory` | - |
| 1 | `0x140cbeff0` | `PetInfoBase::vfunc_1` | - |
| 2 | `0x140cba2b0` | `PetInfoInventory::vfunc_2` | yes |
| 3 | `0x140cba2e0` | `PetInfoInventory::vfunc_3` | yes |
| 4 | `0x140cbaa00` | `PetInfoInventory::vfunc_4` | yes |
| 5 | `0x140cbabc0` | `PetInfoInventory::vfunc_5` | yes |
| 6 | `0x140cbf000` | `PetInfoBase::vfunc_6` | - |
| 7 | `0x140cbf030` | `PetInfoBase::vfunc_7` | yes |

Vftable symbol(s): `??_7PetInfoInventory@@6B@`

## PetInfoPreview

**class** · size 0x48 (pin) · bases `PetInfoBase`, `IUIAvatarEventListener` (source) · vftable `0x142e198b0` (base subobject) · source `src/ms2/client/ms2/tabcontentspetinfo.h:102` · status partial

RTTI `PetInfoPreview` · TD `0x143a73eb8` · 2 RTTI vftables, 12 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetInfoBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `IUIAvatarEventListener` | 48 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `MS2Ptr<UIAvatarPet>` | `m_avatar` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_o178_1` | `0x140cbc2b0` | `virtual int vfunc_o178_1(`<br>`void* pAvatar)` |
| 2 | own | `vfunc_2` | `0x140cbbb30` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140cbbb70` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140cbbe20` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140cbbf00` | `virtual void vfunc_5(int`<br>`nTab)` |
| 6 | own | `vfunc_6` | `0x140cbbf70` | `virtual int vfunc_6(const`<br>`char* szEvent, const Scaleform:`<br>`:GFx::Value* pArgs, unsigned`<br>`nArgs)` |
| 7 | own | `vfunc_7` | `0x140cbc010` | `virtual void vfunc_7(void*`<br>`a1, TPtr<Unk_UISwfEntity_25>`<br>`a2, void* a3, void* a4)` |

### Vftable `0x142e198b0` · subobject +0x0 · 8 slots

COL `0x14326bcf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbeb20` | `PetInfoPreview::~PetInfoPreview` | - |
| 1 | `0x140cbeff0` | `PetInfoBase::vfunc_1` | - |
| 2 | `0x140cbbb30` | `PetInfoPreview::vfunc_2` | yes |
| 3 | `0x140cbbb70` | `PetInfoPreview::vfunc_3` | yes |
| 4 | `0x140cbbe20` | `PetInfoPreview::vfunc_4` | yes |
| 5 | `0x140cbbf00` | `PetInfoPreview::vfunc_5` | yes |
| 6 | `0x140cbbf70` | `PetInfoPreview::vfunc_6` | yes |
| 7 | `0x140cbc010` | `PetInfoPreview::vfunc_7` | yes |

### Vftable `0x142e198f8` · subobject +0x30 · 4 slots

COL `0x14326bda8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb1800` | `IUIAvatarEventListener::vfunc_o178_0` | yes |
| 1 | `0x140cbc2b0` | `PetInfoPreview::vfunc_o178_1` | yes |
| 2 | `0x140cb1810` | `IUIAvatarEventListener::vfunc_o178_2` | yes |
| 3 | `0x140cb1820` | `IUIAvatarEventListener::vfunc_o178_3` | yes |

Vftable symbol(s): `??_7PetInfoPreview@@6BPetInfoBase@@@`, `??_7PetInfoPreview@@6BIUIAvatarEventListener@@@`

## PetInfoSkill

**class** · size 0x30 (pin) · bases `PetInfoBase` (source) · vftable `0x142e19820` · source `src/ms2/client/ms2/tabcontentspetinfo.h:52` · status partial

RTTI `PetInfoSkill` · TD `0x143a73e68` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetInfoBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 3 | own | `vfunc_3` | `0x140cbade0` | `virtual void vfunc_3()` |
| 5 | own | `vfunc_5` | `0x140cbafa0` | `virtual void vfunc_5(int nTab)` |
| 6 | own | `vfunc_6` | `0x140cbafe0` | `virtual int vfunc_6(const char*`<br>`szEvent, const Scaleform::GFx::`<br>`Value* pArgs, unsigned nArgs)` |

### Vftable `0x142e19820` · subobject +0x0 · 8 slots

COL `0x14326bbe0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbeb60` | `PetInfoSkill::~PetInfoSkill` | - |
| 1 | `0x140cbeff0` | `PetInfoBase::vfunc_1` | - |
| 2 | `0x140cbf020` | `PetInfoBase::vfunc_2` | - |
| 3 | `0x140cbade0` | `PetInfoSkill::vfunc_3` | yes |
| 4 | `0x140cbeca0` | `PetInfoBase::vfunc_4` | - |
| 5 | `0x140cbafa0` | `PetInfoSkill::vfunc_5` | yes |
| 6 | `0x140cbafe0` | `PetInfoSkill::vfunc_6` | yes |
| 7 | `0x140cbf030` | `PetInfoBase::vfunc_7` | yes |

Vftable symbol(s): `??_7PetInfoSkill@@6B@`

## PetInfoStat

**class** · size 0x30 (pin) · bases `PetInfoBase` (source) · vftable `0x142e19868` · source `src/ms2/client/ms2/tabcontentspetinfo.h:42` · status partial

RTTI `PetInfoStat` · TD `0x143a73e90` · 1 RTTI vftables, 8 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetInfoBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 3 | own | `vfunc_3` | `0x140cbb810` | `virtual void vfunc_3()` |
| 5 | own | `vfunc_5` | `0x140cbba70` | `virtual void vfunc_5(int nTab)` |

### Vftable `0x142e19868` · subobject +0x0 · 8 slots

COL `0x14326bc68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cbeba0` | `PetInfoStat::~PetInfoStat` | - |
| 1 | `0x140cbeff0` | `PetInfoBase::vfunc_1` | - |
| 2 | `0x140cbf020` | `PetInfoBase::vfunc_2` | - |
| 3 | `0x140cbb810` | `PetInfoStat::vfunc_3` | yes |
| 4 | `0x140cbeca0` | `PetInfoBase::vfunc_4` | - |
| 5 | `0x140cbba70` | `PetInfoStat::vfunc_5` | yes |
| 6 | `0x140cbf000` | `PetInfoBase::vfunc_6` | - |
| 7 | `0x140cbf030` | `PetInfoBase::vfunc_7` | yes |

Vftable symbol(s): `??_7PetInfoStat@@6B@`

## PetRemakeOptionBase

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142de9a58` · source `src/ms2/client/ms2/tabcontentspetremakeoption.h:26` · status partial

RTTI `PetRemakeOptionBase` · TD `0x143a6ea50` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASUIComponent>` | `m_ui` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PetRemakeOptionBase` | `0x140b9a5d0` | `virtual`<br>`~PetRemakeOptionBase(`<br>`)` |

### Vftable `0x142de9a58` · subobject +0x0 · 8 slots

COL `0x143262cc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9a8f0` | `PetRemakeOptionBase::~PetRemakeOptionBase` | yes |
| 1 | `0x140b9ae50` | `PetRemakeOptionBase::vfunc_1` | - |
| 2 | `0x140b9ae60` | `PetRemakeOptionBase::vfunc_2` | - |
| 3 | `0x140b9aac0` | `PetRemakeOptionBase::vfunc_3` | - |
| 4 | `0x140b9aab0` | `PetRemakeOptionBase::vfunc_4` | - |
| 5 | `0x140b9aea0` | `PetRemakeOptionBase::vfunc_5` | - |
| 6 | `0x140b9ae70` | `PetRemakeOptionBase::vfunc_6` | - |
| 7 | `0x140b9ae40` | `PetRemakeOptionBase::vfunc_7` | - |

Vftable symbol(s): `??_7PetRemakeOptionBase@@6B@`

## PetRemakeOptionBoard

**class** · size 0x58 (pin) · bases `PetRemakeOptionBase` (source) · vftable `0x142de9b30` · source `src/ms2/client/ms2/tabcontentspetremakeoption.h:72` · status partial

RTTI `PetRemakeOptionBoard` · TD `0x143a6eae8` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetRemakeOptionBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | "PetRemakeOptionBoardTarget" |
| +0x30 | `ATL::CAtlArray<CString>` | `m_names` | the ingredient slot names |
| +0x50 | `TabContentsPetRemakeOption*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140b92d90` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140b91c20` | `virtual void vfunc_2()` |
| 3 | own | `vfunc_3` | `0x140b91cd0` | `virtual void vfunc_3()` |
| 4 | own | `vfunc_4` | `0x140b920b0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140b92210` | `virtual void vfunc_5(int nEvent)` |
| 6 | own | `vfunc_6` | `0x140b92270` | `virtual void vfunc_6(MS2Ptr<`<br>`CItem> cur, MS2Ptr<CItem> next)` |
| 7 | own | `vfunc_7` | `0x140b92740` | `virtual void vfunc_7(int nSelect)` |

### Vftable `0x142de9b30` · subobject +0x0 · 8 slots

COL `0x143262e58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9a930` | `PetRemakeOptionBoard::~PetRemakeOptionBoard` | - |
| 1 | `0x140b92d90` | `PetRemakeOptionBoard::vfunc_1` | yes |
| 2 | `0x140b91c20` | `PetRemakeOptionBoard::vfunc_2` | yes |
| 3 | `0x140b91cd0` | `PetRemakeOptionBoard::vfunc_3` | yes |
| 4 | `0x140b920b0` | `PetRemakeOptionBoard::vfunc_4` | yes |
| 5 | `0x140b92210` | `PetRemakeOptionBoard::vfunc_5` | yes |
| 6 | `0x140b92270` | `PetRemakeOptionBoard::vfunc_6` | yes |
| 7 | `0x140b92740` | `PetRemakeOptionBoard::vfunc_7` | yes |

Vftable symbol(s): `??_7PetRemakeOptionBoard@@6B@`

## PetRemakeOptionPetCard

**class** · size 0x38 (pin) · bases `PetRemakeOptionBase` (source) · vftable `0x142de9aa0` · source `src/ms2/client/ms2/tabcontentspetremakeoption.h:44` · status partial

RTTI `PetRemakeOptionPetCard` · TD `0x143a6ea80` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetRemakeOptionBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | item bag registry name<br>("PetRemakeOptionPetCard") |
| +0x30 | `TabContentsPetRemakeOption*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140b91550` | `virtual void vfunc_2()` |
| 4 | own | `vfunc_4` | `0x140b91590` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140b917f0` | `virtual void vfunc_5(int nEvent)` |

### Vftable `0x142de9aa0` · subobject +0x0 · 8 slots

COL `0x143262d48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9a970` | `PetRemakeOptionPetCard::`<br>`~PetRemakeOptionPetCard` | - |
| 1 | `0x140b9ae50` | `PetRemakeOptionBase::vfunc_1` | - |
| 2 | `0x140b91550` | `PetRemakeOptionPetCard::vfunc_2` | yes |
| 3 | `0x140b9aac0` | `PetRemakeOptionBase::vfunc_3` | - |
| 4 | `0x140b91590` | `PetRemakeOptionPetCard::vfunc_4` | yes |
| 5 | `0x140b917f0` | `PetRemakeOptionPetCard::vfunc_5` | yes |
| 6 | `0x140b9ae70` | `PetRemakeOptionBase::vfunc_6` | - |
| 7 | `0x140b9ae40` | `PetRemakeOptionBase::vfunc_7` | - |

Vftable symbol(s): `??_7PetRemakeOptionPetCard@@6B@`

## PetRemakeOptionPetIngredient

**class** · size 0x38 (pin) · bases `PetRemakeOptionBase` (source) · vftable `0x142de9ae8` · source `src/ms2/client/ms2/tabcontentspetremakeoption.h:58` · status partial

RTTI `PetRemakeOptionPetIngredient` · TD `0x143a6eab0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PetRemakeOptionBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `CString` | `m_strBag` | "PetRemakeOptionPetIngredient" |
| +0x30 | `TabContentsPetRemakeOption*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 2 | own | `vfunc_2` | `0x140b918b0` | `virtual void vfunc_2()` |
| 4 | own | `vfunc_4` | `0x140b918e0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140b91b60` | `virtual void vfunc_5(int nEvent)` |

### Vftable `0x142de9ae8` · subobject +0x0 · 8 slots

COL `0x143262dd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b9a9b0` | `PetRemakeOptionPetIngredient::`<br>`~PetRemakeOptionPetIngredient` | - |
| 1 | `0x140b9ae50` | `PetRemakeOptionBase::vfunc_1` | - |
| 2 | `0x140b918b0` | `PetRemakeOptionPetIngredient::vfunc_2` | yes |
| 3 | `0x140b9aac0` | `PetRemakeOptionBase::vfunc_3` | - |
| 4 | `0x140b918e0` | `PetRemakeOptionPetIngredient::vfunc_4` | yes |
| 5 | `0x140b91b60` | `PetRemakeOptionPetIngredient::vfunc_5` | yes |
| 6 | `0x140b9ae70` | `PetRemakeOptionBase::vfunc_6` | - |
| 7 | `0x140b9ae40` | `PetRemakeOptionBase::vfunc_7` | - |

Vftable symbol(s): `??_7PetRemakeOptionPetIngredient@@6B@`

## PetSlot

**class** · size 0xa0 (pin) · bases `MS2DragSlot`, `UIQuestEventListener` (source) · vftable `0x142e37488` · source `src/ms2/client/ms2/petslot.h:18` · status full

RTTI `PetSlot` · TD `0x143a77ca8` · 3 RTTI vftables, 40 slots · 26 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |
| 7 | `UIQuestEventListener` | 144 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x98 | `unsigned __int64` | `m_nPetItemUid` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140dbb860` | `virtual int vfunc_0(void* p)`<br>`override` |
| 1 | own | `~PetSlot` | `0x140dbae00` | `virtual ~PetSlot()` |
| 2 | own | `vfunc_o178_1` | `0x140dbbfb0` | `virtual void vfunc_o178_1(`<br>`void* p) override` |
| 3 | own | `vfunc_o178_2` | `0x140dbbf80` | `virtual void vfunc_o178_2(`<br>`void* p) override` |
| 4 | own | `vfunc_o178_5` | `0x140dbbfe0` | `virtual void vfunc_o178_5(`<br>`void* p) override` |
| 6 | own | `vfunc_6` | `0x140dbb0b0` | `virtual void vfunc_6(void* p)`<br>`override` |
| 8 | own | `vfunc_8` | `0x140dbbda0` | `virtual int vfunc_8(void* p)` |
| 11 | own | `vfunc_11` | `0x140dbb1d0` | `virtual int vfunc_11()`<br>`override` |
| 13 | own | `vfunc_13` | `0x140dbb240` | `virtual int vfunc_13()`<br>`override` |
| 14 | own | `vfunc_14` | `0x140dbb340` | `virtual int vfunc_14()`<br>`override` |
| 15 | own | `vfunc_15` | `0x140dbb4f0` | `virtual int vfunc_15()`<br>`override` |
| 17 | own | `vfunc_17` | `0x140dbb590` | `virtual int vfunc_17()`<br>`override` |
| 18 | own | `vfunc_18` | `0x140dbb5c0` | `virtual int vfunc_18(void* p)`<br>`override` |
| 23 | own | `vfunc_23` | `0x140dbbee0` | `virtual void vfunc_23(void*`<br>`p) override` |
| 24 | own | `vfunc_24` | `0x140dbbf30` | `virtual void vfunc_24(void*`<br>`p) override` |
| 25 | own | `vfunc_25` | `0x140dbb7e0` | `virtual MS2Ptr<CItem>`<br>`vfunc_25() override` |

### Vftable `0x142e373a0` · subobject +0x0 · 26 slots

COL `0x143273a68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dbc130` | `PetSlot::~PetSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140dbc190` | `PetSlot::GetClassDesc` | - |
| 3 | `0x140dbc2d0` | `PetSlot::TypeCast` | - |
| 4 | `0x140dbc320` | `PetSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x140dbb0b0` | `PetSlot::vfunc_6` | yes |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140dbbda0` | `PetSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x140dbb1d0` | `PetSlot::vfunc_11` | yes |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x140dbb240` | `PetSlot::vfunc_13` | yes |
| 14 | `0x140dbb340` | `PetSlot::vfunc_14` | yes |
| 15 | `0x140dbb4f0` | `PetSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x140dbb590` | `PetSlot::vfunc_17` | yes |
| 18 | `0x140dbb5c0` | `PetSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x140dbbee0` | `PetSlot::vfunc_23` | yes |
| 24 | `0x140dbbf30` | `PetSlot::vfunc_24` | yes |
| 25 | `0x140dbb7e0` | `PetSlot::vfunc_25` | yes |

### Vftable `0x142e37478` · subobject +0x78 · 1 slots

COL `0x143273b48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dbb860` | `PetSlot::vfunc_0` | yes |

### Vftable `0x142e37488` · subobject +0x90 · 13 slots

COL `0x143273b70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dbc11c` | `PetSlot::~PetSlot` | yes |
| 1 | `0x140dbbfb0` | `PetSlot::vfunc_o178_1` | yes |
| 2 | `0x140dbbf80` | `PetSlot::vfunc_o178_2` | yes |
| 3 | `0x140bfc750` | `UIQuestEventListener::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x140dbbfe0` | `PetSlot::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x140bfc740` | `UIQuestEventListener::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

Vftable symbol(s): `??_7PetSlot@@6B@`, `??_7PetSlot@@6BBindData@NotifyContext@@@`, `??_7PetSlot@@6BITooltip@@@`

## PetSlotBag

**class** · size 0x90 (pin) · bases `DragSlotBag`, `UIItemEventListener` (source) · vftable `0x142e37638` (base subobject) · source `src/ms2/client/ms2/petslot.h:59` · status full

RTTI `PetSlotBag` · TD `0x143a77cc8` · 2 RTTI vftables, 52 slots · 17 recovered slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `UIItemEventListener` | 136 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PetSlotBag` | `0x140dbc520` | `virtual ~PetSlotBag()` |
| 1 | own | `vfunc_il1` | `0x140dbc5c0` | `virtual int vfunc_il1()`<br>`override` |
| 2 | own | `vfunc_il6` | `0x140dbc610` | `virtual void vfunc_il6(void*`<br>`p) override` |
| 3 | own | `vfunc_il7` | `0x140dbc6b0` | `virtual void vfunc_il7(void*`<br>`p) override` |
| 4 | own | `vfunc_il8` | `0x140dbc730` | `virtual void vfunc_il8(void*`<br>`p) override` |
| 16 | own | `vfunc_16` | `0x140dbc7d0` | `virtual DragSlot* vfunc_16(`<br>`int nIndex) override` |

### Vftable `0x142e37638` · subobject +0x0 · 17 slots

COL `0x143273b98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dbca50` | `PetSlotBag::~PetSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140dbcab0` | `PetSlotBag::GetClassDesc` | - |
| 3 | `0x140dbcb20` | `PetSlotBag::TypeCast` | - |
| 4 | `0x140dbcb70` | `PetSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x1422cd120` | `DragSlotBag::vfunc_15` | - |
| 16 | `0x140dbc7d0` | `PetSlotBag::vfunc_16` | yes |

### Vftable `0x142e376c8` · subobject +0x88 · 35 slots

COL `0x143273c60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dbca3c` | `PetSlotBag::~PetSlotBag` | yes |
| 1 | `0x140dbc5c0` | `PetSlotBag::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140c255d0` | `UIItemEventListener::vfunc_3` | - |
| 4 | `0x140be54a0` | `UIItemEventListener::vfunc_4` | - |
| 5 | `0x140be54b0` | `UIItemEventListener::vfunc_5` | - |
| 6 | `0x140dbc610` | `PetSlotBag::vfunc_il6` | yes |
| 7 | `0x140dbc6b0` | `PetSlotBag::vfunc_il7` | yes |
| 8 | `0x140dbc730` | `PetSlotBag::vfunc_il8` | yes |
| 9 | `0x140be54f0` | `UIItemEventListener::vfunc_9` | - |
| 10 | `0x140be5520` | `UIItemEventListener::vfunc_10` | - |
| 11 | `0x140be5510` | `UIItemEventListener::vfunc_il11` | - |
| 12 | `0x140be5530` | `UICharacterCreateDialog::vfunc_12` | yes |
| 13 | `0x140be5500` | `UIItemEventListener::vfunc_il13` | - |
| 14 | `0x140be5570` | `UIItemEventListener::vfunc_14` | - |
| 15 | `0x140be55a0` | `UIItemEventListener::vfunc_15` | - |
| 16 | `0x140be5580` | `UIItemEventListener::vfunc_16` | - |
| 17 | `0x140be5590` | `UIItemEventListener::vfunc_17` | - |
| 18 | `0x140be5540` | `UIItemEventListener::vfunc_18` | - |
| 19 | `0x140be5560` | `UIItemEventListener::vfunc_19` | - |
| 20 | `0x140be5550` | `UIItemEventListener::vfunc_20` | - |
| 21 | `0x140be95e0` | `UIItemEventListener::vfunc_21` | - |
| 22 | `0x140be5420` | `UIItemEventListener::vfunc_22` | - |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x140be5410` | `UIItemEventListener::vfunc_24` | - |
| 25 | `0x140be5430` | `UIItemEventListener::vfunc_25` | - |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

Vftable symbol(s): `??_7PetSlotBag@@6BDragSlotBag@@@`, `??_7PetSlotBag@@6BUIItemEventListener@@@`

## PortalAction

**struct** · size 0x38 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db02c0` · source `src/ms2/client/ms2/actionkeyobject.h:116` · status full

RTTI `PortalAction` · TD `0x143a682e0` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<egf::`<br>`Entity>` | `m_spEntity` | the portal's entity |
| +0x20 | `void*` | `m_unk_20` | unused |
| +0x28 | `MS2Ptr<CPortal>` | `m_spPortal` | the portal's field object |

### Vftable `0x142db02c0` · subobject +0x0 · 13 slots

COL `0x143252f40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966300` | `PortalAction::~PortalAction` | - |
| 1 | `0x140955280` | `PortalAction::vfunc_1` | - |
| 2 | `0x140955580` | `PortalAction::vfunc_2` | - |
| 3 | `0x140955990` | `PortalAction::vfunc_3` | - |
| 4 | `0x1409559d0` | `PortalAction::vfunc_4` | - |
| 5 | `0x140955a80` | `PortalAction::vfunc_5` | - |
| 6 | `0x140955aa0` | `PortalAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140956060` | `PortalAction::vfunc_12` | - |

Vftable symbol(s): `??_7PortalAction@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mouseinteract.cpp:38`

## PortraitPC

**class** · size 0x1348 (pin) · bases `ClonePC`, `UIItemEventListener` (source) · vftable `0x142f4eee0` · source `src/ms2/client/ms2/portraitpc.h:15` · status full

RTTI `PortraitPC` · TD `0x143a92ee8` · 3 RTTI vftables, 194 slots · 35 recovered slots · flags: no-fields, rtti-vftables

> // portraitpc.h - PortraitPC (efd RTTI "PortraitPC", class id 0x06200016, size 0x1348): the PC of the character portrait

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ClonePC` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `PC` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `PCBase` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `GameObject` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `UIItemEventListener` | 4928 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PortraitPC` | `0x1416999b0` | `virtual ~PortraitPC()` |
| 10 | own | `vfunc_10` | `0x14169a200` | `virtual int vfunc_10()` |
| 14 | own | `vfunc_14` | `0x14169a040` | `virtual void vfunc_14()` |
| 21 | own | `vfunc_21` | `0x14169a740` | `virtual void vfunc_21(void*)` |
| 22 | own | `vfunc_22` | `0x14169a770` | `virtual void vfunc_22(void*)` |
| 24 | own | `vfunc_24` | `0x14169a7a0` | `virtual void vfunc_24(void*)` |
| 25 | own | `vfunc_25` | `0x14169a7d0` | `virtual void vfunc_25(void*)` |
| 30 | own | `vfunc_30` | `0x14169a800` | `virtual void vfunc_30(void*)` |
| 31 | own | `vfunc_31` | `0x14169a830` | `virtual void vfunc_31(void*)` |
| 33 | own | `vfunc_33` | `0x14169a000` | `virtual void vfunc_33(int`<br>`nClass, int n)` |
| 53 | own | `vfunc_53` | `0x14169a4f0` | `virtual void vfunc_53(float f)` |
| 143 | own | `vfunc_143` | `0x14169a3d0` | `virtual void vfunc_143()` |
| 147 | own | `vfunc_147` | `0x141699fc0` | `virtual void vfunc_147(`<br>`UIModelView* pView)` |
| 149 | own | `vfunc_149` | `0x141699d60` | `virtual void vfunc_149()` |

### Vftable `0x142f4e9d8` · subobject +0x0 · 153 slots

COL `0x1432aee48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x14169ad10` | `PortraitPC::TypeCast` | - |
| 5 | `0x14169acc0` | `PortraitPC::TypeCast` | - |
| 6 | `0x14169ac50` | `PortraitPC::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14169abf0` | `PortraitPC::~PortraitPC` | yes |
| 9 | `0x141086b70` | `ClonePC::vfunc_9` | yes |
| 10 | `0x14169a200` | `PortraitPC::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x1410875f0` | `ClonePC::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14169a040` | `PortraitPC::vfunc_14` | yes |
| 15 | `0x141651d00` | `PC::vfunc_15` | yes |
| 16 | `0x141651d40` | `PC::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x14166bb60` | `PCBase::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14165c320` | `PC::vfunc_23` | yes |
| 24 | `0x1409f7f40` | `ClonePC::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x141086e60` | `ClonePC::vfunc_26` | yes |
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
| 49 | `0x141086cb0` | `ClonePC::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x141651d80` | `PC::vfunc_52` | yes |
| 53 | `0x14169a4f0` | `PortraitPC::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x141087cd0` | `ClonePC::vfunc_55` | yes |
| 56 | `0x141087c90` | `ClonePC::vfunc_56` | yes |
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
| 68 | `0x141086ea0` | `ClonePC::vfunc_68` | yes |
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
| 80 | `0x141086ce0` | `ClonePC::vfunc_80` | yes |
| 81 | `0x141656f80` | `PC::vfunc_81` | yes |
| 82 | `0x141086d20` | `ClonePC::vfunc_82` | yes |
| 83 | `0x141086d60` | `ClonePC::vfunc_83` | yes |
| 84 | `0x1416572b0` | `PC::vfunc_84` | yes |
| 85 | `0x141086da0` | `ClonePC::vfunc_85` | yes |
| 86 | `0x141086de0` | `ClonePC::vfunc_86` | yes |
| 87 | `0x141086e20` | `ClonePC::vfunc_87` | yes |
| 88 | `0x141086e70` | `ClonePC::vfunc_88` | yes |
| 89 | `0x141670450` | `PCBase::vfunc_89` | yes |
| 90 | `0x141657910` | `PC::vfunc_90` | yes |
| 91 | `0x141657c40` | `PC::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141087290` | `ClonePC::vfunc_93` | yes |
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
| 133 | `0x141086e80` | `ClonePC::vfunc_133` | yes |
| 134 | `0x141658cd0` | `PC::vfunc_134` | yes |
| 135 | `0x141659450` | `PC::vfunc_135` | yes |
| 136 | `0x14165c240` | `PC::vfunc_136` | yes |
| 137 | `0x14165d6d0` | `PC::vfunc_137` | yes |
| 138 | `0x14165f050` | `PC::vfunc_138` | yes |
| 139 | `0x141086c30` | `ClonePC::vfunc_139` | yes |
| 140 | `0x1416600c0` | `PC::vfunc_140` | yes |
| 141 | `0x141660100` | `PC::vfunc_141` | yes |
| 142 | `0x141660740` | `PC::vfunc_142` | yes |
| 143 | `0x14169a3d0` | `PortraitPC::vfunc_143` | yes |
| 144 | `0x141660f80` | `PC::vfunc_144` | yes |
| 145 | `0x1410872a0` | `ClonePC::vfunc_145` | yes |
| 146 | `0x141662e50` | `PC::vfunc_146` | yes |
| 147 | `0x141699fc0` | `PortraitPC::vfunc_147` | yes |
| 148 | `0x141086c00` | `ClonePC::vfunc_148` | yes |
| 149 | `0x141699d60` | `PortraitPC::vfunc_149` | yes |
| 150 | `0x141087280` | `ClonePC::vfunc_150` | yes |
| 151 | `0x141087d20` | `ClonePC::vfunc_151` | yes |
| 152 | `0x1410884f0` | `ClonePC::vfunc_152` | yes |

### Vftable `0x142f4eea8` · subobject +0x8 · 6 slots

COL `0x1432aef30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14169ab98` | `PortraitPC::~PortraitPC` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

### Vftable `0x142f4eee0` · subobject +0x1340 · 35 slots

COL `0x1432aef58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14169aba4` | `PortraitPC::~PortraitPC` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140c255d0` | `UIItemEventListener::vfunc_3` | - |
| 4 | `0x140be54a0` | `UIItemEventListener::vfunc_4` | - |
| 5 | `0x140be54b0` | `UIItemEventListener::vfunc_5` | - |
| 6 | `0x140be54c0` | `UIItemEventListener::vfunc_il6` | - |
| 7 | `0x140be54e0` | `UIItemEventListener::vfunc_il7` | - |
| 8 | `0x140be54d0` | `UIItemEventListener::vfunc_il8` | - |
| 9 | `0x140be54f0` | `UIItemEventListener::vfunc_9` | - |
| 10 | `0x140be5520` | `UIItemEventListener::vfunc_10` | - |
| 11 | `0x140be5510` | `UIItemEventListener::vfunc_il11` | - |
| 12 | `0x140be5530` | `UICharacterCreateDialog::vfunc_12` | yes |
| 13 | `0x140be5500` | `UIItemEventListener::vfunc_il13` | - |
| 14 | `0x140be5570` | `UIItemEventListener::vfunc_14` | - |
| 15 | `0x140be55a0` | `UIItemEventListener::vfunc_15` | - |
| 16 | `0x140be5580` | `UIItemEventListener::vfunc_16` | - |
| 17 | `0x140be5590` | `UIItemEventListener::vfunc_17` | - |
| 18 | `0x140be5540` | `UIItemEventListener::vfunc_18` | - |
| 19 | `0x140be5560` | `UIItemEventListener::vfunc_19` | - |
| 20 | `0x140be5550` | `UIItemEventListener::vfunc_20` | - |
| 21 | `0x14169a740` | `PortraitPC::vfunc_21` | yes |
| 22 | `0x14169a770` | `PortraitPC::vfunc_22` | yes |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x14169a7a0` | `PortraitPC::vfunc_24` | yes |
| 25 | `0x14169a7d0` | `PortraitPC::vfunc_25` | yes |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x14169a800` | `PortraitPC::vfunc_30` | yes |
| 31 | `0x14169a830` | `PortraitPC::vfunc_31` | yes |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x14169a000` | `PortraitPC::vfunc_33` | yes |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

Vftable symbol(s): `??_7PortraitPC@@6B@`, `??_7PortraitPC@@6BIBase@efd@@@`, `??_7PortraitPC@@6BCallbackObject@NiActorManager@@@`

## PostProcessingService

**class** · size 0x218 (pin) · bases `TSingleton<PostProcessingService>`, `efd::ISystemService`, `IWorldServiceCallback` (source) · vftable `0x142f52100` (base subobject) · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:57` · status partial

RTTI `PostProcessingService` · TD `0x143a931f8` · 3 RTTI vftables, 25 slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`PostProcessingService>` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `efd::ISystemService` | 8 | -1 | 0 | 2 | 64 | yes |
| 3 | `efd::IBase` | 8 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 16 | -1 | 0 | 0 | 64 | - |
| 5 | `IWorldServiceCallback` | 32 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `efd::SmartPointer<`<br>`NiMaterial>` | `m_aspMaterials[7]` |  |
| +0x68 | `efd::map<NiNodePtr,`<br>`int>` | `m_kMap68` | (only constructed /<br>destroyed) |
| +0x78 | `efd::map<NiNodePtr,`<br>`int>` | `m_kMap78` |  |
| +0x88 | `int` | `m_iFrame` | (motion blur ping-pong<br>frame) |
| +0x8c | `int` | `m_aiRefCount[11]` |  |
| +0xb8 | `efd::SmartPointer<`<br>`NiViewRenderClick>` | `m_aspClicks[11]` | (3 = mirrored, 7 =<br>shimmer, 9 = outline) |
| +0x110 | `efd::SmartPointer<`<br>`NiRenderedTexture>` | `m_aspTextures[11]` | (3/4: motion blur<br>history) |
| +0x168 | `efd::SmartPointer<`<br>`NiDefaultClickRenderStep>` | `m_spMirroredStep` |  |
| +0x170 | `efd::SmartPointer<`<br>`NiRenderTargetGroup>` | `m_spTarget170` |  |
| +0x178 | `efd::SmartPointer<`<br>`NiRenderTargetGroup>` | `m_spTarget178` |  |
| +0x180 | `efd::SmartPointer<`<br>`NiRenderTargetGroup>` | `m_aspFrameTargets[2]` | (indexed by m_iFrame) |
| +0x190 | `efd::SmartPointer<`<br>`NiRenderTargetGroup>` | `m_spTarget190` |  |
| +0x198 | `NiTList<int>` | `m_kEvents` |  |
| +0x1b8 | `efd::SmartPointer<`<br>`PostProcessSetting>` | `m_spSetting` |  |
| +0x1c0 | `bool` | `m_bMRT` |  |
| +0x1c1 | `bool` | `m_bHDR` |  |
| +0x1c2 | `bool` | `m_b1c2` | extra MRT targets |
| +0x1c3 | `bool` | `m_b1c3` | float target format |
| +0x1c4 | `int` | `m_nFormat` | (2, or 0xd with<br>m_b1c3) |
| +0x1c8 | `efd::map<int, efd:`<br>`:SmartPointer<`<br>`PostProcessEffect> >` | `m_kSteps` |  |
| +0x1d8 | `Unk_AfterImageColor` | `m_kBackground` |  |
| +0x1e8 | `efd::SmartPointer<`<br>`CPlaneReflectionSetting>` | `m_spReflection` |  |
| +0x1f0 | `efd::SmartPointer<`<br>`NiTextureEffect>` | `m_spTextureEffect` |  |
| +0x1f8 | `efd::SmartPointer<`<br>`NiRenderListProcessor>` | `m_spProcessor` |  |
| +0x200 | `efd::SmartPointer<`<br>`MS2TextureDensityProcessor>` | `m_spDensity` |  |
| +0x208 | `efd::SmartPointer<`<br>`CDepthOfFieldManager>` | `m_spDoF` |  |
| +0x210 | `bool` | `m_b210` | mirrored view active |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PostProcessingService` | `0x1416a3380` | `virtual`<br>`~PostProcessingService(`<br>`)` |
| 1 | own | `GetDisplayName` | `0x1416a35a0` | `virtual const char*`<br>`GetDisplayName()`<br>`const` |
| 2 | own | `OnPreInit` | `0x1416a4800` | `virtual efd::`<br>`SyncResult OnPreInit(`<br>`efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 3 | own | `vfunc_3` | `0x1416aad30` | `virtual void vfunc_3(`<br>`int)` |
| 4 | own | `OnInit` | `0x1416a4860` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 5 | own | `OnTick` | `0x1416a5f20` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 6 | own | `OnShutdown` | `0x1416a6100` | `virtual efd::`<br>`AsyncResult`<br>`OnShutdown()` |

### Vftable `0x142f52100` · subobject +0x0 · 1 slots

COL `0x1432afa90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b0330` | `PostProcessingService::`<br>`~PostProcessingService` | yes |

### Vftable `0x142f52110` · subobject +0x8 · 16 slots

COL `0x1432afba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b07b0` | `PostProcessingService::DeleteThis` | - |
| 1 | `0x1416b1c90` | `PostProcessingService::IncRefCount` | - |
| 2 | `0x1416b0730` | `PostProcessingService::DecRefCount` | - |
| 3 | `0x1416b0e70` | `PostProcessingService::GetRefCount` | - |
| 4 | `0x1416b2720` | `PostProcessingService::TypeCast` | - |
| 5 | `0x1416b26d0` | `PostProcessingService::TypeCast` | - |
| 6 | `0x1416b0ac0` | `PostProcessingService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1416afd3c` | `PostProcessingService::`<br>`~PostProcessingService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1416a4800` | `PostProcessingService::OnPreInit` | yes |
| 12 | `0x1416a4860` | `PostProcessingService::OnInit` | yes |
| 13 | `0x1416a5f20` | `PostProcessingService::OnTick` | yes |
| 14 | `0x1416a6100` | `PostProcessingService::OnShutdown` | yes |
| 15 | `0x1416a35a0` | `PostProcessingService::GetDisplayName` | yes |

### Vftable `0x142f52198` · subobject +0x20 · 8 slots

COL `0x1432afbd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b1d70` | `PostProcessingService::vfunc_0` | - |
| 1 | `0x1416b1d80` | `PostProcessingService::vfunc_1` | - |
| 2 | `0x1416b1d90` | `PostProcessingService::vfunc_2` | - |
| 3 | `0x1416aad30` | `PostProcessingService::vfunc_3` | yes |
| 4 | `0x1416b1dc0` | `PostProcessingService::vfunc_4` | - |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7PostProcessingService@@6B?$TSingleton@VPostProcessingService@@@@@`, `??_7PostProcessingService@@6BISystemService@efd@@@`, `??_7PostProcessingService@@6BIWorldServiceCallback@@@`

*Other unit-local views:* `src/ms2/client/ms2/ms2renderlistprocessor.cpp:52`

## PostProcessSetting

**class** · size 0x60 (pin) · bases `egf::IBuiltinModelImpl` (source) · vftable `0x142f52450` (base subobject) · source `src/ms2/client/ms2/postprocessing/postprocesssetting.h:29` · status full

RTTI `PostProcessSetting` · TD `0x143a936d8` · 2 RTTI vftables, 37 slots · 17 recovered slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `egf::`<br>`IBuiltinModelImpl` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `egf::IBuiltinModel` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 66 | - |
| 5 | `egf::IProperty` | 16 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 24 | -1 | 0 | 0 | 66 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x24 | `float` | `m_f24` | .. (shader constants 0x143ae5408/10/18) |
| +0x24 | `float` | `m_f28` | .. (shader constants 0x143ae5408/10/18) |
| +0x24 | `float` | `m_f2c` | .. (shader constants 0x143ae5408/10/18) |
| +0x30 | `float` | `m_f30` | , +0x34 (property only) |
| +0x30 | `float` | `m_f34` | , +0x34 (property only) |
| - | `float` | `m_f38` | shader constants<br>0x143ae5358/60/68/70/0x143ae5420 |
| - | `float` | `m_f3c` | shader constants<br>0x143ae5358/60/68/70/0x143ae5420 |
| - | `float` | `m_f40` | shader constants<br>0x143ae5358/60/68/70/0x143ae5420 |
| - | `float` | `m_f44` | shader constants<br>0x143ae5358/60/68/70/0x143ae5420 |
| - | `float` | `m_f48` | shader constants<br>0x143ae5358/60/68/70/0x143ae5420 |
| - | `float` | `m_f4c` | colour constant 0x143ae5428 (4c, 58, 54,<br>50) |
| - | `float` | `m_f50` | colour constant 0x143ae5428 (4c, 58, 54,<br>50) |
| - | `float` | `m_f54` | colour constant 0x143ae5428 (4c, 58, 54,<br>50) |
| +0x58 | `float` | `m_f58` | colour constant 0x143ae5428 (4c, 58, 54,<br>50) |
| - | `unsigned int` | `m_pad5c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PostProcessSetting` | `0x1416b5380` | `virtual`<br>`~PostProcessSetting()` |

### Vftable `0x142f52450` · subobject +0x0 · 17 slots

COL `0x1432b0348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b6c90` | `PostProcessSetting::DeleteThis` | - |
| 1 | `0x1416b7fd0` | `PostProcessSetting::IncRefCount` | - |
| 2 | `0x1416b6c50` | `PostProcessSetting::DecRefCount` | - |
| 3 | `0x1416b7df0` | `PostProcessSetting::GetRefCount` | - |
| 4 | `0x1416b97e0` | `PostProcessSetting::TypeCast` | - |
| 5 | `0x1416b9790` | `PostProcessSetting::TypeCast` | - |
| 6 | `0x1416b74c0` | `PostProcessSetting::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1416b6bf0` | `PostProcessSetting::~PostProcessSetting` | yes |
| 9 | `0x142171d80` | `egf::IBuiltinModelImpl::Initialize` | - |
| 10 | `0x142171540` | `egf::IBuiltinModel::Dispatch` | - |
| 11 | `0x142171580` | `egf::IBuiltinModel::OnAdded` | - |
| 12 | `0x142171590` | `egf::IBuiltinModel::OnEndLifecycle` | - |
| 13 | `0x1421715b0` | `egf::IBuiltinModel::OnRemoved` | - |
| 14 | `0x1421715a0` | `egf::IBuiltinModel::`<br>`OnOwningEntityReinitialized` | - |
| 15 | `0x142171e90` | `egf::IBuiltinModelImpl::ResetProperty` | - |
| 16 | `0x1416b7510` | `PostProcessSetting::GetPropertyMap` | - |

### Vftable `0x142f524e0` · subobject +0x10 · 20 slots

COL `0x1432b03f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416b6158` | `PostProcessSetting::~PostProcessSetting` | yes |
| 1 | `0x142171a60` | `egf::IBuiltinModelImpl::GetValue` | - |
| 2 | `0x142171b00` | `egf::IBuiltinModelImpl::GetValue` | - |
| 3 | `0x142172130` | `egf::IBuiltinModelImpl::SetValue` | - |
| 4 | `0x1421721d0` | `egf::IBuiltinModelImpl::SetValue` | - |
| 5 | `0x142171c40` | `egf::IBuiltinModelImpl::GetValueAsString` | - |
| 6 | `0x142171ba0` | `egf::IBuiltinModelImpl::GetValueAsString` | - |
| 7 | `0x142172270` | `egf::IBuiltinModelImpl::SetValueByString` | - |
| 8 | `0x142172310` | `egf::IBuiltinModelImpl::SetValueByString` | - |
| 9 | `0x142171920` | `egf::IBuiltinModelImpl::GetPropertyCount` | - |
| 10 | `0x1421719c0` | `egf::IBuiltinModelImpl::GetPropertyKeys` | - |
| 11 | `0x142171880` | `egf::IBuiltinModelImpl::GetNextPropertyKey` | - |
| 12 | `0x142171ce0` | `egf::IBuiltinModelImpl::HasValue` | - |
| 13 | `0x142171df0` | `egf::IBuiltinModelImpl::RemoveValue` | - |
| 14 | `0x142171550` | `egf::IBuiltinModel::GetPropertyType` | - |
| 15 | `0x142171810` | `egf::IBuiltinModelImpl::GetDataType` | - |
| 16 | `0x142171530` | `egf::IBuiltinModel::Clone` | - |
| 17 | `0x142172070` | `egf::IBuiltinModelImpl::SerializeProperty` | - |
| 18 | `0x142171700` | `egf::IBuiltinModelImpl::AdvanceStream` | - |
| 19 | `0x142171450` | `egf::8IBuiltinModel` | - |

Vftable symbol(s): `??_7PostProcessSetting@@6BIBase@efd@@@`, `??_7PostProcessSetting@@6BIProperty@egf@@@`

## PostShimmerEffect

**class** · size 0x70 (pin) · bases `CScreenEffectBase` (source) · vftable `0x142e146b0` · source `src/ms2/client/ms2/postprocessing/postshimmerrenderstep.h:46` · status full

RTTI `PostShimmerEffect` · TD `0x143a73518` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CScreenEffectBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `float` | `m_fBlendMin` | param m_fBlendingMin if > 0 |
| +0x54 | `float` | `m_fBlendMax` | param m_fBlendingMax if < 1 |
| +0x58 | `NiPoint2` | `m_kMove` | param moveX/moveY |
| +0x60 | `CString` | `m_strTexture` |  |
| +0x68 | `double` | `m_dStart` | m_dStartTime at start |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140c8fc40` | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140c8fdf0` | `virtual bool vfunc_2()` |
| 4 | own | `vfunc_4` | `0x140c8fe90` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140c902e0` | `virtual int vfunc_5()` |
| 6 | own | `vfunc_6` | `0x140c8fed0` | `virtual bool vfunc_6(bool b)` |
| 7 | own | `vfunc_7` | `0x140c90040` | `virtual void vfunc_7(int nState,`<br>`float fAlpha)` |

### Vftable `0x142e146b0` · subobject +0x0 · 8 slots

COL `0x14326a988` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c90260` | `PostShimmerEffect::~PostShimmerEffect` | - |
| 1 | `0x140c8fc40` | `PostShimmerEffect::vfunc_1` | yes |
| 2 | `0x140c8fdf0` | `PostShimmerEffect::vfunc_2` | yes |
| 3 | `0x140dbd9c0` | `CScreenEffectBase::vfunc_3` | yes |
| 4 | `0x140c8fe90` | `PostShimmerEffect::vfunc_4` | yes |
| 5 | `0x140c902e0` | `PostShimmerEffect::vfunc_5` | yes |
| 6 | `0x140c8fed0` | `PostShimmerEffect::vfunc_6` | yes |
| 7 | `0x140c90040` | `PostShimmerEffect::vfunc_7` | yes |

Vftable symbol(s): `??_7PostShimmerEffect@@6B@`

## PostShimmerEffectParam

**class** · size 0x78 (pin) · bases `CPostEffectParam` (source) · vftable `0x142e14668` · source `src/ms2/client/ms2/postprocessing/postshimmerrenderstep.h:28` · status full

RTTI `PostShimmerEffectParam` · TD `0x143a734c0` · 1 RTTI vftables, 8 slots · 8 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPostEffectParam` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `float` | `m_fBlendingMin` | "blendingMin" (percent) |
| +0x64 | `float` | `m_fBlendingMax` | "blendingMax" = 1 |
| +0x68 | `float` | `m_fMoveX` | "moveX" (uv scroll speed) |
| +0x6c | `float` | `m_fMoveY` | "moveY" |
| +0x70 | `CString` | `m_strTexture` | "texture" = "shimmer.tga" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140c8fa20` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142e14668` · subobject +0x0 · 8 slots

COL `0x14326a898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c902a0` | `PostShimmerEffectParam::`<br>`~PostShimmerEffectParam` | - |
| 1 | `0x140c8fa20` | `PostShimmerEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x140dbce60` | `CPostEffectParam::vfunc_6` | yes |
| 7 | `0x140dbcf00` | `CPostEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7PostShimmerEffectParam@@6B@`

## PostShimmerRenderStep

**class** · size 0xa0 (pin) · bases `PostProcessEffect` (source) · vftable `0x142e14490` · source `src/ms2/client/ms2/postprocessing/postshimmerrenderstep.h:12` · status full

RTTI `PostShimmerRenderStep` · TD `0x143a73410` · 1 RTTI vftables, 23 slots · 23 recovered slots · flags: offsets-incomplete, rtti-vftables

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
| static | `const NiRTTI` | `ms_RTTI` | ("PostShimmerRenderStep") |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PostShimmerRenderStep` | `0x140c8f060` | `virtual`<br>`~PostShimmerRenderStep(`<br>`)` |
| 2 | own | `GetRTTI` | `0x140c8f870` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x140c8f900` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x140c8f890` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x140c8f090` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |
| 16 | own | `vfunc_16` | `0x140c8f5a0` | `virtual void vfunc_16(`<br>`)` |

### Vftable `0x142e14490` · subobject +0x0 · 23 slots

COL `0x14326a6a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c8f6a0` | `PostShimmerRenderStep::`<br>`~PostShimmerRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140c8f870` | `PostShimmerRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::`<br>`SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::`<br>`GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x140c8f900` | `PostShimmerRenderStep::vfunc_13` | yes |
| 14 | `0x140c8f890` | `PostShimmerRenderStep::vfunc_14` | yes |
| 15 | `0x140c8f090` | `PostShimmerRenderStep::vfunc_15` | yes |
| 16 | `0x140c8f5a0` | `PostShimmerRenderStep::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7PostShimmerRenderStep@@6B@`

## PullObjectWeaponAction

**class** · size 0x38 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0648` · source `src/ms2/client/ms2/actionkeyobject.h:272` · status full

RTTI `PullObjectWeaponAction` · TD `0x143a68428` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<Cube>` | `m_spCube` |  |
| +0x28 | `MS2Ptr<Cube>` | `m_spCube28` |  |

### Vftable `0x142db0648` · subobject +0x0 · 13 slots

COL `0x143253380` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966340` | `PullObjectWeaponAction::`<br>`~PullObjectWeaponAction` | - |
| 1 | `0x14095a4b0` | `PullObjectWeaponAction::vfunc_1` | - |
| 2 | `0x14095a730` | `PullObjectWeaponAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095a920` | `PullObjectWeaponAction::vfunc_5` | - |
| 6 | `0x14095a940` | `PullObjectWeaponAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x14095a980` | `PullObjectWeaponAction::vfunc_12` | - |

Vftable symbol(s): `??_7PullObjectWeaponAction@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mouseinteract.cpp:40`

## PutDownLiftableAction

**class** · size 0x18 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db06b8` · source `src/ms2/client/ms2/actionkeyobject.h:289` · status full

RTTI `PutDownLiftableAction` · TD `0x143a68458` · 1 RTTI vftables, 13 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db06b8` · subobject +0x0 · 13 slots

COL `0x143253408` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966380` | `PutDownLiftableAction::`<br>`~PutDownLiftableAction` | - |
| 1 | `0x14095aa70` | `PutDownLiftableAction::vfunc_1` | - |
| 2 | `0x14095ad50` | `PutDownLiftableAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095adb0` | `PutDownLiftableAction::vfunc_5` | - |
| 6 | `0x14095add0` | `PutDownLiftableAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7PutDownLiftableAction@@6B@`

## QuestNavigation::InteractNavigationEntity

**class** · size 0x40 (pin) · bases `NavigationEntity` (source) · namespace `QuestNavigation` · vftable `0x142e561e8` · source `src/ms2/client/ms2/uiquestnavigation.h:93` · status partial

RTTI `InteractNavigationEntity` · TD `0x143a7b618` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `QuestNavigation::`<br>`NavigationEntity` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` | interact object id |
| +0x38 | `CStringA` | `m_38` | interact object name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~InteractNavigationEntity` | `0x140e791f0` | `virtual`<br>`~InteractNavigationEntity(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140e79230` | `virtual CString`<br>`vfunc_1()` |
| 5 | own | `vfunc_5` | `0x140e79280` | `virtual int vfunc_5(`<br>`const TraceResult*`<br>`pResult)` |
| 6 | own | `vfunc_6` | `0x140e79450` | `virtual int vfunc_6(`<br>`const TraceContext*`<br>`pContext)` |
| 7 | own | `vfunc_7` | `0x140e79590` | `virtual Vector3`<br>`vfunc_7()` |

### Vftable `0x142e561e8` · subobject +0x0 · 9 slots

COL `0x14327a4e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7c2f0` | `InteractNavigationEntity::QuestNavigation:`<br>`:~QuestNavigation` | - |
| 1 | `0x140e79230` | `QuestNavigation::InteractNavigationEntity:`<br>`:vfunc_1` | yes |
| 2 | `0x140e7c790` | `QuestNavigation::InteractNavigationEntity:`<br>`:vfunc_2` | - |
| 3 | `0x140e786a0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_3` | yes |
| 4 | `0x140e78870` | `QuestNavigation::NavigationEntity::`<br>`vfunc_4` | yes |
| 5 | `0x140e79280` | `QuestNavigation::InteractNavigationEntity:`<br>`:vfunc_5` | yes |
| 6 | `0x140e79450` | `QuestNavigation::InteractNavigationEntity:`<br>`:vfunc_6` | yes |
| 7 | `0x140e79590` | `QuestNavigation::InteractNavigationEntity:`<br>`:vfunc_7` | yes |
| 8 | `0x140e78a40` | `QuestNavigation::NavigationEntity::`<br>`vfunc_8` | yes |

Vftable symbol(s): `??_7InteractNavigationEntity@QuestNavigation@@6B@`

## QuestNavigation::LiftableNavigationEntity

**class** · size 0x40 (pin) · bases `NavigationEntity` (source) · namespace `QuestNavigation` · vftable `0x142e56238` · source `src/ms2/client/ms2/uiquestnavigation.h:110` · status partial

RTTI `LiftableNavigationEntity` · TD `0x143a7b658` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `QuestNavigation::`<br>`NavigationEntity` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned` | `m_30` | liftable id |
| +0x38 | `CStringA` | `m_38` | liftable name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LiftableNavigationEntity` | `0x140e79720` | `virtual`<br>`~LiftableNavigationEntity(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140e79760` | `virtual CString`<br>`vfunc_1()` |
| 5 | own | `vfunc_5` | `0x140e797b0` | `virtual int vfunc_5(`<br>`const TraceResult*`<br>`pResult)` |
| 6 | own | `vfunc_6` | `0x140e799b0` | `virtual int vfunc_6(`<br>`const TraceContext*`<br>`pContext)` |
| 7 | own | `vfunc_7` | `0x140e79b20` | `virtual Vector3`<br>`vfunc_7()` |

### Vftable `0x142e56238` · subobject +0x0 · 9 slots

COL `0x14327a568` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7c330` | `LiftableNavigationEntity::QuestNavigation:`<br>`:~QuestNavigation` | - |
| 1 | `0x140e79760` | `QuestNavigation::LiftableNavigationEntity:`<br>`:vfunc_1` | yes |
| 2 | `0x140e7c7d0` | `QuestNavigation::LiftableNavigationEntity:`<br>`:vfunc_2` | - |
| 3 | `0x140e786a0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_3` | yes |
| 4 | `0x140e78870` | `QuestNavigation::NavigationEntity::`<br>`vfunc_4` | yes |
| 5 | `0x140e797b0` | `QuestNavigation::LiftableNavigationEntity:`<br>`:vfunc_5` | yes |
| 6 | `0x140e799b0` | `QuestNavigation::LiftableNavigationEntity:`<br>`:vfunc_6` | yes |
| 7 | `0x140e79b20` | `QuestNavigation::LiftableNavigationEntity:`<br>`:vfunc_7` | yes |
| 8 | `0x140e78a40` | `QuestNavigation::NavigationEntity::`<br>`vfunc_8` | yes |

Vftable symbol(s): `??_7LiftableNavigationEntity@QuestNavigation@@6B@`

## QuestNavigation::NavigationEntity

**class** · size 0x30 (pin) · bases `CPtred` (source) · namespace `QuestNavigation` · vftable `0x142e560e0` · source `src/ms2/client/ms2/uiquestnavigation.h:36` · status full

RTTI `NavigationEntity::NavigationEntity::QuestNavigation` · TD `0x143a7b560` · 1 RTTI vftables, 9 slots · 9 recovered slots · flags: rtti-vftables

> // NavigationEntity: RTTI .?AVNavigationEntity@NavigationEntity@QuestNavigation@@ family, a CPtred with an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_18` | shown |
| +0x1c | `float` | `m_1c` | alpha |
| +0x20 | `MS2Ptr<ASGameEntity>` | `m_20` | the marker clip |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NavigationEntity` | `0x140e78640` | `virtual`<br>`~NavigationEntity()` |
| 3 | own | `vfunc_3` | `0x140e786a0` | `virtual int vfunc_3(`<br>`AScript* pParent)` |
| 4 | own | `vfunc_4` | `0x140e78870` | `virtual void vfunc_4(`<br>`const TraceResult*`<br>`pResult)` |
| 5 | own | `vfunc_5` | `0x140e789d0` | `virtual int vfunc_5(`<br>`const TraceResult*`<br>`pResult)` |
| 6 | own | `vfunc_6` | `0x140e789f0` | `virtual int vfunc_6(`<br>`const TraceContext*`<br>`pContext)` |
| 7 | own | `vfunc_7` | `0x140e78a10` | `virtual Vector3 vfunc_7(`<br>`)` |
| 8 | own | `vfunc_8` | `0x140e78a40` | `virtual float vfunc_8()` |

### Vftable `0x142e560e0` · subobject +0x0 · 9 slots

COL `0x14327a350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7c370` | `NavigationEntity::QuestNavigation::`<br>`~QuestNavigation` | - |
| 1 | `0x140e7c910` | `QuestNavigation::NavigationEntity::`<br>`vfunc_1` | - |
| 2 | `0x140e7c810` | `QuestNavigation::NavigationEntity::`<br>`vfunc_2` | - |
| 3 | `0x140e786a0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_3` | yes |
| 4 | `0x140e78870` | `QuestNavigation::NavigationEntity::`<br>`vfunc_4` | yes |
| 5 | `0x140e789d0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_5` | yes |
| 6 | `0x140e789f0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_6` | yes |
| 7 | `0x140e78a10` | `QuestNavigation::NavigationEntity::`<br>`vfunc_7` | yes |
| 8 | `0x140e78a40` | `QuestNavigation::NavigationEntity::`<br>`vfunc_8` | yes |

Vftable symbol(s): `??_7NavigationEntity@QuestNavigation@@6B@`

## QuestNavigation::NpcNavigationEntity

**class** · size 0x38 (pin) · bases `NavigationEntity` (source) · namespace `QuestNavigation` · vftable `0x142e56190` · source `src/ms2/client/ms2/uiquestnavigation.h:75` · status partial

RTTI `NpcNavigationEntity` · TD `0x143a7b5d8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `QuestNavigation::`<br>`NavigationEntity` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `unsigned` | `m_30` | npc object id |
| +0x34 | `unsigned` | `m_34` | npc id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~NpcNavigationEntity` | `0x140e78d80` | `virtual`<br>`~NpcNavigationEntity(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140e78db0` | `virtual CString`<br>`vfunc_1()` |
| 5 | own | `vfunc_5` | `0x140e78e00` | `virtual int vfunc_5(`<br>`const TraceResult*`<br>`pResult)` |
| 6 | own | `vfunc_6` | `0x140e78f50` | `virtual int vfunc_6(`<br>`const TraceContext*`<br>`pContext)` |
| 7 | own | `vfunc_7` | `0x140e79010` | `virtual Vector3`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | `0x140e790f0` | `virtual float vfunc_8(`<br>`)` |

### Vftable `0x142e56190` · subobject +0x0 · 9 slots

COL `0x14327a458` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7c3b0` | `NpcNavigationEntity::QuestNavigation::`<br>`~QuestNavigation` | - |
| 1 | `0x140e78db0` | `QuestNavigation::NpcNavigationEntity::`<br>`vfunc_1` | yes |
| 2 | `0x140e7c850` | `QuestNavigation::NpcNavigationEntity::`<br>`vfunc_2` | - |
| 3 | `0x140e786a0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_3` | yes |
| 4 | `0x140e78870` | `QuestNavigation::NavigationEntity::`<br>`vfunc_4` | yes |
| 5 | `0x140e78e00` | `QuestNavigation::NpcNavigationEntity::`<br>`vfunc_5` | yes |
| 6 | `0x140e78f50` | `QuestNavigation::NpcNavigationEntity::`<br>`vfunc_6` | yes |
| 7 | `0x140e79010` | `QuestNavigation::NpcNavigationEntity::`<br>`vfunc_7` | yes |
| 8 | `0x140e790f0` | `QuestNavigation::NpcNavigationEntity::`<br>`vfunc_8` | yes |

Vftable symbol(s): `??_7NpcNavigationEntity@QuestNavigation@@6B@`

## QuestNavigation::PcHudNavigationEntity

**class** · size 0x30 (pin) · bases `NavigationEntity` (source) · namespace `QuestNavigation` · vftable `0x142e56130` · source `src/ms2/client/ms2/uiquestnavigation.h:59` · status partial

RTTI `PcHudNavigationEntity` · TD `0x143a7b598` · 1 RTTI vftables, 9 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `QuestNavigation::`<br>`NavigationEntity` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PcHudNavigationEntity` | `0x140e78ac0` | `virtual`<br>`~PcHudNavigationEntity(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140e78b40` | `virtual void vfunc_4(`<br>`const TraceResult*`<br>`pResult)` |
| 5 | own | `vfunc_5` | `0x140e78af0` | `virtual int vfunc_5(`<br>`const TraceResult*`<br>`pResult)` |
| 7 | own | `vfunc_7` | `0x140e78c40` | `virtual Vector3`<br>`vfunc_7()` |
| 8 | own | `vfunc_8` | `0x140e78cc0` | `virtual float vfunc_8(`<br>`)` |

### Vftable `0x142e56130` · subobject +0x0 · 9 slots

COL `0x14327a3d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7c3f0` | `PcHudNavigationEntity::QuestNavigation::`<br>`~QuestNavigation` | - |
| 1 | `0x140e7c950` | `QuestNavigation::PcHudNavigationEntity::`<br>`vfunc_1` | - |
| 2 | `0x140e7c890` | `QuestNavigation::PcHudNavigationEntity::`<br>`vfunc_2` | - |
| 3 | `0x140e786a0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_3` | yes |
| 4 | `0x140e78b40` | `QuestNavigation::PcHudNavigationEntity::`<br>`vfunc_4` | yes |
| 5 | `0x140e78af0` | `QuestNavigation::PcHudNavigationEntity::`<br>`vfunc_5` | yes |
| 6 | `0x140e789f0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_6` | yes |
| 7 | `0x140e78c40` | `QuestNavigation::PcHudNavigationEntity::`<br>`vfunc_7` | yes |
| 8 | `0x140e78cc0` | `QuestNavigation::PcHudNavigationEntity::`<br>`vfunc_8` | yes |

Vftable symbol(s): `??_7PcHudNavigationEntity@QuestNavigation@@6B@`

## QuestNavigation::PortalNavigationEntity

**class** · size 0x38 (pin) · bases `NavigationEntity` (source) · namespace `QuestNavigation` · vftable `0x142e56288` · source `src/ms2/client/ms2/uiquestnavigation.h:127` · status partial

RTTI `PortalNavigationEntity` · TD `0x143a7b698` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `QuestNavigation::`<br>`NavigationEntity` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_30` | portal id |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~PortalNavigationEntity` | `0x140e79c80` | `virtual`<br>`~PortalNavigationEntity(`<br>`)` |
| 1 | own | `vfunc_1` | `0x140e79cb0` | `virtual CString`<br>`vfunc_1()` |
| 5 | own | `vfunc_5` | `0x140e79d00` | `virtual int vfunc_5(`<br>`const TraceResult*`<br>`pResult)` |
| 7 | own | `vfunc_7` | `0x140e79e50` | `virtual Vector3`<br>`vfunc_7()` |

### Vftable `0x142e56288` · subobject +0x0 · 9 slots

COL `0x14327a5f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e7c430` | `PortalNavigationEntity::QuestNavigation::`<br>`~QuestNavigation` | - |
| 1 | `0x140e79cb0` | `QuestNavigation::PortalNavigationEntity::`<br>`vfunc_1` | yes |
| 2 | `0x140e7c8d0` | `QuestNavigation::PortalNavigationEntity::`<br>`vfunc_2` | - |
| 3 | `0x140e786a0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_3` | yes |
| 4 | `0x140e78870` | `QuestNavigation::NavigationEntity::`<br>`vfunc_4` | yes |
| 5 | `0x140e79d00` | `QuestNavigation::PortalNavigationEntity::`<br>`vfunc_5` | yes |
| 6 | `0x140e789f0` | `QuestNavigation::NavigationEntity::`<br>`vfunc_6` | yes |
| 7 | `0x140e79e50` | `QuestNavigation::PortalNavigationEntity::`<br>`vfunc_7` | yes |
| 8 | `0x140e78a40` | `QuestNavigation::NavigationEntity::`<br>`vfunc_8` | yes |

Vftable symbol(s): `??_7PortalNavigationEntity@QuestNavigation@@6B@`

## QuestUserFindAction

**class** · size 0x28 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0c10` · source `src/ms2/client/ms2/actionkeyobject.h:496` · status full

RTTI `QuestUserFindAction` · TD `0x143a68660` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_n18` |  |
| +0x20 | `int` | `m_n20` |  |

### Vftable `0x142db0c10` · subobject +0x0 · 13 slots

COL `0x143253a88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409663c0` | `QuestUserFindAction::~QuestUserFindAction` | - |
| 1 | `0x14095fe10` | `QuestUserFindAction::vfunc_1` | - |
| 2 | `0x14095ff70` | `QuestUserFindAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x140960020` | `QuestUserFindAction::vfunc_5` | - |
| 6 | `0x140960040` | `QuestUserFindAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7QuestUserFindAction@@6B@`

## RadialBlurEffect

**class** · size 0x58 (pin) · bases `CScreenEffectBase` (source) · vftable `0x142f585c0` · source `src/ms2/client/ms2/radialblureffectparam.h:21` · status partial

RTTI `RadialBlurEffect` · TD `0x143a94778` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CScreenEffectBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `float` | `m_fDistMin` |  |
| +0x54 | `float` | `m_fDistMax` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1416ec280` | `virtual void vfunc_1()` |
| 4 | own | `vfunc_4` | `0x1416ec2c0` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x1416ec450` | `virtual int vfunc_5()` |
| 7 | own | `vfunc_7` | `0x1416ec300` | `virtual void vfunc_7(int nState,`<br>`float fAlpha)` |

### Vftable `0x142f585c0` · subobject +0x0 · 8 slots

COL `0x1432b2270` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416ec3d0` | `RadialBlurEffect::~RadialBlurEffect` | - |
| 1 | `0x1416ec280` | `RadialBlurEffect::vfunc_1` | yes |
| 2 | `0x140dbd710` | `CScreenEffectBase::vfunc_2` | yes |
| 3 | `0x140dbd9c0` | `CScreenEffectBase::vfunc_3` | yes |
| 4 | `0x1416ec2c0` | `RadialBlurEffect::vfunc_4` | yes |
| 5 | `0x1416ec450` | `RadialBlurEffect::vfunc_5` | yes |
| 6 | `0x140dbdab0` | `CScreenEffectBase::vfunc_6` | yes |
| 7 | `0x1416ec300` | `RadialBlurEffect::vfunc_7` | yes |

Vftable symbol(s): `??_7RadialBlurEffect@@6B@`

## RadialBlurEffectParam

**class** · size 0x68 (pin) · bases `CPostEffectParam` (source) · vftable `0x142f58578` · source `src/ms2/client/ms2/radialblureffectparam.h:8` · status partial

RTTI `RadialBlurEffectParam` · TD `0x143a94748` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPostEffectParam` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `float` | `m_fDistMin` | "distMin" |
| +0x64 | `float` | `m_fDistMax` | "distMax" = 1 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1416ec180` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142f58578` · subobject +0x0 · 8 slots

COL `0x1432b21e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416ec410` | `RadialBlurEffectParam::`<br>`~RadialBlurEffectParam` | - |
| 1 | `0x1416ec180` | `RadialBlurEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x140dbce60` | `CPostEffectParam::vfunc_6` | yes |
| 7 | `0x140dbcf00` | `CPostEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7RadialBlurEffectParam@@6B@`

## RadialBlurRenderStep

**class** · size 0xa0 (pin) · bases `PostProcessEffect` (source) · vftable `0x142f537c0` · source `src/ms2/client/ms2/postprocessing/radialblurrenderstep.h:6` · status partial

RTTI `name` · TD `0x143a94268` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

> // RadialBlurRenderStep (RTTI name): radial blur post-process step. 0xa0 bytes (PostProcessEffect + nothing), 23 vftable slots.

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RadialBlurRenderStep` | `0x1416b9ed0` | `virtual`<br>`~RadialBlurRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416ba0e0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416ba100` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416ba0f0` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416b9f00` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |

### Vftable `0x142f537c0` · subobject +0x0 · 23 slots

COL `0x1432b1368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416ba080` | `RadialBlurRenderStep::~RadialBlurRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416ba0e0` | `RadialBlurRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::`<br>`SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::`<br>`GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x1416ba100` | `RadialBlurRenderStep::vfunc_13` | yes |
| 14 | `0x1416ba0f0` | `RadialBlurRenderStep::vfunc_14` | yes |
| 15 | `0x1416b9f00` | `RadialBlurRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7RadialBlurRenderStep@@6B@`

## RainDropOnCubeEmitter

**class** · size 0xf8 (pin) · bases `NiPSVolumeEmitter` (source) · vftable `0x142f58e40` · source `src/ms2/client/ms2/raindroponcubeemitter.h:50` · status partial

RTTI `RainDropOnCubeEmitter` · TD `0x143a947a0` · 1 RTTI vftables, 23 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiPSVolumeEmitter` | 0 | -1 | 0 | 4 | 64 | yes |
| 2 | `NiPSEmitter` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x98 | `DropList` | `m_lstDrops` | due drops, ordered by time |
| +0xa8 | `ColumnMap` | `m_mapColumns` | column key -> column key |
| +0xe8 | `unsigned int` | `m_nCenterKey` | key of the player's column |
| +0xec | `float` | `m_fCooldown` | seconds before a column rains again |
| +0xf0 | `bool` | `m_bDirty` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `ComputeVolumeInitialPos`<br>`itionAndVelocity` | `0x1416eccc0` | `virtual bool`<br>`ComputeVolumeInitialPos`<br>`itionAndVelocity(`<br>`NiQuatTransform&`<br>`kEmitterToPSys,`<br>`NiPoint3& kPosition,`<br>`NiPoint3& kVelocity)` |

### Vftable `0x142f58e40` · subobject +0x0 · 23 slots

COL `0x1432b22f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416f0df0` | `RainDropOnCubeEmitter::`<br>`~RainDropOnCubeEmitter` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416f13c0` | `RainDropOnCubeEmitter::GetRTTI` | - |
| 3 | `0x141d16f20` | `NiObject::CreateClone` | - |
| 4 | `0x141ea84b0` | `NiPSVolumeEmitter::LoadBinary` | - |
| 5 | `0x141ea84a0` | `NiPSVolumeEmitter::LinkObject` | - |
| 6 | `0x141ea8590` | `NiPSVolumeEmitter::RegisterStreamables` | - |
| 7 | `0x141ea85a0` | `NiPSVolumeEmitter::SaveBinary` | - |
| 8 | `0x141ea8450` | `NiPSVolumeEmitter::IsEqual` | - |
| 9 | `0x141ea83e0` | `NiPSVolumeEmitter::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141ea84f0` | `NiPSVolumeEmitter::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x141ea4710` | `NiPSEmitter::EmitParticles` | - |
| 19 | `0x1416f1880` | `NiPSEmitter::ResetTransformation` | - |
| 20 | `0x141ea8190` | `NiPSVolumeEmitter::`<br>`ComputeInitialPositionAndVelocity` | - |
| 21 | `0x1416f13a0` | `NiPSVolumeEmitter::GetEmitterObj` | - |
| 22 | `0x1416eccc0` | `RainDropOnCubeEmitter::`<br>`ComputeVolumeInitialPositionAndVelocity` | yes |

Vftable symbol(s): `??_7RainDropOnCubeEmitter@@6B@`

## RainDropSystem

**class** · size 0x60 (pin) · bases `NiRefObject` (source) · vftable `0x142f58f00` · source `src/ms2/client/ms2/raindroponcubeemitter.h:77` · status partial

RTTI `RainDropSystem` · TD `0x143a94820` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `NiPSParticleSystemPtr` | `m_spSystem` |  |
| +0x18 | `NiNodePtr` | `m_spNode` |  |
| +0x20 | `RainDropOnCubeEmitterPtr` | `m_spEmitter` |  |
| +0x28 | `NiPSEmitParticlesCtlrPtr` | `m_spCtlr` |  |
| +0x30 | `unsigned int` | `m_nHandle` | id of the scene<br>registration |
| +0x38 | `ATL::CAtlArray<`<br>`NiTexturePtr>` | `m_arrTexture` | the 16 rain textures |
| +0x58 | `unsigned int` | `m_nTexture` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RainDropSystem` | `0x1416ecfb0` | `virtual ~RainDropSystem(`<br>`)` |

### Vftable `0x142f58f00` · subobject +0x0 · 2 slots

COL `0x1432b2470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416f0e50` | `RainDropSystem::~RainDropSystem` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7RainDropSystem@@6B@`

## Raw

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/fielddatacli.cpp:455` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `u` |  |
| - | `CMinimap*` | `p` |  |

## RawString

**class** · size 0x48 (pin) · vftable unknown · source `src/ms2/client/ms2/rawstring.h:56` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `ATL::CAtlMap<ERawString, CStringW>` | `m_map` |  |

*Nested types:* `Entry`

## ReactorAction

**class** · size 0x20 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0b98` · source `src/ms2/client/ms2/actionkeyobject.h:474` · status partial

RTTI `ReactorAction` · TD `0x143a68638` · 1 RTTI vftables, 14 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nReactorId` |  |
| +0x1c | `int` | `m_n1c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(efd::`<br>`SmartPointer<CReactor> spReactor)` |

### Vftable `0x142db0b98` · subobject +0x0 · 14 slots

COL `0x143253a00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966400` | `ReactorAction::~ReactorAction` | - |
| 1 | `0x14095f130` | `ReactorAction::vfunc_1` | - |
| 2 | `0x14095f2f0` | `ReactorAction::vfunc_2` | - |
| 3 | `0x14095faf0` | `ReactorAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095f850` | `ReactorAction::vfunc_5` | - |
| 6 | `0x14095f870` | `ReactorAction::vfunc_6` | - |
| 7 | `0x14095faa0` | `ReactorAction::vfunc_7` | - |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x14095fb80` | `ReactorAction::vfunc_12` | - |
| 13 | `0x14095fc40` | `ReactorAction::vfunc_13` | yes |

Vftable symbol(s): `??_7ReactorAction@@6B@`

## RegistUgcAction

**class** · size 0x20 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db05d8` · source `src/ms2/client/ms2/actionkeyobject.h:254` · status full

RTTI `RegistUgcAction` · TD `0x143a68400` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<egf::Entity>` | `m_spEntity` |  |

### Vftable `0x142db05d8` · subobject +0x0 · 13 slots

COL `0x1432532f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966440` | `RegistUgcAction::~RegistUgcAction` | - |
| 1 | `0x1409598c0` | `RegistUgcAction::vfunc_1` | - |
| 2 | `0x1409599f0` | `RegistUgcAction::vfunc_2` | - |
| 3 | `0x140959a70` | `RegistUgcAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x140959ac0` | `RegistUgcAction::vfunc_5` | - |
| 6 | `0x140959ae0` | `RegistUgcAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7RegistUgcAction@@6B@`

## ReleasePCAction

**class** · size 0x20 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db08e8` · source `src/ms2/client/ms2/actionkeyobject.h:373` · status full

RTTI `ReleasePCAction` · TD `0x143a68530` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `float` | `m_f1c` |  |

### Vftable `0x142db08e8` · subobject +0x0 · 13 slots

COL `0x1432536b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966480` | `ReleasePCAction::~ReleasePCAction` | - |
| 1 | `0x14095cbd0` | `ReleasePCAction::vfunc_1` | - |
| 2 | `0x14095cde0` | `ReleasePCAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095cea0` | `ReleasePCAction::vfunc_5` | - |
| 6 | `0x14095ceb0` | `ReleasePCAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x14095cf70` | `ReleasePCAction::vfunc_10` | - |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7ReleasePCAction@@6B@`

## RenderedTextureRenderClick

**class** · size 0xf8 (pin) · bases `NiViewRenderClick` (source) · vftable `0x142f595a0` · source `src/ms2/client/ms2/renderedtexturerenderclick.h:12` · status partial

RTTI `RenderedTextureRenderClick` · TD `0x143a948d0` · 1 RTTI vftables, 17 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiViewRenderClick` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NiRenderClick` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `unsigned` | `m_uiWidth` |  |
| +0xd4 | `unsigned` | `m_uiHeight` |  |
| +0xd8 | `efd::SmartPointer<Ni3DRenderView>` | `m_spView` |  |
| +0xe0 | `efd::SmartPointer<NiRenderedTexture>` | `m_spTexture` |  |
| +0xe8 | `efd::SmartPointer<NiRenderTargetGroup>` | `m_spTarget` |  |
| +0xf0 | `int` | `m_iEventId` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RenderedTextureRenderClick` | `0x1416f9070` | `virtual`<br>`~RenderedTextureRenderClick(`<br>`)` |
| 1 | own | `PerformRendering` | `0x1416f9d40` | `virtual void`<br>`PerformRendering(`<br>`unsigned int`<br>`uiFrameID)` |
| 8 | own | `vfunc_8` | `0x1416f9130` | `virtual void vfunc_8(`<br>`unsigned w, unsigned`<br>`h)` |
| 9 | own | `vfunc_9` | `0x1416f9400` | `virtual void vfunc_9(`<br>`)` |
| 10 | own | `vfunc_10` | `0x1416f94c0` | `virtual void vfunc_10(`<br>`)` |
| 11 | own | `vfunc_11` | `0x1416f9580` | `virtual void vfunc_11(`<br>`)` |
| 12 | own | `vfunc_12` | `0x1416f96d0` | `virtual void vfunc_12(`<br>`void* a)` |
| 13 | own | `vfunc_13` | `0x1416f9730` | `virtual void vfunc_13(`<br>`void* a)` |
| 14 | own | `vfunc_14` | `0x1416f9790` | `virtual void vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416f9890` | `virtual void vfunc_15(`<br>`bool bFree)` |
| 16 | own | `vfunc_16` | `0x1416f99b0` | `virtual void vfunc_16(`<br>`float x, float y)` |

### Vftable `0x142f595a0` · subobject +0x0 · 17 slots

COL `0x1432b2690` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416fa1a0` | `RenderedTextureRenderClick::`<br>`~RenderedTextureRenderClick` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141475d40` | `NiViewRenderClick::GetRTTI` | - |
| 3 | `0x141d2b3e0` | `NiViewRenderClick::GetNumObjectsDrawn` | - |
| 4 | `0x141d2b3d0` | `NiViewRenderClick::GetCullTime` | - |
| 5 | `0x141d2b3f0` | `NiViewRenderClick::GetRenderTime` | - |
| 6 | `0x141d2b600` | `NiViewRenderClick::ReleaseCaches` | - |
| 7 | `0x1416f9d40` | `RenderedTextureRenderClick::`<br>`PerformRendering` | yes |
| 8 | `0x1416f9130` | `RenderedTextureRenderClick::vfunc_8` | yes |
| 9 | `0x1416f9400` | `RenderedTextureRenderClick::vfunc_9` | yes |
| 10 | `0x1416f94c0` | `RenderedTextureRenderClick::vfunc_10` | yes |
| 11 | `0x1416f9580` | `RenderedTextureRenderClick::vfunc_11` | yes |
| 12 | `0x1416f96d0` | `RenderedTextureRenderClick::vfunc_12` | yes |
| 13 | `0x1416f9730` | `RenderedTextureRenderClick::vfunc_13` | yes |
| 14 | `0x1416f9790` | `RenderedTextureRenderClick::vfunc_14` | yes |
| 15 | `0x1416f9890` | `RenderedTextureRenderClick::vfunc_15` | yes |
| 16 | `0x1416f99b0` | `RenderedTextureRenderClick::vfunc_16` | yes |

Vftable symbol(s): `??_7RenderedTextureRenderClick@@6B@`

## ReplaceObject

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142ec0248` · source `src/ms2/client/ms2/equipment.h:40` · status partial

RTTI `ReplaceObject` · TD `0x143a84118` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // Equipment::SetEffectInfo (RTTI, 0x40), ReplaceObject (RTTI, 0x28) and NotifyChangeActiveMyCodiTab (RTTI, 0x20).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::SmartPointer<NiNode>` | `m_spNode` |  |
| +0x20 | `efd::SmartPointer<NiMesh>` | `m_spMesh` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ReplaceObject` | `0x1411f7750` | `virtual ~ReplaceObject()` |

### Vftable `0x142ec0248` · subobject +0x0 · 1 slots

COL `0x14328b888` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1411f86e0` | `ReplaceObject::~ReplaceObject` | yes |

Vftable symbol(s): `??_7ReplaceObject@@6B@`

## ReverbData

**struct** · size 0x54 (pin) · vftable unknown · source `src/ms2/client/ms2/soundeventmgr.h:194` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `unsigned` | `m_nPriority` |  |
| +0x04 | `FMOD_REVERB_PROPERTIES` | `m_props` |  |

## RewardPreviewInfo

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142e386d8` · source `src/ms2/client/ms2/rewardpreviewitem.h:60` · status full

RTTI `RewardPreviewInfo` · TD `0x143a77e50` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <preview>. RTTI RewardPreviewInfo, 0x40 bytes, base CPtred, vftable 0x142e386d8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_id` | "id" |
| +0x20 | `ATL::CAtlArray<MS2Ptr<RewardPreviewItem> >` | `m_items` | <item> |

### Vftable `0x142e386d8` · subobject +0x0 · 1 slots

COL `0x143273ee0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dc6570` | `RewardPreviewInfo::~RewardPreviewInfo` | - |

Vftable symbol(s): `??_7RewardPreviewInfo@@6B@`

## RewardPreviewItem

**class** · size 0x78 (pin) · bases `CPtred` (source) · vftable `0x142e386c8` · source `src/ms2/client/ms2/rewardpreviewitem.h:31` · status full

RTTI `RewardPreviewItem` · TD `0x143a77e28` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // One <item> of a preview. RTTI RewardPreviewItem, 0x78 bytes, base CPtred, vftable 0x142e386c8.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ItemEntity` | `m_item` |  |
| +0x48 | `RewardPreviewItemTag` | `m_itemTag` | "itemTag" |
| +0x50 | `ATL::CAtlArray<`<br>`unsigned>` | `m_reqJobs` | "reqJobs" |
| +0x70 | `Unk_DcLevelRange` | `m_reqLevel` | "reqLevel" |
| +0x74 | `bool` | `m_bTradable` | (ItemAble slot 3 of the<br>drop result) |

### Vftable `0x142e386c8` · subobject +0x0 · 1 slots

COL `0x143273e60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dc65b0` | `RewardPreviewItem::~RewardPreviewItem` | - |

Vftable symbol(s): `??_7RewardPreviewItem@@6B@`

## Ridee

**class** · size 0xe00 (pin) · bases `PCBase` (source) · vftable `0x142f5b738` (base subobject) · source `src/ms2/client/ms2/ridee.h:39` · status full

RTTI `Ridee` · TD `0x143a949f8` · 2 RTTI vftables, 130 slots · 124 recovered slots · flags: vtable-base-only, rtti-vftables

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
| +0xd40 | `unsigned int` | `m_nD40` | tick of the last stamina<br>check |
| +0xd44 | `unsigned int` | `m_nD44` | tick of the last "no<br>stamina" notice |
| +0xd48 | `PCBase*` | `m_pRider` |  |
| +0xd50 | `efd::SmartPointer<`<br>`NiNode>` | `m_spD50` |  |
| +0xd58 | `efd::SmartPointer<`<br>`NiNode>` | `m_spD58` |  |
| +0xd60 | `StateRideeController` | `m_controller` |  |
| +0xdb0 | `int` | `m_nRunFx` | effect handle |
| +0xdb4 | `int` | `m_nRunFx2` | effect handle (stamina<br>run) |
| +0xdb8 | `int` | `m_nIdleFx` | effect handle |
| +0xdc0 | `RideeInterpolator*` | `m_pDC0` | interpolator driving the<br>seat node |
| +0xdc8 | `efd::SmartPointer<`<br>`NiAVObject>` | `m_spSeat` | the rider's seat node |
| +0xdd0 | `MS2SvrPtr<CRideeData>` | `m_spData` |  |
| +0xde0 | `int` | `m_nDE0` | the rider is above the<br>water line |
| +0xde8 | `NxActor*` | `m_pBox` | kinematic PhysX box |
| +0xdf0 | `Unk_IntervalTimer` | `m_timerDF0` |  |
| +0xdf8 | `bool` | `m_bDF8` | force the next state<br>record |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Ridee` | `0x141704240` | `virtual ~Ridee()` |
| 10 | own | `vfunc_10` | `0x141704750` | `virtual int vfunc_10()` |
| 12 | own | `vfunc_12` | `0x141704c80` | `virtual void vfunc_12()` |
| 21 | own | `vfunc_21` | `0x1417053a0` | `virtual void vfunc_21(efd::`<br>`Point3 kDir)` |
| 24 | own | `vfunc_24` | `0x141705270` | `virtual void vfunc_24(int n)` |
| 49 | own | `vfunc_49` | `0x141706320` | `virtual void vfunc_49()` |
| 53 | own | `vfunc_53` | `0x1417079f0` | `virtual void vfunc_53(float f)` |
| 57 | own | `vfunc_57` | `0x141705560` | `virtual int vfunc_57()` |
| 58 | own | `vfunc_58` | `0x141705220` | `virtual int vfunc_58()` |
| 67 | own | `vfunc_67` | `0x141706180` | `virtual void vfunc_67(efd::`<br>`Point3* pDir, efd::Point3*`<br>`pSide)` |
| 69 | own | `vfunc_69` | `0x141707070` | `virtual int vfunc_69()` |
| 70 | own | `vfunc_70` | `0x141705880` | `virtual Unk_PCBaseFxLib*`<br>`vfunc_70()` |
| 80 | own | `vfunc_80` | `0x1417077a0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_a58> vfunc_80()` |
| 89 | own | `vfunc_89` | `0x1417078d0` | `virtual float vfunc_89()` |
| 102 | own | `vfunc_102` | `0x141706260` | `virtual bool vfunc_102(MS2Ptr<`<br>`CSkillRecord> skill)` |
| 103 | own | `vfunc_103` | `0x141707010` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_b18> vfunc_103()` |
| 104 | own | `vfunc_104` | `0x1417061e0` | `virtual MS2Ptr<`<br>`Unk_PCBaseComp_b18> vfunc_104(`<br>`bool a, bool b, bool c)` |
| 105 | own | `vfunc_105` | `0x141705430` | `virtual void vfunc_105(efd::`<br>`Point3 kPos, void* b, void* c, int`<br>`d)` |
| 108 | own | `vfunc_108` | `0x141706fd0` | `virtual int vfunc_108()` |
| 110 | own | `vfunc_110` | `0x141705620` | `virtual void vfunc_110()` |
| 114 | own | `vfunc_114` | `0x1417065f0` | `virtual void vfunc_114(void* p)` |
| 115 | own | `vfunc_115` | `0x141706490` | `virtual float vfunc_115(float a,`<br>`float b, float c, float d, int`<br>`nFlag, int* pOut)` |
| 116 | own | `vfunc_116` | `0x1417062e0` | `virtual int vfunc_116()` |
| 119 | own | `vfunc_119` | `0x141705640` | `virtual void vfunc_119()` |
| 122 | own | `vfunc_122` | `0x141705500` | `virtual int vfunc_122(void* p)` |
| 123 | own | `vfunc_123` | `0x141705580` | `virtual const char* vfunc_123(`<br>`int n)` |

### Vftable `0x142f5b738` · subobject +0x0 · 124 slots

COL `0x1432b2938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x1417092d0` | `Ridee::TypeCast` | - |
| 5 | `0x141709280` | `Ridee::TypeCast` | - |
| 6 | `0x141708af0` | `Ridee::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x141708a30` | `Ridee::~Ridee` | yes |
| 9 | `0x14166b470` | `PCBase::vfunc_9` | yes |
| 10 | `0x141704750` | `Ridee::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x141704c80` | `Ridee::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14166b880` | `PCBase::vfunc_14` | yes |
| 15 | `0x14166b990` | `PCBase::vfunc_15` | yes |
| 16 | `0x14166b9e0` | `PCBase::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14166bbe0` | `PCBase::vfunc_18` | yes |
| 19 | `0x14166bb10` | `PCBase::vfunc_19` | yes |
| 20 | `0x14166bc50` | `PCBase::vfunc_20` | yes |
| 21 | `0x1417053a0` | `Ridee::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14166c5b0` | `PCBase::vfunc_23` | yes |
| 24 | `0x141705270` | `Ridee::vfunc_24` | yes |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14166bd70` | `PCBase::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14166bdd0` | `PCBase::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14166bcc0` | `PCBase::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x141706320` | `Ridee::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14166c640` | `PCBase::vfunc_52` | yes |
| 53 | `0x1417079f0` | `Ridee::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |
| 57 | `0x141705560` | `Ridee::vfunc_57` | yes |
| 58 | `0x141705220` | `Ridee::vfunc_58` | yes |
| 59 | `0x14166c800` | `PCBase::vfunc_59` | yes |
| 60 | `0x14166c9b0` | `PCBase::vfunc_60` | yes |
| 61 | `0x14166ca00` | `PCBase::vfunc_61` | yes |
| 62 | `0x14166ca10` | `PCBase::vfunc_62` | yes |
| 63 | `0x14166ce00` | `PCBase::vfunc_63` | yes |
| 64 | `0x14166cec0` | `PCBase::vfunc_64` | yes |
| 65 | `0x14166ced0` | `PCBase::vfunc_65` | yes |
| 66 | `0x14166cef0` | `PCBase::vfunc_66` | yes |
| 67 | `0x141706180` | `Ridee::vfunc_67` | yes |
| 68 | `0x14166e100` | `PCBase::vfunc_68` | yes |
| 69 | `0x141707070` | `Ridee::vfunc_69` | yes |
| 70 | `0x141705880` | `Ridee::vfunc_70` | yes |
| 71 | `0x14166fa30` | `PCBase::vfunc_71` | yes |
| 72 | `0x14166fa60` | `PCBase::vfunc_72` | yes |
| 73 | `0x14166fa70` | `PCBase::vfunc_73` | yes |
| 74 | `0x14166fbf0` | `PCBase::vfunc_74` | yes |
| 75 | `0x14166fc70` | `PCBase::vfunc_75` | yes |
| 76 | `0x14166fcf0` | `PCBase::vfunc_76` | yes |
| 77 | `0x14166fd50` | `PCBase::vfunc_77` | yes |
| 78 | `0x14166fda0` | `PCBase::vfunc_78` | yes |
| 79 | `0x14166fdb0` | `PCBase::vfunc_79` | yes |
| 80 | `0x1417077a0` | `Ridee::vfunc_80` | yes |
| 81 | `0x14166fe20` | `PCBase::vfunc_81` | yes |
| 82 | `0x14166fe60` | `PCBase::vfunc_82` | yes |
| 83 | `0x14166fea0` | `PCBase::vfunc_83` | yes |
| 84 | `0x14166fee0` | `PCBase::vfunc_84` | yes |
| 85 | `0x14166ff20` | `PCBase::vfunc_85` | yes |
| 86 | `0x14166ff60` | `PCBase::vfunc_86` | yes |
| 87 | `0x14166ffa0` | `PCBase::vfunc_87` | yes |
| 88 | `0x14166ffe0` | `PCBase::vfunc_88` | yes |
| 89 | `0x1417078d0` | `Ridee::vfunc_89` | yes |
| 90 | `0x141670a90` | `PCBase::vfunc_90` | yes |
| 91 | `0x141670cd0` | `PCBase::vfunc_91` | yes |
| 92 | `0x141670d10` | `PCBase::vfunc_92` | yes |
| 93 | `0x141671130` | `PCBase::vfunc_93` | yes |
| 94 | `0x141671380` | `PCBase::vfunc_94` | yes |
| 95 | `0x141671620` | `PCBase::vfunc_95` | yes |
| 96 | `0x141671680` | `PCBase::vfunc_96` | yes |
| 97 | `0x141671720` | `PCBase::vfunc_97` | yes |
| 98 | `0x1416718d0` | `PCBase::vfunc_98` | yes |
| 99 | `0x141671b70` | `PCBase::vfunc_99` | yes |
| 100 | `0x141672910` | `PCBase::vfunc_100` | yes |
| 101 | `0x141672de0` | `PCBase::vfunc_101` | yes |
| 102 | `0x141706260` | `Ridee::vfunc_102` | yes |
| 103 | `0x141707010` | `Ridee::vfunc_103` | yes |
| 104 | `0x1417061e0` | `Ridee::vfunc_104` | yes |
| 105 | `0x141705430` | `Ridee::vfunc_105` | yes |
| 106 | `0x141674750` | `PCBase::vfunc_106` | yes |
| 107 | `0x141674020` | `PCBase::vfunc_107` | yes |
| 108 | `0x141706fd0` | `Ridee::vfunc_108` | yes |
| 109 | `0x141674c00` | `PCBase::vfunc_109` | yes |
| 110 | `0x141705620` | `Ridee::vfunc_110` | yes |
| 111 | `0x141674c60` | `PCBase::vfunc_111` | yes |
| 112 | `0x141674d80` | `PCBase::vfunc_112` | yes |
| 113 | `0x141674ec0` | `PCBase::vfunc_113` | yes |
| 114 | `0x1417065f0` | `Ridee::vfunc_114` | yes |
| 115 | `0x141706490` | `Ridee::vfunc_115` | yes |
| 116 | `0x1417062e0` | `Ridee::vfunc_116` | yes |
| 117 | `0x1416752a0` | `PCBase::vfunc_117` | yes |
| 118 | `0x1416752f0` | `PCBase::vfunc_118` | yes |
| 119 | `0x141705640` | `Ridee::vfunc_119` | yes |
| 120 | `0x141676b90` | `PCBase::vfunc_120` | yes |
| 121 | `0x1416773f0` | `PCBase::vfunc_121` | yes |
| 122 | `0x141705500` | `Ridee::vfunc_122` | yes |
| 123 | `0x141705580` | `Ridee::vfunc_123` | yes |

### Vftable `0x142f5bb20` · subobject +0x8 · 6 slots

COL `0x1432b29d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141708a18` | `Ridee::~Ridee` | yes |
| 1 | `0x14166bec0` | `PCBase::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14166bf40` | `PCBase::TextKeyEvent` | yes |
| 5 | `0x14166c550` | `PCBase::EndOfSequence` | yes |

Vftable symbol(s): `??_7Ridee@@6BIBase@efd@@@`, `??_7Ridee@@6BCallbackObject@NiActorManager@@@`

*Other unit-local views:* `src/ms2/client/ms2/uiexpbar.cpp:61`, `src/ms2/client/ms2/uihpbar.cpp:72`, `src/ms2/client/ms2/uimainplayerinfo.cpp:188`, `src/ms2/client/ms2/uinametag.cpp:153`, `src/ms2/unnamed/unit_140ba6b20_uiadventurelevelexpbar.cpp:76`

## RideeInterpolator

**class** · size 0x58 (pin) · bases `NiTransformInterpolator` (source) · vftable `0x142e9d6c8` · source `src/ms2/client/ms2/rideeinterpolator.h:8` · status partial

RTTI `RideeInterpolator` · TD `0x143a81080` · 1 RTTI vftables, 42 slots · flags: rtti-vftables

> // rideeinterpolator.h - RideeInterpolator (RTTI "RideeInterpolator" 0x143acce28, 0x58 bytes, NiTransformInterpolator): drives

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTransformInterpolator` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiKeyBasedInterpolator` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiInterpolator` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `int` | `m_nObjectId` |  |
| +0x54 | `bool` | `m_bAlwaysUpdate` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RideeInterpolator` | `0x141020400` | `virtual`<br>`~RideeInterpolator()` |
| 1 | own | `Update` | `0x141020430` | `virtual bool Update(`<br>`float fTime, NiObjectNET*`<br>`pkInterpTarget,`<br>`NiQuatTransform&`<br>`kValue)` |
| 2 | own | `AlwaysUpdate` | `0x141020a90` | `virtual bool`<br>`AlwaysUpdate() const` |

### Vftable `0x142e9d6c8` · subobject +0x0 · 42 slots

COL `0x143285198` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141020b60` | `RideeInterpolator::~RideeInterpolator` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141020bc0` | `RideeInterpolator::GetRTTI` | - |
| 3 | `0x141c49af0` | `NiTransformInterpolator::CreateClone` | - |
| 4 | `0x141c4a230` | `NiTransformInterpolator::LoadBinary` | - |
| 5 | `0x141c4a220` | `NiTransformInterpolator::LinkObject` | - |
| 6 | `0x141c4a2a0` | `NiTransformInterpolator::`<br>`RegisterStreamables` | - |
| 7 | `0x141c4a2f0` | `NiTransformInterpolator::SaveBinary` | - |
| 8 | `0x141c4a150` | `NiTransformInterpolator::IsEqual` | - |
| 9 | `0x141c4a0e0` | `NiTransformInterpolator::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x141020430` | `RideeInterpolator::Update` | yes |
| 19 | `0x141c490c0` | `NiInterpolator::Update` | - |
| 20 | `0x141c490d0` | `NiInterpolator::Update` | - |
| 21 | `0x141c490f0` | `NiInterpolator::Update` | - |
| 22 | `0x141c490b0` | `NiInterpolator::Update` | - |
| 23 | `0x141c49100` | `NiInterpolator::Update` | - |
| 24 | `0x141c48f90` | `NiInterpolator::IsBoolValueSupported` | - |
| 25 | `0x141c48fc0` | `NiInterpolator::IsFloatValueSupported` | - |
| 26 | `0x141c48fe0` | `NiInterpolator::IsQuaternionValueSupported` | - |
| 27 | `0x141c48fd0` | `NiInterpolator::IsPoint3ValueSupported` | - |
| 28 | `0x141c48fa0` | `NiInterpolator::IsColorAValueSupported` | - |
| 29 | `0x141c4a210` | `NiTransformInterpolator::`<br>`IsTransformValueSupported` | - |
| 30 | `0x141c497a0` | `NiTransformInterpolator::Collapse` | - |
| 31 | `0x141c49c80` | `NiTransformInterpolator::GetActiveTimeRange` | - |
| 32 | `0x141c4a140` | `NiTransformInterpolator::GuaranteeTimeRange` | - |
| 33 | `0x141c4a010` | `NiTransformInterpolator::`<br>`GetSequenceInterpolator` | - |
| 34 | `0x141020a90` | `RideeInterpolator::AlwaysUpdate` | yes |
| 35 | `0x141c49f00` | `NiTransformInterpolator::GetKeyChannelCount` | - |
| 36 | `0x141c49f40` | `NiTransformInterpolator::GetKeyCount` | - |
| 37 | `0x141c49fc0` | `NiTransformInterpolator::GetKeyType` | - |
| 38 | `0x141c49f10` | `NiTransformInterpolator::GetKeyContent` | - |
| 39 | `0x141c49ec0` | `NiTransformInterpolator::GetKeyArray` | - |
| 40 | `0x141c49f80` | `NiTransformInterpolator::GetKeyStride` | - |
| 41 | `0x141c49e30` | `NiTransformInterpolator::GetChannelPosed` | - |

Vftable symbol(s): `??_7RideeInterpolator@@6B@`

## Ring

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/holecylindercollision.cpp:129` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `NiMeshPtr*` | `pMesh` |  |
| - | `float` | `fRadius` |  |
| - | `float` | `fZ` |  |

## RoomStageDungeonCli

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142e16278` · source `src/ms2/client/ms2/roomstagedungeoncli.h:16` · status partial

RTTI `RoomStageDungeonCli` · TD `0x143a739f0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // roomstagedungeoncli.h - RoomStageDungeonCli (RTTI .?AVRoomStageDungeonCli@@): the client's state of the dungeon room it

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<DungeonRoom>` | `m_spRoom` |  |
| +0x28 | `int` | `m_nStage` |  |
| +0x2c | `bool` | `m_bFlag` |  |
| +0x30 | `std::vector<MS2Ptr<DungeonMissionCli> >` | `m_missions` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RoomStageDungeonCli` | `0x140c9cda0` | `virtual`<br>`~RoomStageDungeonCli(`<br>`)` |

### Vftable `0x142e16278` · subobject +0x0 · 1 slots

COL `0x14326b1b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c9ece0` | `RoomStageDungeonCli::~RoomStageDungeonCli` | yes |

Vftable symbol(s): `??_7RoomStageDungeonCli@@6B@`

## RoomTimerManager

**class** · size 0x38 (pin) · bases `TSingleton<RoomTimerManager>` (source) · vftable `0x142de7778` · source `src/ms2/client/ms2/roomtimermanager.h:32` · status partial

RTTI `RoomTimerManager` · TD `0x143a6e768` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // RoomTimerManager from RTTI; field and helper names inferred from packet handling.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`RoomTimerManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_type` |  |
| - | `int` | `m_offset` |  |
| +0x18 | `std::map<unsigned,int>` | `m_values` |  |
| +0x28 | `Unk_RoomPtr<UITimerBase>` | `m_timer` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~RoomTimerManager` | - | `virtual ~RoomTimerManager()` |

### Vftable `0x142de7778` · subobject +0x0 · 1 slots

COL `0x1432627a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b8d290` | `RoomTimerManager::~RoomTimerManager` | yes |

Vftable symbol(s): `??_7RoomTimerManager@@6B@`

## RootRotateInterpolator

**class** · size 0x90 (pin) · bases `NiTransformInterpolator` (source) · vftable `0x142e38790` · source `src/ms2/client/ms2/rootrotateinterpolator.h:11` · status partial

RTTI `RootRotateInterpolator` · TD `0x143a77ef8` · 1 RTTI vftables, 42 slots · flags: rtti-vftables

> // rootrotateinterpolator.h - RootRotateInterpolator (RTTI "RootRotateInterpolator" 0x143ac49a8, 0x90 bytes,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiTransformInterpolator` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiKeyBasedInterpolator` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiInterpolator` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `Unk_RrPoint3` | `m_axis` | rotation axis of the animated<br>turn |
| +0x5c | `Unk_RrPoint3` | `m_rotation` | euler offset in degrees |
| +0x68 | `Unk_RrMatrix3` | `m_matrix` |  |
| +0x8c | `bool` | `m_bAlwaysUpdate` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `Update` | `0x140dc9c80` | `virtual bool Update(float`<br>`fTime, NiObjectNET*`<br>`pkInterpTarget,`<br>`NiQuatTransform& kValue)` |
| 1 | own | `AlwaysUpdate` | `0x140dca080` | `virtual bool AlwaysUpdate()`<br>`const` |

### Vftable `0x142e38790` · subobject +0x0 · 42 slots

COL `0x143274128` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dca020` | `RootRotateInterpolator::`<br>`~RootRotateInterpolator` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140dca0a0` | `RootRotateInterpolator::GetRTTI` | - |
| 3 | `0x141c49af0` | `NiTransformInterpolator::CreateClone` | - |
| 4 | `0x141c4a230` | `NiTransformInterpolator::LoadBinary` | - |
| 5 | `0x141c4a220` | `NiTransformInterpolator::LinkObject` | - |
| 6 | `0x141c4a2a0` | `NiTransformInterpolator::`<br>`RegisterStreamables` | - |
| 7 | `0x141c4a2f0` | `NiTransformInterpolator::SaveBinary` | - |
| 8 | `0x141c4a150` | `NiTransformInterpolator::IsEqual` | - |
| 9 | `0x141c4a0e0` | `NiTransformInterpolator::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x140dc9c80` | `RootRotateInterpolator::Update` | yes |
| 19 | `0x141c490c0` | `NiInterpolator::Update` | - |
| 20 | `0x141c490d0` | `NiInterpolator::Update` | - |
| 21 | `0x141c490f0` | `NiInterpolator::Update` | - |
| 22 | `0x141c490b0` | `NiInterpolator::Update` | - |
| 23 | `0x141c49100` | `NiInterpolator::Update` | - |
| 24 | `0x141c48f90` | `NiInterpolator::IsBoolValueSupported` | - |
| 25 | `0x141c48fc0` | `NiInterpolator::IsFloatValueSupported` | - |
| 26 | `0x141c48fe0` | `NiInterpolator::IsQuaternionValueSupported` | - |
| 27 | `0x141c48fd0` | `NiInterpolator::IsPoint3ValueSupported` | - |
| 28 | `0x141c48fa0` | `NiInterpolator::IsColorAValueSupported` | - |
| 29 | `0x141c4a210` | `NiTransformInterpolator::`<br>`IsTransformValueSupported` | - |
| 30 | `0x141c497a0` | `NiTransformInterpolator::Collapse` | - |
| 31 | `0x141c49c80` | `NiTransformInterpolator::GetActiveTimeRange` | - |
| 32 | `0x141c4a140` | `NiTransformInterpolator::GuaranteeTimeRange` | - |
| 33 | `0x141c4a010` | `NiTransformInterpolator::`<br>`GetSequenceInterpolator` | - |
| 34 | `0x140dca080` | `RootRotateInterpolator::AlwaysUpdate` | yes |
| 35 | `0x141c49f00` | `NiTransformInterpolator::GetKeyChannelCount` | - |
| 36 | `0x141c49f40` | `NiTransformInterpolator::GetKeyCount` | - |
| 37 | `0x141c49fc0` | `NiTransformInterpolator::GetKeyType` | - |
| 38 | `0x141c49f10` | `NiTransformInterpolator::GetKeyContent` | - |
| 39 | `0x141c49ec0` | `NiTransformInterpolator::GetKeyArray` | - |
| 40 | `0x141c49f80` | `NiTransformInterpolator::GetKeyStride` | - |
| 41 | `0x141c49e30` | `NiTransformInterpolator::GetChannelPosed` | - |

Vftable symbol(s): `??_7RootRotateInterpolator@@6B@`

## SAInvokeEffectStat

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142db1a60` · source `src/ms2/client/ms2/additionalclilist.h:24` · status partial

RTTI `SAInvokeEffectStat` · TD `0x143a68860` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // SAInvokeEffectStat (RTTI, 0x60): the invoke effect options one skill / effect gets from the active records.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlMap<`<br>`Unk_InvokeOptionType, MS2Ptr<`<br>`InvokeEffectOption> >` | `m_18` | stat option type -> option |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SAInvokeEffectStat` | `0x140975870` | `virtual`<br>`~SAInvokeEffectStat()` |

### Vftable `0x142db1a60` · subobject +0x0 · 1 slots

COL `0x143253e98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140975d00` | `SAInvokeEffectStat::~SAInvokeEffectStat` | yes |

Vftable symbol(s): `??_7SAInvokeEffectStat@@6B@`

## SalesInfo

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142eb3920` · source `src/ms2/client/ms2/cubemapinformationservice_tail.h:29` · status partial

RTTI `names` · TD `0x143a829a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // ---- record classes held by MS2Ptr (RTTI names; only the CPtred base matters here) --------------------------------------

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nA` | (not set by the ctor) |
| +0x1c | `efd::Point3` | `m_pos` |  |
| +0x28 | `CStringW` | `m_str` |  |
| +0x30 | `void*` | `m_pTail` | (not set by the ctor) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SalesInfo` | `0x141125fe0` | `virtual ~SalesInfo() = default` |

### Vftable `0x142eb3920` · subobject +0x0 · 1 slots

COL `0x143288780` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14112d7c0` | `FUN_14112d7c0` | - |

Vftable symbol(s): `??_7SalesInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2846`

## SaleStateData

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142eb3910` · source `src/ms2/client/ms2/cubemapinformationservice_tail.h:59` · status partial

RTTI `SaleStateData` · TD `0x143a82880` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nState` |  |
| +0x20 | `void*` | `m_p` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SaleStateData` | `0x141125fc0` | `virtual ~SaleStateData()`<br>`= default` |

### Vftable `0x142eb3910` · subobject +0x0 · 1 slots

COL `0x143288660` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14112d780` | `FUN_14112d780` | - |

Vftable symbol(s): `??_7SaleStateData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2855`

## ScaleformMemFile

**class** · size 0x40 (pin) · bases `Scaleform::MemoryFile` (source) · vftable `0x142f46788` · source `src/ms2/client/ms2/ms2memfile.cpp:160` · status full

RTTI `ScaleformMemFile` · TD `0x143a92048` · 1 RTTI vftables, 20 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::`<br>`MemoryFile` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `Scaleform::File` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::File, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `Scaleform::`<br>`FileConstants` | 16 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `Unk_PayloadPtr<CFileBuffer>` | `m_buffer` | keeps the bytes alive |

### Vftable `0x142f46788` · subobject +0x0 · 20 slots

COL `0x1432ad3e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416298a0` | `ScaleformMemFile::~ScaleformMemFile` | - |
| 1 | `0x141629ae0` | `Scaleform::MemoryFile::GetFilePath` | - |
| 2 | `0x141629b10` | `Scaleform::MemoryFile::IsValid` | - |
| 3 | `0x141629b20` | `Scaleform::MemoryFile::IsWritable` | - |
| 4 | `0x141629f60` | `Scaleform::MemoryFile::Tell` | - |
| 5 | `0x141629b80` | `Scaleform::MemoryFile::LTell` | - |
| 6 | `0x141629b00` | `Scaleform::MemoryFile::GetLength` | - |
| 7 | `0x141629b30` | `Scaleform::MemoryFile::LGetLength` | - |
| 8 | `0x141629ad0` | `Scaleform::MemoryFile::GetErrorCode` | - |
| 9 | `0x141629f90` | `Scaleform::MemoryFile::Write` | - |
| 10 | `0x141629b90` | `Scaleform::MemoryFile::Read` | - |
| 11 | `0x141629f10` | `Scaleform::MemoryFile::SkipBytes` | - |
| 12 | `0x141629930` | `Scaleform::MemoryFile::BytesAvailable` | - |
| 13 | `0x141629ac0` | `Scaleform::MemoryFile::Flush` | - |
| 14 | `0x141629d00` | `Scaleform::MemoryFile::Seek` | - |
| 15 | `0x141629b40` | `Scaleform::MemoryFile::LSeek` | - |
| 16 | `0x141629d80` | `Scaleform::File::SeekToBegin` | - |
| 17 | `0x141629950` | `Scaleform::MemoryFile::ChangeSize` | - |
| 18 | `0x1416299b0` | `Scaleform::MemoryFile::CopyFromStream` | - |
| 19 | `0x141629990` | `ScaleformMemFile::Close` | - |

Vftable symbol(s): `??_7ScaleformMemFile@@6B@`

## ScreenMaskingEffect

**class** · size 0x60 (pin) · bases `CScreenEffectBase` (source) · vftable `0x142e38a48` · source `src/ms2/client/ms2/screenmaskingeffectparam.h:23` · status partial

RTTI `ScreenMaskingEffect` · TD `0x143a77f58` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CScreenEffectBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `float` | `m_fBlendMin` | param m_fBlendingMin if > 0 |
| +0x54 | `float` | `m_fBlendMax` | param m_fBlendingMax if < 1 |
| +0x58 | `CString` | `m_strTexture` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140dca2a0` | `virtual void vfunc_1()` |
| 4 | own | `vfunc_4` | `0x140dca410` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140dca740` | `virtual int vfunc_5()` |
| 6 | own | `vfunc_6` | `0x140dca470` | `virtual bool vfunc_6(bool b)` |
| 7 | own | `vfunc_7` | `0x140dca5d0` | `virtual void vfunc_7(int nState,`<br>`float fAlpha)` |

### Vftable `0x142e38a48` · subobject +0x0 · 8 slots

COL `0x143274260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dca6c0` | `ScreenMaskingEffect::~ScreenMaskingEffect` | - |
| 1 | `0x140dca2a0` | `ScreenMaskingEffect::vfunc_1` | yes |
| 2 | `0x140dbd710` | `CScreenEffectBase::vfunc_2` | yes |
| 3 | `0x140dbd9c0` | `CScreenEffectBase::vfunc_3` | yes |
| 4 | `0x140dca410` | `ScreenMaskingEffect::vfunc_4` | yes |
| 5 | `0x140dca740` | `ScreenMaskingEffect::vfunc_5` | yes |
| 6 | `0x140dca470` | `ScreenMaskingEffect::vfunc_6` | yes |
| 7 | `0x140dca5d0` | `ScreenMaskingEffect::vfunc_7` | yes |

Vftable symbol(s): `??_7ScreenMaskingEffect@@6B@`

## ScreenMaskingEffectParam

**class** · size 0x70 (pin) · bases `CPostEffectParam` (source) · vftable `0x142e38a00` · source `src/ms2/client/ms2/screenmaskingeffectparam.h:9` · status partial

RTTI `ScreenMaskingEffectParam` · TD `0x143a77f28` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPostEffectParam` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `float` | `m_fBlendingMin` | "blendingMin" |
| +0x64 | `float` | `m_fBlendingMax` | "blendingMax" = 1 |
| +0x68 | `CString` | `m_strTexture` | "texture" = "title_make_ch.tga" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140dca130` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142e38a00` · subobject +0x0 · 8 slots

COL `0x1432741d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140dca700` | `ScreenMaskingEffectParam::`<br>`~ScreenMaskingEffectParam` | - |
| 1 | `0x140dca130` | `ScreenMaskingEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x140dbce60` | `CPostEffectParam::vfunc_6` | yes |
| 7 | `0x140dbcf00` | `CPostEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7ScreenMaskingEffectParam@@6B@`

## ScreenMaskingRenderStep

**class** · size 0xa0 (pin) · bases `PostProcessEffect` (source) · vftable `0x142f53970` · source `src/ms2/client/ms2/postprocessing/screenmaskingrenderstep.h:6` · status partial

RTTI `name` · TD `0x143a94298` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

> // ScreenMaskingRenderStep (RTTI name): draws the screen-mask texture (title_make_ch.tga). 0xa0 bytes (PostProcessEffect + nothing).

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

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ScreenMaskingRenderStep` | `0x1416ba190` | `virtual`<br>`~ScreenMaskingRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416ba7c0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416ba7e0` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416ba7d0` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416ba1c0` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |
| 16 | own | `vfunc_16` | `0x1416ba5d0` | `virtual void vfunc_16(`<br>`)` |
| 22 | own | `vfunc_22` | `0x1416ba750` | `virtual void vfunc_22(`<br>`)` |

### Vftable `0x142f53970` · subobject +0x0 · 23 slots

COL `0x1432b1410` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416ba760` | `ScreenMaskingRenderStep::`<br>`~ScreenMaskingRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416ba7c0` | `ScreenMaskingRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::`<br>`SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::`<br>`GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x1416ba7e0` | `ScreenMaskingRenderStep::vfunc_13` | yes |
| 14 | `0x1416ba7d0` | `ScreenMaskingRenderStep::vfunc_14` | yes |
| 15 | `0x1416ba1c0` | `ScreenMaskingRenderStep::vfunc_15` | yes |
| 16 | `0x1416ba5d0` | `ScreenMaskingRenderStep::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x1416ba750` | `ScreenMaskingRenderStep::vfunc_22` | yes |

Vftable symbol(s): `??_7ScreenMaskingRenderStep@@6B@`

## ServiceUpdate

**class** · size unknown · bases `NiVisualTracker::GraphCallbackObject` (source) · vftable unknown · source `src/ms2/client/ms2/ms2visualtrackermanager.cpp:105` · status partial

flags: unit-local-view, size-unknown, no-fields

## SetItemEffectInfo

**class** · size 0x28 (scan) · bases `CPtred` (source) · vftable `0x142eb3940` · source `src/ms2/client/ms2/cubemapinformationservice_tail.h:39` · status partial

RTTI `SetItemEffectInfo` · TD `0x143a829e8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nEffect` |  |
| +0x20 | `CString` | `m_strName` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SetItemEffectInfo` | - | `virtual ~SetItemEffectInfo(`<br>`) = default` |

### Vftable `0x142eb3940` · subobject +0x0 · 1 slots

COL `0x143288880` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14112d8c0` | `FUN_14112d8c0` | - |

Vftable symbol(s): `??_7SetItemEffectInfo@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/cubemapinformationservice_3.cpp:2839`

## ShopBanner

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142ee8030` · source `src/ms2/client/ms2/shoptabinfo.h:82` · status partial

RTTI `ShopBanner` · TD `0x143a87400` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // The banners of a shop by name (RTTI ShopBanner, base CPtred, 0x48). The ctor / dtor live in uimeratmarketdialog.cpp.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_ShopBannerMap` | `m_banners` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ShopBanner` | `0x1413147c0` | `virtual ~ShopBanner()` |

### Vftable `0x142ee8030` · subobject +0x0 · 1 slots

COL `0x143291068` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413152b0` | `ShopBanner::~ShopBanner` | yes |

Vftable symbol(s): `??_7ShopBanner@@6B@`

## ShopBannerInfo

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142ef1528` · source `src/ms2/client/ms2/shopbannerinfo.h:18` · status partial

RTTI `ShopBannerInfo` · TD `0x143a86900` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // shopbannerinfo.h - ShopBannerInfo (RTTI .?AVShopBannerInfo@@, base CPtred; 0x40 bytes): one banner of the merat market

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringA` | `m_strImgPath` | image path (empty: the banner has no image<br>yet) |
| +0x20 | `CStringA` | `m_strName2` |  |
| +0x28 | `CStringA` | `m_strName3` |  |
| +0x30 | `CStringA` | `m_strName` |  |
| +0x38 | `int` | `m_nType` |  |
| +0x3c | `int` | `m_nKind` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ShopBannerInfo` | `0x141347bb0` | `virtual ~ShopBannerInfo(`<br>`)` |
| 1 | own | `vfunc_1` | `0x141347dd0` | `virtual void vfunc_1(`<br>`AScript* pObj)` |

### Vftable `0x142ef1528` · subobject +0x0 · 2 slots

COL `0x143292ef0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14134b040` | `ShopBannerInfo::~ShopBannerInfo` | yes |
| 1 | `0x141347dd0` | `ShopBannerInfo::vfunc_1` | yes |

Vftable symbol(s): `??_7ShopBannerInfo@@6B@`

## ShopTabInfo

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142ef14f8` · source `src/ms2/client/ms2/shoptabinfo.h:25` · status full

RTTI `ShopTabInfo` · TD `0x143a87db8` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // One tab of a shop's tab bar: the category table row and its depth in the tree (RTTI ShopTabInfo, base CPtred, 0x30).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<CShopCategoryTable::TabInfo>` | `m_spTab` |  |
| +0x28 | `int` | `m_nDepth` |  |

### Vftable `0x142ef14f8` · subobject +0x0 · 2 slots

COL `0x143292de8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14134b080` | `ShopTabInfo::~ShopTabInfo` | - |
| 1 | `0x14134c030` | `ShopTabInfo::vfunc_1` | - |

Vftable symbol(s): `??_7ShopTabInfo@@6B@`

## SkillDataTableCli

**class** · size 0x1c8 (pin) · bases `SkillDataTable`, `TSingleton<SkillDataTableCli>` (source) · vftable `0x142dd1658` (base subobject) · source `src/ms2/client/ms2/skilldatatablecli.h:20` · status partial

RTTI `SkillDataTableCli` · TD `0x143a6bf08` · 2 RTTI vftables, 2 slots · flags: vtable-base-only, rtti-vftables

> // skilldatatablecli.h - the client skill table SkillDataTableCli (RTTI .?AVSkillDataTableCli@@, 0x1c8 bytes): the

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `SkillDataTable` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `TSingleton<class`<br>`SkillDataTableCli>` | 320 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x148 | `CLockCriticalSection` | `m_csAdditional` |  |
| +0x178 | `std::unordered_map<`<br>`unsigned, MS2Ptr<`<br>`AdditionalData> >` | `m_additionals` |  |
| +0x1b8 | `std::map<unsigned,`<br>`std::set<unsigned>`<br>`>` | `m_additionalGroups` | first-level group -><br>ids |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `LoadAdditionalFile` | `0x140ab0180` | `virtual void`<br>`LoadAdditionalFile(`<br>`CString strPath)` |

### Vftable `0x142dd1658` · subobject +0x0 · 1 slots

COL `0x14325c3c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ab0180` | `SkillDataTableCli::LoadAdditionalFile` | yes |

### Vftable `0x142dd1668` · subobject +0x140 · 1 slots

COL `0x14325c4c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ab78b8` | `SkillDataTableCli::~SkillDataTableCli` | - |

Vftable symbol(s): `??_7SkillDataTableCli@@6BSkillDataTable@@@`, `??_7SkillDataTableCli@@6B?$TSingleton@VSkillDataTableCli@@@@@`

*Other unit-local views:* `src/ms2/placeholder/skilldatatablecli.h:16`

## SkillSlot

**class** · size 0x150 (pin) · bases `MS2DragSlot` (source) · vftable `0x142f61f60` (base subobject) · source `src/ms2/client/ms2/skillslot.h:22` · status full

RTTI `SkillSlot` · TD `0x143a95370` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `int` | `m_nDisabled` |  |
| +0x94 | `int` | `m_nItemCount` |  |
| +0x98 | `int` | `m_nRecharge` |  |
| +0x9c | `bool` | `m_bUsable` |  |
| +0x9d | `bool` | `m_bCooling` |  |
| +0xa0 | `CString` | `m_strIcon` |  |
| +0xa8 | `int` | `m_nSkillId` |  |
| +0xb0 | `__int64` | `m_nItemUid` |  |
| +0xb8 | `int` | `m_nItemId` |  |
| +0xbc | `int` | `m_bFixed` |  |
| +0xc0 | `ATL::CRBMap<unsigned,`<br>`int, ATL::CElementTraits<`<br>`unsigned>,`<br>`Unk_SkillSlotValueTraits>` | `m_kKeys` | slot index -> key code |
| +0xf0 | `MS2Ptr<AScript>` | `m_spRoot` |  |
| +0x100 | `MS2Ptr<AScript>` | `m_spUpdate` |  |
| +0x110 | `MS2Ptr<AScript>` | `m_spClear` |  |
| +0x120 | `MS2Ptr<AScript>` | `m_spSet` |  |
| +0x130 | `MS2Ptr<AScript>` | `m_spRecharge` |  |
| +0x140 | `MS2Ptr<AScript>` | `m_spTween` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14175e3c0` | `virtual int vfunc_0(void* p)` |
| 6 | own | `vfunc_6` | `0x14175ca40` | `virtual void vfunc_6(void* p)` |
| 8 | own | `vfunc_8` | `0x14175e9e0` | `virtual int vfunc_8(void* p)` |
| 9 | own | `vfunc_9` | `0x14175dec0` | `virtual void vfunc_9()` |
| 11 | own | `vfunc_11` | `0x14175d3f0` | `virtual int vfunc_11()` |
| 13 | own | `vfunc_13` | `0x14175cdd0` | `virtual int vfunc_13()` |
| 14 | own | `vfunc_14` | `0x14175d260` | `virtual int vfunc_14()` |
| 17 | own | `vfunc_17` | `0x14175d2b0` | `virtual int vfunc_17()` |
| 18 | own | `vfunc_18` | `0x14175d530` | `virtual int vfunc_18(void* p)` |
| 20 | own | `vfunc_20` | `0x14175ddc0` | `virtual int vfunc_20()` |
| 21 | own | `vfunc_21` | `0x14175de40` | `virtual int vfunc_21()` |
| 22 | own | `vfunc_22` | `0x14175f080` | `virtual CStringW vfunc_22()` |
| 23 | own | `vfunc_23` | `0x14175f0c0` | `virtual void vfunc_23(void* p)` |
| 24 | own | `vfunc_24` | `0x14175f180` | `virtual void vfunc_24(void* p)` |
| 25 | own | `vfunc_25` | `0x14175fbf0` | `virtual MS2Ptr<CItem> vfunc_25(`<br>`)` |

### Vftable `0x142f61f60` · subobject +0x0 · 26 slots

COL `0x1432b42a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141762550` | `SkillSlot::~SkillSlot` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141762740` | `SkillSlot::GetClassDesc` | - |
| 3 | `0x141763350` | `SkillSlot::TypeCast` | - |
| 4 | `0x1417633a0` | `SkillSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x14175ca40` | `SkillSlot::vfunc_6` | yes |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x14175e9e0` | `SkillSlot::vfunc_8` | yes |
| 9 | `0x14175dec0` | `SkillSlot::vfunc_9` | yes |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x14175d3f0` | `SkillSlot::vfunc_11` | yes |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x14175cdd0` | `SkillSlot::vfunc_13` | yes |
| 14 | `0x14175d260` | `SkillSlot::vfunc_14` | yes |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x14175d2b0` | `SkillSlot::vfunc_17` | yes |
| 18 | `0x14175d530` | `SkillSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x14175ddc0` | `SkillSlot::vfunc_20` | yes |
| 21 | `0x14175de40` | `SkillSlot::vfunc_21` | yes |
| 22 | `0x14175f080` | `SkillSlot::vfunc_22` | yes |
| 23 | `0x14175f0c0` | `SkillSlot::vfunc_23` | yes |
| 24 | `0x14175f180` | `SkillSlot::vfunc_24` | yes |
| 25 | `0x14175fbf0` | `SkillSlot::vfunc_25` | yes |

### Vftable `0x142f62038` · subobject +0x78 · 1 slots

COL `0x1432b4348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14175e3c0` | `SkillSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7SkillSlot@@6BBindData@NotifyContext@@@`, `??_7SkillSlot@@6BITooltip@@@`

## SkillSlotBag

**class** · size 0x90 (pin) · bases `DragSlotBag`, `UIUGCEventListener` (source) · vftable `0x142f62268` (base subobject) · source `src/ms2/client/ms2/skillslot.h:112` · status full

RTTI `SkillSlotBag` · TD `0x143a95390` · 2 RTTI vftables, 25 slots · 16 recovered slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `UIUGCEventListener` | 136 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SkillSlotBag` | `0x1417635a0` | `virtual ~SkillSlotBag()` |
| 2 | own | `vfunc_ugc_2` | `0x1417638f0` | `virtual void vfunc_ugc_2(`<br>`void* pUid, CString str)` |
| 16 | own | `vfunc_16` | `0x1417639b0` | `virtual DragSlot* vfunc_16(`<br>`int nIndex)` |

### Vftable `0x142f62268` · subobject +0x0 · 17 slots

COL `0x1432b4370` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141763d10` | `SkillSlotBag::~SkillSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141763d70` | `SkillSlotBag::GetClassDesc` | - |
| 3 | `0x141763de0` | `SkillSlotBag::TypeCast` | - |
| 4 | `0x141763e30` | `SkillSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x1422cd120` | `DragSlotBag::vfunc_15` | - |
| 16 | `0x1417639b0` | `SkillSlotBag::vfunc_16` | yes |

### Vftable `0x142f622f8` · subobject +0x88 · 8 slots

COL `0x1432b4438` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141763cfc` | `SkillSlotBag::~SkillSlotBag` | yes |
| 1 | `0x140bc0ab0` | `UIUGCEventListener::vfunc_ugc_1` | - |
| 2 | `0x1417638f0` | `SkillSlotBag::vfunc_ugc_2` | yes |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

Vftable symbol(s): `??_7SkillSlotBag@@6BDragSlotBag@@@`, `??_7SkillSlotBag@@6BUIUGCEventListener@@@`

## SkillTargetRecord

**class** · size 0xd8 (pin) · bases `CPtred` (source) · vftable `0x142f5faf8` · source `src/ms2/client/ms2/skillrecord.h:52` · status full

RTTI `names` · TD `0x143a94ca0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // skillrecord.h - the skill cast records of ?\skillrecord.cpp (RTTI names: SkillTargetRecord, CSkillRecord,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned long long` | `m_nTagId` |  |
| +0x20 | `unsigned long long` | `m_nTagSub` |  |
| +0x28 | `int` | `m_nCasterId` |  |
| +0x2c | `int` | `m_nOwnerId` |  |
| +0x30 | `int` | `m_nTimeMode` |  |
| +0x38 | `MS2Ptr<SkillData>` | `m_spSkill` |  |
| +0x48 | `MS2Ptr<SkillLevelData>` | `m_spLevel` |  |
| +0x58 | `int` | `m_nMotion` |  |
| +0x5c | `int` | `m_nAttack` |  |
| +0x60 | `Vector3` | `m_ptDir` |  |
| +0x70 | `Unk_SocketPtr<`<br>`SkillTargetRecord>` | `m_spLinked` | the cast this one<br>continues into |
| +0x80 | `int` | `m_n80` |  |
| +0x84 | `int` | `m_n84` |  |
| +0x88 | `int` | `m_nStartTick` |  |
| +0x8c | `int` | `m_n8c` |  |
| +0x90 | `ATL::CAtlMap<__int64,`<br>`int>` | `m_mapHit` |  |

### Vftable `0x142f5faf8` · subobject +0x0 · 1 slots

COL `0x1432b2e08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417479d0` | `Unk_MagicTag::~Unk_MagicTag` | yes |

Vftable symbol(s): `??_7SkillTargetRecord@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/scenestategame.cpp:5483`

## SnowmanPtr

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/uisnowmaneventdialog.h:10` · status partial

flags: size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unused` |  |
| - | `T*` | `m_p` |  |

## SoftParticlesMaterial

**class** · size unknown · bases `NiStandardMaterial` (source) · vftable `0x1431c68e0` · source `src/ms2/client/ms2/material/ms2materials.h:232` · status partial

RTTI `SoftParticlesMaterial` · flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `HandleViewProjectionFragment` | - | `virtual bool`<br>`HandleViewProjectionFragment(`<br>`Context& kContext, bool`<br>`bForceViewPos,`<br>`NiMaterialResource*`<br>`pkVertWorldPos,`<br>`NiMaterialResource*&`<br>`pkVertOutProjectedPos,`<br>`NiMaterialResource*` |
| 1 | own | `HandleFinalVertexOutputs` | - | `virtual bool`<br>`HandleFinalVertexOutputs(`<br>`Context& kContext,`<br>`NiStandardVertexProgramDescriptor*`<br>`pkVertDesc,`<br>`NiMaterialResource*`<br>`pkWorldPos,`<br>`NiMaterialResource*`<br>`pkWorldNormal, NiMateria` |
| 2 | own | `HandlePreLightTextureApplication` | - | `virtual bool`<br>`HandlePreLightTextureApplication(`<br>`Context& kContext,`<br>`NiStandardPixelProgramDescriptor*`<br>`pkPixelDesc,`<br>`NiMaterialResource*&`<br>`pkWorldPos,`<br>`NiMaterialResource*&`<br>`pkWorldNormal,` |

Vftable symbol(s): `??_7SoftParticlesMaterial@@6B@`

## SoftParticlesMaterialNodeLibrary

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/material/ms2materialnodelibrary.h:22` · status stub

flags: size-unknown, no-fields

## SSAORenderStep

**class** · size 0xc8 (pin) · bases `ReloadablePostProcess` (source) · vftable `0x142f53af8` · source `src/ms2/client/ms2/postprocessing/ssaorenderstep.h:6` · status partial

RTTI `name` · TD `0x143a942c8` · 1 RTTI vftables, 24 slots · flags: offsets-incomplete, rtti-vftables

> // SSAORenderStep (RTTI name): screen-space ambient occlusion post-process step. 0xc8 bytes, 24 vftable slots.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ReloadablePostProcess` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `PostProcessEffect` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 6 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| - | `efd::SmartPointer<NiTexture>` | `m_b8` | shader |
| - | `efd::SmartPointer<NiRenderedTexture>` | `m_c0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~SSAORenderStep` | `0x1416ba920` | `virtual ~SSAORenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416bacf0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 15 | own | `vfunc_15` | `0x1416ba980` | `virtual bool vfunc_15(`<br>`unsigned int a, void* b)` |
| 16 | own | `vfunc_16` | `0x1416baab0` | `virtual void vfunc_16()` |
| 23 | own | `vfunc_23` | `0x1416baaf0` | `virtual bool vfunc_23()` |

### Vftable `0x142f53af8` · subobject +0x0 · 24 slots

COL `0x1432b14b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416bac90` | `SSAORenderStep::~SSAORenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416bacf0` | `SSAORenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::`<br>`SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::`<br>`GetOutputRenderTargetGroup` | - |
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
| 15 | `0x1416ba980` | `SSAORenderStep::vfunc_15` | yes |
| 16 | `0x1416baab0` | `SSAORenderStep::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x1416a2c60` | `ReloadablePostProcess::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |
| 23 | `0x1416baaf0` | `SSAORenderStep::vfunc_23` | yes |

Vftable symbol(s): `??_7SSAORenderStep@@6B@`

## StateAutoInteraction

**class** · size 0x60 (pin) · bases `State`, `ICastingEventListener` (source) · vftable `0x142f705d0` (base subobject) · source `src/ms2/client/ms2/stateinteraction.h:81` · status partial

RTTI `StateAutoInteraction` · TD `0x143a96160` · 2 RTTI vftables, 38 slots · flags: assumed-names, vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |
| 2 | `ICastingEventListener` | 64 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `int` | `m_n48` | casting finished |
| +0x50 | `MS2Ptr<StateAutoInteractionData>` | `m_spAuto` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateAutoInteraction` | `0x1417d31d0` | `virtual`<br>`~StateAutoInteraction(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1417d4970` | `virtual int vfunc_1(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1417d3440` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417d3220` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417d33e0` | `virtual void vfunc_5(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x1417d35b0` | `virtual void vfunc_8(`<br>`double fTime)` |
| 0 | listener | `OnCastingFinished` | `0x1417d3690` | `virtual void`<br>`OnCastingFinished()` |

### Vftable `0x142f705d0` · subobject +0x0 · 36 slots

COL `0x1432b6ff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d47c0` | `StateAutoInteraction::~StateAutoInteraction` | yes |
| 1 | `0x1417d4970` | `StateAutoInteraction::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417d3440` | `StateAutoInteraction::vfunc_3` | yes |
| 4 | `0x1417d3220` | `StateAutoInteraction::vfunc_4` | yes |
| 5 | `0x1417d33e0` | `StateAutoInteraction::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417d35b0` | `StateAutoInteraction::vfunc_8` | yes |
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

### Vftable `0x142f706f8` · subobject +0x40 · 2 slots

COL `0x1432b7078` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417d3690` | `StateAutoInteraction::OnCastingFinished` | yes |
| 1 | `0x140ac3250` | `ICastingEventListener::OnCastingCancelled` | - |

Vftable symbol(s): `??_7StateAutoInteraction@@6BState@@@`, `??_7StateAutoInteraction@@6BICastingEventListener@@@`

## StateAutoInteractionData

**class** · size 0x28 (pin) · bases `StateData` (source) · vftable `0x142f6cfe0` · source `src/ms2/client/ms2/statedata.h:213` · status partial

RTTI `StateAutoInteractionData` · TD `0x143a95cc0` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `int` | `m_n20` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateAutoInteractionData` | `0x1417c1b40` | `virtual`<br>`~StateAutoInteractionData(`<br>`) = default` |

### Vftable `0x142f6cfe0` · subobject +0x0 · 3 slots

COL `0x1432b5fb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c1dc0` | `StateAutoInteractionData::`<br>`~StateAutoInteractionData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateAutoInteractionData@@6B@`

## StateBanner

**class** · size 0x50 (pin) · bases `State` (source) · vftable `0x142de31f8` · source `src/ms2/client/ms2/statebannerdata.h:33` · status partial

RTTI `StateBanner` · TD `0x143a6e310` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<StateBannerData>` | `m_spBannerData` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateBanner` | `0x140b7efb0` | `virtual ~StateBanner()` |
| 1 | own | `vfunc_1` | `0x140b7f690` | `virtual int vfunc_1()` |
| 2 | own | `vfunc_2` | `0x140b7eff0` | `virtual void vfunc_2(int n)` |
| 3 | own | `vfunc_3` | `0x140b7f1b0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x140b7f080` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140b7f150` | `virtual void vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x140b7f2c0` | `virtual void vfunc_6()` |
| 8 | own | `vfunc_8` | `0x140b7f230` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x140b7f250` | `virtual void vfunc_9(double`<br>`fTime)` |
| 27 | own | `vfunc_27` | `0x140b7f610` | `virtual MS2Ptr<StateData>`<br>`vfunc_27()` |

### Vftable `0x142de31f8` · subobject +0x0 · 36 slots

COL `0x1432624a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b7f590` | `StateBanner::~StateBanner` | yes |
| 1 | `0x140b7f690` | `StateBanner::vfunc_1` | yes |
| 2 | `0x140b7eff0` | `StateBanner::vfunc_2` | yes |
| 3 | `0x140b7f1b0` | `StateBanner::vfunc_3` | yes |
| 4 | `0x140b7f080` | `StateBanner::vfunc_4` | yes |
| 5 | `0x140b7f150` | `StateBanner::vfunc_5` | yes |
| 6 | `0x140b7f2c0` | `StateBanner::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x140b7f230` | `StateBanner::vfunc_8` | yes |
| 9 | `0x140b7f250` | `StateBanner::vfunc_9` | yes |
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
| 27 | `0x140b7f610` | `StateBanner::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateBanner@@6B@`

## StateBannerData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142de31d8` · source `src/ms2/client/ms2/statebannerdata.h:20` · status partial

RTTI `StateBannerData` · TD `0x143a6e538` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nBanner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140b7ee80` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x140b7ef00` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142de31d8` · subobject +0x0 · 3 slots

COL `0x143262418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b7f5d0` | `StateBannerData::~StateBannerData` | - |
| 1 | `0x140b7ee80` | `StateBannerData::vfunc_1` | yes |
| 2 | `0x140b7ef00` | `StateBannerData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateBannerData@@6B@`

## StateCashCall

**class** · size 0x60 (pin) · bases `State` (source) · vftable `0x142e9dce8` · source `src/ms2/client/ms2/statecashcalldata.h:38` · status partial

RTTI `StateCashCall` · TD `0x143a81168` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `unsigned int` | `m_nStart` | clock at enter |
| +0x44 | `unsigned int` | `m_nElapsed` |  |
| +0x48 | `unsigned int` | `m_nEnd` |  |
| +0x4c | `int` | `m_bSent` | the request was sent |
| +0x50 | `MS2Ptr<StateCashCallData>` | `m_spCash` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateCashCall` | `0x141022c00` | `virtual ~StateCashCall()` |
| 1 | own | `vfunc_1` | `0x141024130` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x141023110` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x141022c50` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x141022f60` | `virtual void vfunc_5(int`<br>`n)` |
| 6 | own | `vfunc_6` | `0x141023330` | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | `0x141022ee0` | `virtual void vfunc_7(int`<br>`n)` |
| 8 | own | `vfunc_8` | `0x141023230` | `virtual void vfunc_8(`<br>`double fTime)` |
| 20 | own | `vfunc_20` | `0x141024120` | `virtual int vfunc_20()` |
| 27 | own | `vfunc_27` | `0x1410240a0` | `virtual MS2Ptr<StateData>`<br>`vfunc_27()` |

### Vftable `0x142e9dce8` · subobject +0x0 · 36 slots

COL `0x143285490` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141024020` | `StateCashCall::~StateCashCall` | yes |
| 1 | `0x141024130` | `StateCashCall::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x141023110` | `StateCashCall::vfunc_3` | yes |
| 4 | `0x141022c50` | `StateCashCall::vfunc_4` | yes |
| 5 | `0x141022f60` | `StateCashCall::vfunc_5` | yes |
| 6 | `0x141023330` | `StateCashCall::vfunc_6` | yes |
| 7 | `0x141022ee0` | `StateCashCall::vfunc_7` | yes |
| 8 | `0x141023230` | `StateCashCall::vfunc_8` | yes |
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
| 20 | `0x141024120` | `StateCashCall::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1410240a0` | `StateCashCall::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateCashCall@@6B@`

## StateCashCallData

**class** · size 0x30 (pin) · bases `StateData` (source) · vftable `0x142e9dcc8` · source `src/ms2/client/ms2/statecashcalldata.h:17` · status partial

RTTI `StateCashCallData` · TD `0x143a81140` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nCallType` | 1 meso air taxi, 2/3 cash air taxi,<br>4/5/6 helicopters, bank |
| - | `int` | `m_pad_1c` |  |
| +0x20 | `__int64` | `m_nItemUid` | the cash item (0: none) |
| +0x28 | `unsigned int` | `m_nPrice` | (formatted as unsigned) |
| - | `int` | `m_pad_2c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141022aa0` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x141022b20` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142e9dcc8` · subobject +0x0 · 3 slots

COL `0x143285408` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141024060` | `StateCashCallData::~StateCashCallData` | - |
| 1 | `0x141022aa0` | `StateCashCallData::vfunc_1` | yes |
| 2 | `0x141022b20` | `StateCashCallData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateCashCallData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mypc.cpp:3359`

## StateClimb

**class** · size 0xf8 (pin) · bases `StateMoveSkill` (source) · vftable `0x142f6c520` · source `src/ms2/client/ms2/statedata.h:263` · status partial

RTTI `StateClimb` · TD `0x143a959c8` · 1 RTTI vftables, 39 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateMoveSkill` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `State` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x78 | `Timer` | `m_timerHit` |  |
| +0xb0 | `Timer` | `m_timerHang` |  |
| +0xe8 | `bool` | `m_bAltUp` | alternate up/down animation |
| +0xe9 | `bool` | `m_bAltSide` | alternate side animation |
| +0xec | `float` | `m_fSpeedV` |  |
| +0xf0 | `float` | `m_fSpeedH` |  |
| +0xf4 | `float` | `m_fF4` | 1.0 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateClimb` | `0x1417bc110` | `virtual ~StateClimb()` |
| 1 | own | `vfunc_1` | `0x1417bef30` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417bc390` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417bc180` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417bc340` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417bc470` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417bc6e0` | `virtual void vfunc_9(double`<br>`fTime)` |
| 12 | own | `TextKeyEvent` | `0x1417bc8a0` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`const NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequence* pkSeq,`<br>`floa` |
| 13 | own | `EndOfSequence` | `0x1417bc9b0` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 18 | own | `vfunc_18` | `0x1417bc170` | `virtual int vfunc_18()` |
| 36 | own | `vfunc_36` | `0x1417bee30` | `virtual int vfunc_36()` |

### Vftable `0x142f6c520` · subobject +0x0 · 39 slots

COL `0x1432b5518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417bee60` | `StateClimb::~StateClimb` | yes |
| 1 | `0x1417bef30` | `StateClimb::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417bc390` | `StateClimb::vfunc_3` | yes |
| 4 | `0x1417bc180` | `StateClimb::vfunc_4` | yes |
| 5 | `0x1417bc340` | `StateClimb::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417df280` | `StateMoveSkill::vfunc_7` | yes |
| 8 | `0x1417bc470` | `StateClimb::vfunc_8` | yes |
| 9 | `0x1417bc6e0` | `StateClimb::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417bc8a0` | `StateClimb::TextKeyEvent` | yes |
| 13 | `0x1417bc9b0` | `StateClimb::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417bef20` | `StateMoveSkill::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417bc170` | `StateClimb::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417b81f0` | `State::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417beea0` | `StateMoveSkill::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |
| 36 | `0x1417bee30` | `StateClimb::vfunc_36` | yes |
| 37 | `0x1417df4e0` | `StateMoveSkill::vfunc_37` | yes |
| 38 | `0x1417df570` | `StateMoveSkill::vfunc_38` | yes |

Vftable symbol(s): `??_7StateClimb@@6B@`

## StateCrawl

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142f6c7a8` · source `src/ms2/client/ms2/statedata.h:313` · status partial

RTTI `StateCrawl` · TD `0x143a95a18` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `bool` | `m_bCrawling` | between "begin_crawling" and "end_crawling" |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateCrawl` | `0x1417bef90` | `virtual ~StateCrawl()` |
| 1 | own | `vfunc_1` | `0x1417bf8c0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417bf080` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417befc0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417bf020` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417bf2a0` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417bf3f0` | `virtual void vfunc_9(double`<br>`fTime)` |
| 12 | own | `TextKeyEvent` | `0x1417bf760` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`const NiFixedString& kTextKey,`<br>`const NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequence* pkSeq,`<br>`floa` |
| 22 | own | `vfunc_22` | `0x1417bf7f0` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |

### Vftable `0x142f6c7a8` · subobject +0x0 · 36 slots

COL `0x1432b55f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417bf880` | `StateCrawl::~StateCrawl` | yes |
| 1 | `0x1417bf8c0` | `StateCrawl::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417bf080` | `StateCrawl::vfunc_3` | yes |
| 4 | `0x1417befc0` | `StateCrawl::vfunc_4` | yes |
| 5 | `0x1417bf020` | `StateCrawl::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417bf2a0` | `StateCrawl::vfunc_8` | yes |
| 9 | `0x1417bf3f0` | `StateCrawl::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417bf760` | `StateCrawl::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417bf7f0` | `StateCrawl::vfunc_22` | yes |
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

Vftable symbol(s): `??_7StateCrawl@@6B@`

## StateDash

**class** · size 0xa0 (pin) · bases `State` (source) · vftable `0x142f6cb48` · source `src/ms2/client/ms2/statedata.h:334` · status partial

RTTI `StateDash` · TD `0x143a95a68` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `float` | `m_fDist` | distance run so far |
| +0x44 | `efd::Point3` | `m_posLast` |  |
| +0x50 | `efd::Point3` | `m_dir` |  |
| +0x60 | `Timer` | `m_timerStop` |  |
| +0x98 | `Unk_IntervalTimer` | `m_tick` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateDash` | `0x1417bf9b0` | `virtual ~StateDash()` |
| 1 | own | `vfunc_1` | `0x1417c0a30` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417bfbd0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417bf9f0` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417bfb70` | `virtual void vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x1417c0470` | `virtual void vfunc_6()` |
| 8 | own | `vfunc_8` | `0x1417c02e0` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417c0180` | `virtual void vfunc_9(double`<br>`fTime)` |
| 11 | own | `AnimActivated` | `0x1417c0320` | `virtual void AnimActivated(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 13 | own | `EndOfSequence` | `0x1417c0400` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |

### Vftable `0x142f6cb48` · subobject +0x0 · 36 slots

COL `0x1432b5708` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c0840` | `StateDash::~StateDash` | yes |
| 1 | `0x1417c0a30` | `StateDash::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417bfbd0` | `StateDash::vfunc_3` | yes |
| 4 | `0x1417bf9f0` | `StateDash::vfunc_4` | yes |
| 5 | `0x1417bfb70` | `StateDash::vfunc_5` | yes |
| 6 | `0x1417c0470` | `StateDash::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417c02e0` | `StateDash::vfunc_8` | yes |
| 9 | `0x1417c0180` | `StateDash::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417c0320` | `StateDash::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417c0400` | `StateDash::EndOfSequence` | yes |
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

Vftable symbol(s): `??_7StateDash@@6B@`

## StateDataGrabTarget

**class** · size 0x28 (pin) · bases `StateData` (source) · vftable `0x142e9df30` · source `src/ms2/client/ms2/statedatagrabtarget.h:20` · status partial

RTTI `StateDataGrabTarget` · TD `0x143a81190` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nTarget` |  |
| +0x20 | `CString` | `m_strNode` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1410242a0` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x141024300` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142e9df30` · subobject +0x0 · 3 slots

COL `0x143285510` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141024c00` | `StateDataGrabTarget::~StateDataGrabTarget` | - |
| 1 | `0x1410242a0` | `StateDataGrabTarget::vfunc_1` | yes |
| 2 | `0x141024300` | `StateDataGrabTarget::vfunc_2` | yes |

Vftable symbol(s): `??_7StateDataGrabTarget@@6B@`

## StateDataTriggerFollowNpc

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f6db20` · source `src/ms2/client/ms2/stateemotionidle.h:45` · status partial

RTTI `StateDataTriggerFollowNpc` · TD `0x143a95db8` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nNpc` |  |
| - | `int` | `m_pad_1c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417c4a30` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417c4a60` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6db20` · subobject +0x0 · 3 slots

COL `0x1432b64d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c5480` | `StateDataTriggerFollowNpc::`<br>`~StateDataTriggerFollowNpc` | - |
| 1 | `0x1417c4a30` | `StateDataTriggerFollowNpc::vfunc_1` | yes |
| 2 | `0x1417c4a60` | `StateDataTriggerFollowNpc::vfunc_2` | yes |

Vftable symbol(s): `??_7StateDataTriggerFollowNpc@@6B@`

## StateDead

**class** · size 0x48 (pin) · bases `State` (source) · vftable `0x142f6d210` · source `src/ms2/client/ms2/statedead.h:15` · status partial

RTTI `StateDead` · TD `0x143a95cf0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_nEffect` |  |
| +0x44 | `int` | `m_n44` | (padding) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateDead` | `0x1417c2500` | `virtual ~StateDead()` |
| 1 | own | `vfunc_1` | `0x1417c3520` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417c2a40` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417c2530` | `virtual void vfunc_4(StateData*`<br>`pData)` |
| 5 | own | `vfunc_5` | `0x1417c29b0` | `virtual void vfunc_5(int n)` |
| 23 | own | `vfunc_23` | `0x1417c2ac0` | `virtual void vfunc_23()` |

### Vftable `0x142f6d210` · subobject +0x0 · 36 slots

COL `0x1432b6148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c3440` | `StateDead::~StateDead` | yes |
| 1 | `0x1417c3520` | `StateDead::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417c2a40` | `StateDead::vfunc_3` | yes |
| 4 | `0x1417c2530` | `StateDead::vfunc_4` | yes |
| 5 | `0x1417c29b0` | `StateDead::vfunc_5` | yes |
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
| 23 | `0x1417c2ac0` | `StateDead::vfunc_23` | yes |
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

Vftable symbol(s): `??_7StateDead@@6B@`

## StateDeadNPC

**class** · size 0x50 (pin) · bases `State` (source) · vftable `0x142f6d338` · source `src/ms2/client/ms2/statedead.h:33` · status partial

RTTI `StateDeadNPC` · TD `0x143a95d10` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `CString` | `m_strAnim` |  |
| +0x48 | `int` | `m_nEffect` | corpse effect handle |
| +0x4c | `int` | `m_bFinished` | the death motion has ended |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateDeadNPC` | `0x1417c2bb0` | `virtual ~StateDeadNPC()` |
| 1 | own | `vfunc_1` | `0x1417c3530` | `virtual int vfunc_1()` |
| 4 | own | `vfunc_4` | `0x1417c2c30` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417c2f50` | `virtual void vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x1417c2fa0` | `virtual void vfunc_6()` |
| 13 | own | `EndOfSequence` | `0x1417c3140` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 15 | own | `vfunc_15` | `0x1417c3500` | `virtual int vfunc_15()` |

### Vftable `0x142f6d338` · subobject +0x0 · 36 slots

COL `0x1432b61c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c3480` | `StateDeadNPC::~StateDeadNPC` | yes |
| 1 | `0x1417c3530` | `StateDeadNPC::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417b7e60` | `State::vfunc_3` | yes |
| 4 | `0x1417c2c30` | `StateDeadNPC::vfunc_4` | yes |
| 5 | `0x1417c2f50` | `StateDeadNPC::vfunc_5` | yes |
| 6 | `0x1417c2fa0` | `StateDeadNPC::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417b7fb0` | `State::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417c3140` | `StateDeadNPC::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417c3500` | `StateDeadNPC::vfunc_15` | yes |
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

Vftable symbol(s): `??_7StateDeadNPC@@6B@`

## StateDeadNPCData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f6cf60` · source `src/ms2/client/ms2/statedata.h:165` · status partial

RTTI `StateDeadNPCData` · TD `0x143a95c48` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `bool` | `m_b18` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateDeadNPCData` | `0x1417c1b60` | `virtual`<br>`~StateDeadNPCData() =`<br>`default` |

### Vftable `0x142f6cf60` · subobject +0x0 · 3 slots

COL `0x1432b5d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c1e40` | `StateDeadNPCData::~StateDeadNPCData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateDeadNPCData@@6B@`

## StateEffectData

**struct** · size 0x28 (pin) · vftable unknown · source `src/ms2/client/ms2/stateeffectmgr.h:14` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nStateType` | "stateType" (resolved through the<br>state name table) |
| +0x08 | `CString` | `m_strEffect` | "effect" |
| +0x10 | `int` | `m_nEmotionSkillId` | "emotionSkillID" |
| +0x14 | `int` | `m_nSetId` | "setID" |
| +0x18 | `int` | `m_nSkillId` | "skillID" |
| +0x1c | `short` | `m_nPad1c` |  |
| +0x20 | `int` | `m_nGender` | "gender" (2 = any) |

## StateEffectMgr

**class** · size 0x40 (pin) · bases `TSingleton<StateEffectMgr>` (source) · vftable `0x142e167b0` · source `src/ms2/client/ms2/stateeffectmgr.h:37` · status partial

RTTI `StateEffectMgr` · TD `0x143a73a20` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // RTTI StateEffectMgr, 0x40 bytes (TSingleton at +0).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`StateEffectMgr>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `EffectMap` | `m_effects` |  |
| +0x18 | `CCacheData` | `m_cache` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateEffectMgr` | `0x140c9f8a0` | `virtual ~StateEffectMgr(`<br>`)` |

### Vftable `0x142e167b0` · subobject +0x0 · 1 slots

COL `0x14326b2b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ca2a10` | `StateEffectMgr::~StateEffectMgr` | yes |

Vftable symbol(s): `??_7StateEffectMgr@@6B@`

## StateEmotion

**class** · size 0x60 (pin) · bases `State` (source) · vftable `0x142f6d8b0` · source `src/ms2/client/ms2/stateemotionidle.h:59` · status partial

RTTI `StateEmotion` · TD `0x143a95de8` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<StateEmotionData>` | `m_spData2` |  |
| +0x50 | `CString` | `m_strAnim` | emotion animation name |
| +0x58 | `CString` | `m_strLoop` | follow-up (loop) animation<br>name |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateEmotion` | `0x1417c3920` | `virtual ~StateEmotion()` |
| 1 | own | `vfunc_1` | `0x1417c5780` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417c3fe0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417c3990` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417c3cb0` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417c3e00` | `virtual void vfunc_8(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x1417c4150` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 22 | own | `vfunc_22` | `0x1417c3d30` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 27 | own | `vfunc_27` | `0x1417c5600` | `virtual MS2Ptr<StateData>`<br>`vfunc_27()` |
| 28 | own | `vfunc_28` | `0x1417c4270` | `virtual bool vfunc_28(`<br>`MS2Ptr<Unk_StateArg22> p)` |

### Vftable `0x142f6d8b0` · subobject +0x0 · 36 slots

COL `0x1432b6350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c54c0` | `StateEmotion::~StateEmotion` | yes |
| 1 | `0x1417c5780` | `StateEmotion::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417c3fe0` | `StateEmotion::vfunc_3` | yes |
| 4 | `0x1417c3990` | `StateEmotion::vfunc_4` | yes |
| 5 | `0x1417c3cb0` | `StateEmotion::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417c3e00` | `StateEmotion::vfunc_8` | yes |
| 9 | `0x1417b8070` | `State::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417c4150` | `StateEmotion::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417c3d30` | `StateEmotion::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417c5600` | `StateEmotion::vfunc_27` | yes |
| 28 | `0x1417c4270` | `StateEmotion::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateEmotion@@6B@`

## StateEmotionData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f6d890` · source `src/ms2/client/ms2/stateemotionidle.h:15` · status partial

RTTI `StateEmotionData` · TD `0x143a95d60` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nEmotion` |  |
| - | `int` | `m_pad_1c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417c3810` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417c3850` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6d890` · subobject +0x0 · 3 slots

COL `0x1432b62c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c5500` | `StateEmotionData::~StateEmotionData` | - |
| 1 | `0x1417c3810` | `StateEmotionData::vfunc_1` | yes |
| 2 | `0x1417c3850` | `StateEmotionData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateEmotionData@@6B@`

## StateEmotionIdle

**class** · size 0x98 (pin) · bases `State` (source) · vftable `0x142f6deb0` · source `src/ms2/client/ms2/stateemotionidle.h:132` · status partial

RTTI `StateEmotionIdle` · TD `0x143a95ea0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `CString` | `m_strAnim` |  |
| +0x48 | `CString` | `m_strNext` |  |
| +0x50 | `Timer` | `m_timer` |  |
| +0x88 | `MS2Ptr<StateEmotionIdleData>` | `m_spData2` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateEmotionIdle` | `0x1417c5c90` | `virtual`<br>`~StateEmotionIdle()` |
| 1 | own | `vfunc_1` | `0x1417c6d20` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417c6070` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417c5d10` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417c61a0` | `virtual void vfunc_5(`<br>`int n)` |
| 8 | own | `vfunc_8` | `0x1417c6230` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x1417c6810` | `virtual void vfunc_9(`<br>`double fTime)` |
| 13 | own | `EndOfSequence` | `0x1417c6940` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned int`<br>`eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 22 | own | `vfunc_22` | `0x1417c6990` | `virtual int vfunc_22(`<br>`MS2Ptr<Unk_StateArg22>`<br>`p)` |
| 27 | own | `vfunc_27` | `0x1417c6ca0` | `virtual MS2Ptr<`<br>`StateData> vfunc_27()` |

### Vftable `0x142f6deb0` · subobject +0x0 · 36 slots

COL `0x1432b6668` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c6c20` | `StateEmotionIdle::~StateEmotionIdle` | yes |
| 1 | `0x1417c6d20` | `StateEmotionIdle::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417c6070` | `StateEmotionIdle::vfunc_3` | yes |
| 4 | `0x1417c5d10` | `StateEmotionIdle::vfunc_4` | yes |
| 5 | `0x1417c61a0` | `StateEmotionIdle::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417c6230` | `StateEmotionIdle::vfunc_8` | yes |
| 9 | `0x1417c6810` | `StateEmotionIdle::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417c6940` | `StateEmotionIdle::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417b81b0` | `State::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x1417c6990` | `StateEmotionIdle::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x1417c6ca0` | `StateEmotionIdle::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateEmotionIdle@@6B@`

## StateEmotionIdleData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142f6de90` · source `src/ms2/client/ms2/stateemotionidle.h:30` · status partial

RTTI `StateEmotionIdleData` · TD `0x143a95e70` · 1 RTTI vftables, 3 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nEmotion` |  |
| - | `int` | `m_pad_1c` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x1417c5b70` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x1417c5bb0` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142f6de90` · subobject +0x0 · 3 slots

COL `0x1432b65e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c6c60` | `StateEmotionIdleData::~StateEmotionIdleData` | - |
| 1 | `0x1417c5b70` | `StateEmotionIdleData::vfunc_1` | yes |
| 2 | `0x1417c5bb0` | `StateEmotionIdleData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateEmotionIdleData@@6B@`

## StateFall

**class** · size 0x60 (pin) · bases `State` (source) · vftable `0x142f6e138` · source `src/ms2/client/ms2/statefall.h:23` · status partial

RTTI `StateFall` · TD `0x143a95ec8` · 1 RTTI vftables, 36 slots · flags: assumed-names, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `efd::utf8string` | `m_strAnim` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateFall` | `0x1417c6eb0` | `virtual ~StateFall()` |
| 1 | own | `vfunc_1` | `0x1417c7ab0` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417c73c0` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x1417c6ef0` | `virtual void vfunc_4(StateData*`<br>`pData)` |
| 5 | own | `vfunc_5` | `0x1417c7330` | `virtual void vfunc_5(int n)` |
| 8 | own | `vfunc_8` | `0x1417c7550` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x1417c77e0` | `virtual void vfunc_9(double`<br>`fTime)` |
| 15 | own | `vfunc_15` | `0x1417c7aa0` | `virtual int vfunc_15()` |
| 19 | own | `vfunc_19` | `0x1417c7ac0` | `virtual int vfunc_19()` |

### Vftable `0x142f6e138` · subobject +0x0 · 36 slots

COL `0x1432b66e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c7a60` | `StateFall::~StateFall` | yes |
| 1 | `0x1417c7ab0` | `StateFall::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417c73c0` | `StateFall::vfunc_3` | yes |
| 4 | `0x1417c6ef0` | `StateFall::vfunc_4` | yes |
| 5 | `0x1417c7330` | `StateFall::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417c7550` | `StateFall::vfunc_8` | yes |
| 9 | `0x1417c77e0` | `StateFall::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417b8110` | `State::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417c7aa0` | `StateFall::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x1417c7ac0` | `StateFall::vfunc_19` | yes |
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

Vftable symbol(s): `??_7StateFall@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ridee.cpp:81`

## StateFallDamage

**class** · size 0x60 (pin) · bases `State` (source) · vftable `0x142f6e330` · source `src/ms2/client/ms2/statefalldamage.h:11` · status partial

RTTI `StateFallDamage` · TD `0x143a95ee8` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `efd::utf8string` | `m_strAnim` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateFallDamage` | `0x1417c7c50` | `virtual ~StateFallDamage(`<br>`)` |
| 1 | own | `vfunc_1` | `0x1417c8230` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x1417c7fb0` | `virtual void vfunc_3(`<br>`double fTime)` |
| 4 | own | `vfunc_4` | `0x1417c7c90` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x1417c7f30` | `virtual void vfunc_5(int`<br>`n)` |
| 8 | own | `vfunc_8` | `0x1417c8030` | `virtual void vfunc_8(`<br>`double fTime)` |
| 9 | own | `vfunc_9` | `0x1417c81c0` | `virtual void vfunc_9(`<br>`double fTime)` |
| 13 | own | `EndOfSequence` | `0x1417c8150` | `virtual void`<br>`EndOfSequence(`<br>`NiActorManager*`<br>`pkManager, unsigned int`<br>`eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |

### Vftable `0x142f6e330` · subobject +0x0 · 36 slots

COL `0x1432b6768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c81f0` | `StateFallDamage::~StateFallDamage` | yes |
| 1 | `0x1417c8230` | `StateFallDamage::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x1417c7fb0` | `StateFallDamage::vfunc_3` | yes |
| 4 | `0x1417c7c90` | `StateFallDamage::vfunc_4` | yes |
| 5 | `0x1417c7f30` | `StateFallDamage::vfunc_5` | yes |
| 6 | `0x1417b7f90` | `State::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x1417c8030` | `StateFallDamage::vfunc_8` | yes |
| 9 | `0x1417c81c0` | `StateFallDamage::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x1417c8150` | `StateFallDamage::EndOfSequence` | yes |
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

Vftable symbol(s): `??_7StateFallDamage@@6B@`

## StateFallData

**class** · size 0x28 (pin) · bases `StateData` (source) · vftable `0x142f6cfa0` · source `src/ms2/client/ms2/statedata.h:188` · status partial

RTTI `StateFallData` · TD `0x143a95c98` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `efd::Point3` | `m_pos` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateFallData` | `0x1417c1b80` | `virtual ~StateFallData()`<br>`= default` |

### Vftable `0x142f6cfa0` · subobject +0x0 · 3 slots

COL `0x1432b5ea0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1417c1e80` | `StateFallData::~StateFallData` | yes |
| 1 | `0x1417c0b30` | `StateData::vfunc_1` | yes |
| 2 | `0x1417c0b50` | `StateData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateFallData@@6B@`

## StateFishing

**class** · size 0xb8 (pin) · bases `State` (source) · vftable `0x142e3bbf0` · source `src/ms2/client/ms2/statefishingdata.h:49` · status partial

RTTI `StateFishing` · TD `0x143a789c0` · 1 RTTI vftables, 36 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `State` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `MS2Ptr<StateFishingData>` | `m_spFishingData` |  |
| +0x50 | `efd::SmartPointer<NiNode>` | `m_spEffect` |  |
| +0x58 | `int` | `m_nRod` |  |
| +0x60 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0x70 | `Timer` | `m_timer` |  |
| +0xa8 | `int` | `m_nA8` |  |
| +0xac | `int` | `m_nAC` |  |
| +0xb0 | `int` | `m_nB0` |  |
| +0xb4 | `int` | `m_nEffect` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~StateFishing` | `0x140dda4f0` | `virtual ~StateFishing()` |
| 1 | own | `vfunc_1` | `0x140ddcc60` | `virtual int vfunc_1()` |
| 3 | own | `vfunc_3` | `0x140dda950` | `virtual void vfunc_3(double`<br>`fTime)` |
| 4 | own | `vfunc_4` | `0x140dda570` | `virtual void vfunc_4(`<br>`StateData* pData)` |
| 5 | own | `vfunc_5` | `0x140dda770` | `virtual void vfunc_5(int n)` |
| 6 | own | `vfunc_6` | `0x140ddb580` | `virtual void vfunc_6()` |
| 8 | own | `vfunc_8` | `0x140ddaf00` | `virtual void vfunc_8(double`<br>`fTime)` |
| 9 | own | `vfunc_9` | `0x140ddb010` | `virtual void vfunc_9(double`<br>`fTime)` |
| 13 | own | `EndOfSequence` | `0x140ddac60` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`unsigned int eSequenceID,`<br>`NiControllerSequence* pkSeq,`<br>`float fEventTime)` |
| 19 | own | `vfunc_19` | `0x140ddcc80` | `virtual int vfunc_19()` |
| 22 | own | `vfunc_22` | `0x140ddb4e0` | `virtual int vfunc_22(MS2Ptr<`<br>`Unk_StateArg22> p)` |
| 27 | own | `vfunc_27` | `0x140ddcbd0` | `virtual MS2Ptr<StateData>`<br>`vfunc_27()` |

### Vftable `0x142e3bbf0` · subobject +0x0 · 36 slots

COL `0x1432755a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ddcb10` | `StateFishing::~StateFishing` | yes |
| 1 | `0x140ddcc60` | `StateFishing::vfunc_1` | yes |
| 2 | `0x1417b7e20` | `State::vfunc_2` | yes |
| 3 | `0x140dda950` | `StateFishing::vfunc_3` | yes |
| 4 | `0x140dda570` | `StateFishing::vfunc_4` | yes |
| 5 | `0x140dda770` | `StateFishing::vfunc_5` | yes |
| 6 | `0x140ddb580` | `StateFishing::vfunc_6` | yes |
| 7 | `0x1417b7fa0` | `State::vfunc_7` | yes |
| 8 | `0x140ddaf00` | `StateFishing::vfunc_8` | yes |
| 9 | `0x140ddb010` | `StateFishing::vfunc_9` | yes |
| 10 | `0x1417b8090` | `State::vfunc_10` | yes |
| 11 | `0x1417b80d0` | `State::AnimActivated` | yes |
| 12 | `0x1417b80f0` | `State::TextKeyEvent` | yes |
| 13 | `0x140ddac60` | `StateFishing::EndOfSequence` | yes |
| 14 | `0x1417b8130` | `State::vfunc_14` | yes |
| 15 | `0x1417b8150` | `State::vfunc_15` | yes |
| 16 | `0x1417b8160` | `State::vfunc_16` | yes |
| 17 | `0x1417b8170` | `State::vfunc_17` | yes |
| 18 | `0x1417b8190` | `State::vfunc_18` | yes |
| 19 | `0x140ddcc80` | `StateFishing::vfunc_19` | yes |
| 20 | `0x1417b81d0` | `State::vfunc_20` | yes |
| 21 | `0x1417b81e0` | `State::vfunc_21` | yes |
| 22 | `0x140ddb4e0` | `StateFishing::vfunc_22` | yes |
| 23 | `0x1417b8220` | `State::vfunc_23` | yes |
| 24 | `0x1417b8230` | `State::vfunc_24` | yes |
| 25 | `0x1417b8240` | `State::vfunc_25` | yes |
| 26 | `0x1417b8280` | `State::vfunc_26` | yes |
| 27 | `0x140ddcbd0` | `StateFishing::vfunc_27` | yes |
| 28 | `0x1417b8310` | `State::vfunc_28` | yes |
| 29 | `0x1417b93b0` | `State::vfunc_29` | yes |
| 30 | `0x1417b93e0` | `State::vfunc_30` | yes |
| 31 | `0x1417b9410` | `State::vfunc_31` | yes |
| 32 | `0x140ac07a0` | `State::vfunc_32` | - |
| 33 | `0x140ac07b0` | `State::vfunc_33` | - |
| 34 | `0x1417b9420` | `State::vfunc_34` | yes |
| 35 | `0x1417b9430` | `State::vfunc_35` | yes |

Vftable symbol(s): `??_7StateFishing@@6B@`

## StateFishingData

**class** · size 0x20 (pin) · bases `StateData` (source) · vftable `0x142e3bbd0` · source `src/ms2/client/ms2/statefishingdata.h:32` · status partial

RTTI `StateFishingData` · TD `0x143a78998` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `StateData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nRod` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140dda310` | `virtual void vfunc_1(`<br>`Unk_StateDataArg* p)` |
| 2 | own | `vfunc_2` | `0x140dda390` | `virtual void vfunc_2(`<br>`Unk_StateDataArg* p)` |

### Vftable `0x142e3bbd0` · subobject +0x0 · 3 slots

COL `0x143275520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ddcb50` | `StateFishingData::~StateFishingData` | - |
| 1 | `0x140dda310` | `StateFishingData::vfunc_1` | yes |
| 2 | `0x140dda390` | `StateFishingData::vfunc_2` | yes |

Vftable symbol(s): `??_7StateFishingData@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/avatarpc.cpp:285`, `src/ms2/client/ms2/scenestategame.cpp:1090`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

