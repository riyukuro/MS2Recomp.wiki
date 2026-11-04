# SDK / third-party (RTTI only) (0-9 - C)

[Class Atlas](Class-Atlas) · [Class Atlas - sdk](Class-Atlas---sdk) · 181 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## _RTL_CRITICAL_SECTION

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `_RTL_CRITICAL_SECTION` · TD `0x143a538e8` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## _WSABUF

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `_WSABUF` · TD `0x143a621d8` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## ATL::CAtlStringMgr

**class** · size 0x30 (scan) · bases `ATL::IAtlStringMgr` (RTTI) · namespace `ATL` · vftable `0x142ea2080` · source - (RTTI only) · status rtti-only

RTTI `ATL::CAtlStringMgr` · TD `0x143a81560` · 1 RTTI vftables, 6 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ATL::IAtlStringMgr` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ea2080` · subobject +0x0 · 6 slots

COL `0x143285c50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14103c4d0` | `ATL::CAtlStringMgr::Allocate` | - |
| 1 | `0x14103cb60` | `ATL::CAtlStringMgr::Free` | - |
| 2 | `0x14103ed30` | `ATL::CAtlStringMgr::Reallocate` | - |
| 3 | `0x14103d180` | `ATL::CAtlStringMgr::GetNilString` | - |
| 4 | `0x14103c770` | `ATL::CAtlStringMgr::Clone` | - |
| 5 | `0x14103c2a0` | `CAtlStringMgr::ATL::~ATL` | - |

## ATL::CImage

**class** · size 0x50 (scan) · namespace `ATL` · vftable `0x142e2c120` · source - (RTTI only) · status rtti-only

RTTI `ATL::CImage` · TD `0x143a75f28` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x142e2c120` · subobject +0x0 · 1 slots

COL `0x14326fc10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d4c110` | `CImage::ATL::~ATL` | - |

## ATL::CWin32Heap

**class** · size 0x18 (scan) · bases `ATL::IAtlMemMgr` (RTTI) · namespace `ATL` · vftable `0x142ea2050` · source - (RTTI only) · status rtti-only

RTTI `ATL::CWin32Heap` · TD `0x143a814e8` · 1 RTTI vftables, 5 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ATL::IAtlMemMgr` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ea2050` · subobject +0x0 · 5 slots

COL `0x143285b30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14103c630` | `ATL::CWin32Heap::Allocate` | - |
| 1 | `0x14103cba0` | `ATL::CWin32Heap::Free` | - |
| 2 | `0x14103ee90` | `ATL::CWin32Heap::Reallocate` | - |
| 3 | `0x14103d2e0` | `ATL::CWin32Heap::GetSize` | - |
| 4 | `0x14103c3a0` | `CWin32Heap::ATL::~ATL` | - |

## ATL::IAtlMemMgr

**class** · size unknown · namespace `ATL` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `ATL::IAtlMemMgr` · TD `0x143a81510` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## ATL::IAtlStringMgr

**class** · size unknown · namespace `ATL` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `ATL::IAtlStringMgr` · TD `0x143a81538` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CBrush

**class** · size 0x10 (scan) · bases `CGdiObject`, `CObject` (RTTI) · vftable `0x142dd7870` · source - (RTTI only) · status rtti-only

RTTI `CBrush` · TD `0x143a6caa0` · 1 RTTI vftables, 5 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CGdiObject` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dd7870` · subobject +0x0 · 5 slots

COL `0x14325e310` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748bd4` | `FUN_142748bd4` | - |
| 1 | `0x140b051e0` | `CBrush::~CBrush` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |

## CButton

**class** · size 0xe8 (scan) · bases `CWnd`, `CCmdTarget`, `CObject` (RTTI) · vftable `0x142de9d88` · source - (RTTI only) · status rtti-only

RTTI `CButton` · TD `0x143a6eb18` · 1 RTTI vftables, 93 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142de9d88` · subobject +0x0 · 93 slots

COL `0x143262f60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748c1c` | `FUN_142748c1c` | - |
| 1 | `0x140b9c520` | `CButton::~CButton` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x1427488fe` | `FUN_1427488fe` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x142748b02` | `FUN_142748b02` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x1427489ca` | `FUN_1427489ca` | - |
| 17 | `0x142748934` | `FUN_142748934` | - |
| 18 | `0x14274893a` | `FUN_14274893a` | - |
| 19 | `0x142748940` | `FUN_142748940` | - |
| 20 | `0x142748946` | `FUN_142748946` | - |
| 21 | `0x14274894c` | `FUN_14274894c` | - |
| 22 | `0x142748958` | `FUN_142748958` | - |
| 23 | `0x14274895e` | `FUN_14274895e` | - |
| 24 | `0x14274896a` | `FUN_14274896a` | - |
| 25 | `0x142748964` | `FUN_142748964` | - |
| 26 | `0x142748970` | `FUN_142748970` | - |
| 27 | `0x142748976` | `FUN_142748976` | - |
| 28 | `0x14274897c` | `FUN_14274897c` | - |
| 29 | `0x142748988` | `FUN_142748988` | - |
| 30 | `0x14274898e` | `FUN_14274898e` | - |
| 31 | `0x14274899a` | `FUN_14274899a` | - |
| 32 | `0x1427489a0` | `FUN_1427489a0` | - |
| 33 | `0x1427489a6` | `FUN_1427489a6` | - |
| 34 | `0x1427489ac` | `FUN_1427489ac` | - |
| 35 | `0x1427489b2` | `FUN_1427489b2` | - |
| 36 | `0x1427489b8` | `FUN_1427489b8` | - |
| 37 | `0x1427489be` | `FUN_1427489be` | - |
| 38 | `0x1427489c4` | `FUN_1427489c4` | - |
| 39 | `0x1427489d0` | `FUN_1427489d0` | - |
| 40 | `0x1427489d6` | `FUN_1427489d6` | - |
| 41 | `0x1427489dc` | `FUN_1427489dc` | - |
| 42 | `0x1427489e2` | `FUN_1427489e2` | - |
| 43 | `0x1427489e8` | `FUN_1427489e8` | - |
| 44 | `0x1427489ee` | `FUN_1427489ee` | - |
| 45 | `0x1427489f4` | `FUN_1427489f4` | - |
| 46 | `0x1427489fa` | `FUN_1427489fa` | - |
| 47 | `0x142748a00` | `FUN_142748a00` | - |
| 48 | `0x142748a06` | `FUN_142748a06` | - |
| 49 | `0x142748a0c` | `FUN_142748a0c` | - |
| 50 | `0x142748a12` | `FUN_142748a12` | - |
| 51 | `0x142748a18` | `FUN_142748a18` | - |
| 52 | `0x142748a1e` | `FUN_142748a1e` | - |
| 53 | `0x142748a24` | `FUN_142748a24` | - |
| 54 | `0x142748a2a` | `FUN_142748a2a` | - |
| 55 | `0x142748a30` | `FUN_142748a30` | - |
| 56 | `0x142748a36` | `FUN_142748a36` | - |
| 57 | `0x142748a3c` | `FUN_142748a3c` | - |
| 58 | `0x142748a42` | `FUN_142748a42` | - |
| 59 | `0x142748a48` | `FUN_142748a48` | - |
| 60 | `0x142748a4e` | `FUN_142748a4e` | - |
| 61 | `0x142748a54` | `FUN_142748a54` | - |
| 62 | `0x142748a5a` | `FUN_142748a5a` | - |
| 63 | `0x142748a60` | `FUN_142748a60` | - |
| 64 | `0x142748a66` | `FUN_142748a66` | - |
| 65 | `0x142748a6c` | `FUN_142748a6c` | - |
| 66 | `0x14098a440` | `CWnd::DoDataExchange` | - |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748a72` | `FUN_142748a72` | - |
| 70 | `0x142748a78` | `FUN_142748a78` | - |
| 71 | `0x142748a7e` | `FUN_142748a7e` | - |
| 72 | `0x142748a84` | `FUN_142748a84` | - |
| 73 | `0x142748a90` | `FUN_142748a90` | - |
| 74 | `0x142748a96` | `FUN_142748a96` | - |
| 75 | `0x142748c34` | `FUN_142748c34` | - |
| 76 | `0x142748aa2` | `FUN_142748aa2` | - |
| 77 | `0x142748aa8` | `FUN_142748aa8` | - |
| 78 | `0x142748aae` | `FUN_142748aae` | - |
| 79 | `0x142748ab4` | `FUN_142748ab4` | - |
| 80 | `0x142748aba` | `FUN_142748aba` | - |
| 81 | `0x142748ac0` | `FUN_142748ac0` | - |
| 82 | `0x142748ac6` | `FUN_142748ac6` | - |
| 83 | `0x142748acc` | `FUN_142748acc` | - |
| 84 | `0x142748ad2` | `FUN_142748ad2` | - |
| 85 | `0x142748ad8` | `FUN_142748ad8` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748af6` | `FUN_142748af6` | - |
| 90 | `0x142748afc` | `FUN_142748afc` | - |
| 91 | `0x142748c22` | `FUN_142748c22` | - |
| 92 | `0x142748c28` | `FUN_142748c28` | - |

## CCmdTarget

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CCmdTarget` · TD `0x143a68ce0` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CComboBox

**class** · size 0xe8 (scan) · bases `CWnd`, `CCmdTarget`, `CObject` (RTTI) · vftable `0x142f158b0` · source - (RTTI only) · status rtti-only

RTTI `CComboBox` · TD `0x143a8af88` · 1 RTTI vftables, 96 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f158b0` · subobject +0x0 · 96 slots

COL `0x14329aba0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748d6c` | `FUN_142748d6c` | - |
| 1 | `0x141457ad0` | `CComboBox::~CComboBox` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x1427488fe` | `FUN_1427488fe` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x142748b02` | `FUN_142748b02` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x1427489ca` | `FUN_1427489ca` | - |
| 17 | `0x142748934` | `FUN_142748934` | - |
| 18 | `0x14274893a` | `FUN_14274893a` | - |
| 19 | `0x142748940` | `FUN_142748940` | - |
| 20 | `0x142748946` | `FUN_142748946` | - |
| 21 | `0x14274894c` | `FUN_14274894c` | - |
| 22 | `0x142748958` | `FUN_142748958` | - |
| 23 | `0x14274895e` | `FUN_14274895e` | - |
| 24 | `0x14274896a` | `FUN_14274896a` | - |
| 25 | `0x142748964` | `FUN_142748964` | - |
| 26 | `0x142748970` | `FUN_142748970` | - |
| 27 | `0x142748976` | `FUN_142748976` | - |
| 28 | `0x14274897c` | `FUN_14274897c` | - |
| 29 | `0x142748988` | `FUN_142748988` | - |
| 30 | `0x14274898e` | `FUN_14274898e` | - |
| 31 | `0x14274899a` | `FUN_14274899a` | - |
| 32 | `0x1427489a0` | `FUN_1427489a0` | - |
| 33 | `0x1427489a6` | `FUN_1427489a6` | - |
| 34 | `0x1427489ac` | `FUN_1427489ac` | - |
| 35 | `0x1427489b2` | `FUN_1427489b2` | - |
| 36 | `0x1427489b8` | `FUN_1427489b8` | - |
| 37 | `0x1427489be` | `FUN_1427489be` | - |
| 38 | `0x1427489c4` | `FUN_1427489c4` | - |
| 39 | `0x1427489d0` | `FUN_1427489d0` | - |
| 40 | `0x1427489d6` | `FUN_1427489d6` | - |
| 41 | `0x1427489dc` | `FUN_1427489dc` | - |
| 42 | `0x1427489e2` | `FUN_1427489e2` | - |
| 43 | `0x1427489e8` | `FUN_1427489e8` | - |
| 44 | `0x1427489ee` | `FUN_1427489ee` | - |
| 45 | `0x1427489f4` | `FUN_1427489f4` | - |
| 46 | `0x1427489fa` | `FUN_1427489fa` | - |
| 47 | `0x142748a00` | `FUN_142748a00` | - |
| 48 | `0x142748a06` | `FUN_142748a06` | - |
| 49 | `0x142748a0c` | `FUN_142748a0c` | - |
| 50 | `0x142748a12` | `FUN_142748a12` | - |
| 51 | `0x142748a18` | `FUN_142748a18` | - |
| 52 | `0x142748a1e` | `FUN_142748a1e` | - |
| 53 | `0x142748a24` | `FUN_142748a24` | - |
| 54 | `0x142748a2a` | `FUN_142748a2a` | - |
| 55 | `0x142748a30` | `FUN_142748a30` | - |
| 56 | `0x142748a36` | `FUN_142748a36` | - |
| 57 | `0x142748a3c` | `FUN_142748a3c` | - |
| 58 | `0x142748a42` | `FUN_142748a42` | - |
| 59 | `0x142748a48` | `FUN_142748a48` | - |
| 60 | `0x142748a4e` | `FUN_142748a4e` | - |
| 61 | `0x142748a54` | `FUN_142748a54` | - |
| 62 | `0x142748a5a` | `FUN_142748a5a` | - |
| 63 | `0x142748a60` | `FUN_142748a60` | - |
| 64 | `0x142748a66` | `FUN_142748a66` | - |
| 65 | `0x142748a6c` | `FUN_142748a6c` | - |
| 66 | `0x14098a440` | `CWnd::DoDataExchange` | - |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748a72` | `FUN_142748a72` | - |
| 70 | `0x142748a78` | `FUN_142748a78` | - |
| 71 | `0x142748a7e` | `FUN_142748a7e` | - |
| 72 | `0x142748a84` | `FUN_142748a84` | - |
| 73 | `0x142748a90` | `FUN_142748a90` | - |
| 74 | `0x142748a96` | `FUN_142748a96` | - |
| 75 | `0x142748d96` | `FUN_142748d96` | - |
| 76 | `0x142748aa2` | `FUN_142748aa2` | - |
| 77 | `0x142748aa8` | `FUN_142748aa8` | - |
| 78 | `0x142748aae` | `FUN_142748aae` | - |
| 79 | `0x142748ab4` | `FUN_142748ab4` | - |
| 80 | `0x142748aba` | `FUN_142748aba` | - |
| 81 | `0x142748ac0` | `FUN_142748ac0` | - |
| 82 | `0x142748ac6` | `FUN_142748ac6` | - |
| 83 | `0x142748acc` | `FUN_142748acc` | - |
| 84 | `0x142748ad2` | `FUN_142748ad2` | - |
| 85 | `0x142748ad8` | `FUN_142748ad8` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748af6` | `FUN_142748af6` | - |
| 90 | `0x142748afc` | `FUN_142748afc` | - |
| 91 | `0x142748d72` | `FUN_142748d72` | - |
| 92 | `0x142748d78` | `FUN_142748d78` | - |
| 93 | `0x142748d7e` | `FUN_142748d7e` | - |
| 94 | `0x142748d84` | `FUN_142748d84` | - |
| 95 | `0x142748d8a` | `FUN_142748d8a` | - |

## CDialog

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CDialog` · TD `0x143a68d08` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CDialogEx

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CDialogEx` · TD `0x143a6cb38` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CEdit

**class** · size 0xe8 (scan) · bases `CWnd`, `CCmdTarget`, `CObject` (RTTI) · vftable `0x142f15bb8` · source - (RTTI only) · status rtti-only

RTTI `CEdit` · TD `0x143a8afa8` · 1 RTTI vftables, 91 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f15bb8` · subobject +0x0 · 91 slots

COL `0x14329ac30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748d9c` | `FUN_142748d9c` | - |
| 1 | `0x141457b30` | `CEdit::~CEdit` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x1427488fe` | `FUN_1427488fe` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x142748b02` | `FUN_142748b02` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x1427489ca` | `FUN_1427489ca` | - |
| 17 | `0x142748934` | `FUN_142748934` | - |
| 18 | `0x14274893a` | `FUN_14274893a` | - |
| 19 | `0x142748940` | `FUN_142748940` | - |
| 20 | `0x142748946` | `FUN_142748946` | - |
| 21 | `0x14274894c` | `FUN_14274894c` | - |
| 22 | `0x142748958` | `FUN_142748958` | - |
| 23 | `0x14274895e` | `FUN_14274895e` | - |
| 24 | `0x14274896a` | `FUN_14274896a` | - |
| 25 | `0x142748964` | `FUN_142748964` | - |
| 26 | `0x142748970` | `FUN_142748970` | - |
| 27 | `0x142748976` | `FUN_142748976` | - |
| 28 | `0x14274897c` | `FUN_14274897c` | - |
| 29 | `0x142748988` | `FUN_142748988` | - |
| 30 | `0x14274898e` | `FUN_14274898e` | - |
| 31 | `0x14274899a` | `FUN_14274899a` | - |
| 32 | `0x1427489a0` | `FUN_1427489a0` | - |
| 33 | `0x1427489a6` | `FUN_1427489a6` | - |
| 34 | `0x1427489ac` | `FUN_1427489ac` | - |
| 35 | `0x1427489b2` | `FUN_1427489b2` | - |
| 36 | `0x1427489b8` | `FUN_1427489b8` | - |
| 37 | `0x1427489be` | `FUN_1427489be` | - |
| 38 | `0x1427489c4` | `FUN_1427489c4` | - |
| 39 | `0x1427489d0` | `FUN_1427489d0` | - |
| 40 | `0x1427489d6` | `FUN_1427489d6` | - |
| 41 | `0x1427489dc` | `FUN_1427489dc` | - |
| 42 | `0x1427489e2` | `FUN_1427489e2` | - |
| 43 | `0x1427489e8` | `FUN_1427489e8` | - |
| 44 | `0x1427489ee` | `FUN_1427489ee` | - |
| 45 | `0x1427489f4` | `FUN_1427489f4` | - |
| 46 | `0x1427489fa` | `FUN_1427489fa` | - |
| 47 | `0x142748a00` | `FUN_142748a00` | - |
| 48 | `0x142748a06` | `FUN_142748a06` | - |
| 49 | `0x142748a0c` | `FUN_142748a0c` | - |
| 50 | `0x142748a12` | `FUN_142748a12` | - |
| 51 | `0x142748a18` | `FUN_142748a18` | - |
| 52 | `0x142748a1e` | `FUN_142748a1e` | - |
| 53 | `0x142748a24` | `FUN_142748a24` | - |
| 54 | `0x142748a2a` | `FUN_142748a2a` | - |
| 55 | `0x142748a30` | `FUN_142748a30` | - |
| 56 | `0x142748a36` | `FUN_142748a36` | - |
| 57 | `0x142748a3c` | `FUN_142748a3c` | - |
| 58 | `0x142748a42` | `FUN_142748a42` | - |
| 59 | `0x142748a48` | `FUN_142748a48` | - |
| 60 | `0x142748a4e` | `FUN_142748a4e` | - |
| 61 | `0x142748a54` | `FUN_142748a54` | - |
| 62 | `0x142748a5a` | `FUN_142748a5a` | - |
| 63 | `0x142748a60` | `FUN_142748a60` | - |
| 64 | `0x142748a66` | `FUN_142748a66` | - |
| 65 | `0x142748a6c` | `FUN_142748a6c` | - |
| 66 | `0x14098a440` | `CWnd::DoDataExchange` | - |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748a72` | `FUN_142748a72` | - |
| 70 | `0x142748a78` | `FUN_142748a78` | - |
| 71 | `0x142748a7e` | `FUN_142748a7e` | - |
| 72 | `0x142748a84` | `FUN_142748a84` | - |
| 73 | `0x142748a90` | `FUN_142748a90` | - |
| 74 | `0x142748a96` | `FUN_142748a96` | - |
| 75 | `0x142748a9c` | `FUN_142748a9c` | - |
| 76 | `0x142748aa2` | `FUN_142748aa2` | - |
| 77 | `0x142748aa8` | `FUN_142748aa8` | - |
| 78 | `0x142748aae` | `FUN_142748aae` | - |
| 79 | `0x142748ab4` | `FUN_142748ab4` | - |
| 80 | `0x142748aba` | `FUN_142748aba` | - |
| 81 | `0x142748ac0` | `FUN_142748ac0` | - |
| 82 | `0x142748ac6` | `FUN_142748ac6` | - |
| 83 | `0x142748acc` | `FUN_142748acc` | - |
| 84 | `0x142748ad2` | `FUN_142748ad2` | - |
| 85 | `0x142748ad8` | `FUN_142748ad8` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748af6` | `FUN_142748af6` | - |
| 90 | `0x142748afc` | `FUN_142748afc` | - |

## CefApp

**class** · size unknown · bases `CefBaseRefCounted` (RTTI) · vftable `0x142e1b098` · source - (RTTI only) · status rtti-only

RTTI `CefApp` · TD `0x143a74050` · 2 RTTI vftables, 9 slots · flags: rtti-only, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

### Vftable `0x142e1b098` · subobject +0x0 · 5 slots

COL `0x14326c2c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cc1ab0` | `CefApp::OnBeforeCommandLineProcessing` | - |
| 1 | `0x140cc1c30` | `CefApp::OnRegisterCustomSchemes` | - |
| 2 | `0x140cc19d0` | `CefApp::GetResourceBundleHandler` | - |
| 3 | `0x140cc1860` | `CefApp::GetBrowserProcessHandler` | - |
| 4 | `0x140cc1990` | `CefApp::GetRenderProcessHandler` | - |

### Vftable `0x142e1b0c8` · subobject +0x10 · 4 slots

COL `0x14326c340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x140cc1420` | `CefApp::~CefApp` | - |

## CefBaseRefCounted

**class** · size 0x8 (scan) · vftable `0x142e1af98` · source - (RTTI only) · status rtti-only

RTTI `CefBaseRefCounted` · TD `0x143a73fc8` · 1 RTTI vftables, 4 slots · flags: rtti-only, sdk, size-scan

### Vftable `0x142e1af98` · subobject +0x0 · 4 slots

COL `0x14326c0d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x140cc1470` | `CefBaseRefCounted::~CefBaseRefCounted` | - |

## CefBrowserProcessHandler

**class** · size unknown · bases `CefBaseRefCounted` (RTTI) · vftable `0x142e1afc0` · source - (RTTI only) · status rtti-only

RTTI `CefBrowserProcessHandler` · TD `0x143a73ff0` · 2 RTTI vftables, 9 slots · flags: rtti-only, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

### Vftable `0x142e1afc0` · subobject +0x0 · 5 slots

COL `0x14326c148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cc1b60` | `CefBrowserProcessHandler::`<br>`OnContextInitialized` | - |
| 1 | `0x140cc1a90` | `CefBrowserProcessHandler::`<br>`OnBeforeChildProcessLaunch` | - |
| 2 | `0x140cc1c40` | `CefBrowserProcessHandler::`<br>`OnRenderProcessThreadCreated` | - |
| 3 | `0x140cc18f0` | `CefBrowserProcessHandler::GetPrintHandler` | - |
| 4 | `0x140cc1c80` | `CefBrowserProcessHandler::`<br>`OnScheduleMessagePumpWork` | - |

### Vftable `0x142e1aff0` · subobject +0x10 · 4 slots

COL `0x14326c1f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x140cc14b0` | `CefBrowserProcessHandler::`<br>`~CefBrowserProcessHandler` | - |

## CefClient

**class** · size unknown · bases `CefBaseRefCounted` (RTTI) · vftable `0x142f44e98` · source - (RTTI only) · status rtti-only

RTTI `CefClient` · TD `0x143a91ad8` · 2 RTTI vftables, 18 slots · flags: rtti-only, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

### Vftable `0x142f44e98` · subobject +0x0 · 14 slots

COL `0x1432ac4b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416193a0` | `CefClient::GetContextMenuHandler` | - |
| 1 | `0x1416193e0` | `CefClient::GetDialogHandler` | - |
| 2 | `0x141619420` | `CefClient::GetDisplayHandler` | - |
| 3 | `0x141619460` | `CefClient::GetDownloadHandler` | - |
| 4 | `0x1416194a0` | `CefClient::GetDragHandler` | - |
| 5 | `0x1416194e0` | `CefClient::GetFindHandler` | - |
| 6 | `0x141619520` | `CefClient::GetFocusHandler` | - |
| 7 | `0x141619560` | `CefClient::GetJSDialogHandler` | - |
| 8 | `0x1416195a0` | `CefClient::GetKeyboardHandler` | - |
| 9 | `0x1416195e0` | `CefClient::GetLifeSpanHandler` | - |
| 10 | `0x141619620` | `CefClient::GetLoadHandler` | - |
| 11 | `0x141619660` | `CefClient::GetRenderHandler` | - |
| 12 | `0x1416196a0` | `CefClient::GetRequestHandler` | - |
| 13 | `0x141619da0` | `CefClient::OnProcessMessageReceived` | - |

### Vftable `0x142f44f10` · subobject +0x10 · 4 slots

COL `0x1432ac538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x141618f50` | `CefClient::~CefClient` | - |

## CefContextMenuHandler

**class** · size unknown · bases `CefBaseRefCounted` (RTTI) · vftable `0x142f44c98` · source - (RTTI only) · status rtti-only

RTTI `CefContextMenuHandler` · TD `0x143a91af8` · 2 RTTI vftables, 8 slots · flags: rtti-only, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

### Vftable `0x142f44c98` · subobject +0x0 · 4 slots

COL `0x1432ac560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141619ab0` | `CefContextMenuHandler::OnBeforeContextMenu` | - |
| 1 | `0x14161a0e0` | `CefContextMenuHandler::RunContextMenu` | - |
| 2 | `0x141619bf0` | `CefContextMenuHandler::OnContextMenuCommand` | - |
| 3 | `0x141619c40` | `CefContextMenuHandler::`<br>`OnContextMenuDismissed` | - |

### Vftable `0x142f44cc0` · subobject +0x10 · 4 slots

COL `0x1432ac5e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x141618fa0` | `CefContextMenuHandler::`<br>`~CefContextMenuHandler` | - |

## CefLifeSpanHandler

**class** · size unknown · bases `CefBaseRefCounted` (RTTI) · vftable `0x142f44ce8` · source - (RTTI only) · status rtti-only

RTTI `CefLifeSpanHandler` · TD `0x143a91b28` · 2 RTTI vftables, 8 slots · flags: rtti-only, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

### Vftable `0x142f44ce8` · subobject +0x0 · 4 slots

COL `0x1432ac608` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141619b00` | `CefLifeSpanHandler::OnBeforePopup` | - |
| 1 | `0x141619a20` | `CefLifeSpanHandler::OnAfterCreated` | - |
| 2 | `0x141619260` | `CefLifeSpanHandler::DoClose` | - |
| 3 | `0x141619a90` | `CefLifeSpanHandler::OnBeforeClose` | - |

### Vftable `0x142f44d10` · subobject +0x10 · 4 slots

COL `0x1432ac688` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x141618ff0` | `CefLifeSpanHandler::~CefLifeSpanHandler` | - |

## CefMainArgs

**class** · size 0x18 (scan) · bases `CefStructBase<struct CefMainArgsTraits>`, `_cef_main_args_t` (RTTI) · vftable `0x142ff5338` · source - (RTTI only) · status rtti-only

RTTI `CefMainArgs` · TD `0x143a9e588` · 1 RTTI vftables, 1 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefStructBase<`<br>`struct`<br>`CefMainArgsTraits>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `_cef_main_args_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ff5338` · subobject +0x0 · 1 slots

COL `0x1432cb748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b7beb0` | `CefMainArgs::~CefMainArgs` | - |

## CefRect

**class** · size 0x20 (scan) · bases `CefStructBase<struct CefRectTraits>`, `_cef_rect_t` (RTTI) · vftable `0x142f44c88` · source - (RTTI only) · status rtti-only

RTTI `CefRect` · TD `0x143a91980` · 1 RTTI vftables, 1 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefStructBase<`<br>`struct CefRectTraits>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `_cef_rect_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f44c88` · subobject +0x0 · 1 slots

COL `0x1432ac148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141619040` | `CefRect::~CefRect` | - |

## CefRenderHandler

**class** · size unknown · bases `CefBaseRefCounted` (RTTI) · vftable `0x142f44d38` · source - (RTTI only) · status rtti-only

RTTI `CefRenderHandler` · TD `0x143a91b58` · 2 RTTI vftables, 18 slots · flags: rtti-only, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

### Vftable `0x142f44d38` · subobject +0x0 · 14 slots

COL `0x1432ac6b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141619310` | `CefRenderHandler::GetAccessibilityHandler` | - |
| 1 | `0x1416197d0` | `CefRenderHandler::GetRootScreenRect` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x141619830` | `CefRenderHandler::GetScreenPoint` | - |
| 4 | `0x141619800` | `CefRenderHandler::GetScreenInfo` | - |
| 5 | `0x141619d40` | `CefRenderHandler::OnPopupShow` | - |
| 6 | `0x141619d70` | `CefRenderHandler::OnPopupSize` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x141619c70` | `CefRenderHandler::OnCursorChange` | - |
| 9 | `0x14161a1e0` | `CefRenderHandler::StartDragging` | - |
| 10 | `0x14161a330` | `CefRenderHandler::UpdateDragCursor` | - |
| 11 | `0x141619f90` | `CefRenderHandler::OnScrollOffsetChanged` | - |
| 12 | `0x141619ca0` | `CefRenderHandler::`<br>`OnImeCompositionRangeChanged` | - |
| 13 | `0x14161a000` | `CefRenderHandler::OnTextSelectionChanged` | - |

### Vftable `0x142f44db0` · subobject +0x10 · 4 slots

COL `0x1432ac730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x141619080` | `CefRenderHandler::~CefRenderHandler` | - |

## CefRenderProcessHandler

**class** · size unknown · bases `CefBaseRefCounted` (RTTI) · vftable `0x142e1b018` · source - (RTTI only) · status rtti-only

RTTI `CefRenderProcessHandler` · TD `0x143a74020` · 2 RTTI vftables, 14 slots · flags: rtti-only, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

### Vftable `0x142e1b018` · subobject +0x0 · 10 slots

COL `0x14326c218` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cc1c60` | `CefRenderProcessHandler::`<br>`OnRenderThreadCreated` | - |
| 1 | `0x140cc1ce0` | `CefRenderProcessHandler::OnWebKitInitialized` | - |
| 2 | `0x140cc1ae0` | `CefRenderProcessHandler::OnBrowserCreated` | - |
| 3 | `0x140cc1b00` | `CefRenderProcessHandler::OnBrowserDestroyed` | - |
| 4 | `0x140cc18b0` | `CefRenderProcessHandler::GetLoadHandler` | - |
| 5 | `0x140cc1b20` | `CefRenderProcessHandler::OnContextCreated` | - |
| 6 | `0x140cc1b70` | `CefRenderProcessHandler::OnContextReleased` | - |
| 7 | `0x140cc1c90` | `CefRenderProcessHandler::OnUncaughtException` | - |
| 8 | `0x140cc1bb0` | `CefRenderProcessHandler::`<br>`OnFocusedNodeChanged` | - |
| 9 | `0x140cc1bf0` | `CefRenderProcessHandler::`<br>`OnProcessMessageReceived` | - |

### Vftable `0x142e1b070` · subobject +0x10 · 4 slots

COL `0x14326c298` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x140cc1500` | `CefRenderProcessHandler::`<br>`~CefRenderProcessHandler` | - |

## CefRequestHandler

**class** · size unknown · bases `CefBaseRefCounted` (RTTI) · vftable `0x142f44dd8` · source - (RTTI only) · status rtti-only

RTTI `CefRequestHandler` · TD `0x143a91b80` · 2 RTTI vftables, 22 slots · flags: rtti-only, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

### Vftable `0x142f44dd8` · subobject +0x0 · 18 slots

COL `0x1432ac758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141619a40` | `CefRequestHandler::OnBeforeBrowse` | - |
| 1 | `0x141619cd0` | `CefRequestHandler::OnOpenURLFromTab` | - |
| 2 | `0x141619b40` | `CefRequestHandler::OnBeforeResourceLoad` | - |
| 3 | `0x1416196e0` | `CefRequestHandler::GetResourceHandler` | - |
| 4 | `0x141619ef0` | `CefRequestHandler::OnResourceRedirect` | - |
| 5 | `0x141619f40` | `CefRequestHandler::OnResourceResponse` | - |
| 6 | `0x141619750` | `CefRequestHandler::GetResourceResponseFilter` | - |
| 7 | `0x141619ea0` | `CefRequestHandler::OnResourceLoadComplete` | - |
| 8 | `0x141619350` | `CefRequestHandler::GetAuthCredentials` | - |
| 9 | `0x141619160` | `CefRequestHandler::CanGetCookies` | - |
| 10 | `0x1416191b0` | `CefRequestHandler::CanSetCookie` | - |
| 11 | `0x141619e10` | `CefRequestHandler::OnQuotaRequest` | - |
| 12 | `0x141619de0` | `CefRequestHandler::OnProtocolExecution` | - |
| 13 | `0x141619ba0` | `CefRequestHandler::OnCertificateError` | - |
| 14 | `0x141619fc0` | `CefRequestHandler::OnSelectClientCertificate` | - |
| 15 | `0x141619d10` | `CefRequestHandler::OnPluginCrashed` | - |
| 16 | `0x141619e80` | `CefRequestHandler::OnRenderViewReady` | - |
| 17 | `0x141619e50` | `CefRequestHandler::OnRenderProcessTerminated` | - |

### Vftable `0x142f44e70` · subobject +0x10 · 4 slots

COL `0x1432ac7d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x1416190d0` | `CefRequestHandler::~CefRequestHandler` | - |

## CefStringBase<struct CefStringTraitsUTF16>

**class** · size 0x18 (scan) · vftable `0x142e1af88` · source - (RTTI only) · status rtti-only

RTTI `CefStringBase<struct CefStringTraitsUTF16>` · TD `0x143a73f88` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, source-template, sdk, size-scan

### Vftable `0x142e1af88` · subobject +0x0 · 1 slots

COL `0x14326c058` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cc1390` | `CefStringBase::~CefStringBase` | - |

## CefStructBase<struct CefBrowserSettingsTraits>

**class** · size 0x138 (scan) · bases `_cef_browser_settings_t` (RTTI) · vftable `0x142ff54d0` · source - (RTTI only) · status rtti-only

RTTI `CefStructBase<struct CefBrowserSettingsTraits>` · TD `0x143a9e510` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `_cef_browser_settings_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ff54d0` · subobject +0x0 · 1 slots

COL `0x1432cb650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b7bcd0` | `CefStructBase::~CefStructBase` | - |

## CefStructBase<struct CefKeyEventTraits>

**class** · size 0x30 (scan) · bases `_cef_key_event_t` (RTTI) · vftable `0x142f45178` · source - (RTTI only) · status rtti-only

RTTI `CefStructBase<struct CefKeyEventTraits>` · TD `0x143a91a00` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `_cef_key_event_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f45178` · subobject +0x0 · 1 slots

COL `0x1432ac2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141618df0` | `CefStructBase::~CefStructBase` | - |

## CefStructBase<struct CefMainArgsTraits>

**class** · size 0x18 (scan) · bases `_cef_main_args_t` (RTTI) · vftable `0x142ff5328` · source - (RTTI only) · status rtti-only

RTTI `CefStructBase<struct CefMainArgsTraits>` · TD `0x143a9e5b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `_cef_main_args_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ff5328` · subobject +0x0 · 1 slots

COL `0x1432cb8a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b7bd10` | `CefStructBase::~CefStructBase` | - |

## CefStructBase<struct CefMouseEventTraits>

**class** · size 0x20 (scan) · bases `_cef_mouse_event_t` (RTTI) · vftable `0x142f45168` · source - (RTTI only) · status rtti-only

RTTI `CefStructBase<struct CefMouseEventTraits>` · TD `0x143a91a68` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `_cef_mouse_event_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f45168` · subobject +0x0 · 1 slots

COL `0x1432ac3c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141618e30` | `CefStructBase::~CefStructBase` | - |

## CefStructBase<struct CefRectTraits>

**class** · size 0x20 (scan) · bases `_cef_rect_t` (RTTI) · vftable `0x142f44c78` · source - (RTTI only) · status rtti-only

RTTI `CefStructBase<struct CefRectTraits>` · TD `0x143a919a0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `_cef_rect_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142f44c78` · subobject +0x0 · 1 slots

COL `0x1432ac2a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141618e70` | `CefStructBase::~CefStructBase` | - |

## CefStructBase<struct CefSettingsTraits>

**class** · size 0x178 (scan) · bases `_cef_settings_t` (RTTI) · vftable `0x142ff54c0` · source - (RTTI only) · status rtti-only

RTTI `CefStructBase<struct CefSettingsTraits>` · TD `0x143a9e4a8` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `_cef_settings_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ff54c0` · subobject +0x0 · 1 slots

COL `0x1432cb558` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b7bd50` | `CefStructBase::~CefStructBase` | - |

## CefStructBase<struct CefWindowInfoTraits>

**class** · size 0x68 (scan) · bases `_cef_window_info_t` (RTTI) · vftable `0x142ff5348` · source - (RTTI only) · status rtti-only

RTTI `CefStructBase<struct CefWindowInfoTraits>` · TD `0x143a9e640` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `_cef_window_info_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ff5348` · subobject +0x0 · 1 slots

COL `0x1432cba20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b7bd90` | `CefStructBase::~CefStructBase` | - |

## CefV8Handler

**class** · size unknown · bases `CefBaseRefCounted` (RTTI) · vftable `0x142f20870` · source - (RTTI only) · status rtti-only

RTTI `CefV8Handler` · TD `0x143a8c438` · 2 RTTI vftables, 5 slots · flags: rtti-only, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefBaseRefCounted` | 0 | 8 | 4 | 0 | 80 | - |

### Vftable `0x142f20870` · subobject +0x0 · 1 slots

COL `0x14329e0f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x142f20880` · subobject +0x10 · 4 slots

COL `0x14329e178` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x1414bf900` | `CefV8Handler::~CefV8Handler` | - |

## CefWindowInfo

**class** · size 0x68 (scan) · bases `CefStructBase<struct CefWindowInfoTraits>`, `_cef_window_info_t` (RTTI) · vftable `0x142ff5358` · source - (RTTI only) · status rtti-only

RTTI `CefWindowInfo` · TD `0x143a9e618` · 1 RTTI vftables, 1 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CefStructBase<`<br>`struct`<br>`CefWindowInfoTraits>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `_cef_window_info_t` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142ff5358` · subobject +0x0 · 1 slots

COL `0x1432cb8c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b7bef0` | `CefWindowInfo::~CefWindowInfo` | - |

## CGdiObject

**class** · size 0x10 (scan) · bases `CObject` (RTTI) · vftable `0x142dd7840` · source - (RTTI only) · status rtti-only

RTTI `CGdiObject` · TD `0x143a6ca78` · 1 RTTI vftables, 5 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dd7840` · subobject +0x0 · 5 slots

COL `0x14325e290` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748bc8` | `FUN_142748bc8` | - |
| 1 | `0x140b05300` | `CGdiObject::~CGdiObject` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |

## CListCtrl

**class** · size 0xe8 (scan) · bases `CWnd`, `CCmdTarget`, `CObject` (RTTI) · vftable `0x142db3148` · source - (RTTI only) · status rtti-only

RTTI `CListCtrl` · TD `0x143a68d28` · 1 RTTI vftables, 92 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db3148` · subobject +0x0 · 92 slots

COL `0x143254b90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748b74` | `FUN_142748b74` | - |
| 1 | `0x14098a320` | `CListCtrl::~CListCtrl` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x1427488fe` | `FUN_1427488fe` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x142748b9e` | `FUN_142748b9e` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x1427489ca` | `FUN_1427489ca` | - |
| 17 | `0x142748934` | `FUN_142748934` | - |
| 18 | `0x14274893a` | `FUN_14274893a` | - |
| 19 | `0x142748940` | `FUN_142748940` | - |
| 20 | `0x142748946` | `FUN_142748946` | - |
| 21 | `0x14274894c` | `FUN_14274894c` | - |
| 22 | `0x142748958` | `FUN_142748958` | - |
| 23 | `0x14274895e` | `FUN_14274895e` | - |
| 24 | `0x14274896a` | `FUN_14274896a` | - |
| 25 | `0x142748964` | `FUN_142748964` | - |
| 26 | `0x142748970` | `FUN_142748970` | - |
| 27 | `0x142748976` | `FUN_142748976` | - |
| 28 | `0x14274897c` | `FUN_14274897c` | - |
| 29 | `0x142748988` | `FUN_142748988` | - |
| 30 | `0x14274898e` | `FUN_14274898e` | - |
| 31 | `0x14274899a` | `FUN_14274899a` | - |
| 32 | `0x1427489a0` | `FUN_1427489a0` | - |
| 33 | `0x1427489a6` | `FUN_1427489a6` | - |
| 34 | `0x1427489ac` | `FUN_1427489ac` | - |
| 35 | `0x1427489b2` | `FUN_1427489b2` | - |
| 36 | `0x1427489b8` | `FUN_1427489b8` | - |
| 37 | `0x1427489be` | `FUN_1427489be` | - |
| 38 | `0x1427489c4` | `FUN_1427489c4` | - |
| 39 | `0x1427489d0` | `FUN_1427489d0` | - |
| 40 | `0x1427489d6` | `FUN_1427489d6` | - |
| 41 | `0x1427489dc` | `FUN_1427489dc` | - |
| 42 | `0x1427489e2` | `FUN_1427489e2` | - |
| 43 | `0x1427489e8` | `FUN_1427489e8` | - |
| 44 | `0x1427489ee` | `FUN_1427489ee` | - |
| 45 | `0x1427489f4` | `FUN_1427489f4` | - |
| 46 | `0x1427489fa` | `FUN_1427489fa` | - |
| 47 | `0x142748a00` | `FUN_142748a00` | - |
| 48 | `0x142748a06` | `FUN_142748a06` | - |
| 49 | `0x142748a0c` | `FUN_142748a0c` | - |
| 50 | `0x142748a12` | `FUN_142748a12` | - |
| 51 | `0x142748a18` | `FUN_142748a18` | - |
| 52 | `0x142748a1e` | `FUN_142748a1e` | - |
| 53 | `0x142748a24` | `FUN_142748a24` | - |
| 54 | `0x142748a2a` | `FUN_142748a2a` | - |
| 55 | `0x142748a30` | `FUN_142748a30` | - |
| 56 | `0x142748a36` | `FUN_142748a36` | - |
| 57 | `0x142748a3c` | `FUN_142748a3c` | - |
| 58 | `0x142748a42` | `FUN_142748a42` | - |
| 59 | `0x142748a48` | `FUN_142748a48` | - |
| 60 | `0x142748a4e` | `FUN_142748a4e` | - |
| 61 | `0x142748a54` | `FUN_142748a54` | - |
| 62 | `0x142748a5a` | `FUN_142748a5a` | - |
| 63 | `0x142748a60` | `FUN_142748a60` | - |
| 64 | `0x142748a66` | `FUN_142748a66` | - |
| 65 | `0x142748a6c` | `FUN_142748a6c` | - |
| 66 | `0x14098a440` | `CWnd::DoDataExchange` | - |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748a72` | `FUN_142748a72` | - |
| 70 | `0x142748a78` | `FUN_142748a78` | - |
| 71 | `0x142748a7e` | `FUN_142748a7e` | - |
| 72 | `0x142748a84` | `FUN_142748a84` | - |
| 73 | `0x142748a90` | `FUN_142748a90` | - |
| 74 | `0x142748a96` | `FUN_142748a96` | - |
| 75 | `0x142748b98` | `FUN_142748b98` | - |
| 76 | `0x142748aa2` | `FUN_142748aa2` | - |
| 77 | `0x142748aa8` | `FUN_142748aa8` | - |
| 78 | `0x142748aae` | `FUN_142748aae` | - |
| 79 | `0x142748ab4` | `FUN_142748ab4` | - |
| 80 | `0x142748aba` | `FUN_142748aba` | - |
| 81 | `0x142748ac0` | `FUN_142748ac0` | - |
| 82 | `0x142748ac6` | `FUN_142748ac6` | - |
| 83 | `0x142748acc` | `FUN_142748acc` | - |
| 84 | `0x142748ad2` | `FUN_142748ad2` | - |
| 85 | `0x142748ad8` | `FUN_142748ad8` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748af6` | `FUN_142748af6` | - |
| 90 | `0x142748afc` | `FUN_142748afc` | - |
| 91 | `0x142748b86` | `FUN_142748b86` | - |

## Concurrency::details::_AllocBase

**class** · size unknown · namespace `Concurrency::details` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_AllocBase` · TD `0x143a56738` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## Concurrency::details::_Chore

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d24a40` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_Chore` · TD `0x143a56700` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x142d24a40` · subobject +0x0 · 1 slots

COL `0x14322ba48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302960` | `_Chore::details::Concurrency::`<br>`~Concurrency` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_70fbf2e3e640c1c2fd992ce735db2755>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d92e78` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_70fbf2e3e640c1c2fd992ce735db2755>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a649c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d92e78` · subobject +0x0 · 1 slots

COL `0x14324b858` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8c50` | `FUN_1407f8c50` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_b5e4f203d6ab63c6a984db86cb9542e4>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d92e58` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_b5e4f203d6ab63c6a984db86cb9542e4>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a64730` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d92e58` · subobject +0x0 · 1 slots

COL `0x14324b750` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8c90` | `FUN_1407f8c90` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_c8851b912db89e229eca3683e4e45fd5>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d5f548` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_c8851b912db89e229eca3683e4e45fd5>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5d6e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d5f548` · subobject +0x0 · 1 slots

COL `0x14323c0d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056edc0` | `FUN_14056edc0` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_10920605a402f7fdbf281ced276cbe33>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d24bf8` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_10920605a402f7fdbf281ced276cbe33>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a56ab0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d24bf8` · subobject +0x0 · 1 slots

COL `0x14322c188` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302500` | `FUN_140302500` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_9e2f79e6920aebb6e84e5484328ef906>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d69218` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_9e2f79e6920aebb6e84e5484328ef906>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5f460` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d69218` · subobject +0x0 · 1 slots

COL `0x14323fad8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607d30` | `FUN_140607d30` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_da4c41d8f14d915eced2207fee286dd6>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d69238` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_da4c41d8f14d915eced2207fee286dd6>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5f6a0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d69238` · subobject +0x0 · 1 slots

COL `0x14323fbe0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607d70` | `FUN_140607d70` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_200a7b87db8cf53afa96c7c8b757f85f>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d92eb8` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_200a7b87db8cf53afa96c7c8b757f85f>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a64e80` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d92eb8` · subobject +0x0 · 1 slots

COL `0x14324ba68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8cd0` | `FUN_1407f8cd0` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_21ad58584acb82dbcf4dfb1d9d5abe4f>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d92e98` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_21ad58584acb82dbcf4dfb1d9d5abe4f>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a64c30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d92e98` · subobject +0x0 · 1 slots

COL `0x14324b960` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8d10` | `FUN_1407f8d10` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_b737a886c836cdb59730e8b24543f614>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d67748` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_b737a886c836cdb59730e8b24543f614>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5ed50` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d67748` · subobject +0x0 · 1 slots

COL `0x14323f588` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eaf00` | `FUN_1405eaf00` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_daf12187d32a06670b0e3cceb872e5b7>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142d691f8` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_daf12187d32a06670b0e3cceb872e5b7>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5f230` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d691f8` · subobject +0x0 · 1 slots

COL `0x14323f9d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607cf0` | `FUN_140607cf0` | - |

## Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<unsigned int, unsigned long, class <lambda_5727f09434abc8aaacbfa6adbb7e6668>, class Concurrency::auto_partitioner, 0>>>

**class** · size 0x18 (scan) · namespace `Concurrency::details` · vftable `0x142dcd350` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaArrayHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<unsigned int, unsigned long, class <lambda_5727f09434abc8aaacbfa6adbb7e6668>, class Concurrency::auto_partitioner, 0>>>` · TD `0x143a6b590` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142dcd350` · subobject +0x0 · 1 slots

COL `0x14325b278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a814a0` | `FUN_140a814a0` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_70fbf2e3e640c1c2fd992ce735db2755>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d92ef8` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_70fbf2e3e640c1c2fd992ce735db2755>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a65240` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d92ef8` · subobject +0x0 · 1 slots

COL `0x14324bbd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8d50` | `FUN_1407f8d50` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_b5e4f203d6ab63c6a984db86cb9542e4>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d92f08` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_b5e4f203d6ab63c6a984db86cb9542e4>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a653a0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d92f08` · subobject +0x0 · 1 slots

COL `0x14324bc48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8d90` | `FUN_1407f8d90` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_c8851b912db89e229eca3683e4e45fd5>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d5f568` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_c8851b912db89e229eca3683e4e45fd5>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5d840` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d5f568` · subobject +0x0 · 1 slots

COL `0x14323c148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056ee00` | `FUN_14056ee00` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_10920605a402f7fdbf281ced276cbe33>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d24c18` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_10920605a402f7fdbf281ced276cbe33>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a56be0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d24c18` · subobject +0x0 · 1 slots

COL `0x14322c200` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302540` | `FUN_140302540` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_9e2f79e6920aebb6e84e5484328ef906>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d69268` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_9e2f79e6920aebb6e84e5484328ef906>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5f900` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d69268` · subobject +0x0 · 1 slots

COL `0x14323fcd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607df0` | `FUN_140607df0` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_da4c41d8f14d915eced2207fee286dd6>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d69258` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_da4c41d8f14d915eced2207fee286dd6>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5f7d0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d69258` · subobject +0x0 · 1 slots

COL `0x14323fc58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607e30` | `FUN_140607e30` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_200a7b87db8cf53afa96c7c8b757f85f>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d92ed8` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_200a7b87db8cf53afa96c7c8b757f85f>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a64fc0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d92ed8` · subobject +0x0 · 1 slots

COL `0x14324bae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8dd0` | `FUN_1407f8dd0` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_21ad58584acb82dbcf4dfb1d9d5abe4f>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d92ee8` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_21ad58584acb82dbcf4dfb1d9d5abe4f>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a65100` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d92ee8` · subobject +0x0 · 1 slots

COL `0x14324bb58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8e10` | `FUN_1407f8e10` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_b737a886c836cdb59730e8b24543f614>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d67768` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_b737a886c836cdb59730e8b24543f614>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5ee70` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d67768` · subobject +0x0 · 1 slots

COL `0x14323f600` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eaf40` | `FUN_1405eaf40` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_daf12187d32a06670b0e3cceb872e5b7>, class Concurrency::auto_partitioner, 1>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142d69278` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_daf12187d32a06670b0e3cceb872e5b7>, class Concurrency::auto_partitioner, 1>>>` · TD `0x143a5fa30` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142d69278` · subobject +0x0 · 1 slots

COL `0x14323fd48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607db0` | `FUN_140607db0` | - |

## Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<unsigned int, unsigned long, class <lambda_5727f09434abc8aaacbfa6adbb7e6668>, class Concurrency::auto_partitioner, 0>>>

**class** · size 0x10 (scan) · namespace `Concurrency::details` · vftable `0x142dcd370` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_MallocaListHolder<class Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<unsigned int, unsigned long, class <lambda_5727f09434abc8aaacbfa6adbb7e6668>, class Concurrency::auto_partitioner, 0>>>` · TD `0x143a6b670` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

### Vftable `0x142dcd370` · subobject +0x0 · 1 slots

COL `0x14325b2f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a814e0` | `FUN_140a814e0` | - |

## Concurrency::details::_UnrealizedChore

**class** · size 0x28 (scan) · bases `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency::details` · vftable `0x142d24a50` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::details::_UnrealizedChore` · TD `0x143a566c0` · 1 RTTI vftables, 1 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 2 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d24a50` · subobject +0x0 · 1 slots

COL `0x14322b8f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403029a0` | `_UnrealizedChore::details::Concurrency::`<br>`~Concurrency` | - |

## Concurrency::task_handle<class <lambda_6422e3e8058ef8f3cb33a86c47cf8bab>>

**class** · size 0x48 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142dcd330` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class <lambda_6422e3e8058ef8f3cb33a86c47cf8bab>>` · TD `0x143a6b390` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dcd330` · subobject +0x0 · 1 slots

COL `0x14325b0c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a81560` | `FUN_140a81560` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_70fbf2e3e640c1c2fd992ce735db2755>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d92e88` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_70fbf2e3e640c1c2fd992ce735db2755>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a64890` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d92e88` · subobject +0x0 · 1 slots

COL `0x14324b7c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8f10` | `FUN_1407f8f10` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_b5e4f203d6ab63c6a984db86cb9542e4>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d92e68` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_b5e4f203d6ab63c6a984db86cb9542e4>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a64600` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d92e68` · subobject +0x0 · 1 slots

COL `0x14324b6c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8f70` | `FUN_1407f8f70` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_c8851b912db89e229eca3683e4e45fd5>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d5f558` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class ATL::CStringT<char, class StrTraitMFC_DLL<char, class ATL::ChTraitsCRT<char>>>>>>, __int64, class <lambda_c8851b912db89e229eca3683e4e45fd5>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a5d5b0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d5f558` · subobject +0x0 · 1 slots

COL `0x14323c040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056ef80` | `FUN_14056ef80` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_10920605a402f7fdbf281ced276cbe33>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d24c08` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_10920605a402f7fdbf281ced276cbe33>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a569a0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d24c08` · subobject +0x0 · 1 slots

COL `0x14322c0f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140302680` | `FUN_140302680` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_9e2f79e6920aebb6e84e5484328ef906>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d69228` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_9e2f79e6920aebb6e84e5484328ef906>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a5f350` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d69228` · subobject +0x0 · 1 slots

COL `0x14323fa48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140608010` | `FUN_140608010` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_da4c41d8f14d915eced2207fee286dd6>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d69248` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TiXmlElement *>>>, __int64, class <lambda_da4c41d8f14d915eced2207fee286dd6>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a5f590` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d69248` · subobject +0x0 · 1 slots

COL `0x14323fb50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140608070` | `FUN_140608070` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_200a7b87db8cf53afa96c7c8b757f85f>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d92ec8` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_200a7b87db8cf53afa96c7c8b757f85f>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a64d70` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d92ec8` · subobject +0x0 · 1 slots

COL `0x14324b9d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f8fd0` | `FUN_1407f8fd0` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_21ad58584acb82dbcf4dfb1d9d5abe4f>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d92ea8` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<class TPtr<class CCacheData>>>>, __int64, class <lambda_21ad58584acb82dbcf4dfb1d9d5abe4f>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a64b20` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d92ea8` · subobject +0x0 · 1 slots

COL `0x14324b8d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1407f9030` | `FUN_1407f9030` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_b737a886c836cdb59730e8b24543f614>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d67758` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_b737a886c836cdb59730e8b24543f614>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a5ec60` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d67758` · subobject +0x0 · 1 slots

COL `0x14323f4f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1405eb040` | `FUN_1405eb040` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_daf12187d32a06670b0e3cceb872e5b7>, class Concurrency::auto_partitioner, 1>>

**class** · size 0x58 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142d69208` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<class std::_Vector_iterator<class std::_Vector_val<struct std::_Simple_types<unsigned char>>>, __int64, class <lambda_daf12187d32a06670b0e3cceb872e5b7>, class Concurrency::auto_partitioner, 1>>` · TD `0x143a5f140` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d69208` · subobject +0x0 · 1 slots

COL `0x14323f940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140607fb0` | `FUN_140607fb0` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<unsigned int, unsigned long, class <lambda_5727f09434abc8aaacbfa6adbb7e6668>, class Concurrency::auto_partitioner, 0>>

**class** · size 0x50 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142dcd360` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_chunk_helper<unsigned int, unsigned long, class <lambda_5727f09434abc8aaacbfa6adbb7e6668>, class Concurrency::auto_partitioner, 0>>` · TD `0x143a6b4e0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dcd360` · subobject +0x0 · 1 slots

COL `0x14325b1e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a815c0` | `FUN_140a815c0` | - |

## Concurrency::task_handle<class Concurrency::_Parallel_for_each_helper<class std::_Tree_iterator<class std::_Tree_val<struct std::_Tree_simple_types<struct std::pair<unsigned int const, bool>>>>, class <lambda_95af928f6b88ba7c40e5c026bb941f80>, 1024>>

**class** · size 0x2038 (scan) · bases `Concurrency::details::_UnrealizedChore`, `Concurrency::details::_Chore`, `Concurrency::details::_AllocBase` (RTTI) · namespace `Concurrency` · vftable `0x142dcd340` · source - (RTTI only) · status rtti-only

RTTI `Concurrency::task_handle<class Concurrency::_Parallel_for_each_helper<class std::_Tree_iterator<class std::_Tree_val<struct std::_Tree_simple_types<struct std::pair<unsigned int const, bool>>>>, class <lambda_95af928f6b88ba7c40e5c026bb941f80>, 1024>>` · TD `0x143a6b3f0` · 1 RTTI vftables, 1 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Concurrency::`<br>`details::`<br>`_UnrealizedChore` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `Concurrency::`<br>`details::_Chore` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `Concurrency::`<br>`details::_AllocBase` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142dcd340` · subobject +0x0 · 1 slots

COL `0x14325b158` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a81620` | `FUN_140a81620` | - |

## CriAllocator

**class** · size unknown · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CriAllocator` · TD `0x143a463f0` · flags: rtti-only, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CRichEditCtrl

**class** · size 0xe8 (scan) · bases `CWnd`, `CCmdTarget`, `CObject` (RTTI) · vftable `0x142db3430` · source - (RTTI only) · status rtti-only

RTTI `CRichEditCtrl` · TD `0x143a68d48` · 1 RTTI vftables, 91 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CWnd` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CCmdTarget` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CObject` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142db3430` · subobject +0x0 · 91 slots

COL `0x143254c20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142748ba4` | `FUN_142748ba4` | - |
| 1 | `0x14098a380` | `CRichEditCtrl::~CRichEditCtrl` | - |
| 2 | `0x14098a6a0` | `CObject::Serialize` | - |
| 3 | `0x14098a3e0` | `CObject::AssertValid` | - |
| 4 | `0x14098a450` | `CObject::Dump` | - |
| 5 | `0x1427488fe` | `FUN_1427488fe` | - |
| 6 | `0x142748ae4` | `FUN_142748ae4` | - |
| 7 | `0x142748904` | `FUN_142748904` | - |
| 8 | `0x14274890a` | `FUN_14274890a` | - |
| 9 | `0x142748910` | `FUN_142748910` | - |
| 10 | `0x142748916` | `FUN_142748916` | - |
| 11 | `0x14274891c` | `FUN_14274891c` | - |
| 12 | `0x142748b02` | `FUN_142748b02` | - |
| 13 | `0x142748922` | `FUN_142748922` | - |
| 14 | `0x142748928` | `FUN_142748928` | - |
| 15 | `0x14274892e` | `FUN_14274892e` | - |
| 16 | `0x1427489ca` | `FUN_1427489ca` | - |
| 17 | `0x142748934` | `FUN_142748934` | - |
| 18 | `0x14274893a` | `FUN_14274893a` | - |
| 19 | `0x142748940` | `FUN_142748940` | - |
| 20 | `0x142748946` | `FUN_142748946` | - |
| 21 | `0x14274894c` | `FUN_14274894c` | - |
| 22 | `0x142748958` | `FUN_142748958` | - |
| 23 | `0x14274895e` | `FUN_14274895e` | - |
| 24 | `0x14274896a` | `FUN_14274896a` | - |
| 25 | `0x142748964` | `FUN_142748964` | - |
| 26 | `0x142748970` | `FUN_142748970` | - |
| 27 | `0x142748976` | `FUN_142748976` | - |
| 28 | `0x14274897c` | `FUN_14274897c` | - |
| 29 | `0x142748988` | `FUN_142748988` | - |
| 30 | `0x14274898e` | `FUN_14274898e` | - |
| 31 | `0x14274899a` | `FUN_14274899a` | - |
| 32 | `0x1427489a0` | `FUN_1427489a0` | - |
| 33 | `0x1427489a6` | `FUN_1427489a6` | - |
| 34 | `0x1427489ac` | `FUN_1427489ac` | - |
| 35 | `0x1427489b2` | `FUN_1427489b2` | - |
| 36 | `0x1427489b8` | `FUN_1427489b8` | - |
| 37 | `0x1427489be` | `FUN_1427489be` | - |
| 38 | `0x1427489c4` | `FUN_1427489c4` | - |
| 39 | `0x1427489d0` | `FUN_1427489d0` | - |
| 40 | `0x1427489d6` | `FUN_1427489d6` | - |
| 41 | `0x1427489dc` | `FUN_1427489dc` | - |
| 42 | `0x1427489e2` | `FUN_1427489e2` | - |
| 43 | `0x1427489e8` | `FUN_1427489e8` | - |
| 44 | `0x1427489ee` | `FUN_1427489ee` | - |
| 45 | `0x1427489f4` | `FUN_1427489f4` | - |
| 46 | `0x1427489fa` | `FUN_1427489fa` | - |
| 47 | `0x142748a00` | `FUN_142748a00` | - |
| 48 | `0x142748a06` | `FUN_142748a06` | - |
| 49 | `0x142748a0c` | `FUN_142748a0c` | - |
| 50 | `0x142748a12` | `FUN_142748a12` | - |
| 51 | `0x142748a18` | `FUN_142748a18` | - |
| 52 | `0x142748a1e` | `FUN_142748a1e` | - |
| 53 | `0x142748a24` | `FUN_142748a24` | - |
| 54 | `0x142748a2a` | `FUN_142748a2a` | - |
| 55 | `0x142748a30` | `FUN_142748a30` | - |
| 56 | `0x142748a36` | `FUN_142748a36` | - |
| 57 | `0x142748a3c` | `FUN_142748a3c` | - |
| 58 | `0x142748a42` | `FUN_142748a42` | - |
| 59 | `0x142748a48` | `FUN_142748a48` | - |
| 60 | `0x142748a4e` | `FUN_142748a4e` | - |
| 61 | `0x142748a54` | `FUN_142748a54` | - |
| 62 | `0x142748a5a` | `FUN_142748a5a` | - |
| 63 | `0x142748a60` | `FUN_142748a60` | - |
| 64 | `0x142748a66` | `FUN_142748a66` | - |
| 65 | `0x142748a6c` | `FUN_142748a6c` | - |
| 66 | `0x14098a440` | `CWnd::DoDataExchange` | - |
| 67 | `0x14098a3f0` | `CWnd::BeginModalState` | - |
| 68 | `0x14098a460` | `CWnd::EndModalState` | - |
| 69 | `0x142748a72` | `FUN_142748a72` | - |
| 70 | `0x142748a78` | `FUN_142748a78` | - |
| 71 | `0x142748a7e` | `FUN_142748a7e` | - |
| 72 | `0x142748a84` | `FUN_142748a84` | - |
| 73 | `0x142748a90` | `FUN_142748a90` | - |
| 74 | `0x142748a96` | `FUN_142748a96` | - |
| 75 | `0x142748a9c` | `FUN_142748a9c` | - |
| 76 | `0x142748aa2` | `FUN_142748aa2` | - |
| 77 | `0x142748aa8` | `FUN_142748aa8` | - |
| 78 | `0x142748aae` | `FUN_142748aae` | - |
| 79 | `0x142748ab4` | `FUN_142748ab4` | - |
| 80 | `0x142748aba` | `FUN_142748aba` | - |
| 81 | `0x142748ac0` | `FUN_142748ac0` | - |
| 82 | `0x142748ac6` | `FUN_142748ac6` | - |
| 83 | `0x142748acc` | `FUN_142748acc` | - |
| 84 | `0x142748ad2` | `FUN_142748ad2` | - |
| 85 | `0x142748ad8` | `FUN_142748ad8` | - |
| 86 | `0x142748ade` | `FUN_142748ade` | - |
| 87 | `0x142748aea` | `FUN_142748aea` | - |
| 88 | `0x142748af0` | `FUN_142748af0` | - |
| 89 | `0x142748af6` | `FUN_142748af6` | - |
| 90 | `0x142748afc` | `FUN_142748afc` | - |

## CriMvEasyFileReaderMem

**class** · size 0x40 (scan) · bases `CriMvFileReaderInterface`, `CriAllocator` (RTTI) · vftable `0x1431b9588` · source - (RTTI only) · status rtti-only

RTTI `CriMvEasyFileReaderMem` · TD `0x143a47990` · 1 RTTI vftables, 11 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CriMvFileReaderInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 2 | `CriAllocator` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431b9588` · subobject +0x0 · 11 slots

COL `0x1432df350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140038720` | `CriMvEasyFileReaderMem::Open` | - |
| 1 | `0x1400387b0` | `CriMvEasyFileReaderMem::Close` | - |
| 2 | `0x140038810` | `CriMvEasyFileReaderMem::Read` | - |
| 3 | `0x1400388d0` | `CriMvEasyFileReaderMem::GetOpenStatus` | - |
| 4 | `0x140038910` | `CriMvEasyFileReaderMem::GetCloseStatus` | - |
| 5 | `0x1400388f0` | `CriMvEasyFileReaderMem::GetReadStatus` | - |
| 6 | `0x140038930` | `CriMvEasyFileReaderMem::GetReadSize` | - |
| 7 | `0x140038950` | `CriMvEasyFileReaderMem::Seek` | - |
| 8 | `0x1400389d0` | `CriMvEasyFileReaderMem::GetFileSize` | - |
| 9 | `0x140038c40` | `FUN_140038c40` | - |
| 10 | `0x1400386c0` | `CriMvEasyFileReaderMem::Destroy` | - |

## CriMvEasyPlayer

**class** · size 0x728 (scan) · bases `CriAllocator` (RTTI) · vftable `0x1431b8a40` · source - (RTTI only) · status rtti-only

RTTI `CriMvEasyPlayer` · TD `0x143a463c8` · 1 RTTI vftables, 1 slots · flags: rtti-only, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CriAllocator` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431b8a40` · subobject +0x0 · 1 slots

COL `0x1432df258` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140024f40` | `CriMvEasyPlayer::~CriMvEasyPlayer` | - |

## CriMvFileReaderInterface

**class** · size unknown · vftable `0x1431b95e8` · source - (RTTI only) · status rtti-only

RTTI `CriMvFileReaderInterface` · TD `0x143a479c0` · 1 RTTI vftables, 10 slots · flags: rtti-only, sdk

### Vftable `0x1431b95e8` · subobject +0x0 · 10 slots

COL `0x1432df428` · cdOffset 0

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
| 9 | `0x14002d170` | `FUN_14002d170` | - |

## CryptoPP::AbstractEuclideanDomain<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractEuclideanDomain<class CryptoPP::Integer>` · TD `0x143aa7b30` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AbstractEuclideanDomain<class CryptoPP::PolynomialMod2>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractEuclideanDomain<class CryptoPP::PolynomialMod2>` · TD `0x143aa3f80` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AbstractGroup<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractGroup<class CryptoPP::Integer>` · TD `0x143aa2ee0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AbstractGroup<class CryptoPP::PolynomialMod2>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractGroup<class CryptoPP::PolynomialMod2>` · TD `0x143aa3ed0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AbstractGroup<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractGroup<struct CryptoPP::EC2NPoint>` · TD `0x143aa4060` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AbstractGroup<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractGroup<struct CryptoPP::ECPPoint>` · TD `0x143aa4210` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>` · TD `0x143a59210` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AbstractRing<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractRing<class CryptoPP::Integer>` · TD `0x143aa2e90` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AbstractRing<class CryptoPP::Integer>::MultiplicativeGroupT

**class** · size unknown · bases `CryptoPP::AbstractGroup<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x1431246d8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractRing<class CryptoPP::Integer>::MultiplicativeGroupT` · TD `0x143aa2f60` · 1 RTTI vftables, 13 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431246d8` · subobject +0x0 · 13 slots

COL `0x1432d4ed0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d390` | `FUN_14232d390` | - |
| 1 | `0x142336840` | `FUN_142336840` | - |
| 2 | `0x14233ea10` | `FUN_14233ea10` | - |
| 3 | `0x14232d980` | `FUN_14232d980` | - |
| 4 | `0x142340210` | `FUN_142340210` | - |
| 5 | `0x142340250` | `FUN_142340250` | - |
| 6 | `0x142336650` | `FUN_142336650` | - |
| 7 | `0x14234c5f0` | `FUN_14234c5f0` | - |
| 8 | `0x14232d8a0` | `FUN_14232d8a0` | - |
| 9 | `0x142345df0` | `FUN_142345df0` | - |
| 10 | `0x142347560` | `FUN_142347560` | - |
| 11 | `0x142334b40` | `FUN_142334b40` | - |
| 12 | `0x14234b560` | `FUN_14234b560` | - |

## CryptoPP::AbstractRing<class CryptoPP::PolynomialMod2>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractRing<class CryptoPP::PolynomialMod2>` · TD `0x143aa3e80` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AbstractRing<class CryptoPP::PolynomialMod2>::MultiplicativeGroupT

**class** · size unknown · bases `CryptoPP::AbstractGroup<class CryptoPP::PolynomialMod2>` (RTTI) · namespace `CryptoPP` · vftable `0x143125d70` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AbstractRing<class CryptoPP::PolynomialMod2>::MultiplicativeGroupT` · TD `0x143aa3f20` · 1 RTTI vftables, 13 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143125d70` · subobject +0x0 · 13 slots

COL `0x1432d7420` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d3c0` | `FUN_14232d3c0` | - |
| 1 | `0x142336850` | `FUN_142336850` | - |
| 2 | `0x14233ea20` | `FUN_14233ea20` | - |
| 3 | `0x14232d990` | `FUN_14232d990` | - |
| 4 | `0x142340220` | `FUN_142340220` | - |
| 5 | `0x142340260` | `FUN_142340260` | - |
| 6 | `0x142336660` | `FUN_142336660` | - |
| 7 | `0x14234c600` | `FUN_14234c600` | - |
| 8 | `0x14232d8d0` | `FUN_14232d8d0` | - |
| 9 | `0x142345e20` | `FUN_142345e20` | - |
| 10 | `0x142347580` | `FUN_142347580` | - |
| 11 | `0x142334b80` | `FUN_142334b80` | - |
| 12 | `0x14234b570` | `FUN_14234b570` | - |

## CryptoPP::AdditiveCipherAbstractPolicy

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AdditiveCipherAbstractPolicy` · TD `0x143a59100` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>` · TD `0x143a59290` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Algorithm

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Algorithm` · TD `0x143a58008` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>, class CryptoPP::CipherModeFinalTemplate_CipherHolder<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>, class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>, class CryptoPP::CipherModeFinalTemplate_CipherHolder<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>, class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>>>` · TD `0x143a596c0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>, struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>, struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>>` · TD `0x143aaa780` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>, struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>, struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>>` · TD `0x143aaafc0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>>` · TD `0x143aa8d20` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>>` · TD `0x143aa9920` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, class CryptoPP::DSA2<class CryptoPP::SHA1>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, class CryptoPP::DSA2<class CryptoPP::SHA1>>` · TD `0x143aa7000` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>` · TD `0x143aa5290` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>` · TD `0x143aa6240` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>>` · TD `0x143aa9300` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>>` · TD `0x143aa9ef0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, class CryptoPP::DSA2<class CryptoPP::SHA1>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, class CryptoPP::DSA2<class CryptoPP::SHA1>>` · TD `0x143aa7540` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>` · TD `0x143aa59e0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>` · TD `0x143aa6980` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA1>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA1>` · TD `0x143a58310` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA256>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA256>` · TD `0x143aa3680` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>, class CryptoPP::HMAC<class CryptoPP::SHA1>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>, class CryptoPP::HMAC<class CryptoPP::SHA1>>` · TD `0x143aa8710` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmImpl<class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>, class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>>, class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>, class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmImpl<class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>, class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>>, class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>, class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>>>` · TD `0x143a58d70` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AlgorithmParameters

**class** · size unknown · bases `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14311d168` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParameters` · TD `0x143aa0ff8` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`NameValuePairs` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311d168` · subobject +0x0 · 2 slots

COL `0x1432d2cc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14230e360` | `FUN_14230e360` | - |
| 1 | `0x14230e3b0` | `CryptoPP::AlgorithmParameters::`<br>`GetVoidValue` | - |

## CryptoPP::AlgorithmParametersBase

**class** · size 0x20 (scan) · namespace `CryptoPP` · vftable `0x142d30860` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersBase` · TD `0x143a58440` · 1 RTTI vftables, 3 slots · flags: rtti-only, nested-class, sdk, size-scan

### Vftable `0x142d30860` · subobject +0x0 · 3 slots

COL `0x14322f8d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fa90` | `AlgorithmParametersBase::CryptoPP::`<br>`~CryptoPP` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## CryptoPP::AlgorithmParametersBase::ParameterNotUsed

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::AlgorithmParametersBase` · vftable `0x142d30848` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersBase::ParameterNotUsed` · TD `0x143a57e80` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30848` · subobject +0x0 · 2 slots

COL `0x14322f948` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fd10` | `ParameterNotUsed::AlgorithmParametersBase:`<br>`:CryptoPP::~CryptoPP` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::AlgorithmParametersTemplate<bool>

**class** · size 0x28 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x142d308b8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<bool>` · TD `0x143a58480` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d308b8` · subobject +0x0 · 3 slots

COL `0x14322f9d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fa10` | `AlgorithmParametersTemplate::`<br>`~AlgorithmParametersTemplate` | - |
| 1 | `0x1403900d0` | `AlgorithmParametersTemplate::AssignValue` | - |
| 2 | `0x140390ae0` | `AlgorithmParametersTemplate::MoveInto` | - |

## CryptoPP::AlgorithmParametersTemplate<class CryptoPP::ConstByteArrayParameter>

**class** · size 0x50 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x142d308f8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<class CryptoPP::ConstByteArrayParameter>` · TD `0x143a58500` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d308f8` · subobject +0x0 · 3 slots

COL `0x14322fad0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038f9d0` | `AlgorithmParametersTemplate::`<br>`~AlgorithmParametersTemplate` | - |
| 1 | `0x140390040` | `AlgorithmParametersTemplate::AssignValue` | - |
| 2 | `0x140390aa0` | `AlgorithmParametersTemplate::MoveInto` | - |

## CryptoPP::AlgorithmParametersTemplate<class CryptoPP::Integer>

**class** · size 0x48 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x14312baf0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<class CryptoPP::Integer>` · TD `0x143aa7820` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312baf0` · subobject +0x0 · 3 slots

COL `0x1432db530` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bdd0` | `FUN_14232bdd0` | - |
| 1 | `0x142330a90` | `FUN_142330a90` | - |
| 2 | `0x1423417e0` | `FUN_1423417e0` | - |

## CryptoPP::AlgorithmParametersTemplate<enum CryptoPP::BlockPaddingSchemeDef::BlockPaddingScheme>

**class** · size 0x28 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x14311ee90` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<enum CryptoPP::BlockPaddingSchemeDef::BlockPaddingScheme>` · TD `0x143aa1570` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311ee90` · subobject +0x0 · 3 slots

COL `0x1432d38e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311530` | `FUN_142311530` | - |
| 1 | `0x142311c70` | `FUN_142311c70` | - |
| 2 | `0x1423140b0` | `FUN_1423140b0` | - |

## CryptoPP::AlgorithmParametersTemplate<enum CryptoPP::Integer::RandomNumberType>

**class** · size 0x28 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x14312dbf8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<enum CryptoPP::Integer::RandomNumberType>` · TD `0x143aa7c00` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312dbf8` · subobject +0x0 · 3 slots

COL `0x1432dbdb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14235d410` | `FUN_14235d410` | - |
| 1 | `0x14235df70` | `FUN_14235df70` | - |
| 2 | `0x1423697c0` | `FUN_1423697c0` | - |

## CryptoPP::AlgorithmParametersTemplate<int const *>

**class** · size 0x28 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x142d33d48` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<int const *>` · TD `0x143a599c0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d33d48` · subobject +0x0 · 3 slots

COL `0x143232150` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8770` | `AlgorithmParametersTemplate::`<br>`~AlgorithmParametersTemplate` | - |
| 1 | `0x1403a8cd0` | `AlgorithmParametersTemplate::AssignValue` | - |
| 2 | `0x1403a9e30` | `AlgorithmParametersTemplate::MoveInto` | - |

## CryptoPP::AlgorithmParametersTemplate<int>

**class** · size 0x28 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x142d308d8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<int>` · TD `0x143a584c0` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d308d8` · subobject +0x0 · 3 slots

COL `0x14322fa50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038f990` | `AlgorithmParametersTemplate::`<br>`~AlgorithmParametersTemplate` | - |
| 1 | `0x14038ffb0` | `AlgorithmParametersTemplate::AssignValue` | - |
| 2 | `0x140390a60` | `AlgorithmParametersTemplate::MoveInto` | - |

## CryptoPP::AlgorithmParametersTemplate<unsigned char const *>

**class** · size 0x28 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x14311f150` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<unsigned char const *>` · TD `0x143aa1640` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311f150` · subobject +0x0 · 3 slots

COL `0x1432d39e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142317170` | `FUN_142317170` | - |
| 1 | `0x1423171b0` | `FUN_1423171b0` | - |
| 2 | `0x142317680` | `FUN_142317680` | - |

## CryptoPP::AlgorithmParametersTemplate<unsigned char>

**class** · size 0x28 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x14311f2b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<unsigned char>` · TD `0x143aa1688` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311f2b0` · subobject +0x0 · 3 slots

COL `0x1432d3a68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423197e0` | `FUN_1423197e0` | - |
| 1 | `0x142319820` | `FUN_142319820` | - |
| 2 | `0x142319cc0` | `FUN_142319cc0` | - |

## CryptoPP::AlgorithmParametersTemplate<unsigned int>

**class** · size 0x28 (scan) · bases `CryptoPP::AlgorithmParametersBase` (RTTI) · namespace `CryptoPP` · vftable `0x14311eeb0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AlgorithmParametersTemplate<unsigned int>` · TD `0x143aa15e8` · 1 RTTI vftables, 3 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmParametersBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311eeb0` · subobject +0x0 · 3 slots

COL `0x1432d3968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423114f0` | `FUN_1423114f0` | - |
| 1 | `0x142311be0` | `FUN_142311be0` | - |
| 2 | `0x142314070` | `FUN_142314070` | - |

## CryptoPP::ArraySink

**class** · size unknown · bases `CryptoPP::Bufferless<class CryptoPP::Sink>`, `CryptoPP::Sink`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x14311c260` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ArraySink` · TD `0x143aa0e90` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::Sink>` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::Sink` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311c260` · subobject +0x0 · 44 slots

COL `0x1432d2890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423052d0` | `FUN_1423052d0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x142312610` | `FUN_142312610` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x142314760` | `FUN_142314760` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x142313410` | `FUN_142313410` | - |
| 8 | `0x1403908a0` | `Bufferless::IsolatedFlush` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142306990` | `CryptoPP::BufferedTransformation::`<br>`Initialize` | - |
| 11 | `0x142305f70` | `CryptoPP::BufferedTransformation::Flush` | - |
| 12 | `0x142306a90` | `CryptoPP::BufferedTransformation::`<br>`MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x140390fc0` | `CryptoPP::Sink::TransferTo2` | - |
| 32 | `0x140390550` | `CryptoPP::Sink::CopyRangeTo2` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x142305970` | `CryptoPP::BufferedTransformation::`<br>`ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390160` | `CryptoPP::BufferedTransformation::`<br>`Attachable` | - |
| 40 | `0x140390190` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 41 | `0x140390180` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 42 | `0x1403905b0` | `CryptoPP::BufferedTransformation::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |

### Vftable `0x14311c3c8` · subobject +0x8 · 3 slots

COL `0x1432d2938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142305298` | `FUN_142305298` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::ArrayXorSink

**class** · size unknown · bases `CryptoPP::ArraySink`, `CryptoPP::Bufferless<class CryptoPP::Sink>`, `CryptoPP::Sink`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x14312e440` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ArrayXorSink` · TD `0x143aa7cf8` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::ArraySink` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::Sink>` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::Sink` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312e440` · subobject +0x0 · 44 slots

COL `0x1432dbfe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142370860` | `FUN_142370860` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x142370910` | `FUN_142370910` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1423147c0` | `FUN_1423147c0` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x142313410` | `FUN_142313410` | - |
| 8 | `0x1403908a0` | `Bufferless::IsolatedFlush` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142306990` | `CryptoPP::BufferedTransformation::`<br>`Initialize` | - |
| 11 | `0x142305f70` | `CryptoPP::BufferedTransformation::Flush` | - |
| 12 | `0x142306a90` | `CryptoPP::BufferedTransformation::`<br>`MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x140390fc0` | `CryptoPP::Sink::TransferTo2` | - |
| 32 | `0x140390550` | `CryptoPP::Sink::CopyRangeTo2` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x142305970` | `CryptoPP::BufferedTransformation::`<br>`ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390160` | `CryptoPP::BufferedTransformation::`<br>`Attachable` | - |
| 40 | `0x140390190` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 41 | `0x140390180` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 42 | `0x1403905b0` | `CryptoPP::BufferedTransformation::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |

### Vftable `0x14312e5a8` · subobject +0x8 · 3 slots

COL `0x1432dc0a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142370848` | `FUN_142370848` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::ASN1CryptoMaterial<class CryptoPP::DL_GroupParameters<class CryptoPP::Integer>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ASN1CryptoMaterial<class CryptoPP::DL_GroupParameters<class CryptoPP::Integer>>` · TD `0x143aa3730` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>` · TD `0x143aa31d0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>` · TD `0x143aa3150` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ASN1Object

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ASN1Object` · TD `0x143aa2980` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AsymmetricAlgorithm

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AsymmetricAlgorithm` · TD `0x143aa2798` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AuthenticatedDecryptionFilter

**class** · size 0x1 (scan) · bases `CryptoPP::FilterWithBufferedInput`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable`, `CryptoPP::BlockPaddingSchemeDef` (RTTI) · namespace `CryptoPP` · vftable `0x14311e220` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AuthenticatedDecryptionFilter` · TD `0x143aa13d8` · 2 RTTI vftables, 59 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`FilterWithBufferedInput` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`BlockPaddingSchemeDef` | 137 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311e220` · subobject +0x0 · 56 slots

COL `0x1432d3390` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311570` | `FUN_142311570` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142311b30` | `FUN_142311b30` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x140390cf0` | `CryptoPP::FilterWithBufferedInput::Put2` | - |
| 6 | `0x140390de0` | `CryptoPP::FilterWithBufferedInput::`<br>`PutModifiable2` | - |
| 7 | `0x142313520` | `CryptoPP::FilterWithBufferedInput::`<br>`IsolatedInitialize` | - |
| 8 | `0x142313350` | `FUN_142313350` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142312cb0` | `CryptoPP::Filter::Initialize` | - |
| 11 | `0x1423128c0` | `CryptoPP::Filter::Flush` | - |
| 12 | `0x142313f60` | `CryptoPP::Filter::MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x1423159a0` | `CryptoPP::Filter::TransferTo2` | - |
| 32 | `0x142312480` | `CryptoPP::Filter::CopyRangeTo2` | - |
| 33 | `0x142311da0` | `FUN_142311da0` | - |
| 34 | `0x142312080` | `FUN_142312080` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x142305970` | `CryptoPP::BufferedTransformation::`<br>`ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390170` | `CryptoPP::Filter::Attachable` | - |
| 40 | `0x142311d50` | `CryptoPP::Filter::AttachedTransformation` | - |
| 41 | `0x142311d00` | `CryptoPP::Filter::AttachedTransformation` | - |
| 42 | `0x142312680` | `CryptoPP::Filter::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |
| 44 | `0x1423140f0` | `CryptoPP::Filter::NewDefaultAttachment` | - |
| 45 | `0x140390e50` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageEnd` | - |
| 46 | `0x140390e60` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageSeriesEnd` | - |
| 47 | `0x142312df0` | `FUN_142312df0` | - |
| 48 | `0x140390820` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerived` | - |
| 49 | `0x1423126c0` | `FUN_1423126c0` | - |
| 50 | `0x140390ba0` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPutSingle` | - |
| 51 | `0x1423141d0` | `FUN_1423141d0` | - |
| 52 | `0x142314130` | `FUN_142314130` | - |
| 53 | `0x142313780` | `FUN_142313780` | - |
| 54 | `0x140390700` | `CryptoPP::FilterWithBufferedInput::`<br>`FlushDerived` | - |
| 55 | `0x140390b80` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPut` | - |

### Vftable `0x14311e3e8` · subobject +0x8 · 3 slots

COL `0x1432d3448` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14231147c` | `FUN_14231147c` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::AuthenticatedEncryptionFilter

**class** · size 0x158 (scan) · bases `CryptoPP::StreamTransformationFilter`, `CryptoPP::FilterWithBufferedInput`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable`, `CryptoPP::BlockPaddingSchemeDef`, `CryptoPP::FilterPutSpaceHelper` (RTTI) · namespace `CryptoPP` · vftable `0x14311e038` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AuthenticatedEncryptionFilter` · TD `0x143aa1418` · 2 RTTI vftables, 59 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`StreamTransformationFilter` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`FilterWithBufferedInput` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::`<br>`Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |
| 9 | `CryptoPP::`<br>`BlockPaddingSchemeDef` | 137 | -1 | 0 | 0 | 64 | - |
| 10 | `CryptoPP::`<br>`FilterPutSpaceHelper` | 144 | -1 | 0 | 0 | 77 | - |

### Vftable `0x14311e038` · subobject +0x0 · 56 slots

COL `0x1432d3470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311600` | `FUN_142311600` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142311bc0` | `FUN_142311bc0` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x140390cf0` | `CryptoPP::FilterWithBufferedInput::Put2` | - |
| 6 | `0x140390de0` | `CryptoPP::FilterWithBufferedInput::`<br>`PutModifiable2` | - |
| 7 | `0x1423134e0` | `FUN_1423134e0` | - |
| 8 | `0x142313350` | `FUN_142313350` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142312cb0` | `CryptoPP::Filter::Initialize` | - |
| 11 | `0x1423128c0` | `CryptoPP::Filter::Flush` | - |
| 12 | `0x142313f60` | `CryptoPP::Filter::MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x1423159a0` | `CryptoPP::Filter::TransferTo2` | - |
| 32 | `0x142312480` | `CryptoPP::Filter::CopyRangeTo2` | - |
| 33 | `0x142311e80` | `FUN_142311e80` | - |
| 34 | `0x1423121b0` | `FUN_1423121b0` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x142305970` | `CryptoPP::BufferedTransformation::`<br>`ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390170` | `CryptoPP::Filter::Attachable` | - |
| 40 | `0x142311d50` | `CryptoPP::Filter::AttachedTransformation` | - |
| 41 | `0x142311d00` | `CryptoPP::Filter::AttachedTransformation` | - |
| 42 | `0x142312680` | `CryptoPP::Filter::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |
| 44 | `0x1423140f0` | `CryptoPP::Filter::NewDefaultAttachment` | - |
| 45 | `0x140390e50` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageEnd` | - |
| 46 | `0x140390e60` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageSeriesEnd` | - |
| 47 | `0x142313160` | `FUN_142313160` | - |
| 48 | `0x140390820` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerived` | - |
| 49 | `0x142312860` | `FUN_142312860` | - |
| 50 | `0x140390ba0` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPutSingle` | - |
| 51 | `0x142314350` | `FUN_142314350` | - |
| 52 | `0x142314170` | `FUN_142314170` | - |
| 53 | `0x1423137f0` | `FUN_1423137f0` | - |
| 54 | `0x140390700` | `CryptoPP::FilterWithBufferedInput::`<br>`FlushDerived` | - |
| 55 | `0x140390b80` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPut` | - |

### Vftable `0x14311e200` · subobject +0x8 · 3 slots

COL `0x1432d3538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311488` | `FUN_142311488` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::AutoSeededX917RNG<class CryptoPP::Rijndael>

**class** · size unknown · bases `CryptoPP::RandomNumberGenerator`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x14312b0e0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AutoSeededX917RNG<class CryptoPP::Rijndael>` · TD `0x143aa4c10` · 1 RTTI vftables, 11 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`RandomNumberGenerator` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`NotCopyable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b0e0` · subobject +0x0 · 11 slots

COL `0x1432d9518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232be40` | `FUN_14232be40` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x14233ea30` | `FUN_14233ea30` | - |
| 4 | `0x142332ab0` | `FUN_142332ab0` | - |
| 5 | `0x142306070` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateByte` | - |
| 6 | `0x142305f80` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateBit` | - |
| 7 | `0x142306380` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateWord32` | - |
| 8 | `0x142306000` | `FUN_142306000` | - |
| 9 | `0x142305e70` | `CryptoPP::RandomNumberGenerator::`<br>`DiscardBytes` | - |
| 10 | `0x142337c90` | `FUN_142337c90` | - |

## CryptoPP::AutoSignaling<class CryptoPP::BufferedTransformation>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AutoSignaling<class CryptoPP::BufferedTransformation>` · TD `0x143aa7950` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::AutoSignaling<class CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::AutoSignaling<class CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>>` · TD `0x143a58af0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Base64Decoder

**class** · size 0x68 (scan) · bases `CryptoPP::BaseN_Decoder`, `CryptoPP::Unflushable<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x142d335e0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Base64Decoder` · TD `0x143a590d0` · 2 RTTI vftables, 51 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`BaseN_Decoder` | 0 | -1 | 0 | 7 | 64 | - |
| 2 | `CryptoPP::`<br>`Unflushable<class`<br>`CryptoPP::Filter>` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d335e0` · subobject +0x0 · 48 slots

COL `0x143231608` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a89f0` | `Base64Decoder::CryptoPP::~CryptoPP` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x142316810` | `CryptoPP::BaseN_Decoder::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1403a9a10` | `CryptoPP::Base64Decoder::`<br>`IsolatedInitialize` | - |
| 8 | `0x1403908c0` | `Unflushable::IsolatedFlush` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142312cb0` | `CryptoPP::Filter::Initialize` | - |
| 11 | `0x1403906b0` | `Unflushable::Flush` | - |
| 12 | `0x142313f60` | `CryptoPP::Filter::MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x1423159a0` | `CryptoPP::Filter::TransferTo2` | - |
| 32 | `0x142312480` | `CryptoPP::Filter::CopyRangeTo2` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x140390290` | `Unflushable::ChannelFlush` | - |
| 37 | `0x142305970` | `CryptoPP::BufferedTransformation::`<br>`ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390170` | `CryptoPP::Filter::Attachable` | - |
| 40 | `0x142311d50` | `CryptoPP::Filter::AttachedTransformation` | - |
| 41 | `0x142311d00` | `CryptoPP::Filter::AttachedTransformation` | - |
| 42 | `0x142312680` | `CryptoPP::Filter::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |
| 44 | `0x1423140f0` | `CryptoPP::Filter::NewDefaultAttachment` | - |
| 45 | `0x140390e50` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageEnd` | - |
| 46 | `0x140390e60` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageSeriesEnd` | - |
| 47 | `0x140390870` | `Unflushable::InputBufferIsEmpty` | - |

### Vftable `0x142d33768` · subobject +0x8 · 3 slots

COL `0x1432316c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8738` | `Base64Decoder::CryptoPP::~CryptoPP` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::BaseN_Decoder

**class** · size 0x68 (scan) · bases `CryptoPP::Unflushable<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x142d33438` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BaseN_Decoder` · TD `0x143a590a0` · 2 RTTI vftables, 51 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`Unflushable<class`<br>`CryptoPP::Filter>` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d33438` · subobject +0x0 · 48 slots

COL `0x143231528` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8a30` | `BaseN_Decoder::CryptoPP::~CryptoPP` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x142316810` | `CryptoPP::BaseN_Decoder::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x142316270` | `CryptoPP::BaseN_Decoder::`<br>`IsolatedInitialize` | - |
| 8 | `0x1403908c0` | `Unflushable::IsolatedFlush` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142312cb0` | `CryptoPP::Filter::Initialize` | - |
| 11 | `0x1403906b0` | `Unflushable::Flush` | - |
| 12 | `0x142313f60` | `CryptoPP::Filter::MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x1423159a0` | `CryptoPP::Filter::TransferTo2` | - |
| 32 | `0x142312480` | `CryptoPP::Filter::CopyRangeTo2` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x140390290` | `Unflushable::ChannelFlush` | - |
| 37 | `0x142305970` | `CryptoPP::BufferedTransformation::`<br>`ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390170` | `CryptoPP::Filter::Attachable` | - |
| 40 | `0x142311d50` | `CryptoPP::Filter::AttachedTransformation` | - |
| 41 | `0x142311d00` | `CryptoPP::Filter::AttachedTransformation` | - |
| 42 | `0x142312680` | `CryptoPP::Filter::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |
| 44 | `0x1423140f0` | `CryptoPP::Filter::NewDefaultAttachment` | - |
| 45 | `0x140390e50` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageEnd` | - |
| 46 | `0x140390e60` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageSeriesEnd` | - |
| 47 | `0x140390870` | `Unflushable::InputBufferIsEmpty` | - |

### Vftable `0x142d335c0` · subobject +0x8 · 3 slots

COL `0x1432315e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8744` | `BaseN_Decoder::CryptoPP::~CryptoPP` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::BaseN_Encoder

**class** · size 0x68 (scan) · bases `CryptoPP::Unflushable<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x142d30cc8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BaseN_Encoder` · TD `0x143a58758` · 2 RTTI vftables, 51 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`Unflushable<class`<br>`CryptoPP::Filter>` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30cc8` · subobject +0x0 · 48 slots

COL `0x143230000` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fad0` | `BaseN_Encoder::CryptoPP::~CryptoPP` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1423169f0` | `CryptoPP::BaseN_Encoder::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x142316410` | `CryptoPP::BaseN_Encoder::`<br>`IsolatedInitialize` | - |
| 8 | `0x1403908c0` | `Unflushable::IsolatedFlush` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142312cb0` | `CryptoPP::Filter::Initialize` | - |
| 11 | `0x1403906b0` | `Unflushable::Flush` | - |
| 12 | `0x142313f60` | `CryptoPP::Filter::MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x1423159a0` | `CryptoPP::Filter::TransferTo2` | - |
| 32 | `0x142312480` | `CryptoPP::Filter::CopyRangeTo2` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x140390290` | `Unflushable::ChannelFlush` | - |
| 37 | `0x142305970` | `CryptoPP::BufferedTransformation::`<br>`ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390170` | `CryptoPP::Filter::Attachable` | - |
| 40 | `0x142311d50` | `CryptoPP::Filter::AttachedTransformation` | - |
| 41 | `0x142311d00` | `CryptoPP::Filter::AttachedTransformation` | - |
| 42 | `0x142312680` | `CryptoPP::Filter::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |
| 44 | `0x1423140f0` | `CryptoPP::Filter::NewDefaultAttachment` | - |
| 45 | `0x140390e50` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageEnd` | - |
| 46 | `0x140390e60` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageSeriesEnd` | - |
| 47 | `0x140390870` | `Unflushable::InputBufferIsEmpty` | - |

### Vftable `0x142d30e50` · subobject +0x8 · 3 slots

COL `0x1432300b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038f960` | `BaseN_Encoder::CryptoPP::~CryptoPP` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::BERDecodeErr

**class** · size 0x40 (scan) · bases `CryptoPP::InvalidArgument`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x143123ea0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BERDecodeErr` · TD `0x143aa1708` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InvalidArgument` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143123ea0` · subobject +0x0 · 2 slots

COL `0x1432d4228` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cf10` | `FUN_14232cf10` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::BERGeneralDecoder

**class** · size 0x40 (scan) · bases `CryptoPP::Store`, `CryptoPP::AutoSignaling<class CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>>`, `CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x14312de48` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BERGeneralDecoder` · TD `0x143aa2ff0` · 2 RTTI vftables, 48 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Store` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::`<br>`AutoSignaling<class`<br>`CryptoPP::`<br>`InputRejecting<`<br>`class CryptoPP::`<br>`BufferedTransformation>`<br>`>` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`InputRejecting<`<br>`class CryptoPP::`<br>`BufferedTransformation>` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312de48` · subobject +0x0 · 45 slots

COL `0x1432dbe30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14236d760` | `FUN_14236d760` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1403aa430` | `InputRejecting::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1403a9a20` | `CryptoPP::Store::IsolatedInitialize` | - |
| 8 | `0x1403a9990` | `InputRejecting::IsolatedFlush` | - |
| 9 | `0x1403a9a60` | `InputRejecting::IsolatedMessageSeriesEnd` | - |
| 10 | `0x142306990` | `CryptoPP::BufferedTransformation::`<br>`Initialize` | - |
| 11 | `0x142305f70` | `CryptoPP::BufferedTransformation::Flush` | - |
| 12 | `0x142306a90` | `CryptoPP::BufferedTransformation::`<br>`MessageSeriesEnd` | - |
| 13 | `0x1403ab090` | `AutoSignaling::SetAutoSignalPropagation` | - |
| 14 | `0x1403a9370` | `AutoSignaling::GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x1403aa130` | `CryptoPP::Store::NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x142312c80` | `CryptoPP::Store::GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x142370110` | `FUN_142370110` | - |
| 32 | `0x14236e980` | `FUN_14236e980` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1403a8e70` | `InputRejecting::ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x1403a8db0` | `InputRejecting::ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390160` | `CryptoPP::BufferedTransformation::`<br>`Attachable` | - |
| 40 | `0x140390190` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 41 | `0x140390180` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 42 | `0x1403905b0` | `CryptoPP::BufferedTransformation::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |
| 44 | `0x14234c2f0` | `FUN_14234c2f0` | - |

### Vftable `0x14312dfb8` · subobject +0x8 · 3 slots

COL `0x1432dbe58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14236d73c` | `FUN_14236d73c` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::BERSequenceDecoder

**class** · size 0x40 (scan) · bases `CryptoPP::BERGeneralDecoder`, `CryptoPP::Store`, `CryptoPP::AutoSignaling<class CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>>`, `CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x143124950` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BERSequenceDecoder` · TD `0x143aa2fb8` · 2 RTTI vftables, 48 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`BERGeneralDecoder` | 0 | -1 | 0 | 7 | 64 | - |
| 2 | `CryptoPP::Store` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `CryptoPP::`<br>`AutoSignaling<class`<br>`CryptoPP::`<br>`InputRejecting<`<br>`class CryptoPP::`<br>`BufferedTransformation>`<br>`>` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `CryptoPP::`<br>`InputRejecting<`<br>`class CryptoPP::`<br>`BufferedTransformation>` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124950` · subobject +0x0 · 45 slots

COL `0x1432d4fe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cf50` | `FUN_14232cf50` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1403aa430` | `InputRejecting::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1403a9a20` | `CryptoPP::Store::IsolatedInitialize` | - |
| 8 | `0x1403a9990` | `InputRejecting::IsolatedFlush` | - |
| 9 | `0x1403a9a60` | `InputRejecting::IsolatedMessageSeriesEnd` | - |
| 10 | `0x142306990` | `CryptoPP::BufferedTransformation::`<br>`Initialize` | - |
| 11 | `0x142305f70` | `CryptoPP::BufferedTransformation::Flush` | - |
| 12 | `0x142306a90` | `CryptoPP::BufferedTransformation::`<br>`MessageSeriesEnd` | - |
| 13 | `0x1403ab090` | `AutoSignaling::SetAutoSignalPropagation` | - |
| 14 | `0x1403a9370` | `AutoSignaling::GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x1403aa130` | `CryptoPP::Store::NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x142312c80` | `CryptoPP::Store::GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x142370110` | `FUN_142370110` | - |
| 32 | `0x14236e980` | `FUN_14236e980` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1403a8e70` | `InputRejecting::ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x1403a8db0` | `InputRejecting::ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390160` | `CryptoPP::BufferedTransformation::`<br>`Attachable` | - |
| 40 | `0x140390190` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 41 | `0x140390180` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 42 | `0x1403905b0` | `CryptoPP::BufferedTransformation::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |
| 44 | `0x14234c2f0` | `FUN_14234c2f0` | - |

### Vftable `0x143124ac0` · subobject +0x8 · 3 slots

COL `0x1432d5138` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb34` | `FUN_14232bb34` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::BitBucket

**class** · size unknown · bases `CryptoPP::Bufferless<class CryptoPP::Sink>`, `CryptoPP::Sink`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x14311c060` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BitBucket` · TD `0x143aa0e60` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::Sink>` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::Sink` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311c060` · subobject +0x0 · 44 slots

COL `0x1432d27c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142305300` | `FUN_142305300` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x1423056e0` | `FUN_1423056e0` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x142306fb0` | `FUN_142306fb0` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1423069a0` | `FUN_1423069a0` | - |
| 8 | `0x1403908a0` | `Bufferless::IsolatedFlush` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142306990` | `CryptoPP::BufferedTransformation::`<br>`Initialize` | - |
| 11 | `0x142305f70` | `CryptoPP::BufferedTransformation::Flush` | - |
| 12 | `0x142306a90` | `CryptoPP::BufferedTransformation::`<br>`MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x142306a10` | `CryptoPP::BufferedTransformation::`<br>`MaxRetrievable` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x140390fc0` | `CryptoPP::Sink::TransferTo2` | - |
| 32 | `0x140390550` | `CryptoPP::Sink::CopyRangeTo2` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x142305970` | `CryptoPP::BufferedTransformation::`<br>`ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390160` | `CryptoPP::BufferedTransformation::`<br>`Attachable` | - |
| 40 | `0x140390190` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 41 | `0x140390180` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 42 | `0x1403905b0` | `CryptoPP::BufferedTransformation::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |

### Vftable `0x14311c1c8` · subobject +0x8 · 3 slots

COL `0x1432d2868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423052a4` | `FUN_1423052a4` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::BlockCipher

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BlockCipher` · TD `0x143a58a68` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>

**class** · size 0x138 (scan) · bases `CryptoPP::ClonableImpl<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>, class CryptoPP::Rijndael::Enc>`, `CryptoPP::Rijndael::Enc`, `CryptoPP::Rijndael::Base`, `CryptoPP::BlockCipherImpl<struct CryptoPP::Rijndael_Info, class CryptoPP::BlockCipher>`, `CryptoPP::AlgorithmImpl<class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>, class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>>, class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>, class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>>>`, `CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>, class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>>`, `CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>`, `CryptoPP::BlockCipher`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::BlockTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Rijndael_Info`, `CryptoPP::FixedBlockSize<16>`, `CryptoPP::VariableKeyLength<16, 16, 32, 8, 4, 0>` (RTTI) · namespace `CryptoPP` · vftable `0x142d339f8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>` · TD `0x143a58fd0` · 2 RTTI vftables, 25 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`ClonableImpl<class`<br>`CryptoPP::`<br>`BlockCipherFinal<`<br>`0, class CryptoPP::`<br>`Rijndael::Enc>,`<br>`class CryptoPP::`<br>`Rijndael::Enc>` | 0 | -1 | 0 | 14 | 64 | - |
| 2 | `CryptoPP::`<br>`Rijndael::Enc` | 0 | -1 | 0 | 13 | 64 | - |
| 3 | `CryptoPP::`<br>`Rijndael::Base` | 0 | -1 | 0 | 12 | 64 | - |
| 4 | `CryptoPP::`<br>`BlockCipherImpl<`<br>`struct CryptoPP::`<br>`Rijndael_Info,`<br>`class CryptoPP::`<br>`BlockCipher>` | 0 | -1 | 0 | 11 | 64 | - |
| 5 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`SimpleKeyingInterfaceImpl<`<br>`class CryptoPP::`<br>`TwoBases<class`<br>`CryptoPP::`<br>`BlockCipher, struct`<br>`CryptoPP::`<br>`Rijndael_Info>,`<br>`class CryptoPP::`<br>`TwoBases<class`<br>`CryptoPP::`<br>`BlockCipher, struct`<br>`CryptoPP::`<br>`Rijndael_Info>>,`<br>`class CryptoPP::`<br>`SimpleKeyingInterfaceImpl<`<br>`class CryptoPP::`<br>`TwoBases<class`<br>`CryptoPP::`<br>`BlockCipher, struct`<br>`CryptoPP::`<br>`Rijndael_Info>,`<br>`class CryptoPP::`<br>`TwoBases<class`<br>`CryptoPP::`<br>`BlockCipher, struct`<br>`CryptoPP::`<br>`Rijndael_Info>>>` | 0 | -1 | 0 | 10 | 64 | - |
| 6 | `CryptoPP::`<br>`SimpleKeyingInterfaceImpl<`<br>`class CryptoPP::`<br>`TwoBases<class`<br>`CryptoPP::`<br>`BlockCipher, struct`<br>`CryptoPP::`<br>`Rijndael_Info>,`<br>`class CryptoPP::`<br>`TwoBases<class`<br>`CryptoPP::`<br>`BlockCipher, struct`<br>`CryptoPP::`<br>`Rijndael_Info>>` | 0 | -1 | 0 | 9 | 64 | - |
| 7 | `CryptoPP::`<br>`TwoBases<class`<br>`CryptoPP::`<br>`BlockCipher, struct`<br>`CryptoPP::`<br>`Rijndael_Info>` | 0 | -1 | 0 | 8 | 64 | - |
| 8 | `CryptoPP::`<br>`BlockCipher` | 0 | -1 | 0 | 4 | 64 | - |
| 9 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 10 | `CryptoPP::`<br>`BlockTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 11 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 12 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 13 | `CryptoPP::`<br>`Rijndael_Info` | 24 | -1 | 0 | 2 | 64 | - |
| 14 | `CryptoPP::`<br>`FixedBlockSize<16>` | 24 | -1 | 0 | 0 | 64 | - |
| 15 | `CryptoPP::`<br>`VariableKeyLength<`<br>`16, 16, 32, 8, 4, 0>` | 25 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d339f8` · subobject +0x0 · 15 slots

COL `0x143231350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a87b0` | `BlockCipherFinal::~BlockCipherFinal` | - |
| 1 | `0x1403a9d70` | `SimpleKeyingInterfaceImpl::MinKeyLength` | - |
| 2 | `0x1403a9ca0` | `SimpleKeyingInterfaceImpl::MaxKeyLength` | - |
| 3 | `0x1403a9090` | `SimpleKeyingInterfaceImpl::DefaultKeyLength` | - |
| 4 | `0x1403a9590` | `SimpleKeyingInterfaceImpl::`<br>`GetValidKeyLength` | - |
| 5 | `0x1403a9940` | `CryptoPP::SimpleKeyingInterface::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x1403a9650` | `SimpleKeyingInterfaceImpl::IVRequirement` | - |
| 8 | `0x1403a9670` | `SimpleKeyingInterfaceImpl::IVSize` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x1403aae20` | `CryptoPP::SimpleKeyingInterface::`<br>`Resynchronize` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x1403a92d0` | `CryptoPP::BlockCipher::GetAlgorithm` | - |
| 14 | `0x1423188f0` | `CryptoPP::Rijndael::Base::`<br>`UncheckedSetKey` | - |

### Vftable `0x142d33a78` · subobject +0x8 · 10 slots

COL `0x143231500` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a86d8` | `BlockCipherFinal::~BlockCipherFinal` | - |
| 1 | `0x1403a8ff0` | `ClonableImpl::Clone` | - |
| 2 | `0x1403a8c90` | `AlgorithmImpl::AlgorithmName` | - |
| 3 | `0x1423188d0` | `CryptoPP::Rijndael::Enc::`<br>`ProcessAndXorBlock` | - |
| 4 | `0x1403a8d60` | `BlockCipherImpl::BlockSize` | - |
| 5 | `0x142306c70` | `CryptoPP::BlockTransformation::`<br>`OptimalDataAlignment` | - |
| 6 | `0x1403a98a0` | `CryptoPP::BlockTransformation::`<br>`IsPermutation` | - |
| 7 | `0x1403a9850` | `BlockCipherFinal::IsForwardTransformation` | - |
| 8 | `0x1403aa200` | `CryptoPP::BlockTransformation::`<br>`OptimalNumberOfParallelBlocks` | - |
| 9 | `0x142317e50` | `CryptoPP::Rijndael::Enc::`<br>`AdvancedProcessBlocks` | - |

## CryptoPP::BlockCipherImpl<struct CryptoPP::Rijndael_Info, class CryptoPP::BlockCipher>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BlockCipherImpl<struct CryptoPP::Rijndael_Info, class CryptoPP::BlockCipher>` · TD `0x143a58d10` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::BlockOrientedCipherModeBase

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BlockOrientedCipherModeBase` · TD `0x143aa29b0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::BlockPaddingSchemeDef

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BlockPaddingSchemeDef` · TD `0x143aa1300` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::BlockTransformation

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BlockTransformation` · TD `0x143a589f8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::BufferedTransformation

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BufferedTransformation` · TD `0x143a57fd0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::BufferedTransformation::BlockingInputOnly

**class** · size 0x40 (scan) · bases `CryptoPP::NotImplemented`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::BufferedTransformation` · vftable `0x14311d7e8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BufferedTransformation::BlockingInputOnly` · TD `0x143aa1030` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`NotImplemented` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311d7e8` · subobject +0x0 · 2 slots

COL `0x1432d2d48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311650` | `FUN_142311650` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::BufferedTransformation::InvalidChannelName

**class** · size 0x40 (scan) · bases `CryptoPP::InvalidArgument`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::BufferedTransformation` · vftable `0x14311d800` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BufferedTransformation::InvalidChannelName` · TD `0x143aa1080` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InvalidArgument` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311d800` · subobject +0x0 · 2 slots

COL `0x1432d2dd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311800` | `FUN_142311800` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::BufferedTransformation::NoChannelSupport

**class** · size 0x40 (scan) · bases `CryptoPP::NotImplemented`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::BufferedTransformation` · vftable `0x14311bf68` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::BufferedTransformation::NoChannelSupport` · TD `0x143aa0da0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`NotImplemented` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311bf68` · subobject +0x0 · 2 slots

COL `0x1432d26a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142305420` | `FUN_142305420` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::Bufferless<class CryptoPP::BufferedTransformation>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Bufferless<class CryptoPP::BufferedTransformation>` · TD `0x143aa30d0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Bufferless<class CryptoPP::Filter>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Bufferless<class CryptoPP::Filter>` · TD `0x143a58568` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Bufferless<class CryptoPP::Sink>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Bufferless<class CryptoPP::Sink>` · TD `0x143a580e8` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ByteQueue

**class** · size 0x50 (scan) · bases `CryptoPP::Bufferless<class CryptoPP::BufferedTransformation>`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x14312c340` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ByteQueue` · TD `0x143aa3098` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::`<br>`BufferedTransformation>` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312c340` · subobject +0x0 · 44 slots

COL `0x1432db640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423521d0` | `FUN_1423521d0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x1423526a0` | `FUN_1423526a0` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x142352f00` | `FUN_142352f00` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x142352b10` | `FUN_142352b10` | - |
| 8 | `0x1423405b0` | `FUN_1423405b0` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142306990` | `CryptoPP::BufferedTransformation::`<br>`Initialize` | - |
| 11 | `0x142305f70` | `CryptoPP::BufferedTransformation::Flush` | - |
| 12 | `0x142306a90` | `CryptoPP::BufferedTransformation::`<br>`MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x1423415f0` | `FUN_1423415f0` | - |
| 16 | `0x14232f250` | `FUN_14232f250` | - |
| 17 | `0x1423528e0` | `FUN_1423528e0` | - |
| 18 | `0x142352850` | `FUN_142352850` | - |
| 19 | `0x142352cf0` | `FUN_142352cf0` | - |
| 20 | `0x142352cb0` | `FUN_142352cb0` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x1423530c0` | `FUN_1423530c0` | - |
| 32 | `0x1423524e0` | `FUN_1423524e0` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x142305970` | `CryptoPP::BufferedTransformation::`<br>`ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390160` | `CryptoPP::BufferedTransformation::`<br>`Attachable` | - |
| 40 | `0x140390190` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 41 | `0x140390180` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 42 | `0x1403905b0` | `CryptoPP::BufferedTransformation::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |

### Vftable `0x14312c4a8` · subobject +0x8 · 3 slots

COL `0x1432db668` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423521b8` | `FUN_1423521b8` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::ByteQueue::Walker

**class** · size unknown · bases `CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP::ByteQueue` · vftable `0x14312c1b8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ByteQueue::Walker` · TD `0x143aa78a0` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InputRejecting<`<br>`class CryptoPP::`<br>`BufferedTransformation>` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312c1b8` · subobject +0x0 · 44 slots

COL `0x1432db690` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142352230` | `FUN_142352230` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1403aa430` | `InputRejecting::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x142352b60` | `FUN_142352b60` | - |
| 8 | `0x1403a9990` | `InputRejecting::IsolatedFlush` | - |
| 9 | `0x1403a9a60` | `InputRejecting::IsolatedMessageSeriesEnd` | - |
| 10 | `0x142306990` | `CryptoPP::BufferedTransformation::`<br>`Initialize` | - |
| 11 | `0x142305f70` | `CryptoPP::BufferedTransformation::Flush` | - |
| 12 | `0x142306a90` | `CryptoPP::BufferedTransformation::`<br>`MessageSeriesEnd` | - |
| 13 | `0x140390e40` | `CryptoPP::BufferedTransformation::`<br>`SetAutoSignalPropagation` | - |
| 14 | `0x140390760` | `CryptoPP::BufferedTransformation::`<br>`GetAutoSignalPropagation` | - |
| 15 | `0x142352c80` | `FUN_142352c80` | - |
| 16 | `0x142305790` | `CryptoPP::BufferedTransformation::`<br>`AnyRetrievable` | - |
| 17 | `0x142352a40` | `FUN_142352a40` | - |
| 18 | `0x142352990` | `FUN_142352990` | - |
| 19 | `0x142352e50` | `FUN_142352e50` | - |
| 20 | `0x142352da0` | `FUN_142352da0` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142308290` | `CryptoPP::BufferedTransformation::`<br>`TotalBytesRetrievable` | - |
| 23 | `0x142306be0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessages` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x1423067e0` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessage` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x140390bc0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessagesInThisSeries` | - |
| 30 | `0x140390bb0` | `CryptoPP::BufferedTransformation::`<br>`NumberOfMessageSeries` | - |
| 31 | `0x142353280` | `FUN_142353280` | - |
| 32 | `0x1423525b0` | `FUN_1423525b0` | - |
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1403a8e70` | `InputRejecting::ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x1403a8db0` | `InputRejecting::ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390160` | `CryptoPP::BufferedTransformation::`<br>`Attachable` | - |
| 40 | `0x140390190` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 41 | `0x140390180` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 42 | `0x1403905b0` | `CryptoPP::BufferedTransformation::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |

### Vftable `0x14312c320` · subobject +0x8 · 3 slots

COL `0x1432db730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423521c4` | `FUN_1423521c4` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::CannotFlush

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x142d30698` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CannotFlush` · TD `0x143a57ec8` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30698` · subobject +0x0 · 2 slots

COL `0x14322f350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fb90` | `CannotFlush::CryptoPP::~CryptoPP` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::CBC_CTS_Decryption

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CBC_CTS_Decryption` · TD `0x143aa2ae8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CBC_CTS_Encryption

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CBC_CTS_Encryption` · TD `0x143aa2a80` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CBC_Decryption

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CBC_Decryption` · TD `0x143aa2ab8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CBC_Encryption

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CBC_Encryption` · TD `0x143aa2a50` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CBC_ModeBase

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CBC_ModeBase` · TD `0x143aa2a20` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CipherModeBase

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CipherModeBase` · TD `0x143a59140` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CipherModeFinalTemplate_CipherHolder<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>, class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>>

**class** · size 0x1b8 (scan) · bases `CryptoPP::ObjectHolder<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>, class CryptoPP::CipherModeFinalTemplate_CipherHolder<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>, class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>>>`, `CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>`, `CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>`, `CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>`, `CryptoPP::CTR_ModePolicy`, `CryptoPP::ModePolicyCommonTemplate<struct CryptoPP::AdditiveCipherAbstractPolicy>`, `CryptoPP::CipherModeBase`, `CryptoPP::SymmetricCipher`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::StreamTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::AdditiveCipherAbstractPolicy`, `CryptoPP::RandomNumberGenerator`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Empty` (RTTI) · namespace `CryptoPP` · vftable `0x142d33ad0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CipherModeFinalTemplate_CipherHolder<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>, class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>>` · TD `0x143a59500` · 4 RTTI vftables, 57 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`ObjectHolder<class`<br>`CryptoPP::`<br>`BlockCipherFinal<`<br>`0, class CryptoPP::`<br>`Rijndael::Enc>>` | 128 | -1 | 0 | 0 | 77 | - |
| 2 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`ConcretePolicyHolder<`<br>`class CryptoPP::`<br>`Empty, class`<br>`CryptoPP::`<br>`AdditiveCipherTemplate<`<br>`class CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>>,`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy>`<br>`, class CryptoPP::`<br>`CipherModeFinalTempla`<br>`te_CipherHolder<class`<br>`CryptoPP::`<br>`BlockCipherFinal<`<br>`0, class CryptoPP::`<br>`Rijndael::Enc>,`<br>`class CryptoPP::`<br>`ConcretePolicyHolder<`<br>`class CryptoPP::`<br>`Empty, class`<br>`CryptoPP::`<br>`AdditiveCipherTemplate<`<br>`class CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>>,`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy>`<br>`>>` | 0 | -1 | 0 | 16 | 64 | - |
| 3 | `CryptoPP::`<br>`ConcretePolicyHolder<`<br>`class CryptoPP::`<br>`Empty, class`<br>`CryptoPP::`<br>`AdditiveCipherTemplate<`<br>`class CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>>,`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy>` | 0 | -1 | 0 | 15 | 64 | - |
| 4 | `CryptoPP::`<br>`AdditiveCipherTemplate<`<br>`class CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>>` | 0 | -1 | 0 | 13 | 64 | - |
| 5 | `CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>` | 0 | -1 | 0 | 9 | 64 | - |
| 6 | `CryptoPP::`<br>`CTR_ModePolicy` | 0 | -1 | 0 | 8 | 64 | - |
| 7 | `CryptoPP::`<br>`ModePolicyCommonTemplate<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy>` | 0 | -1 | 0 | 7 | 64 | - |
| 8 | `CryptoPP::`<br>`CipherModeBase` | 0 | -1 | 0 | 5 | 64 | - |
| 9 | `CryptoPP::`<br>`SymmetricCipher` | 0 | -1 | 0 | 4 | 64 | - |
| 10 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 11 | `CryptoPP::`<br>`StreamTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 12 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 66 | - |
| 13 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 66 | - |
| 14 | `CryptoPP::`<br>`AdditiveCipherAbstractPolicy` | 48 | -1 | 0 | 0 | 64 | - |
| 15 | `CryptoPP::`<br>`RandomNumberGenerator` | 80 | -1 | 0 | 2 | 64 | - |
| 16 | `CryptoPP::`<br>`Algorithm` | 80 | -1 | 0 | 1 | 66 | - |
| 17 | `CryptoPP::Clonable` | 80 | -1 | 0 | 0 | 66 | - |
| 18 | `CryptoPP::Empty` | 121 | -1 | 0 | 0 | 77 | - |

### Vftable `0x142d33ad0` · subobject +0x0 · 20 slots

COL `0x143231df8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a87f0` | `CipherModeFinalTemplate_CipherHolder::`<br>`~CipherModeFinalTemplate_CipherHolder` | - |
| 1 | `0x1403a9d80` | `CryptoPP::CipherModeBase::MinKeyLength` | - |
| 2 | `0x1403a9cb0` | `CryptoPP::CipherModeBase::MaxKeyLength` | - |
| 3 | `0x1403a90a0` | `CryptoPP::CipherModeBase::`<br>`DefaultKeyLength` | - |
| 4 | `0x1403a95b0` | `CryptoPP::CipherModeBase::`<br>`GetValidKeyLength` | - |
| 5 | `0x1403a9910` | `CryptoPP::CipherModeBase::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x1403a9660` | `CryptoPP::CTR_ModePolicy::IVRequirement` | - |
| 8 | `0x1403a9680` | `CryptoPP::CipherModeBase::IVSize` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x1423466a0` | `AdditiveCipherTemplate::Resynchronize` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x1403a92e0` | `CryptoPP::SymmetricCipher::GetAlgorithm` | - |
| 14 | `0x14234c7f0` | `AdditiveCipherTemplate::UncheckedSetKey` | - |
| 15 | `0x1403ab0f0` | `CryptoPP::CipherModeBase::SetFeedbackSize` | - |
| 16 | `0x1403aade0` | `CryptoPP::CipherModeBase::ResizeBuffers` | - |
| 17 | `0x142319e90` | `CryptoPP::CTR_ModePolicy::`<br>`IncrementCounterBy256` | - |
| 18 | `0x1403a9510` | `ConcretePolicyHolder::GetPolicy` | - |
| 19 | `0x1403a8c30` | `ConcretePolicyHolder::AccessPolicy` | - |

### Vftable `0x142d33b78` · subobject +0x8 · 14 slots

COL `0x143232050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a86e4` | `CipherModeFinalTemplate_CipherHolder::`<br>`~CipherModeFinalTemplate_CipherHolder` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x1403a8c40` | `AlgorithmImpl::AlgorithmName` | - |
| 3 | `0x1403a9c70` | `CryptoPP::StreamTransformation::`<br>`MandatoryBlockSize` | - |
| 4 | `0x1403aa160` | `AdditiveCipherTemplate::OptimalBlockSize` | - |
| 5 | `0x1403a9500` | `CryptoPP::StreamTransformation::`<br>`GetOptimalBlockSizeUsed` | - |
| 6 | `0x1403aa1b0` | `AdditiveCipherTemplate::`<br>`OptimalDataAlignment` | - |
| 7 | `0x142344220` | `AdditiveCipherTemplate::ProcessData` | - |
| 8 | `0x142306ef0` | `CryptoPP::StreamTransformation::`<br>`ProcessLastBlock` | - |
| 9 | `0x1403a9db0` | `CryptoPP::StreamTransformation::`<br>`MinLastBlockSize` | - |
| 10 | `0x1403a98b0` | `AdditiveCipherTemplate::IsRandomAccess` | - |
| 11 | `0x1423475a0` | `AdditiveCipherTemplate::Seek` | - |
| 12 | `0x1403a9900` | `AdditiveCipherTemplate::IsSelfInverting` | - |
| 13 | `0x1403a9840` | `AdditiveCipherTemplate::`<br>`IsForwardTransformation` | - |

### Vftable `0x142d33bf0` · subobject +0x30 · 12 slots

COL `0x143232078` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a86f0` | `CipherModeFinalTemplate_CipherHolder::`<br>`~CipherModeFinalTemplate_CipherHolder` | - |
| 1 | `0x1403a9340` | `CryptoPP::CTR_ModePolicy::GetAlignment` | - |
| 2 | `0x1403a93b0` | `CryptoPP::CTR_ModePolicy::`<br>`GetBytesPerIteration` | - |
| 3 | `0x1403a94e0` | `CryptoPP::AdditiveCipherAbstractPolicy::`<br>`GetOptimalBlockSize` | - |
| 4 | `0x1403a9450` | `CryptoPP::CTR_ModePolicy::`<br>`GetIterationsToBuffer` | - |
| 5 | `0x1403ab760` | `CryptoPP::CTR_ModePolicy::WriteKeystream` | - |
| 6 | `0x1403a8da0` | `CryptoPP::CTR_ModePolicy::`<br>`CanOperateKeystream` | - |
| 7 | `0x142319fd0` | `CryptoPP::CTR_ModePolicy::`<br>`OperateKeystream` | - |
| 8 | `0x1403a8f40` | `ModePolicyCommonTemplate::CipherSetKey` | - |
| 9 | `0x142319e00` | `CryptoPP::CTR_ModePolicy::`<br>`CipherResynchronize` | - |
| 10 | `0x1403a8f30` | `CryptoPP::CTR_ModePolicy::`<br>`CipherIsRandomAccess` | - |
| 11 | `0x14231a500` | `CryptoPP::CTR_ModePolicy::SeekToIteration` | - |

### Vftable `0x142d33c58` · subobject +0x50 · 11 slots

COL `0x1432320a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a86fc` | `CipherModeFinalTemplate_CipherHolder::`<br>`~CipherModeFinalTemplate_CipherHolder` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x1403a8c78` | `AlgorithmImpl::AlgorithmName` | - |
| 3 | `0x1403a96a0` | `CryptoPP::RandomNumberGenerator::`<br>`IncorporateEntropy` | - |
| 4 | `0x1403a8d90` | `CryptoPP::RandomNumberGenerator::`<br>`CanIncorporateEntropy` | - |
| 5 | `0x142306070` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateByte` | - |
| 6 | `0x142305f80` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateBit` | - |
| 7 | `0x142306380` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateWord32` | - |
| 8 | `0x142337750` | `AdditiveCipherTemplate::GenerateBlock` | - |
| 9 | `0x142305e70` | `CryptoPP::RandomNumberGenerator::`<br>`DiscardBytes` | - |
| 10 | `0x1423060f0` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateIntoBufferedTransformation` | - |

## CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::CBC_CTS_Decryption>

**class** · size 0x60 (scan) · bases `CryptoPP::CBC_CTS_Decryption`, `CryptoPP::CBC_Decryption`, `CryptoPP::CBC_ModeBase`, `CryptoPP::BlockOrientedCipherModeBase`, `CryptoPP::CipherModeBase`, `CryptoPP::SymmetricCipher`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::StreamTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x1431245d0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::CBC_CTS_Decryption>` · TD `0x143aa2df0` · 2 RTTI vftables, 31 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`CBC_CTS_Decryption` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`CBC_Decryption` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `CryptoPP::`<br>`CBC_ModeBase` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `CryptoPP::`<br>`BlockOrientedCipherModeBase` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`CipherModeBase` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`SymmetricCipher` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`StreamTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 10 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431245d0` · subobject +0x0 · 17 slots

COL `0x1432d4c20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bf00` | `FUN_14232bf00` | - |
| 1 | `0x1403a9d80` | `CryptoPP::CipherModeBase::MinKeyLength` | - |
| 2 | `0x1403a9cb0` | `CryptoPP::CipherModeBase::MaxKeyLength` | - |
| 3 | `0x1403a90a0` | `CryptoPP::CipherModeBase::`<br>`DefaultKeyLength` | - |
| 4 | `0x1403a95b0` | `CryptoPP::CipherModeBase::`<br>`GetValidKeyLength` | - |
| 5 | `0x1403a9910` | `CryptoPP::CipherModeBase::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x14233e9c0` | `FUN_14233e9c0` | - |
| 8 | `0x1403a9680` | `CryptoPP::CipherModeBase::IVSize` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x142346980` | `FUN_142346980` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x1403a92e0` | `CryptoPP::SymmetricCipher::GetAlgorithm` | - |
| 14 | `0x14231a670` | `FUN_14231a670` | - |
| 15 | `0x1403ab0f0` | `CryptoPP::CipherModeBase::SetFeedbackSize` | - |
| 16 | `0x142346650` | `FUN_142346650` | - |

### Vftable `0x143124660` · subobject +0x8 · 14 slots

COL `0x1432d4ce8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b8bc` | `FUN_14232b8bc` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232e1a0` | `FUN_14232e1a0` | - |
| 3 | `0x142341230` | `FUN_142341230` | - |
| 4 | `0x142342ac0` | `FUN_142342ac0` | - |
| 5 | `0x1403a9500` | `CryptoPP::StreamTransformation::`<br>`GetOptimalBlockSizeUsed` | - |
| 6 | `0x142342b50` | `FUN_142342b50` | - |
| 7 | `0x14231a0e0` | `FUN_14231a0e0` | - |
| 8 | `0x14231a2a0` | `FUN_14231a2a0` | - |
| 9 | `0x142341610` | `FUN_142341610` | - |
| 10 | `0x142340470` | `FUN_142340470` | - |
| 11 | `0x1423477b0` | `FUN_1423477b0` | - |
| 12 | `0x1423404c0` | `FUN_1423404c0` | - |
| 13 | `0x1423402f0` | `FUN_1423402f0` | - |

## CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::CBC_CTS_Encryption>

**class** · size 0x50 (scan) · bases `CryptoPP::CBC_CTS_Encryption`, `CryptoPP::CBC_Encryption`, `CryptoPP::CBC_ModeBase`, `CryptoPP::BlockOrientedCipherModeBase`, `CryptoPP::CipherModeBase`, `CryptoPP::SymmetricCipher`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::StreamTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x1431244c8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::CBC_CTS_Encryption>` · TD `0x143aa2d80` · 2 RTTI vftables, 31 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`CBC_CTS_Encryption` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`CBC_Encryption` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `CryptoPP::`<br>`CBC_ModeBase` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `CryptoPP::`<br>`BlockOrientedCipherModeBase` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`CipherModeBase` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`SymmetricCipher` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`StreamTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 10 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431244c8` · subobject +0x0 · 17 slots

COL `0x1432d4b28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bf80` | `FUN_14232bf80` | - |
| 1 | `0x1403a9d80` | `CryptoPP::CipherModeBase::MinKeyLength` | - |
| 2 | `0x1403a9cb0` | `CryptoPP::CipherModeBase::MaxKeyLength` | - |
| 3 | `0x1403a90a0` | `CryptoPP::CipherModeBase::`<br>`DefaultKeyLength` | - |
| 4 | `0x1403a95b0` | `CryptoPP::CipherModeBase::`<br>`GetValidKeyLength` | - |
| 5 | `0x1403a9910` | `CryptoPP::CipherModeBase::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x14233e9c0` | `FUN_14233e9c0` | - |
| 8 | `0x1403a9680` | `CryptoPP::CipherModeBase::IVSize` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x142346980` | `FUN_142346980` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x1403a92e0` | `CryptoPP::SymmetricCipher::GetAlgorithm` | - |
| 14 | `0x14234cd00` | `FUN_14234cd00` | - |
| 15 | `0x1403ab0f0` | `CryptoPP::CipherModeBase::SetFeedbackSize` | - |
| 16 | `0x142346610` | `FUN_142346610` | - |

### Vftable `0x143124558` · subobject +0x8 · 14 slots

COL `0x1432d4bf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b8c8` | `FUN_14232b8c8` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232e490` | `FUN_14232e490` | - |
| 3 | `0x142341230` | `FUN_142341230` | - |
| 4 | `0x142342ac0` | `FUN_142342ac0` | - |
| 5 | `0x1403a9500` | `CryptoPP::StreamTransformation::`<br>`GetOptimalBlockSizeUsed` | - |
| 6 | `0x142342b50` | `FUN_142342b50` | - |
| 7 | `0x14231a1b0` | `FUN_14231a1b0` | - |
| 8 | `0x14231a390` | `FUN_14231a390` | - |
| 9 | `0x142341620` | `FUN_142341620` | - |
| 10 | `0x142340470` | `FUN_142340470` | - |
| 11 | `0x1423477b0` | `FUN_1423477b0` | - |
| 12 | `0x1423404c0` | `FUN_1423404c0` | - |
| 13 | `0x1423402f0` | `FUN_1423402f0` | - |

## CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::CBC_Decryption>

**class** · size 0x60 (scan) · bases `CryptoPP::CBC_Decryption`, `CryptoPP::CBC_ModeBase`, `CryptoPP::BlockOrientedCipherModeBase`, `CryptoPP::CipherModeBase`, `CryptoPP::SymmetricCipher`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::StreamTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x1431243c0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::CBC_Decryption>` · TD `0x143aa2d10` · 2 RTTI vftables, 31 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`CBC_Decryption` | 0 | -1 | 0 | 8 | 64 | - |
| 2 | `CryptoPP::`<br>`CBC_ModeBase` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `CryptoPP::`<br>`BlockOrientedCipherModeBase` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::`<br>`CipherModeBase` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `CryptoPP::`<br>`SymmetricCipher` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`StreamTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 8 | `CryptoPP::Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 9 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431243c0` · subobject +0x0 · 17 slots

COL `0x1432d4a38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bfc0` | `FUN_14232bfc0` | - |
| 1 | `0x1403a9d80` | `CryptoPP::CipherModeBase::MinKeyLength` | - |
| 2 | `0x1403a9cb0` | `CryptoPP::CipherModeBase::MaxKeyLength` | - |
| 3 | `0x1403a90a0` | `CryptoPP::CipherModeBase::`<br>`DefaultKeyLength` | - |
| 4 | `0x1403a95b0` | `CryptoPP::CipherModeBase::`<br>`GetValidKeyLength` | - |
| 5 | `0x1403a9910` | `CryptoPP::CipherModeBase::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x14233e9c0` | `FUN_14233e9c0` | - |
| 8 | `0x1403a9680` | `CryptoPP::CipherModeBase::IVSize` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x142346980` | `FUN_142346980` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x1403a92e0` | `CryptoPP::SymmetricCipher::GetAlgorithm` | - |
| 14 | `0x14231a670` | `FUN_14231a670` | - |
| 15 | `0x1403ab0f0` | `CryptoPP::CipherModeBase::SetFeedbackSize` | - |
| 16 | `0x142346650` | `FUN_142346650` | - |

### Vftable `0x143124450` · subobject +0x8 · 14 slots

COL `0x1432d4b00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b8d4` | `FUN_14232b8d4` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232e780` | `FUN_14232e780` | - |
| 3 | `0x142341230` | `FUN_142341230` | - |
| 4 | `0x142342ac0` | `FUN_142342ac0` | - |
| 5 | `0x1403a9500` | `CryptoPP::StreamTransformation::`<br>`GetOptimalBlockSizeUsed` | - |
| 6 | `0x142342b50` | `FUN_142342b50` | - |
| 7 | `0x14231a0e0` | `FUN_14231a0e0` | - |
| 8 | `0x142306ef0` | `CryptoPP::StreamTransformation::`<br>`ProcessLastBlock` | - |
| 9 | `0x142341630` | `FUN_142341630` | - |
| 10 | `0x142340470` | `FUN_142340470` | - |
| 11 | `0x1423477b0` | `FUN_1423477b0` | - |
| 12 | `0x1423404c0` | `FUN_1423404c0` | - |
| 13 | `0x1423402f0` | `FUN_1423402f0` | - |

## CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::CBC_Encryption>

**class** · size 0x48 (scan) · bases `CryptoPP::CBC_Encryption`, `CryptoPP::CBC_ModeBase`, `CryptoPP::BlockOrientedCipherModeBase`, `CryptoPP::CipherModeBase`, `CryptoPP::SymmetricCipher`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::StreamTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x1431242b8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::CBC_Encryption>` · TD `0x143aa2ca0` · 2 RTTI vftables, 31 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`CBC_Encryption` | 0 | -1 | 0 | 8 | 64 | - |
| 2 | `CryptoPP::`<br>`CBC_ModeBase` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `CryptoPP::`<br>`BlockOrientedCipherModeBase` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::`<br>`CipherModeBase` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `CryptoPP::`<br>`SymmetricCipher` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`StreamTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 8 | `CryptoPP::Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 9 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431242b8` · subobject +0x0 · 17 slots

COL `0x1432d4950` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c040` | `FUN_14232c040` | - |
| 1 | `0x1403a9d80` | `CryptoPP::CipherModeBase::MinKeyLength` | - |
| 2 | `0x1403a9cb0` | `CryptoPP::CipherModeBase::MaxKeyLength` | - |
| 3 | `0x1403a90a0` | `CryptoPP::CipherModeBase::`<br>`DefaultKeyLength` | - |
| 4 | `0x1403a95b0` | `CryptoPP::CipherModeBase::`<br>`GetValidKeyLength` | - |
| 5 | `0x1403a9910` | `CryptoPP::CipherModeBase::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x14233e9c0` | `FUN_14233e9c0` | - |
| 8 | `0x1403a9680` | `CryptoPP::CipherModeBase::IVSize` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x142346980` | `FUN_142346980` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x1403a92e0` | `CryptoPP::SymmetricCipher::GetAlgorithm` | - |
| 14 | `0x14231a670` | `FUN_14231a670` | - |
| 15 | `0x1403ab0f0` | `CryptoPP::CipherModeBase::SetFeedbackSize` | - |
| 16 | `0x142346610` | `FUN_142346610` | - |

### Vftable `0x143124348` · subobject +0x8 · 14 slots

COL `0x1432d4a10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b8e0` | `FUN_14232b8e0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232ea70` | `FUN_14232ea70` | - |
| 3 | `0x142341230` | `FUN_142341230` | - |
| 4 | `0x142342ac0` | `FUN_142342ac0` | - |
| 5 | `0x1403a9500` | `CryptoPP::StreamTransformation::`<br>`GetOptimalBlockSizeUsed` | - |
| 6 | `0x142342b50` | `FUN_142342b50` | - |
| 7 | `0x14231a1b0` | `FUN_14231a1b0` | - |
| 8 | `0x142306ef0` | `CryptoPP::StreamTransformation::`<br>`ProcessLastBlock` | - |
| 9 | `0x142341630` | `FUN_142341630` | - |
| 10 | `0x142340470` | `FUN_142340470` | - |
| 11 | `0x1423477b0` | `FUN_1423477b0` | - |
| 12 | `0x1423404c0` | `FUN_1423404c0` | - |
| 13 | `0x1423402f0` | `FUN_1423402f0` | - |

## CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>>

**class** · size 0x80 (scan) · bases `CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>`, `CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>`, `CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>`, `CryptoPP::CTR_ModePolicy`, `CryptoPP::ModePolicyCommonTemplate<struct CryptoPP::AdditiveCipherAbstractPolicy>`, `CryptoPP::CipherModeBase`, `CryptoPP::SymmetricCipher`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::StreamTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::AdditiveCipherAbstractPolicy`, `CryptoPP::RandomNumberGenerator`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Empty` (RTTI) · namespace `CryptoPP` · vftable `0x143123fc8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>>` · TD `0x143aa2b20` · 4 RTTI vftables, 57 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`ConcretePolicyHolder<`<br>`class CryptoPP::`<br>`Empty, class`<br>`CryptoPP::`<br>`AdditiveCipherTemplate<`<br>`class CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>>,`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy>` | 0 | -1 | 0 | 15 | 64 | - |
| 2 | `CryptoPP::`<br>`AdditiveCipherTemplate<`<br>`class CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>>` | 0 | -1 | 0 | 13 | 64 | - |
| 3 | `CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`CTR_ModePolicy` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`ModePolicyCommonTemplate<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`CipherModeBase` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`SymmetricCipher` | 0 | -1 | 0 | 4 | 64 | - |
| 8 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 9 | `CryptoPP::`<br>`StreamTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 66 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 66 | - |
| 12 | `CryptoPP::`<br>`AdditiveCipherAbstractPolicy` | 48 | -1 | 0 | 0 | 64 | - |
| 13 | `CryptoPP::`<br>`RandomNumberGenerator` | 80 | -1 | 0 | 2 | 64 | - |
| 14 | `CryptoPP::`<br>`Algorithm` | 80 | -1 | 0 | 1 | 66 | - |
| 15 | `CryptoPP::Clonable` | 80 | -1 | 0 | 0 | 66 | - |
| 16 | `CryptoPP::Empty` | 121 | -1 | 0 | 0 | 77 | - |

### Vftable `0x143123fc8` · subobject +0x0 · 20 slots

COL `0x1432d4700` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232be90` | `FUN_14232be90` | - |
| 1 | `0x1403a9d80` | `CryptoPP::CipherModeBase::MinKeyLength` | - |
| 2 | `0x1403a9cb0` | `CryptoPP::CipherModeBase::MaxKeyLength` | - |
| 3 | `0x1403a90a0` | `CryptoPP::CipherModeBase::`<br>`DefaultKeyLength` | - |
| 4 | `0x1403a95b0` | `CryptoPP::CipherModeBase::`<br>`GetValidKeyLength` | - |
| 5 | `0x1403a9910` | `CryptoPP::CipherModeBase::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x1403a9660` | `CryptoPP::CTR_ModePolicy::IVRequirement` | - |
| 8 | `0x1403a9680` | `CryptoPP::CipherModeBase::IVSize` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x1423466a0` | `AdditiveCipherTemplate::Resynchronize` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x1403a92e0` | `CryptoPP::SymmetricCipher::GetAlgorithm` | - |
| 14 | `0x14234c7f0` | `AdditiveCipherTemplate::UncheckedSetKey` | - |
| 15 | `0x1403ab0f0` | `CryptoPP::CipherModeBase::SetFeedbackSize` | - |
| 16 | `0x1403aade0` | `CryptoPP::CipherModeBase::ResizeBuffers` | - |
| 17 | `0x142319e90` | `CryptoPP::CTR_ModePolicy::`<br>`IncrementCounterBy256` | - |
| 18 | `0x1403a9510` | `ConcretePolicyHolder::GetPolicy` | - |
| 19 | `0x1403a8c30` | `ConcretePolicyHolder::AccessPolicy` | - |

### Vftable `0x143124070` · subobject +0x8 · 14 slots

COL `0x1432d47f8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b898` | `FUN_14232b898` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232dea0` | `FUN_14232dea0` | - |
| 3 | `0x1403a9c70` | `CryptoPP::StreamTransformation::`<br>`MandatoryBlockSize` | - |
| 4 | `0x1403aa160` | `AdditiveCipherTemplate::OptimalBlockSize` | - |
| 5 | `0x1403a9500` | `CryptoPP::StreamTransformation::`<br>`GetOptimalBlockSizeUsed` | - |
| 6 | `0x1403aa1b0` | `AdditiveCipherTemplate::`<br>`OptimalDataAlignment` | - |
| 7 | `0x142344220` | `AdditiveCipherTemplate::ProcessData` | - |
| 8 | `0x142306ef0` | `CryptoPP::StreamTransformation::`<br>`ProcessLastBlock` | - |
| 9 | `0x1403a9db0` | `CryptoPP::StreamTransformation::`<br>`MinLastBlockSize` | - |
| 10 | `0x1403a98b0` | `AdditiveCipherTemplate::IsRandomAccess` | - |
| 11 | `0x1423475a0` | `AdditiveCipherTemplate::Seek` | - |
| 12 | `0x1403a9900` | `AdditiveCipherTemplate::IsSelfInverting` | - |
| 13 | `0x1403a9840` | `AdditiveCipherTemplate::`<br>`IsForwardTransformation` | - |

### Vftable `0x1431240e8` · subobject +0x30 · 12 slots

COL `0x1432d4820` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b8a4` | `FUN_14232b8a4` | - |
| 1 | `0x1403a9340` | `CryptoPP::CTR_ModePolicy::GetAlignment` | - |
| 2 | `0x1403a93b0` | `CryptoPP::CTR_ModePolicy::`<br>`GetBytesPerIteration` | - |
| 3 | `0x1403a94e0` | `CryptoPP::AdditiveCipherAbstractPolicy::`<br>`GetOptimalBlockSize` | - |
| 4 | `0x1403a9450` | `CryptoPP::CTR_ModePolicy::`<br>`GetIterationsToBuffer` | - |
| 5 | `0x1403ab760` | `CryptoPP::CTR_ModePolicy::WriteKeystream` | - |
| 6 | `0x1403a8da0` | `CryptoPP::CTR_ModePolicy::`<br>`CanOperateKeystream` | - |
| 7 | `0x142319fd0` | `CryptoPP::CTR_ModePolicy::`<br>`OperateKeystream` | - |
| 8 | `0x1403a8f40` | `ModePolicyCommonTemplate::CipherSetKey` | - |
| 9 | `0x142319e00` | `CryptoPP::CTR_ModePolicy::`<br>`CipherResynchronize` | - |
| 10 | `0x1403a8f30` | `CryptoPP::CTR_ModePolicy::`<br>`CipherIsRandomAccess` | - |
| 11 | `0x14231a500` | `CryptoPP::CTR_ModePolicy::SeekToIteration` | - |

### Vftable `0x143124150` · subobject +0x50 · 11 slots

COL `0x1432d4848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b8b0` | `FUN_14232b8b0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232e190` | `FUN_14232e190` | - |
| 3 | `0x1403a96a0` | `CryptoPP::RandomNumberGenerator::`<br>`IncorporateEntropy` | - |
| 4 | `0x1403a8d90` | `CryptoPP::RandomNumberGenerator::`<br>`CanIncorporateEntropy` | - |
| 5 | `0x142306070` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateByte` | - |
| 6 | `0x142305f80` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateBit` | - |
| 7 | `0x142306380` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateWord32` | - |
| 8 | `0x142337750` | `AdditiveCipherTemplate::GenerateBlock` | - |
| 9 | `0x142305e70` | `CryptoPP::RandomNumberGenerator::`<br>`DiscardBytes` | - |
| 10 | `0x1423060f0` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateIntoBufferedTransformation` | - |

## CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::ECB_OneWay>

**class** · size 0x48 (scan) · bases `CryptoPP::ECB_OneWay`, `CryptoPP::BlockOrientedCipherModeBase`, `CryptoPP::CipherModeBase`, `CryptoPP::SymmetricCipher`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::StreamTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x1431241b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CipherModeFinalTemplate_ExternalCipher<class CryptoPP::ECB_OneWay>` · TD `0x143aa2c40` · 2 RTTI vftables, 31 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`ECB_OneWay` | 0 | -1 | 0 | 7 | 64 | - |
| 2 | `CryptoPP::`<br>`BlockOrientedCipherModeBase` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `CryptoPP::`<br>`CipherModeBase` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `CryptoPP::`<br>`SymmetricCipher` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::`<br>`StreamTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 7 | `CryptoPP::Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 8 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431241b0` · subobject +0x0 · 17 slots

COL `0x1432d4870` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c080` | `FUN_14232c080` | - |
| 1 | `0x1403a9d80` | `CryptoPP::CipherModeBase::MinKeyLength` | - |
| 2 | `0x1403a9cb0` | `CryptoPP::CipherModeBase::MaxKeyLength` | - |
| 3 | `0x1403a90a0` | `CryptoPP::CipherModeBase::`<br>`DefaultKeyLength` | - |
| 4 | `0x1403a95b0` | `CryptoPP::CipherModeBase::`<br>`GetValidKeyLength` | - |
| 5 | `0x1403a9910` | `CryptoPP::CipherModeBase::`<br>`IsValidKeyLength` | - |
| 6 | `0x142347ef0` | `FUN_142347ef0` | - |
| 7 | `0x14233e9d0` | `FUN_14233e9d0` | - |
| 8 | `0x1403a9680` | `CryptoPP::CipherModeBase::IVSize` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x142346980` | `FUN_142346980` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x1403a92e0` | `CryptoPP::SymmetricCipher::GetAlgorithm` | - |
| 14 | `0x14231a670` | `FUN_14231a670` | - |
| 15 | `0x1403ab0f0` | `CryptoPP::CipherModeBase::SetFeedbackSize` | - |
| 16 | `0x142346610` | `FUN_142346610` | - |

### Vftable `0x143124240` · subobject +0x8 · 14 slots

COL `0x1432d4928` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b8ec` | `FUN_14232b8ec` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232ed60` | `FUN_14232ed60` | - |
| 3 | `0x142341230` | `FUN_142341230` | - |
| 4 | `0x142342a80` | `FUN_142342a80` | - |
| 5 | `0x1403a9500` | `CryptoPP::StreamTransformation::`<br>`GetOptimalBlockSizeUsed` | - |
| 6 | `0x142342b50` | `FUN_142342b50` | - |
| 7 | `0x14231a270` | `FUN_14231a270` | - |
| 8 | `0x142306ef0` | `CryptoPP::StreamTransformation::`<br>`ProcessLastBlock` | - |
| 9 | `0x1403a9db0` | `CryptoPP::StreamTransformation::`<br>`MinLastBlockSize` | - |
| 10 | `0x142340470` | `FUN_142340470` | - |
| 11 | `0x1423477b0` | `FUN_1423477b0` | - |
| 12 | `0x1423404c0` | `FUN_1423404c0` | - |
| 13 | `0x1423402f0` | `FUN_1423402f0` | - |

## CryptoPP::ClassNullRNG

**class** · size unknown · bases `CryptoPP::RandomNumberGenerator`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x14311c5e0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ClassNullRNG` · TD `0x143aa0ec0` · 1 RTTI vftables, 11 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`RandomNumberGenerator` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311c5e0` · subobject +0x0 · 11 slots

COL `0x1432d29e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142305330` | `FUN_142305330` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142305710` | `FUN_142305710` | - |
| 3 | `0x1403a96a0` | `CryptoPP::RandomNumberGenerator::`<br>`IncorporateEntropy` | - |
| 4 | `0x1403a8d90` | `CryptoPP::RandomNumberGenerator::`<br>`CanIncorporateEntropy` | - |
| 5 | `0x142306070` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateByte` | - |
| 6 | `0x142305f80` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateBit` | - |
| 7 | `0x142306380` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateWord32` | - |
| 8 | `0x142305fa0` | `FUN_142305fa0` | - |
| 9 | `0x142305e70` | `CryptoPP::RandomNumberGenerator::`<br>`DiscardBytes` | - |
| 10 | `0x1423060f0` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateIntoBufferedTransformation` | - |

## CryptoPP::Clonable

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Clonable` · TD `0x143a58038` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ClonableImpl<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>, class CryptoPP::Rijndael::Enc>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ClonableImpl<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>, class CryptoPP::Rijndael::Enc>` · TD `0x143a59020` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ClonableImpl<class CryptoPP::SHA1, class CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA1>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ClonableImpl<class CryptoPP::SHA1, class CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA1>>` · TD `0x143a58240` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ClonableImpl<class CryptoPP::SHA256, class CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA256>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ClonableImpl<class CryptoPP::SHA256, class CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA256>>` · TD `0x143aa35b0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CombinedNameValuePairs

**class** · size unknown · bases `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14311d878` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CombinedNameValuePairs` · TD `0x143aa1288` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`NameValuePairs` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311d878` · subobject +0x0 · 2 slots

COL `0x1432d2e68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311690` | `FUN_142311690` | - |
| 1 | `0x14230e510` | `FUN_14230e510` | - |

## CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>

**class** · size 0x80 (scan) · bases `CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>`, `CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>`, `CryptoPP::CTR_ModePolicy`, `CryptoPP::ModePolicyCommonTemplate<struct CryptoPP::AdditiveCipherAbstractPolicy>`, `CryptoPP::CipherModeBase`, `CryptoPP::SymmetricCipher`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::StreamTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::AdditiveCipherAbstractPolicy`, `CryptoPP::RandomNumberGenerator`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Empty` (RTTI) · namespace `CryptoPP` · vftable `0x142d337d8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ConcretePolicyHolder<class CryptoPP::Empty, class CryptoPP::AdditiveCipherTemplate<class CryptoPP::AbstractPolicyHolder<struct CryptoPP::AdditiveCipherAbstractPolicy, class CryptoPP::CTR_ModePolicy>>, struct CryptoPP::AdditiveCipherAbstractPolicy>` · TD `0x143a59330` · 4 RTTI vftables, 57 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AdditiveCipherTemplate<`<br>`class CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>>` | 0 | -1 | 0 | 13 | 64 | - |
| 2 | `CryptoPP::`<br>`AbstractPolicyHolder<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy,`<br>`class CryptoPP::`<br>`CTR_ModePolicy>` | 0 | -1 | 0 | 9 | 64 | - |
| 3 | `CryptoPP::`<br>`CTR_ModePolicy` | 0 | -1 | 0 | 8 | 64 | - |
| 4 | `CryptoPP::`<br>`ModePolicyCommonTemplate<`<br>`struct CryptoPP::`<br>`AdditiveCipherAbstractPolicy>` | 0 | -1 | 0 | 7 | 64 | - |
| 5 | `CryptoPP::`<br>`CipherModeBase` | 0 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`SymmetricCipher` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`StreamTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 66 | - |
| 10 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 66 | - |
| 11 | `CryptoPP::`<br>`AdditiveCipherAbstractPolicy` | 48 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::`<br>`RandomNumberGenerator` | 80 | -1 | 0 | 2 | 64 | - |
| 13 | `CryptoPP::`<br>`Algorithm` | 80 | -1 | 0 | 1 | 66 | - |
| 14 | `CryptoPP::Clonable` | 80 | -1 | 0 | 0 | 66 | - |
| 15 | `CryptoPP::Empty` | 121 | -1 | 0 | 0 | 77 | - |

### Vftable `0x142d337d8` · subobject +0x0 · 20 slots

COL `0x143231b18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8870` | `ConcretePolicyHolder::~ConcretePolicyHolder` | - |
| 1 | `0x1403a9d80` | `CryptoPP::CipherModeBase::MinKeyLength` | - |
| 2 | `0x1403a9cb0` | `CryptoPP::CipherModeBase::MaxKeyLength` | - |
| 3 | `0x1403a90a0` | `CryptoPP::CipherModeBase::`<br>`DefaultKeyLength` | - |
| 4 | `0x1403a95b0` | `CryptoPP::CipherModeBase::`<br>`GetValidKeyLength` | - |
| 5 | `0x1403a9910` | `CryptoPP::CipherModeBase::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x1403a9660` | `CryptoPP::CTR_ModePolicy::IVRequirement` | - |
| 8 | `0x1403a9680` | `CryptoPP::CipherModeBase::IVSize` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x1423466a0` | `AdditiveCipherTemplate::Resynchronize` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x1403a92e0` | `CryptoPP::SymmetricCipher::GetAlgorithm` | - |
| 14 | `0x14234c7f0` | `AdditiveCipherTemplate::UncheckedSetKey` | - |
| 15 | `0x1403ab0f0` | `CryptoPP::CipherModeBase::SetFeedbackSize` | - |
| 16 | `0x1403aade0` | `CryptoPP::CipherModeBase::ResizeBuffers` | - |
| 17 | `0x142319e90` | `CryptoPP::CTR_ModePolicy::`<br>`IncrementCounterBy256` | - |
| 18 | `0x1403a9510` | `ConcretePolicyHolder::GetPolicy` | - |
| 19 | `0x1403a8c30` | `ConcretePolicyHolder::AccessPolicy` | - |

### Vftable `0x142d33880` · subobject +0x8 · 14 slots

COL `0x143231c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8708` | `ConcretePolicyHolder::~ConcretePolicyHolder` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x1403a9c70` | `CryptoPP::StreamTransformation::`<br>`MandatoryBlockSize` | - |
| 4 | `0x1403aa160` | `AdditiveCipherTemplate::OptimalBlockSize` | - |
| 5 | `0x1403a9500` | `CryptoPP::StreamTransformation::`<br>`GetOptimalBlockSizeUsed` | - |
| 6 | `0x1403aa1b0` | `AdditiveCipherTemplate::`<br>`OptimalDataAlignment` | - |
| 7 | `0x142344220` | `AdditiveCipherTemplate::ProcessData` | - |
| 8 | `0x142306ef0` | `CryptoPP::StreamTransformation::`<br>`ProcessLastBlock` | - |
| 9 | `0x1403a9db0` | `CryptoPP::StreamTransformation::`<br>`MinLastBlockSize` | - |
| 10 | `0x1403a98b0` | `AdditiveCipherTemplate::IsRandomAccess` | - |
| 11 | `0x1423475a0` | `AdditiveCipherTemplate::Seek` | - |
| 12 | `0x1403a9900` | `AdditiveCipherTemplate::IsSelfInverting` | - |
| 13 | `0x1403a9840` | `AdditiveCipherTemplate::`<br>`IsForwardTransformation` | - |

### Vftable `0x142d338f8` · subobject +0x30 · 12 slots

COL `0x143231cb0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8714` | `ConcretePolicyHolder::~ConcretePolicyHolder` | - |
| 1 | `0x1403a9340` | `CryptoPP::CTR_ModePolicy::GetAlignment` | - |
| 2 | `0x1403a93b0` | `CryptoPP::CTR_ModePolicy::`<br>`GetBytesPerIteration` | - |
| 3 | `0x1403a94e0` | `CryptoPP::AdditiveCipherAbstractPolicy::`<br>`GetOptimalBlockSize` | - |
| 4 | `0x1403a9450` | `CryptoPP::CTR_ModePolicy::`<br>`GetIterationsToBuffer` | - |
| 5 | `0x1403ab760` | `CryptoPP::CTR_ModePolicy::WriteKeystream` | - |
| 6 | `0x1403a8da0` | `CryptoPP::CTR_ModePolicy::`<br>`CanOperateKeystream` | - |
| 7 | `0x142319fd0` | `CryptoPP::CTR_ModePolicy::`<br>`OperateKeystream` | - |
| 8 | `0x1403a8f40` | `ModePolicyCommonTemplate::CipherSetKey` | - |
| 9 | `0x142319e00` | `CryptoPP::CTR_ModePolicy::`<br>`CipherResynchronize` | - |
| 10 | `0x1403a8f30` | `CryptoPP::CTR_ModePolicy::`<br>`CipherIsRandomAccess` | - |
| 11 | `0x14231a500` | `CryptoPP::CTR_ModePolicy::SeekToIteration` | - |

### Vftable `0x142d33960` · subobject +0x50 · 11 slots

COL `0x143231cd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8720` | `ConcretePolicyHolder::~ConcretePolicyHolder` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x1403a96a0` | `CryptoPP::RandomNumberGenerator::`<br>`IncorporateEntropy` | - |
| 4 | `0x1403a8d90` | `CryptoPP::RandomNumberGenerator::`<br>`CanIncorporateEntropy` | - |
| 5 | `0x142306070` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateByte` | - |
| 6 | `0x142305f80` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateBit` | - |
| 7 | `0x142306380` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateWord32` | - |
| 8 | `0x142337750` | `AdditiveCipherTemplate::GenerateBlock` | - |
| 9 | `0x142305e70` | `CryptoPP::RandomNumberGenerator::`<br>`DiscardBytes` | - |
| 10 | `0x1423060f0` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateIntoBufferedTransformation` | - |

## CryptoPP::CRC32

**class** · size unknown · bases `CryptoPP::HashTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x14312bf38` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CRC32` · TD `0x143aa7878` · 1 RTTI vftables, 18 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`HashTransformation` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312bf38` · subobject +0x0 · 18 slots

COL `0x1432db5b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142351b60` | `FUN_142351b60` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142351b90` | `FUN_142351b90` | - |
| 3 | `0x142351c30` | `FUN_142351c30` | - |
| 4 | `0x142335ad0` | `FUN_142335ad0` | - |
| 5 | `0x140390650` | `CryptoPP::HashTransformation::Final` | - |
| 6 | `0x142346690` | `FUN_142346690` | - |
| 7 | `0x142351bc0` | `FUN_142351bc0` | - |
| 8 | `0x142332aa0` | `FUN_142332aa0` | - |
| 9 | `0x142342ab0` | `FUN_142342ab0` | - |
| 10 | `0x142306c80` | `FUN_142306c80` | - |
| 11 | `0x1403901d0` | `CryptoPP::HashTransformation::`<br>`CalculateDigest` | - |
| 12 | `0x140391000` | `CryptoPP::HashTransformation::Verify` | - |
| 13 | `0x140391050` | `CryptoPP::HashTransformation::`<br>`VerifyDigest` | - |
| 14 | `0x142351bd0` | `FUN_142351bd0` | - |
| 15 | `0x140390220` | `CryptoPP::HashTransformation::`<br>`CalculateTruncatedDigest` | - |
| 16 | `0x1423085e0` | `CryptoPP::HashTransformation::`<br>`TruncatedVerify` | - |
| 17 | `0x1403910a0` | `CryptoPP::HashTransformation::`<br>`VerifyTruncatedDigest` | - |

## CryptoPP::CryptoMaterial

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CryptoMaterial` · TD `0x143aa2698` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

---
[Class Atlas](Class-Atlas) · [Class Atlas - sdk](Class-Atlas---sdk)

